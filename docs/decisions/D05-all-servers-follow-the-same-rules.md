# D5: All servers follow the same rules, in any language

- **Date:** 2026-11-30
- **Decision:** Each server must have:
  - A `README.md` that gives its purpose, its MCP tools, its configuration, and how to connect it to a client.
  - A `scripts/verify.sh` that compiles the server and runs the tests. The script fails as soon as one step fails.
  - A documented communication mode: stdio, HTTP, or both.
- **Reason:** The CI and the users treat all servers in the same way. They do not need to know the language of a server.
