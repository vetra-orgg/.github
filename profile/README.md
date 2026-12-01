<div align="center">

<a href="https://vetra.co.in">
  <img src="./assets/hero-banner.svg" alt="Vetra — Livestock Health &amp; Outbreak Surveillance Platform" width="100%" />
</a>

<br />

[![Website](https://img.shields.io/badge/Portal-vetra.co.in-94E130?style=for-the-badge&logo=cloudflareworkers&logoColor=142206&labelColor=1C2E09)](https://vetra.co.in)
[![Latest Android APK](https://img.shields.io/github/v/release/vetra-orgg/vetra-releases?label=Android%20APK&color=94E130&labelColor=1C2E09&style=for-the-badge&logo=android&logoColor=FAF8F5)](https://github.com/vetra-orgg/vetra-releases/releases/latest)
[![Direct Download](https://img.shields.io/badge/Download-Latest%20APK-3F6900?style=for-the-badge&logo=googleplay&logoColor=FAF8F5&labelColor=1C2E09)](https://vetra.co.in/download/apk)
[![Org Rules](https://img.shields.io/badge/Governance-Org%20Rules-FAF8F5?style=for-the-badge&logo=github&logoColor=FAF8F5&labelColor=1C2E09)](https://github.com/vetra-orgg/.github/blob/main/GOVERNANCE.md)
[![Security Policy](https://img.shields.io/badge/Security-Policy-94E130?style=for-the-badge&logo=shield&logoColor=FAF8F5&labelColor=1C2E09)](https://github.com/vetra-orgg/.github/blob/main/SECURITY.md)

</div>

<br />

<img src="./assets/pulse-divider.svg" alt="" width="100%" />

## What We Build

**Vetra** is an offline-first **Livestock Health, Clinical Diagnostics & Geospatial Outbreak Surveillance** platform built for dairy farmers, field veterinarians, and regional biosecurity teams.

<table>
  <tr>
    <td width="64%" valign="top">
      <h3>Core Capabilities</h3>
      <ul>
        <li><strong>On-Device AI Disease Screening</strong> — Rapid field triage for lumpy skin, FMD, mastitis, and bovine clinical symptoms with camera quality gating and offline SQLite persistence.</li>
        <li><strong>Ed25519 Signed Digital Animal Passports</strong> — Tamper-evident QR health identities verifiable offline in rural connectivity zones across 4 languages (<code>en</code>, <code>hi</code>, <code>mr</code>, <code>ur</code> with full RTL).</li>
        <li><strong>Geospatial Outbreak Surveillance</strong> — Grid-accelerated Rust DBSCAN clustering, RFC 7946 5 km / 15 km containment rings, and 21-feature NASA POWER + spatial XGBoost v3 escalation forecasting with Lundberg TreeSHAP explainability.</li>
        <li><strong>Clinical Veterinary RAG (<code>vetra-rag</code>)</strong> — Evidence-grounded AI triage &amp; advisor citations backed by 12 curated ICAR/DAHD/WOAH SOPs, multilingual (<code>en</code>/<code>hi</code>/<code>mr</code>/<code>ur</code>) clinical glossary, Gemini Embeddings, and hybrid BM25 + PostgreSQL <code>pgvector</code> RRF retrieval (<code>MRR 1.000</code>, <code>Recall@10 1.000</code>).</li>
        <li><strong>End-to-End Automated Delivery</strong> — Automated CI/CD publishing SHA-256 verified split-ABI &amp; universal Android APKs to <a href="https://github.com/vetra-orgg/vetra-releases"><code>vetra-releases</code></a> and edge-deployed web services on Cloudflare Workers.</li>
      </ul>
    </td>
    <td width="36%" align="center" valign="middle">
      <img src="./assets/vetra-splash-motion.gif" alt="Vetra Direction D Cow-to-Monogram Splash Animation" width="210" />
      <br />
      <sub><strong>Direction D Identity</strong> · Cow-to-Monogram Startup Reveal</sub>
    </td>
  </tr>
</table>

<img src="./assets/pulse-divider.svg" alt="" width="100%" />

## Live System Architecture

<div align="center">
  <img src="./assets/architecture-flow.svg" alt="Vetra Platform Animated System Architecture" width="100%" />
</div>

<br />

## Platform Ecosystem

> Core source repositories remain **private** to protect proprietary clinical models and biosecurity infrastructure. Public releases, checksums, and organization standards live in the public repos below.

| Component | Visibility | Primary Stack | Role |
| :--- | :---: | :--- | :--- |
| [**`vetra-releases`**](https://github.com/vetra-orgg/vetra-releases) | `Public` | GitHub Releases · SHA-256 | Signed/verified Android APK distribution (`arm64-v8a`, `armeabi-v7a`, `universal`) & checksums |
| [**`.github`**](https://github.com/vetra-orgg/.github) | `Public` | Governance · Health Files | Organization profile, engineering rules, security policy, PR/issue templates & code ownership |
| **`vetra-mobile`** | `Private` | Flutter 3 · Dart · Drift SQLite · Rust FFI | Offline-first Farmer & Veterinarian mobile app (`en`/`hi`/`mr`/`ur`, WCAG 2.2 AA, FCM) |
| **`vetra-backend`** | `Private` | Java 21 · Spring Boot 3.5 · PostGIS 17 · Redis 7 | Core REST API (39 Flyway migrations), EVMR, AI gateway, tracing & Lightsail/AWS IaC |
| **`vetra-rust`** | `Private` | Rust · Axum · XGBoost · Ed25519 | Native spatial clustering (`DBSCAN`), containment rings, TreeSHAP & cryptographic passports |
| **`vetra-ai-ml`** | `Private` | Python 3.12 · XGBoost · scikit-learn | Outbreak risk training pipeline & `0.00e+00` Python-vs-Rust parity validation |
| **`vetra-rag`** | `Private` | Python · `pgvector` · Gemini Embeddings · Hybrid RRF | Veterinary clinical RAG SOP corpus (ICAR/DAHD/WOAH), chunking optimizer, ingestion & retrieval eval gate (`MRR 1.000`) |
| **`vetra-gov-dashboard`** | `Private` | React 18 · TypeScript · Leaflet · TanStack Query | Epidemiological command center with geodesic containment rings & forecast triage |
| **`vetra-admin-dashboard`** | `Private` | React 18 · Vite · TypeScript · Tailwind | Platform administration, telemetry & PostgreSQL database explorer |
| **`vetra-website`** | `Private` | Next.js · vinext · Cloudflare Workers | Public portal (`vetra.co.in`) & zero-downtime latest APK download proxy |

<img src="./assets/pulse-divider.svg" alt="" width="100%" />

## Technology Stack

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-1C2E09?style=flat-square&logo=flutter&logoColor=94E130)
![Dart](https://img.shields.io/badge/Dart-1C2E09?style=flat-square&logo=dart&logoColor=94E130)
![Rust](https://img.shields.io/badge/Rust-1C2E09?style=flat-square&logo=rust&logoColor=FAF8F5)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-1C2E09?style=flat-square&logo=springboot&logoColor=94E130)
![PostgreSQL](https://img.shields.io/badge/PostGIS_17-1C2E09?style=flat-square&logo=postgresql&logoColor=FAF8F5)
![Redis](https://img.shields.io/badge/Redis_7.4-1C2E09?style=flat-square&logo=redis&logoColor=94E130)
![Python](https://img.shields.io/badge/Python_ML-1C2E09?style=flat-square&logo=python&logoColor=FAF8F5)
![Next.js](https://img.shields.io/badge/Next.js-1C2E09?style=flat-square&logo=nextdotjs&logoColor=FAF8F5)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-1C2E09?style=flat-square&logo=cloudflareworkers&logoColor=94E130)
![AWS Lightsail](https://img.shields.io/badge/AWS_Lightsail-1C2E09?style=flat-square&logo=amazonaws&logoColor=FAF8F5)

</div>

<br />

## Organization Standards & Governance

Every repository under `vetra-orgg` follows unified engineering, security, and release standards:

- **Engineering & Branching Rules:** [`GOVERNANCE.md`](https://github.com/vetra-orgg/.github/blob/main/GOVERNANCE.md) — branch protection, CI gates, zero-secret enforcement, Direction D brand rules & SemVer tag automation.
- **Contributing Guide:** [`CONTRIBUTING.md`](https://github.com/vetra-orgg/.github/blob/main/CONTRIBUTING.md) — PR workflow, Conventional Commits, `Co-authored-by` trailers & local verification commands.
- **Security Policy:** [`SECURITY.md`](https://github.com/vetra-orgg/.github/blob/main/SECURITY.md) — responsible disclosure, secret-scanning push protection & incident SLAs.
- **Code of Conduct:** [`CODE_OF_CONDUCT.md`](https://github.com/vetra-orgg/.github/blob/main/CODE_OF_CONDUCT.md)

<div align="center">
  <br />
  <sub><strong>Vetra</strong> · Protecting every herd before outbreaks spread · <a href="https://vetra.co.in">vetra.co.in</a></sub>
</div>
