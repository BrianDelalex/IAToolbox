# D23: Agent identity in commits

- **Date:** 2026-12-02
- **Decision:**
  - All agents use the GitHub account of the repository owner and the e-mail address of the owner.
  - Each agent uses its own author name in its commits (`git commit --author`). Example: `Rédacteur (agent)`.
- **Reason:** One account is sufficient. The author name shows which agent wrote each commit (`git log`).
