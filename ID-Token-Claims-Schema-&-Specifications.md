<html><head></head><body><h2>ID Token Claims Schema &amp; Specifications</h2>
<p>An <strong>ID Token</strong> issued by an OpenID Provider (IAM Server) is represented as a <strong>JSON Web Token (JWT)</strong> and <strong>MUST</strong> be cryptographically signed using <strong>JSON Web Signature (JWS)</strong>. All compliant OpenID Providers <strong>MUST</strong> support signing ID Tokens using the <strong>RS256</strong> (RSA SHA-256) algorithm.</p>
<hr>
<h3>1. Mandatory Claims Schema</h3>

Claim Name | Key | Data Type | Requirement Level | Specification & Constraints
-- | -- | -- | -- | --
Issuer Identifier | iss | String | REQUIRED | Case-sensitive https URL identifying the IAM Server that generated the token.
Subject Identifier | sub | String | REQUIRED | Locally unique, never-reassigned user identifier string (maximum 255 ASCII characters).
Audience | aud | String / Array | REQUIRED | Identifies the intended recipient; MUST contain the registered client_id of the Relying Party (mobile app).
Expiration Time | exp | Integer | REQUIRED | Unix timestamp in UTC seconds indicating when the ID Token expires.
Issued At | iat | Integer | REQUIRED | Unix timestamp in UTC seconds indicating when the ID Token was issued.
Nonce | nonce | String | REQUIRED | If a nonce parameter was supplied in the Authorization Request, the exact value MUST be echoed back in the ID Token to prevent replay attacks.


<hr>
<h3>3. Concrete Decoded ID Token Payload Example</h3>
<h4>JOSE Header</h4>
<pre><code>{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "iam-rsa-key-2026-01"
}
</code></pre>
<h4>JWT Payload (ID Token)</h4>
<pre><code>{
  "iss": "https://iam.example.com",
  "sub": "usr_9f83a21b4e",
  "aud": "mobile_android_client_id",
  "exp": 1788972000,
  "iat": 1788968400,
  "nonce": "n-0S6_WnA2Mj",
  "auth_time": 1788968395,
  "acr": "urn:mace:incommon:iap:silver",
  "name": "Jane Doe",
  "email": "jane.doe@example.com",
  "email_verified": true
}
</code></pre>
<hr>
<h3>4. Target Integration Workflow</h3>
<ul>
<li><strong>Android SDK &amp; iOS Framework</strong>: Native mobile client libraries decode the <strong>ID Token</strong> locally on the device to extract user profile claims (such as <code>name</code> or <code>email</code>) and display user identity directly in the application UI without calling backend APIs.</li>
<li><strong>Spring Boot Server</strong>: Uses the unique <code>sub</code> claim and authorization scopes embedded in corresponding Access Tokens to statelessly identify users and enforce <strong>Role-Based Access Control (RBAC)</strong> across API endpoints.</li>
</ul>
<hr>
<p>💡 Would you like to outline the payload schema for the <strong>Access Token</strong> to compare the user profile claims of the ID Token with the scopes and permissions required by your Spring Boot APIs?</p></body></html>