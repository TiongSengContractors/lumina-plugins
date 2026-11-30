---
name: init
description: Link the current workspace to a Lumina Memo project so the other Lumina Memo commands know which project to use, creating the project first if an administrator asks for one that does not exist. Use when the user wants to set up, connect or initialise Lumina Memo for this repository or folder, or to start a new Lumina Memo project.
argument-hint: "[project]"
---

Link this workspace to one Lumina Memo project. The text the user gave with this command may name the project.

1. Call `list_scopes` on the `lumina-memo` MCP server. If it fails with an authorization error, tell the user to sign in to the `lumina-memo` MCP server and stop. Keep the list for the next step.
2. Choose the project. Match a name the user gave against titles and project IDs; otherwise show the titles and ask. Never pick one silently when several are readable. If the user named a project that is not in the list, or the list is empty, go to "Creating a project" below instead of guessing.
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
   Check the project's shared conventions with the memo `brief` command before starting work.
   ```

6. Report the linked project and list the commands now available: `brief`, `search`, `check`, `memory`, `remember`, `status`.

The file holds no credentials and can be committed so colleagues share the link.

## Creating a project

Only when the project the user wants does not exist yet.

1. If the `lumina-memo` MCP server has no `create_project` tool, say that projects are created by a Lumina Memo administrator in the admin console, and stop.
2. Check the list from step 1 for a project that is probably the same one under a slightly different name, and ask about it before creating a near-duplicate.
3. Propose a name and an ID. The name is what people see. The ID is lowercase letters, numbers and hyphens, starts with a letter or number, is at most 63 characters, and is derived from the name without accents, for example "Bến Cảng Harbour 2" becomes `ben-cang-harbour-2`.
4. Show both and say that the ID is permanent and that everyone in the company will be able to read the project. Wait for the user to confirm or change them. Never create a project the user did not ask for.
5. Call `create_project` with the confirmed `id` and `title`.
6. If the server answers that only an administrator can create projects, say so and that an administrator can create it for them; do not retry. If it answers that the ID already exists, call `list_scopes` again and offer to link to that project.
7. Continue from step 3 above, using the `project_id` and `title` the server returned.
