# Lumina plugins

Plugins for Claude Code and Codex that connect to Lumina services at Tiong Seng Contractors. Add this repository as a marketplace once, then install the plugins you need. Each plugin has its own folder.

## memo

Shared project lessons from Lumina Memo. The plugin connects to the Lumina Memo MCP endpoint and adds twelve commands. You need a Lumina account with access to at least one project; without one, sign-in succeeds but the project list is empty.

| Command | What it does |
| --- | --- |
| `/memo:init [project]` | Links this workspace to a project by writing `.lumina-memo.json`. An administrator can create the project here if it does not exist yet. |
| `/memo:status` | Checks the connection and sign-in and shows the linked project. |
| `/memo:projects` | Lists the projects you can read. |
| `/memo:brief <task>` | Gathers the conventions that apply to a task before you start. |
| `/memo:search [project] <question>` | Searches one project's lessons. |
| `/memo:memory <memory-id>` | Shows one lesson with its source, version and attached files, and opens a file when you ask. |
| `/memo:list [mine] [topic] [words]` | Lists a project's current lessons grouped by topic, or one topic, or only yours. |
| `/memo:check [what to check]` | Compares current work against the project's lessons. |
| `/memo:remember [topic:] <lesson>` | Saves a lesson to the project, with an optional topic, after you confirm the text. Offers to attach the files the lesson came from. |
| `/memo:attach <files…> [memory-id]` | Attaches local images or PDF drawings to a lesson you saved (or any, for an administrator), after you confirm the list. |
| `/memo:edit <lesson>` | Rewords one of your lessons, or removes, replaces or adds its files, after you confirm. Administrators can edit any. |
| `/memo:delete <lesson>` | Removes one of your lessons after you confirm. Administrators can remove any. |

`remember` works only when the Lumina Memo service has saving enabled and your account may share to the project. Otherwise it reports that the service is read-only.

### Attached files

A lesson can carry up to 10 files: PNG, JPEG or WebP images up to 10 MB each, and PDFs (drawings) up to 50 MB each.

- **Attaching.** `attach`, `remember` and `edit` upload files from your computer, after you confirm the list. Name each file by its path. A picture pasted into the chat has no file to upload, so save it first.
- **Reading.** `memory` and `brief` name a lesson's files and open one when the task needs it. The file is fetched through a link that works once, for 60 seconds, read from a temporary folder and then deleted.
- **Removing and replacing.** `edit` removes a file for good, or replaces it by attaching the new file first and removing the old one after.
- **Photos.** Images are stored without their location, time and camera details.
- **Network.** Uploading and opening files run `curl`. If your client sandboxes the network, as Codex may, allow the command when asked.

These commands need attachments turned on in the Lumina Memo service; otherwise they say so. Files can also be viewed in the Lumina Memo web app.

## Who can do what

Access comes from your Lumina account's permissions for Lumina Memo. Ask a Lumina administrator to change them.

| Permission | What you can do |
| --- | --- |
| Access | Sign in and read every project, including the files attached to lessons. |
| Contribute | Also save lessons with `remember`, edit or delete the ones you saved, and attach files to them or remove their files. |
| Admin | Also create projects with `init`, and edit or delete anyone's lessons and their files. A deleted lesson stays in the project's history in the Lumina Memo admin console. |

A change of permission can take up to 15 minutes to reach the plugin.

## Install in Claude Code

```
/plugin marketplace add TiongSengContractors/lumina-plugins
```

```
/plugin install memo@lumina-tsc
```

Then:

1. Run `/mcp`, choose the `lumina-memo` server and sign in with your Lumina account.
2. Run `/memo:status` to confirm the connection.
3. Run `/memo:init` once in each workspace to link it to a project.

## Install in Codex

```
codex plugin marketplace add TiongSengContractors/lumina-plugins
```

```
codex plugin add memo@lumina-tsc
```

```
codex mcp login lumina-memo
```

Codex has skills rather than slash commands. Ask for one by name, for example "use the memo init skill".

## Without the plugin

Any MCP client can connect directly to `https://lumina-memo-rf7et.ondigitalocean.app/mcp`. In Claude desktop or claude.ai, add it under Settings → Connectors as a custom connector. You get the lookup tools without the commands.
