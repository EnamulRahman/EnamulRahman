# Hi, I'm Enamul 👋

**DevOps / Cloud Engineer** building production-style platforms on AWS with Terraform, Kubernetes and CI/CD, and turning what I learn into tools that help others learn it too.

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

## 🚀 Featured projects

### ☸️ [EKS Memos Deployment](https://github.com/EnamulRahman/EKS-memos-deployment)
A self-hosted app on **AWS EKS**: Terraform-built VPC and cluster, Helm add-ons, **Argo CD** GitOps, NGINX ingress with Let's Encrypt HTTPS via cert-manager, automatic DNS with ExternalDNS, and IRSA so no AWS keys are stored in the cluster. CI runs Terraform checks, Checkov and Trivy. The README documents the real problems I hit and how I fixed them.

### 🐳 [Memos on ECS Fargate](https://github.com/EnamulRahman/memos-aws-infra)
The same app on **ECS Fargate** with modular Terraform (VPC, ALB, ACM, Route 53, ECR), a multi-stage Docker image **97% smaller** than the single-stage build, and GitHub Actions CI/CD using **OIDC** and least-privilege build and deploy roles, with a post-deploy health check.

### 🖥️ [Ops Desk](https://github.com/EnamulRahman/ops-desk) · [▶ Play it](https://enamulrahman.github.io/ops-desk/)
An **on-call simulator** for DevOps engineers. Fix 18 Linux, Docker and Kubernetes incidents in a simulated terminal, graded on the state of the system rather than the commands you typed. Runs entirely in the browser, with tests that play every ticket through the real UI.

### 🛰️ [Launch Desk](https://github.com/EnamulRahman/DevOps-Project-Simulator) · [▶ Play it](https://enamulrahman.github.io/DevOps-Project-Simulator/)
A **whole-project DevOps simulator**: take a Next.js + SQLite app from a laptop to production on **AWS EKS** across 19 tickets in 6 sprints. Dockerfile → multi-stage non-root image, Terraform (S3 state, VPC, EKS, IRSA, Helm add-ons), GitHub Actions with Trivy and **OIDC**, a Helm chart deployed by **Argo CD**, then a hardening incident and a safe teardown. Work in a mock VS Code and terminal, graded on the state of the system, with a built-in supervisor who coaches instead of giving answers.

### 📱 [DevOps Scroll](https://github.com/EnamulRahman/doomscrolling-app-devops) · [▶ Try it](https://enamulrahman.github.io/doomscrolling-app-devops/)
Learn DevOps by **doomscrolling**: an offline-first web app with 105 bite-sized lessons, hands-on ECS and EKS build labs, 280+ quiz questions and 47 interview scenarios.

## 🛠️ What I work with

| Area | Tools |
|---|---|
| Cloud | AWS: VPC, ECS Fargate, EKS, ECR, ALB/NLB, Route 53, ACM, IAM, CloudWatch, S3 |
| Infrastructure as code | Terraform (modules, S3 remote state with native locking) |
| Containers & orchestration | Docker (multi-stage, non-root), Kubernetes, Helm |
| CI/CD & GitOps | GitHub Actions (OIDC), Argo CD |
| Security | Checkov, Trivy, IRSA, least-privilege IAM, pre-commit |
| Foundations | Linux, Bash, Git, networking, DNS |

## 📫 Get in touch

Open to DevOps, cloud and platform engineering roles. Feel free to explore my repos or reach out.
