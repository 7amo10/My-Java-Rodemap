---
id: phase-4-week-12-section-13-oauth2-oidc-foundations
aliases: []
tags:
- oauth2
- oauth2-1
- oidc
- authorization-code
- pkce
- client-credentials
- refresh-token
- jwks
- introspection
- spring-security
- phase-4
---

# Section 13: OAuth 2.0 & OpenID Connect (OIDC) Architectural Foundations

## 1. The Architectural Problem: Delegated Authorization Without Credential Sharing

In legacy distributed architectures, integrating two independent services required a dangerous anti-pattern known as the **Credential-Sharing Anti-Pattern**. Consider a real-world integration: a user wants a third-party cloud **PhotoEditor** application to import and edit pictures stored in their **Google Photos** account.

Without a delegated authorization protocol, the PhotoEditor application would prompt the user for their raw Google username and password and store or replay those credentials against Google's APIs. This introduces four catastrophic architectural flaws:

1. **Over-Privileged Blast Radius:** Possessing raw credentials grants PhotoEditor unrestricted access to the user's entire Google ecosystem (Gmail, Drive, Billing, YouTube), violating the **Principle of Least Privilege**.
2. **All-or-Nothing Revocation:** The user cannot revoke access solely for PhotoEditor; changing their Google password breaks every other connected integration simultaneously.
3. **Expanded Compromise Surface:** If PhotoEditor suffers a database breach or insider leak, the attacker acquires the user's primary Google credentials.
4. **Incompatibility with MFA & Federation:** Automated backend scripts replaying static passwords fail whenever Multi-Factor Authentication (MFA) or hardware security keys are enforced.

**OAuth 2.0 (Open Authorization, RFC 6749)** resolves this through **delegated authorization**: the user authenticates directly with the trusted **Authorization Server** (never exposing their password to the third-party Client), reviews and approves explicit **Scopes** on a consent screen, and the Authorization Server issues a scoped, time-bound **Access Token** to the Client.

```mermaid
flowchart TD
    subgraph Legacy["Anti-Pattern: Password Sharing"]
        direction TB
        U1["End User"] -->|"Gives Raw Google Password"| APP1["PhotoEditor App"]
        APP1 -->|"Replays Password (Full Account Access)"| GP1["Google Photos"]
    end

    subgraph OAuth2["OAuth 2.0: Scoped Delegated Authorization"]
        direction TB
        U2["Resource Owner"] -->|"1. Authenticates &amp; Approves 'read:photos'"| AS2["Authorization Server (Google)"]
        APP2["Client (PhotoEditor)"] -->|"2. Exchanges Authorization Code"| AS2
        AS2 -->|"3. Issues Scoped Access Token"| APP2
        APP2 -->|"4. Bearer Token (Read Photos Only)"| RS2["Resource Server (Google Photos API)"]
    end
```

### 1.1 Evolution of the Specification: OAuth 1.0 $\rightarrow$ OAuth 2.0 $\rightarrow$ OAuth 2.1

!!! note "Protocol Specification vs. Software Implementation"
    OAuth 2.0 is an **open protocol specification** (published by the IETF), not a concrete library, database, or server product. Identity vendors and frameworks (**Keycloak**, **Okta**, **Auth0**, **Microsoft Entra ID**, **Spring Authorization Server**) implement the OAuth 2.0 rules so that heterogeneous clients and APIs interoperate using standardized HTTP endpoints and token formats.

- **OAuth 1.0 (2007):** Required complex per-request HMAC-SHA1 cryptographic signature construction by every client, causing brittle integrations and poor mobile/SPA ergonomics.
- **OAuth 2.0 (RFC 6749, 2012):** Offloaded transport security to **HTTPS/TLS**, simplified client implementations using Bearer tokens (RFC 6750), and introduced distinct Grant Types for web apps, mobile apps, and microservices.
- **OAuth 2.1 (Consolidation Draft):** Codifies a decade of security lessons by **removing** insecure legacy grants (Implicit Grant and Resource Owner Password Credentials Grant) and **mandating PKCE** on all Authorization Code flows.

---

## 2. Core OAuth 2.0 Actors & Protocol Vocabulary

Every OAuth 2.0 interaction coordinates four distinct architectural roles:

| Actor | Architectural Responsibility | Concrete Enterprise Examples |
| :--- | :--- | :--- |
| **Resource Owner** | The human user (or legal entity) who owns the protected data and possesses authority to grant scoped access. | Retail banking customer; Google Photos account holder. |
| **Client** | The application requesting access to protected resources on behalf of the Resource Owner (or itself). | Angular SPA, iOS banking app, PhotoEditor web backend, or a billing microservice. |
| **Authorization Server (AS)** | Authenticates the Resource Owner, enforces MFA, renders the Consent Screen, and issues Access, Refresh, and ID Tokens. | Keycloak, Okta, GitHub OAuth, Google Identity, Spring Authorization Server. |
| **Resource Server (RS)** | Hosts protected business APIs (`/myAccount`, `/myLoans`). Validates incoming `Authorization: Bearer` tokens before serving data. | EazyBank Spring Boot REST microservices. |

### 2.1 Confidential Clients vs. Public Clients

OAuth 2.0 classifies Clients strictly by their ability to keep a `client_secret` confidential:

- **Confidential Clients:** Server-side web applications or backend microservices running on secured infrastructure. They can safely store a `client_secret` (in Vault/KMS/env vars) and authenticate directly with the Authorization Server over back-channel TLS.
- **Public Clients:** Browser-based Single-Page Applications (Angular, React, Vue) and native mobile apps (iOS, Android). Because JavaScript bundles can be inspected in browser DevTools and mobile binaries can be decompiled, **Public Clients cannot securely hold a `client_secret`**.

### 2.2 Essential Protocol Parameters

| Parameter | Purpose & Security Role |
| :--- | :--- |
| **`client_id`** | Public identifier assigned to the Client when registered with the Authorization Server. |
| **`client_secret`** | Confidential credential used by Confidential Clients to authenticate at `/oauth2/token`. |
| **`scope`** | Space-delimited list of requested permissions (e.g., `openid email profile read:accounts`). |
| **`redirect_uri`** | Pre-registered callback URL where the AS redirects the user-agent after login/consent. Must match an exact allowlist to prevent open-redirect token theft. |
| **`state`** | High-entropy random string generated by the Client, sent in `/authorize`, and verified upon callback to prevent **Cross-Site Request Forgery (CSRF)** during the OAuth handshake. |
| **`response_type`** | Signals the front-channel flow (`code` for Authorization Code). |
| **`grant_type`** | Signals the token-endpoint exchange flow (`authorization_code`, `client_credentials`, `refresh_token`). |

---

## 3. OAuth 2.0 Grant Types: Mechanics & Wire-Level Flows

A **Grant Type** defines the exact protocol sequence used to obtain an Access Token.

### 3.1 Authorization Code Grant (Confidential Clients)

The gold standard for server-side web applications where a human Resource Owner is present. It splits the handshake into a **front-channel** (browser redirect carrying a short-lived single-use `code`) and a **back-channel** (direct server-to-server `POST` exchanging the `code` + `client_secret` for tokens).

```mermaid
sequenceDiagram
    actor User as Resource Owner (Browser)
    participant Client as Confidential Client (Web Backend)
    participant AS as Authorization Server
    participant RS as Resource Server

    User->>Client: 1. Clicks "Sign in with EazyBank"
    Client-->>User: 2. 302 Redirect -> AS /oauth2/authorize<br/>(response_type=code, client_id, redirect_uri, scope, state)
    User->>AS: 3. Authenticates (Login + MFA) & Approves Consent
    AS-->>User: 4. 302 Redirect -> Client /callback?code=AUTH_CODE_991&state=xyz
    User->>Client: 5. Browser delivers authorization code & state
    Client->>Client: 6. Validate state matches session (CSRF Check)
    Client->>AS: 7. Back-Channel POST /oauth2/token<br/>(grant_type=authorization_code, code, redirect_uri, client_id, client_secret)
    AS-->>Client: 8. 200 OK JSON: { access_token, refresh_token, id_token, expires_in }
    Client->>RS: 9. GET /myAccount (Authorization: Bearer <access_token>)
    RS-->>Client: 10. 200 OK (Protected Account Data)

```

#### Why the Two-Step Code Exchange Matters
If the Authorization Server returned the Access Token directly in Step 4, the token would appear in browser history, proxy logs, and client-side scripts. By returning only a short-lived, single-use `code` bound to `redirect_uri` and requiring `client_secret` in Step 7, an attacker who intercepts the `code` still cannot mint tokens.

### 3.2 Authorization Code with PKCE (Public Clients: SPAs & Mobile)

**PKCE (Proof Key for Code Exchange, RFC 7636)** adapts the Authorization Code flow for **Public Clients** (Angular/React SPAs and mobile apps) that lack a `client_secret`. Without PKCE, a malicious mobile app registering the same custom URL scheme (`myapp://callback`) could intercept the authorization `code` and exchange it at `/oauth2/token`.

```mermaid
sequenceDiagram
    actor User as Resource Owner
    participant SPA as Public Client (Angular SPA / Mobile)
    participant AS as Authorization Server

    Note over SPA: 1. Generate random high-entropy secret: code_verifier (43-128 chars)<br/>2. Hash it: code_challenge = BASE64URL(SHA256(code_verifier))
    SPA->>AS: 3. Redirect /oauth2/authorize<br/>(response_type=code, client_id, code_challenge, code_challenge_method=S256)
    User->>AS: 4. Authenticate & Approve Consent
    AS-->>SPA: 5. Redirect /callback?code=AUTH_CODE_772
    SPA->>AS: 6. POST /oauth2/token<br/>(grant_type=authorization_code, code, client_id, code_verifier)
    Note over AS: 7. Recompute BASE64URL(SHA256(code_verifier))<br/>Verify it equals stored code_challenge!
    AS-->>SPA: 8. 200 OK JSON: { access_token, refresh_token, id_token }

```

- **`code_verifier`:** A cryptographically random string kept strictly in client memory (`sessionStorage` or app RAM).
- **`code_challenge`:** The one-way SHA-256 digest sent upfront in `/authorize`. Even if an attacker intercepts `AUTH_CODE_772`, they cannot exchange it without the original `code_verifier`.
- **OAuth 2.1 Mandate:** PKCE is now recommended even for Confidential Clients as defense-in-depth against authorization code injection.

### 3.3 Client Credentials Grant (Machine-to-Machine / Microservices)

Used when **no human user is involved** (e.g., a nightly reconciliation service invoking the core banking ledger API, or an internal microservice calling another microservice).

```mermaid
sequenceDiagram
    autonumber
    participant SVC as Client Microservice (Batch Billing)
    participant AS as Authorization Server
    participant RS as Resource Server (Ledger API)

    SVC->>AS: POST /oauth2/token<br/>Authorization: Basic base64(client_id:client_secret)<br/>Body: grant_type=client_credentials&scope=ADMIN
    AS->>AS: Validate client_id & client_secret
    AS-->>SVC: 200 OK { access_token, token_type: "Bearer", expires_in: 600 }
    SVC->>RS: GET /ledger/reconcile (Authorization: Bearer <access_token>)
    RS-->>SVC: 200 OK (Reconciliation Result)

```

Notice there is no `/authorize` redirect, no consent screen, and **no Refresh Token** (the service simply requests a new token using its `client_id` and `client_secret` when the current token expires).

### 3.4 Refresh Token Grant & Token Rotation

Access Tokens are intentionally short-lived (e.g., 5–15 minutes) to minimize exposure if stolen. To preserve seamless user experience without re-prompting for credentials every 10 minutes, the Authorization Server issues a longer-lived **Refresh Token** (e.g., 8 hours or 7 days).

1. When the Access Token expires (`401 Unauthorized`), the Client sends a back-channel `POST /oauth2/token`:
   ```http
   POST /oauth2/token HTTP/1.1
   Content-Type: application/x-www-form-urlencoded

   grant_type=refresh_token&refresh_token=rt_9f8a7b6c...&client_id=eazybankclient
   ```
2. **Refresh Token Rotation (`reuseRefreshTokens = false`):** Modern security configurations invalidate the submitted `refresh_token` immediately and issue both a new `access_token` and a new `refresh_token`. If an attacker replays an already-used Refresh Token, the Authorization Server detects the reuse anomaly and revokes the entire token family.

### 3.5 Device Authorization Grant (IoT & Smart TVs — RFC 8628)

Designed for input-constrained devices lacking keyboards or browsers (Smart TVs, CLI tools, IoT appliances). The device displays a short user code and verification URL (`https://auth.example.com/device`); the user opens that URL on their smartphone to authenticate and approve, while the TV polls `/oauth2/token` until authorization completes.

### 3.6 Deprecated Grant Types (Prohibited in OAuth 2.1)

| Deprecated Grant | Mechanics | Security Vulnerability & Replacement |
| :--- | :--- | :--- |
| **Implicit Grant (`response_type=token`)** | Bypassed `/oauth2/token`; AS returned `access_token` directly in the browser URL fragment (`https://app.com/cb#access_token=...`). | Exposed Access Tokens in browser history, referrer headers, and XSS payloads; did not support Refresh Tokens. **Replaced by Authorization Code + PKCE.** |
| **Resource Owner Password Credentials (`grant_type=password`)** | Client UI collected the user's raw username and password and posted them directly to `/oauth2/token`. | Defeats OAuth 2.0's foundational rule (never expose passwords to Clients), breaks MFA/SSO, and trains users into phishing-prone habits. **Prohibited in OAuth 2.1.** |

---

## 4. Grant Type Selection Decision Tree

```mermaid
flowchart TD
    START["Select OAuth 2.0 Grant Type"] --> Q1{"Is a human user<br/>authenticating?"}
    Q1 -->|"No (Service-to-Service / Cron)"| CC["Use Client Credentials Grant"]
    Q1 -->|"Yes"| Q2{"Does device have<br/>browser &amp; keyboard?"}
    Q2 -->|"No (Smart TV / CLI / IoT)"| DC["Use Device Code Grant"]
    Q2 -->|"Yes"| Q3{"Can Client securely store<br/>a client_secret?"}
    Q3 -->|"Yes (Server-Side Backend)"| AC["Use Authorization Code Grant<br/>(+ PKCE recommended)"]
    Q3 -->|"No (SPA / Mobile App)"| PKCE["Use Authorization Code + PKCE<br/>(NEVER Implicit Grant)"]
```

---

## 5. Resource Server Token Validation Strategies

Once a Client presents `Authorization: Bearer <access_token>` to a Resource Server, the Resource Server must verify authenticity, expiration, issuer, and authorities using one of two architectural modes:

```mermaid
flowchart TD
    RS["Resource Server receives Bearer Token"] --> MODE{"Token Architecture?"}
    MODE -->|"1. Self-Contained JWT (JWKS)"| LOCAL["Fetch AS Public Keys from /.well-known/jwks.json (Cached)<br/>Verify RS256 Signature locally in microseconds<br/>Check exp, iss, nbf, and extract roles/scopes"]
    MODE -->|"2. Opaque Reference Token (RFC 7662)"| REMOTE["POST AS /oauth2/introspect (with RS client_id + client_secret)<br/>AS checks central DB/Redis session state<br/>Returns { active: true, scope, realm_access }"]
```

| Architectural Dimension | Local JWT Validation (JWKS) | Remote Opaque Introspection (RFC 7662) |
| :--- | :--- | :--- |
| **Per-Request Network Call** | **None.** Public keys from `jwks_uri` are cached locally in memory. | **Mandatory.** Every request (unless cached) hits AS `/introspect`. |
| **Throughput & Latency** | Microsecond local CPU signature verification. | Adds HTTP RTT latency; couples RS uptime to AS availability. |
| **Token Confidentiality** | Claims are Base64Url-readable by clients (must never hold secrets). | **Opaque:** Token reveals zero internal claims to external callers. |
| **Immediate Revocation** | **Not possible** before `exp` expires without a distributed blocklist. | **Instantaneous:** Revoking the token on the AS invalidates it immediately. |
| **Mitigation Strategy** | Issue **short-lived Access Tokens (5–10 min)** paired with Refresh Tokens. | Cache introspection responses briefly (e.g., 30–60s) if latency is high. |

---

## 6. OpenID Connect (OIDC): The Identity Layer Above OAuth 2.0

A widespread industry misconception frames **OAuth 2.0** and **OpenID Connect (OIDC)** as competing alternatives. In reality, **OAuth 2.0 is strictly an authorization framework**—it standardizes how a Client gets an Access Token to call APIs, *not* how a Client learns who the user is or verifies how they logged in.

**OpenID Connect (OIDC 1.0)** is a thin, interoperable **authentication and identity layer** built directly on top of OAuth 2.0:

```text
+-----------------------------------------------------------------------+
|  OpenID Connect (OIDC 1.0) — Authentication & User Identity           |
|  - scope=openid | ID Token (Signed JWT) | /userinfo | Discovery JSON  |
+-----------------------------------------------------------------------+
|  OAuth 2.0 (RFC 6749) — Delegated Authorization                       |
|  - Access Token | Refresh Token | Consent | Scopes | Grant Types      |
+-----------------------------------------------------------------------+
|  HTTPS / TLS — Transport Encryption & Server Identity                 |
+-----------------------------------------------------------------------+
```

### 6.1 What OIDC Adds to OAuth 2.0
1. **`openid` Scope:** Including `scope=openid` (often with `profile` and `email`) in `/oauth2/authorize` signals the Authorization Server to execute an OIDC flow.
2. **The ID Token (Always a Signed JWT):** Returned alongside the Access Token, containing standardized identity claims about the authentication event:
   ```json
   {
     "iss": "http://localhost:8180/realms/eazybankdev",
     "sub": "8d4c91a2-7b22-4c11-9e10-123456789abc",
     "aud": "eazypublicclient",
     "exp": 1732678000,
     "iat": 1732648000,
     "auth_time": 1732647995,
     "nonce": "n-0S6_WzA2Mj",
     "email": "happy@example.com",
     "preferred_username": "happy"
   }
   ```
3. **`/userinfo` Endpoint:** Standard OIDC endpoint returning additional user profile attributes when invoked with the Access Token.
4. **OIDC Discovery (`/.well-known/openid-configuration`):** Standard JSON document publishing `issuer`, `authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`, and `jwks_uri` for zero-config client/resource-server setup.

### 6.2 Token Comparison Matrix: Access Token vs. ID Token vs. Refresh Token

| Dimension | Access Token | ID Token (OIDC) | Refresh Token |
| :--- | :--- | :--- | :--- |
| **Protocol Origin** | OAuth 2.0 | OpenID Connect (OIDC) | OAuth 2.0 |
| **Intended Audience (`aud`)** | **Resource Server** (Backend APIs) | **Client Application** (SPA / Web Backend) | **Authorization Server** (`/oauth2/token`) |
| **Format** | Self-contained **JWT** or **Opaque** string | Always a signed **JWT** (RFC 7519) | Opaque string |
| **Primary Purpose** | Authorizes API requests (`Bearer <token>`) based on scopes/roles. | Proves user authentication and conveys user identity (`sub`, `email`). | Obtains new Access Tokens silently after expiry. |
| **Transmission Rule** | Sent in `Authorization: Bearer` header to APIs. | Consumed **only by the Client**; never sent to Resource Servers. | Sent **only to the AS** `/oauth2/token` endpoint. |

---

## 7. Production Security & Threat Mitigation Checklist

- **Enforce `state` & `nonce` Validation:** Always validate the `state` parameter on OAuth callbacks to defeat CSRF, and verify the OIDC `nonce` claim inside the ID Token to prevent token replay attacks.
- **Exact `redirect_uri` Allowlisting:** Never permit wildcard redirect URIs (`https://*.example.com/*`); an open redirector allows attackers to steal authorization codes.
- **Validate `iss` and `aud` Claims:** A Resource Server must verify both the cryptographic signature and that `iss` matches the trusted Authorization Server and `aud` (or client/resource scope) permits access to this specific API—preventing **Confused Deputy** token-reuse attacks across services.
- **Keep Access Token Lifetimes Short:** When using stateless JWTs, restrict Access Token TTL to 5–15 minutes and rely on rotating Refresh Tokens (`reuseRefreshTokens(false)`) for long-lived user sessions.
