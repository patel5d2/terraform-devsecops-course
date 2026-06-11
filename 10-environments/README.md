# Module 10 — Environments: dev / staging / prod Without Tears

## 🎯 Objectives

- Compare the two main environment strategies: **workspaces** vs **directory-per-environment**
- Implement directory-per-env with shared modules and per-env `tfvars`
- Understand environment **parity** vs deliberate differences (size, count, cost)
- Know how environment isolation extends to AWS *accounts* in mature orgs

## 🧠 Concepts

### The problem

You need the "same" infrastructure several times: dev (cheap, breakable), staging
(prod-shaped, for final testing), prod (full-size, guarded). Differences should be *data*
(instance sizes, counts, CIDRs) — never copy-pasted, slightly-diverged code. Divergence is how
"works in staging, breaks in prod" happens.

### Option A — Terraform workspaces

```bash
terraform workspace new dev
terraform workspace new prod
terraform workspace select dev
terraform apply
```

One directory, one backend, multiple state files (`env:/dev/...`, `env:/prod/...`). Code can
branch on `terraform.workspace`.

**Limits (why teams outgrow them):** same backend = no storage isolation between prod and dev
state; same code version applies everywhere; it's invisible which workspace you're in
(`terraform apply` to prod by accident is a classic incident); hard to give prod stricter IAM.
Fine for small/solo stacks and for spinning up ephemeral copies — risky as the org's prod strategy.

### Option B — directory per environment (recommended default)

```
envs/
├── dev/      main.tf  backend → key=dev/...   dev.tfvars-ish values
├── staging/  main.tf  backend → key=staging/...
└── prod/     main.tf  backend → key=prod/...
modules/      ← ALL real logic lives here, shared
```

Each env: its own state, its own backend key (even its own bucket/account), explicit `cd envs/prod`
before you can touch prod, and envs can pin **different module versions** — staging tests
`vpc v1.3.0` while prod stays on `v1.2.0`. The env directories stay tiny (a `module` call + values),
so "duplication" is ~20 trivial lines, not real logic.

**Rule of thumb:** logic in modules, *data* in env directories.

### Account-level isolation (where real orgs land)

Mature AWS setups give each environment its **own AWS account** (AWS Organizations): blast-radius
containment, clean IAM boundaries, per-env billing. Terraform handles it with one provider config
per env (different `profile`/role to assume). You don't need multiple accounts for this course —
but expect this at work, and the directory pattern maps to it perfectly.

## 🔬 Lab — Three environments from one module

Extend your Module 9 layout:

```
envs/dev      → cidr 10.10.0.0/16, az_count 2, enable_nat false
envs/staging  → cidr 10.20.0.0/16, az_count 2, enable_nat false
envs/prod     → cidr 10.30.0.0/16, az_count 2, enable_nat false (true in real life)
```

Each `envs/<env>/main.tf`:

```hcl
locals { env = basename(path.cwd) }   # "dev", "staging", "prod" — from the folder name

module "vpc" {
  source     = "../../modules/vpc"
  name       = local.env
  cidr       = var.cidr
  enable_nat = var.enable_nat
  tags = {
    Environment = local.env
    ManagedBy   = "terraform"
  }
}
```

with a small `variables.tf` + `terraform.tfvars` carrying the per-env values, and a backend block
whose `key` is `course/${env}/network/terraform.tfstate` (backend blocks can't use variables —
write the literal key per env; Module 19's Terragrunt removes this last duplication).

```bash
for e in dev staging prod; do (cd envs/$e && terraform init && terraform apply -auto-approve); done
aws ec2 describe-vpcs --query 'Vpcs[].Tags[?Key==`Environment`].Value' --output text
```

Three isolated networks, one codebase.

**Try workspaces too (so you can discuss them honestly):**

```bash
mkdir ~/tf-ws-demo && cd ~/tf-ws-demo
# tiny config: an aws_s3_bucket named "ws-demo-${terraform.workspace}-..."
terraform workspace new dev && terraform apply
terraform workspace new prod && terraform apply
terraform workspace list      # the * marks your current one — note how easy it is to forget
```

Destroy everything in both labs when done.

## 🌍 Real world

- "How do you structure dev/stage/prod?" is a guaranteed interview question. The strong answer:
  directory-per-env with shared versioned modules; workspaces only for ephemeral/preview copies;
  account-per-env at scale.
- Ephemeral **preview environments** (one per pull request, destroyed on merge) are a modern CI
  pattern where workspaces *do* shine — you'll have the tools for this after Module 16.
- Cost engineering lives here: dev runs small/off-hours; prod runs multi-AZ + NAT. The
  `enable_nat` flag you built is exactly how teams encode that.

## ✅ Checkpoint

1. Why is per-env *code duplication* dangerous but per-env *value files* fine?
2. Give two concrete failure modes of workspaces as a prod strategy.
3. How does directory-per-env let you roll a module change out gradually?
4. Why do orgs isolate environments at the AWS *account* level?

## 📚 References & videos

- 📖 [Workspaces docs](https://developer.hashicorp.com/terraform/language/state/workspaces) — including when *not* to use them
- 📖 [Gruntwork: file layout for environments](https://blog.gruntwork.io/how-to-create-reusable-infrastructure-with-terraform-modules-25526d65f73d)
- 📖 [AWS Organizations / multi-account strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- 🎬 [DevOps Directive course — environments + workspaces](https://www.youtube.com/watch?v=7xngnjfIlK4)

➡️ Next: [Module 11 — Advanced HCL](../11-advanced-hcl/) — Phase 3 begins.
