<p>The OpenAPI specification has been updated and published as <strong><code>unified-api-spec-v3.md</code></strong> in your Studio panel. It configures dual server definitions (<code>https://iam.example.com</code> and <code>https://iam-staging.example.com</code>) while preserving identical OpenID Connect (OIDC) Core 1.0 and OAuth 2.0 PKCE protocol contracts.</p>
<hr>
<h2>1. System Topology &amp; Dual-Environment Boundary</h2>

```mermaid
graph TD
    subgraph "Mobile Client Layer (Android SDK / iOS Framework)"
        StagingApp[Staging Mobile App &lt;br&gt; com.company.app.staging]
        ProdApp[Production Mobile App &lt;br&gt; com.company.app]
    end

    subgraph IAM Identity Provider Layer
        subgraph "Staging IAM Instance (Rapid Update)"
            StagingIAM[Staging IAM Server &lt;br&gt; https://iam-staging.example.com]
            StagingDB[(Staging Identity DB)]
            StagingJWKS[Staging JWKS Keypair &lt;br&gt; RS256 kid: staging-key-01]
        end

        subgraph "Production IAM Instance (Stable Release)"
            ProdIAM[Production IAM Server &lt;br&gt; https://iam.example.com]
            ProdDB[(Production Identity DB)]
            ProdJWKS[Production JWKS Keypair &lt;br&gt; RS256 kid: prod-key-01]
        end
    end

    subgraph "Resource Server Layer (Spring Boot Backends)"
        StagingSpringBoot[Staging Spring Boot API &lt;br&gt; Profile: staging]
        ProdSpringBoot[Production Spring Boot API &lt;br&gt; Profile: prod]
    end

    %% Staging Interactions
    StagingApp -- 1. PKCE Auth &amp; Tokens --&gt; StagingIAM
    StagingIAM --&gt; StagingDB
    StagingIAM --&gt; StagingJWKS
    StagingApp -- 2. API Call (Staging Bearer JWT) --&gt; StagingSpringBoot
    StagingSpringBoot -- 3. Validate via Staging JWKS --&gt; StagingJWKS

    %% Production Interactions
    ProdApp -- 1. PKCE Auth &amp; Tokens --&gt; ProdIAM
    ProdIAM --&gt; ProdDB
    ProdIAM --&gt; ProdJWKS
    ProdApp -- 2. API Call (Prod Bearer JWT) --&gt; ProdSpringBoot
    ProdSpringBoot -- 3. Validate via Prod JWKS --&gt; ProdJWKS
```

<hr>
<h2>2. Environment Isolation &amp; Security Constraints</h2>
<h3>A. Issuer &amp; Token Cryptographic Isolation</h3>
<ul>
<li><strong>Issuer Identifier Protection</strong>: The Staging IAM Server emits JWTs with <code>iss: "https://iam-staging.example.com"</code>, whereas the Production IAM Server emits <code>iss: "https://iam.example.com"</code>. The Spring Boot Resource Server validates the <code>iss</code> claim locally, ensuring Staging Access Tokens are strictly rejected by Production APIs.</li>
<li><strong>Keypair Segregation</strong>: Staging and Production utilize completely independent asymmetric RSA key pairs (<code>alg: RS256</code>). Staging public keys published at <code>https://iam-staging.example.com/.well-known/jwks.json</code> cannot verify Production signatures.</li>
</ul>
<h3>B. Storage &amp; Credential Isolation</h3>
<ul>
<li><strong>Database Boundary</strong>: User account records, hashed credentials, and OAuth client registries (<code>client_id</code>) are maintained in isolated database instances.</li>
<li><strong>Mobile Hardware Storage Namespaces</strong>:
<ul>
<li><strong>Android SDK</strong>: Hardware-backed <code>EncryptedSharedPreferences</code> uses distinct Master Keys and preference filenames (e.g., <code>sso_tokens_staging</code> vs. <code>sso_tokens_prod</code>) to prevent token collisions on developer/tester devices.</li>
<li><strong>iOS Keychain Services</strong>: Configured with distinct <code>kSecAttrService</code> identifiers (e.g., <code>com.company.app.staging.keys</code>).</li>
</ul>
</li>
</ul>
<hr>
<h2>3. Component Configuration Matrix</h2>

Architectural Dimension | Staging Environment (Rapid Update) | Production Environment (Stable Release)
-- | -- | --
Base Issuer URL (iss) | https://iam-staging.example.com | https://iam.example.com
Discovery Endpoint | https://iam-staging.example.com/.well-known/openid-configuration | https://iam.example.com/.well-known/openid-configuration
JWKS Key Endpoint | https://iam-staging.example.com/.well-known/jwks.json | https://iam.example.com/.well-known/jwks.json
Android App Variant | applicationIdSuffix ".staging" | applicationId "com.company.app"
Android Redirect URI | com.company.app.staging://oauth2redirect | com.company.app://oauth2redirect
iOS Redirect URI | com.company.app.staging://oauth2redirect | com.company.app://oauth2redirect
Spring Boot Profile | application-staging.yml (jwks-uri pointing to Staging) | application-prod.yml (jwks-uri pointing to Prod)
Deployment Cadence | Continuous Integration (Nightly / Feature Canary Releases) | Gated Versioned Releases


<hr>
<h2>4. Spring Boot Resource Server Profile Alignment</h2>
<p>In the Spring Boot backend, environmental routing is governed via Spring Profile overrides:</p>
<h3><code>application-staging.yml</code></h3>
<pre><code>spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://iam-staging.example.com
          jwk-set-uri: https://iam-staging.example.com/.well-known/jwks.json
</code></pre>
<h3><code>application-prod.yml</code></h3>
<pre><code>spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://iam.example.com
          jwk-set-uri: https://iam.example.com/.well-known/jwks.json
</code></pre>
<hr>
<p>🔄 Would you like to define the automated CI/CD pipeline strategies for running end-to-end OIDC compliance test suites against the staging server before promoting builds to production?</p></body></html>