<img src=".claude-plugin/icon.png" width="64" align="right" alt="Nighthawk Archive">

# Nighthawk Archive

Claude Code plugin for an [Archive](https://archive.nighthawklabs.org) workspace.
It includes the `authoring` skill and seven domain guides (travel, project, build, research, study-lab, journal and operations) and connects to the Archive MCP
server at `https://api.nighthawklabs.org/archive/mcp`. A self-hosted deployment
can be configured with its own HTTPS `/mcp` URL.

## Domain skills

Use the relevant guide with the shared authoring contract. The examples
below double as review prompts for a disposable workspace.

| Skill | Example request | Check |
|---|---|---|
| `travel` | Move the ferry on my Archive layover itinerary 20 minutes later. | Existing map keeps its pins; check the next transfer and flight buffer. |
| `project` | Give my Archive project a demo walkthrough. | Reach the frames from the overview without duplicating issues. |
| `build` | Update my Archive bed plans for a wider mattress. | Trace affected cuts and joints, keeping matching diagram pins. |
| `research` | Compare platform permissions in Archive. | Trace a claim to a versioned source; preserve unknowns. |
| `study-lab` | Build a beginner study lab on SQL joins in Archive. | Trace a row through a diagram, try a new example and find flashcards after each chapter. |
| `journal` | Make a year in review from my Archive diary. | Link highlights to originals; prose alone needs no invented metrics. |
| `operations` | Show which clusters in my Archive rollout are blocked. | Filters by phase and state edit no record; the blocked count matches its drill-down. |

## Install

Install the plugin from the Claude directory, or in Claude Code add the
marketplace and install `nighthawk`:

```text
/plugin marketplace add realnighthawk/workspace-plugins
/plugin install nighthawk@nighthawk
```

The plugin connects to Archive cloud at
`https://api.nighthawklabs.org/archive/mcp`. On first use, Claude Code
discovers Archive's OAuth metadata and opens the browser to sign in with your
Archive account. The plugin stores no token itself and reads no credential
files.

## What the Archive server can change

The `archive` server acts with the permissions of the workspace account you
connect. Its tools can:

- **Read content:** list workspaces, search pages and records, read pages,
  tables, provider sources, revisions and files.
- **Write and delete content:** create, edit, move, archive and restore pages,
  blocks, table records, views and other layout items. They can delete blocks
  and table field values, remove a table field, replace a file's bytes, and
  upload files. There is no tool to delete a workspace or account.
- **Send messages:** post to workspace chat as the signed-in account, and mark
  chat messages and notifications as read.
- **Publish and share:** publish a page as a live public link and revoke that
  link. Published content is visible outside the workspace until revoked.
- **Change access:** workspace owners can create and revoke invitations,
  approve or decline join requests, change a member's role, remove a member,
  and transfer ownership. Any member can accept an invitation or leave a
  workspace.
- **Not move money:** the server makes no payments, transfers no funds, and
  has no billing tools.

Every write uses the workspace's version checks. A stale write is rejected
with a conflict instead of overwriting a newer change.

## Data, privacy and support

Archive stores the content you put in your workspaces and processes requests
from the connected agent as your signed-in account. See the
[privacy policy](https://archive.nighthawklabs.org/privacy.html), the
[terms of service](https://archive.nighthawklabs.org/terms.html), and the
[support page](https://archive.nighthawklabs.org/support.html) for setup help,
troubleshooting, data requests and contact details.

## Self-hosted deployments

The published plugin bundle is fixed to Archive cloud. For a self-hosted
deployment, add its HTTPS `/mcp` endpoint directly as a custom connector in
Claude (or with `claude mcp add` in Claude Code) and use your deployment's
OIDC sign-in and client ID `https://<your-api>/oauth/workspace-client.json`.
