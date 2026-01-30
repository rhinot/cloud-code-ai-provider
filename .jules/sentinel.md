# Sentinel Journal

## 2025-02-18 - Hardcoded OAuth Credentials in Source

**Vulnerability:** Found hardcoded `CLIENT_ID` and `CLIENT_SECRET` for Google OAuth in `packages/google-cloud-code/src/google-cloud-code-auth.ts`. These credentials are effectively public as they are committed to the repository.

**Learning:** Secrets embedded in client-side code (or code distributed to clients) are never secret. While this might be a "public" client type in OAuth terms, storing the secret in plain text in the repo is a bad practice that encourages copy-paste insecurity.

**Prevention:** Never commit secrets to git. Use environment variables (e.g., `process.env.GOOGLE_CLIENT_ID`) and `.env` files (added to `.gitignore`). For distributed CLIs, consider if a Client Secret is even appropriate (Public Client vs Confidential Client) or use a backend proxy to hold the secret.
