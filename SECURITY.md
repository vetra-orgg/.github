# Security Policy (`vetra-orgg`)

Protecting farmer records, veterinary clinical data, and regional biosecurity intelligence is core to Vetra's mission.

## Supported Surfaces

| Surface | Status |
| :--- | :--- |
| Vetra Android App (Latest `v*` release on `vetra-releases`) | Supported |
| Vetra Public Web Portal (`https://vetra.co.in`) | Supported |
| Vetra Production API (`https://api.vetra.co.in`) | Supported |
| Older / Archived APK Releases | Unsupported — please upgrade to latest |

## Reporting a Vulnerability

**Please do not open public GitHub issues for security vulnerabilities.**

Report suspected vulnerabilities privately via one of:
1. **GitHub Private Vulnerability Reporting** (Security tab → *Report a vulnerability* on the relevant repository), or
2. Contacting the organization maintainers directly via `https://vetra.co.in`.

Please include:
- A clear description of the vulnerability and potential impact
- Minimal reproduction steps or proof-of-concept (without accessing or modifying other users' data)
- Affected component, version, or endpoint

## Response Targets

- **Initial acknowledgment:** Within **48 hours**
- **Triage & severity classification:** Within **5 business days**
- **Critical remediation target:** Coordinated patch & secret rotation within **72 hours** of confirmation

## Safe Harbor & Scope Rules

- Do not conduct denial-of-service testing, automated credential stuffing, social engineering, or destructive testing against production infrastructure.
- Never exfiltrate, modify, or delete non-test farmer, animal, or clinical records.
- Organization repositories enforce secret scanning, push protection, and Dependabot alerts.
