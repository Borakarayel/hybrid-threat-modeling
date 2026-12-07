# Hybrid Threat Modeling & Risk Assessment
## Local Security Lab and Proposed AWS Cloud Security Architecture

**Project:** Hybrid Threat Modeling & Risk Assessment  
**Environment:** Ubuntu, Docker, OWASP Juice Shop, OWASP ZAP  
**Cloud Platform:** Amazon Web Services (AWS) – Proposed Architecture  
**Framework:** STRIDE and NIST Cybersecurity Framework (CSF) 2.0  
**Date:** December 2026

---

## 1. Executive Summary

This project focuses on identifying, analyzing and assessing security threats in a local web application environment and designing a more secure target architecture using AWS cloud services.

A local security lab was established using Ubuntu, Docker Engine and OWASP Juice Shop. OWASP ZAP was used to perform a baseline security scan, while Docker inspection and HTTP response-header analysis provided additional security evidence.

The STRIDE methodology was applied to identify six categories of potential threats. These threats were evaluated through a Risk Register, and corresponding security controls were mapped to the NIST Cybersecurity Framework (CSF) 2.0.

Finally, a proposed AWS architecture was designed using services such as AWS WAF, Application Load Balancer, Amazon ECS Fargate, Amazon ECR and Amazon CloudWatch.

The AWS architecture is a design proposal and was not deployed as part of this project.

## 2. Project Objectives

The main objectives were:

- Establish a local web application security testing environment.
- Understand the system architecture and application data flows.
- Identify potential security threats using the STRIDE methodology.
- Perform baseline security testing using OWASP ZAP.
- Inspect Docker container security configurations.
- Evaluate identified risks and recommend mitigation measures.
- Design a proposed secure AWS cloud architecture.
- Map security activities to NIST CSF 2.0.
- Develop a 12-month security improvement roadmap.

## 3. Environment and Tools

### 3.1 Local Environment

The local security lab consists of:

| Component | Description |
|---|---|
| Host Operating System | Ubuntu Linux |
| Container Platform | Docker Engine |
| Target Application | OWASP Juice Shop |
| Security Scanner | OWASP ZAP |
| Threat Modeling | OWASP Threat Dragon |
| Analysis Methodology | STRIDE |
| Risk Assessment | Risk Register |
| Security Framework | NIST CSF 2.0 |

### 3.2 Application Deployment

OWASP Juice Shop was deployed inside a Docker container.

The application was accessible locally through:

`http://localhost:3000`

The Docker container was inspected to evaluate its configuration and identify potential hardening opportunities.

### 3.3 Proposed Cloud Environment

The target cloud architecture was designed around the following AWS services:

- AWS WAF
- Application Load Balancer
- Amazon VPC
- Amazon ECS Fargate
- Amazon ECR
- Amazon CloudWatch

No AWS resources were deployed or tested during this project.

## 4. Architecture Design

Three diagrams were prepared to describe the system and its security boundaries.

### 4.1 Current Lab Architecture

The current architecture represents the local environment:

- External User
- Ubuntu Host
- Docker Engine
- Juice Shop Container
- Node.js Application
- Application Data

The application runs inside a Docker container managed by Docker Engine.

### 4.2 Proposed AWS Architecture

The proposed architecture moves the application into an AWS environment.

The main traffic flow is:

External User → AWS WAF → Application Load Balancer → ECS Fargate → Juice Shop Container.

The architecture also includes:

- Amazon ECR for container image storage.
- Amazon CloudWatch for logging and monitoring.
- Public and private network separation through VPC subnets.

The ALB is intended to receive public traffic, while ECS Fargate tasks are placed in private subnets.

### 4.3 Data Flow Diagram

A Data Flow Diagram (DFD) was prepared to illustrate interactions between external users, the web application and application data.

The diagram identifies application processes, data stores, data flows and trust boundaries.

## 5. Security Testing and Findings

### 5.1 OWASP ZAP Baseline Scan

OWASP ZAP was used to perform a baseline security scan against the Juice Shop application.

The reported scan summary included:

| Metric | Result |
|---|---:|
| URLs Scanned | 116 |
| PASS | 62 |
| WARN-NEW | 6 |
| FAIL-NEW | 0 |

The latest supplied JSON analysis showed eight alert categories, including:

- Content Security Policy Header Not Set
- Cross-Domain Misconfiguration
- Cross-Origin-Embedder-Policy Header Missing or Invalid
- Cross-Origin-Opener-Policy Header Missing or Invalid
- Dangerous JS Functions
- Storable and Cacheable Content
- Storable but Non-Cacheable Content
- Modern Web Application

Not all alerts represent confirmed vulnerabilities. Some are informational findings or require further investigation.

The baseline scan is primarily passive and does not prove that the application is free from vulnerabilities.

### 5.2 HTTP Response Header Analysis

HTTP response headers were inspected using curl.

The captured response included:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Cache-Control: public, max-age=0
```

The following observations were made:

- Wildcard CORS configuration was observed.
- The response did not include a Content Security Policy header.
- COEP and COOP headers were not present in the captured output.
- The cache directive allows public storage but sets the response to become immediately stale.

These observations indicate opportunities to improve browser-side security and response configuration.

Wildcard CORS alone does not demonstrate that sensitive authenticated information can be accessed by arbitrary websites.

### 5.3 Docker Container Security Inspection

Docker inspection identified the following configuration:

| Configuration | Observed Value | Assessment |
|---|---|---|
| Container User | 65532 | Positive: non-root execution |
| Privileged Mode | False | Positive |
| Read-only Root Filesystem | False | Hardening opportunity |
| Memory Limit | 0 | No explicit limit |
| CPU Limit | 0 | No explicit limit |
| Host Port Binding | 127.0.0.1:3000 | Local host interface only |

The inspection identified positive container security settings as well as opportunities for additional hardening.

## 6. STRIDE Threat Modeling

The STRIDE methodology was used to identify six categories of potential threats.

| ID | STRIDE Category | Identified Threat |
|---|---|---|
| T01 | Spoofing | Unauthorized account access through identity impersonation. |
| T02 | Tampering | Unauthorized modification of application data or requests. |
| T03 | Repudiation | Insufficient audit logging and activity traceability. |
| T04 | Information Disclosure | Potential information exposure through permissive CORS and missing security headers. |
| T05 | Denial of Service | Application unavailability caused by excessive requests or resource exhaustion. |
| T06 | Elevation of Privilege | Unauthorized access to administrative functionality. |

These scenarios were documented in the STRIDE Analysis workbook.

They represent potential threats and should not be interpreted as six confirmed exploitable vulnerabilities.

## 7. Risk Assessment

A Risk Register was created to evaluate the identified threats.

Each risk was scored using:

**Risk Score = Likelihood × Impact**

Both likelihood and impact were assessed on a scale from 1 to 5.

| Risk ID | Threat | Inherent Risk | Estimated Residual Risk |
|---|---|---:|---:|
| R01 | Spoofing | 12 – High | 6 – Medium |
| R02 | Tampering | 12 – High | 6 – Medium |
| R03 | Repudiation | 9 – Medium | 4 – Low |
| R04 | Information Disclosure | 12 – High | 6 – Medium |
| R05 | Denial of Service | 12 – High | 6 – Medium |
| R06 | Elevation of Privilege | 10 – High | 4 – Low |

Residual risk values represent estimated risk after the recommended controls are implemented. They are not measured results.

The assessment highlights the need to prioritize application security, access control, response-header configuration, resource management and audit logging.

## 8. Proposed AWS Security Controls

The proposed AWS architecture includes the following security controls:

| AWS Component | Recommended Security Control | Purpose |
|---|---|---|
| AWS WAF | Managed Rules | Protect against common web attacks. |
| AWS WAF | Rate-Based Rules | Reduce excessive request activity. |
| Application Load Balancer | HTTPS / TLS | Encrypt incoming application traffic. |
| Amazon VPC | Public and Private Subnets | Separate public entry points from application workloads. |
| Security Groups | Restrict inbound traffic | Allow application traffic only from the ALB to ECS tasks. |
| ECS Fargate | Non-root execution and resource limits | Improve container security and resource management. |
| Amazon ECR | Image Scanning | Identify vulnerabilities in container images. |
| Amazon CloudWatch | Centralized Logging and Monitoring | Improve security visibility and monitoring. |
| AWS IAM | Least Privilege Roles | Restrict access to AWS resources. |

These controls are proposed recommendations and have not been deployed or validated in AWS.

## 9. NIST CSF 2.0 Mapping

The project activities were mapped to the six functions of NIST CSF 2.0.

| Function | Project Activity |
|---|---|
| Govern (GV) | Risk management through STRIDE and the Risk Register. |
| Identify (ID) | Identification of system components, assets and potential threats. |
| Protect (PR) | Recommended authentication, authorization, container hardening and data protection controls. |
| Detect (DE) | OWASP ZAP scanning, Docker inspection and HTTP response analysis. |
| Respond (RS) | Recommended incident investigation, containment and mitigation procedures. |
| Recover (RC) | Recommended backup, restoration and service recovery procedures. |

This mapping demonstrates how technical security activities and proposed controls relate to a recognized cybersecurity framework.

## 10. 12-Month Security Improvement Roadmap

A 12-month roadmap was developed to provide a structured approach to improving the security posture.

| Period | Focus Area | Main Activities |
|---|---|---|
| Month 1–2 | Security Assessment | Review threats, risks and security findings. |
| Month 3–4 | Application Security | Improve authentication, authorization and HTTP security headers. |
| Month 5–6 | Container Security | Implement Docker hardening, resource limits and image scanning. |
| Month 7–8 | AWS Infrastructure | Implement the proposed VPC, ALB, WAF and ECS Fargate architecture. |
| Month 9–10 | Monitoring & Detection | Configure CloudWatch, logging and security alerts. |
| Month 11 | Incident Response | Define incident response and recovery procedures. |
| Month 12 | Review & Improvement | Reassess risks and review security controls. |

This roadmap represents future recommendations rather than completed implementation activities.

## 11. Limitations

The project has the following limitations:

- Security testing was performed in a local lab environment.
- OWASP ZAP baseline scanning does not provide complete vulnerability coverage.
- Not all identified STRIDE threats were tested through exploitation.
- Application-level authentication and authorization were not comprehensively assessed.
- No AWS infrastructure was deployed.
- AWS security controls were evaluated at the architecture and design level.
- Residual risk scores are estimates based on proposed mitigations.

These limitations should be considered when interpreting the findings.

## 12. Conclusion

This project established a local web application security testing environment and applied structured threat modeling and risk assessment methodologies.

Using Docker inspection, HTTP response-header analysis and OWASP ZAP, several security configuration findings and container hardening opportunities were identified.

STRIDE analysis was used to organize potential threats into six categories, while the Risk Register provided a structured method for prioritizing them.

A proposed AWS architecture was then designed to address identified security concerns through network isolation, web application protection, container security, access management and centralized monitoring.

Finally, the project activities were mapped to NIST CSF 2.0, and a 12-month improvement roadmap was developed.

Overall, the project demonstrates a structured approach to moving from a locally tested application environment toward a more secure, cloud-oriented architecture.

**The proposed AWS architecture provides a foundation for future implementation and security validation.**
