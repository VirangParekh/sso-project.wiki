This document defines the architectural topology, communication boundaries, and operational interaction models for the **Supplementary APIs** integrated into the Custom IAM/SSO ecosystem [2, 7, 10]. These APIs extend the baseline OpenID Connect / OAuth 2.0 PKCE protocol engine [2, 4] to provide comprehensive user lifecycle management, multi-factor authentication (MFA), active device session control, dynamic client registration (RFC 7591), fine-grained authorization (ABAC), and Single Logout (SLO) [7, 10].

---

## 1. Architectural Context & Operational Planes

The IAM Server operates at the center of three distinct operational interaction planes [2, 7, 10]:

1. **Client Interface Plane (Public Client Layer)**: Consumed by native mobile applications (**Android SDK**, **iOS Framework**) and Web SPAs [2, 10]. Enforces mandatory **TLS Encryption (`https`)** [4, 9] and integrates with hardware security modules (**Android Keystore** / `EncryptedSharedPreferences` and **iOS Keychain Services**) for persistent credential storage [2].
2. **Resource Server Interface Plane (Machine-to-Machine Layer)**: Interfaced by the **Spring Boot API Backend** and API Gateways [7, 10]. Enables dynamic discovery, bare public key fetching (`/.well-known/jwks.json`) for stateless **RS256** token verification [4, 7], RFC 7662 introspection [7, 10], and dynamic client provisioning [10].
3. **Shared Security & Telemetry Plane**: Connects both public clients and backend resource servers to perform real-time security threat reporting and synchronized session teardown (Single Logout) [2, 7, 10].

---

## 2. System Architecture Topology (Mermaid.js)

```mermaid
graph TD
    subgraph "Public Client Domain (Mobile & Web)"
        Android["Android SDK <br> (Keystore Storage)"]
        iOS["iOS Framework <br> (Keychain Storage)"]
        Web[Web SPA Client]
    end

    subgraph "IAM Server Core (Identity Provider)"
        subgraph Core Protocol Engine
            OIDC[OIDC & OAuth 2.0 PKCE Core <br> /oauth2/authorize, /oauth2/token]
        end

        subgraph Client Supplementary Services
            AccountSvc[User Registration & Recovery Service]
            MfaSvc[MFA Engine <br> TOTP / WebAuthn]
            SessionSvc[Device Session & Hardware Revocation]
        end

        subgraph Resource Server Supplementary Services
            ClientRegSvc[Dynamic Client Provisioning <br> RFC 7591]
            AbacSvc[Fine-Grained ABAC Engine]
            JwksSyncSvc[JWKS Cache Invalidation Webhook]
        end

        subgraph Shared Security Engine
            SloEngine[Single Logout Engine <br> Front & Back-Channel]
            TelemetryEngine[Security Threat Telemetry Hub]
        end
    end

    subgraph "Resource Server Domain (Service Provider)"
        SpringBoot["Spring Boot API Server <br> (Stateless RS256 Validation)"]
    end

    %% Client Interactions
    Android -- 1. PKCE Auth & Tokens --> OIDC
    iOS -- 1. PKCE Auth & Tokens --> OIDC
    
    Android -- 2. Account & MFA Mgmt --> AccountSvc
    iOS -- 2. Account & MFA Mgmt --> AccountSvc
    
    Android -- 3. Hardware Session Control --> SessionSvc
    iOS -- 3. Hardware Session Control --> SessionSvc

    %% Resource Server Interactions
    SpringBoot -- 4. JWKS Fetch & Introspection --> OIDC
    SpringBoot -- 5. Dynamic Client Provisioning --> ClientRegSvc
    SpringBoot -- 6. Dynamic ABAC Checks --> AbacSvc

    %% Shared Security Flows
    Android -- 7. Telemetry Events --> TelemetryEngine
    SpringBoot -- 7. Telemetry Events --> TelemetryEngine
    
    OIDC -- 8. Back-Channel Logout POST --> SpringBoot
    JwksSyncSvc -- 9. Key Rotation Event --> SpringBoot
```

---

## 3. Subsystem Breakdown & Functional Specifications

### 3.1 Client Interface Supplementary Subsystems

* **User Self-Registration & Onboarding (`/api/v1/users/register`, `/api/v1/auth/verify-email`)**:
  * Allows users to create identity records prior to launching PKCE authorization flows [10].
  * Generates short-lived verification tokens delivered out-of-band to validate primary email ownership [10].
* **Self-Service Credential Management (`/api/v1/users/me/password`, `/api/v1/auth/*-password`)**:
  * Implements secure password recovery workflows utilizing single-use, time-bound recovery tokens [10].
  * Enables authenticated users to rotate credentials securely [10].
* **Multi-Factor Authentication Engine (`/oauth2/mfa/enroll`, `/oauth2/mfa/verify`)**:
  * Provisions TOTP secrets (QR codes) or registers WebAuthn/Passkey public keys [10].
  * Intercepts authorization flows to enforce secondary factor challenges before authorization codes are released [10].
* **Hardware Device Session Manager (`/api/v1/users/me/sessions`)**:
  * Tracks active hardware sessions, binding refresh tokens to device hardware IDs [2, 10].
  * Enables end-users to remotely revoke refresh tokens stored in hardware Keystore/Keychain modules on lost or stolen devices [2, 10].

### 3.2 Resource Server Interface Supplementary Subsystems

* **Dynamic Client Provisioning Engine (`/api/v1/clients` - RFC 7591)**:
  * Programmatically registers new Spring Boot microservices or client apps [10].
  * Assigns client identifiers, allowed grant types (`authorization_code`, `refresh_token`), and pre-registered `redirect_uri` lists [2, 10].
* **Fine-Grained ABAC Evaluation PDP (`/oauth2/permissions/check`)**:
  * Serves as a centralized Policy Decision Point (PDP) [10].
  * Allows the Spring Boot server to perform dynamic, attribute-based access control evaluations when static JWT claim scopes are insufficient [7, 10].
* **JWKS Cache Sync Webhook (`/api/v1/events/jwks-rotation`)**:
  * Dispatches real-time event notifications to Spring Boot instances when an RS256 key rotation occurs [7, 10].
  * Triggers immediate invalidation of cached public key sets fetched from `/.well-known/jwks.json` [7].

### 3.3 Dual-Interface Shared Subsystems

* **Single Logout (SLO) Engine (`/oauth2/logout`, `/oauth2/backchannel-logout`)**:
  * Coordinates session teardown across public clients and backend resource servers [2, 7, 10].
  * Executes **Back-Channel Logout** by delivering signed Logout Tokens directly to registered Spring Boot endpoints via out-of-band HTTP POST requests [7, 10].
* **Security Telemetry Ingestion Engine (`/api/v1/security/telemetry`)**:
  * Collects real-time security events from native mobile SDKs (e.g., detected OS jailbreaking, debugger attachment) and Spring Boot backends (e.g., token replay attempts) [2, 7].
  * Automatically revokes active user sessions upon detecting critical risk indicators [2, 10].

---

## 4. Data Schemas & Payload Specifications

### 4.1 Device Session Schema (Client Interface)
```json
{
  "session_id": "sess_8a72b91c4e",
  "device_name": "Pixel 8 Pro",
  "device_os": "Android 14",
  "ip_address": "198.51.100.45",
  "last_active": 1788968400,
  "is_current": true
}
```

### 4.2 Back-Channel Logout Token Schema (Shared SLO)
```json
{
  "iss": "https://iam.example.com",
  "sub": "usr_9f83a21b4e",
  "aud": "springboot_resource_server_id",
  "iat": 1788968400,
  "jti": "log_7x821a0b3c",
  "events": {
    "http://schemas.openid.net/event/backchannel-logout": {}
  }
}
```

### 4.3 Security Telemetry Event Schema (Shared Telemetry)
```json
{
  "event_id": "evt_991823ab",
  "event_type": "JAILBREAK_DETECTED",
  "client_id": "mobile_android_client_id",
  "timestamp": 1788968400,
  "device_info": {
    "platform": "Android",
    "os_version": "14"
  },
  "details": "Root binary detected at /system/xbin/su."
}
```

---

## 5. Alternative Solutions Considered

| Architectural Dimension | Chosen Solution | Alternative Evaluated | Rejection Rationale |
| :--- | :--- | :--- | :--- |
| **Session Teardown** | OIDC Back-Channel Logout (`/oauth2/backchannel-logout`) [7, 10] | Pure Client-side Session Purging [2] | Client-only clearing leaves Spring Boot token caches and active backend sessions open until JWT expiration [7]. |
| **Authorization Evaluation** | Hybrid (Stateless RS256 JWT Scopes + Centralized ABAC PDP) [7, 10] | Full Centralized Introspection on Every Request [7] | Querying the IAM server on every API call degrades performance and destroys stateless backend scalability [7]. |
| **Key Invalidation** | Real-Time Webhook Push (`/api/v1/events/jwks-rotation`) [7, 10] | Time-To-Live (TTL) Polling Only [7] | TTL polling introduces a delay window during key rotation where Spring Boot may reject valid tokens signed with new keys [7]. |

***

*All architectural boundaries and security mechanisms conform to the OpenID Connect Core 1.0 and OAuth 2.0 specifications established in the baseline system specifications [2, 4, 5, 7, 10].*
