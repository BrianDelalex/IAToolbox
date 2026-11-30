# D8: npm with workspaces, explicit list

- **Date:** 2026-11-30
- **Scope:** TypeScript projects only: TypeScript servers (D4) and libraries in `libraries/typescript/` (D2).
- **Decision:**
  - The package manager is npm.
  - The root `package.json` declares npm workspaces. There is one `package-lock.json`, at the repository root.
  - The workspace list is explicit. It contains `libraries/typescript/*` and each TypeScript server, named one by one (for example, `mcp-servers/<server>`). Do not use the pattern `mcp-servers/*`.
- **Reasons:**
  - The servers use the libraries locally, without publication (D2, D3).
  - The pattern `mcp-servers/*` includes the servers in other languages (D4). These servers have no `package.json`. This breaks the workspace.
