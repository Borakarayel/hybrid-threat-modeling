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
| architecture/ | Current lab, proposed AWS and data flow diagrams |
| threat-model/ | STRIDE threat analysis |
| risk-assessment/ | Risk Register |
| evidence/ | Docker, HTTP and ZAP testing evidence |
| aws-architecture/ | Proposed AWS security controls |
| compliance/ | NIST CSF 2.0 mapping |
| reports/ | Final report, roadmap and ZAP findings |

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

A proposed AWS architecture was designed using:

- AWS WAF
- Application Load Balancer
- Amazon VPC
- Amazon ECS Fargate
- Amazon ECR
- Amazon CloudWatch

**Note:** The AWS architecture is a design proposal. No AWS resources were deployed as part of this project.

## Project Deliverables

The repository contains architecture diagrams, security testing evidence, threat analysis, risk assessment, AWS security recommendations and a 12-month security improvement roadmap.

## Limitations

Security testing was performed in a local lab environment. The OWASP ZAP baseline scan does not provide complete vulnerability coverage, and not all identified threat scenarios were experimentally validated.

AWS controls are proposed recommendations and have not been deployed or tested.

## Conclusion

This project demonstrates a structured approach to identifying application security threats, assessing risks and designing a more secure cloud-oriented architecture.




