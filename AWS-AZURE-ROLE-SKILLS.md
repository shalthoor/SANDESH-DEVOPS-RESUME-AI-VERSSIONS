# AWS and Azure DevOps Role Skills and ATS Reference

This separate guide provides AWS and Azure reference material for SRE /
Production, DevSecOps, Platform, Infrastructure, and Senior DevOps roles. It is
a technology and keyword bank, not evidence of personal experience. Do not add
AWS or Azure services to a resume unless you have actually used them and can
describe your work.

## Shared third-party tools

These tools can be used across cloud providers when they match the candidate's
experience:

- **IaC and configuration:** Terraform, Ansible.
- **Containers and delivery:** Docker, BuildKit, Kubernetes, Helm, Kustomize,
  Argo CD, Argo Rollouts.
- **CI/CD:** GitHub Actions, Jenkins/Jenkinsfile, GitLab CI/CD.
- **Security and policy:** SonarQube, Trivy, Gitleaks, Kyverno, OPA Gatekeeper.
- **Observability:** Prometheus, Grafana, ELK Stack, Splunk, OpenTelemetry.
- **Scripting and operations:** Python, Bash, PowerShell, Go, Linux, Jira,
  ServiceNow, Confluence.

## Site Reliability Engineer (SRE) / Production Engineer

### AWS

- **Key skills:** production reliability, on-call, incident response, RCA,
  SLI/SLO/SLA, error budgets, capacity planning, high availability, backup and
  disaster recovery.
- **Cloud tools:** EC2, Auto Scaling Groups, EKS, ECS, RDS, S3, Route 53, ELB /
  ALB / NLB, CloudWatch, CloudTrail, AWS X-Ray, Systems Manager, AWS Backup.
- **ATS keywords:** AWS SRE, production operations, incident management,
  observability, CloudWatch alarms, EKS troubleshooting, autoscaling, RDS
  recovery, S3, resilience, RPO, RTO.
- **Responsibility themes:** monitor production health; respond to incidents;
  troubleshoot compute, Kubernetes, networking, and database failures; improve
  alerting, recovery readiness, and operational runbooks.

### Azure

- **Key skills:** production reliability, on-call, incident response, RCA,
  SLI/SLO/SLA, error budgets, capacity planning, high availability, backup and
  disaster recovery.
- **Cloud tools:** Azure Kubernetes Service (AKS), Virtual Machines, VM Scale
  Sets, Azure SQL, Storage Accounts, Azure Monitor, Log Analytics, Application
  Insights, Activity Logs, Azure Backup, Site Recovery.
- **ATS keywords:** Azure SRE, production support, incident management, Azure
  Monitor, Log Analytics, Application Insights, AKS troubleshooting, Azure SQL,
  resilience, RPO, RTO.
- **Responsibility themes:** monitor services and platform health; investigate
  alerts and incidents; troubleshoot AKS, VM, network, and database issues;
  improve runbooks, backups, failover, and service objectives.

## DevSecOps Engineer

### AWS

- **Key skills:** secure CI/CD, vulnerability management, least privilege,
  secret management, container security, auditability, security remediation,
  policy as code.
- **Cloud tools:** IAM, KMS, Secrets Manager, Security Hub, GuardDuty,
  Inspector, CloudTrail, EKS IAM roles for service accounts / Pod Identity,
  ECR image scanning, AWS Config, AWS WAF.
- **ATS keywords:** AWS DevSecOps, secure SDLC, IAM, KMS, secrets management,
  EKS security, container scanning, vulnerability remediation, audit logging,
  policy as code.
- **Responsibility themes:** integrate verified source, dependency, secret,
  image, and IaC checks into pipelines; review identity and workload access;
  track findings through remediation and evidence collection.

### Azure

- **Key skills:** secure CI/CD, identity and access management, vulnerability
  management, secret protection, container security, policy enforcement, secure
  workload configuration.
- **Cloud tools:** Microsoft Entra ID, Managed Identities, Key Vault, Microsoft
  Defender for Cloud, Microsoft Sentinel, Azure Policy, AKS RBAC, Azure
  Container Registry (ACR), Azure DevOps security controls, Azure Activity Logs.
- **ATS keywords:** Azure DevSecOps, secure SDLC, Entra ID, Managed Identity,
  Key Vault, Defender for Cloud, Azure Policy, AKS security, vulnerability
  remediation, container scanning.
- **Responsibility themes:** include security checks in Azure DevOps or GitHub
  Actions; protect secrets and identities; review AKS and registry settings;
  prioritize and resolve security findings.

## Platform Engineer

### AWS

- **Key skills:** Kubernetes platform operations, reusable IaC, GitOps,
  standard deployment patterns, developer workflows, platform observability,
  secure self-service.
- **Cloud tools:** EKS, ECS, ECR, VPC, IAM, CloudWatch, CloudFormation, CodeBuild,
  CodeDeploy, CodePipeline, Systems Manager, AWS Load Balancer Controller.
- **ATS keywords:** AWS platform engineering, EKS platform, internal developer
  platform, reusable Terraform modules, GitOps, Helm, Argo CD, self-service
  infrastructure, developer experience, platform reliability.
- **Responsibility themes:** support shared EKS capabilities; maintain reusable
  infrastructure and deployment templates; improve release workflows,
  observability, documentation, and developer enablement.

### Azure

- **Key skills:** AKS platform operations, reusable infrastructure, GitOps,
  deployment standards, developer workflows, observability, secure platform
  access.
- **Cloud tools:** AKS, ACR, Azure DevOps, Azure Repos, Azure Pipelines, Bicep,
  Terraform, Azure CNI, Application Gateway Ingress Controller, Azure Monitor,
  Microsoft Entra ID.
- **ATS keywords:** Azure platform engineering, AKS, internal developer
  platform, reusable Bicep/Terraform, GitOps, Helm, Argo CD, self-service,
  developer productivity, platform reliability.
- **Responsibility themes:** support shared AKS services; manage reusable
  deployment configuration; improve developer onboarding, release safety,
  observability, and platform operations.

## Cloud / Infrastructure Engineer

### AWS

- **Key skills:** cloud provisioning, compute and storage administration,
  networking, IAM, monitoring, backup, recovery, patching, and cost/resource
  review.
- **Cloud tools:** EC2, VPC, subnets, route tables, Internet Gateway, NAT
  Gateway, security groups, NACLs, Route 53, ALB/NLB, RDS, S3, EBS, EFS, FSx,
  AWS Backup, CloudWatch, CloudTrail, Terraform, CloudFormation, Ansible.
- **ATS keywords:** AWS infrastructure, EC2 administration, VPC networking,
  IAM, S3, RDS, Terraform, CloudFormation, backup and recovery, CloudWatch,
  cloud operations.
- **Responsibility themes:** provision infrastructure with reviewed IaC;
  maintain compute, network, storage, and access controls; troubleshoot
  connectivity and service health; support backup, patching, and recovery.

### Azure

- **Key skills:** cloud provisioning, virtual networking, compute and storage
  operations, identity, monitoring, backup, recovery, patching, and governance.
- **Cloud tools:** Azure Virtual Machines, VM Scale Sets, Virtual Network,
  subnets, Network Security Groups, route tables, NAT Gateway, Private
  Endpoints, Azure DNS, Load Balancer, Application Gateway, Azure Storage,
  Azure Files, Azure SQL, Recovery Services Vault, Azure Monitor, Bicep,
  Terraform, Ansible.
- **ATS keywords:** Azure infrastructure, Azure Virtual Network, NSG, VM Scale
  Sets, Azure Storage, Azure SQL, Bicep, Terraform, backup and recovery, Azure
  Monitor, cloud operations.
- **Responsibility themes:** provision and maintain Azure resources; manage
  network boundaries and identity; troubleshoot compute, connectivity, and
  storage; support patching, monitoring, backup, and recovery.

## Senior DevOps Engineer

### AWS

- **Key skills:** CI/CD, release automation, IaC, Docker, Kubernetes, cloud
  operations, production troubleshooting, monitoring, security checks, and
  change management.
- **Cloud tools:** EC2, EKS, ECS, ECR, S3, IAM, VPC, CloudWatch, CodePipeline,
  CodeBuild, CodeDeploy, CloudFormation, Systems Manager.
- **ATS keywords:** Senior AWS DevOps Engineer, AWS CI/CD, deployment
  automation, Terraform, CloudFormation, Docker, EKS, ECR, production support,
  release management.
- **Responsibility themes:** automate build, test, artifact, and deployment
  flows; provision AWS infrastructure using IaC; support container releases,
  production incidents, and operational improvements.

### Azure

- **Key skills:** CI/CD, release automation, IaC, Docker, Kubernetes, cloud
  operations, production troubleshooting, monitoring, security checks, and
  change management.
- **Cloud tools:** Azure DevOps, Azure Repos, Azure Pipelines, Azure Artifacts,
  AKS, ACR, Virtual Machines, Virtual Network, Azure Monitor, Bicep, Terraform.
- **ATS keywords:** Senior Azure DevOps Engineer, Azure Pipelines, CI/CD,
  deployment automation, Bicep, Terraform, Docker, AKS, ACR, production
  support, release management.
- **Responsibility themes:** automate pipeline stages and approvals; provision
  Azure infrastructure using IaC; support AKS and container deployments; improve
  production observability, security, and release reliability.

## Resume-use checklist

- Keep AWS and Azure claims separate from GCP claims; name the cloud actually
  used for each responsibility.
- Treat provider services in this guide as examples, not evidence of
  experience.
- Confirm each product name, tool, responsibility, and skill before using it.
- Do not claim hands-on experience from interview study or lab exposure unless
  it is clearly labeled as a project or lab.
- Select keywords based on the target job description; avoid keyword stuffing.
