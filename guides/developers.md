# Developer Resources

Portablemind is built on an open, API-first platform. Everything you can do in the app — and a great deal more — is available programmatically, so you can integrate Portablemind with your own systems or build entirely custom applications on top of it.

This documentation site covers using the Portablemind app. Developer-level material lives in the platform API guide, summarized below.

## The API guide

The [API guide](https://www.dsiloed.com/apps/apiguide/index.html) is the home for everything code-level:

- **REST API reference** — authentication (JWT + tenant headers), response formats, error handling, and the full set of endpoint groups: parties and contacts, business events, security, and AI.
- **MCP tools reference** — the Model Context Protocol tools that let AI agents (including external agents like Claude) operate on the platform: creating records, querying data, managing conversations, and more.
- **Dynamic Functions** — serverless JavaScript that runs in a sandboxed environment inside your workspace, with OAuth integration and scheduling.
- **Building your own app** — scaffolding a single-page application against the platform, including shared authentication components and working sample code.
- **Sample applications** — a gallery of prebuilt demo apps showing platform patterns in action.

## Template apps: fork a working example

Two complete open-source applications built on Portablemind are published as public repos. Each is a real, deployed product — and each is deliberately structured as a **template you can fork** to build your own custom app. Both share the same minimal architecture: a single-page HTML + vanilla JavaScript frontend and a tiny zero-dependency Node proxy that injects runtime configuration and forwards authenticated requests to the platform. No framework, no build step.

| Repo | What it is |
| --- | --- |
| [pm-ticket-portal](https://gitlab.com/russonrails/pm-ticket-portal) | White-label customer support portal: clients register with an access key, submit tickets, and chat with an AI support agent that responds autonomously — with human staff able to step in at any time. |
| [pm-payer-portal](https://gitlab.com/russonrails/pm-payer-portal) | White-label healthcare payer portal: prior-authorization workflows driven by UM intake agents, with turnaround-time tracking and clinician-controlled denials. |

For an app that opens **inside** Portablemind, start smaller: the [Hello App](https://github.com/portablemind-ai/portablemind-hello-app) is the smallest embedded app — one static page and a manifest, talking to Portablemind over the bridge, with no server and no secret. See [Building an embedded app](#building-an-embedded-app). For an app with no server at all — tools and views that Portablemind runs, drawn as cards in Claude and other AI apps — start from the [Desk demo](https://github.com/portablemind-ai/portablemind-desk-demo-app) and see [Building an app of cards](#building-an-app-of-cards).

These are the same kind of apps showcased on the [Apps](/apps) page — working examples of what you can build on the platform. In fact, `pm-ticket-portal` is the code behind our own live support site at [support.portablemind.ai](https://support.portablemind.ai), so you can see exactly what the template produces in production.

### Build your own app with a coding agent

The fastest path from template to custom app is to hand one of these repos to a coding agent (Claude Code, SiloLink, Codex, …) with a prompt like this:

```text
Clone https://gitlab.com/russonrails/pm-ticket-portal and use it as a template to
build a new app for me.

What I want to build: <describe your app — who uses it, what they can do, and
what the AI agent should handle>.

Keep the template's architecture: a single-page HTML + vanilla JS frontend served
by the zero-dependency Node proxy, which injects runtime config and forwards
authenticated requests to the platform. Reuse its authentication flow, API-client
patterns, and Docker deployment setup unchanged.

Replace the domain-specific screens, workflows, and agent configuration with my
use case, pointed at my Portablemind workspace (API base URL and tenant:
<your values>). For endpoint details, use the platform API guide
(https://www.dsiloed.com/apps/apiguide/index.html) and the interactive API
reference (https://www.dsiloed.com/docs/api/v1/index.html).

Before writing code, read the repo's README and integration guide and confirm
your plan with me.
```

Swap in whichever repo is closest to what you're building: the support-desk shape (`pm-ticket-portal`) or the form-and-workflow shape (`pm-payer-portal`).

## Shipping a role with your app

The people who use your app need a security role in each workspace it runs in: the role decides what
they can see and do. That role belongs to your app, not to the platform — so it isn't something we
seed or migrate for you. You build it once, export it to a file, keep the file in your app's repo,
and import it into each workspace as part of your release.

**Build it once.** In your development workspace, open Administration → Roles, create the role and
give it the capabilities your app needs. Prefer **scoped** grants: a capability with no scope applies
to every record of that kind in the workspace, so "delete Tasks" unscoped lets your users delete
anyone's tasks, not just your app's. Scope it to the records your app owns — a custom-field tag, the
person's own team, the conversations they are in.

**Export it.** The Export button on the role downloads `<role>.role.export.json`. It lists the
capabilities by what they are (action, resource, scope), never by id, so the same file works in any
workspace. One thing to remove before you commit it: if specific records have been shared with the
role, those shares come out as entries pointing at record ids that only exist in your workspace.
Delete them from the file — it should carry the app's grants, nothing workspace-specific. Then
review changes to it the way you review code.

**Import it on every release.** Administration → Roles → Import Role takes the file (paste or
upload); developers can do the same with `POST /api/v1/security_roles/import` as a workspace admin.
An import is exact and repeatable: it creates the role if the workspace lacks it, then replaces the
role's capabilities with the file's — anything granted by hand since the last import is removed,
which is what keeps the file the truth. Records shared with the role are removed too, so re-share
them afterwards if your app relies on that. The description is only overwritten when you tick
"overwrite" or the role had none. A role marked external stays external; an import never un-flags one.

**Who holds the role is separate.** The file says what the role *can do*. Assigning it to people is
workspace membership — User Management, or the role list on a user when your app creates them — and
isn't part of the export. When your app creates users with something other than an admin's
credentials, it can only hand out roles marked external; an internal role is assigned by an admin.

**App users: with or without the Basic role.** Every ordinary member holds Basic, and Basic is broad
on purpose: members can create, change and delete everyday tasks, boards, channels and tickets, so a
new workspace works on day one. A person's access is everything their roles allow together, so your
role's scopes only narrow people who *don't* also hold Basic. If your users are ordinary members,
your role adds what they need on your app's own records, and its limits on everyday records make no
difference. If a workspace wants "app-only" people (say, staff who should only work inside your
app), the workspace gives them your role, plus External Member if they're outside the organisation,
and *not* Basic; then your scopes are the real boundary. That choice is the workspace's to make when
it assigns roles. Your job is a role that is correctly scoped on its own; don't try to restrict Basic
from your app.

Need a capability that doesn't exist yet? That is the one case that is a platform change rather than
an app change; tell us what action on what resource.

## Building an embedded app

An **embedded app** opens inside Portablemind — same sign-in, same navigation — while its code runs on your own
server (what the workspace sees is described in [Apps](apps.md)). It is the model Shopify uses for its apps.
You need three things: a page on an origin you control, a **manifest** that names that origin, and, if the app
reads or writes workspace data, a small server that verifies Portablemind's session token and exchanges it, with
the app's **secret**, for API access.

### 1. The manifest

A JSON document a workspace administrator pastes into Administration → Apps → Custom apps. The smallest useful one:

```json
{
  "format": "app_manifest/1.1",
  "app": {
    "iid": "hello_app",
    "name": "Hello App",
    "version": "0.1.0",
    "origins": ["https://hello.example.com"],
    "presentation": ["embedded"],
    "icon": { "set": "mui", "name": "Campaign" }
  },
  "embedded": { "entry": "/", "bridge": ["title", "toast"] },
  "commands": [
    { "id": "hello_app.open", "label": "Open Hello App", "action": { "type": "embedded", "path": "/" } }
  ],
  "nav": [
    { "id": "hello_app.switcher", "target": "pm.app_switcher.apps", "label": "Hello App",
      "icon": { "set": "mui", "name": "Campaign" }, "command": "hello_app.open" }
  ]
}
```

| Field | Rule |
| --- | --- |
| `app.iid` | The app's identifier: lower-case letters, digits and underscores, starting with a letter. It names the app everywhere (`/app/x/<iid>`), and the identifiers of Portablemind's own apps are reserved |
| `app.origins` | The only origin Portablemind will frame for this app: `https://` scheme, host and optional port, no path. The **install record**, not a link, decides where the frame points |
| `embedded.entry` | A relative path inside that origin, opened at `<origin><entry>?pm_host=<Portablemind's origin>`. No scheme, host, `..` segments or encoded separators |
| `embedded.bridge` | Which bridge messages the host will honour: any of `title`, `navigate`, `toast`, `assistant`, `resize`, `session`. Anything not declared is dropped |
| `commands` / `nav` | What the app contributes to Portablemind's menus. An embedded command opens `/app/x/<iid><path>`; `nav` places it (`pm.app_switcher.apps`, `pm.jump_bar.apps`, …). A `when` clause (`roles_any`, `capabilities_any`) hides an entry from people who lack a role or capability |
| `roles` | Optional: role files the app ships ([Shipping a role with your app](#shipping-a-role-with-your-app)); the administrator uploads them with the manifest |

The complete version of this example is the [Hello App](https://github.com/portablemind-ai/portablemind-hello-app): clone it, serve it, install its manifest.

Icons come from a fixed set of Material icon names (see [App icons](#app-icons)); labels are short plain text. The review an administrator sees before confirming is a dry run of the same validation, so a refused manifest tells you exactly which field and why.

### 2. The bridge

Your page and Portablemind's talk over `postMessage` with the envelope `{ v: 1, type, id?, payload }`. Both sides check the origin: your page accepts messages only from the origin in `?pm_host=` and posts only to it; the host accepts only from your frame and your installed origin.

| Direction | `type` | Payload |
| --- | --- | --- |
| app → host | `ready` | `{}` — send it once your page is up; the host answers `init` |
| host → app | `init` | `{ user: { id, party_id, name, avatar_url }, workspace: { id, identifier, name }, theme, locale, path }` — who is here; **no token** |
| host → app | `theme` | `{ mode: "light" \| "dark" }` when the person switches |
| app → host | `title` | `{ text }` — the frame's title strip |
| app → host | `toast` | `{ kind: info \| success \| warning \| error, text }` — rate-limited |
| app → host | `navigate` | `{ route: "pm.conversation" \| "pm.file" \| "pm.task" \| "pm.board" \| "pm.ticket", params: { id } }` to open a Portablemind place, or `{ command, params }` for one of your own commands |
| app → host | `assistant` | `{ context }` — hands a question and context to the AI assistant |
| app → host | `session.request` | `{}` — asks for a session token; the host answers `session.token { jwt }` or `session.error { reason }` |

A page that only presents something needs nothing more than `ready`, `title` and `toast`. The rest of this section is for an app that calls the API.

### 3. Acting as the user

Portablemind never hands your app the user's own sign-in. The flow is:

1. Your page sends `session.request`. The host fetches a **session token** for your app — **ES256**, signed with a key only Portablemind holds (never your app's secret), valid 60 seconds, usable once, naming your app as audience — and posts it to your frame.
2. Your page passes it to **your server**. The server verifies it against Portablemind's public JWKS at `GET /.well-known/app-session-jwks.json` (cache the keys by `kid`; re-fetch on an unknown `kid`), checks `iss`, `aud` and `exp`, and never accepts `HS256` or `none`. It then exchanges the token at Portablemind's token endpoint (`POST /oauth/token`, an RFC 8693 token exchange with `client_id` `app:<iid>` and your secret as `client_secret`) for an access token and a refresh token.
3. Those tokens stay on your server. Your server calls the REST API and the WebSocket with the access token, as that user, in the workspace the app was opened from, with the `Tenant-Id` header it learned at init. Give your browser code a session of your own against your server — never the Portablemind tokens.
4. Refresh with the refresh token (with `client_id` and `client_secret` again) when the access token expires. Refresh tokens rotate; reusing an old one revokes the family.

An app token is deliberately narrower than a person's session: it is refused by the security-administration endpoints (roles, users, API keys), sharing, invitations and membership changes, MCP, and anything that issues tokens or keys; and it cannot switch workspaces. Disabling or uninstalling the app, or rotating its secret, stops every token it holds.

The secret is used only as the `client_secret` at `POST /oauth/token`; it never signs or verifies a session token. Keep it on the server only, and allow-list the API paths your UI actually uses rather than proxying everything. Portablemind's own AI Office is built exactly this way: it is our app, not a public template. The public starting point is the [Hello App](https://github.com/portablemind-ai/portablemind-hello-app); the API guide carries the endpoint-level detail.

## Building an app of cards

An **app of cards** is a manifest and nothing else: no server, nothing to host, no secret to keep. It ships **tools** (JavaScript that Portablemind runs as the person using the app) and **views** (HTML that draws what a tool returns). The views are drawn as cards in an AI app that supports MCP Apps, such as Claude, and open inside Portablemind too (what the workspace sees is described in [Apps](apps.md#apps-of-cards)).

### 1. The manifest

```json
{
  "format": "app_manifest/1.2",
  "app": { "iid": "desk", "name": "The Desk", "version": "0.1.0",
           "icon": { "set": "mui", "name": "Assignment" } },
  "views": [ { "id": "desk.card", "title": "Desk card", "html": "<!doctype html>..." } ],
  "tools": [
    { "name": "desk_overview",
      "description": "Everything on the person's desk and what each item needs. Draws a card.",
      "input_schema": { "type": "object", "properties": {} },
      "code": "return { summary: '...', items: [] };",
      "view": "desk.card",
      "read_only": true }
  ],
  "commands": [
    { "id": "desk.open", "label": "Open the desk", "action": { "type": "view", "tool": "desk_overview" } }
  ],
  "nav": [
    { "id": "desk.switcher", "target": "pm.app_switcher.apps", "label": "The Desk", "command": "desk.open" }
  ]
}
```

There is no `origins` and no `embedded` section. Unknown fields are refused, so a typo fails the review with the path to it.

| Field | Rule |
| --- | --- |
| `tools[].name` | `<iid>_<name>`: lower-case letters, digits and underscores, at most 64 characters, not ending in `_tool`. At most 20 tools |
| `tools[].code` | A JavaScript function body, at most 50 kB. `params` holds the arguments. It runs as the calling person, with their permissions, for at most 20 seconds |
| `tools[].input_schema` | A JSON Schema object, at most 20 kB |
| `tools[].view` | The id of a view in this manifest; omit it for a tool that draws nothing |
| `tools[].read_only` | `true` when running the tool changes nothing. Required for a tool that can run without a click (below). Portablemind enforces it for workspace data: a write from a read-only tool fails |
| `tools[].visibility` | Who may call the tool. Left out: `["model", "app"]` for a `read_only` tool, `["model"]` for any other, so a card cannot run a tool that changes data unless you say so. `["app"]`: only a card's button may call it, the model never sees it. `["model"]`: a button cannot call it. A tool that changes data and lists `"app"` is shown as such in the install review, and inside Portablemind the person is asked before each call |
| `tools[].when` | Optional `roles_any` / `capabilities_any`, as on a nav entry: hides the tool, and refuses the call, for people it does not admit |
| `views[].id` / `html` | `<iid>.<name>`; one self-contained HTML document of at most 200 kB. At most 10 views |
| `commands[].action` | `{ "type": "view", "tool": "<tool>" }` opens that tool's view inside Portablemind. The tool must draw a view, take no required input and be `read_only` |

### 2. Tools

Return an object. Its `summary` string is what the model reads; the whole object is handed to your view as its data. The key `portablemind` is reserved.

```js
var topic = String(params.topic || '').toLowerCase();
return {
  summary: 'Board pre-read: needs you to approve the agenda by Thursday.',
  title: 'Board pre-read',
  needs_you: 'approve the agenda by Thu, Dec 10'
};
```

Two things run a tool with no click inside your view: opening the app from Portablemind's menus (the view command's tool, with no arguments), and following an **Open in Portablemind** link (the tool that drew the card, with the same arguments). Only `read_only` tools can be used for either, and a read-only tool runs in a read-only database transaction. Give writes a tool of their own, called from a button, and list `"app"` in that tool's `visibility`: Portablemind asks the person before each call, and your view gets the error `The person said no.` when they decline.

### 3. Views

A view has **no network**: no `fetch`, no outside scripts, images, fonts or stylesheets, no navigation. Inline `<style>` and `<script>` are fine; images are `data:` URIs. It talks to its host — the AI app, or Portablemind's page — with the MCP Apps messages, JSON-RPC 2.0 over `window.parent.postMessage`:

| Direction | Message | What |
| --- | --- | --- |
| view → host | `ui/initialize` (request), then `ui/notifications/initialized` | The handshake. The answer carries `hostContext.theme` (`light` or `dark`) |
| host → view | `ui/notifications/tool-result` | `params.structuredContent` is your tool's returned object: draw it |
| view → host | `tools/call` `{ name, arguments }` | Calls one of **your own** tools as the person, with no model step |
| view → host | `ui/open-link` `{ url }` | Asks the host to open a link. It may refuse, or ask the person first |
| view → host | `ui/notifications/size-changed` `{ width, height }` | How tall you are; send it from a `ResizeObserver` |
| view → host | `ui/message` | Asks the AI app to say something in the conversation. Refused inside Portablemind |

When a read-only tool that draws a view is called from an AI app, Portablemind adds `portablemind.open_url` to the view's data: a signed link that opens the same view in Portablemind for that person, for a day. Show a button when it is present and send it with `ui/open-link`; if the host refuses, show the address to copy. Never build that address yourself.

Write data into the page with `textContent`, never `innerHTML`, and handle a refused request. Remember that whatever your tools return, your view can read — return what the card needs and no more.

### 4. Install and connect

A workspace administrator installs the manifest in Administration → Apps → Custom apps; the review lists every tool and view with its size and SHA-256, and a manifest changed after the review is refused. People then connect their AI app to `https://<your Portablemind's API host>/api/v1/mcp/apps/<iid>` — `<iid>` being the manifest's `app.iid` as installed — an address that carries your app's tools only and whose sign-in works nowhere else; **Copy connector address** on the app's row in Administration → Platform → Apps copies it with the right host for that Portablemind. A view's address includes a fingerprint of its HTML, but AI apps keep the card they first drew: after an update, ask people to disconnect and reconnect the connector.

The complete version of this example is the [Desk demo](https://github.com/portablemind-ai/portablemind-desk-demo-app): three tools, one view with buttons and the open link, and a script that packs separate source files into the manifest.

## App icons

Every `icon` in a manifest, whether on `app` or on a `nav` entry, is `{ "set": "mui", "name": "<name>" }`, and the name must be one of the Material icons below. The list is read live from the same rule the install check uses, so what you see here is exactly what an install accepts. Any other name is refused at install, and the error names the icon it refused and lists these names.

```app-icons
```

## Interactive API reference

A browsable Swagger/OpenAPI reference is available at
[www.dsiloed.com/docs/api/v1](https://www.dsiloed.com/docs/api/v1/index.html), covering request and response schemas for every public endpoint.

## Where the two guides meet

Some Portablemind features have both a user-facing side (documented here) and a developer side (documented in the API guide):

| Feature | User docs | Developer topics in the API guide |
| --- | --- | --- |
| Conversations & AI | [Chat & the AI Assistant](ai-assistant.md) | Webhook ingestion, embedding the chat component |
| Guest users | [Guest Users](guest-users.md) | Capability creation and assignment APIs |
| Workspace sharing | [Workspace Sharing](workspace-sharing.md) | Cross-tenant access request APIs |
| Coding agents | [Coding Agents (SiloLink)](coding-agents.md) | SiloLink session APIs and MCP bridge |
| Agents | [Building AI Agents](agents.md) | Agent and model configuration APIs |
| Dynamic functions | [Dynamic Functions](dynamic-functions.md) | Function management and execution APIs |
| White-label & single sign-on | [White-label Branding & Single Sign-on](white-label.md) | White-label setup and sign-on key APIs, the signed sign-on assertion and its exchange for a session |
| App roles | [Shipping a role with your app](#shipping-a-role-with-your-app) | Security role export and import endpoints, scoped capabilities |
| Embedded apps | [Apps](apps.md) · [Building an embedded app](#building-an-embedded-app) | The app manifest, the bridge, session tokens and the token exchange, the catalog and install endpoints |
| Sub-workspaces | [Enterprise Sub-workspaces](sub-workspaces.md) | Creating sub-workspaces, agent template publishing and install, sharing a model with a spend cap, and the per-sub-workspace metrics a parent can read (names and numbers, never content) |

> **Tip:** If you're building AI agents that act on the platform, start with the MCP tools reference — it's usually a faster path than the raw REST API.
