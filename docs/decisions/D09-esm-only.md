# D9: ESM only

- **Date:** 2026-11-30
- **Scope:** TypeScript projects only: TypeScript servers (D4) and libraries in `libraries/typescript/` (D2).
- **Decision:** The `package.json` of each TypeScript project contains `"type": "module"`. Do not use CommonJS.
- **Reason:** ESM is the format of the TypeScript MCP SDK.
