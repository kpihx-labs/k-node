# k-node Insights

## 2026-07-25

- **CORRECTION MAJEURE :** fnm est **déjà actif** via `.kshrc`. Une version antérieure du skill disait "nvm encore actif" — c'était faux, basé sur un shell agent non-interactif qui ne source pas `.kshrc`.
  - Dans un shell normal : `which node` → fnm multishell ✅
  - nvm est legacy, installé mais pas sourcé, n'interfère pas.
- **Le piège agent shell :** les shells agents (non-interactifs, sans `.kshrc`) voient nvm comme "node actif". Ça peut induire en erreur. Toujours vérifier avec `source ~/.kshrc && which node` pour le vrai état.
- npm global (9 packages, 14 binaires) domine le paysage global ; bun global est vide (server-filesystem purgé).
- `.npmrc` avait `prefix=` commenté "for nvm compatibility" — mais nvm n'est plus sourcé ! Le commentaire était un vestige mort. Fixé : `prefix=` actif maintenant.
- Le pattern `.npmrc prefix=` est critique pour les auto-updaters (Codex, Gemini) — `NPM_CONFIG_PREFIX` seul ne couvre pas les subprocess systemd/cron.
- `whats-mcp` était linked vers `~/Work/AI/MCPs/whats_mcp` en dev mode — purgé le 2026-08-14, remplacé par `whats-proxy`.
- Bun est le choix souverain pour les projets KpihX ; npm global pour les CLIs tiers.
- PATH resolution: `~/.bun/bin` → `~/.npm-global/bin` → fnm multishell.

## 2026-12-27

- **`@openai/codex` reinstalled via `npm install -g @openai/codex`** in an interactive `zsh` tmux pane (`labs-7:0.0`, %37): `added 2 packages in 12s`, lands in `~/.npm-global` through the active `.npmrc prefix=` — no sudo, no rc edit, no PATH change. `apt install codex` fails (`No apt package "codex", but there is a snap with that name`), so always use npm global for this third-party CLI. Reinstating a purged CLI does not require reverting `k-clis/references/purged.md` (historical archive, GRAVÉ).
