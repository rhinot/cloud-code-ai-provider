# Security Audit Report

## Security Vulnerabilities

### 🚨 CRITICAL
**1. Hardcoded OAuth Credentials**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Details:** `CLIENT_ID` and `CLIENT_SECRET` are hardcoded in the source code.
- **Risk:** Exposure of these credentials allows impersonation of the application. If `CLIENT_SECRET` is truly a secret (Confidential Client), this is a critical compromise.

### ⚠️ HIGH
**1. Path Traversal / Arbitrary File Write**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts` (in `getCachedCredentialPath` and `setCredentialDirectory`)
- **Details:** The `credentialDirectory` setting is joined with `os.homedir()` without sufficient sanitization.
- **Risk:** An attacker controlling the input to `setCredentialDirectory` (e.g., via CLI args as seen in `examples/quickstart/src/auth.ts`) could write the credentials file to arbitrary locations on the file system.

### 🔒 MEDIUM
**1. Insecure Credential Storage**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Details:** OAuth tokens are stored in plain text in `~/.gemini/oauth_creds.json`.
- **Risk:** Any process with read access to the user's home directory can steal the tokens.

**2. Sensitive Data Logging**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Details:** The OAuth callback server logs the full request URL (`console.log(\`OAuth callback received: ${req.url}\`)`).
- **Risk:** This may leak the authorization code and state parameter to standard output/logs.

### ℹ️ LOW
**1. Missing Linter Configuration**
- **Location:** `packages/google-cloud-code`
- **Details:** `pnpm lint` fails because `eslint` configuration is missing.
- **Risk:** Code quality and security best practices are not automatically enforced.

---

## External Network Calls

### 1. Google Cloud Code Assist API
- **Destination:** `https://cloudcode-pa.googleapis.com` (Default)
- **Endpoints:**
  - `POST /v1internal:loadCodeAssist`
  - `POST /v1internal:onboardUser`
  - `POST /v1internal:generateContent`
  - `POST /v1internal:streamGenerateContent`
- **Context:** Used for checking user tiers, onboarding to the service, and generating AI completions (text/chat).

### 2. Google OAuth 2.0 Authorization
- **Destination:** `https://accounts.google.com`
- **Endpoints:**
  - `GET /o/oauth2/v2/auth` (Browser Navigation)
- **Context:** Initiated by `GoogleCloudCodeAuth.generateAuthUrl` during the authentication flow.

### 3. Google OAuth 2.0 Token Service
- **Destination:** `https://oauth2.googleapis.com`
- **Endpoints:**
  - `POST /token`
- **Context:** Called by `OAuth2Client` to exchange the authorization code for access/refresh tokens.

### 4. Google UserInfo API
- **Destination:** `https://www.googleapis.com`
- **Endpoints:**
  - `GET /oauth2/v1/userinfo`
- **Context:** Called by `GoogleCloudCodeAuth.getUserInfo` to display the authenticated user's email/profile.
