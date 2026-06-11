# Terraform DevSecOps Course — Zero to Production

A 20-module, hands-on course that takes you from "what is Infrastructure as Code?" to running a
production-grade, security-scanned, CI/CD-driven AWS platform with Terraform — the core skill set
of a **DevSecOps / Platform Engineer**.

> Built for: AWS as the primary cloud, Azure as the secondary, GitHub Actions + GitLab CI for
> automation, and a security-first mindset baked into every module.

---

## How this course works

Each module lives in its own folder and follows the same structure:

| Section | What it gives you |
|---|---|
| 🎯 **Objectives** | What you'll be able to *do* after the module |
| 🧠 **Concepts** | The mental model — *why* it works this way |
| 🔬 **Lab** | Hands-on exercise you run on your own machine / AWS account |
| 🌍 **Real world** | Where this is actually used in industry |
| ✅ **Checkpoint** | Questions to verify you understood it (answer before moving on) |
| 📚 **References & videos** | Official docs + videos to reinforce the material |

**Rules for getting the most out of it:**

1. **Type every line of code yourself.** No copy-paste for labs. Muscle memory is the point.
2. **Run `terraform destroy` at the end of every lab.** Labs are designed for the AWS Free Tier,
   but leaving resources running is how surprise bills happen.
3. Don't skip checkpoints. If you can't answer them, re-read the concepts section.
4. Commit your lab work to git as you go — by module 16 your own history becomes CI/CD material.

## Prerequisites

- A computer with macOS/Linux (or Windows + WSL2)
- An [AWS Free Tier account](https://aws.amazon.com/free/) — set a billing alarm first (Module 1 covers this)
- An [Azure free account](https://azure.microsoft.com/free/) — only needed from Module 14
- Basic terminal comfort (`cd`, `ls`, editing files). No prior cloud experience required.

## Course map

**Phase 1 — Foundations (Modules 1–5):** the Terraform engine itself.

| # | Module | You learn |
|---|--------|-----------|
| 1 | [Foundations & toolchain](01-foundations/) | IaC, DevSecOps mindset, install Terraform/AWS CLI, billing guardrails |
| 2 | [Core workflow](02-terraform-core-workflow/) | HCL, providers, `init/plan/apply/destroy`, first real AWS resource |
| 3 | [State](03-state/) | How Terraform *thinks* — state file, drift, inspect/move/remove |
| 4 | [Variables & outputs](04-variables-and-outputs/) | Inputs, outputs, locals, types, validation, `tfvars` |
| 5 | [Dependencies & lifecycle](05-dependencies-and-lifecycle/) | Resource graph, `depends_on`, lifecycle rules, data sources |

**Phase 2 — Real AWS infrastructure (Modules 6–10):** building actual cloud architecture.

| # | Module | You learn |
|---|--------|-----------|
| 6 | [AWS networking: VPC](06-aws-networking-vpc/) | VPC, subnets, route tables, IGW/NAT — networking from scratch |
| 7 | [Compute: EC2](07-aws-compute-ec2/) | Instances, security groups, key pairs, user_data, AMI lookups |
| 8 | [Remote state & backends](08-remote-state-backends/) | S3 backend, state locking, team workflows, state security |
| 9 | [Reusable modules](09-reusable-modules/) | Writing your own modules, versioning, the public registry |
| 10 | [Environments](10-environments/) | dev/stage/prod patterns, workspaces vs directories |

**Phase 3 — Power user & security (Modules 11–15):** depth and the "Sec" in DevSecOps.

| # | Module | You learn |
|---|--------|-----------|
| 11 | [Advanced HCL](11-advanced-hcl/) | `count`, `for_each`, dynamic blocks, functions, expressions |
| 12 | [Security I: IAM & secrets](12-security-iam-secrets/) | Least privilege, IAM policies as code, SSM/Secrets Manager |
| 13 | [Real architectures](13-real-architectures/) | ALB + Auto Scaling, RDS, Lambda — patterns you'll deploy at work |
| 14 | [Azure & multi-cloud](14-azure-multicloud/) | azurerm provider, resource groups, VNets — transferring your skills |
| 15 | [Security II: quality gates](15-testing-and-quality-gates/) | fmt/validate, tflint, Trivy, Checkov, Terratest |

**Phase 4 — Automation & scale (Modules 16–20):** the DevSecOps job itself.

| # | Module | You learn |
|---|--------|-----------|
| 16 | [CI/CD with GitHub Actions](16-cicd-github-actions/) | Plan/apply pipelines, OIDC (no stored keys!), PR plan comments |
| 17 | [CI/CD with GitLab](17-cicd-gitlab/) | GitLab CI pipelines, merge request workflows, GitLab-managed state |
| 18 | [Governance & policy](18-governance-policy-cost/) | OPA/Conftest policy-as-code, Infracost, tagging, drift detection |
| 19 | [Scaling Terraform](19-scaling-terragrunt-stacks/) | Terragrunt, state surgery (`import`, `moved`), repo architecture |
| 20 | [Capstone + certification](20-capstone-devsecops-platform/) | Full DevSecOps platform build + Terraform Associate (003) prep |

## Core video companions (used throughout)

These are the high-quality free courses this course points into repeatedly:

- 🎬 [Terraform Course — Automate your AWS cloud infrastructure](https://www.youtube.com/watch?v=SLB_c_ayRMo) — freeCodeCamp / Sanjeev Thiyagarajan (~2.5 h)
- 🎬 [Complete Terraform Course — From BEGINNER to PRO](https://www.youtube.com/watch?v=7xngnjfIlK4) — DevOps Directive / Sid Palas (~3 h, includes CI/CD + Terragrunt)
- 🎬 [TechWorld with Nana — YouTube channel](https://www.youtube.com/@TechWorldwithNana) — best conceptual explainers for Terraform/DevOps topics
- 📖 [HashiCorp official tutorials](https://developer.hashicorp.com/terraform/tutorials) — the canonical hands-on guides
- 📖 *Terraform: Up & Running* (3rd ed., Yevgeniy Brikman) — the book to buy if you buy one

## Estimated effort

~2 modules/week with labs ≈ **10 weeks**. Phase 1–2 are roughly the scope of the
**HashiCorp Terraform Associate (003)** certification; Module 20 includes a prep plan.

## Cost safety

Every lab targets the AWS Free Tier or pennies/hour resources (NAT Gateway and RDS labs call out
costs explicitly). Module 1 sets up a billing alarm before you create anything. Golden rule:
**`terraform destroy` before you walk away.**

---

*Created June 2026. Terraform examples target Terraform ≥ 1.9 and AWS provider ≥ 5.x.*
