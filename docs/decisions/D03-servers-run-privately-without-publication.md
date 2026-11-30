# D3: Servers run privately, without publication

- **Date:** 2026-11-30
- **Decision:** An MCP client starts a server with its local path. For example: `node /path/IAToolbox/mcp-servers/<server>/dist/index.js`. Add a private registry (for example, GitHub Packages) only if a server must be installed on other machines.
- **Reason:** No distribution is needed for now. A server does not need to be published to be used.
