# Diagram Buddy

A Claude Code plugin that turns code, systems and ideas into draw.io diagrams. It bundles the official draw.io MCP server ([`@drawio/mcp`](https://github.com/jgraph/drawio-mcp)) and a skill that tells Claude how to make diagrams that are easy to read.

## Requirements

- [Claude Code](https://claude.com/claude-code) with plugin support (the `/plugin` command)
- [Node.js](https://nodejs.org) 18 or later, because the MCP server runs with `npx`
- Access to this repository. It is private, so ask the owner to add you as a collaborator. Your git login must be able to clone it (`gh auth login` is the easiest way).

## Install

Run these inside Claude Code:

```
/plugin marketplace add aaqibkhorasi/diagram-buddy
/plugin install diagram-buddy@diagram-buddy
```

Restart Claude Code so the `drawio` MCP server connects. To check, run `/mcp`; `drawio` should be in the list.

## Use

Run the command:

```
/diagram-buddy:diagram <what to diagram> [type: flowchart|sequence|er|architecture|state]
```

Examples:

```
/diagram-buddy:diagram src/auth/ as a sequence diagram
/diagram-buddy:diagram our checkout flow, flowchart
```

Or just ask in plain language, for example "diagram how this module works" or "draw an ER diagram of these models". The skill starts on its own when you ask for a diagram.

The diagram opens in the draw.io editor in your browser. From there you can edit it, export it as PNG, SVG or PDF, or save it as a `.drawio` file.

## Update

Pull the latest version:

```
/plugin marketplace update diagram-buddy
```

Then restart Claude Code.

## How it is built

```
diagram-buddy/
├── .claude-plugin/marketplace.json        # marketplace: lists the plugins in this repo
└── plugins/diagram-buddy/
    ├── .claude-plugin/plugin.json         # plugin manifest: name, version, author
    ├── .mcp.json                          # starts the draw.io MCP server (npx @drawio/mcp)
    ├── commands/diagram.md                # the /diagram-buddy:diagram command
    └── skills/diagram-buddy/SKILL.md      # how Claude plans, lays out and opens diagrams
```

How a request flows through it:

1. `/diagram-buddy:diagram <subject>` passes your text to the **diagram-buddy skill**.
2. The skill reads the relevant code, picks a diagram type, and picks a tool (Mermaid, XML or CSV).
3. It calls the **draw.io MCP tools** (`open_drawio_mermaid`, `open_drawio_xml`, `open_drawio_csv`, `search_shapes`).
4. The diagram opens in the **draw.io editor**.

## Build your own

To make your own version, copy the structure above:

- Change `name` and `author` in `plugin.json` and `marketplace.json`.
- Edit `SKILL.md` to change how diagrams are made. Keep the `name` and `description` lines at the top. The description is what Claude uses to decide when to start the skill.
- Install it from a local folder with `/plugin marketplace add /path/to/your-folder`.

## Security and privacy

- **The MCP server is official.** It is published on npm by draw.io (jgraph) under the Apache-2.0 license. It is pinned to a tested version in `.mcp.json` (`@drawio/mcp@1.10.0`) so an unexpected new release cannot run automatically. To upgrade, change the version number there.
- **Diagrams open on app.diagrams.net.** The diagram content is stored in the part of the link after `#`, which browsers do not send to the server, but the diagram is still shown on draw.io's website. Keep this in mind for confidential code.
- **There are no secrets in this repo.** It contains only JSON and Markdown.
