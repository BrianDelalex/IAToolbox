# D2: Shared code goes in `libraries/<language>/<name>/` at the repository root

- **Date:** 2026-11-30
- **Decision:**
  - Put shared code in `libraries/<language>/<name>/` at the repository root.
  - Put in a library only the code that at least two servers use. Do not extract code "just in case".
  - Each library has its own tests and its own `scripts/verify.sh`.
  - When a library changes, the continuous integration (CI) also verifies all the servers that use it.
- **Reasons:**
  - A library serves only the servers written in its language. This is the reason for the `<language>` level.
  - A library outside `mcp-servers/` lets D1 stay without exception.
  - These safeguards limit the coupling between servers.
