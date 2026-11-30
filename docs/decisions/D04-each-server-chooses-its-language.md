# D4: Each server chooses its language, TypeScript by default

- **Date:** 2026-11-30
- **Decision:** Each server chooses its language. The default language is TypeScript. A server in another language explains this choice in its README. For example: a library specific to an ecosystem, performance, or reuse of existing code.
- **Reasons:**
  - The servers are independent. A server can even change its language.
  - TypeScript has the reference MCP SDK. This SDK receives the new protocol features first.
