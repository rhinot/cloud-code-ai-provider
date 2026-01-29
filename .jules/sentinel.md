## 2026-01-29 - Hardcoded OAuth Credentials Pattern
**Vulnerability:** Found hardcoded `CLIENT_ID` and `CLIENT_SECRET` directly in `google-cloud-code-auth.ts`.
**Learning:** The developer likely prioritized ease of setup for the "quickstart" or internal usage over security, assuming the repository might be private or the credentials were "public" enough (which secrets never are).
**Prevention:** Enforce pre-commit hooks that scan for high-entropy strings or known key patterns before allowing commits. Use environment variables for all secrets.
