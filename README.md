# Hybrid Threat Modeling & Risk Assessment

## Project Overview

This project focuses on threat modeling, security testing and risk assessment of a locally deployed web application, followed by the design of a proposed secure AWS cloud architecture.

The project combines practical security analysis with established cybersecurity methodologies and frameworks.

## Technologies & Tools

- Ubuntu Linux
- Docker Engine
- OWASP Juice Shop
- OWASP ZAP
- OWASP Threat Dragon
- STRIDE Threat Modeling
- NIST Cybersecurity Framework (CSF) 2.0
- Amazon Web Services (Proposed Architecture)

## Project Structure

| Directory | Description |
|---|---|
| `architecture/` | Current lab, proposed AWS and data flow diagrams |
| `threat-model/` | STRIDE threat analysis |
| `risk-assessment/` | Risk Register |
| `evidence/` | Docker, HTTP and ZAP testing evidence |
| `aws-architecture/` | Proposed AWS security controls |
| `compliance/` | NIST CSF 2.0 mapping |
| `reports/` | Final report, roadmap and ZAP findings |

## Architecture Diagrams

### 1. Current Local Environment

The existing security lab runs locally on Ubuntu using Docker Engine and OWASP Juice Shop.

![Local Environment](architecture/Local%20Environment.jpg)

### 2. Proposed AWS Architecture

A proposed cloud architecture designed to improve application security, network isolation, monitoring and container management.

![Proposed AWS Architecture](architecture/Proposed_AWS_Architecture.jpg)

**Note:** This architecture is a design proposal. No AWS resources were deployed as part of this project.

### 3. Data Flow Diagram

The DFD illustrates application communication, data flows and trust boundaries.

![Data Flow Diagram](architecture/Data%20Flow.jpg)

## Security Analysis

The project includes:

- Local Docker-based application deployment.
- OWASP ZAP baseline security scanning.
- Docker container configuration inspection.
- HTTP response-header analysis.
- STRIDE-based threat identification.
- Risk evaluation and mitigation recommendations.
- NIST CSF 2.0 mapping.

## AWS Architecture

The proposed AWS architecture includes:

- AWS WAF
- Application Load Balancer
- Amazon VPC
- Amazon ECS Fargate
- Amazon ECR
- Amazon CloudWatch

These components are proposed security controls and infrastructure elements, not deployed resources.

## Project Deliverables

- Current and proposed architecture diagrams.
- Data Flow Diagram (DFD).
- STRIDE threat analysis.
- Risk Register.
- Docker and HTTP security evidence.
- OWASP ZAP scan results.
- AWS security control recommendations.
- NIST CSF 2.0 mapping.
- 12-month security improvement roadmap.
- Final project report.

## Key Reports

- [Final Report](reports/final-report.md)
- [STRIDE Analysis](threat-model/stride-analysis.md)
- [Risk Register](risk-assessment/risk-register.md)
- [ZAP Findings](reports/zap-findings.md)
- [AWS Security Controls](aws-architecture/security-controls.md)
- [NIST CSF 2.0 Mapping](compliance/nist-csf-mapping.md)
- [12-Month Security Roadmap](reports/security-roadmap.md)

## Limitations

Security testing was performed in a local lab environment. The OWASP ZAP baseline scan does not provide complete vulnerability coverage, and not all identified threat scenarios were experimentally validated.

AWS controls are proposed recommendations and have not been deployed or tested.

## Conclusion

This project demonstrates a structured approach to identifying application security threats, assessing risks and designing a more secure cloud-oriented architecture.
