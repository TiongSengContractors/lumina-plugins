---
name: init
description: Link the current workspace to a Lumina Memo project so the other Lumina Memo commands know which project to use. Use when the user wants to set up, connect or initialise Lumina Memo for this repository or folder.
argument-hint: "[project]"
---

Link this workspace to one Lumina Memo project. The text the user gave with this command may name the project.

1. Call `list_scopes` on the `lumina-memo` MCP server. If it fails with an authorization error, tell the user to sign in to the `lumina-memo` MCP server and stop. If the list is empty, say an administrator must grant access and stop.
2. Choose the project. Match a name the user gave against titles and project IDs; otherwise show the titles and ask. Never pick one silently when several are readable.
3. If `.lumina-memo.json` already exists at the workspace root, show its current project and ask before replacing it.
4. Write `.lumina-memo.json` at the workspace root with exactly these fields, taken from the `list_scopes` result:

   ```json
   {
     "project_id": "org/<org>/project/<project>",
     "title": "<project title>"
   }
   ```

5. Ask whether to add a short note to the workspace's agent instructions file (`CLAUDE.md` for Claude Code, `AGENTS.md` for Codex). Only if the user agrees, append:

   ```
   ## Lumina Memo
   This workspace is linked to the Lumina Memo project in `.lumina-memo.json`.
   Check the project's shared conventions with the lumina-tsc `brief` command before starting work.
   ```

6. Report the linked project and list the commands now available: `brief`, `search`, `check`, `memory`, `remember`, `status`.

The file holds no credentials and can be committed so colleagues share the link.
