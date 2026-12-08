# D20: Merge by the orchestrator

- **Date:** 2026-12-02
- **Decision:**
  - The orchestrator merges the pull request with a squash merge. Each pull request gives one commit. Exception: a feature branch goes into `develop` with a merge commit, not a squash (D16).
  - Before the merge, the orchestrator checks all these conditions:
    1. The label `qa-approuvee` is on the pull request.
    2. The label was added after the last push to the branch of the pull request. The orchestrator uses the push time that GitHub records (activity API, `repos/<owner>/<repo>/activity`). It does not use the commit date.
    3. The CI is green, when the CI exists.
  - If one condition is false, the orchestrator does not merge.
- **Reasons:**
  - The squash merge gives one commit for each issue.
  - The date of a commit comes from the machine that creates it, not from the time of the push. A commit created before the label but pushed after it can look older than the label.
  - GitHub cannot require a label. The orchestrator makes sure that the QA review is done.
