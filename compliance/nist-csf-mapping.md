# NIST Cybersecurity Framework 2.0 Mapping

**Project:** Hybrid Threat Modeling & Risk Assessment  
**Environment:** Local Ubuntu + Docker  
**Target Architecture:** AWS Cloud

## 1. Govern (GV)

**Objective:** Establish cybersecurity policies, responsibilities and risk management practices.

Project implementation:
- Maintain a risk register.
- Define security responsibilities.
- Establish security requirements for the proposed AWS architecture.
- Document security assumptions and limitations.

## 2. Identify (ID)

**Objective:** Understand assets, threats and cybersecurity risks.

Project implementation:
- Identify Ubuntu host, Docker Engine and Juice Shop assets.
- Document system architecture and data flows.
- Perform STRIDE threat modeling.
- Assess risks using likelihood and impact.
- Identify container configuration weaknesses.

## 3. Protect (PR)

**Objective:** Implement safeguards to reduce cybersecurity risks.

Project implementation:
- Run containers using non-root users.
- Disable privileged container mode.
- Restrict network exposure.
- Apply secure HTTP headers and restrictive CORS policies.
- Use AWS IAM least-privilege permissions.
- Use AWS WAF and private networking in the proposed architecture.

## 4. Detect (DE)

**Objective:** Identify cybersecurity events and potential attacks.

Project implementation:
- Perform OWASP ZAP baseline scans.
- Review HTTP response headers.
- Inspect Docker configuration and logs.
- Use Amazon CloudWatch for centralized monitoring.
- Use Amazon Inspector for container image vulnerability assessment.

## 5. Respond (RS)

**Objective:** Take action when cybersecurity incidents occur.

Proposed implementation:
- Define incident response procedures.
- Investigate suspicious application activity.
- Isolate affected containers or services.
- Review logs and identify the incident scope.
- Apply corrective security measures.

## 6. Recover (RC)

**Objective:** Restore services and operations after an incident.

Proposed implementation:
- Maintain secure container images in Amazon ECR.
- Redeploy application containers when required.
- Establish backup and recovery procedures for persistent data.
- Validate application security after recovery.
- Document recovery activities.

## 7. Project Mapping Summary

| NIST CSF Function | Project Evidence |
|---|---|
| Govern | Risk Register and security requirements |
| Identify | Architecture Diagram, DFD and STRIDE |
| Protect | Docker security configuration and proposed AWS controls |
| Detect | ZAP scan results and HTTP header analysis |
| Respond | Proposed incident response procedures |
| Recover | Proposed recovery and redeployment strategy |

## Implementation Status

This project combines an implemented local security lab with a proposed AWS security architecture.

AWS services and controls are architectural recommendations and have not been deployed or tested in AWS.
