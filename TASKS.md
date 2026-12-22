# Project tasks

## Current phase

No open tasks. Next additions should follow `ROADMAP.md` Phase 3 (only add
skills or config when a repeated workflow justifies them).

## Completed

- [x] Add `antigravity-home/` defaults (model set to `Gemini Helium (Medium)`), wire `--antigravity` into `scripts/install.sh` (non-destructive copy when absent), add validation in `scripts/validate.sh`, and cover in `scripts/test-install.sh`.
- [x] Remove Cursor and Grok support (`grok-home/`, `--cursor`, `--grok`, and doc references) to focus on Antigravity, Claude Code, and Codex.
- [x] Remove duplicated RTK block from root `CLAUDE.md`, remove legacy `.codex/skills` check from `scripts/validate.sh`, and sync `README.md` skill listings.
- [x] Add `git` prefix rule and drop `pkexec` auto-allow in `codex-home/rules/default.rules`.
- [x] Sync `ai-project-manager` skill template copies with `templates/project-docs/` and guard against drift in `scripts/validate.sh`.
- [x] Gate install dry-run messages on actual actions in `scripts/install.sh`.
- [x] Report skipped validation checks when `python3`/`shellcheck`/`codex` are absent.
- [x] Document `claude-home/CLAUDE.md` install target in `README.md`.
- [x] Confirm `./scripts/validate.sh` passes after the changes.
- [x] Categorize skills and add `--category` / `--skill` / `--prune` install selection with `skill-categories.txt` (validated via `./scripts/validate.sh`).
- [x] Add `data-pipeline-bdd` skill for AI-driven data pipeline engineering (validated via `./scripts/validate.sh`).
- [x] Initial portable kit foundation and multi-agent install scripts.