# D7: Node.js 26, the active LTS version

- **Date:** 2026-11-30
- **Scope:** TypeScript projects only: TypeScript servers (D4) and libraries in `libraries/typescript/` (D2).
- **Decision:**
  - All TypeScript projects use Node.js 26.
  - Set the version in two places: the `.nvmrc` file at the repository root (content: `26`) and the `engines` field of the root `package.json` (`"node": "26.x"`).
- **Reasons:**
  - All TypeScript projects use one version.
  - Node.js 26 is the active Long Term Support (LTS) version on 2026-11-30. It is LTS since 2026-10-28. Its support ends on 2029-04-30. An LTS version has a long support period.
  - Node.js 24 has been in maintenance since 2026-10-20.
