# Zoom for Antigravity

Schedule Zoom meetings, search your Zoom content, and turn transcripts and summaries into action
items, docs, and Zoom Workflows automations.

## What you can do

- **Meetings:** start, schedule, change, or delete Zoom meetings, and use in-meeting controls for a
  live meeting you host.
- **Search and answers:** search meetings, transcripts, summaries, Team Chat, Docs, and My Notes,
  plus third-party apps connected through Zoom, or ask a question and get an answer with citations.
- **Recordings and My Notes:** read transcripts, summaries, and next steps, and turn them into
  action items.
- **Docs and Sheets:** read and create Zoom Docs, Paper docs, and spreadsheets, and manage who a doc
  is shared with.
- **Zoom Workflows:** build, test, deploy, and inspect automations such as emailing a summary
  after each meeting.

What is available depends on your Zoom plan, your admin's settings, and the permissions you approve.
Some workflows need a ZoomMate license and use credits.

## Get started

1. Install the plugin in Antigravity.
2. Open the plugin's `zoom` MCP server and sign in with your Zoom account.
3. Start a new conversation and try one of these:
   - "Help me get started"
   - "Find my latest meeting and show the key moments from the transcript"
   - "Show me how My Notes turns a meeting into action items"

"Help me get started" also offers a fictional sample meeting that does not search your account.

## Included skills

| Skill | Purpose |
|---|---|
| `zoom-onboarding` | Guided first task, with a fictional sample meeting |
| `zoom-search` | Search and questions across Zoom and connected apps |
| `zoom-flagship-mcp` | Meeting actions, recordings, My Notes, and documents |
| `zoom-workflows` | Build, run, and inspect Zoom Workflows |

The `Workflow/` folder holds supporting files for `zoom-workflows`. The Zoom Zodiac card is for
entertainment and ends with a "Powered by Zoom AI Workflows" line.

## Requirements

- A Zoom account.
- Python 3.9 or newer for building workflows. The optional Zoom Zodiac card also uses Pillow. If
  Pillow is missing, version 13.0.0 is downloaded from PyPI into a temporary environment, which
  needs Python 3.11 or newer.

## Actions that change data

Some requests change your Zoom account:

- Creating, changing, or deleting meetings, and controlling a live meeting
- Creating docs and spreadsheets, and changing who can access a doc
- Deploying, running, or turning off workflows, which can send messages or update connected apps

A meeting you ask for is created without a second confirmation, so check the details in your
request. Review Antigravity's permission settings for the plugin if you want to approve actions
before they run.

## Data and permissions

The plugin connects to Zoom at `https://mcp.zoom.us/mcp/zoom/streamable` using OAuth. Antigravity
manages the sign-in, and the plugin's skills never ask for your password or tokens. Zoom content
you retrieve is shared with Antigravity to answer your request. Deployed workflows keep running in
your Zoom account until you turn them off.

See the [Zoom Privacy Statement](https://www.zoom.com/en/trust/privacy/privacy-statement/).

## Troubleshooting

- **"Access token is required" or "Unauthorized":** sign in to the `zoom` MCP server again, then
  start a new conversation.
- **A feature is missing:** ask your Zoom admin whether it is enabled for your account.

For more help, visit [Zoom Support](https://support.zoom.com/).

## Building with Zoom

This plugin is for using Zoom. To build with Zoom APIs, SDKs, or webhooks, see
[Zoom's developer skills](https://github.com/zoom/skills).

## License

MIT. See [LICENSE](LICENSE).
