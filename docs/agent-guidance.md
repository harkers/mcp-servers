<!-- Repo-specific agent guidance. AGENTS.md is managed by repo-standards and cannot carry it, so it lives here. Restored verbatim from the checkout's earlier local AGENTS.md. -->

# Repository guidance

- This repository documents local MCP server setups; it does not contain the upstream GitHub server implementation or a project build/test suite.
- GitHub server setup and Goose `stdio` configuration are documented in `README.md` and `SERVER_GITHUB.md`; runtime requires Node.js ≥18 and Goose ≥1.40.
- To run the GitHub server locally: `GITHUB_TOKEN=… npx @modelcontextprotocol/server-github`. Keep real PATs out of repository files; use environment/secrets configuration.
- No repo-defined build, lint, typecheck, or test commands are present. Verify documentation/config edits against the relevant setup guide instead.
