# Workspace Filesystem MCP (`filesystem-workspace`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-mcp-7c3aed.svg)](https://marketplace.ostrojs.com/mcp/filesystem-workspace)
[![Category](https://img.shields.io/badge/Category-filesystem-f59e0b.svg)](https://marketplace.ostrojs.com/mcp/filesystem-workspace)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/mcp/filesystem-workspace)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fmcp-1f2937.svg)](https://github.com/OstroCowork/filesystem-workspace)

Sandboxed Model Context Protocol filesystem server scoped to the active project directory.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`mcp.json`](./mcp.json) | Canonical MCP server manifest, `stdio` launch configuration, and repository metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Server Configuration

- **Extension Type:** `mcp` (`filesystem`)
- **Publisher Tier:** `official_default` · **Audience:** `agent_callable` · **Removable:** `true`
- **Transport:** `stdio`

| Field | Value |
| :--- | :--- |
| **Command** | `npx` |
| **Arguments** | `["-y", "@modelcontextprotocol/server-filesystem", "."]` |
| **Required Environment** | None (`requiredEnv: []`) |

---

## Capabilities & Usage

- **Workspace-Scoped File Operations:** Provides standardized MCP directory listing, file reading, search, and metadata inspection strictly rooted at `.` (the active workspace).
- **Chat Invocation:** Attach explicitly in chat via `@mcp:filesystem-workspace` or rely on automatic on-demand MCP discovery.

### Example Prompts
- `@mcp:filesystem-workspace List all TypeScript modules under resources/ and check directory structure.`
- `@mcp:filesystem-workspace Search for configuration files matching *.config.ts inside the workspace.`

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/mcp/filesystem-workspace](https://marketplace.ostrojs.com/mcp/filesystem-workspace)
- **Repository:** [https://github.com/OstroCowork/filesystem-workspace](https://github.com/OstroCowork/filesystem-workspace)
- **Issues:** [https://github.com/OstroCowork/filesystem-workspace/issues](https://github.com/OstroCowork/filesystem-workspace/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
