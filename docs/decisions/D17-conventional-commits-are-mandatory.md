# D17: Conventional Commits are mandatory

- **Date:** 2026-12-02
- **Decision:**
  - Each commit message follows Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, `ci:`).
  - The title of a pull request also follows Conventional Commits. The squash merge (D20) uses this title as the commit message.
- **Reason:** One format for the whole history makes the history easy to read and to filter.
