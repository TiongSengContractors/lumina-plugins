---
name: delete
description: Remove a Lumina Memo lesson from a project after the user confirms. People can delete lessons they saved; administrators can delete any. Use when the user asks to delete, remove, retire or revoke a lesson that is wrong or no longer applies.
argument-hint: "<memory-id or description>"
---

Remove one lesson from the project. People can delete the lessons they saved themselves; administrators can delete any lesson. It disappears from search and listings for everyone, and is kept in the project's history, where an administrator can still see it in the Lumina Memo admin console.

1. If the `lumina-memo` MCP server has no `delete_memory` tool, say saving is not enabled on this service and stop.
2. Choose the project. Use the first of these that gives one: a project the user named; the project ID in the "Lumina Memo" section of the workspace instructions (`CLAUDE.md` or `AGENTS.md`); the `project_id` in `.lumina-memo.json` at the workspace root; when working in a Revit model, the project whose ID ends with that model's unique ID. Only if none of these gives a project, call `list_scopes` on the `lumina-memo` MCP server: use the only readable project if there is exactly one, or ask the user to choose. Do not guess project IDs.
3. Find the lesson. If the user gave a memory ID, call `get_memory`. Otherwise call `search_memories` or `list_memories` with their description (with `mine` set to true when they mean one of their own), and when more than one could be meant, show them and ask which. Never delete a lesson the user did not pick, and only one per confirmation.
4. Show the lesson's exact text, its ID and the project title, say that colleagues will no longer find it, and wait for the user to confirm.
5. Call `delete_memory` with the `project_id`, `id` and the `version` you read in step 3.
6. If the server says you can delete only lessons you saved, explain that someone else saved this one and an administrator can remove it. If it refuses for another permission reason, say the account may not save to this project. Do not retry either way. If it says the memory changed since it was read, show the current text and ask again.
7. Confirm it was removed.
