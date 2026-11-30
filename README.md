# Hi, I'm Mark 👋

**DevOps / Platform Engineer focused on CI/CD and delivery automation.** 15+ years running production Linux infrastructure, now building the pipelines that ship it: automated, repeatable, and safe to deploy on a Friday.

I design CI/CD pipelines that take code from commit to production with testing, security scanning, and deployment built in. I pair them with Ansible, Helm, and GKE so every environment is reproducible, not hand-built.

---

## CI/CD & Delivery

* **Pipelines:** Jenkins, GitLab CI/CD, GitHub Actions
* **Pipeline design:** multi-stage build → test → scan → deploy workflows, pipeline-as-code, environment promotion
* **Config & deployment automation:** Ansible (playbooks and roles), Helm, Rundeck
* **Secrets & certificates in pipelines:** HashiCorp Vault, Vault PKI
* **Release reliability:** repeatable deploys, rollback-friendly patterns, post-deploy monitoring

## Platform & Infrastructure

* **Kubernetes:** GKE, Helm, deployments and services (currently working toward certification)
* **Cloud:** GCP (compute, networking, storage, deployment patterns)
* **Virtualization:** VMware ESX, Proxmox
* **Observability:** Prometheus, Alertmanager, Grafana
* **Data:** PostgreSQL (backup/recovery, performance tuning, reliability)
* **AI-assisted troubleshooting and automation** with Claude Code

---

## Featured Labs

### ☁️ [Azure CI/CD Lab](https://github.com/marksallee/azure-ci-cd-lab)
Feature branch to production on Azure. Pull requests need passing checks; after the merge, one container image is built once and promoted through dev, staging (with integration tests), and a manual approval gate before prod, all on Azure Container Apps.

**GitHub Actions · Azure · OIDC (no stored secrets) · Terraform**

### 🔁 [GitLab CI/CD on Proxmox](https://github.com/marksallee/gitlab-ci-home-lab-github)
A complete self-hosted CI/CD platform in my home lab: GitLab CE with a container registry, a Docker runner, and a deploy target. The pipeline lints, tests, builds, security-scans, and deploys a Flask app to staging, with a manual gate for production.

**GitLab CI · Terraform · Ansible · Trivy · gitleaks**

### 🏗️ [Terraform Proxmox Lab](https://github.com/marksallee/terraform-proxmox-lab)
Infrastructure as code for a home lab: Terraform provisions Ubuntu LXC containers on Proxmox through a reusable module with API-token auth, then hands off to Ansible to configure Nginx, a Flask app, and PostgreSQL.

**Terraform · Proxmox · Ansible**

### 🟧 [AWS Team Baseline Platform](https://github.com/marksallee/team-baseline-platform)
Self-service AWS infrastructure baseline for product teams. One shared Terraform module gives each team an IAM role scoped to its own S3 buckets, with isolated state per team and CI that runs only for the team whose file changed. Designed to scale to hundreds of teams with no platform code changes, and tested without deploying to AWS.

**Terraform · AWS (IAM, S3) · GitHub Actions**

---

## Currently Exploring

* Azure AZ-104 and AKS
* Building out ArgoCD, GitLab CI, and GitHub Actions for automated deploy
* Kubernetes delivery workflows - Kubernetes Certified Admin study


---

📫 [LinkedIn](https://www.linkedin.com/in/mark-sallee-4504a28/)
