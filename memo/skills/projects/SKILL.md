---
name: projects
description: List the Lumina Memo projects this account can read. Use when the user asks which projects have shared lessons, or before a search when no project has been chosen.
---

List the projects the user can read in Lumina Memo.

1. Call the `list_scopes` tool on the `lumina-memo` MCP server. It takes no arguments.
2. Show the result as a short table of title and project ID, sorted by title.
3. If the list is empty, say the account has no readable projects and that an administrator grants access. Do not guess project IDs.

The server is read-only. If the call fails with an authorization error, tell the user to sign in to the `lumina-memo` MCP server and stop.
