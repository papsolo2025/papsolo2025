![Building secure, automated cloud platforms](banner.svg)

## Hi, I'm Solomon Atta 👋

Cloud and DevOps engineer based in Vancouver, BC. I work across platform engineering, site reliability, DevSecOps and FinOps.

I build cloud platforms as code, keep them secure and reliable, and make their costs visible and owned: Terraform and AWS, CI/CD, Kubernetes, monitoring and incident response, and the cost practices that keep a cloud bill honest.

### Experience

At Apex Alliance and Stunnerz, I've worked on the full life of cloud infrastructure, from building it to running it to keeping its costs in check:

- Infrastructure as code: reusable Terraform modules with validation built in, including a module library that blocks unapproved instance types in non-production
- CI/CD: build, test and deployment pipelines with security scanning and policy checks, so problems are caught before they reach production
- Security and governance: hardening, least-privilege access, service control policies and policy gates
- Reliability: troubleshooting production issues, monitoring and alerting, and disaster recovery planning with RTO and RPO targets
- FinOps: as FinOps Initiative Lead (DevOps Engineering) at Apex Alliance, I find cost-saving opportunities, write the business cases and lead the changes through, and I added cost estimates to pull requests so code owners see the price of a change before it merges

Before IT, I worked in finance and public-sector budgeting, so I'm as comfortable with a business case as with a Terraform plan.

### What I'm working on

[northwind-platform](https://github.com/papsolo2025/northwind-platform) is a FinOps and platform engineering project I'm building in public. It's based on a made-up retailer spending about $3M a year across 30 AWS accounts and some Azure, but the infrastructure and code run on AWS for real. It's in progress, and I'm adding to it lab by lab.

So far it has:

- A cost data platform on S3, Glue and Athena using the FOCUS billing standard, encrypted with a KMS key I manage, with separate query limits for people and for pipelines
- A data quality gate that checks every month against the invoice and stops the pipeline if anything is off. While reviewing it, I found it would have let a whole missing month through, so I added a check for that
- Findings with dollar figures attached: under half of the spend assigned to a team, no commitment coverage (about $18.6K a month on the table), test environments running all weekend, and about $2.9K a month of avoidable network cost
- A protected main branch with six required checks on every pull request (Terraform validation and formatting, Trivy, Gitleaks, Python tests and the quality gate), and GitHub Actions pinned to exact commits
- No long-lived keys: Terraform reaches AWS through OIDC, and I sign in through IAM Identity Center

Next up is the first release with Northwind's data in Athena, then an AI FinOps assistant built as an MCP server with read-only, tested tools. Later labs add Kubernetes, GitOps, monitoring with SLOs and burn-rate alerts, and incident runbooks.

### DevOps lab on AWS (private for now, happy to walk through it)

Before Northwind I built and ran a full DevOps environment on AWS, spread across six repos. It's private while I bring the best parts into Northwind, but I can demo any of it.

- Kubernetes: an EKS cluster with add-ons and Pod Identity, a shared platform layer (AWS Load Balancer Controller, metrics-server, gp3 storage), and apps deployed with Helm using autoscaling (HPA), disruption budgets (PDB) and an ALB ingress
- Reliability: Prometheus, Alertmanager and Grafana dashboards, alert rules with a runbook for each alert, and 13 incident drills (Kubernetes, servers, Terraform drift, Lambda and S3) that I used to practise diagnosing and fixing failures under pressure
- DevSecOps: a Jenkins pipeline that runs tests, SonarQube code analysis and Trivy image scanning before anything ships; multi-stage, non-root container images; least-privilege IAM with Pod Identity; server hardening and rolling OS patching with Ansible
- Delivery: Helm charts published to Nexus and promoted through dev, staging and prod; Lambda releases that smoke-test the new version and roll back automatically if it fails
- Operations and cost: scheduled ops jobs in Jenkins, a nightly stop of EC2, RDS and EKS node groups, AWS Backup, and budget alerts

### Tools I use

AWS (EKS, EC2, RDS, S3, Lambda, IAM, KMS, Athena, Glue), Terraform (modules and HCP Terraform), Kubernetes, Helm, Docker, Jenkins, GitHub Actions, Ansible, Nexus, Python, SQL (Athena and DuckDB), Prometheus, Alertmanager, Grafana, SonarQube, Trivy, Gitleaks, FOCUS

### Get in touch

I'm open to Cloud, DevOps, Platform, Site Reliability (SRE), DevSecOps and FinOps roles, contract or permanent, in Vancouver or remote.
You can reach me on [LinkedIn](https://www.linkedin.com/in/solomon-atta-76754647/)
