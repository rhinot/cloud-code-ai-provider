## 2025-02-14 - [Critical] Hardcoded OAuth Credentials in Source

**Vulnerability:**
Hardcoded `CLIENT_ID` and `CLIENT_SECRET` were found in `packages/google-cloud-code/src/google-cloud-code-auth.ts`. These credentials grant access to the application as a specific OAuth client, potentially allowing attackers to impersonate the application or abuse its quota.

**Learning:**
Credentials should never be committed to source control. Even if the application is distributed as a binary or CLI tool, strings in the code are easily extracted.

**Prevention:**
1.  Use environment variables for secrets during development/deployment.
2.  For client-side apps or CLIs where "secrets" must be distributed (which `CLIENT_SECRET` implies it shouldn't be for a public client, or if it is a public client, the secret is not secret), evaluate if the OAuth flow is correct (e.g., PKCE for public clients).
3.  If this is a "confidential" client, the secret must be kept on a backend server.
