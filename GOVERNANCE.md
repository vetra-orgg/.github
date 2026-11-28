# Vetra Organization Rules & Governance (`vetra-orgg`)

This document defines the mandatory engineering, security, access, brand, and release rules across every repository in the **Vetra (`vetra-orgg`)** GitHub organization.

---

## 1. Repository Visibility & Access Control

- **Least-Privilege Default:** Organization base repository permission is strictly **`read`**. Write/maintain permissions are granted per repository or team on an as-needed basis.
- **No Shadow or Accidental Public Repos:** Only organization owners may create new repositories or change repository visibility.
- **Private Source Protection:** All application, backend, ML, Rust, dashboard, and web source repositories remain **`private`**. Forking private repositories outside `vetra-orgg` is disabled.
- **Public Surfaces:** Only two repositories are public by design:
  1. `vetra-orgg/.github` — Public organization profile, engineering rules, security policy, and community health templates.
  2. `vetra-orgg/vetra-releases` — Compiled Android APK binaries and `SHA256SUMS.txt` checksums (zero source code).

---

## 2. Branching & Pull Request Discipline

- **`main` Is Always Releasable:** Direct force-pushes (`git push --force`) and branch deletions on `main` are strictly prohibited across all repositories.
- **Feature Branch Naming:** Work on descriptive short-lived branches:
  - `feat/<scope>` — new capabilities
  - `fix/<scope>` — bug or security fixes
  - `chore/<scope>` — infra, CI, tooling, or dependency updates
  - `docs/<scope>` — architecture, brand, or operational documentation
- **Code Ownership & Review:** All non-trivial changes must open a Pull Request using the org PR template and pass CI before merging. Default code owners are defined in [`CODEOWNERS`](./CODEOWNERS).
- **Protected Public Branches & Release Tags:** Repository rulesets enforce non-fast-forward protection and deletion protection on `main` (and immutable `v*` release tags on `vetra-releases`).

---

## 3. Commit & Attribution Standard

All commits must follow **Conventional Commits** (`type(scope): imperative summary`):

```text
feat(brand): harmonize kinetic splash animation with Direction D palette
fix(a11y): expand weather mood filter pills to 48dp minimum touch target
chore(infra): add sanitized Lightsail compose override and backup cron
```

- Keep subject lines concise (`≤ 72` characters), imperative, and focused on *why*.
- When pairing or committing across multi-account workflows, include a standard `Co-authored-by:` trailer.

---

## 4. Zero-Secret & Security Hygiene

- **Never Commit Secrets or Private Infrastructure Endpoints:** No `.env` files, API keys, PATs, Firebase service-account JSONs, `google-services.json`, `*.pem` / `*.key` files, keystore `.jks` files, database dumps, or raw origin server IPs behind Cloudflare may ever be committed.
- **Secret Scanning & Push Protection:** Secret scanning, push protection, and Dependabot alerts are enabled across the organization. Any exposed credential must be rotated immediately — rewriting git history alone is never sufficient.
- **Sanitized Config Templates Only:** Commit `*.example` files with `<replace-me>` placeholders instead of real values.
- **CI Secrets Only via GitHub Encrypted Secrets:** Signing keystores, `GOOGLE_SERVICES_JSON_BASE64`, `RELEASES_REPO_TOKEN`, and `CLOUDFLARE_API_TOKEN` are stored exclusively in GitHub Actions encrypted secrets.

---

## 5. Mandatory Quality & CI Gates

Before merging to `main` or cutting a release tag, the relevant repository gates must pass with zero regressions:

| Repository | Mandatory Verification Gate |
| :--- | :--- |
| `vetra-mobile` | `flutter analyze --no-fatal-infos lib/ test/` (**0 issues**) + `flutter test test/accessibility/ test/core/ test/features/` |
| `vetra-website` | `pnpm test` + `pnpm run lint` (**0 warnings/errors**) + `pnpm run build:vinext` |
| `vetra-backend` | `./mvnw test` (unit + integration profile) + Flyway migration backward-compatibility check |
| `vetra-rust` | `cargo test --workspace` + `0.00e+00` numerical parity check against Python XGBoost |
| `vetra-gov-dashboard` / `vetra-admin-dashboard` | TypeScript typecheck + production Vite build (`npm run build`) |

---

## 6. Release & Deployment Automation

- **Android Mobile Releases (`vetra-mobile` → `vetra-releases`):**
  1. Bump `version:` in `pubspec.yaml` (`MAJOR.MINOR.PATCH+BUILD`).
  2. Merge verified changes to `main`.
  3. Push an annotated SemVer tag (`vX.Y.Z`) to `vetra-mobile`.
  4. GitHub Actions (`release-apk.yml`) automatically verifies tests, compiles split-ABI (`arm64-v8a`, `armeabi-v7a`) and universal APKs with Firebase enabled, generates `SHA256SUMS.txt`, and publishes to `vetra-orgg/vetra-releases` as `Latest`.
  5. `https://vetra.co.in/download/apk` automatically serves the new release within minutes.
- **Website Deployments (`vetra-website`):** Every merge to `main` runs tests, lint, and builds before auto-deploying to Cloudflare Workers (`vetra.co.in`).

---

## 7. Brand, Accessibility & Data Integrity

- **Direction D Brand Consistency:** All visual assets must conform to Vetra's official Direction D Swiss-grid Horn-Arc V identity (`#1C2E09` Forest Ink, `#3F6900` Vetra Forest, `#94E130` Spring Lime gleam, `#F4EEE5` Warm Cream, `#FAF8F5` Splash Ivory, `Lexend` typography).
- **Accessibility Floor (WCAG 2.2 AA):** All interactive mobile controls must meet `≥ 48×48 dp` minimum touch targets, `≥ 4.5:1` text contrast, RTL compatibility (`ur`), and `Reduce Motion` respect.
- **No Unapproved Product Branding:** Legacy branding or placeholder assets must never be reintroduced.
