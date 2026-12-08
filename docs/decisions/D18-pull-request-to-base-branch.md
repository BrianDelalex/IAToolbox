# D18: Pull request to the base branch

- **Date:** 2026-12-02
- **Decision:**
  - A work branch goes back into its base branch only with a pull request. The base branch is `develop` in the normal case, or the feature branch for a sub-task (D16).
  - The description of the pull request always contains `Closes #<issue>`.
  - When the pull request goes to `develop`, GitHub closes the issue automatically at the merge.
  - When the pull request goes to a feature branch, GitHub does not close the issue. The orchestrator closes it after the merge (D16).
- **Reasons:**
  - All changes go through one review process.
  - GitHub closes an issue automatically only for a merge into the default branch (`develop`, D15).
