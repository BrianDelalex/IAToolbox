# D16: Work branches

- **Date:** 2026-12-02
- **Decision:**
  - Each issue has its own branch. The branch starts from `develop`.
  - The branch name is `<type>/<issue>-<short-name>`. Example: `feature/1-typescript-base`.
  - The allowed types are `feature`, `fix`, `docs`, `chore`, `refactor`, `test` and `ci`.
- **Reasons:**
  - The issue number links the branch to its issue.
  - The types match the Conventional Commits types (D17). The branch type `feature` matches the commit type `feat`.
