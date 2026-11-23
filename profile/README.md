# Vetra (`vetra-orgg`)

**Enterprise Veterinary Operating System (VetOS), Offline-First Field Care & Epidemiological Surveillance Platform.**

---

## Repository Map

| Repository | Stack | Responsibility |
| :--- | :--- | :--- |
| [**vetra-backend**](https://github.com/vetra-orgg/vetra-backend) | Java 21 · Spring Boot 3.5 · PostgreSQL/PostGIS · Redis 7 · Terraform | Core REST API (13 modules, 39 Flyway migrations), EVMR, AI gateway, para-vet triage, outbreak intelligence & Docker/AWS IaC |
| [**vetra-mobile**](https://github.com/vetra-orgg/vetra-mobile) | Flutter 3 · Dart · Riverpod · Drift/SQLite · Rust FFI (`jniLibs`) | Offline-first Farmer & Veterinarian app (4 languages `en/hi/mr/ur`, sync engine, camera quality gate, Ed25519 QR verification) |
| [**vetra-gov-dashboard**](https://github.com/vetra-orgg/vetra-gov-dashboard) | React 18 · Vite · TypeScript · Leaflet · TanStack Query | Government Epidemiological Command Center (Maharashtra GIS map, geodesic 5/15 km containment rings, XGBoost 7-day escalation forecasts) |
| [**vetra-admin-dashboard**](https://github.com/vetra-orgg/vetra-admin-dashboard) | React 18 · Vite · TypeScript · Tailwind | Developer & Admin Console (PostgreSQL explorer, API performance, system health, user/vet/animal directories) |
| [**vetra-rust**](https://github.com/vetra-orgg/vetra-rust) | Rust Workspace (`vetra-core`, `vetra-ffi`, `vetra-geo-engine`) | Surgical high-performance engine: grid-accelerated DBSCAN clustering, RFC 7946 containment rings, pure-Rust XGBoost evaluator, Ed25519 passports & camera tensor prep |
| [**vetra-ai-ml**](https://github.com/vetra-orgg/vetra-ai-ml) | Python 3.12 · XGBoost · scikit-learn · pandas | Outbreak escalation model training, evaluation & live Python-vs-Rust numerical parity verification (`0.00e+00` drift) |
| [**vetra-website**](https://github.com/vetra-orgg/vetra-website) | Next.js 14 · TypeScript · Tailwind · Framer Motion | Public product showcase & production Android APK distribution portal |

---

## Platform Architecture

```text
  [vetra-mobile (Flutter + Rust FFI)]         [vetra-gov-dashboard]    [vetra-admin-dashboard]
     │  Vision blur gate + Ed25519 QR                 │                         │
     └──────────────────────────────┬─────────────────┴─────────────────────────┘
                                    ▼ HTTPS / JWT
                        [vetra-backend (Spring Boot 3.5)]
                         ├── PostgreSQL 17 + PostGIS + Redis 7
                         └── HTTP Sidecar ──▶ [vetra-rust (vetra-geo-engine)]
                                                ├── DBSCAN & 5km/15km GeoJSON rings
                                                ├── Ed25519 passport signing
                                                └── Pure-Rust XGBoost ◀── trained by [vetra-ai-ml]
```
