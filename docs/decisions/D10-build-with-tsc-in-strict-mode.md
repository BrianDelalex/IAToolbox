# D10: Build with `tsc` in strict mode

- **Date:** 2026-11-30
- **Scope:** TypeScript projects only: TypeScript servers (D4) and libraries in `libraries/typescript/` (D2).
- **Decision:**
  - A `tsconfig.base.json` file at the repository root contains the common configuration. In this file, `strict` is enabled.
  - The `tsconfig.json` of each project extends this file.
  - Build with `tsc`. Do not use a bundler. The output goes in the `dist/` folder of the project.
- **Reasons:**
  - This setup is simple.
  - The output matches the start command in D3 (`node .../dist/index.js`).
