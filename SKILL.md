---
name: k-node
description: >
  KπX Node.js/TypeScript ecosystem — comprehensive inventory of Node versions,
  npm global packages, bun runtime, fnm version management, and the governance
  patterns governing JS/TS operations. Load before any Node install, npm global
  management, bun usage, or JS/TS environment debugging.
metadata:
  author: KpihX
  scope: operations
---

# KπX — Node/JS/TS Ecosystem

> **Related rules:**
> - `rules/audit-commands.md` — `uv` not `pip`, `bun` over `npm` for KpihX-owned projects.
> - `rules/file-governance.md` — Single source of truth, `.agents/` centralization.

> **Related skills:** `k-clis` (CLI registry routing) · `k-project` (project init with bun) · `k-ubuntu` (fnm/node paths per machine) · `k-nvim` (nvim TS LSP) · `k-final` (bun build/publish in closure) · `k-git-pages` (docsify Node-based site) · `k-hermes` (hermes-agent Node MCPs)

---

## Philosophy

| Context | Rule |
|---------|------|
| **Own projects** | Bun — single binary for runtime, test, build, publish |
| **Third-party CLIs** | npm global (`~/.npm-global`) — version-agnostic, always reachable |
| **Node version management** | fnm (Rust, ~15ms init) — dynamic multishell PATH, `--use-on-cd` |
| **nvm** | Legacy — installé mais plus sourcé dans `.kshrc`. Conservé pour compatibilité avec quelques outils. |
| **System Node** | NEVER — managed by fnm only |

### PATH resolution order

```
~/.bun/bin                     ← Bun runtime (own projects, priority)
~/.npm-global/bin              ← Global CLI tools (gemini, codex, copilot…)
/run/user/.../fnm_multishells/ ← Active Node version (fnm dynamic multishell)
```

---

## Runtimes — Configuration

| Runtime | Binary | Active via | Install method |
|---------|--------|-----------|----------------|
| **Node.js** | fnm multishell | fnm (`.kshrc` eval) | `fnm install 24` |
| **npm** | fnm multishell (bundled) | bundled with fnm's Node | `fnm install 24` (bundled) |
| **Bun** | `~/.bun/bin/bun` | direct PATH | `curl -fsSL https://bun.sh/install \| bash` |
| **fnm** | `~/.local/share/fnm/fnm` | direct PATH | `curl -fsSL https://fnm.vercel.app/install` |
| **pnpm** | `~/.npm-global/bin/pnpm` | npm global | `npm install -g pnpm` |

Legacy nvm installs remain on disk under `~/.nvm/versions/node/` but are NOT in PATH.

### npm prefix

```bash
# ~/.npmrc — MUST use $HOME, never hardcode /home/<user> (see rules/file-governance.md)
prefix=$HOME/.npm-global

# ~/.kshrc (belt-and-suspenders)
export NPM_CONFIG_PREFIX="$HOME/.npm-global"
export PATH="$HOME/.npm-global/bin:$PATH"
```

The `.npmrc` prefix is read by **every** npm invocation — shell, subprocess, systemd, MCP. This prevents EACCES errors when tools auto-update (see `npm-prefix.md` ref).

---

## Installed Node Runtimes

### fnm (ACTIVE — via `.kshrc`)

fnm est sourcé dans `.kshrc` avec `--use-on-cd`. Le multishell gère dynamiquement `node`, `npm`, `npx` en PATH. Le runtime par défaut est choisi avec `fnm default <major>` ; les installations sont sous `~/.local/share/fnm/node-versions/`.

### nvm (LEGACY — installé mais PAS sourcé)

nvm n'est plus sourcé dans `.kshrc` (remplacé par fnm). Les binaires existent encore sur disque sous `~/.nvm/versions/node/` mais ne sont pas en PATH — ils ne gênent pas.

### Cleanup restant

1. **Mettre à jour les paths systemd** qui référencent encore `~/.nvm/` (ex: anciennement le drop-in OpenClaw Gateway — purgé 2026-10-03)
2. **Supprimer nvm** (`rm -rf ~/.nvm`) — libère ~500Mo (pas urgent, peut attendre une session clean)

---

## npm Global — Complete Inventory

All installed in `~/.npm-global/lib/node_modules/`. Binaires in `~/.npm-global/bin/`.

### Agent Runtimes

*None installed as npm globals — OpenCode and Hermes use their own install paths.*

### MCP Servers

| Package | Binaries | Purpose |
|---------|----------|---------|
| `@playwright/mcp` | `playwright-mcp` | Playwright MCP server |

> Browser/Chrome MCP servers were removed — browser automation goes through `k-browser` (browser-proxy).
> **Purged tools** (`@openai/codex`, `@github/copilot`, `@google/gemini-cli`, `whats-mcp`): see `references/purged.md` (kept for the record, never deleted).

### Cloud & Productivity

| Package | Binaries | Purpose |
|---------|----------|---------|
| `@googleworkspace/cli` | `gws` | Google Workspace CLI |
| `@pnp/cli-microsoft365` | `m365`, `m365_chili`, `m365_comp`, `microsoft365` | Microsoft 365 CLI |
| `@tobilu/qmd` | `qmd` | BM25+vector hybrid search |

### Tools

| Package | Binaries | Purpose |
|---------|----------|---------|
| `pnpm` | `pnpm`, `pnpx` | Package manager (alternative) |
| `fd-find` | `fd` | Rust-based file search |
| `@elevenlabs/cli` | `elevenlabs` | ElevenLabs TTS CLI |
| `vercel` | `vercel`, `vc` | Vercel deployment CLI |

### Linting

| Package | Binaries | Purpose |
|---------|----------|---------|
| `oxlint` | `oxlint` | Rust-based JS/TS linter — used by `make check-js` |

**Total: 9 packages, 14 binaires**

---

## Bun Global — Inventory

| Package | Status |
|---------|--------|
| *(empty)* | All global packages purged. `@modelcontextprotocol/server-filesystem` removed 2026-07-25. |

Bun is used as a **project-level runtime** for KpihX-owned projects, not for global tools.

---

## Project Node/TS Configs

### `.nvmrc` / `.node-version` files

Aucun fichier `.nvmrc` ou `.node-version` trouvé dans `KpihX-Labs`. Tous les projets utilisent le runtime Node par défaut géré par fnm.

### Projects using Node/TS (package.json)

| Project | Runtime | TypeScript | Key deps |
|---------|---------|-----------|----------|
| `O/surface` | Bun + Vite | ✅ | Playwright, Vite |
| `𝛱/live/web` (retired 2026-12-29) | Bun + Vite | ✅ | Vite |
| `Fluid/whats_proxy` | Bun | ✅ | Baileys, Fastify, Pino |
| `.opencode/plugin` | Node | ❌ | `@opencode-ai/plugin` |

> `𝛱/live/web` retired and purged 2026-12-29; durable visual clock findings synthesized into `$HOME/Labs/Explore/π/vision/`.

---

## Key Commands Reference

### Node version management (fnm)

```bash
fnm install 24            # install latest 24.x
fnm default 24            # set default for new shells
fnm use 24                # switch current shell
fnm current               # show active version
fnm list                  # list installed
fnm uninstall 22          # remove old version
```

### npm global

```bash
npm install -g <pkg>      # install globally → ~/.npm-global
npm uninstall -g <pkg>    # remove
npm list -g --depth=0     # list all globals
npm prefix -g             # verify prefix
npm update -g <pkg>       # update a global tool
```

### Bun

```bash
bun --version
bun install               # install deps from package.json
bun add <pkg>             # add dependency
bun add -d <pkg>          # add dev dependency
bun remove <pkg>          # remove
bun remove -g <pkg>       # remove global (rarely used)
bun run <script>          # run package.json script
bun run src/index.ts      # run TS file directly
bun test                  # run tests
bunx <pkg>                # execute without install (like npx)
```

### Health checks

```bash
# Runtime checks
node --version
npm --version
bun --version
fnm current

# npm prefix (should be user-owned, not system)
npm config get prefix     # ~/.npm-global

# Verify global tools
npm list -g --depth=0

# Verify fnm multishell
echo $FNM_MULTISHELL_PATH

# Disk usage
du -sh ~/.nvm             # nvm overhead
du -sh ~/.local/share/fnm  # fnm overhead
du -sh ~/.npm-global      # global tools
du -sh ~/.bun             # bun
```

---

## References

- `$HOME/Labs/Explore/techskills/dev/fnm.md` — fnm setup, shell config, `--use-on-cd`, known issues
- `$HOME/Labs/Explore/techskills/dev/npm-prefix.md` — npm prefix, EACCES trap, `.npmrc` vs env var
- `$HOME/Labs/Explore/techskills/dev/bun.md` — Bun as sovereign JS runtime, comparison table, Docker

## Insights Discipline (mandatory)

- Read `references/insights.md` before non-trivial work in this skill domain.
- Update insights at task end with durable lessons.

---


