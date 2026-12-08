# D16: Work branches

- **Date:** 2026-12-02
- **Decision:**
  - Normal case:
    - Each issue has its own branch. The branch starts from `develop`. Its pull request goes to `develop`.
    - The branch name is `<type>/<issue>-<short-name>`. Example: `feature/1-typescript-base`.
    - The allowed types are `feature`, `fix`, `docs`, `chore`, `refactor`, `test` and `ci`.
  - Large feature (too large for one issue):
    - The feature has a parent issue. Each sub-task has its own issue.
    - The feature branch is `feature/<parent-issue>-<short-name>`. Example: `feature/10-server-x`. It starts from `develop`.
    - Each sub-task branch uses the normal name format. It starts from the feature branch. Its pull request goes to the feature branch.
    - A sub-task pull request follows the same review and merge rules as a pull request to `develop`: QA label (D19), squash merge by the orchestrator after the checks (D20).
    - GitHub closes an issue automatically only for a merge into the default branch. So the orchestrator closes the sub-task issue immediately after the merge into the feature branch.
    - Update the feature branch with `develop` only in these two cases:
      1. To remove conflicts before the merge of the feature branch into `develop`.
      2. To get a change from `develop` that the feature needs, or that can have an effect on the feature.
    - To update, merge `develop` into the feature branch. Do not rebase. The merge commit message follows Conventional Commits (D17). Example: `chore: merge develop into feature/10-server-x`.
    - When the full feature is finished, the owner of the parent issue opens the pull request from the feature branch to `develop` (D24), with `Closes #<parent-issue>`. The QA agent reviews it (D19). The orchestrator merges it with a merge commit, not a squash (exception to D20). The merge commit title is the pull request title (D17).
- **Reasons:**
  - The issue number links each branch to its issue.
  - The types match the Conventional Commits types (D17). The branch type `feature` matches the commit type `feat`.
  - A large feature stays out of `develop` until it is complete.
  - Each sub-task is already one squashed commit in the feature branch. A merge commit keeps one commit for each sub-task in `develop`.
  - Multiple agents share the feature branch. A rebase changes their history.
