# AGENTS.md — FatturaFacile.wiki

## Stack & Repository Scope
- GitHub Wiki repo (`FatturaFacile.wiki`): flat root-level Markdown pages documenting the FatturaFacile ecosystem (`desktop`, `web-api`, `web-frontend`, `web-frontend-inglorious`, `mobile`, `website`, `FatturaFacile`).
- Public wiki pages: `Home.md`, `Architecture.md`, `Ecosystem.md`, `Workflows-And-CI-CD.md`, `Contributing.md`, `Configuration-And-Environments.md`, `Communication-Templates.md`, `Agy.md`.
- Every root `.md` file published on `master` renders as a public GitHub Wiki page: keep tool configs in dot-directories except standardized root pointers (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`).
- Pure static Markdown: no build, compile, or bundler step; never add/change dependencies without explicit approval.

## Architecture & Documentation Rules
- Active source code in each service repo is authoritative; when wiki docs disagree with code, update the wiki to match code.
- Maintain `Home.md` as the master index; use relative wiki/Markdown links (never local `file:///` paths).
- Match sibling page structure, heading hierarchy, Mermaid syntax, and style; update existing sections instead of duplicating.
- Documented architecture invariants: Clean Architecture (Domain -> Application -> Infrastructure -> Presentation), CQRS, DDD, strict types, multi-tenant isolation (`TenantId` / `TenantScope`).
- Cross-border fiscal/labor scope: IT (`SDI FatturaPA v1.2.x`, `FPR12`/`FPA12`, Split Payment, Reverse Charge, `DDT`, `D.Lgs. 66/2003`) and CH (`SIX QR-Bill v2.2`, `QR-IBAN`, 27-digit `SCOR` Mod-10, `0.05 CHF` rounding, `ArG`/`OLL 1`).
- Ecosystem stack reference:
  - `desktop`: C# 13 / .NET 11 / WPF / DevExpress / EF Core / SQLite (offline-first, USB portable).
  - `web-api`: PHP 8.3/8.5 / Laravel 11/12 / Filament (tests on SQLite `:memory:`; PostgreSQL in CI/prod).
  - `web-frontend`: TypeScript / Angular 22 / NG-ZORRO / `@ngrx/signals` / `pnpm`.
  - `web-frontend-inglorious`: Vite / `pnpm` preview client.
  - `mobile`: Dart 3.x / Flutter 3.13+ (iOS/Android field operations).
  - `website`: Astro / Tailwind CSS / Node 20+ (`fatturafacile.eu`).

## Language & Localization (`it`, `de`, `fr`, `en`)
- Write all technical wiki pages, code examples, identifiers, comments, commit messages, and AI governance files in English.
- Preserve official legal/domain identifiers verbatim (`SDI`, `FatturaPA`, `DDT`, `IBAN`, `QR-IBAN`, `SCOR`, `AHV`, `QST`, `ArG`, `OLL 1`, `UID/IDI`, `nLPD`).
- Ecosystem UI/content localization covers all 4 locales (`it`, `de`, `fr`, `en`): preserve all 4 locales when documenting features or resolving conflicts; `Communication-Templates.md` stays in Italian.
- Reply to the owner in the language the owner uses.

## Execution, Security & Environment
- Read only required sections; emit focused diffs; zero filler prose or unsolicited explanations.
- Fix every error encountered (broken links, invalid Mermaid, stale paths/commands) or explicitly state what remains blocked.
- Never write or commit secrets, tokens, passwords, or certificates; never read/print `.env*`, `auth.json`, `certs/`, `*.pem`, `*.key`, `*.pfx`, `*.sqlite*`, or `*.log`.
- Windows + Git Bash/PowerShell: keep paths short, prefer file tools over nested quoting, preserve existing file line endings.

## Git Workflow (`dev` Only, Zero PRs, Zero Leftovers)
- Integrate directly into `dev` via local merge: `git checkout dev && git pull --rebase origin dev && git merge --no-ff <branch>` (or commit directly on `dev` for single-step edits).
- FORBIDDEN: NEVER commit, merge, or push to `main` (or `master`, the live GitHub Wiki branch). NEVER create Pull Requests (`gh pr create` / `gh pr`).
- Resolve merge conflicts autonomously preserving Clean Architecture, strict types, wiki link integrity, and all 4 locales (`it`, `de`, `fr`, `en`).
- Use Conventional Commits (`feat`, `fix`, `docs`, `chore`, etc.) in English.
- Mandatory post-push cleanup: delete merged local/remote feature branches (`git branch -D <branch>`, `git push origin --delete <branch>`), remove linked worktrees (`git worktree remove --force <path> && git worktree prune`; worktrees live in `C:\dev\fattura-facile\wt-*`), and delete all temporary/debug files created during the session so `git status` is clean.

## Quality Gates (Required Before Pushing `origin dev`)
- Static Markdown repo: no build/compile/test runner to execute.
- Verify zero broken relative Markdown links and zero `file:///` links in edited files, valid Markdown/Mermaid fences, and accurate commands/paths.
- Run `git diff --check` (zero warnings/errors) and verify `git status` has zero leftover temp/debug artifacts before `git push origin dev`.
