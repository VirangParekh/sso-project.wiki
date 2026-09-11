This engineering guide provides a production-grade **Architecture Design Document (ADD)** defining the end-to-end execution flows and request validation mechanics for the **IAM Server (Identity Provider)** [1, 10]. It traces every REST API endpoint from the **Presentation Layer (RestController)** through the **Domain Service Layer (@Service)** and **Data Access Layer (JpaRepository / DAO)** down to the persistent **Database Entities** [1, 5, 11].

---

## 1. Architectural Blueprint & Layer Isolation

The system enforces a **Layered (N-Tier) Architectural Pattern** [1] to isolate persistent database entities (`USERS`, `AUTHORIZATION_CODES`, `REFRESH_TOKENS`, `DEVICE_SESSIONS`) from public API contracts [1, 4, 11]:

* **Presentation Layer (`RestController`)**: Validates inbound HTTP payloads (`application/x-www-form-urlencoded` or `application/json`), enforces PKCE parameters, and serializes Request/Response DTOs [2].
* **Domain Service Layer (`@Service`)**: Executes core security logic (PKCE SHA-256 verification, RS256 JWT signing, Argon2id password verification) within atomic `@Transactional` boundaries [3].
* **Data Access Layer (`JpaRepository` / DAO)**: Encapsulates database operations against relational entities using index-backed query execution [4].
* **Framework Handoff Boundary**: Marks the boundary where Spring Security, Spring Data JPA, or in-memory caches take over request processing [8, 9].

---

## 2. Comprehensive Layer Mapping Matrix

| API Spec Endpoint Category | Presentation DTO Layer | Domain Service Component | Persistence Repository / DAO | Database Entity / Table |
| :--- | :--- | :--- | :--- | :--- |
| **Client Core Auth** (`/oauth2/authorize`) | `AuthorizationFormRequest` [5] | `AuthorizationService` [5] | `AuthorizationCodeRepository`, `OAuthClientRepository` [5] | `AUTHORIZATION_CODES`, `OAUTH_CLIENTS` [5] |
| **Client Token Exchange** (`/oauth2/token`) | `TokenRequestAuthorizationCode` -> `TokenResponse` [5] | `TokenIssuanceService` [5] | `AuthorizationCodeRepository`, `RefreshTokenRepository`, `DeviceSessionRepository` [5] | `AUTHORIZATION_CODES`, `REFRESH_TOKENS`, `DEVICE_SESSIONS` [5] |
| **Client User Profile** (`/userinfo`) | `UserInfoResponse` [5] | `UserProfileService` [5] | `UserRepository` [5] | `USERS` [5] |
| **Client Token Revocation** (`/oauth2/revoke`) | `TokenRevocationRequest` [23] | `TokenRevocationService` [23] | `RefreshTokenRepository` [18] | `REFRESH_TOKENS` [18] |
| **Client Registration** (`/api/v1/users/register`) | `UserRegistrationRequest` -> `UserAccountResponse` [5] | `UserOnboardingService` [5] | `UserRepository`, `UserCredentialRepository` [5] | `USERS`, `USER_CREDENTIALS` [5] |
| **Device Sessions** (`/api/v1/users/me/sessions`) | `DeviceSession[]` [5] | `SessionManagementService` [5] | `DeviceSessionRepository`, `RefreshTokenRepository` [5] | `DEVICE_SESSIONS`, `REFRESH_TOKENS` [5] |
| **Resource Introspection** (`/oauth2/introspect`) | `TokenIntrospectionRequest` -> `TokenIntrospectionResponse` [5] | `TokenIntrospectionService` [5] | `RefreshTokenRepository`, `UserRepository` [5] | `REFRESH_TOKENS`, `USERS` [5] |

---

## 3. Client Interface Core Protocol Sequence Flows

### 3.1 OAuth 2.0 / OIDC PKCE Authorization Flow (`GET /oauth2/authorize`)
Handles browser-based user authentication, exact-match redirect URI verification, and PKCE authorization code generation [2, 11].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK (Android/iOS)
    participant Ctrl as AuthorizationController
    participant Svc as AuthorizationService
    participant ClientRepo as OAuthClientRepository
    participant CodeRepo as AuthorizationCodeRepository
    participant DB as PostgreSQL (OAUTH_CLIENTS & AUTHORIZATION_CODES)

    Client->>Ctrl: GET /oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&scope=openid&code_challenge=...&code_challenge_method=S256
    Note over Ctrl: Validate required query parameters & scope=openid
    Ctrl->>Svc: processAuthorization(AuthorizationFormRequest DTO)
    Svc->>ClientRepo: findByClientId(client_id)
    ClientRepo->>DB: SELECT * FROM OAUTH_CLIENTS WHERE client_id = ?
    DB-->>ClientRepo: OAuthClientEntity
    ClientRepo-->>Svc: OAuthClientEntity
    Note over Svc: Verify redirect_uri exact match & PKCE S256 requirement
    Note over Svc: Authenticate user & capture consent decision
    Svc->>CodeRepo: save(AuthorizationCodeEntity)
    CodeRepo->>DB: INSERT INTO AUTHORIZATION_CODES (code, client_id, user_id, code_challenge, ...) VALUES (...)
    DB-->>CodeRepo: Persisted AuthorizationCodeEntity
    CodeRepo-->>Svc: AuthorizationCodeEntity
    Svc-->>Ctrl: Authorization Code String & State
    Ctrl-->>Client: HTTP 302 Found (Location: redirect_uri?code=...&state=...)
```

### 3.2 Token Exchange & Renewal Flow (`POST /oauth2/token`)
Exchanges a single-use authorization code or long-lived refresh token for an Access Token, signed RS256 ID Token, and Refresh Token [3, 11].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK (Android/iOS)
    participant Ctrl as TokenController
    participant Svc as TokenIssuanceService
    participant CodeRepo as AuthorizationCodeRepository
    participant UserRepo as UserRepository
    participant SessRepo as DeviceSessionRepository
    participant TokenRepo as RefreshTokenRepository
    participant DB as PostgreSQL (Database Entities)

    Client->>Ctrl: POST /oauth2/token (grant_type=authorization_code, code, redirect_uri, code_verifier)
    Note over Ctrl: Enforce application/x-www-form-urlencoded & no-store headers
    Ctrl->>Svc: issueTokens(TokenRequestAuthorizationCode DTO)
    Svc->>CodeRepo: findByCodeAndUsedFalse(code)
    CodeRepo->>DB: SELECT * FROM AUTHORIZATION_CODES WHERE code = ? AND used = false
    DB-->>CodeRepo: AuthorizationCodeEntity
    CodeRepo-->>Svc: AuthorizationCodeEntity
    Note over Svc: SHA-256 Hash code_verifier & match against code_challenge
    Note over Svc: Set AuthorizationCodeEntity.used = true (Prevent Replay)
    Svc->>CodeRepo: save(AuthorizationCodeEntity)
    CodeRepo->>DB: UPDATE AUTHORIZATION_CODES SET used = true WHERE id = ?
    
    Svc->>UserRepo: findById(user_id)
    UserRepo->>DB: SELECT * FROM USERS JOIN USER_ROLES JOIN ROLES WHERE id = ?
    DB-->>UserRepo: UserEntity with Role Authorities
    UserRepo-->>Svc: UserEntity

    Svc->>SessRepo: save(DeviceSessionEntity)
    SessRepo->>DB: INSERT INTO DEVICE_SESSIONS (id, user_id, hardware_device_id, ...) VALUES (...)
    
    Svc->>TokenRepo: save(RefreshTokenEntity)
    TokenRepo->>DB: INSERT INTO REFRESH_TOKENS (token_hash, user_id, device_session_id, ...) VALUES (...)
    
    Note over Svc: Generate & Sign RS256 JWT Access Token & ID Token
    Svc-->>Ctrl: TokenResponse DTO
    Ctrl-->>Client: HTTP 200 OK (access_token, token_type=Bearer, id_token, refresh_token)
```

### 3.3 UserInfo Profile Resolution Flow (`GET /userinfo`)
Resolves user profile claims for an authenticated client using an OAuth 2.0 Bearer Access Token [5, 11].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK (Android/iOS)
    participant Ctrl as UserInfoController
    participant SpringSec as Spring Security JWT Decoder (Framework Takeover)
    participant Svc as UserProfileService
    participant UserRepo as UserRepository
    participant DB as PostgreSQL (USERS Table)

    Client->>Ctrl: GET /userinfo (Authorization: Bearer <Access_Token>)
    Ctrl->>SpringSec: Intercept & Validate Bearer Token Signature (RS256 via JWKS)
    Note over SpringSec: Validate token expiration (exp), issuer (iss), & extract sub claim
    SpringSec-->>Ctrl: Authenticated SecurityContext (Subject ID / sub)
    Ctrl->>Svc: getUserProfile(subjectId)
    Svc->>UserRepo: findById(subjectId)
    UserRepo->>DB: SELECT id, username, email, email_verified, name FROM USERS WHERE id = ?
    DB-->>UserRepo: UserEntity
    UserRepo-->>Svc: UserEntity
    Note over Svc: Map UserEntity attributes to UserInfoResponse DTO
    Svc-->>Ctrl: UserInfoResponse DTO
    Ctrl-->>Client: HTTP 200 OK (sub, name, email, email_verified)
```

### 3.4 Token Revocation Flow (`POST /oauth2/revoke`)
Invalidates active refresh tokens and triggers local credential cleanup in hardware storage (Android Keystore / iOS Keychain) [11, 18].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK (Android/iOS)
    participant Ctrl as TokenRevocationController
    participant Svc as TokenRevocationService
    participant TokenRepo as RefreshTokenRepository
    participant DB as PostgreSQL (REFRESH_TOKENS Table)

    Client->>Ctrl: POST /oauth2/revoke (token, token_type_hint=refresh_token, client_id)
    Ctrl->>Svc: revokeToken(TokenRevocationRequest DTO)
    Note over Svc: Calculate SHA-256 hash of incoming token string
    Svc->>TokenRepo: findByTokenHash(tokenHash)
    TokenRepo->>DB: SELECT * FROM REFRESH_TOKENS WHERE token_hash = ?
    DB-->>TokenRepo: RefreshTokenEntity
    TokenRepo-->>Svc: RefreshTokenEntity
    Note over Svc: Set RefreshTokenEntity.revoked = true
    Svc->>TokenRepo: save(RefreshTokenEntity)
    TokenRepo->>DB: UPDATE REFRESH_TOKENS SET revoked = true WHERE id = ?
    DB-->>TokenRepo: Update Acknowledged
    Svc-->>Ctrl: Revocation Confirmation
    Ctrl-->>Client: HTTP 200 OK (Empty Body)
    Note over Client: Purge stored tokens from Android Keystore / iOS Keychain
```

---

## 4. Client Account, Recovery, MFA & Session Sequence Flows

### 4.1 User Self-Registration Flow (`POST /api/v1/users/register`)
Provisions new user accounts and salted credentials prior to initiating PKCE authorization [5, 14].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK / Web
    participant Ctrl as UserOnboardingController
    participant Svc as UserOnboardingService
    participant UserRepo as UserRepository
    participant CredRepo as UserCredentialRepository
    participant DB as PostgreSQL (USERS & USER_CREDENTIALS)

    Client->>Ctrl: POST /api/v1/users/register (UserRegistrationRequest DTO)
    Ctrl->>Svc: registerUser(UserRegistrationRequest DTO)
    Svc->>UserRepo: existsByEmail(email)
    UserRepo->>DB: SELECT COUNT(*) FROM USERS WHERE email = ?
    DB-->>UserRepo: 0 (Available)
    
    Note over Svc: Generate Immutable UUID for UserEntity.id (OIDC sub claim)
    Svc->>UserRepo: save(UserEntity)
    UserRepo->>DB: INSERT INTO USERS (id, username, email, account_status, ...) VALUES (...)
    DB-->>UserRepo: Persisted UserEntity
    
    Note over Svc: Salt & Hash password using Argon2id / BCrypt
    Svc->>CredRepo: save(UserCredentialEntity)
    CredRepo->>DB: INSERT INTO USER_CREDENTIALS (user_id, password_hash, algorithm) VALUES (...)
    DB-->>CredRepo: Persisted UserCredentialEntity
    
    Svc-->>Ctrl: UserAccountResponse DTO
    Ctrl-->>Client: HTTP 201 Created (UserAccountResponse DTO)
```

### 4.2 Credential Recovery & Reset Flow (`POST /api/v1/auth/forgot-password` & `/reset-password`)
Generates out-of-band recovery tokens and updates user credential records [14, 23].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK / Web
    participant Ctrl as PasswordRecoveryController
    participant Svc as PasswordRecoveryService
    participant UserRepo as UserRepository
    participant CredRepo as UserCredentialRepository
    participant DB as PostgreSQL (USERS & USER_CREDENTIALS)

    Client->>Ctrl: POST /api/v1/auth/reset-password (token, new_password)
    Ctrl->>Svc: resetPassword(ResetPasswordRequest DTO)
    Note over Svc: Validate recovery token & extract associated user_id
    Svc->>UserRepo: findById(userId)
    UserRepo->>DB: SELECT * FROM USERS WHERE id = ?
    DB-->>UserRepo: UserEntity
    
    Note over Svc: Salt & Hash new_password using Argon2id
    Svc->>CredRepo: findByUserId(userId)
    CredRepo->>DB: SELECT * FROM USER_CREDENTIALS WHERE user_id = ?
    DB-->>CredRepo: UserCredentialEntity
    Note over Svc: Update password_hash & algorithm attributes
    Svc->>CredRepo: save(UserCredentialEntity)
    CredRepo->>DB: UPDATE USER_CREDENTIALS SET password_hash = ? WHERE id = ?
    
    Svc-->>Ctrl: Password Reset Confirmation
    Ctrl-->>Client: HTTP 200 OK (Password Reset Successfully)
```

### 4.3 Multi-Factor Authentication Verification Flow (`POST /oauth2/mfa/verify`)
Evaluates secondary TOTP or WebAuthn/Passkey challenges during multi-step login flows [19, 23].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK / Web
    participant Ctrl as MfaController
    participant Svc as MfaService
    participant MfaRepo as MfaCredentialRepository
    participant DB as PostgreSQL (MFA_CREDENTIALS Table)

    Client->>Ctrl: POST /oauth2/mfa/verify (mfa_token, passcode)
    Ctrl->>Svc: verifyChallenge(MfaVerificationRequest DTO)
    Note over Svc: Extract user_id bound to short-lived mfa_token
    Svc->>MfaRepo: findByUserIdAndEnabledTrue(userId)
    MfaRepo->>DB: SELECT * FROM MFA_CREDENTIALS WHERE user_id = ? AND enabled = true
    DB-->>MfaRepo: MfaCredentialEntity
    MfaRepo-->>Svc: MfaCredentialEntity
    
    Note over Svc: Decrypt secret_data & evaluate TOTP passcode / WebAuthn signature
    Svc-->>Ctrl: MFA Challenge Verification Result
    Ctrl-->>Client: HTTP 200 OK (MFA Challenge Verified)
```

### 4.4 Hardware Session Enumeration & Remote Kill Flow (`DELETE /api/v1/users/me/sessions/{sessionId}`)
Enumerates active hardware devices and revokes remote refresh tokens bound to hardware keychains [11, 18].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK (Android/iOS)
    participant Ctrl as DeviceSessionController
    participant Svc as SessionManagementService
    participant SessRepo as DeviceSessionRepository
    participant TokenRepo as RefreshTokenRepository
    participant DB as PostgreSQL (DEVICE_SESSIONS & REFRESH_TOKENS)

    Client->>Ctrl: DELETE /api/v1/users/me/sessions/{sessionId} (Authorization: Bearer <Access_Token>)
    Ctrl->>Svc: revokeRemoteSession(subjectId, sessionId)
    Svc->>SessRepo: findByIdAndUserId(sessionId, subjectId)
    SessRepo->>DB: SELECT * FROM DEVICE_SESSIONS WHERE id = ? AND user_id = ?
    DB-->>SessRepo: DeviceSessionEntity
    
    Note over Svc: Set DeviceSessionEntity.revoked = true
    Svc->>SessRepo: save(DeviceSessionEntity)
    SessRepo->>DB: UPDATE DEVICE_SESSIONS SET revoked = true WHERE id = ?
    
    Svc->>TokenRepo: revokeAllByDeviceSessionId(sessionId)
    TokenRepo->>DB: UPDATE REFRESH_TOKENS SET revoked = true WHERE device_session_id = ?
    DB-->>TokenRepo: Update Acknowledged
    
    Svc-->>Ctrl: Session Revocation Result
    Ctrl-->>Client: HTTP 200 OK (Session Revoked)
```

---

## 5. Resource Server Machine-to-Machine Sequence Flows

### 5.1 OIDC Provider Discovery Metadata Flow (`GET /.well-known/openid-configuration`)
Exposes provider configuration metadata for Spring Boot Resource Server auto-configuration without database access [23].

```mermaid
sequenceDiagram
    autonumber
    actor ResourceServer as Spring Boot Resource Server / Gateway
    participant Ctrl as DiscoveryController
    participant SpringEnv as Spring Framework In-Memory Cache (Framework Takeover)

    ResourceServer->>Ctrl: GET /.well-known/openid-configuration
    Ctrl->>SpringEnv: Read OpenIDProviderConfiguration Properties
    Note over SpringEnv: Serves statically configured issuer, endpoints, & RS256 algorithms
    SpringEnv-->>Ctrl: OpenIDProviderConfiguration DTO
    Ctrl-->>ResourceServer: HTTP 200 OK (JSON Metadata Payload)
```

### 5.2 JWKS Public Signing Key Retrieval Flow (`GET /.well-known/jwks.json`)
Publishes bare public RSA keys for stateless backend Access Token verification [11, 23].

```mermaid
sequenceDiagram
    autonumber
    actor ResourceServer as Spring Boot Resource Server (JwtDecoder)
    participant Ctrl as JwksController
    participant KeyMgr as KeyManagementService
    participant JWKSource as Spring Security JWKSource (Framework Takeover)

    ResourceServer->>Ctrl: GET /.well-known/jwks.json
    Ctrl->>KeyMgr: getPublicJwkSet()
    KeyMgr->>JWKSource: Load Active Public KeyPair (kid: iam-rsa-key-2026-01)
    Note over JWKSource: Extracts bare RSA public key components (kty: RSA, alg: RS256, n, e)
    JWKSource-->>KeyMgr: JWKSet Representation
    KeyMgr-->>Ctrl: JWKSResponse DTO
    Ctrl-->>ResourceServer: HTTP 200 OK (Bare Public JWK Keys)
    Note over ResourceServer: Cache public keys in-memory for stateless JWT signature checks
```

### 5.3 OAuth 2.0 Token Introspection Flow (`POST /oauth2/introspect`)
Validates active token status and retrieves embedded claim scopes via RFC 7662 [23].

```mermaid
sequenceDiagram
    autonumber
    actor ResourceServer as Spring Boot Resource Server / Gateway
    participant Ctrl as IntrospectionController
    participant Svc as TokenIntrospectionService
    participant TokenRepo as RefreshTokenRepository
    participant UserRepo as UserRepository
    participant DB as PostgreSQL (REFRESH_TOKENS & USERS)

    ResourceServer->>Ctrl: POST /oauth2/introspect (token=...) (Authorization: Basic <client_credentials>)
    Note over Ctrl: Authenticate Resource Server using HTTP Basic Auth
    Ctrl->>Svc: introspectToken(TokenIntrospectionRequest DTO)
    Note over Svc: Calculate SHA-256 hash of presented token string
    Svc->>TokenRepo: findByTokenHash(tokenHash)
    TokenRepo->>DB: SELECT * FROM REFRESH_TOKENS WHERE token_hash = ?
    DB-->>TokenRepo: RefreshTokenEntity
    
    Svc->>UserRepo: findById(user_id)
    UserRepo->>DB: SELECT username, account_status FROM USERS WHERE id = ?
    DB-->>UserRepo: UserEntity
    
    Note over Svc: Evaluate exp, revoked status, & active account_status
    Svc-->>Ctrl: TokenIntrospectionResponse DTO (active: true/false, sub, scope, exp)
    Ctrl-->>ResourceServer: HTTP 200 OK (TokenIntrospectionResponse DTO)
```

### 5.4 Dynamic Client Registration Flow (`POST /api/v1/clients`)
Provisions new client applications, redirect URIs, and scope permissions dynamically via RFC 7591 [16, 23].

```mermaid
sequenceDiagram
    autonumber
    actor Admin as DevOps Pipeline / Admin Tool
    participant Ctrl as ClientRegistrationController
    participant Svc as ClientRegistrationService
    participant ClientRepo as OAuthClientRepository
    participant DB as PostgreSQL (OAUTH_CLIENTS & OAUTH_CLIENT_REDIRECT_URIS)

    Admin->>Ctrl: POST /api/v1/clients (ClientRegistrationRequest DTO) (Authorization: Basic <admin_creds>)
    Ctrl->>Svc: registerClient(ClientRegistrationRequest DTO)
    Note over Svc: Generate client_id & hashed client_secret (if CONFIDENTIAL)
    Svc->>ClientRepo: save(OAuthClientEntity)
    ClientRepo->>DB: INSERT INTO OAUTH_CLIENTS (client_id, client_type, require_pkce, ...) VALUES (...)
    ClientRepo->>DB: INSERT INTO OAUTH_CLIENT_REDIRECT_URIS (client_fk, redirect_uri) VALUES (...)
    DB-->>ClientRepo: Persisted Client Entity Graph
    
    Svc-->>Ctrl: ClientRegistrationResponse DTO
    Ctrl-->>Admin: HTTP 201 Created (client_id, client_secret)
```

### 5.5 Fine-Grained ABAC Policy Evaluation Flow (`POST /oauth2/permissions/check`)
Evaluates dynamic attribute-based policies for Resource Server authorization decisions [23].

```mermaid
sequenceDiagram
    autonumber
    actor ResourceServer as Spring Boot Resource Server
    participant Ctrl as PolicyDecisionController
    participant Svc as AbacEvaluationService
    participant UserRepo as UserRepository
    participant DB as PostgreSQL (USERS, USER_ROLES, ROLES)

    ResourceServer->>Ctrl: POST /oauth2/permissions/check (PermissionCheckRequest DTO)
    Ctrl->>Svc: evaluatePolicy(PermissionCheckRequest DTO)
    Svc->>UserRepo: findBySubjectWithRoles(subject)
    UserRepo->>DB: SELECT * FROM USERS JOIN USER_ROLES JOIN ROLES WHERE id = ?
    DB-->>UserRepo: UserEntity Graph with Roles
    
    Note over Svc: Evaluate subject roles, resource attributes, & requested action
    Svc-->>Ctrl: PermissionCheckResponse DTO (allowed: true/false)
    Ctrl-->>ResourceServer: HTTP 200 OK (PermissionCheckResponse DTO)
```

---

## 6. Shared Dual-Interface Sequence Flows (SLO & Telemetry)

### 6.1 Single Logout (SLO) Flow (`GET /oauth2/logout` & `POST /oauth2/backchannel-logout`)
Coordinates front-channel cookie clearing and out-of-band Back-Channel Logout POSTs to Spring Boot resource servers [20, 23].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK / Web
    participant Ctrl as LogoutController
    participant Svc as SingleLogoutService
    participant TokenRepo as RefreshTokenRepository
    participant SpringBoot as Spring Boot Resource Server
    participant DB as PostgreSQL (REFRESH_TOKENS Table)

    Client->>Ctrl: GET /oauth2/logout?id_token_hint=...&post_logout_redirect_uri=...
    Ctrl->>Svc: processSingleLogout(id_token_hint)
    Note over Svc: Extract subject (sub) from id_token_hint & invalidate refresh tokens
    Svc->>TokenRepo: revokeAllByUserId(subject)
    TokenRepo->>DB: UPDATE REFRESH_TOKENS SET revoked = true WHERE user_id = ?
    DB-->>TokenRepo: Tokens Revoked
    
    Note over Svc: Generate signed OIDC Logout Token
    Svc->>SpringBoot: POST /oauth2/backchannel-logout (logout_token)
    Note over SpringBoot: Invalidate local user session & token cache
    SpringBoot-->>Svc: HTTP 200 OK
    
    Svc-->>Ctrl: Logout Complete
    Ctrl-->>Client: HTTP 302 Found (Location: post_logout_redirect_uri)
```

### 6.2 Security Telemetry Ingestion Flow (`POST /api/v1/security/telemetry`)
Ingests client/server threat reports (jailbreak detection, token misuse) into security audit logs [20, 23].

```mermaid
sequenceDiagram
    autonumber
    actor Client as Native Mobile SDK (Android/iOS)
    participant Ctrl as SecurityTelemetryController
    participant Svc as ThreatIntelligenceService
    participant AuditRepo as SecurityAuditRepository
    participant DB as PostgreSQL / Audit Log Engine

    Client->>Ctrl: POST /api/v1/security/telemetry (SecurityTelemetryEvent DTO)
    Ctrl->>Svc: ingestTelemetry(SecurityTelemetryEvent DTO)
    Note over Svc: Inspect event_type (e.g., JAILBREAK_DETECTED) & flag account risks
    Svc->>AuditRepo: save(SecurityAuditEvent)
    AuditRepo->>DB: INSERT INTO SECURITY_AUDIT_LOGS (...) VALUES (...)
    DB-->>AuditRepo: Persisted Audit Event
    
    Svc-->>Ctrl: Ingestion Acknowledged
    Ctrl-->>Client: HTTP 202 Accepted
```

---

## 7. Request Validation Architecture & Validator Taxonomy

To guarantee strict security boundaries, prevent injection attacks, and abide by OpenID Connect specifications, inbound requests are evaluated across **five distinct validation tiers**:

```mermaid
graph TD
    Client[Inbound HTTP Request] --> Tier1[1. Framework Security Filters]
    Tier1 -->|Bearer / Basic Auth Passed| Tier2["2. Declarative Bean Validation @Valid"]
    Tier2 -->|Structural Payload Valid| Tier3[3. Custom Constraint Validators]
    Tier3 -->|Custom Syntax Valid| Tier4[4. Domain Cryptographic Validators]
    Tier4 -->|Crypto & Hashes Verified| Tier5[5. Database State & Replay Validators]
    Tier5 --> ControllerService[Service Layer Processing & DB Transaction]
```

### 7.1 Validation Implementation Methods

1. **Method 1: Framework Security Filters (`SecurityFilterChain` / `JwtDecoder`)**:
   * Executed automatically in the Spring Security filter chain before reaching the `@RestController`. Intercepts HTTP headers (`Authorization: Bearer <token>` or `Basic <credentials>`), verifies RS256 cryptographic signatures via JWKS, checks token expiration (`exp`), and validates issuer (`iss`).
2. **Method 2: Declarative Bean Validation (JSR-380 / `@Valid`)**:
   * Executed at the Presentation Binding Layer. Annotates Request DTO fields (`@NotNull`, `@NotBlank`, `@Email`, `@Size`, `@Pattern`) to reject structurally invalid HTTP JSON bodies instantly with `HTTP 400 Bad Request`.
3. **Method 3: Custom Spring Constraint Annotations (`@Constraint` / `ConstraintValidator`)**:
   * Custom programmatic rules for domain syntax (e.g., validating mobile deep-link URI schemes like `com.company.app://oauth2redirect` or verifying PKCE parameter co-occurrence).
4. **Method 4: Domain Security & Cryptographic Validators (`Service` Layer Strategy Classes)**:
   * Encapsulates security computation (calculating SHA-256 verifier hashes for PKCE, checking Argon2id password hashes, TOTP time-skew windows, or FIDO2/WebAuthn assertions).
5. **Method 5: Database State & Replay Prevention Validators (`Repository` / Transactional Service)**:
   * Performs real-time relational state verification (verifying single-use authorization code replay `used=false`, checking exact `redirect_uri` matches against `oauth_client_redirect_uris`, and verifying account `ACTIVE` status).

---

### 7.2 Exhaustive API Request Validation Taxonomy

| Endpoint Path | Primary Validator Category | Validation Method & Layer | Specific Verification Rules & Operational Actions |
| :--- | :--- | :--- | :--- |
| **`/oauth2/authorize`** | Client & Redirect URI Validator | Method 3 (Custom Constraint) + Method 5 (DB State) | • Verifies `client_id` exists in `OAUTH_CLIENTS`.<br>• Performs exact-string match of `redirect_uri` against `OAUTH_CLIENT_REDIRECT_URIS`.<br>• Enforces `scope` contains `openid`. |
| **`/oauth2/authorize`** | PKCE Parameter Validator | Method 2 (Bean `@Valid`) + Method 3 (Custom) | • Requires `code_challenge` string.<br>• Enforces `code_challenge_method=S256`. |
| **`/oauth2/token`** | PKCE Verifier Hash Validator | Method 4 (Domain Crypto Strategy) | • Calculates Base64URL(SHA-256(`code_verifier`)).<br>• Matches hash against stored `code_challenge` in `AUTHORIZATION_CODES`. |
| **`/oauth2/token`** | Single-Use Replay Validator | Method 5 (DB Transactional State) | • Checks `used=false` on `AUTHORIZATION_CODES`.<br>• Marks `used=true` instantly to block authorization code replay. |
| **`/oauth2/token`** | Refresh Token Hash Validator | Method 4 (Domain Crypto) + Method 5 (DB State) | • Computes SHA-256(`refresh_token`).<br>• Queries `REFRESH_TOKENS` where `revoked=false` and `expires_at > NOW()`. |
| **`/userinfo`** | Bearer JWT Signature Validator | Method 1 (Spring Security `JwtDecoder`) | • Validates RS256 JWS signature using bare JWKS public keys.<br>• Checks `exp` timestamp, `iss` issuer match, and presence of `sub` claim. |
| **`/oauth2/revoke`** | Token Hint & Ownership Validator | Method 2 (Bean `@Valid`) + Method 5 (DB State) | • Validates non-null `token` string.<br>• Computes SHA-256 hash and updates `REFRESH_TOKENS.revoked = true`. |
| **`/api/v1/users/register`** | Structural Payload Validator | Method 2 (JSR-380 `@Valid`) | • Enforces `@Email` syntax, `@NotBlank` username, and password complexity patterns. |
| **`/api/v1/users/register`** | Identity Uniqueness Validator | Method 5 (DB Repository Query) | • Executes `existsByEmail(email)` and `existsByUsername(username)` prior to entity persistence. |
| **`/api/v1/auth/reset-password`** | Recovery Token Validator | Method 4 (Domain Crypto) + Method 5 (DB State) | • Validates signed recovery token signature and unexpired timestamp.<br>• Enforces single-use recovery token consumption. |
| **`/oauth2/mfa/verify`** | Cryptographic Secondary Factor Validator | Method 4 (Domain Crypto Strategy) | • Evaluates TOTP passcode against decrypted `secret_data` within a 30-second time-skew window.<br>• Validates WebAuthn/Passkey cryptographic client data assertions. |
| **`/api/v1/users/me/sessions/{sessionId}`** | Session Ownership & Hardware Validator | Method 1 (Spring Security) + Method 5 (DB State) | • Extracts `sub` claim from Bearer JWT.<br>• Verifies authenticated user owns `sessionId` in `DEVICE_SESSIONS` before revocation. |
| **`/oauth2/introspect`** | Client Credentials Validator | Method 1 (HTTP Basic Auth Filter) | • Validates Resource Server `client_id` and `client_secret` via `client_secret_basic`. |
| **`/oauth2/introspect`** | Token Active Status Validator | Method 5 (DB State Query) | • Computes SHA-256 token hash.<br>• Inspects `revoked` flag and `expires_at` timestamp; returns `active: true/false`. |
| **`/api/v1/clients`** | Admin Security & Redirect URI Validator | Method 1 (Spring Security) + Method 3 (Custom Syntax) | • Enforces `ROLE_ADMIN` authority.<br>• Enforces custom mobile scheme format (`app://oauth2redirect`) or `https://` syntax. |
| **`/oauth2/permissions/check`** | ABAC Policy Decision Validator | Method 4 (Domain Policy Engine) | • Evaluates user attributes, resource context, and requested actions against ABAC rules. |
| **`/oauth2/logout`** | ID Token Hint & Logout Token Validator | Method 4 (Domain Crypto Strategy) | • Validates RS256 signature on `id_token_hint`.<br>• Formulate and sign OIDC Back-Channel Logout Token (`events` claim). |
| **`/api/v1/security/telemetry`** | Threat Event Payload Validator | Method 2 (Bean `@Valid`) + Method 4 (Domain Strategy) | • Validates JSON event structure.<br>• Verifies device signature authenticity for jailbreak/rooting telemetry reports. |

---

## 8. Key Operational & Security Guarantees

* **Zero Credential Exposure**: Hashed passwords (`password_hash`) and MFA secrets (`secret_data`) remain strictly in the Data Access layer and are never serialized into public API DTOs [6].
* **Immutable Subject Anchor (`sub`)**: The primary key `USERS.id` serves as the immutable OIDC Subject Identifier (`sub`) across all token issuance and user profile resolution flows [11].
* **Stateless RS256 Verification**: User authorities and scopes are encoded into signed JWTs, allowing Spring Boot Resource Servers to validate permissions statelessly using bare JWKS public keys without database queries [11].
* **Hardware-Bound Refresh Tokens**: Refresh tokens are linked to `DEVICE_SESSIONS` and backed by Android Keystore / iOS Keychain modules, enabling granular remote session revocation [11].
