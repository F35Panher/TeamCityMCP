# TeamCity MCP Server

> A secure, modular [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for TeamCity — enabling AI agents and Copilot to interact with your CI/CD pipelines safely.

---

## Overview

This project implements an MCP server that exposes TeamCity operations as structured, AI-consumable tools. It is designed with a **security-first** philosophy: read-only by default, zero plaintext secrets, full input validation, and complete audit logging.

```
AI Agent / GitHub Copilot
        │
        │  MCP (JSON-RPC over stdio or HTTP/SSE)
        ▼
┌─────────────────────────────────┐
│        TeamCity MCP Server      │
│  Tools · Auth · RBAC · Logging  │
└────────────────┬────────────────┘
                 │  HTTPS / REST API v2
                 ▼
        TeamCity Server
```

---

## Features

### 🔍 Read Tools
| Tool | Description |
|---|---|
| `get_build_status` | Fetch status of a build by ID |
| `get_build_logs` | Retrieve or stream build logs |
| `list_projects` | List all accessible TeamCity projects |
| `list_build_configs` | List build configurations under a project |
| `get_test_results` | Retrieve test results for a build |
| `list_agents` | List available build agents |
| `get_queue` | Inspect the current build queue |

### ✏️ Write Tools _(disabled by default — require `ALLOW_WRITE=true`)_
| Tool | Description |
|---|---|
| `trigger_build` | Trigger a build configuration with optional parameter overrides |
| `cancel_build` | Stop or cancel a running / queued build |
| `set_build_parameter` | Override a build parameter value |

---

## Security

Security is not an afterthought — it is enforced at every layer.

### Authentication
- Bearer token loaded **exclusively** from the `TEAMCITY_TOKEN` environment variable
- Server fails immediately at startup if required environment variables are missing
- Token is **never** logged, returned in responses, or written to disk

### Authorization (RBAC)
- All write operations are **disabled by default**
- Set `ALLOW_WRITE=true` to explicitly opt-in to mutating tools
- Role separation: read-only vs. operator vs. admin

### Transport Security
- HTTPS enforced for all TeamCity API calls
- TLS certificate validation always enabled — `rejectUnauthorized: false` is **forbidden**
- IP allowlisting supported at the infrastructure level

### Secret Scanning
All code is scanned for secrets before every commit and in CI using **gitleaks**:

```bash
# Scan locally
gitleaks detect --source . --verbose

# Scan staged files only (pre-commit)
gitleaks protect --staged
```

CI enforcement via GitHub Actions:
```yaml
- name: Secret Scanning
  uses: gitleaks/gitleaks-action@v2
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### SBOM (Software Bill of Materials)
A CycloneDX SBOM is generated and committed at the project root after every dependency change:

```bash
npx @cyclonedx/cyclonedx-npm --output-file sbom.json
```

The `sbom.json` file provides a full inventory of all dependencies for supply-chain auditing.

### Trusted Registries Policy
- All npm packages sourced from `https://registry.npmjs.org` only
- GitHub Actions pinned to **full commit SHAs** — no floating tags
- No binaries fetched via `curl | bash`
- All dependencies pinned to exact versions (no `^` or `~` in production)

---

## Architecture

```
src/
├── index.ts              # Entry point
├── server.ts             # MCP server init + tool registration
├── config.ts             # Env var validation (fails fast)
│
├── tools/                # One file per MCP tool
│   ├── get-build-status.ts
│   ├── get-build-logs.ts
│   ├── list-projects.ts
│   ├── list-build-configs.ts
│   ├── get-test-results.ts
│   ├── list-agents.ts
│   ├── get-queue.ts
│   ├── trigger-build.ts      # write, guarded
│   ├── cancel-build.ts       # write, guarded
│   └── set-build-parameter.ts # write, guarded
│
├── teamcity/
│   ├── client.ts         # Axios + auth interceptor + secret masking
│   ├── builds.ts
│   ├── projects.ts
│   ├── agents.ts
│   └── types.ts
│
└── middleware/
    ├── logger.ts          # Structured JSON logging (pino)
    ├── rbac.ts            # Write-guard
    └── error-handler.ts   # Normalized error responses
```

### Technology Stack

| Concern | Choice |
|---|---|
| Language | TypeScript |
| MCP SDK | `@modelcontextprotocol/sdk` |
| HTTP client | `axios` |
| Schema validation | `zod` |
| Logging | `pino` (JSON structured) |
| Testing | `vitest` |
| Secret scanning | `gitleaks` |
| SBOM | `@cyclonedx/cyclonedx-npm` |

---

## Getting Started

### Prerequisites
- Node.js 20+
- A running TeamCity instance
- A TeamCity service account bearer token

### Installation

```bash
git clone https://github.com/your-org/teamcity-mcp-server.git
cd teamcity-mcp-server
npm install
```

### Configuration

```bash
cp .env.example .env
```

Edit `.env`:

```env
TEAMCITY_BASE_URL=https://teamcity.example.com
TEAMCITY_TOKEN=your-bearer-token

# Optional
ALLOW_WRITE=false
LOG_LEVEL=info
REQUEST_TIMEOUT_MS=10000
```

> ⚠️ `.env` is in `.gitignore` — never commit it.

### Build & Run

```bash
# Build
npm run build

# Start in stdio mode (for Copilot / Claude Desktop)
npm start

# Start in HTTP/SSE mode
MCP_TRANSPORT=http npm start
```

---

## Running Tests

```bash
# Unit tests
npm test

# Integration tests
npm run test:integration

# Generate SBOM after dependency changes
npx @cyclonedx/cyclonedx-npm --output-file sbom.json
```

---

## Connect to GitHub Copilot

Add to your MCP client config (e.g. `mcp.json`):

```json
{
  "mcpServers": {
    "teamcity": {
      "command": "node",
      "args": ["dist/index.js"],
      "env": {
        "TEAMCITY_BASE_URL": "https://teamcity.example.com",
        "TEAMCITY_TOKEN": "${TEAMCITY_TOKEN}"
      }
    }
  }
}
```

Then ask Copilot:
> "What is the status of build 1234 in TeamCity?"
> "Trigger the `MyApp_Build` configuration on branch `main`."

---

## CI/CD

The included GitHub Actions workflow runs on every push and pull request:

- ✅ Build & type-check
- ✅ Unit + integration tests
- ✅ Secret scanning (`gitleaks`)
- ✅ SBOM generation and artifact upload
- ✅ Dependency audit (`npm audit`)

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Run `gitleaks protect --staged` before committing
4. Ensure `npm test` passes
5. Regenerate `sbom.json` if dependencies changed
6. Open a pull request

See [`.copilot/INSTRUCTIONS.md`](.copilot/INSTRUCTIONS.md) for the full development guide.

---

## License

MIT — see [LICENSE](LICENSE) for details.
