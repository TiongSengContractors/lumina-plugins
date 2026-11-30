---
name: status
description: Check that the Lumina Memo connection and sign-in work, and show the linked project and readable projects. Use when Lumina Memo commands fail, after installing the plugin, or when the user asks whether Lumina Memo is connected.
---

Report whether Lumina Memo is usable from this workspace.

1. Call `list_scopes` on the `lumina-memo` MCP server.
   - If the server or tool is not available, say the plugin's MCP server is not connected and that the user should enable it and sign in.
   - If the call is rejected for authorization, say the sign-in has expired or lacks the `memo.read` scope.
2. Read the "Lumina Memo" section of the workspace instructions (`CLAUDE.md` or `AGENTS.md`) and `.lumina-memo.json` at the workspace root, if they exist. If they name different projects, say so.
3. Report, in a few lines:
   - Connection: working or not, with the reason.
   - Linked project: its title and ID, or that the workspace is not linked and `init` sets it up. If the linked project is not in the readable list, say access to it has been removed.
   - Readable projects: how many, and their titles.
   - Saving lessons: available if the server offers an `add_memory` tool, otherwise read-only.

Do not print tokens or other credentials.
