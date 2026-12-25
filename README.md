<img src="nighthawk/.claude-plugin/icon.png" width="64" align="right" alt="Nighthawk Archive">

# Nighthawk Archive plugins

Public plugin sources for [Archive](https://archive.nighthawklabs.org).
This repository contains the `nighthawk` plugin for Claude Code and the
`chatgpt` Agent Plugins package for ChatGPT and compatible agents.

## Install

In Claude Code, add this marketplace and install the plugin:

```text
/plugin marketplace add realnighthawk/workspace-plugins
/plugin install nighthawk@nighthawk
```

Or install it from the Claude directory.

The plugin ships the `authoring` skill and seven domain guides (travel, project, build, research, study-lab, journal and operations) and connects to the Archive MCP
server over OAuth. Its tools can read and write workspaces, including creating
and deleting content, sending workspace chat messages, publishing pages as
public links, and changing workspace access. See
[nighthawk/README.md](nighthawk/README.md) for the complete capability,
privacy, support and self-hosting details.

### Waypoint

[Waypoint](https://waypoint.nighthawklabs.org) lets your agents use the devices you own. It is one package for every agent: a connection, and a skill
that says how to use it.

**Claude Code:**

```text
claude plugin marketplace add realnighthawk/workspace-plugins
claude plugin install waypoint@nighthawk
claude plugin install waypoint@nighthawk --config url=http://localhost:8100/hub/mcp   # your own Waypoint instead
```

**An agent that installs [Agent Plugins](https://agent-plugins.org):** the `waypoint` folder of this repository.

**Any other agent:** the connection and the skill, each with one command. They ask which of your agents to add it to.

```text
npx add-mcp https://api.nighthawklabs.org/mcp --name waypoint -g
npx skills add realnighthawk/workspace-plugins --skill waypoint -g
```

If your agent can't sign in by itself, give it this command as a local (stdio) MCP server. It opens the browser to sign in:

```text
npx -y mcp-remote https://api.nighthawklabs.org/mcp 3334 --client-metadata-url https://api.nighthawklabs.org/oauth/agent-client.json
```

## Repository layout

```text
.
├── .claude-plugin/marketplace.json   the nighthawk marketplace
├── LICENSE                           Apache-2.0
├── nighthawk/                        the Claude Code plugin bundle
│   ├── .claude-plugin/plugin.json
│   ├── .claude-plugin/               plugin icon and manifest
│   ├── .mcp.json
│   ├── README.md
│   ├── LICENSE
│   └── skills/                       shared authoring and domain guides
├── waypoint/                         Waypoint, for any agent
│   ├── plugin.json, mcp.json         Agent Plugins package
│   ├── .claude-plugin/, .mcp.json    the same for Claude Code
│   └── skills/                       shared by both
└── chatgpt/                          ChatGPT Agent Plugins package
    ├── plugin.json
    ├── mcp.json
    ├── assets/                       logo
    └── skills -> ../nighthawk/skills
```

When submitting a plugin bundle to the Claude directory, use repository
`realnighthawk/workspace-plugins` and plugin path `nighthawk`.
