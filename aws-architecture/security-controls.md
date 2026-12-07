# AWS Security Architecture – Security Controls

## 1. Purpose

This document describes the security controls proposed for the target AWS architecture of the Hybrid Threat Modeling & Risk Assessment project.

The architecture is designed to improve application security, network isolation, container security, access management and security monitoring.

**Note:** The AWS architecture is a proposed design. No AWS resources have been deployed as part of this project.

## 2. Network Security

### Amazon VPC
- Deploy application resources within a dedicated VPC.
- Separate public-facing and private application components using subnets.
- Place the Application Load Balancer in a public subnet.
- Place ECS Fargate tasks in private subnets.

### Security Groups
- Allow inbound application traffic to ECS tasks only from the Application Load Balancer.
- Avoid direct public access to application containers.
- Apply least-privilege network access rules.

## 3. Web Application Protection

### AWS WAF
- Enable AWS Managed Rules to protect against common web attacks.
- Configure rate-based rules to help mitigate excessive requests.
- Monitor and review blocked requests.

### Application Load Balancer
- Enforce HTTPS using TLS certificates.
- Forward permitted traffic to the ECS Fargate application.
- Restrict direct access to backend containers.

## 4. Container Security

### Amazon ECS Fargate
- Run containers without unnecessary privileges.
- Apply CPU and memory limits.
- Deploy application tasks in private subnets.
- Use least-privilege IAM task and execution roles.

### Amazon ECR
- Store container images in a private repository.
- Enable image vulnerability scanning.
- Use controlled image tagging and deployment practices.

## 5. Identity and Access Management

### AWS IAM
- Apply least-privilege permissions.
- Use dedicated IAM roles for AWS services.
- Avoid unnecessary long-term credentials.
- Restrict administrative access.

Application-level authorization, such as role-based access control (RBAC), must also be implemented separately. AWS IAM does not replace application authorization.

## 6. Logging and Monitoring

### Amazon CloudWatch
- Collect application and container logs.
- Monitor resource utilization.
- Configure alarms for relevant operational and security events.
- Define log retention policies.

### AWS CloudTrail
- Record AWS account activity and API events.
- Support investigation of changes to AWS resources.

Application-level user activity must be logged by the application itself; CloudTrail does not automatically provide those records.

## 7. STRIDE Threat Mitigation Mapping

| Threat ID | STRIDE Category | Proposed AWS Security Controls |
|---|---|---|
| T01 | Spoofing | Strong authentication, secure sessions and application-level access controls |
| T02 | Tampering | AWS WAF, input validation and server-side authorization |
| T03 | Repudiation | CloudWatch Logs and CloudTrail |
| T04 | Information Disclosure | Restrictive CORS, HTTPS/TLS and secure response headers |
| T05 | Denial of Service | AWS WAF rate-based rules and ECS resource limits |
| T06 | Elevation of Privilege | IAM least privilege, ECS task roles and application-level RBAC |

## 8. Conclusion

The proposed AWS security controls provide multiple layers of protection across the application, network, container and monitoring environments.

These recommendations are intended to address the risks identified through STRIDE threat modeling and the Risk Register.

The architecture and controls require implementation and security validation before production use.
