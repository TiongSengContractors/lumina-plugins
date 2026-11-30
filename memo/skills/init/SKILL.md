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

5. Record the project in the workspace's agent instructions file, so every later conversation knows which project to read without listing projects: `CLAUDE.md` for Claude Code, `AGENTS.md` for Codex, at the workspace root. Create the file if it does not exist. If it already has a `## Lumina Memo` section, replace that section; otherwise append it. Use exactly this, with the values from step 4:

   ```
   ## Lumina Memo
   This workspace uses the Lumina Memo project "<project title>" (project ID `<project_id>`).
   When a task depends on this project's conventions, look them up in Lumina Memo with that project ID.
   Save, edit or delete memories only when the user asks.
   ```

   Tell the user you added it and that they can commit it so colleagues get the same link. Leave everything else in the file untouched.

6. Report the linked project and list the commands now available: `brief`, `search`, `check`, `memory`, `remember`, `status`.

The file holds no credentials and can be committed so colleagues share the link.

## Creating a project

Only when the project the user wants does not exist yet. Never ask the user for a project ID: it is either the Revit model's own unique ID or assigned by the server.

1. If the `lumina-memo` MCP server has no `create_project` tool, say that projects are created by a Lumina Memo administrator in the admin console, and stop.
2. Work out whether this is for a Revit model. If a Revit tool available in this session reports the open model's unique ID (for example a project-information or document tool), use that ID; do not invent or reformat one. If no such tool is available, there is no model ID and the server will assign one.
3. Look in the list from step 1 for a project already tied to this model: one whose project ID ends with the model's ID. If there is one, link to it (continue from step 3 above) instead of creating another. Also look for a project that is probably the same one under a slightly different name, and ask about it before creating a near-duplicate.
4. Propose a name: the Revit project name when there is one, otherwise what the user called it. Show the name, say whether it will be tied to the open Revit model, and that everyone in the company will be able to read it. Wait for the user to confirm or change the name. Never create a project the user did not ask for.
5. Call `create_project` with the confirmed `title`, and `id` only when you have the model's unique ID from step 2.
6. If the server answers that only an administrator can create projects, say so and that an administrator can create it for them; do not retry. If it answers that the project already exists, call `list_scopes` again and offer to link to that project.
7. Continue from step 3 above, using the `project_id` and `title` the server returned.
