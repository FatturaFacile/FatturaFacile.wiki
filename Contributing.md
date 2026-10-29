# Contributing to FatturaFacile

Thank you for your interest in contributing to the **FatturaFacile** open-source ecosystem! We welcome contributions from developers, UX designers, translators, legal/fiscal specialists, and system integrators.

---

## 📜 Code of Conduct

We are committed to providing a welcoming, inclusive, and professional environment for all contributors. All participants are expected to adhere to standard open-source professional ethics:
* Be respectful and considerate in communications and reviews.
* Focus on constructive, actionable technical critique.
* Prioritize user data privacy, software security, and regulatory compliance.

---

## 🛠 Prerequisites & Local Setup

FatturaFacile consists of modular repositories that can be cloned and worked on individually depending on your technical specialization:

### 1. Working on Desktop (`/desktop`)
* **Requirements**: Windows 10/11, Visual Studio 2024+ or JetBrains Rider, .NET 11 SDK.
* **Commands**:
  ```powershell
  cd desktop
  dotnet restore FatturaFacile.slnx
  dotnet build
  dotnet test
  ```

### 2. Working on Web API (`/web-api`)
* **Requirements**: PHP 8.3 or 8.5+, Composer 2.x, SQLite / MySQL.
* **Commands**:
  ```bash
  cd web-api
  composer install
  cp .env.example .env
  php artisan key:generate
  php artisan migrate:fresh --seed
  php artisan test
  ```

### 3. Working on Web Frontend (`/web-frontend`)
* **Requirements**: Node.js 20+ LTS, npm.
* **Commands**:
  ```bash
  cd web-frontend
  npm install
  npm start
  ```

### 4. Working on Mobile App (`/mobile`)
* **Requirements**: Flutter SDK (`^3.13.5`), Android Studio / Xcode.
* **Commands**:
  ```bash
  cd mobile
  flutter pub get
  flutter test
  flutter run
  ```

### 5. Working on Website (`/website`)
* **Requirements**: Node.js 20+ LTS.
* **Commands**:
  ```bash
  cd website
  npm install
  npm run dev
  ```

---

## 🐞 Issue Reporting Protocol

Before submitting a new issue, please verify that it has not already been opened or resolved in the issue tracker.

### Bug Reports Must Include:
1. **Target Component**: Specify the repository (`desktop`, `web-api`, `web-frontend`, `mobile`, `website`).
2. **Environment**: Operating System, framework runtime (.NET version, PHP version, browser, device).
3. **Jurisdiction Affected**: IT (FatturaPA / SDI / D.Lgs. 66/2003) or CH (QR-Bill / SCOR / ArG OLL 1).
4. **Steps to Reproduce**: Minimal step-by-step instructions.
5. **Observed vs. Expected Behavior**: Detailed description and screenshots or logs.

> [!CAUTION]
> **Reporting Security Vulnerabilities**:
> Do NOT disclose security bugs or sensitive tax/identity leaks via public GitHub issues. Follow the security protocol documented in [`SECURITY.md`](file:///C:/dev/fattura-facile/FatturaFacile/SECURITY.md) or contact security maintainers directly.

---

## 🔀 Pull Request Process

```mermaid
flowchart LR
    Fork[1. Fork Repo] --> Branch[2. Create Feature Branch]
    Branch --> Code[3. Implement with Tests]
    Code --> Lint[4. Run Linters & Tests]
    Lint --> PR[5. Open Pull Request]
    PR --> Review[6. Maintainer Review]
    Review --> Merge[7. Squash & Merge to main]
```

1. **Fork & Branch**:
   - Fork the appropriate repository to your personal GitHub account.
   - Create a clean branch from `main`:
     ```bash
     git checkout -b feature/your-feature-name
     ```
2. **Adhere to Architectural Standards**:
   - Respect Clean Architecture layer boundaries: domain entities must remain pure with zero external dependencies.
   - Any modifications to fiscal algorithms (e.g. Swiss QR-Bill SCOR Modulo 10, Italian Partita IVA Luhn, 0.05 CHF cash rounding) **must** include accompanying unit tests covering edge cases.
3. **Run Pre-Commit Checks**:
   - Ensure all automated tests pass locally.
   - Ensure formatting rules match `.editorconfig`, Pint (PHP), or Dart analysis guidelines.
4. **Submit Pull Request**:
   - Use a clear, conventional commit title (e.g., `feat(sales): add XML validation for SDI 1.2.2`).
   - Fill out the PR template describing the problem solved, the chosen architectural approach, and testing evidence.
   - Link any associated issue numbers (e.g., `Closes #123`).
5. **Code Review**:
   - Address feedback promptly. Once approved and CI checks pass green, a project maintainer will squash and merge your branch into `main`.

---

*Related Documentation:*
* [Home Overview](file:///C:/dev/fattura-facile/wiki/Home.md)
* [System Architecture](file:///C:/dev/fattura-facile/wiki/Architecture.md)
* [Ecosystem & Repositories](file:///C:/dev/fattura-facile/wiki/Ecosystem.md)
* [Workflows & CI/CD Pipelines](file:///C:/dev/fattura-facile/wiki/Workflows-And-CI-CD.md)
