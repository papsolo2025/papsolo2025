![Building secure, automated cloud platforms](banner.svg)

## Hi, I'm Solomon Atta 👋

**Cloud / DevOps engineer · FinOps** · Vancouver, BC

I build cloud platforms as code and make their cost visible, owned and under control: Terraform and AWS,
CI/CD and GitOps, Kubernetes, observability, and the FinOps practices that keep a bill honest.

### Featured work

**northwind-platform** (being published): a personal project that turns a
FinOps case study (an illustrative retailer with 28 cost gaps) into a working platform:
- FOCUS cost data lake on S3, Glue and Athena, with a quality gate that reconciles totals to within 1%
- An AI assistant (MCP server) that answers cost questions with fixed, tested, read-only tools
- Cost control plane: budgets with an automatic spending freeze, anomaly detection, Lambdas that open tickets
  and stop idle dev resources, Cloud Custodian waste and lifecycle policies, retention as code
- Policy as code (OPA on Terraform plans, Kyverno in the cluster), GitOps with Argo CD, SLO burn-rate alerts
- Built in a Codespace with HCP Terraform and OIDC: no long-lived keys anywhere

**DevOps lab suite**: an end-to-end AWS environment built and operated as a set of repos:
| Repo | What it is |
|---|---|
| [lab-terraform](https://github.com/papsolo2025/lab-terraform) | VPC, EC2, EKS with add-ons and Pod Identity, RDS, ECR, IAM, AWS Backup, budgets, nightly stop schedule |
| [lab-app](https://github.com/papsolo2025/lab-app) | Orders API: tests, multi-stage non-root image, Helm (HPA, PDB, ALB), Jenkins pipeline with SonarQube, Trivy and Nexus |
| [lab-platform](https://github.com/papsolo2025/lab-platform) | Shared Kubernetes platform: Load Balancer Controller, Prometheus, Alertmanager, Grafana, alert rules |
| [lab-ops](https://github.com/papsolo2025/lab-ops) | Operations automation scheduled by Jenkins, runbooks, and incident drills |
| [lab-ansible](https://github.com/papsolo2025/lab-ansible) | Server build, hardening, patching and housekeeping, found by AWS tags |
| [lab-serverless](https://github.com/papsolo2025/lab-serverless) | Lambda functions: export processing with a dead-letter queue, and an EC2/RDS/EKS scheduler |

### Toolbox
AWS · Terraform (modules, HCP Terraform) · Kubernetes / EKS · Helm · Argo CD · Jenkins · GitHub Actions ·
Ansible · Python · SQL (Athena, DuckDB) · Prometheus · Grafana · OPA · Kyverno · Cloud Custodian · FOCUS

### Contact
Open to Cloud, DevOps, Platform, SRE and FinOps roles (contract or permanent) in Vancouver or remote
