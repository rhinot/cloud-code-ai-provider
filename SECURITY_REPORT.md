# Security Scan Report

**Date:** 2026-02-05
**Agent:** Sentinel 🛡️

## Executive Summary
A security scan was performed on the `cloud-code-ai-provider` codebase. Several issues were identified, ranging from critical hardcoded secrets to medium-priority configuration gaps. No code changes have been applied.

## Vulnerability Ranking

### 🚨 Critical
**1. Hardcoded OAuth Client Secret**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Details:** The `CLIENT_SECRET` ('GOCSPX-...') is hardcoded in the source code.
- **Risk:** Allows attackers to impersonate the application and potentially exploit users' OAuth sessions.

### ⚠️ High
**1. Insecure Credential Storage Permissions**
- **Location:** `packages/google-cloud-code/src/google-cloud-code-auth.ts`
- **Details:** The `cacheCredentials` method writes `oauth_creds.json` using default file permissions.
- **Risk:** On shared systems, this file might be world-readable, exposing user refresh tokens.

### 🔒 Medium
**1. Missing Static Analysis (Linting)**
- **Location:** Monorepo Root & `packages/google-cloud-code`
- **Details:** `pnpm lint` fails due to missing `eslint` configuration and dependencies.
- **Risk:** Increases the likelihood of introducing bugs and security vulnerabilities over time.

## External Network Calls

| Destination | Purpose | Timing |
|-------------|---------|--------|
| `https://cloudcode-pa.googleapis.com` | **AI Content Generation** | Called when `doGenerate` or `doStream` is invoked by the AI SDK. |
| `https://www.googleapis.com/auth/*` | **OAuth Scopes** | Referenced during the generation of the Auth URL. |
| `https://www.googleapis.com/oauth2/v1/userinfo` | **User Profile Info** | Called after successful authentication to retrieve user email/name. |
| `https://developers.google.com` | **Auth Redirects** | Used as success/failure landing pages after the local OAuth callback. |
| `https://accounts.google.com` | **OAuth Authentication** | Implicitly called when the user visits the generated Auth URL. |
| `https://oauth2.googleapis.com` | **Token Exchange** | Implicitly called by `google-auth-library` to exchange code for tokens. |
