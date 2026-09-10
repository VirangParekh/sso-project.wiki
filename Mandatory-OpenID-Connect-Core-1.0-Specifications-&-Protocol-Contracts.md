<html><head></head><body><h2>Mandatory OpenID Connect Core 1.0 Specifications &amp; Protocol Contracts</h2>
<p>The following protocols, endpoints, parameter contracts, and operational behaviors are explicitly defined as mandatory for an <strong>OpenID Provider (OP / IAM Server)</strong> according to the official <strong>OpenID Connect Core 1.0 (incorporating errata set 2)</strong> specification.</p>
<hr>
<h3>1. Core Endpoints &amp; Transport Layer Contracts</h3>
<ul>
<li><strong>TLS Transport Security</strong>: Communication with the Authorization Endpoint, Token Endpoint, and UserInfo Endpoint <strong>MUST</strong> utilize Transport Layer Security (TLS).</li>
<li><strong>UserInfo URL Scheme</strong>: The UserInfo Endpoint URL <strong>MUST</strong> use the <code>https</code> scheme.</li>
</ul>
<hr>
<h3>2. Authorization Endpoint Protocol Contract</h3>
<h4>Supported Methods &amp; Serializations</h4>
<ul>
<li><strong>HTTP Methods</strong>: The OP <strong>MUST</strong> support both <code>HTTP GET</code> (serialized via Query String) and <code>HTTP POST</code> (serialized via Form Serialization <code>application/x-www-form-urlencoded</code>).</li>
</ul>
<h4>Mandatory Authorization Request Parameters</h4>

Parameter | Requirement Level | Specification Constraint
-- | -- | --
scope | REQUIRED | MUST contain the openid scope value.
response_type | REQUIRED | Determines processing flow (e.g., code for Authorization Code Flow).
client_id | REQUIRED | OAuth 2.0 Client Identifier valid at the OP.
redirect_uri | REQUIRED | Redirection URI MUST exactly match one of the pre-registered URIs at the OP.


<hr>
<h3>6. Mandatory-to-Implement (MTI) Features for All OpenID Providers</h3>
<p>According to Section 15.1 of OpenID Connect Core 1.0, all OPs <strong>MUST</strong> implement the following features:</p>
<ol>
<li><strong>RS256 ID Token Signing</strong>: <strong>MUST</strong> support signing ID Tokens with the RSA SHA-256 algorithm (<code>alg=RS256</code>).</li>
<li><strong>Prompt Parameter</strong>: <strong>MUST</strong> support the <code>prompt</code> parameter (including <code>none</code> and <code>login</code> UI behaviors).</li>
<li><strong>Display Parameter</strong>: <strong>MUST</strong> support the <code>display</code> parameter without throwing errors.</li>
<li><strong>Preferred Locales</strong>: <strong>MUST</strong> support <code>ui_locales</code> and <code>claims_locales</code> parameters without throwing errors.</li>
<li><strong>Authentication Time (<code>auth_time</code>)</strong>: <strong>MUST</strong> support returning the <code>auth_time</code> Claim in the ID Token when requested.</li>
<li><strong>Maximum Authentication Age (<code>max_age</code>)</strong>: <strong>MUST</strong> support enforcing maximum authentication age via <code>max_age</code>.</li>
<li><strong>Authentication Context (<code>acr_values</code>)</strong>: <strong>MUST</strong> support requests for specific Authentication Context Class Reference values via <code>acr_values</code>.</li>
</ol>
<hr>
<h3>7. Mandatory-to-Implement Features for Dynamic OpenID Providers</h3>
<p>If the OP supports dynamic relationships with Relying Parties (Section 15.2), it <strong>MUST</strong> additionally implement:</p>
<ul>
<li><strong>Response Types</strong>: <strong>MUST</strong> support <code>id_token</code>, <code>code</code>, and <code>id_token token</code> Response Types.</li>
<li><strong>Discovery</strong>: <strong>MUST</strong> support OpenID Connect Discovery 1.0.</li>
<li><strong>Dynamic Client Registration</strong>: <strong>MUST</strong> support OpenID Connect Dynamic Client Registration 1.0.</li>
<li><strong>UserInfo Endpoint</strong>: <strong>MUST</strong> support the UserInfo Endpoint.</li>
<li><strong>Bare Keys</strong>: <strong>MUST</strong> publish public keys as bare JWK keys.</li>
<li><strong>Request URI</strong>: <strong>MUST</strong> support requests made using <code>request_uri</code>.</li>
</ul></body></html>


<html><head></head><body><h2>Mandatory OpenID Provider (IAM) Endpoints</h2>
<h3>Endpoint Summary Matrix</h3>

Endpoint | Specification Standard | HTTP Method(s) | Operational Contract & Validation Requirements
-- | -- | -- | --
Authorization Endpoint | OIDC Core 1.0 | GET, POST | Handles end-user authentication, consent, and authorization code issuance. Validates scope (must include openid), response_type, client_id, and redirect_uri. Supports prompt parameters (e.g., prompt=none, prompt=login).
Token Endpoint | OIDC Core 1.0 | POST | Exchanges authorization codes for access_token, token_type (Bearer), and signed id_token. Requires Content-Type: application/x-www-form-urlencoded and returns Cache-Control: no-store.
UserInfo Endpoint | OIDC Core 1.0 | GET, POST | Accepts OAuth 2.0 Bearer tokens over https. Returns identity claims in UTF-8 JSON or JWT format, mandatorily returning the sub claim matching the ID Token.
JWKS / Public Key Endpoint | OIDC Core 1.0 / JWK | GET | Publishes bare JWK public signing keys required by the Spring Boot server for stateless JWT signature validation.
Discovery Endpoint | OIDC Discovery 1.0 | GET | Required if supporting dynamic relationships; exposes provider configuration metadata.
Dynamic Client Registration Endpoint | OIDC Client Registration 1.0 | POST | Required for dynamic providers to provision Relying Parties dynamically.


<hr>
<h3>Detailed Protocol Specifications</h3>
<h4>1. Authorization Endpoint</h4>
<ul>
<li><strong>Transport Security</strong>: <strong>MUST</strong> enforce Transport Layer Security (TLS).</li>
<li><strong>HTTP Serialization</strong>: <strong>MUST</strong> accept <code>HTTP GET</code> (Query String) and <code>HTTP POST</code> (<code>application/x-www-form-urlencoded</code>).</li>
<li><strong>Mandatory Request Parameters</strong>:
<ul>
<li><code>scope</code>: <strong>REQUIRED</strong>; <strong>MUST</strong> include the <code>openid</code> scope.</li>
<li><code>response_type</code>: <strong>REQUIRED</strong> (e.g., <code>code</code> for Authorization Code Flow).</li>
<li><code>client_id</code>: <strong>REQUIRED</strong> OAuth 2.0 Client Identifier.</li>
<li><code>redirect_uri</code>: <strong>REQUIRED</strong>; <strong>MUST</strong> exactly match a pre-registered URI at the server.</li>
</ul>
</li>
<li><strong>Validation &amp; Behavior</strong>:
<ul>
<li><strong>MUST</strong> authenticate the end-user if unauthenticated or if <code>prompt=login</code> is sent.</li>
<li><strong>MUST NOT</strong> display UI when <code>prompt=none</code> is received. If the user is unauthenticated or consent is missing, it <strong>MUST</strong> return an error (<code>login_required</code>, <code>interaction_required</code>, <code>consent_required</code>, <code>account_selection_required</code>).</li>
<li><strong>MUST</strong> deliver the authorization code via query parameters on the <code>redirect_uri</code>.</li>
</ul>
</li>
</ul>
<h4>2. Token Endpoint</h4>
<ul>
<li><strong>Transport Security</strong>: <strong>MUST</strong> enforce TLS.</li>
<li><strong>HTTP Serialization</strong>: <strong>MUST</strong> accept <code>HTTP POST</code> with <code>Content-Type: application/x-www-form-urlencoded</code>.</li>
<li><strong>Mandatory Request Parameters (<code>grant_type=authorization_code</code>)</strong>:
<ul>
<li><code>grant_type</code>: <strong>REQUIRED</strong> (<code>authorization_code</code>).</li>
<li><code>code</code>: <strong>REQUIRED</strong> Authorization Code received from the Authorization Endpoint.</li>
<li><code>redirect_uri</code>: <strong>REQUIRED</strong>; <strong>MUST</strong> be identical to the URI included in the initial request.</li>
</ul>
</li>
<li><strong>Response Requirements</strong>:
<ul>
<li><strong>MUST</strong> return <code>HTTP 200 OK</code> with <code>Content-Type: application/json</code> and <code>Cache-Control: no-store</code> header.</li>
<li>Response body <strong>MUST</strong> contain <code>access_token</code>, <code>token_type</code> set to <code>Bearer</code>, and a signed <code>id_token</code>.</li>
</ul>
</li>
</ul>
<h4>3. UserInfo Endpoint</h4>
<ul>
<li><strong>Transport Security</strong>: <strong>MUST</strong> enforce <code>https</code> URL scheme and TLS.</li>
<li><strong>HTTP Serialization</strong>: <strong>MUST</strong> accept <code>HTTP GET</code> and <code>HTTP POST</code>.</li>
<li><strong>Authentication</strong>: <strong>MUST</strong> accept Access Tokens passed as OAuth 2.0 Bearer tokens.</li>
<li><strong>Response Serialization</strong>:
<ul>
<li><strong>MUST</strong> return JSON (<code>application/json</code>) or signed/encrypted JWT (<code>application/jwt</code>).</li>
<li><strong>MUST</strong> include the <code>sub</code> (subject) claim, matching the <code>sub</code> claim in the issued ID Token.</li>
</ul>
</li>
</ul>
<h4>4. JWKS / Public Key Endpoint</h4>
<ul>
<li><strong>Functional Role</strong>: <strong>MUST</strong> publish bare JSON Web Keys (JWK) representing the server's public signing keys.</li>
<li><strong>Backend Resource Integration</strong>: Dynamically retrieved by the Spring Boot server to validate incoming Access Token signatures statelessly.</li>
</ul>
<h4>5. Dynamic OpenID Provider Endpoints</h4>
<ul>
<li><strong>Discovery Endpoint</strong>: <strong>MUST</strong> implement OpenID Connect Discovery 1.0 metadata publishing.</li>
<li><strong>Dynamic Client Registration Endpoint</strong>: <strong>MUST</strong> implement OpenID Connect Dynamic Client Registration 1.0.</li>
</ul>
<hr>