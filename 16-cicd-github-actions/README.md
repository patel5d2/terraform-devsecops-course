# Module 16 — CI/CD I: GitHub Actions + OIDC (No Stored Keys)

## 🎯 Objectives

- Explain the GitOps flow for infrastructure: **plan on PR → review → apply on merge**
- Authenticate GitHub Actions to AWS with **OIDC** — zero long-lived credentials
- Build the full workflow: fmt/validate/lint/scan → plan → PR comment → gated apply
- Use GitHub **Environments** for approval gates on production

## 🧠 Concepts

### The workflow that runs the industry

```
feature branch ──PR──►  CI: fmt ✓ validate ✓ tflint ✓ trivy ✓ terraform plan
                         └─ plan posted as PR comment
human reviews the PLAN (not just the code) ──merge──►
                         CI: terraform apply (main branch only, env-gated)
```

Nobody runs `apply` from a laptop against prod. The pipeline is the only path — which means the
pipeline's identity, permissions, and gates *are* your production security posture.

### OIDC — the single biggest security upgrade in this course

The old way: create an IAM user, generate an access key, paste it into GitHub secrets. That key
is long-lived, powerful, and a breach of GitHub (or a malicious workflow) exposes it.

The OIDC way: AWS is configured to **trust GitHub's identity provider**. Each workflow run
requests a short-lived token that proves *"I am a workflow on repo X, branch Y"*; AWS exchanges
it for temporary credentials via `sts:AssumeRoleWithWebIdentity`. Properties:

- **No stored secrets at all** — nothing to leak or rotate
- Trust is scoped to **your repo and branch** in the role's trust policy
- Every credential expires in minutes and is logged in CloudTrail

```hcl
# One-time setup, done IN TERRAFORM (of course):
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

data "aws_iam_policy_document" "github_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:YOUR_GH_USER/YOUR_REPO:*"]   # ← the security boundary. Never "repo:*"
    }
  }
}

resource "aws_iam_role" "github_actions" {
  name               = "github-actions-terraform"
  assume_role_policy = data.aws_iam_policy_document.github_trust.json
}
# + attach a permissions policy (your Module 12 stretch exercise!)
```

### Plan artifacts — apply exactly what was reviewed

`terraform plan -out=tfplan` then `terraform apply tfplan` guarantees the apply executes the
*reviewed* plan, not a fresh computation against a world that may have changed. In split
plan/apply jobs, pass `tfplan` as a workflow artifact.

## 🔬 Lab — Pipeline your VPC project

**1.** Push your course repo (envs/ + modules/ from Modules 9–10) to GitHub.

**2.** Apply the OIDC Terraform above (one-time bootstrap, like Module 8's bucket). For the
learning phase attach `PowerUserAccess` + a scoped IAM-write policy; tightening it is the
Module 12 stretch exercise made real.

**3.** `.github/workflows/terraform.yml`:

```yaml
name: terraform
on:
  pull_request:
    paths: ["envs/**", "modules/**"]
  push:
    branches: [main]
    paths: ["envs/**", "modules/**"]

permissions:
  id-token: write      # ← REQUIRED for OIDC
  contents: read
  pull-requests: write # for the plan comment

env:
  AWS_REGION: us-east-1
  TF_DIR: envs/dev

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: terraform fmt -check -recursive
      - run: terraform -chdir=$TF_DIR init -backend=false
      - run: terraform -chdir=$TF_DIR validate
      - name: Trivy IaC scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: config
          scan-ref: .
          exit-code: "1"          # findings FAIL the build — that's the gate

  plan:
    needs: checks
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::ACCOUNT_ID:role/github-actions-terraform
          aws-region: ${{ env.AWS_REGION }}
      - uses: hashicorp/setup-terraform@v3
      - run: terraform -chdir=$TF_DIR init
      - run: terraform -chdir=$TF_DIR plan -no-color -out=tfplan
      - name: Comment plan on PR
        if: github.event_name == 'pull_request'
        uses: borchero/terraform-plan-comment@v2
        with:
          token: ${{ github.token }}
          planfile: tfplan
          working-directory: ${{ env.TF_DIR }}
      - uses: actions/upload-artifact@v4
        with: { name: tfplan, path: ${{ env.TF_DIR }}/tfplan }

  apply:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    needs: plan
    runs-on: ubuntu-latest
    environment: production        # ← approval gate lives in repo settings
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::ACCOUNT_ID:role/github-actions-terraform
          aws-region: ${{ env.AWS_REGION }}
      - uses: hashicorp/setup-terraform@v3
      - run: terraform -chdir=$TF_DIR init
      - uses: actions/download-artifact@v4
        with: { name: tfplan, path: ${{ env.TF_DIR }} }
      - run: terraform -chdir=$TF_DIR apply tfplan
```

**4.** Repo settings → Environments → `production` → require your own review. Then:

```bash
git checkout -b add-tag
# change a tag value in envs/dev, commit, push, open a PR
```

Watch: checks run → plan appears as a PR comment → merge → apply waits for your approval →
approve → infrastructure changes. **You just experienced GitOps end-to-end.**

**5.** Break it on purpose: open a PR adding an SG rule with `cidr_ipv4 = "0.0.0.0/0"` on port 22.
Trivy fails the build — the insecure change *cannot* be merged. That red ✗ is DevSecOps.

## 🌍 Real world

- This workflow (or its Atlantis/HCP Terraform/Spacelift equivalent) is how effectively every
  cloud-native company ships infrastructure. You can now read and build it from scratch.
- OIDC-everywhere is an active migration at many orgs ("kill all IAM user keys") — being able to
  set it up is an immediately marketable skill.
- The same OIDC mechanism works for GitLab→AWS, GitHub→Azure, and GitLab→Azure. One concept,
  every pipeline.

## ✅ Checkpoint

1. Why is plan-on-PR + apply-on-merge safer than applying from laptops? (Three reasons.)
2. Walk through the OIDC handshake. Where exactly is the security boundary configured?
3. Why apply a saved plan artifact instead of re-planning in the apply job?
4. What stops a fork's PR from assuming your AWS role?

## 📚 References & videos

- 📖 [GitHub OIDC → AWS](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- 📖 [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials) · [hashicorp/setup-terraform](https://github.com/hashicorp/setup-terraform)
- 📖 [HashiCorp tutorial: Terraform + GitHub Actions](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions)
- 🎬 [GitHub Actions explainers — TechWorld with Nana](https://www.youtube.com/@TechWorldwithNana)

➡️ Next: [Module 17 — CI/CD with GitLab](../17-cicd-gitlab/)
