# Lumina plugins

Plugins for Claude Code and Codex that connect to Lumina services at Tiong Seng Contractors.

## lumina-tsc

Shared project lessons from Lumina Memo. The plugin connects to the Lumina Memo MCP endpoint and adds eight commands. You need a Lumina account with access to at least one project; without one, sign-in succeeds but the project list is empty.

| Command | What it does |
| --- | --- |
| `/lumina-tsc:init [project]` | Links this workspace to a project by writing `.lumina-memo.json`. |
| `/lumina-tsc:status` | Checks the connection and sign-in and shows the linked project. |
| `/lumina-tsc:projects` | Lists the projects you can read. |
| `/lumina-tsc:brief <task>` | Gathers the conventions that apply to a task before you start. |
| `/lumina-tsc:search [project] <question>` | Searches one project's lessons. |
| `/lumina-tsc:memory <memory-id>` | Shows one lesson with its source and version. |
| `/lumina-tsc:check [what to check]` | Compares current work against the project's lessons. |
| `/lumina-tsc:remember <lesson>` | Saves a lesson to the project after you confirm the text. |

`remember` works only when the Lumina Memo service has saving enabled and your account may share to the project. Otherwise it reports that the service is read-only.

## Install in Claude Code

```
/plugin marketplace add TiongSengContractors/lumina-plugins
```

```
/plugin install lumina-tsc@memo
```

Then:

1. Run `/mcp`, choose the `lumina-memo` server and sign in with your Lumina account.
2. Run `/lumina-tsc:status` to confirm the connection.
3. Run `/lumina-tsc:init` once in each workspace to link it to a project.

## Install in Codex

```
codex plugin marketplace add TiongSengContractors/lumina-plugins
```

```
codex plugin add lumina-tsc@memo
```

```
codex mcp login lumina-memo
```

Codex has skills rather than slash commands. Ask for one by name, for example "use the lumina-tsc init skill".

## Without the plugin

Any MCP client can connect directly to `https://lumina-memo-rf7et.ondigitalocean.app/mcp`. In Claude desktop or claude.ai, add it under Settings → Connectors as a custom connector. You get the lookup tools without the commands.
