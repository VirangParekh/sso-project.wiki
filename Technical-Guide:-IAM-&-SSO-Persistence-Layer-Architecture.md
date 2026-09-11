<html><head></head><body><h1>Technical Guide: IAM &amp; SSO Persistence Layer Architecture</h1>
<p>This document provides a production-grade <strong>Data Architecture Design Document (ADD)</strong> for the <strong>IAM Server (Identity Provider)</strong> persistence layer. It defines the relational entity schema, entity-relationship topologies, field-level constraints, and subsystem alignments required to support <strong>OpenID Connect (OIDC) Core 1.0</strong>, <strong>OAuth 2.0 PKCE</strong> authorization flows, hardware-bound device sessions, and stateless <strong>Spring Boot Resource Server</strong> token validation.</p>
<hr>
<h2>1. Context &amp; Architectural Objectives</h2>
<p>The database schema acts as the central state engine for identity lifecycle, credential verification, authorization code generation, and active session tracking.</p>
<h3>Core Architectural Principles</h3>
<ul>
<li><strong>Immutable Subject Anchor (<code>sub</code>)</strong>: The primary key <code>users.id</code> serves as the immutable OIDC Subject Identifier (<code>sub</code>). It is embedded across all <strong>ID Tokens</strong>, <strong>Access Tokens</strong>, and <strong>UserInfo</strong> responses.</li>
<li><strong>PKCE Security Binding</strong>: Authorization codes persist cryptographic challenge hashes (<code>code_challenge</code>), challenge methods (<code>S256</code>), and client parameters to prevent authorization code interception attacks on public mobile clients.</li>
<li><strong>Hardware Device Session Control</strong>: Long-lived refresh tokens are linked to hardware device session records. This enables remote token revocation and hardware-backed credential storage in the <strong>Android Keystore</strong> and <strong>iOS Keychain Services</strong>.</li>
<li><strong>Stateless Backend Decoupling</strong>: User roles and scopes are mapped in the database and encoded directly into signed <strong>RS256 JWT Access Tokens</strong>. This allows the <strong>Spring Boot Server</strong> to execute stateless Role-Based Access Control (RBAC) without database round-trips.</li>
</ul>
<hr>
<h2>2. Comprehensive Entity-Relationship (ER) Diagram</h2>
<p>The following Mermaid.js diagram illustrates the 10 relational entities, full attribute schema, primary/foreign key relationships, and cardinalities across the system.</p>

```mermaid

erDiagram
    USERS {
        uuid id PK "Immutable OIDC sub claim"
        varchar_100 username "Unique user handle"
        varchar_255 email "User email address"
        boolean email_verified "OIDC email_verified claim"
        varchar_150 name "User full name"
        varchar_30 account_status "ACTIVE, LOCKED, DISABLED"
        timestamp_with_tz created_at "Registration timestamp"
    }

    USER_CREDENTIALS {
        uuid id PK "Credential identifier"
        uuid user_id FK 
        varchar_255 password_hash "Argon2id/BCrypt hash"
        varchar_50 algorithm "Hashing algorithm"
        timestamp_with_tz created_at "Creation timestamp"
    }

    ROLES {
        uuid id PK "Role identifier"
        varchar_50 name "ROLE_USER, ROLE_ADMIN"
    }

    USER_ROLES {
        uuid users_id PK_FK
        uuid roles_id PK_FK
    }

    OAUTH_CLIENTS {
        uuid id PK "Client identifier"
        varchar_100 client_id "Public OAuth client_id"
        varchar_255 client_secret "Hashed secret (null for public)"
        varchar_150 client_name "Human-readable app name"
        varchar_30 client_type "PUBLIC, CONFIDENTIAL"
        boolean require_pkce "Mandatory PKCE flag"
        varchar_255 grant_types "authorization_code, refresh_token"
        varchar_255 allowed_scopes "openid, profile, email"
    }

    OAUTH_CLIENT_REDIRECT_URIS {
        uuid id PK "Redirect URI identifier"
        uuid client_fk FK "References OAUTH_CLIENTS.id"
        varchar_500 redirect_uri "Exact-match redirect URI"
    }

    AUTHORIZATION_CODES {
        uuid id PK "Code identifier"
        varchar_255 code "Short-lived authorization code"
        varchar_100 client_id "Target client identifier"
        uuid user_id FK "References USERS.id"
        varchar_500 redirect_uri "Bound redirect URI"
        varchar_255 code_challenge "Base64URL SHA-256 challenge"
        varchar_10 code_challenge_method "Must be S256"
        varchar_255 scope "Authorized scopes"
        varchar_255 nonce "OIDC replay prevention nonce"
        timestamp_with_tz expires_at "Expiration timestamp"
        boolean used "Single-use flag"
    }

    DEVICE_SESSIONS {
        varchar_100 id PK "Session identifier"
        uuid user_id FK "References USERS.id"
        varchar_255 hardware_device_id "Hardware Key identifier"
        varchar_100 device_name "Device model name"
        varchar_50 device_os "Android 14, iOS 17"
        varchar_45 ip_address "Client IP address"
        timestamp_with_tz last_active "Activity timestamp"
        boolean revoked "Remote session kill flag"
    }

    REFRESH_TOKENS {
        uuid id PK "Token identifier"
        varchar_255 token_hash "SHA-256 token hash"
        uuid user_id FK "References USERS.id"
        varchar_100 client_id "Target client identifier"
        varchar_100 device_session_id FK "References DEVICE_SESSIONS.id"
        varchar_255 scope "Authorized scope string"
        timestamp_with_tz expires_at "Expiration timestamp"
        boolean revoked "Revocation flag"
    }

    MFA_CREDENTIALS {
        uuid id PK "Credential identifier"
        uuid user_id FK "References USERS.id"
        varchar_20 mfa_type "TOTP, WEBAUTHN"
        text secret_data "Encrypted TOTP/WebAuthn key"
        boolean enabled "MFA active status"
        timestamp_with_tz created_at "Enrollment timestamp"
    }

    USERS ||--o{ USER_CREDENTIALS : "authenticates_via"
    USERS ||--o{ USER_ROLES : "assigned"
    ROLES ||--o{ USER_ROLES : "defines"
    USERS ||--o{ MFA_CREDENTIALS : "configures"
    USERS ||--o{ DEVICE_SESSIONS : "owns"
    USERS ||--o{ AUTHORIZATION_CODES : "generates"
    USERS ||--o{ REFRESH_TOKENS : "issued_to"
    OAUTH_CLIENTS ||--o{ OAUTH_CLIENT_REDIRECT_URIS : "registers"
    OAUTH_CLIENTS ||--o{ AUTHORIZATION_CODES : "requests"
    OAUTH_CLIENTS ||--o{ REFRESH_TOKENS : "issues"
    DEVICE_SESSIONS ||--o{ REFRESH_TOKENS : "binds"
```
<hr>
<h2>3. Comprehensive Data Schema Specifications</h2>
<h3>3.1 Identity &amp; Credential Core Subsystem</h3>
<p>Contains primary user profiles and salted credential storage.</p>
<ul>
<li>
<p><strong><code>USERS</code> Table</strong>:</p>
<ul>
<li><code>id</code> (<code>UUID</code>, <code>PRIMARY KEY</code>): Immutable subject identifier matching the <code>sub</code> claim.</li>
<li><code>username</code> (<code>VARCHAR(100)</code>, <code>NOT NULL</code>, <code>UNIQUE</code>): Handle used during primary login.</li>
<li><code>email</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>, <code>UNIQUE</code>): Email address exposed in standard OIDC scopes.</li>
<li><code>email_verified</code> (<code>BOOLEAN</code>, <code>NOT NULL</code>, <code>DEFAULT false</code>): Indicates verified email ownership.</li>
<li><code>name</code> (<code>VARCHAR(150)</code>, <code>NULLABLE</code>): Display name for client UI profile rendering.</li>
<li><code>account_status</code> (<code>VARCHAR(30)</code>, <code>NOT NULL</code>): Account lifecycle state (<code>ACTIVE</code>, <code>LOCKED</code>, <code>DISABLED</code>).</li>
<li><code>created_at</code> (<code>TIMESTAMP WITH TIME ZONE</code>, <code>NOT NULL</code>): Audit timestamp of account onboarding.</li>
</ul>
</li>
<li>
<p><strong><code>USER_CREDENTIALS</code> Table</strong>:</p>
<ul>
<li><code>id</code> (<code>UUID</code>, <code>PRIMARY KEY</code>): Primary key.</li>
<li><code>user_id</code> (<code>UUID</code>, <code>FOREIGN KEY -&gt; USERS.id</code>, <code>NOT NULL</code>): Relational link to identity.</li>
<li><code>password_hash</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>): Cryptographically salted hash (Argon2id/BCrypt).</li>
<li><code>algorithm</code> (<code>VARCHAR(50)</code>, <code>NOT NULL</code>): Hashing algorithm identifier.</li>
<li><code>created_at</code> (<code>TIMESTAMP WITH TIME ZONE</code>, <code>NOT NULL</code>): Credential creation or rotation timestamp.</li>
</ul>
</li>
</ul>
<h3>3.2 Role-Based Access Control (RBAC) Subsystem</h3>
<p>Maps user authorities for JWT claims encoding.</p>
<ul>
<li>
<p><strong><code>ROLES</code> Table</strong>:</p>
<ul>
<li><code>id</code> (<code>UUID</code>, <code>PRIMARY KEY</code>): Role primary key.</li>
<li><code>name</code> (<code>VARCHAR(50)</code>, <code>NOT NULL</code>, <code>UNIQUE</code>): Role authority string (e.g., <code>ROLE_USER</code>, <code>ROLE_ADMIN</code>).</li>
</ul>
</li>
<li>
<p><strong><code>USER_ROLES</code> Table</strong>:</p>
<ul>
<li><code>user_id</code> (<code>UUID</code>, <code>FOREIGN KEY -&gt; USERS.id</code>, <code>NOT NULL</code>): Mapped user.</li>
<li><code>role_id</code> (<code>UUID</code>, <code>FOREIGN KEY -&gt; ROLES.id</code>, <code>NOT NULL</code>): Assigned role.</li>
</ul>
</li>
</ul>
<h3>3.3 OAuth 2.0 / OIDC Client Registry Subsystem</h3>
<p>Manages registered public clients (Android/iOS SDKs) and confidential resource servers (RFC 7591).</p>
<ul>
<li>
<p><strong><code>OAUTH_CLIENTS</code> Table</strong>:</p>
<ul>
<li><code>id</code> (<code>UUID</code>, <code>PRIMARY KEY</code>): Client primary key.</li>
<li><code>client_id</code> (<code>VARCHAR(100)</code>, <code>NOT NULL</code>, <code>UNIQUE</code>): Public OAuth client identifier matching the <code>aud</code> claim.</li>
<li><code>client_secret</code> (<code>VARCHAR(255)</code>, <code>NULLABLE</code>): Hashed secret; <code>NULL</code> for public mobile clients.</li>
<li><code>client_name</code> (<code>VARCHAR(150)</code>, <code>NOT NULL</code>): Display name of the application.</li>
<li><code>client_type</code> (<code>VARCHAR(30)</code>, <code>NOT NULL</code>): Execution model (<code>PUBLIC</code>, <code>CONFIDENTIAL</code>).</li>
<li><code>require_pkce</code> (<code>BOOLEAN</code>, <code>NOT NULL</code>, <code>DEFAULT true</code>): Enforces mandatory <code>S256</code> PKCE verification.</li>
<li><code>grant_types</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>): Allowed grants (<code>authorization_code</code>, <code>refresh_token</code>).</li>
<li><code>allowed_scopes</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>): Permitted scope list (<code>openid profile email</code>).</li>
</ul>
</li>
<li>
<p><strong><code>OAUTH_CLIENT_REDIRECT_URIS</code> Table</strong>:</p>
<ul>
<li><code>id</code> (<code>UUID</code>, <code>PRIMARY KEY</code>): Primary key.</li>
<li><code>client_fk</code> (<code>UUID</code>, <code>FOREIGN KEY -&gt; OAUTH_CLIENTS.id</code>, <code>NOT NULL</code>): Associated client.</li>
<li><code>redirect_uri</code> (<code>VARCHAR(500)</code>, <code>NOT NULL</code>): Pre-registered exact-match redirection URI.</li>
</ul>
</li>
</ul>
<h3>3.4 PKCE Authorization Code Subsystem</h3>
<p>Persists short-lived authorization codes and cryptographic PKCE challenge hashes.</p>
<ul>
<li><strong><code>AUTHORIZATION_CODES</code> Table</strong>:
<ul>
<li><code>id</code> (<code>UUID</code>, <code>PRIMARY KEY</code>): Primary key.</li>
<li><code>code</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>, <code>UNIQUE</code>): Short-lived authorization code string.</li>
<li><code>client_id</code> (<code>VARCHAR(100)</code>, <code>NOT NULL</code>): Target client identifier.</li>
<li><code>user_id</code> (<code>UUID</code>, <code>FOREIGN KEY -&gt; USERS.id</code>, <code>NOT NULL</code>): Authenticated user.</li>
<li><code>redirect_uri</code> (<code>VARCHAR(500)</code>, <code>NOT NULL</code>): Redirection URI used in initial request.</li>
<li><code>code_challenge</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>): Base64URL-encoded SHA-256 challenge hash.</li>
<li><code>code_challenge_method</code> (<code>VARCHAR(10)</code>, <code>NOT NULL</code>, <code>DEFAULT 'S256'</code>): Must be <code>S256</code>.</li>
<li><code>scope</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>): Authorized scopes containing <code>openid</code>.</li>
<li><code>nonce</code> (<code>VARCHAR(255)</code>, <code>NULLABLE</code>): Cryptographic nonce echoed in ID Tokens.</li>
<li><code>expires_at</code> (<code>TIMESTAMP WITH TIME ZONE</code>, <code>NOT NULL</code>): Code expiration timestamp.</li>
<li><code>used</code> (<code>BOOLEAN</code>, <code>NOT NULL</code>, <code>DEFAULT false</code>): Single-use flag preventing code replay.</li>
</ul>
</li>
</ul>
<h3>3.5 Device Sessions &amp; Refresh Token Subsystem</h3>
<p>Tracks physical hardware devices operating native mobile SDKs and manages session renewal.</p>
<ul>
<li>
<p><strong><code>DEVICE_SESSIONS</code> Table</strong>:</p>
<ul>
<li><code>id</code> (<code>VARCHAR(100)</code>, <code>PRIMARY KEY</code>): Session identifier (e.g., <code>sess_8a72b91c4e</code>).</li>
<li><code>user_id</code> (<code>UUID</code>, <code>FOREIGN KEY -&gt; USERS.id</code>, <code>NOT NULL</code>): Identity owner.</li>
<li><code>hardware_device_id</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>): Hardware key identifier bound to Android Keystore / iOS Keychain.</li>
<li><code>device_name</code> (<code>VARCHAR(100)</code>, <code>NOT NULL</code>): Device model name (e.g., "Pixel 8 Pro").</li>
<li><code>device_os</code> (<code>VARCHAR(50)</code>, <code>NOT NULL</code>): OS version (e.g., "Android 14").</li>
<li><code>ip_address</code> (<code>VARCHAR(45)</code>, <code>NOT NULL</code>): Last known IP address.</li>
<li><code>last_active</code> (<code>TIMESTAMP WITH TIME ZONE</code>, <code>NOT NULL</code>): Activity timestamp.</li>
<li><code>revoked</code> (<code>BOOLEAN</code>, <code>NOT NULL</code>, <code>DEFAULT false</code>): Enables remote session termination.</li>
</ul>
</li>
<li>
<p><strong><code>REFRESH_TOKENS</code> Table</strong>:</p>
<ul>
<li><code>id</code> (<code>UUID</code>, <code>PRIMARY KEY</code>): Primary key.</li>
<li><code>token_hash</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>, <code>UNIQUE</code>): SHA-256 hash of the refresh token string.</li>
<li><code>user_id</code> (<code>UUID</code>, <code>FOREIGN KEY -&gt; USERS.id</code>, <code>NOT NULL</code>): Associated subject.</li>
<li><code>client_id</code> (<code>VARCHAR(100)</code>, <code>NOT NULL</code>): Target client identifier.</li>
<li><code>device_session_id</code> (<code>VARCHAR(100)</code>, <code>FOREIGN KEY -&gt; DEVICE_SESSIONS.id</code>): Hardware session link.</li>
<li><code>scope</code> (<code>VARCHAR(255)</code>, <code>NOT NULL</code>): Granted scope subset.</li>
<li><code>expires_at</code> (<code>TIMESTAMP WITH TIME ZONE</code>, <code>NOT NULL</code>): Token expiration timestamp.</li>
<li><code>revoked</code> (<code>BOOLEAN</code>, <code>NOT NULL</code>, <code>DEFAULT false</code>): Set to <code>true</code> upon logout or rotation.</li>
</ul>
</li>
</ul>
<h3>3.6 Multi-Factor Authentication (MFA) Subsystem</h3>
<p>Manages secondary authentication secrets.</p>
<ul>
<li><strong><code>MFA_CREDENTIALS</code> Table</strong>:
<ul>
<li><code>id</code> (<code>UUID</code>, <code>PRIMARY KEY</code>): Primary key.</li>
<li><code>user_id</code> (<code>UUID</code>, <code>FOREIGN KEY -&gt; USERS.id</code>, <code>NOT NULL</code>): Associated user.</li>
<li><code>mfa_type</code> (<code>VARCHAR(20)</code>, <code>NOT NULL</code>): Secondary factor type (<code>TOTP</code>, <code>WEBAUTHN</code>).</li>
<li><code>secret_data</code> (<code>TEXT</code>, <code>NOT NULL</code>): Encrypted TOTP secret key or WebAuthn public key.</li>
<li><code>enabled</code> (<code>BOOLEAN</code>, <code>NOT NULL</code>, <code>DEFAULT true</code>): Active status.</li>
<li><code>created_at</code> (<code>TIMESTAMP WITH TIME ZONE</code>, <code>NOT NULL</code>): Provisioning timestamp.</li>
</ul>
</li>
</ul>
<hr>
<h2>4. Subsystem Mappings &amp; Protocol Alignment</h2>

Subsystem Name | Key Tables Involved | Operational Purpose | Primary Protocol Alignment
-- | -- | -- | --
OIDC Core & PKCE Engine | USERS, OAUTH_CLIENTS, OAUTH_CLIENT_REDIRECT_URIS, AUTHORIZATION_CODES | Validates client_id, redirect_uri, scope, and S256 PKCE challenge hashes; issues codes. | OIDC Core 1.0 & OAuth 2.0 PKCE Specification
Token Issuance & Renewal | REFRESH_TOKENS, DEVICE_SESSIONS, USERS | Validates PKCE code_verifier, issues signed RS256 ID/Access tokens, and handles refresh rotations. | OIDC Token Protocol & RFC 6749
Mobile Hardware Storage | DEVICE_SESSIONS, REFRESH_TOKENS | Binds refresh tokens to Android Keystore and iOS Keychain modules; enables remote revocation. | Native Mobile Security Best Practices
Stateless Backend RBAC | USERS, ROLES, USER_ROLES | Embeds roles and scopes into JWT claims; validated by Spring Boot via bare JWKS. | OIDC Claims Schema & Spring Security OAuth2
Account & MFA Management | USERS, USER_CREDENTIALS, MFA_CREDENTIALS | Handles self-service registration, password resets, email verification, and TOTP/WebAuthn challenges. | OIDC User Management & FIDO2/WebAuthn
Shared Security & SLO | DEVICE_SESSIONS, REFRESH_TOKENS | Coordinates Single Logout (SLO) via Back-Channel Logout POSTs and processes threat telemetry. | OIDC Back-Channel Logout 1.0