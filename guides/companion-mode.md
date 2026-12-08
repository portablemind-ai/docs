# Claude Companion Mode

Companion Mode is a compact layout of Portablemind made to sit next to Claude, in a narrow browser window or pane beside Claude Desktop. Claude is your assistant in the chat; Portablemind shows the live workspace beside it.

## Turn it on

Pick whichever is closest to hand:

- **From the desktop app:** open your user menu (your name, top right) and choose **Companion mode**. One click, and the page switches to the compact layout.
- **From a link, a bookmark or Claude's browser pane:** add `?companion=1` (or `?surface=claude`) to any Portablemind address, for example `https://app.portablemind.ai/app?companion=1`.
- **From the compact layout** (a phone or a narrow window): choose **More → Companion mode**.

![The desktop user menu, open, with Companion mode highlighted between Edit Profile and Sign Out](/docs/images/companion-mode/desktop-user-menu@2x.webp "On desktop: your name (top right) → Companion mode")

Opening `/app?companion=1` takes you straight to your tasks.

### It stays on for your session

Companion Mode is remembered for the browser tab you turned it on in. Moving around the app, opening links Claude gives you, and signing in (including with Google) all keep you in Companion Mode, and after sign-in you land on the record the link pointed to. A new tab starts in the normal layout.

## What it's for

Once Claude is [connected to your workspace over MCP](mcp-connections.md), it can read and update your tasks, projects, files, memories, orchestrations and channels. Companion Mode lets you watch that work happen and act on it yourself, right next to the chat:

- **See what Claude did.** When Claude creates or changes something, open it in the pane and check it.
- **Act on it.** Edit the task, approve the run, or reply in the channel without leaving the conversation.
- **Hand it back.** Copy any record into the chat so Claude knows exactly which one you mean.

The pane leaves out what you don't need there. The built-in AI Assistant and the command palette are hidden, because Claude is already your assistant, and the desktop sidebars give way to a row of tabs that fits a narrow window.

## Using Companion Mode in Claude Desktop

Companion Mode is a regular Portablemind browser tab, laid out to fit a narrow window. It isn't a plugin inside Claude: Claude works in your workspace over MCP, and the pane shows you the same workspace beside it.

1. **Connect Portablemind to Claude (once).** Follow [Connecting AI Apps (MCP)](mcp-connections.md). If you connected a while ago, disconnect the Portablemind connector in Claude and connect it again: that refreshes Claude's instructions, so it includes clickable Portablemind links in its answers.
2. **Open the pane next to Claude.** Open `https://app.portablemind.ai/app?companion=1` in a narrow browser window snapped beside Claude Desktop, or in Claude's browser pane if yours has one. Or click a Portablemind link Claude gives you, then turn on Companion mode from your user menu. Because the mode sticks to that tab, every link you open from Claude afterwards stays in the compact view.
3. **Work both ways.**
   - **Claude → Portablemind.** Ask Claude to look up, create or update tasks, projects, files, memories or orchestrations. Claude answers with a direct link; click it to open that record in the pane and check it.
   - **Portablemind → Claude.** On a record in the pane, click **Copy for Claude** and paste the `[Title (#ID)](link)` it copies into Claude's chat, with what you want, for example "Break this task into subtasks" or "Review this file".

## Getting around

![Companion Mode in a 520-pixel-wide pane: the task list with the Plan/Track tab selected in the bottom tab bar, and the exit button in the header](/docs/images/companion-mode/compact-tasks@2x.webp "The compact layout: your tasks, the bottom tabs, and the exit button (top right)")

The tabs at the bottom of the pane are:

| Tab | What it opens |
|---|---|
| **Chat** | Team Chat conversations and channels |
| **Plan/Track** | Your tasks; task pages, projects, Gantt and Kanban views also count as Plan/Track |
| **Ops** | Agent orchestrations and the runs waiting on your approval |
| **Files** | File management |
| **Mind** | AI memories |
| **More** | Profile, settings, and turning Companion Mode off |

**Ops** and **Mind** appear only if you have access to AI Studio. Tickets aren't a tab in Companion Mode, but a link to a ticket still opens it.

## Opening links from Claude

When Claude creates, updates or mentions a record through MCP, it gives you a link that opens that exact item in the pane:

| Record | Link |
|---|---|
| Task | `https://app.portablemind.ai/app/task/<id>` |
| Project | `https://app.portablemind.ai/app/gantt?project=<id>` |
| File | `https://app.portablemind.ai/app/file-artifact/file/<id>` |
| Orchestration run | `https://app.portablemind.ai/app/ai-studio?section=orchestrations&execution=<id>` |
| Memory | `https://app.portablemind.ai/app/ai-studio?section=memories&memory=<id>` |
| Team Chat message | `https://app.portablemind.ai/app/team-chat?channel=<channel id>&message=<id>` |

A memory link opens the memory already selected. Adding `&highlight=<id>` to a link scrolls to that item and makes it flash briefly, on the pages that support it, such as task lists.

## Copy for Claude

To point Claude at something you're looking at, use the **Copy for Claude** button (the sparkle icon). It appears in Companion Mode on:

- task windows
- project rows
- file previews
- orchestration run headers

![A task window in Companion Mode with the Copy for Claude sparkle button highlighted next to the copy-link button](/docs/images/companion-mode/copy-for-claude@2x.webp "Copy for Claude, at the top of a task window")

It copies a short link with the record's title and number, for example:

```
[Quarterly report (#4512)](https://app.portablemind.ai/app/task/4512)
```

Paste it into Claude's chat. Claude sees which record you mean, and you see a link you can click.

Outside Companion Mode the button is hidden; the usual copy-link buttons still work there.

## Turn it off

Do any of these:

- Click the **Exit companion mode** icon in the header.
- Choose **More → Exit companion mode**.
- Add `?companion=0` to any Portablemind address.

The app goes back to its normal layout for your screen size.
