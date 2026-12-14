<div align="center">

<img
  src="https://capsule-render.vercel.app/api?type=waving&height=280&color=0:0D1117,100:1a1a2e&text=Tanay%20Jain&reversal=false&fontColor=FF9900&fontSize=60&fontAlignY=35&animation=fadeIn&desc=Cloud%20%7C%20DevOps%20%7C%20Kubernetes%20%7C%20AWS&descSize=20&descAlignY=55&fontAlign=50"
  width="100%"
  alt="Tanay Jain — Cloud, DevOps, Kubernetes, AWS"
  style="display: block; margin-bottom: 0;"
/>
<h3>
Building repeatable infrastructure, reliable delivery pipelines, and observable cloud-native systems.
</h3>

</div>

---

🌐 **[View My Cloud & DevOps Portfolio](https://www.foliov.com/u/tanayjain)**

Explore my projects, technical skills, and hands-on work across AWS, Terraform, Kubernetes and CI/CD.

---

## 👋 About Me

I'm a BCA student focused on **Cloud, DevOps, Kubernetes, and Infrastructure Engineering**.

I learn by building real systems, deliberately breaking them, debugging failures from evidence, and documenting what I find.

My work spans:

**AWS · Terraform · Kubernetes · Docker · GitHub Actions · Ansible · Python · Bash · PostgreSQL**

I care about understanding **why systems behave the way they do**, not just getting them to work.

> **Build → Break → Diagnose → Recover → Document**
---

## 🎯 Current Focus

Going deeper into:

`Kubernetes Failure Engineering` · `Helm` · `AWS EKS` · `GitOps` · `Observability`

Current direction:

**Kubernetes → Helm → EKS → GitOps → Platform Engineering**

---

## 🧰 Technologies I Work With

<div align="center">

<img
  src="https://skillicons.dev/icons?i=aws,terraform,kubernetes,docker,prometheus,grafana,ansible,python,linux,bash,git,github,postgresql&theme=dark"
  alt="Technologies: AWS, Terraform, Kubernetes, Docker, Ansible, Python, Linux, Bash, Git, GitHub, PostgreSQL"
/>

</div>

| Area | Technologies |
|---|---|
| **Cloud** | AWS — EC2, VPC, VPC Peering, ALB, Auto Scaling, RDS, S3, DynamoDB, ECR, IAM, CloudWatch, Secrets Manager |
| **Infrastructure as Code** | Terraform, Packer |
| **Containers & Orchestration** | Docker, Docker Compose, Kubernetes, kind, Helm, Traefik, TLS Ingress, HPA |
| **CI/CD** | GitHub Actions, OIDC |
| **Observability** | Prometheus, Grafana, Loki, Grafana Alloy, Alertmanager |
| **Configuration & Remote Management** | Ansible, AWS Systems Manager |
| **Languages** | Python, Bash |
| **Database** | PostgreSQL |
| **Operating Systems** | Linux / Ubuntu |

---

## 🏗️ Flagship Projects

### 01 · Kubernetes Failure Engineering Capstone

**[→ View Repository](https://github.com/tanayjdev/k8s-flask-devops-capstone)**

**September–December 2026 · Completed implementation and documented validation**

A Flask + PostgreSQL application on a local multi-node `kind` cluster, developed into an evidence-driven Kubernetes debugging and failure-engineering environment.

#### Highlights

- Separate Dev and Prod namespaces with independent Helm releases.
- Reusable Helm chart with environment-specific values, upgrades, rollback, and adoption of existing resources.
- Traefik Ingress with host- and path-based routing, HTTPS, and separate TLS Secrets.
- Kubernetes Services, EndpointSlices, ConfigMaps, and Secrets.
- Startup, readiness, and liveness probes explored through controlled failure exercises.
- PostgreSQL Deployments and PersistentVolumeClaims, with storage identity preservation checks.
- Dedicated ServiceAccount with `automountServiceAccountToken: false`; application RBAC audited.
- Helm-managed `autoscaling/v2` HPA in Dev: 1–3 replicas, 70% CPU utilization target.
- Controlled HPA validation: verified scale-up from 1 to 3 Ready replicas under load and eventual return to 1 after load removal; the exact intermediate `3 → 2 → 1` sequence was not established.
- Dev-scoped observability: Prometheus ServiceMonitor target verified UP, six-panel Grafana dashboard, Grafana Alloy + Loki log collection, and controlled Alertmanager Slack `FIRING`/`RESOLVED` notification tests.
- Reproducible rebuild verified in isolated namespace `sep28-repro`.
- Documented limitations: NetworkPolicy enforcement unverified, one PostgreSQL replica per namespace, no tested backup/restore, and no production deployment.

**Stack:** `Kubernetes` · `kind` · `Helm` · `Traefik` · `HPA` · `Prometheus` · `Grafana` · `Loki` · `Grafana Alloy` · `Alertmanager` · `Flask` · `PostgreSQL` · `Docker`

**Project scope:** Local learning and demonstration environment; not production-deployed.

---

### 02 · Terraform IaC Platform

**[→ View Repository](https://github.com/tanayjdev/terraform-lab)**

**Aug 2026 · Completed**

A modular Terraform platform for repeatable AWS infrastructure and automated environment provisioning.

#### Highlights

- Modular Terraform — VPC, ALB, ASG, RDS
- Remote state using S3 + DynamoDB locking
- GitHub Actions with OIDC-based AWS authentication
- Packer-built AMIs
- Ansible over AWS SSM
- AWS Secrets Manager integration
- Dev/prod environment replication
- Terraform import and infrastructure parity checks

**Stack:** `Terraform` · `Packer` · `Ansible` · `AWS` · `GitHub Actions` · `OIDC`

---

### 03 · Flask + PostgreSQL CI/CD on AWS

**[→ View Repository](https://github.com/tanayjdev/flask-docker-app)**

**Jul 2026 · Completed**

An end-to-end AWS deployment demonstrating automated application delivery, container publishing, infrastructure integration, and health verification.

#### Highlights

- GitHub Actions — lint → test → build → deploy → verify
- Docker Buildx with layer caching
- Amazon ECR image publishing
- EC2 deployment automation
- Custom VPC
- PostgreSQL RDS
- Application Load Balancer
- CloudWatch monitoring

**Stack:** `Flask` · `PostgreSQL` · `Docker` · `GitHub Actions` · `EC2` · `RDS` · `ALB` · `ECR`

---

## 🧰 Additional Work

### ☁️ AWS Automation

**[aws-automation](https://github.com/tanayjdev/aws-automation)**

Python + boto3 automation for AWS administration, infrastructure checks, uptime monitoring, and reporting.

### 🐧 Linux Automation

**[linux-bash-scripts](https://github.com/tanayjdev/linux-bash-scripts)**

Bash automation for system health monitoring, disk alerts, log cleanup, user provisioning, and verified backups.

### 🌐 EWB AWS VPC Peering

**[EWB-VPC-Peering](https://github.com/tanayjdev/EWB-VPC-Peering)**

Internship lab documenting private cross-VPC connectivity between `10.10.0.0/16` and `10.20.0.0/16`, route-table configuration, bastion-based OpenSSH `ProxyJump` access, and controlled ICMP failure/recovery validation. The lab resources were removed after testing.

---

## ✍️ Technical Writing

I document the systems I build, the failures I reproduce, and the engineering decisions behind them.

### Latest

- **[Kubernetes Observability for a Flask App: Prometheus, Grafana, Loki, Alloy, and Alertmanager](https://dev.to/tanayjdev/kubernetes-observability-for-a-flask-app-prometheus-grafana-loki-alloy-and-alertmanager-1fnm)** — December 3, 2026

### Recent

- **[From Kubernetes Fundamentals to Helm, Ingress, TLS & Autoscaling: My Capstone Journey](https://dev.to/tanayjdev/from-kubernetes-fundamentals-to-helm-ingress-tls-autoscaling-my-capstone-journey-1je2)**

### Cloud & DevOps

- [Moving Beyond the Happy Path: Failure Engineering, EndpointSlices, and Kubernetes Debugging](https://dev.to/tanayjdev/moving-beyond-the-happy-path-failure-engineering-endpointslices-and-kubernetes-debugging-2nkk)
- [A Month of Building Real Infrastructure as Code — Terraform, Packer, and Ansible](https://dev.to/tanayjdev/a-month-of-building-real-infrastructure-as-code-terraform-packer-and-ansible-2li0)
- [From Manual Deployments to Production-Style CI/CD on AWS](https://dev.to/tanayjdev/from-manual-deployments-to-production-style-cicd-building-an-automated-flask-pipeline-with-github-21ch)
- [How I Deployed a Flask App on AWS with RDS, ALB & VPC](https://dev.to/tanayjdev/how-i-deployed-a-flask-app-on-aws-with-rds-alb-and-vpc-as-a-student-9ld)
- [My CI Pipeline Failed on the First Push — Here's What I Learned](https://dev.to/tanayjdev/my-ci-pipeline-failed-on-the-first-push-heres-what-i-learned-5bjo)
- [How I Built 5 Linux Automation Scripts on AWS EC2](https://dev.to/tanayjdev/how-i-built-5-linux-automation-scripts-on-aws-ec2-3pk4)

**More:** [dev.to/tanayjdev](https://dev.to/tanayjdev)

---

## 🤝 Connect

I'm interested in opportunities and conversations around **Cloud, DevOps, Kubernetes, and Infrastructure Engineering.**

<div align="center">

<a href="https://linkedin.com/in/tanayjdev">
  <img
    src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"
    alt="LinkedIn"
  />
</a>

<a href="https://github.com/tanayjdev">
  <img
    src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"
    alt="GitHub"
  />
</a>

<a href="https://dev.to/tanayjdev">
  <img
    src="https://img.shields.io/badge/Dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white"
    alt="Dev.to"
  />
</a>

</div>

<img
  src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,100:0D1117&height=150&section=footer"
  width="100%"
  alt=""
/>
