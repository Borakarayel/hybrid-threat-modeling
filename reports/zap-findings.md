# ZAP Security Testing Findings

**Target:** OWASP Juice Shop  
**Environment:** Local Ubuntu + Docker  
**Tool:** OWASP ZAP Baseline Scan  
**Scan type:** Passive baseline scan

## Scan Summary

| Result | Count |
|---|---:|
| URLs scanned | 116 |
| PASS | 62 |
| WARN-NEW | 6 |
| FAIL-NEW | 0 |

The JSON report contains eight alert categories. Some alerts are informational and should not be interpreted as confirmed vulnerabilities.

## Relevant Findings

1. **CSP Header Not Set (Medium):** Content Security Policy is missing.
2. **Cross-Domain Misconfiguration (Medium):** The response includes `Access-Control-Allow-Origin: *`.
3. **COEP Header Missing (Low):** Cross-Origin-Embedder-Policy is missing or invalid.
4. **COOP Header Missing (Low):** Cross-Origin-Opener-Policy is missing or invalid.
5. **Dangerous JS Functions (Low):** JavaScript functions require further source-code review.

## Additional Docker Observations

- Container runs as UID 65532.
- Privileged mode is disabled.
- Host port is bound to 127.0.0.1:3000.
- Read-only root filesystem is disabled.
- No explicit CPU or memory limits are configured.
- Docker uses the `docker-default` AppArmor profile.

## Limitations

The ZAP Baseline Scan is primarily passive. It does not establish that every alert is exploitable and does not prove that the application is free of vulnerabilities.

Further validation and application-level testing are required.
