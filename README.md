### Hi, I'm Aditya Kumar 👋

**DevOps & Cloud Infrastructure Engineer** focused on building automated CI/CD pipelines, resilient Kubernetes platforms, and cost-disciplined AWS architectures.

---

### Core Tech Stack
* **Cloud & IaC:** AWS (`EKS`, `RDS`, `VPC`, `IAM`, `ELB`, `CloudWatch`), Terraform
* **Containers & Orchestration:** Kubernetes (`EKS`, `K3s`), Docker (multi-arch `arm64`/`amd64`), Helm, Openshift
* **CI/CD & DevSecOps:** Jenkins, GitHub Actions, Trivy (CVE scanning), Ruff, Pytest
* **Observability & Backend:** Prometheus, Grafana, Python (FastAPI), PostgreSQL 16, Redis 7

---

### Featured Project: [OrderPulse — End-to-End DevSecOps & Cloud Migration](https://github.com/kAditya300/orderpulse-devops-e2e)
* Engineered a stateful microservices platform (FastAPI, Redis Cache-Aside & async queue, PostgreSQL `SELECT ... FOR UPDATE` row locking) and migrated workloads from a bare-metal K3s cluster to **Amazon EKS & private Amazon RDS** via **Terraform** with zero public database exposure.
* Built a multi-stage **Jenkins** DevSecOps pipeline (`Ruff`, `Pytest`, `Trivy`, multi-arch Docker Buildx) and validated live p95 latency and cache hit ratios via **Grafana** and **AWS CloudWatch**.
