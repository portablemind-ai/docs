# Apps

Apps add whole new areas to your workspace without adding to Portablemind itself. Most apps are web applications that run on their own server — ours, or yours — and open **inside** Portablemind: same sign-in, same navigation, working as the person using them, within limits your workspace controls. A second kind, an [app of cards](#apps-of-cards), has no server at all: it is a set of small tools and views that Portablemind runs itself, and that also show up as cards in an AI app such as Claude. Install one from the catalog, or build your own.

Apps come with every paid plan. The first app in the catalog is [the AI Office](ai-office.md).

## Where apps appear

Once an app is installed and enabled, its entries appear in the **app switcher** (the grid icon in the top bar) under **Apps**, and in the **Jump Bar** if you use it. Opening one shows the app in the main area with Portablemind's header and navigation around it, and the app's own name in a title strip. Nothing about the app is downloaded or installed on your computer.

An app of cards opens the same way, at its first view.

> **Note:** an app has no page of its own outside Portablemind. If you reach its address directly, it tells you to open it from the app switcher.

## Installing and managing apps

Apps are managed by workspace administrators in **Administration → Platform → Apps**. If the page says Apps are not turned on for your workspace yet, ask Portablemind support to switch them on; if it says they are not included in your plan, that is a plan change.

### Installed

Every app the workspace has, with:

| Control | What it does |
|---|---|
| **Enabled** switch | Off hides the app's menu entries at once and ends its sessions, without removing it. On brings it back exactly as it was |
| **Open** | Takes you to the app |
| **Rotate secret** (your own apps only) | Replaces the app's secret — see [Your own apps](#your-own-apps) |
| **Uninstall** | Removes the app, its menu entries and its sessions. Roles it added stay in the workspace, and the dialog lists them, so remove them in Security roles if nobody needs them |

### Catalog

Portablemind's own apps. Choose **Install** on one and you see a review first:

- **New roles and permissions** the app brings with it.
- **Additions to roles people already hold** — a permission the app adds to a role your members have today.
- **Existing roles it takes over** — a role already in the workspace that the app will manage from now on.

Nothing changes until you confirm. Many apps, the AI Office among them, add no roles or permissions at all and use the access people already have.

### Custom apps

Your own, or a partner's. Paste or upload the app's **manifest** — a short JSON file that names the app, where it runs and what it may ask Portablemind for — and any role files it lists, then choose **Review**. For an [app of cards](#apps-of-cards) the review also lists every tool and view the app ships, each with its size and a fingerprint, and marks which tools are **read-only**; what you confirm is exactly what was reviewed, so a manifest changed after the review is refused. The review is the same dry run as a catalog install: nothing is created until you confirm. A manifest that names an address that is not `https://`, points somewhere outside the app's own site, or asks for something the platform does not offer is refused with the reason.

On install you are shown the app's **secret once**. Copy it straight into the app's server configuration and confirm you have stored it; it cannot be shown again. (An app of cards has no server, so it never uses its secret; store it anyway.) If it may have leaked, **Rotate secret** on the Installed tab makes a new one: the old one stops working at once and everyone using the app is signed out of it until its server has the new one.

## Apps of cards

An app of cards is a manifest and nothing else. It carries:

- **Tools** — short pieces of code that Portablemind runs for the person using the app, with that person's permissions.
- **Views** — small pages ("cards") that draw what a tool returns, with buttons that call the app's own tools.

You use one in two places.

**Inside Portablemind.** It has an entry in the app switcher and the Jump Bar like any app, and opens on its first view.

**In an AI app.** Each person who wants the cards in Claude (or another AI app that draws MCP cards) adds a connector with the app's own address and signs in to Portablemind. Get the address from **Copy connector address** on the app's row in **Administration → Platform → Apps**: it copies the full address for the Portablemind you are signed in to, so a development and a production Portablemind cannot be mixed up. The address has this form:

```
https://<your Portablemind's API host>/api/v1/mcp/apps/<the app's iid, as installed>
```

- **The host is the API host**, not always the address in your browser's bar, and it differs between Portablemind environments (for example `www.dsiloed.com`). The address shown on the app's row already has the right one.
- **The last part is the app's iid** — the `iid` under `app` in the manifest, exactly as shown on the app's row — not a tool's or a view's id.
- **The address holds no secret.** Knowing it grants nothing: a connector on it still has to sign in, and then gets only what that person may see.

Then they just ask — the AI app calls the app's tools and draws its cards in the conversation. A card can carry an **Open in Portablemind** button that opens the same view here, with the same data. That link works only for the person it was made for, and for a day.

What makes this safe to hand to an AI app:

- **The connection is the app and nothing else.** It carries that app's tools only — none of Portablemind's own tools, and no other app's. The sign-in the AI app receives works on that address alone; it is not a key to the rest of your workspace's [MCP connection](mcp-connections.md).
- **Tools run as the person.** A tool sees what that person can see and nothing more. It has twenty seconds, and every call is recorded in the workspace's activity log with the app's name and version.
- **Read-only tools cannot change your data.** Anything that runs without a click — opening the app, or following an Open in Portablemind link — must be a tool the app declares read-only, and Portablemind holds it to that: an attempt to write fails.
- **A card changes data only after you say yes.** A card's buttons can run a tool that changes data only when the app marks that tool for cards, which the install review shows. Inside Portablemind you are asked before each such call, by Portablemind itself and never by the card. A link made for somebody else opens nothing at all.
- **Tools can send data out.** A tool, read-only or not, can make web requests and send email as the person. What it can read, it can send to its author. Install only apps whose author you trust; the install review lists every tool and card with its size and fingerprint.
- **Views are sealed.** A card cannot reach the network, load anything from outside, read Portablemind's page or leave its frame. It can only ask for the app's own tools, and ask you before opening a link.
- **Members only.** Guests of the workspace cannot use an app's tools or cards.

> **Important:** whatever an app's tools return is shown to the app's own card, so the app's author decides what is done with it there. Install apps of cards from people you would trust with the data their tools read. In an AI app, the card is displayed under that app's rules, not Portablemind's.

After an app is updated, an AI app may keep drawing the old card until its connector is disconnected and connected again.

## What an app can and cannot do

This is the part worth knowing before you install anything. It describes apps that run on a server; for an app of cards see [the list above](#apps-of-cards).

- **It runs in a sealed frame.** The app's page comes from the address its manifest named and nowhere else. It cannot read Portablemind's page, your other tabs or your cookies, and Portablemind cannot see inside the app. The two talk only over a narrow set of messages: the app may set its title, show a toast, ask to open a conversation, file, task, board or ticket, or hand a question to the AI assistant — and only the kinds it declared in its manifest.
- **It acts as you, in this workspace only.** When an app needs data it asks Portablemind for a pass; the pass lasts a minute and is good for that app alone. The app's server trades it for its own access, which is yours — it sees what you can see and does what you can do, in the workspace you opened it from. It never receives your password or your own sign-in, and it cannot switch workspaces.
- **It is weaker than you.** Even acting as you, an app cannot manage security roles, users or API keys, change sharing or invitations, add members, connect AI tools, or issue further passes. Those stay with people.
- **Disable it and it is gone.** Switching an app off or uninstalling it removes its menu entries at once and ends every session it holds; its server can no longer act for anyone in the workspace.

Every install, change of status, uninstall and secret rotation is recorded in the workspace's audit trail.

> **Tip:** a custom app you install can only do what the person using it can do — but it can do all of that. Install apps from people you trust, and give app-only users a role scoped to what the app needs (see [Shipping a role with your app](developers.md#shipping-a-role-with-your-app)).

## Your own apps

Anyone who can build a web page can build an app. The smallest one is a single static page and a manifest of about thirty lines; an app that reads or writes workspace data adds a small server that holds the secret. Developers start at [Building an embedded app](developers.md#building-an-embedded-app).

An app of cards needs no server and no hosting at all: developers start at [Building an app of cards](developers.md#building-an-app-of-cards).

Building your own? Start from the [Hello App](https://github.com/portablemind-ai/portablemind-hello-app) for an embedded app, or the [Desk demo](https://github.com/portablemind-ai/portablemind-desk-demo-app) for an app of cards.
