# Module 1 — Foundations: IaC, DevSecOps, and Your Toolchain

## 🎯 Objectives

By the end of this module you can:

- Explain what Infrastructure as Code (IaC) is and why companies pay for it
- Explain where Terraform sits vs. Ansible, CloudFormation, Pulumi, and CDK
- Describe the DevSecOps loop and where IaC fits in it
- Have a working local toolchain: Terraform, AWS CLI, git, VS Code
- Have an AWS account with **billing alarms** and a **non-root admin user** — the safe way

## 🧠 Concepts

### What problem does IaC solve?

Before IaC, infrastructure was built by clicking in web consoles ("ClickOps"). That gives you:

- **No history** — nobody knows who changed what, or why
- **No reproducibility** — "works in dev" can't be reliably recreated in prod
- **No review** — a typo in a firewall rule goes live with zero eyes on it
- **Drift** — environments slowly diverge until deployments become folklore

IaC turns infrastructure into **text files in git**. Suddenly infrastructure gets everything code
has: diffs, pull-request review, rollback, CI pipelines, automated security scanning. That last
one is the bridge to DevSecOps: *you can't security-scan a mouse click, but you can scan a file.*

### Declarative vs. imperative

- **Imperative** (bash scripts, AWS CLI): "create a server, then create a disk, then attach it."
  You describe *steps*. Running it twice creates duplicates.
- **Declarative** (Terraform): "there should exist one server with one disk attached."
  You describe the *end state*; the tool computes the steps. Running it twice changes nothing —
  this property is called **idempotency** and it's why Terraform is safe to run in automation.

### Where Terraform fits in the landscape

| Tool | Type | Notes |
|---|---|---|
| **Terraform / OpenTofu** | Declarative, provisioning | Multi-cloud, huge ecosystem, industry default |
| CloudFormation / Bicep | Declarative, provisioning | AWS-only / Azure-only |
| Pulumi / CDK | Provisioning via real code (Python/TS) | Great for dev-heavy teams; smaller talent pool |
| Ansible | Configuration management | Configures what's *inside* servers; often paired *with* Terraform |
| Docker / Kubernetes | Runtime platform | Terraform commonly provisions the clusters they run on |

> **Future-proofing note:** In 2023 HashiCorp changed Terraform's license (BUSL), and the
> community forked it as [OpenTofu](https://opentofu.org/) (Linux Foundation). Everything in this
> course works in both — the language (HCL), workflow, and providers are the same. Learn
> Terraform; you automatically know OpenTofu.

### The DevSecOps loop

```
 Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
        ▲                                                      │
        └──────────────────── feedback ────────────────────────┘
```

DevSecOps means security is **inside** the loop, not a gate at the end:

- **Code**: IaC reviewed in pull requests; secrets never committed
- **Test**: static analysis of Terraform (Checkov/Trivy — Module 15)
- **Release**: policy-as-code blocks non-compliant infra (OPA — Module 18)
- **Deploy**: pipelines authenticate with short-lived credentials, not stored keys (OIDC — Module 16)
- **Operate**: drift detection catches manual console changes (Module 18)

This course *is* that loop, learned left to right.

## 🔬 Lab — Set up your machine and a safe AWS account

### 1. Install the toolchain (macOS / Homebrew)

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform awscli git
terraform -version   # expect 1.9+
aws --version
```

(Linux/Windows: see [official install docs](https://developer.hashicorp.com/terraform/install).)

Install [VS Code](https://code.visualstudio.com/) with the **HashiCorp Terraform** extension —
you get syntax highlighting, autocomplete, and inline docs.

### 2. Create your AWS account the safe way

1. Sign up at [aws.amazon.com/free](https://aws.amazon.com/free/).
2. **Enable MFA on the root account immediately** (IAM → root user → MFA).
3. **Never use root again** for daily work. In IAM Identity Center (or plain IAM), create a user
   `terraform-admin` with `AdministratorAccess` (we'll tighten this in Module 12 — admin is a
   learning-phase shortcut, not a practice).
4. Create an access key for that user and configure the CLI:

```bash
aws configure
# AWS Access Key ID:     <your key>
# AWS Secret Access Key: <your secret>
# Default region name:   us-east-1
# Default output format: json

aws sts get-caller-identity   # verify — shows your account + user ARN
```

### 3. Billing guardrails — do this before creating any resource

Console → **Billing → Budgets → Create budget** → Zero spend budget (or $5/month with email
alert). This is your safety net for the entire course.

### 4. First taste of Terraform — no cloud needed

```bash
mkdir ~/tf-hello && cd ~/tf-hello
```

Create `main.tf`:

```hcl
resource "local_file" "hello" {
  filename = "${path.module}/hello.txt"
  content  = "Infrastructure as Code, managed by Terraform!\n"
}
```

```bash
terraform init      # downloads the "local" provider
terraform plan      # shows: 1 to add
terraform apply     # type yes — creates hello.txt
cat hello.txt
terraform destroy   # removes it
```

You just ran the full Terraform lifecycle. Module 2 explains what each step actually did.

## 🌍 Real world

- Netflix, Uber, Shopify and most cloud-native companies manage thousands of cloud resources via
  Terraform in git — engineers propose infra changes by pull request.
- Job postings for "DevSecOps Engineer" and "Platform Engineer" list Terraform + a CI tool
  (GitHub Actions/GitLab) as the top two hard skills, exactly this course's spine.
- Auditors (SOC 2, ISO 27001) increasingly accept git history + pipeline logs as change-management
  evidence — IaC literally makes compliance cheaper.

## ✅ Checkpoint

1. Why is idempotency essential for running infrastructure tooling in CI?
2. Terraform vs. Ansible — which provisions the server, which configures inside it?
3. Why must the AWS root account never be used for Terraform?
4. What is OpenTofu and why does it exist?

## 📚 References & videos

- 📖 [What is Infrastructure as Code? — HashiCorp](https://developer.hashicorp.com/terraform/intro)
- 📖 [Terraform install guide](https://developer.hashicorp.com/terraform/install)
- 📖 [AWS account security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- 🎬 [Terraform Course — first 30 min (setup + IaC intro)](https://www.youtube.com/watch?v=SLB_c_ayRMo) — freeCodeCamp
- 🎬 [Terraform explained — TechWorld with Nana](https://www.youtube.com/@TechWorldwithNana) (search "Terraform explained in 15 mins")
- 📖 [OpenTofu manifesto](https://opentofu.org/manifesto/) — context on the license fork

➡️ Next: [Module 2 — The Core Workflow](../02-terraform-core-workflow/)
