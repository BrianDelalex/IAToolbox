# D13: Content of `scripts/verify.sh` for a TypeScript project (replaces D12)

- **Date:** 2026-11-30
- **Scope:** TypeScript projects only: TypeScript servers (D4) and libraries in `libraries/typescript/` (D2).
- **Decision:**
  - The `package.json` of each TypeScript project has a `build` script. This script calls `tsc`. The output goes in the `dist/` folder (D10).
  - The `scripts/verify.sh` script runs these steps in this order. It stops at the first failure (D5).
    1. `npm ci`
    2. `tsc --noEmit`
    3. `vitest run`
    4. `npm run build`
- **Reasons:**
  - D12 gave no command for the build step.
  - One command name (`npm run build`) in all projects makes the scripts identical and predictable.
