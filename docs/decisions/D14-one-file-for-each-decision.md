# D14: One file for each decision

- **Date:** 2026-11-30
- **Decision:** The decisions are in `docs/decisions/`. Each decision has its own file, named `Dnn-<slug>.md`. The file `docs/decisions/README.md` contains the register rule and the index. This decision replaces the single file `docs/decisions.md`.
- **Reasons:**
  - Small files are easier to read and to change than one large file.
  - Each decision has its own git history.
  - A group section such as "D7 to D12" is no longer necessary.
