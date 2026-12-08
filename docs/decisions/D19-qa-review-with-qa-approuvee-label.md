# D19: QA review with the `qa-approuvee` label

- **Date:** 2026-12-02
- **Decision:**
  - The QA agent reviews each pull request to `develop` and each pull request to a feature branch (D16).
  - When the review is good, the QA agent adds the label `qa-approuvee` to the pull request.
  - Each new commit pushed to the pull request removes the label. The QA agent reviews the pull request again before it adds the label again.
- **Reason:** All agents use one GitHub account (D23). GitHub does not let an account approve its own pull request. A label is a review signal that works with one account.
