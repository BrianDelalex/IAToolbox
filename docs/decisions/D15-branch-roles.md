# D15: Branch roles

- **Date:** 2026-12-02
- **Decision:**
  - `main` is for releases only.
  - `develop` is the integration branch. Features are merged into `develop`.
  - `develop` is the default branch on GitHub.
- **Reason:** `main` always contains a released state. Work in progress stays on `develop`.
