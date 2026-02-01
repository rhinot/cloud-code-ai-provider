# Security Audit Report

**Date:** 2026-02-01
**Auditor:** Sentinel 🛡️

## Security Vulnerabilities

### 🚨 CRITICAL: Hardcoded OAuth Client Secret
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description:** The `CLIENT_SECRET` variable is hardcoded.
- **Impact:** This secret is visible to anyone with access to the codebase. It allows attackers to impersonate the application in the OAuth flow, potentially leading to phishing attacks or quota theft.
- **Recommendation:** Remove the secret from the code. Use environment variables (e.g., `GOOGLE_CLIENT_SECRET`) to inject it at runtime.

### ⚠️ MEDIUM: Insecure Network Binding
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts` (methods `getAvailablePort`, `createOAuthCallbackServer`)
- **Description:** The OAuth callback server is created using `http.createServer` and `server.listen(port)` or `server.listen(0)`. By default in Node.js, if the host is not specified, it binds to all available IPv6 (::) or IPv4 (0.0.0.0) interfaces.
- **Impact:** This exposes the temporary OAuth callback server to the local network (and potentially the internet if not firewalled). An attacker on the same network could intercept the authorization code.
- **Recommendation:** Explicitly bind to localhost by passing `'127.0.0.1'` as the host argument to `server.listen`.

### ℹ️ LOW: Sensitive Data in Logs
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description:** `console.log(\`OAuth callback received: ${req.url}\`)` logs the full URL, which includes the `code` and `state` parameters.
- **Impact:** If logs are persisted or viewed by unauthorized users, valid authorization codes could be leaked (though they are short-lived and single-use).
- **Recommendation:** Log only the path or sanitize the query parameters before logging.

---

## External Network Calls

| Timestamp / Trigger | Source File | Target Endpoint | Description |
|---------------------|-------------|-----------------|-------------|
| **Auth Flow** | | | |
| User initiates auth | `google-cloud-code-auth.ts` | `https://accounts.google.com/o/oauth2/v2/auth` | User is redirected here to sign in. |
| Auth callback | `google-cloud-code-auth.ts` | `https://oauth2.googleapis.com/token` | Exchange auth code for access tokens. |
| Token verification | `google-cloud-code-auth.ts` | `https://oauth2.googleapis.com/tokeninfo` | Verify if token is revoked/valid. |
| Get User Info | `google-cloud-code-auth.ts` | `https://www.googleapis.com/oauth2/v1/userinfo` | Fetch user email/profile. |
| **API Operations** | | | |
| Provider setup | `google-cloud-code-auth.ts` | `https://cloudcode-pa.googleapis.com/v1internal:loadCodeAssist` | Load Code Assist configuration. |
| User onboarding | `google-cloud-code-auth.ts` | `https://cloudcode-pa.googleapis.com/v1internal:onboardUser` | Onboard user to the service. |
| Generate Content | `google-cloud-code-language-model.ts` | `https://cloudcode-pa.googleapis.com/v1internal:generateContent` | Generate AI response (POST). |
| Stream Content | `google-cloud-code-language-model.ts` | `https://cloudcode-pa.googleapis.com/v1internal:streamGenerateContent` | Stream AI response (POST, SSE). |

Note: `cloudcode-pa.googleapis.com` is the default endpoint, but it is configurable via `CODE_ASSIST_ENDPOINT` or `baseURL`.
