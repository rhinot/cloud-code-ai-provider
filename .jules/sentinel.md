# Sentinel Journal

## 2026-02-01 - Hardcoded OAuth Credentials Pattern
**Vulnerability:** Hardcoded `CLIENT_SECRET` found in `packages/google-cloud-code/src/google-cloud-code-auth.ts`.
**Learning:** The application embeds the OAuth client secret directly in the source code. This pattern indicates a risk where the application's identity can be spoofed. While "installed applications" often struggle with secret storage, embedding it in a distributed package allows anyone to impersonate the application.
**Prevention:** Require users to supply their own OAuth credentials (Client ID and Secret) via environment variables or configuration files, rather than shipping them in the code.
