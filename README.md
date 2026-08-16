# Immutable — API, Authentication & SDK Security Assessment

## Executive Summary

This security assessment focused on the externally exposed application and API attack surface of **Immutable**, with particular attention to authentication services, identity infrastructure, API endpoints, and SDK-related configuration.

The assessment began with external attack-surface discovery using **Subfinder**, which was used to identify publicly accessible subdomains associated with the primary domain.

The investigation identified several security-sensitive application surfaces:

* `auth.immutable.com`
* `passport.immutable.com`
* `hub.immutable.com`
* `api.immutable.com`
* `api.x.immutable.com`

These endpoints represented different components of the organization's authentication, application, and API infrastructure and were subsequently reviewed from an attack-surface and configuration perspective.

During the investigation, behavior and architecture suggesting a potential **Server-Side Request Forgery (SSRF)** attack surface were identified.

In addition, an **SDK configuration weakness** was observed. The configuration appeared inconsistent with secure deployment expectations and represented an area requiring further security review.

Because the original testing artifacts are no longer available, the exact SSRF trigger, affected parameter, SDK configuration, exploitation evidence, and resulting impact cannot be reliably reconstructed. Consequently, this case study documents the findings as **potential security weaknesses** rather than claiming confirmed exploitation.

> **Disclosure Note:** This case study has been sanitized. The assessment domains are retained because they represent the documented scope of the historical research; sensitive parameters, credentials, tokens, internal infrastructure, and exploitation details are intentionally omitted.

---

# 1. Assessment Objective

The primary objectives of the assessment were:

* Enumerate publicly exposed Immutable infrastructure.
* Identify authentication and API-related services.
* Map the external attack surface.
* Investigate potential server-side request functionality.
* Identify potentially insecure SDK configurations.
* Analyze trust boundaries between clients, APIs, and supporting services.
* Identify areas requiring deeper security validation.

---

# 2. Attack Surface Discovery

The assessment began with passive and external subdomain enumeration.

**Subfinder** was used to identify publicly discoverable subdomains associated with the primary domain.

The resulting inventory included the following documented targets:

| Target                   | Observed Role / Area                |
| ------------------------ | ----------------------------------- |
| `auth.immutable.com`     | Authentication-related surface      |
| `passport.immutable.com` | Identity / authentication surface   |
| `hub.immutable.com`      | Application / platform surface      |
| `api.immutable.com`      | API surface                         |
| `api.x.immutable.com`    | API / X-related application surface |

The presence of multiple authentication and API-oriented subdomains made the environment particularly interesting from an application-security perspective.

---

# 3. Attack Surface Prioritization

Rather than treating every discovered hostname equally, the assessment prioritized components according to their potential security impact.

The general prioritization model was:

```text id="g5u8pq"
Public Subdomain Discovery
          ↓
Service Identification
          ↓
Authentication / API Classification
          ↓
Trust Boundary Analysis
          ↓
URL / Request Processing
          ↓
Configuration Review
```

Authentication and API infrastructure was prioritized because vulnerabilities in these areas can potentially affect multiple applications or users.

---

# 4. SSRF Attack-Surface Investigation

One of the primary areas of interest during the assessment was **Server-Side Request Forgery (SSRF)**.

The investigation focused on identifying application functionality that could potentially process attacker-controlled URLs or cause backend infrastructure to communicate with externally specified destinations.

Potential SSRF attack surfaces are particularly important in API-driven architectures because backend services frequently consume:

* External URLs
* API resources
* Metadata
* Webhooks
* Remote assets
* Third-party services

The assessment identified behavior that suggested a **potential SSRF condition**.

---

## 4.1 SSRF Security Model

The relevant security boundary can be represented conceptually as:

```text id="g0rj6m"
Attacker-Controlled Input
          │
          ▼
     Public API
          │
          ▼
    Backend Service
          │
          ▼
 External / Internal Resource
```

If attacker-controlled input reaches a backend HTTP client without appropriate validation, the backend may become an unintended request proxy.

Potential impact can include:

* Access to internal services
* Access to cloud metadata endpoints
* Internal network reconnaissance
* Credential or token exposure
* Interaction with privileged internal APIs

However, **none of these impacts are claimed as confirmed for this assessment** because the original evidence required to validate them was not preserved.

---

# 5. SSRF Validation Status

The historical assessment identified an SSRF candidate, but the available information does not preserve the exact:

* Endpoint
* Parameter
* Request sequence
* Payload
* Server-side callback evidence
* Internal resource response
* Exploitation result

Therefore, the appropriate classification for the portfolio is:

> **Potential SSRF / SSRF Attack Surface Identified**

rather than:

> Confirmed SSRF Vulnerability.

This distinction is intentional and reflects a professional vulnerability-validation standard.

---

# 6. SDK Configuration Assessment

A second area of investigation involved the application's **SDK configuration**.

The assessment identified configuration behavior that appeared to be incorrectly or insecurely configured.

SDK configuration is particularly important when client-side libraries interact with authentication and API infrastructure because configuration mistakes can potentially expose:

* API endpoints
* Application identifiers
* Environment configuration
* Authentication parameters
* Debug functionality
* Unnecessary service exposure

The observed configuration issue represented a potential security weakness that warranted further review.

---

# 7. Security Significance of SDK Configuration

An SDK is often treated as application plumbing, but its configuration can establish important security boundaries.

A simplified architecture can be represented as:

```text id="m0b4ks"
Client Application
       │
       ▼
      SDK
       │
       ├──────────► Authentication Service
       │
       ├──────────► Public API
       │
       └──────────► Supporting Services
```

A misconfigured SDK can therefore affect how the client communicates with authentication and API services.

Depending on the specific configuration, possible consequences may include:

* Unnecessary exposure of internal implementation details
* Improper endpoint selection
* Weak environment separation
* Insecure client behavior
* Increased attack-surface visibility

The exact impact of the historical configuration issue cannot be reconstructed without the original configuration evidence.

---

# 8. Authentication Attack Surface

The presence of dedicated authentication-related services made identity infrastructure an important component of the assessment.

The following documented targets were therefore treated as higher-priority surfaces:

* `auth.immutable.com`
* `passport.immutable.com`

Authentication infrastructure represents a high-value target because weaknesses in identity flows can potentially affect multiple downstream applications.

The assessment therefore considered the relationship between:

```text id="e9x2qa"
Identity
  │
  ├── Authentication
  │
  ├── Session / Token Handling
  │
  └── API Authorization
             │
             ▼
       Application Services
```

No unsupported claim is made regarding authentication bypass or token compromise because no such evidence was preserved.

---

# 9. API Attack Surface

The following API-oriented surfaces were included in the assessment:

* `api.immutable.com`
* `api.x.immutable.com`

API endpoints were considered particularly relevant because they frequently expose functionality that is not directly available through conventional browser interfaces.

From an assessment perspective, APIs were evaluated as potential trust boundaries between:

* External clients
* Authentication infrastructure
* Backend services
* Third-party resources
* Internal application components

This architecture is also relevant to the SSRF investigation because backend URL-processing functionality can introduce server-side request capabilities.

---

# 10. Security Assessment Methodology

The assessment followed a structured attack-surface approach.

### Phase 1 — Reconnaissance

* Public subdomain enumeration
* Identification of authentication infrastructure
* Identification of API infrastructure

### Phase 2 — Attack Surface Mapping

* Classification of discovered services
* Prioritization of authentication and API endpoints
* Identification of potential trust boundaries

### Phase 3 — SSRF Investigation

* Identification of URL-processing functionality
* Analysis of potential server-side request behavior
* Assessment of SSRF feasibility

### Phase 4 — Configuration Review

* SDK configuration analysis
* Identification of potentially insecure configuration
* Assessment of possible security implications

### Phase 5 — Validation

Potential weaknesses were assessed for exploitability and impact.

Because historical evidence was not preserved, findings that could not be fully validated are explicitly marked as potential rather than confirmed.

---

# 11. Findings Summary

| Finding                       | Area                    | Status                      |
| ----------------------------- | ----------------------- | --------------------------- |
| Potential SSRF Attack Surface | API / Backend           | Requires further validation |
| SDK Configuration Weakness    | Client / SDK            | Security weakness observed  |
| Authentication Attack Surface | Identity Infrastructure | Investigated                |
| API Attack Surface            | API Infrastructure      | Investigated                |

No unsupported CVSS score or severity classification is assigned to the historical findings.

---

# 12. Defensive Recommendations

## SSRF Prevention

Applications processing user-controlled URLs should implement strict controls including:

* URL allowlisting where possible
* Destination validation
* DNS resolution validation
* Blocking private and loopback address ranges
* Restricting cloud metadata access
* Network-level egress filtering
* HTTP client restrictions
* Monitoring outbound server-side requests

SSRF prevention should be implemented at multiple layers rather than relying solely on application-level filtering.

---

## SDK Security

SDK configuration should follow secure deployment principles:

* Separate development and production environments.
* Avoid exposing unnecessary configuration.
* Minimize client-side secrets.
* Use short-lived authentication mechanisms where appropriate.
* Restrict API permissions according to least privilege.
* Review SDK configuration during application security testing.
* Keep SDK dependencies updated.

---

## Authentication Infrastructure

Authentication services should receive additional defensive monitoring because compromise can have a broader blast radius.

Recommended controls include:

* Strong authentication mechanisms
* Secure session management
* Token lifecycle controls
* Rate limiting
* Anomaly detection
* Detailed authentication logging
* Continuous monitoring for suspicious authentication behavior

---

# 13. Skills Demonstrated

This assessment demonstrates practical experience in:

* External attack-surface discovery
* Subdomain enumeration
* API security assessment
* Authentication infrastructure analysis
* SSRF investigation
* Client/SDK security analysis
* Security configuration review
* Trust-boundary analysis
* Vulnerability validation
* Security impact assessment
* Attack-surface prioritization

---

# 14. Lessons Learned

This assessment reinforced the importance of understanding the **architecture behind an API**, rather than treating an API endpoint as an isolated HTTP interface.

The discovery of a potential SSRF attack surface required reasoning about the relationship between:

```text
Client
  ↓
SDK
  ↓
API
  ↓
Backend Service
  ↓
External/Internal Resource
```

Similarly, the SDK configuration observation demonstrated that security weaknesses can exist in the interaction between application components even when the underlying API itself does not immediately expose an obvious vulnerability.

The broader lesson was:

> **Application security requires understanding trust boundaries, not just testing individual endpoints.**

---

# 15. Portfolio Note

This case study has been reconstructed from historical recollection because the original assessment artifacts were not preserved.

The documented scope and general findings are based on the information available from the original assessment.

Exact SSRF parameters, payloads, callback evidence, SDK configuration values, authentication flows, and exploitation results have intentionally not been reconstructed.

This preserves the distinction between documented security research and unsupported historical assumptions.

---

## Summary

The Immutable assessment focused on authentication, API, and client/SDK attack surfaces.

Subdomain enumeration identified several security-sensitive services, including:

* `auth.immutable.com`
* `passport.immutable.com`
* `hub.immutable.com`
* `api.immutable.com`
* `api.x.immutable.com`

The assessment subsequently identified a **potential SSRF attack surface** and an **SDK configuration weakness**.

Although the original evidence required for full exploitation validation is no longer available, the engagement demonstrates practical experience with:

**Attack Surface Discovery → API Security → Trust-Boundary Analysis → SSRF Investigation → SDK Configuration Review → Security Validation**

