# D12: Content of `scripts/verify.sh` for a TypeScript project

- **Date:** 2026-11-30
- **Status:** Superseded by D13.
- **Scope:** TypeScript projects only: TypeScript servers (D4) and libraries in `libraries/typescript/` (D2).
- **Decision:** The script runs these steps in this order. It stops at the first failure (D5).
  1. `npm ci`: installs the dependencies from the root `package-lock.json`.
  2. `tsc --noEmit`: checks the types.
  3. `vitest run`: runs the tests.
  4. Build to `dist/`.
- **Reason:** This decision applies D5 to TypeScript projects. It uses the tools from D8, D10, and D11.
