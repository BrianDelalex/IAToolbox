# D21: Release

- **Date:** 2026-12-02
- **Decision:**
  - A release is a pull request from `develop` to `main`. It is merged with a merge commit.
  - After the merge, add a SemVer tag `vX.Y.Z` on `main`.
- **Reason:** `main` keeps one merge commit for each release, and the tag identifies the version.
