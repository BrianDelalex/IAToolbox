# Decision register

This folder contains the decisions about the IAToolbox repository. Each decision has its own file.

## Rule

- A decision number is never reused.
- When a decision changes, add a new decision. The new decision replaces the old decision.
- Do not delete the old decision. Mark it as superseded. Write which decision replaces it.
- Each decision is in its own file: `Dnn-<slug>.md`.

## How to add a decision

1. Take the next number. Write it on two digits in the file name (for example, `D15`).
2. Create the file `Dnn-<slug>.md` in this folder.
3. Add one line to the index below.

## Index

| Number | Title | Status |
| ------ | ----- | ------ |
| D1 | [One folder for each MCP server](D01-one-folder-for-each-mcp-server.md) | Active |
| D2 | [Shared code goes in `libraries/<language>/<name>/` at the repository root](D02-shared-code-goes-in-libraries.md) | Active |
| D3 | [Servers run privately, without publication](D03-servers-run-privately-without-publication.md) | Active |
| D4 | [Each server chooses its language, TypeScript by default](D04-each-server-chooses-its-language.md) | Active |
| D5 | [All servers follow the same rules, in any language](D05-all-servers-follow-the-same-rules.md) | Active |
| D6 | [All documentation is in English (STE-100)](D06-all-documentation-is-in-english.md) | Active |
| D7 | [Node.js 26, the active LTS version](D07-nodejs-26-the-active-lts-version.md) | Active |
| D8 | [npm with workspaces, explicit list](D08-npm-with-workspaces-explicit-list.md) | Active |
| D9 | [ESM only](D09-esm-only.md) | Active |
| D10 | [Build with `tsc` in strict mode](D10-build-with-tsc-in-strict-mode.md) | Active |
| D11 | [Tests with Vitest](D11-tests-with-vitest.md) | Active |
| D12 | [Content of `scripts/verify.sh` for a TypeScript project](D12-verify-script-content-typescript-project.md) | Superseded by D13 |
| D13 | [Content of `scripts/verify.sh` for a TypeScript project (replaces D12)](D13-verify-script-content-typescript-project.md) | Active |
| D14 | [One file for each decision](D14-one-file-for-each-decision.md) | Active |
| D15 | [Branch roles](D15-branch-roles.md) | Active |
| D16 | [Work branches](D16-work-branches.md) | Active |
| D17 | [Conventional Commits are mandatory](D17-conventional-commits-are-mandatory.md) | Active |
| D18 | [Pull request to `develop`](D18-pull-request-to-develop.md) | Active |
| D19 | [QA review with the `qa-approuvee` label](D19-qa-review-with-qa-approuvee-label.md) | Active |
| D20 | [Merge into `develop` by the orchestrator](D20-merge-into-develop-by-orchestrator.md) | Active |
| D21 | [Release](D21-release.md) | Active |
| D22 | [Branch protection](D22-branch-protection.md) | Active |
| D23 | [Agent identity in commits](D23-agent-identity-in-commits.md) | Active |
| D24 | [The person who does the issue opens the pull request](D24-issue-owner-opens-pull-request.md) | Active |
