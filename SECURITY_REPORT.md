# Security Report

## Vulnerabilities

### 1. Hardcoded OAuth Client Secret (CRITICAL)
- **File**: `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description**: The OAuth Client ID and Client Secret are hardcoded in the source code.
- **Impact**: Any user can impersonate the application and potentially access resources if the client has privileged scopes.
- **Recommendation**: Remove the secret. Use a backend service to proxy authentication or require users to provide their own credentials.

### 2. Potential Insecure Credential Storage (MEDIUM)
- **File**: `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Description**: Credentials are stored in `~/.gemini/oauth_creds.json` (or user defined path).
- **Impact**: If the file is created with default permissions (usually 0644 or 0666), other users on the system might be able to read the credentials.
- **Recommendation**: Ensure the file and directory are created with restricted permissions (0600 for file, 0700 for directory).

### 3. Error Message Information Leakage (LOW)
- **File**: `packages/google-cloud-code/src/google-cloud-code-error.ts`
- **Description**: The error handler directly exposes `data.error.message` from the upstream API.
- **Impact**: While low risk for Google APIs, it's generally safer to mask internal error details in production environments.
- **Recommendation**: Sanitize error messages or map them to generic user-friendly messages.

## External Network Calls

| Destination | Purpose | Location |
| :--- | :--- | :--- |
| `https://cloudcode-pa.googleapis.com` | Cloud Code Assist API (AI Generation) | `google-cloud-code-auth.ts`, `google-cloud-code-provider.ts`, `google-cloud-code-language-model.ts` |
| `https://www.googleapis.com/auth/cloud-platform` | OAuth Scope | `google-cloud-code-auth.ts` |
| `https://www.googleapis.com/auth/userinfo.email` | OAuth Scope | `google-cloud-code-auth.ts` |
| `https://www.googleapis.com/auth/userinfo.profile` | OAuth Scope | `google-cloud-code-auth.ts` |
| `https://www.googleapis.com/oauth2/v1/userinfo` | Get User Info | `google-cloud-code-auth.ts` |
| `https://oauth2.googleapis.com` | Token Exchange (Implicit) | `google-auth-library` usage in `google-cloud-code-auth.ts` |
| `https://accounts.google.com` | OAuth Authorization (Implicit) | `google-auth-library` / `open` usage in `google-cloud-code-auth.ts` |
| `https://developers.google.com/gemini-code-assist/auth_success_gemini` | OAuth Success Redirect | `google-cloud-code-auth.ts` |
| `https://developers.google.com/gemini-code-assist/auth_failure_gemini` | OAuth Failure Redirect | `google-cloud-code-auth.ts` |
