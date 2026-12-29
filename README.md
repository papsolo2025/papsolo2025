![Building secure, automated cloud platforms](banner.svg)

## Hi, I'm Solomon Atta 👋

Cloud and DevOps engineer based in Vancouver, BC. I work across platform engineering, site reliability, DevSecOps and FinOps.

I build cloud platforms as code, keep them secure and reliable, and make their costs visible and owned: Terraform and AWS, CI/CD, Kubernetes, monitoring and incident response, and the cost practices that keep a cloud bill honest. The projects below show that work, built and run in my own AWS account.

### Experience

At Apex Alliance and Stunnerz, I've worked on the full life of cloud infrastructure, from building it to running it to keeping its costs in check:

- Infrastructure as code: reusable Terraform modules with validation built in, including a module library that blocks unapproved instance types in non-production
- CI/CD: build, test and deployment pipelines with security scanning and policy checks, so problems are caught before they reach production
- Security and governance: hardening, least-privilege access, service control policies and policy gates
- Reliability: troubleshooting production issues, monitoring and alerting, and disaster recovery planning with RTO and RPO targets
- FinOps: as FinOps Initiative Lead (DevOps Engineering) at Apex Alliance, I find cost-saving opportunities, write the business cases and lead the changes through, and I added cost estimates to pull requests so code owners see the price of a change before it merges

Before IT, I worked in finance and public-sector budgeting, so I'm as comfortable with a business case as with a Terraform plan.

### Projects

| Project | What it shows | Status |
| --- | --- | --- |
| [AWS EKS DevOps Platform](https://github.com/papsolo2025/aws-eks-devops-platform) | Site reliability, DevOps and cloud platform engineering on EKS | Complete: built, run, broken on purpose and fixed |
| [Northwind Platform](https://github.com/papsolo2025/northwind-platform) | FinOps, data engineering and AI on AWS | In progress, released lab by lab (v0.2.0) |

#### AWS EKS DevOps Platform

[aws-eks-devops-platform](https://github.com/papsolo2025/aws-eks-devops-platform) is a complete DevOps platform I built and ran on AWS, from the network up to the app. Most teams can deploy to Kubernetes; fewer can say what happens when it breaks at 2 a.m., who gets the alert and what they do next. This project is built for that: every task as code, alerts that point to a runbook, and failures practised before they happen for real.

What it shows:

- Kubernetes on EKS: add-ons and Pod Identity, a shared platform layer (AWS Load Balancer Controller, metrics-server, gp3 and EFS storage), and apps deployed with Helm using autoscaling (HPA), disruption budgets (PDB) and an ALB ingress
- Site reliability: Prometheus, Alertmanager and Grafana, 14 alert rules (11 link straight to their runbook), an SLO report, and 12 incident drills across Kubernetes, servers, Terraform drift, Lambda and S3, with 9 runbooks and a written postmortem
- DevSecOps: a Jenkins pipeline with tests, a SonarQube quality gate and Trivy scans of the code and the image, where a CRITICAL finding stops the release; multi-stage, non-root images; least-privilege access; server hardening and rolling OS patching with Ansible
- Delivery: Helm charts published to Nexus and promoted through dev, staging and prod; Lambda releases that smoke-test the new version and roll back automatically if it fails
- Operations as code: 17 scheduled jobs, from a daily health and drift check to a monthly restore of the database that measures RTO and RPO
- Cost control: budget alerts, a nightly stop of EC2, RDS and EKS node groups, and one-command stop and start

#### Northwind Platform

[northwind-platform](https://github.com/papsolo2025/northwind-platform) is a FinOps and platform engineering project I'm building in public. It's based on a made-up retailer spending about $3M a year across 30 AWS accounts and some Azure, but the infrastructure and code run on AWS for real.

What it shows:

- A cost data platform on S3, Glue and Athena using the FOCUS billing standard, encrypted with a KMS key I manage, with separate query limits for people and for pipelines
- A data quality gate that checks every month against the invoice and stops the pipeline if anything is off. While reviewing it, I found it would have let a whole missing month through, so I added a check for that
- Findings with dollar figures attached: under half of the spend assigned to a team, no commitment coverage (about $18.6K a month on the table), test environments running all weekend, and about $2.9K a month of avoidable network cost
- Unit economics: cloud cost per 1,000 orders, which rose from $500 to $527 in two months while orders grew only 3%
- An AI FinOps assistant built as an MCP server: ask a cost question in plain English and get an answer in minutes, with the SQL attached. It answers only from data the quality gate has passed, through read-only, tested tools, and it got 12 of 12 evaluation questions right (42 checks)
- A protected main branch with six required checks on every pull request, GitHub Actions pinned to exact commits, and no long-lived keys: Terraform reaches AWS through OIDC

Next up is policy as code: tag and cost rules checked on every pull request, with a cost estimate attached.

### Tools I use

AWS (EKS, EC2, RDS, S3, Lambda, IAM, KMS, Athena, Glue), Terraform (modules and HCP Terraform), Kubernetes, Helm, Docker, Jenkins, GitHub Actions, Ansible, Nexus, Python, SQL (Athena and DuckDB), Prometheus, Alertmanager, Grafana, SonarQube, Trivy, Gitleaks, FOCUS

### Get in touch

I'm open to Cloud, DevOps, Platform, Site Reliability (SRE), DevSecOps and FinOps roles, contract or permanent, in Vancouver or remote.
My full experience is on [LinkedIn](https://www.linkedin.com/in/solomon-atta-76754647/), where you can also reach me. This profile shows the work.
