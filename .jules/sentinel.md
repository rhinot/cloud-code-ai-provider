# Sentinel Journal

## 2026-02-06 - [Hardcoded Secrets in Installed Applications]
**Vulnerability:** Hardcoded `CLIENT_SECRET` found in `packages/google-cloud-code/src/google-cloud-code-auth.ts`.
**Learning:** The "Installed Application" OAuth pattern (RFC 8252) often requires embedding the client secret in the application binary/source, effectively making it public. This contradicts standard server-side security practices where secrets must never be committed. This tension creates a false sense of security or necessitates a backend proxy to hold the secret, which adds complexity.
**Prevention:** For open-source tools, accept that the "secret" is public, or use a backend service to proxy the token exchange if the secret must be protected. Alternatively, allow users to bring their own Client ID/Secret.
