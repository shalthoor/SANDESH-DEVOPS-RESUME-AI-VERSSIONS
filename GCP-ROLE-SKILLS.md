# GCP DevOps Role Skills and ATS Reference

This guide organizes GCP-focused skills, technologies, tools, ATS terms, and
responsibility themes by role. It is a reference bank, not proof of experience.
Use only tools and responsibilities that match work you have actually done and
can explain in an interview. Do not add unsupported metrics, certifications, or
project claims.

## Shared GCP and third-party foundation

- **Cloud:** Google Cloud Platform (GCP), Google Cloud Console, gcloud CLI,
  Cloud Shell.
- **Compute and data:** Compute Engine (GCE), Google Kubernetes Engine (GKE),
  Cloud Run, Cloud Functions, Cloud SQL, Cloud Storage, Filestore.
- **Networking:** VPC, subnets, firewall rules, routes, Cloud NAT, Cloud Router,
  Cloud DNS, Cloud VPN, VPC peering, Cloud Load Balancing.
- **Containers and delivery:** Docker, BuildKit, Kubernetes, Artifact Registry,
  Helm, Kustomize, Argo CD, Argo Rollouts, Cloud Build, Cloud Deploy.
- **Infrastructure and pipelines:** Terraform, Ansible, Git, GitHub Actions,
  Jenkins, GitLab CI/CD, Azure DevOps (CI/CD tool only).
- **Security and policy:** IAM, service accounts, Workload Identity Federation,
  Secret Manager, Cloud KMS, Security Command Center, Cloud Audit Logs,
  SonarQube, Trivy, Gitleaks, Kyverno, OPA Gatekeeper.
- **Observability and operations:** Cloud Monitoring, Cloud Logging, Cloud
  Trace, OpenTelemetry, Prometheus, Grafana, ELK Stack, Splunk, Jira,
  ServiceNow, Confluence.
- **Automation languages:** Python, Bash, PowerShell, Go, Linux shell.

## Site Reliability Engineer (SRE) / Production Engineer

**Role focus:** Production availability, service health, incident response,
observability, operational readiness, and continuous reliability improvements.

**Key skills**

- Incident response, on-call support, escalation, root cause analysis (RCA),
  corrective and preventive actions, post-incident reviews.
- Service Level Indicators (SLIs), Service Level Objectives (SLOs), Service
  Level Agreements (SLAs), error budgets, service health reviews.
- Production troubleshooting across GKE, Compute Engine, networking, databases,
  deployments, latency, CPU, and memory.
- High availability, capacity planning, autoscaling, backup validation, restore
  testing, disaster recovery, and recovery objectives (RPO/RTO).
- Monitoring, logging, metrics, tracing, alert tuning, runbooks, change
  management, and operational automation.

**Tools and technologies:** GKE, Kubernetes, Cloud Monitoring, Cloud Logging,
Cloud Trace, Prometheus, Grafana, ELK Stack, Splunk, OpenTelemetry, Cloud SQL,
Cloud Storage, Compute Engine, Cloud Load Balancing, Terraform, Python, Bash,
gcloud CLI, Jira, ServiceNow, Confluence.

**Responsibility themes**

- Monitor production services and infrastructure; investigate alerts and
  service degradation.
- Participate in on-call and incident response; document RCA and track
  follow-up actions.
- Troubleshoot Kubernetes workloads, GCP networking, database connectivity,
  releases, and resource saturation.
- Improve health checks, dashboards, alerting, autoscaling, runbooks, backup
  validation, and recovery readiness.

**ATS keywords:** Site Reliability Engineering, SRE, production support,
production operations, incident management, on-call, RCA, observability,
monitoring, alerting, SLI, SLO, SLA, error budget, high availability,
reliability engineering, capacity planning, disaster recovery, RPO, RTO,
Kubernetes troubleshooting, GKE, Cloud Monitoring, Cloud Logging.

## DevSecOps Engineer

**Role focus:** Integrate security controls into application delivery,
infrastructure changes, GCP identity, and Kubernetes operations.

**Key skills**

- Secure CI/CD, security gates, vulnerability triage, remediation tracking,
  secret detection, container and dependency scanning.
- Least-privilege IAM, service-account hygiene, Workload Identity, Kubernetes
  RBAC, auditability, key and secret management.
- GKE security configuration, network policies, secure image workflows, and
  policy-as-code review.
- Security findings management, change control, risk documentation, and
  collaboration with engineering and security teams.

**Tools and technologies:** Cloud IAM, Workload Identity Federation, Secret
Manager, Cloud KMS, Security Command Center, Cloud Audit Logs, Cloud Armor,
GKE, Kubernetes RBAC, Artifact Registry, Cloud Build, GitHub Actions, Jenkins,
GitLab CI/CD, Terraform, SonarQube, Trivy, Gitleaks, Kyverno, OPA Gatekeeper.

**Responsibility themes**

- Add source, dependency, secret, container-image, and infrastructure checks to
  delivery workflows where those tools are used.
- Review IAM, service-account, secret, audit-log, and workload security
  configurations.
- Track findings through validation, prioritization, remediation, and
  documented closure.
- Support policy checks and secure deployment controls for GKE workloads.

**ATS keywords:** DevSecOps, secure SDLC, security automation, CI/CD security,
SAST, vulnerability management, container security, secret scanning, IAM,
least privilege, Workload Identity, Kubernetes RBAC, policy as code, GKE
security, audit logging, remediation, Trivy, SonarQube, Gitleaks.

## Platform Engineer

**Role focus:** Reliable, reusable GCP and Kubernetes capabilities that
standardize application delivery and improve developer workflows.

**Key skills**

- GKE platform operations, Kubernetes workload configuration, cluster
  maintenance, resource management, and platform troubleshooting.
- Reusable Terraform modules, Helm charts, Kustomize overlays, GitOps, and
  standardized deployment workflows.
- CI/CD templates, artifact management, developer documentation, operational
  automation, observability, and platform reliability.
- Secure platform access with IAM, Workload Identity, Kubernetes RBAC, and
  secrets management.

**Tools and technologies:** GKE, Kubernetes, Docker, Artifact Registry,
Terraform, Ansible, Helm, Kustomize, Argo CD, Argo Rollouts, Cloud Build,
Cloud Deploy, GitHub Actions, Jenkins, GitLab CI/CD, Istio, NGINX, Prometheus,
Grafana, Cloud Monitoring, Cloud Logging, Python, Bash, gcloud CLI.

**Responsibility themes**

- Support shared GKE environments, reusable deployment configuration, and
  repeatable infrastructure patterns.
- Improve build, release, rollout, rollback, and GitOps workflows.
- Provide platform documentation, troubleshooting guidance, and operational
  support to development teams.
- Monitor platform health and address capacity, security, reliability, and
  configuration drift.

**ATS keywords:** platform engineering, internal developer platform, GKE,
Kubernetes platform, reusable Terraform modules, self-service, GitOps, Argo CD,
Helm, Kustomize, developer experience, platform reliability, deployment
automation, service mesh, observability.

## GCP Cloud / Infrastructure Engineer

**Role focus:** Provision, configure, secure, monitor, and maintain GCP
infrastructure and networking.

**Key skills**

- Compute Engine, GKE, Cloud SQL, Cloud Storage, Filestore, and Cloud Run
  operations.
- VPC design and troubleshooting, subnets, firewall rules, routing, NAT, DNS,
  load balancing, VPN, and private connectivity.
- Terraform-based provisioning, configuration management, access controls,
  backup, restore, monitoring, and cost/resource review.
- Infrastructure documentation, change management, patching, and production
  troubleshooting.

**Tools and technologies:** Compute Engine, instance templates, managed
instance groups, GKE, VPC, Cloud NAT, Cloud Router, Cloud DNS, Cloud VPN, Cloud
Interconnect, Cloud Load Balancing, Cloud Armor, Cloud SQL, Cloud Storage,
Filestore, IAM, Secret Manager, Cloud KMS, Security Command Center, Terraform,
Ansible, gcloud CLI, Cloud Monitoring, Cloud Logging.

**Responsibility themes**

- Provision and maintain GCP resources with version-controlled infrastructure
  changes.
- Troubleshoot VM availability, GKE workload health, firewall/routing,
  connectivity, DNS, and storage/database operations.
- Manage IAM and service-account access, monitor resource health, and support
  backup, recovery, maintenance, and capacity activities.

**ATS keywords:** GCP infrastructure, cloud engineering, Compute Engine, GKE,
VPC networking, Cloud NAT, Cloud Router, Cloud DNS, Cloud Load Balancing,
Terraform, infrastructure as code, IAM, Cloud SQL, Cloud Storage, backup and
recovery, cloud monitoring, cloud operations.

## Senior DevOps Engineer

**Role focus:** Automate software delivery and infrastructure operations while
supporting reliable production releases on GCP.

**Key skills**

- CI/CD pipeline design and operations, build/test/deploy automation, release
  validation, approvals, rollback, and version control.
- Terraform, reusable infrastructure modules, configuration automation,
  containers, Kubernetes, and GKE.
- Production troubleshooting, monitoring, security checks, collaboration, and
  operational documentation.

**Tools and technologies:** GitHub Actions, Jenkins/Jenkinsfile, GitLab CI/CD,
  Azure DevOps (CI/CD tool only), Cloud Build, Cloud Deploy, Terraform, Ansible,
  Docker, BuildKit, Kubernetes, GKE, Artifact Registry, Helm, Argo CD,
  Prometheus, Grafana, Cloud Monitoring, Cloud Logging, Python, Bash, gcloud CLI.

**Responsibility themes**

- Maintain automated build, test, artifact, deployment, and rollback workflows.
- Provision GCP resources with reviewed IaC and support GKE/container releases.
- Investigate pipeline and production issues; improve observability,
  repeatability, security checks, and operational runbooks.

**ATS keywords:** Senior DevOps Engineer, GCP DevOps, CI/CD, continuous
integration, continuous delivery, deployment automation, release management,
Terraform, infrastructure as code, Docker, Kubernetes, GKE, Artifact Registry,
production support, monitoring, automation, GitOps.

## Resume-use checklist

- Select the section that matches the target job; do not paste every keyword
  into one resume.
- Keep cloud-provider claims accurate. This guide is GCP-focused.
- Use only tools and responsibilities that the candidate has actually used or
  performed.
- Do not claim seniority, leadership, compliance, project ownership, or
  measurable impact without evidence.
- Prefer a focused skills section and concise, evidence-based bullets over
  keyword stuffing.
