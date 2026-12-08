# Claude Companion Mode

Companion Mode is a compact layout of Portablemind made to sit next to Claude, in a narrow browser pane such as the one built into Claude Desktop. Claude is your assistant in the chat; Portablemind shows the live workspace beside it.

## What it's for

Once Claude is [connected to your workspace over MCP](mcp-connections.md), it can read and update your tasks, projects, files, memories, orchestrations and channels. Companion Mode lets you watch that work happen and act on it yourself, right next to the chat:

- **See what Claude did.** When Claude creates or changes something, open it in the pane and check it.
- **Act on it.** Edit the task, approve the run, or reply in the channel without leaving the conversation.
- **Hand it back.** Copy any record into the chat so Claude knows exactly which one you mean.

The pane leaves out what you don't need there. The built-in AI Assistant and the command palette are hidden, because Claude is already your assistant, and the desktop sidebars give way to a row of tabs that fits a narrow window.

## Turn it on

Open any Portablemind address with `?companion=1` (or `?surface=claude`) added to it:

```
https://app.portablemind.ai/app?companion=1
```

On the compact layout, you can also choose **More → Companion mode**.

Opening `/app?companion=1` takes you straight to your tasks.

### It stays on for your session

Companion Mode is remembered for the browser tab you turned it on in. Moving around the app, opening links Claude gives you, and signing in (including with Google) all keep you in Companion Mode, and after sign-in you land on the record the link pointed to. A new tab starts in the normal layout.

## Getting around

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
