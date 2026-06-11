# Module 15 — Security II: Scanning, Linting, and Testing Terraform

## 🎯 Objectives

- Build a local quality pipeline: `fmt` → `validate` → **tflint** → **Trivy/Checkov**
- Read scanner findings, fix them, and *suppress with justification* when appropriate
- Write a native Terraform test (`terraform test`) and understand where Terratest fits
- Wire it all into `pre-commit` so the gate runs before code ever leaves your machine

## 🧠 Concepts

### The static-analysis ladder

| Layer | Tool | Catches |
|---|---|---|
| Format | `terraform fmt -check` | Style drift (kills diff noise) |
| Syntax/types | `terraform validate` | Errors before any API call |
| Lint | [tflint](https://github.com/terraform-linters/tflint) + AWS ruleset | Invalid instance types, deprecated syntax, unused declarations |
| **Security (SAST)** | [Trivy](https://trivy.dev) or [Checkov](https://www.checkov.io) | Unencrypted storage, open SGs, missing logging, public buckets… |
| Policy (org rules) | OPA/Conftest — Module 18 | *Your* rules, not generic ones |
| Tests | `terraform test` / Terratest | Does the module actually produce what it promises? |

This ladder **is** "shift-left security": every rung runs in seconds, locally and in CI, before
anything reaches AWS. Trivy absorbed the older **tfsec** project — you'll still see tfsec in
older pipelines and tutorials; the checks live on inside Trivy.

### Working with findings (the skill scanners don't teach)

Scanners are noisy by design. The professional loop is:

1. **Understand** the finding (each has an ID + docs page — read it).
2. **Fix** if it's real (most encryption/public-access ones are one argument).
3. **Suppress with justification** if it's intentional — inline, auditable:

```hcl
#trivy:ignore:AVD-AWS-0107 -- public HTTP is intentional: this SG fronts a public ALB
resource "aws_vpc_security_group_ingress_rule" "http" { ... }
```

```hcl
# Checkov flavor:
resource "aws_s3_bucket" "logs" {
  # checkov:skip=CKV_AWS_144:Cross-region replication not required for lab logs
  bucket = "..."
}
```

Blanket-disabling rules in config files = audit smell. Inline + reason = engineering.

### Testing modules

Terraform ≥1.6 ships a native framework — `.tftest.hcl` files that apply a module (optionally
against real infra or just `plan`) and assert on results. **Terratest** (Go) is the older,
heavier, still-common alternative for full integration suites. Start native; mention both in
interviews.

## 🔬 Lab — Gate your own code

**1. Install:**

```bash
brew install tflint trivy checkov pre-commit
```

**2. Scan your Module 2 bucket project — it has findings on purpose:**

```bash
cd ~/tf-s3
terraform fmt -check -recursive
terraform validate
tflint --init && tflint
trivy config .          # expect: no encryption, no public access block, no logging…
checkov -d .            # same findings, different engine — compare the reports
```

**3. Fix the real ones:**

```hcl
resource "aws_s3_bucket_server_side_encryption_configuration" "demo" {
  bucket = aws_s3_bucket.demo.id
  rule {
    apply_server_side_encryption_by_default { sse_algorithm = "aws:kms" }
  }
}

resource "aws_s3_bucket_public_access_block" "demo" {
  bucket                  = aws_s3_bucket.demo.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Re-scan. Suppress one acceptable finding inline with a justification (e.g., access logging on a
throwaway lab bucket). Watch the count drop to zero-or-justified.

**4. Native test for your VPC module** — `modules/vpc/tests/vpc.tftest.hcl`:

```hcl
run "creates_expected_subnets" {
  command = plan        # plan-only: fast, free, no AWS resources created

  variables {
    name     = "test"
    cidr     = "10.99.0.0/16"
    az_count = 2
  }

  assert {
    condition     = length(aws_subnet.public) == 2
    error_message = "Expected 2 public subnets"
  }

  assert {
    condition     = aws_vpc.this.cidr_block == "10.99.0.0/16"
    error_message = "VPC CIDR not applied"
  }
}

run "rejects_single_az" {
  command         = plan
  variables {
    name     = "test"
    cidr     = "10.99.0.0/16"
    az_count = 1
  }
  expect_failures = [var.az_count]   # the validation rule from Module 9 must fire
}
```

```bash
cd modules/vpc && terraform init && terraform test
```

**5. Make it automatic** — `.pre-commit-config.yaml` at repo root:

```yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.96.1
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
      - id: terraform_trivy
```

```bash
pre-commit install
git commit ...   # hooks now gate every commit
```

## 🌍 Real world

- This exact ladder is what runs in the PR pipelines of security-mature orgs; you'll wire the
  same tools into GitHub Actions in Module 16 — locally-green means CI-green.
- "How do you prevent insecure infra from shipping?" — the interview answer is this module plus
  Module 18 (policy) plus OIDC (Module 16). You now own a third of it.
- Checkov/Trivy reports map findings to CIS/SOC2/PCI controls — compliance teams consume scanner
  output directly, which makes you the person who automates compliance.

## ✅ Checkpoint

1. Order the ladder and state what each rung catches that the previous one can't.
2. Why is *inline-with-reason* the only acceptable suppression style?
3. What's the difference between `command = plan` and `command = apply` in a test, in cost and confidence?
4. What happened to tfsec?

## 📚 References & videos

- 📖 [Trivy misconfiguration scanning](https://trivy.dev/latest/docs/scanner/misconfiguration/) · [Checkov docs](https://www.checkov.io/1.Welcome/Quick%20Start.html) · [tflint](https://github.com/terraform-linters/tflint)
- 📖 [terraform test](https://developer.hashicorp.com/terraform/language/tests) · [Terratest](https://terratest.gruntwork.io/)
- 📖 [pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform)
- 🎬 [DevOps Directive course — testing chapter](https://www.youtube.com/watch?v=7xngnjfIlK4)

➡️ Next: [Module 16 — CI/CD with GitHub Actions](../16-cicd-github-actions/) — Phase 4 begins.
