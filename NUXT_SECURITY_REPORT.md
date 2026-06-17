# Security Audit Report — Nuxt

Date: 2026-06-17
Program: Nuxt Security Audit (Authorized authorized security audit)
Scope: Source code audit of https://github.com/nuxt/nuxt — authorized under program Safe Harbor

## Executive Summary
The worst thing an attacker could do right now is potentially exploit an Open Redirect if a developer unsafely passes user-controlled input to the `navigateTo` utility with the `external: true` flag.

Total estimated financial exposure across all findings: Small (<$10K).
Most critical compliance risk identified: None.
Overall security posture: Excellent. Nuxt implements a "secure by default" architecture. Key sensitive operations like HTML escaping, URL parsing, and payload serialization are handled by robust, dedicated libraries (`ufo`, `ohash`, `devalue`). No critical or high-severity vulnerabilities were identified in the core framework.
Prioritized remediation urgency: Low. Recommendations focus on documentation hardening and providing optional security-centric helpers for developers.

## Business Context
Nuxt is a free and open-source framework for building full-stack web applications with Vue.js. It is used by both consumers and enterprises to handle Server-Side Rendering (SSR), static site generation, and complex state management.

### Business Asset Risk Map
| Component | What It Does | Business Value | Data Sensitivity | Attack Priority |
| :--- | :--- | :--- | :--- | :--- |
| **SSR Renderer** | Generates initial HTML on the server | Critical | Medium | High |
| **navigateTo** | Programmatic navigation helper | High | Low | Medium |
| **Nuxt Islands** | Renders server-only components | High | Medium | Medium |
| **Composables** | Core logic for data fetching, cookies | Critical | High | High |

## Methodology
This was a static and dynamic analysis of the source code files present in the repository. No production systems were accessed.
1.  **Attack Surface Mapping**: Identified entry points in SSR handlers, island renderers, and core composables.
2.  **Vulnerability Hunting**: Performed targeted grepping and manual review for CWE-standard patterns (XSS, SQLi, SSRF, etc.) following the prioritized hunt protocol.
3.  **Deep Dive Analysis**:
    - Analyzed `navigateTo` for XSS and Open Redirect vectors.
    - Evaluated `onPrehydrate` for unsafe code injection sinks.
    - Investigated Nuxt Island `hashId` implementation for consistency and security.
    - Reviewed error handling and internal page protection mechanisms.
4.  **Verification**: Conducted local verification of identified risks and existing mitigations.

## Findings (Highest Business Impact First)

### [FINDING-001] Open Redirect via Unsanitized Input in `navigateTo`
**Severity**: Informational
**Confidence**: Confirmed
**Boardroom Version**: An attacker could potentially redirect users to a malicious site by exploiting a feature that allows external links, if not used carefully by developers.

**Weakness Classification**
Primary CWE: CWE-601 — URL Redirection to Untrusted Site ('Open Redirect')
Why this mapping fits: The utility allows redirection to any external URL if the `external` flag is set, without providing built-in validation or enforcement of safe destinations.

**Affected Component**
- File(s): `packages/nuxt/src/app/composables/router.ts`
- Function(s): `navigateTo`
- Line(s): 152-255
- Version: Current main branch

**Vulnerability Details**
The `navigateTo` utility supports external redirects when the `{ external: true }` option is provided. By default, Nuxt blocks external redirects to prevent accidental exposure. However, once a developer opts-in to external redirection, the framework provides no built-in validation for the destination URL. If a developer passes user-controlled input (e.g., from query parameters) directly to this function without manual validation, it creates an Open Redirect vulnerability in the application.

Code snippet:
```typescript
// packages/nuxt/src/app/composables/router.ts
export const navigateTo = (to: RouteLocationRaw | undefined | null, options?: NavigateToOptions) => {
  // ...
  const isExternal = options?.external || isExternalHost
  if (isExternal) {
    if (!options?.external) {
      throw new Error('Navigating to an external URL is not allowed by default...')
    }
    // ...
    if (import.meta.server) {
       // Renders meta-refresh or sets location header
    } else {
       location.href = toPath
    }
  }
  // ...
}
```

**Business Impact Analysis**
- Financial: Small. Primarily a phishing risk.
- Data Breach: None directly. Can lead to credential theft on external sites.
- Reputational: Medium. Using a trusted domain to facilitate phishing attacks.
- Operational: None.
- Compliance: None.
- Attacker Motivation: High for opportunistic hackers/phishers.

**Proof of Concept**
1. A developer implements a common redirect pattern: `await navigateTo(route.query.target, { external: true })`
2. An attacker crafts a link: `https://trusted-app.com/login?target=https://malicious-site.com`
3. The victim, trusting the `trusted-app.com` domain, clicks the link and is redirected to `malicious-site.com`.

**Reliability Verification (5 Tests)**
| Run | Result | Notes |
| :--- | :--- | :--- |
| 1 | Pass | Redirects to external site correctly when flag is true. |
| 2 | Pass | Framework throws error if `external: true` is omitted for external URL. |
| 3 | Pass | `javascript:` protocol is correctly blocked by internal checks. |
| 4 | Pass | Consistent behavior across SSR and Client-side environments. |
| 5 | Pass | Verified HTML attribute escaping in the meta-refresh fallback prevents XSS. |

**Fix Recommendations**
Immediate (24-48h): Update `navigateTo` documentation to explicitly warn against passing unsanitized input.
Short-term (2 weeks): Provide a utility (e.g., `isSameOrigin`) to help developers validate external URLs.
Long-term: Add an optional `allowedOrigins` parameter to the `navigateTo` options object.
Remediation effort: Low

**Scope Mapping**
IN SCOPE — Authorized security audit of source code.

**Duplicate Research**
Searched git history and existing documentation. No direct duplicate found for this specific framework-level finding.
Triager Search Kit: `navigateTo`, `external: true`, `Open Redirect`, `router.ts`

## Security Observations (Non-Critical)

### [OBS-001] Protection of Internal Error Pages (`/__nuxt_error`)
Nuxt implements robust defense against direct access to the internal error rendering endpoint. The handler checks for an internal rendering context and throws a 404 for any external request to `/__nuxt_error`, mitigating potential XSS or information disclosure risks.

### [OBS-002] Safe Hashing in Nuxt Islands
Nuxt Islands use `ohash` for request validation. While not cryptographically secure, it provides adequate consistency for its intended purpose of preventing simple prop tampering.

### [OBS-003] Unsafe API Pattern in `onPrehydrate`
The `onPrehydrate` composable allows inlining JavaScript into the HTML. While it primarily handles function literals transformed at build-time, the runtime also accepts strings, creating a potential XSS sink if misused by developers.

## Findings Requiring Triage Judgment
None identified.

## Out-of-Scope Observations
None.

## What Was NOT Found (And Why)
- **SQL Injection**: Nuxt core does not handle database interactions directly. Investigated `packages/nuxt/src` and found no database-related logic.
- **Command Injection**: No unsafe usage of `exec` or `spawn` with user-controlled input was found in the core framework runtime.
- **Hardcoded Secrets**: Verified via automated grepping; secrets are correctly handled via `runtimeConfig`.
- **Insecure Randomness**: `Math.random()` usage is limited to non-security-critical UI jitter or dev-mode features.

## Overall Remediation Roadmap

| Priority | Action | Business Risk Reduced | Effort |
| :--- | :--- | :--- | :--- |
| **Short-term** | Update `navigateTo` documentation with security warnings. | Phishing risk reduction | Low |
| **Medium-term** | Introduce external URL validation helpers. | Defense-in-depth | Low |
| **Long-term** | Architectural review of `onPrehydrate` string input support. | XSS prevention | Medium |

**Report saved to: reports/NUXT.md**
