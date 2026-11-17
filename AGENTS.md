# AI Assistant & Agent Guidelines (`AGENTS.md`)

This repository is the **official documentation wiki** for the **FatturaFacile** ecosystem.

---

## 1. Project & Stack Overview

- **Repository Role**: Central GitHub Wiki for architectural blueprints, system specifications, cross-border fiscal models, and developer guides across the FatturaFacile ecosystem (`desktop`, `mobile`, `web-api`, `web-frontend`, `website`, and core packages).
- **Detected Stack**: Documentation / Markdown / GitHub Wiki (`.md` files).
- **Structure**: Flat structure of root-level Markdown pages (`Home.md`, `Architecture.md`, `Ecosystem.md`, `Workflows-And-CI-CD.md`, `Contributing.md`, `Configuration-And-Environments.md`, `Communication-Templates.md`).
- **Language**: English for all documentation, commit messages, and configuration. Legal domain terms (SDI, DDT, QR-Bill, SCOR, ArG, OLL 1) are preserved in their official format.

---

## 2. Documentation & Quality Standards

- **Flat Wiki Pages**: Every Markdown file at the repository root represents a public wiki page rendered directly by GitHub Wiki.
- **Single Source of Truth**: Keep wiki pages consistent with the implementation code in the corresponding repository (`desktop`, `mobile`, `web-api`, `web-frontend`, `website`). If documentation conflicts with active code, the active codebase is authoritative.
- **Cross-Linking**: Use clean markdown / wiki links between pages and ensure `Home.md` remains the central navigation index.
- **Zero Filler**: Write concise, authoritative, structured technical documentation with verified paths and accurate architectural details.
- **Secrets & Credentials**: Never record passwords, private API keys, production certificates, or secrets into documentation files.

---

## 3. Exact Verification & Quality Gate Commands

- **Build / Static Checks**:
  - No build, compilation, or bundling step is required.
  - Verification consists of markdown syntax validation, internal link checking, and ensuring proper formatting.
- **Git Worktree Discipline**:
  - Perform multi-step changes in isolated git worktrees (`git worktree add`).
  - Always clean up temporary worktrees and prune stale references after completion.

---

## 4. Ecosystem Technology Reference

While this repository is purely documentation, it describes and references the following sub-projects across the ecosystem:
- **`desktop`**: C# / .NET 11 / WPF / DevExpress (Offline-first, embedded SQLite, USB portable mode).
- **`web-api`**: PHP 8.3/8.5 / Laravel 11/12 / Filament (Multi-tenant REST API, PostgreSQL/SQLite).
  - *Testing Policy*: Run with SQLite `:memory:` (`DB_CONNECTION=sqlite`, `DB_DATABASE=:memory:`, `php artisan test`). PostgreSQL is reserved for CI and production.
- **`web-frontend`**: TypeScript / Angular 22 / NG-ZORRO / NgRx Signals.
- **`mobile`**: Dart 3.x / Flutter 3.13+ (Field operations, cross-platform Android/iOS).
- **`website`**: Astro / Tailwind CSS / Node 20+.
