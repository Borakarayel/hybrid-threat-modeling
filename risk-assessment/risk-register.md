# Risk Register

**Project:** Hybrid Threat Modeling & Risk Assessment

| ID | STRIDE | Risk Description | Likelihood | Impact | Inherent Risk | Proposed Mitigation | Residual Risk |
|---|---|---|---|---|---|---|---|
| R01 | Information Disclosure | Missing Content Security Policy | Medium | Medium | Medium | CSP through application or CloudFront Response Headers Policy | Low |
| R02 | Information Disclosure | Overly permissive CORS configuration | Medium | High | High | Restrict allowed origins and configure secure CORS policies | Low |
| R03 | Denial of Service | Missing container CPU and memory limits | Medium | High | High | ECS resource limits, Auto Scaling, AWS WAF rate limiting and CloudWatch alarms | Medium |
| R04 | Information Disclosure | Missing COEP and COOP security headers | Low | Low | Low | Configure appropriate cross-origin security headers | Low |
| R05 | Tampering / Information Disclosure | Potentially unsafe JavaScript functions requiring code review | Low | Medium | Low | Secure coding practices, SAST and container image scanning | Low–Medium |

## Risk Assessment Notes

- Inherent Risk represents the estimated risk before proposed mitigations.
- Residual Risk represents the expected remaining risk after successful implementation of the proposed controls.
- Risk ratings are qualitative initial estimates.
- ZAP findings are not automatically confirmed vulnerabilities.
- Proposed AWS controls are part of the target architecture and have not been deployed.
