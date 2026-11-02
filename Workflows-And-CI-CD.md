# Development Workflows & CI/CD Pipelines

To maintain enterprise-grade software reliability across heterogeneous codebases (.NET 11, PHP/Laravel, Angular, Flutter, Astro), **FatturaFacile** enforces standardized Git workflows, automated quality gates, and automated deployment pipelines.

---

## 🌿 Git Branching Strategy & Release Lifecycle

The organization follows a streamlined **Trunk-Based / GitHub Flow** model adapted for multi-module releases:

```mermaid
gitGraph
    commit id: "v1.0.0" tag: "v1.0.0"
    branch feature/sdi-xml-v122
    checkout feature/sdi-xml-v122
    commit id: "feat: add FPR12 builder"
    commit id: "test: validate SDI XSD schema"
    checkout main
    merge feature/sdi-xml-v122 id: "Merge PR #101"
    branch release/v1.1.0
    checkout release/v1.1.0
    commit id: "chore: bump version to 1.1.0"
    checkout main
    merge release/v1.1.0 tag: "v1.1.0" id: "Tag v1.1.0"
```

### Branch Naming Conventions
* `feature/<short-description>`: New functional capabilities (e.g., `feature/swiss-qr-scor-validator`).
* `fix/<issue-id>-<short-description>`: Bug resolutions (e.g., `fix/402-rounding-precision`).
* `refactor/<short-description>`: Non-functional code enhancements or architecture cleanups.
* `chore/<short-description>`: Build tooling, dependencies, or documentation updates.

### Commit Message Standard (Conventional Commits)
All commit messages must follow the [Conventional Commits](https://www.conventionalcommits.org/) standard:
```text
<type>(<scope>): <short imperative description>

[optional body explaining context, why the change was made, and architectural trade-offs]

[optional footer referencing issue IDs: Closes #123]
```
Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.

---

## 🔍 Code Review Standards & Quality Gates

Pull Requests must fulfill strict automated and human review criteria before being eligible for merging into `main`:

```mermaid
flowchart TD
    PR[Developer Opens Pull Request] --> CI[GitHub Actions CI Triggered]
    
    subgraph QualityGates ["Automated Quality Gates"]
        CI --> LINT[Static Analysis & Linters<br/><i>Roslynator / PHPStan / ESLint / flutter_lints</i>]
        CI --> TEST[Unit & Integration Tests<br/><i>xUnit / Pest / Karma / Flutter Test</i>]
        CI --> SCAN[Security & Code Quality<br/><i>SonarCloud / Qodana / CodeQL</i>]
    end

    LINT & TEST & SCAN --> STATUS{All Checks Passed?}
    STATUS -->|No| REJECT[Fix Violations & Push Commits]
    STATUS -->|Yes| REVIEW[Senior Architect Review]
    REVIEW --> APPROVE{Approved by Maintainer?}
    APPROVE -->|No| REVISE[Address Review Comments]
    APPROVE -->|Yes| MERGE[Squash and Merge to main]
    MERGE --> NOTIFY[Telegram Channel Notification]
```

### Automated Gate Checklist:
1. **Compilation**: Clean build with zero warnings treated as errors.
2. **Automated Tests**:
   - `desktop`: 100% pass rate in unit and integration test suites (`tests/FatturaFacile.Domain.Tests`, `tests/FatturaFacile.Application.Tests`).
   - `web-api`: Full execution of `php artisan test --compact` including pest and PHPUnit suites.
   - `web-frontend`: Angular unit test suites passing via Karma/Jasmine.
   - `mobile`: `flutter test` passing with clean widget and unit tests.
3. **Static Analysis & Code Quality**:
   - Roslynator & `.editorconfig` rules enforced in .NET solutions.
   - PHPStan (Level 8+) and Laravel Pint styling in `web-api`.
   - ESLint and Prettier compliance in frontend and website repos.
   - JetBrains **Qodana** and **SonarCloud** quality analysis gates.
4. **Dependency Auditing**: Dependabot security scans must report zero high/critical vulnerabilities.

---

## 🚀 CI/CD Pipeline Architectures

### 1. `desktop` (.NET 11 / WPF)
* **Trigger**: Push to `main`, pull request, or semantic version tag (`v*.*.*`).
* **Workflow Steps**:
  1. Setup .NET 11 SDK environment.
  2. Cache NuGet dependencies (`actions/cache`).
  3. `dotnet restore desktop/FatturaFacile.slnx`.
  4. `dotnet build --configuration Release --no-restore`.
  5. Run unit & domain specification tests via `dotnet test`.
  6. Execute JetBrains Qodana and SonarCloud analysis.
  7. On version tags: Build self-contained single-file executables, generate InnoSetup installer artifacts, and publish to GitHub Releases.

### 2. `web-api` (Laravel / PHP)
* **Trigger**: Push to `main` or pull request affecting `/web-api/**`.
* **Workflow Steps**:
  1. Provision PHP 8.3 / 8.5 with required extensions (`bcmath`, `curl`, `mbstring`, `pdo_sqlite`, `xml`).
  2. Install Composer dependencies with `--prefer-dist --optimize-autoloader`.
  3. Prepare `.env.testing` configuration and generate encryption keys.
  4. Run database migrations on ephemeral SQLite database.
  5. Execute automated test suites (`php artisan test`).
  6. Deploy preview containers or trigger cloud deployment webhooks upon merging into `main`.

### 3. `web-frontend` (Angular 22)
* **Trigger**: Push to `main` or pull request affecting `/web-frontend/**`.
* **Workflow Steps**:
  1. Setup Node.js (v20+ LTS).
  2. Install dependencies via `npm ci`.
  3. Execute production build (`npm run build -- --configuration production`).
  4. Run headless unit tests.
  5. Deploy static build bundle to GitHub Pages or cloud hosting CDN.

### 4. `website` (Astro Showcase)
* **Trigger**: Push to `main` affecting `/website/**`.
* **Workflow Steps**:
  1. Setup Node.js environment.
  2. Execute linting, broken link validations, and internationalization completeness checks.
  3. Build optimized static assets.
  4. Automatically deploy to GitHub Pages (`fatturafacile.eu`).

### 5. Automated Community Notifications
* Configured across modules via `.github/workflows/telegram.yml`.
* Broadcasts successful release tags, security announcements, and major pipeline alerts directly to the public **FatturaFacile Telegram Community**.

---

*Related Documentation:*
* [Home Overview](file:///C:/dev/fattura-facile/wiki/Home.md)
* [System Architecture](file:///C:/dev/fattura-facile/wiki/Architecture.md)
* [Contributing Guidelines](file:///C:/dev/fattura-facile/wiki/Contributing.md)

> Current configuration (environments, pipelines, images, secrets, server): see [Configuration & Environments](Configuration-And-Environments).
