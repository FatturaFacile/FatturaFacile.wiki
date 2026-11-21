# CLAUDE.md
@AGENTS.md
- Tool override: obey `.claude/settings.json` deny list (`.git/`, `*.sqlite*`, `*.log`, `.env*`, `auth.json`) and `.claudeignore`.
- Emit minimal diffs; integrate only on `dev` (never `main`/`master`, zero PRs).
