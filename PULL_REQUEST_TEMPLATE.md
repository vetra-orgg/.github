## Summary
<!-- Briefly describe what changed and why. -->

## Related Issue / Context
- Closes #

## Type of Change
- [ ] `feat` — New feature
- [ ] `fix` — Bug fix or security hardening
- [ ] `chore` — Infra, CI, build, or dependencies
- [ ] `docs` — Documentation or brand guidelines

## Verification
<!-- Paste commands run and results (tests, lint, analyze, build). -->
- [ ] Local automated tests pass
- [ ] Static analysis / linter passes with 0 errors
- [ ] Verified on target device / browser (attach screenshot or GIF for UI changes)

## Vetra Org Rules Checklist
- [ ] **Zero secrets:** Verified no `.env`, API keys, keystores, `google-services.json`, or raw origin IPs are included
- [ ] **Accessibility & Brand (UI changes):** Meets WCAG 2.2 AA (`≥ 48dp` targets, contrast, RTL/Reduce Motion) and Direction D brand guidelines
- [ ] **Database / API compatibility (Backend changes):** Flyway migrations are backward-compatible and non-destructive
