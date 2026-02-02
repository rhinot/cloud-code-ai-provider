# Sentinel Security Report

## 🛡️ Vulnerabilities

### 🚨 CRITICAL
**1. Hardcoded OAuth Client Secret**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description:** The `CLIENT_SECRET` variable contains a hardcoded Google OAuth client secret (`GOCSPX-...`).
- **Risk:** If this code is distributed (e.g., as an open-source CLI or library), attackers can extract this secret and impersonate the application, potentially phishing users or abusing quota.
- **Recommendation:** Use a "Public Client" flow (PKCE) if possible, or require users to provide their own credentials via environment variables.

### ⚠️ MEDIUM
**1. Sensitive Data in Logs**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description:** The application logs the full URL of the OAuth callback request: `console.log('OAuth callback received: ${req.url}');`.
- **Risk:** The URL contains the authorization `code`. While this code is short-lived and one-time use, logging it is a bad practice and could leak it to log aggregators or other users with access to logs.
- **Recommendation:** Log only the path or sanitise the query parameters.

### 🔒 LOW
**1. Insecure Credential Storage**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description:** Credentials are saved to `~/.gemini/oauth_creds.json` without explicit file permission restrictions (e.g., `0600`).
- **Risk:** Other users on the same machine might be able to read the credentials file.
- **Recommendation:** Set specific file permissions when writing the file (e.g., `mode: 0o600`).

---

## 🌐 External Network Calls

| Endpoint | Method | Purpose | File |
|----------|--------|---------|------|
| `https://www.googleapis.com/oauth2/v1/userinfo` | GET | Retrieve user email/profile | `google-cloud-code-auth.ts` |
| `https://accounts.google.com/o/oauth2/v2/auth` | GET (Browser) | Initiate OAuth flow | `google-cloud-code-auth.ts` (via `generateAuthUrl`) |
| `https://oauth2.googleapis.com/token` | POST | Exchange code for token | `google-cloud-code-auth.ts` (via library) |
| `https://cloudcode-pa.googleapis.com/v1internal:loadCodeAssist` | POST | Initialize Code Assist | `google-cloud-code-auth.ts` |
| `https://cloudcode-pa.googleapis.com/v1internal:onboardUser` | POST | Onboard user to Code Assist | `google-cloud-code-auth.ts` |
| `https://cloudcode-pa.googleapis.com/v1internal:generateContent` | POST | Generate AI content | `google-cloud-code-language-model.ts` |
| `https://cloudcode-pa.googleapis.com/v1internal:streamGenerateContent` | POST | Stream AI content | `google-cloud-code-language-model.ts` |
