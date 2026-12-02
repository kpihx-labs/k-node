# k-node — Purged Tools (Archive)

> **Purpose:** npm-global packages that were installed and later **purged**. Kept for the historical record — never deleted (GRAVÉ). Purge date: 2026-08-14, per KπX directive to keep only `*-proxy` (real CLIs) and remove agent/MCP runtimes.

## Purged 2026-08-14

| Package | Binaries | Purpose | Reason |
|---------|----------|---------|--------|
| `@openai/codex` | `codex` | Codex CLI — sandboxed agent runtime | Purged — agent CLI purge |
| `@github/copilot` | `copilot` | GitHub Copilot CLI | Purged — agent CLI purge |
| `@google/gemini-cli` | `gemini` | Gemini CLI — Google agent runtime | Purged — agent CLI purge |
| `whats-mcp` | `whats-mcp`, `whats-admin` | WhatsApp MCP (linked: `~/Work/AI/MCPs/whats_mcp`) | Purged — use `whats-proxy` (real CLI) |

## No longer installed (observed 2026-12-02)

| Package | Binaries | Note |
|---------|----------|------|
| `cline` | `cline` | Listed in older SKILL.md inventory; absent from `npm list -g` |
| `@agent360/browser-mcp` | `browser-mcp` | Browser automation MCP removed — use `k-browser` (browser-proxy) |
| `chrome-agent-mcp` | `chrome-agent-mcp` | Chrome DevTools MCP removed — use `k-browser` (browser-proxy) |

> Related: `k-uv/references/purged.md` (uv tool purges) · `k-code` (purged Zed/AGY references).
