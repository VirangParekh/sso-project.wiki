<html><head></head><body><h2>Architectural Decoupling: IAM Server vs. Resource Server</h2>
<p>Separating the <strong>IAM Server (Identity Provider - IdP)</strong> from the <strong>Spring Boot Server (Resource Server - SP)</strong> is a foundational pattern in OAuth 2.0 and OpenID Connect (OIDC) architectures. This split establishes a strict boundary between <strong>Identity Management</strong> and <strong>Business Domain Logic</strong>.</p>
<h3>Core Architectural Reasons</h3>
<h4>1. Strict Separation of Concerns</h4>
<ul>
<li><strong>IAM Server (Identity Provider)</strong>: Owns user lifecycle management, credential storage, password verification, MFA, and token issuance (Access, ID, and Refresh Tokens).</li>
<li><strong>Spring Boot Server (Resource Server)</strong>: Focuses purely on domain business logic, data processing, and API delivery. It contains no user credential logic or password management code.</li>
</ul>
<h4>2. Stateless Scalability &amp; Performance</h4>
<ul>
<li><strong>Stateless API Backend</strong>: The Spring Boot server does not maintain user session states or query a central user database for every HTTP request.</li>
<li><strong>Local JWT Verification</strong>: Inbound requests carry an Access Token. The Spring Boot server verifies the token's cryptographic signature locally using public key sets (JWKS) fetched from the IAM server. This allows the API layer to scale horizontally without becoming a bottleneck on the identity database.</li>
</ul>
<h4>3. Single Sign-On (SSO) &amp; Multi-Service Reusability</h4>
<ul>
<li><strong>Centralized Authentication</strong>: A single IAM server acts as the centralized IdP for all target clients (Android SDK, iOS Framework, web apps).</li>
<li><strong>Decoupled Service Expansion</strong>: Additional microservices or Resource Servers can be added to your ecosystem without duplicating authentication code or exposing user credentials to multiple backends.</li>
</ul>
<h4>4. Security &amp; Risk Mitigation</h4>
<ul>
<li><strong>Isolated Attack Surface</strong>: User passwords and high-value Refresh Tokens interact strictly with the central IAM server.</li>
<li><strong>Zero Credential Exposure</strong>: The Spring Boot API backend only sees short-lived, cryptographically signed Access Tokens. If a Spring Boot resource endpoint is compromised, user credentials and master identity databases remain unexposed.</li>
</ul>
<hr>
<h3>Operational Boundary Matrix</h3>

Architectural Dimension | IAM Server (Identity Provider - IdP) | Spring Boot Server (Resource Server - SP)
-- | -- | --
Primary Domain | User identity, credential verification, and token issuance. | Business logic, domain APIs, and data processing.
Credential Visibility | Direct access to user databases, credentials, and profile claims. | Zero access to user credentials or password databases.
Token Operations | Generates and signs Access, ID, and Refresh Tokens. | Validates incoming Access Tokens via JWKS public keys.
State Management | Maintains authentication sessions and PKCE authorization state. | Completely stateless; relies strictly on parsed JWT Claims & Scopes.
Target Client Interface | Interacts with mobile SDKs during login/token refresh. | Interacts with mobile SDKs via authenticated Bearer API calls.
