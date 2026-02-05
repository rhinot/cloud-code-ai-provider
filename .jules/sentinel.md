## 2026-02-05 - [Missing Security Tooling & Hardcoded Secrets]
**Vulnerability:** Missing ESLint configuration and hardcoded Google OAuth client secrets.
**Learning:** The project relies on the "Installed Application" OAuth pattern where client secrets are distributed, which is a known risk but sometimes accepted. However, the complete lack of linting in a monorepo indicates a gap in the development lifecycle security.
**Prevention:** Enforce `pnpm lint` in CI pipelines and use Secret Manager or backend proxy for OAuth flows to avoid exposing client secrets.
