# STRIDE Threat Analysis

**Project:** Hybrid Threat Modeling & Risk Assessment  
**Environment:** Ubuntu Host + Docker + OWASP Juice Shop  
**Assessment type:** Initial threat assessment

| ID | STRIDE Category | Threat Scenario | Potential Impact | Existing Controls / Observations | Recommended Mitigation |
|---|---|---|---|---|---|
| T01 | Spoofing | An attacker impersonates a legitimate user by exploiting weak authentication or stolen credentials. | Unauthorized account access | Authentication is provided by the application. Security has not yet been fully tested. | Strong authentication, secure session management, rate limiting and MFA where applicable. |
| T02 | Tampering | An attacker modifies HTTP requests to manipulate application data or bypass validation. | Data integrity compromise | HTTP communication is currently used in the local lab. ZAP baseline scan completed. | Server-side input validation, authorization checks and HTTPS in deployment. |
| T03 | Repudiation | User actions cannot be reliably traced because of insufficient logging. | Reduced accountability and investigation capability | Docker logs are available. Application audit logging has not yet been verified. | Centralized logging, audit trails, timestamps and log integrity protection. |
| T04 | Information Disclosure | Sensitive application data is exposed through misconfigured endpoints or overly permissive cross-origin access. | Data leakage and privacy impact | ZAP detected `Access-Control-Allow-Origin: *` and missing CSP. | Restrictive CORS allowlist, CSP and appropriate access controls. |
| T05 | Denial of Service | An attacker sends excessive requests to exhaust application resources. | Application unavailability | No explicit Docker CPU or memory limits are configured. | Rate limiting, resource limits, monitoring and traffic filtering. |
| T06 | Elevation of Privilege | A normal user gains administrative privileges through authorization weaknesses. | Unauthorized administrative access | Container runs as UID 65532 and is not privileged. Application authorization has not yet been fully tested. | Server-side authorization, least privilege and regular access-control testing. |

## Initial Assessment Notes

- The container runs as a non-root user.
- Docker privileged mode is disabled.
- The host-published application port is bound to `127.0.0.1`.
- No explicit CPU or memory limits are configured.
- ZAP identified several HTTP security-header and CORS configuration findings.
- These observations do not independently confirm successful exploitation.
