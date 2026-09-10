# OpenAPI 3.0 Client Interface Specification (OIDC & OAuth 2.0 PKCE Engine)

This document provides the complete production-grade **OpenAPI 3.0 (Swagger)** specification for the client-facing interface exposed by the **IAM Server (Identity Provider)** [1]. It defines the REST API surface consumed by public clients (**Android SDK**, **iOS Framework**, and **Web SPAs**) operating under mandatory **Transport Layer Security (TLS/https)** [1, 9].

---

## Architectural Constraints & Compliance Baseline

* **Public Client Execution Model**: Mobile SDKs and Web SPAs operate as public clients without embedded static secrets [1].
* **Mandatory PKCE Enforcement**: The **Authorization Code Flow with Proof Key for Code Exchange (PKCE)** is strictly required using SHA-256 (`S256`) challenge methods [1, 2].
* **Hardware-Backed Credential Storage**: Native mobile clients persist long-lived refresh tokens using platform security mechanisms (Android Keystore / `EncryptedSharedPreferences` and iOS Keychain Services) [1].
* **Stateless Token Verification**: ID Tokens are signed using **RS256** (RSA SHA-256) JWS signatures [14, 16], while Access Tokens are validated statelessly by Spring Boot Resource Servers [6].

---

## Contract Mapping & Field Specifications

| Endpoint            | HTTP Method    | Request Serialization                       | Response Format                 | Key Protocol Contracts                                                                                                                                                                         |
|:--------------------|:---------------|:--------------------------------------------|:--------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `/oauth2/authorize` | `GET` / `POST` | Query / `application/x-www-form-urlencoded` | `HTTP 302 Found`                | Requires `scope=openid`, `response_type=code`, and PKCE `code_challenge` / `code_challenge_method=S256` [2, 10]. Enforces `prompt=none` silent authentication [3, 10].                         |
| `/oauth2/token`     | `POST`         | `application/x-www-form-urlencoded`         | `application/json` (`HTTP 200`) | Validates `code_verifier` against challenge [4, 11]. Returns `access_token`, `token_type=Bearer`, `id_token` (RS256 JWT), and `refresh_token` [5, 12]. Sets `Cache-Control: no-store` [4, 12]. |
| `/userinfo`         | `GET` / `POST` | N/A (`Authorization: Bearer <token>`)       | `application/json` (`HTTP 200`) | Requires OAuth 2.0 Bearer Access Token [7, 12]. Returns identity attributes mandatorily including the matching `sub` claim [7, 12].                                                            |
| `/oauth2/revoke`    | `POST`         | `application/x-www-form-urlencoded`         | Empty (`HTTP 200`)              | Revokes active refresh/access tokens, triggering local client cleanup in Android Keystore / iOS Keychain [1].                                                                                  |
