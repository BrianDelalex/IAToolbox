# D22: Branch protection

- **Date:** 2026-12-02
- **Decision:**
  - `main` and `develop` are protected on GitHub.
  - A direct push to these branches is not allowed. A pull request is mandatory.
  - When the CI exists, a green CI is mandatory before a merge.
- **Reason:** All changes go through the review process (D18 to D21). The repository is public, so branch protection is available.
