# Contributing to Vetra (`vetra-orgg`)

Thank you for contributing to Vetra. Every repository in `vetra-orgg` follows the standards below and our [Organization Rules (`GOVERNANCE.md`)](./GOVERNANCE.md).

## Workflow

1. **Create a feature branch** from up-to-date `main`:
   ```bash
   git checkout main && git pull --rebase
   git checkout -b feat/short-descriptive-name
   ```
2. **Keep changes focused & well-tested.** Avoid mixing unrelated refactors with feature or bug-fix PRs.
3. **Run the repository's local quality gate** before pushing:
   - **Flutter (`vetra-mobile`):** `flutter analyze --no-fatal-infos lib/ test/ && flutter test test/accessibility/ test/core/ test/features/`
   - **Web (`vetra-website`):** `pnpm test && pnpm run lint && pnpm run build:vinext`
   - **Backend (`vetra-backend`):** `./mvnw test`
   - **Rust (`vetra-rust`):** `cargo test --workspace`
4. **Use Conventional Commits:** `feat(...)`, `fix(...)`, `chore(...)`, `docs(...)`, `test(...)`, `refactor(...)`.
5. **Open a Pull Request** targeting `main`, complete the PR checklist, and request review from the relevant `CODEOWNERS`.

## Security Checklist Before Every Push

- Confirm `git diff --staged` contains **zero** `.env` files, API keys, tokens, keystores, `google-services.json`, or private server IP addresses.
- Ensure any new configuration keys are documented in the repository's `.env.example` with placeholder values only.

## Code of Conduct

All contributors agree to uphold our [Code of Conduct](./CODE_OF_CONDUCT.md).
