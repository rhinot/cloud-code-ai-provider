# Sentinel Journal

This journal documents critical security learnings and vulnerability patterns found in the codebase.

## 2026-02-03 - Hardcoded OAuth Secrets Pattern
**Vulnerability:** Found hardcoded OAuth Client ID and Secret in `packages/google-cloud-code/src/google-cloud-code-auth.ts`.
**Learning:** Developers likely hardcoded these to simplify the "quickstart" experience or because they lacked a secure way to distribute credentials for a CLI tool. This is a common pattern in open-source tools that try to provide a "batteries included" experience but fail to secure the "batteries".
**Prevention:** Use environment variables or a separate configuration file that is not committed to the repo. For CLI tools, use a public client (PKCE) flow or require the user to provide their own credentials.
