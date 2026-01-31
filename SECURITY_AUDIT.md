# Sentinel Security Audit Report

## 🛡️ Vulnerability Findings

### 🚨 CRITICAL SEVERITY

#### 1. Hardcoded OAuth Credentials
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts` (Lines 16-17)
- **Description:** The `CLIENT_ID` and `CLIENT_SECRET` are hardcoded directly in the source code.
- **Risk:** These credentials allow anyone to impersonate the application, potentially leading to quota abuse or phishing attacks if users trust the client ID. The `CLIENT_SECRET` implies this should be a confidential client, but distributing it makes it public.
- **Recommendation:** Move credentials to environment variables or use a build-time injection. If this is a public client (CLI), use PKCE flow without a client secret if supported by the provider, or acknowledge the secret is not secret.

### ⚠️ HIGH SEVERITY

#### 2. Sensitive Data Logging
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description:** The application logs the full URL of incoming requests to the local OAuth callback server: `console.log('OAuth callback received: ${req.url}')`.
- **Risk:** The URL contains the Authorization Code in the query parameters (`?code=...`). If these logs are persisted or viewed by unauthorized users, the code could be intercepted (though it has a short lifespan and is one-time use).
- **Recommendation:** Log only the path or sanitizing query parameters before logging.

### 🔒 MEDIUM SEVERITY

#### 3. Insecure Local Server Binding
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description:** The OAuth callback server is created with `server.listen(0, ...)` which usually binds to all available network interfaces (`0.0.0.0` or `::`).
- **Risk:** This exposes the callback handler to the local network. While `state` validation offers protection, it increases the attack surface.
- **Recommendation:** Explicitly bind to loopback interface: `server.listen(0, '127.0.0.1', ...)` or `localhost`.

#### 4. Potential Sensitive Information Leak in Error Logs
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts` (`setupUser` method)
- **Description:** `console.error('Failed to setup Code Assist:', error);` logs the full error object.
- **Risk:** If the error object contains request headers or sensitive internal state, it will be exposed in logs.
- **Recommendation:** Log only the error message or sanitized error object.

### ℹ️ LOW SEVERITY

#### 5. Broken Linting Configuration
- **Location:** `packages/google-cloud-code/`
- **Description:** `pnpm lint` fails because `eslint` cannot find a configuration file.
- **Risk:** Code quality and security checks provided by the linter are not running, potentially allowing vulnerabilities to slip through.

---

## 🌐 External Network Calls

| Destination | Method | Trigger / Timing | Purpose |
| :--- | :--- | :--- | :--- |
| **accounts.google.com** | Browser Nav | `GoogleCloudCodeAuth.authenticate()` | **User Authentication:** Initiates the OAuth 2.0 flow via the system browser. |
| **oauth2.googleapis.com** | POST | `GoogleCloudCodeAuth.authenticate()` (Callback phase) | **Token Exchange:** Exchanges the authorization code for access and refresh tokens. |
| **www.googleapis.com** | GET | `GoogleCloudCodeAuth.getUserInfo()` | **User Profile:** Fetches the authenticated user's email and profile information (`/oauth2/v1/userinfo`). |
| **cloudcode-pa.googleapis.com** | POST | `GoogleCloudCodeAuth.setupUser()` | **Onboarding:** Checks user tier and onboards them to Cloud Code (`/v1internal:loadCodeAssist`, `/v1internal:onboardUser`). |
| **cloudcode-pa.googleapis.com** | POST | `GoogleCloudCodeLanguageModel.doGenerate()` | **AI Generation:** Generates content using the AI model (`/v1internal:generateContent`). |
| **cloudcode-pa.googleapis.com** | POST | `GoogleCloudCodeLanguageModel.doStream()` | **AI Streaming:** Streams generated content (`/v1internal:streamGenerateContent`). |

**Note:** `cloudcode-pa.googleapis.com` is the default base URL but can be configured via `CODE_ASSIST_ENDPOINT` env var or settings.
