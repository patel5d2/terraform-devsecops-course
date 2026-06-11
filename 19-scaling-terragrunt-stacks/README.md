# Module 19 — Scaling Terraform: Terragrunt, State Surgery, and Repo Architecture

## 🎯 Objectives

- Perform **state surgery** safely: `import`, `moved`, `removed`, `state mv`
- Adopt existing (ClickOps) infrastructure into Terraform
- Understand what **Terragrunt** solves and run a minimal example
- Reason about repo architecture: mono vs multi-repo, stack splitting
- Survey the managed platforms: HCP Terraform, Spacelift, Atlantis, env0

## 🧠 Concepts

### State surgery — the senior-engineer toolkit

Real codebases get refactored; real companies have unmanaged ClickOps resources. The tools:

```hcl
# Adopt an existing resource (declarative import — plannable, reviewable, CI-friendly):
import {
  to = aws_s3_bucket.legacy
  id = "some-clickops-bucket"
}

# Refactor without destroying (rename/move — Module 11 used this):
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.this
}

# Stop managing without destroying (declarative `state rm`):
removed {
  from = aws_s3_bucket.archived
  lifecycle { destroy = false }
}
```

All three are *code*, so they go through PR review and CI like any change — that's why they
beat their imperative ancestors (`terraform import` CLI, `state mv`, `state rm`), which you
still need for one-offs and older Terraform versions.

**The adoption workflow** (memorize — it's a common task and interview scenario):
write a matching `resource` block → add `import` block → `terraform plan` shows
*1 to import* (+ any attribute diffs — reconcile until clean) → `apply` → resource is managed.

### Terragrunt — killing the last duplication

In Module 10, every env directory repeated a backend block and provider config (backends can't
use variables). At 3 envs that's tolerable; at 10 envs × 8 stacks × 3 regions it's a bug farm.
[Terragrunt](https://terragrunt.gruntwork.io/) is a thin wrapper that generates that boilerplate
from a single root file:

```hcl
# terragrunt.hcl (root — written ONCE)
remote_state {
  backend = "s3"
  generate = { path = "backend.tf", if_exists = "overwrite" }
  config = {
    bucket       = "tfstate-${get_aws_account_id()}"
    key          = "${path_relative_to_include()}/terraform.tfstate"   # ← key derived from folder path
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

```hcl
# envs/dev/vpc/terragrunt.hcl (per stack — tiny)
include "root" { path = find_in_parent_folders() }

terraform { source = "../../../modules/vpc" }

inputs = {
  name = "dev"
  cidr = "10.10.0.0/16"
}
```

`terragrunt run-all plan` walks every stack in dependency order. Trade-off: another tool, another
layer of indirection — teams adopt it when the boilerplate pain is real, not before.

### Repo & stack architecture at scale

- **Split state by blast radius and change rate**: network (changes rarely, hurts most) ≠
  app (changes daily). You did this naturally in Module 8.
- **Modules repo(s) versioned by git tags**; env repos/dirs pin versions — staging upgrades
  first (Module 10's insight, formalized).
- **Mono-repo** (everything together: easy refactors, one CI config) vs **multi-repo**
  (modules separate: clean versioning, access control). Most orgs: mono-repo for envs +
  separate repo(s) for shared modules.

### The managed platforms (so none of them surprises you)

| | What it is |
|---|---|
| **HCP Terraform** (ex-TF Cloud) | HashiCorp's SaaS: remote runs, state, Sentinel policy, UI. Free tier ≤500 resources |
| **Atlantis** | Self-hosted PR automation bot (plan/apply via PR comments) — open source |
| **Spacelift / env0 / Scalr** | Commercial platforms: policies, drift detection, RBAC, run management |
| **Your Modules 16–18 pipeline** | The DIY version of all of the above — now you know what they're selling |

## 🔬 Lab — Surgery hour

**1. Adopt a ClickOps resource:**

```bash
aws s3 mb s3://clickops-orphan-$RANDOM   # note the name — "someone" made this in the console
```

In a fresh config, write the matching `resource "aws_s3_bucket"` + `import` block → plan
(read the import line!) → apply → `terraform state list` shows it managed → now `terraform destroy`
cleans up what ClickOps left behind. *Adoption complete, orphan retired.*

**2. Refactor with `moved`:** take your `envs/dev` VPC call and rename the module label
(`module "vpc"` → `module "network"`). Plan — Terraform wants to destroy & recreate everything.
Add the `moved` block, plan again — pure rename, zero changes. Delete the `moved` block after
apply (they're one-shot migration code).

**3. Minimal Terragrunt:**

```bash
brew install terragrunt
```

Recreate your dev/staging envs as `terragrunt.hcl` files per the snippets above, then:

```bash
cd envs && terragrunt run-all plan    # both stacks, correct order, zero backend boilerplate
terragrunt run-all destroy
```

**4. Architecture design exercise (paper, 20 min):** A company has 3 AWS accounts
(dev/stage/prod), 4 teams, ~40 services, a platform team of 5. Design: repo layout, state-file
boundaries, module versioning flow, who can apply where, and where policies run. Write it down —
then defend each choice using a module number from this course. This document *is* a
staff-engineer interview answer.

## 🌍 Real world

- Importing legacy infrastructure is most teams' actual on-ramp to Terraform — greenfield is the
  exception. The adopt-workflow is week-one work at many jobs.
- Terragrunt runs a large share of serious AWS estates (it's from Gruntwork, the *Terraform: Up &
  Running* people). Recognizing `terragrunt.hcl` in a repo immediately tells you the architecture.
- "How would you structure Terraform for N teams / M accounts?" is *the* platform-engineering
  system-design question. Exercise 4 is your prepared answer.

## ✅ Checkpoint

1. `import` block vs `terraform import` CLI — why does declarative win in a team?
2. During adoption, plan shows attribute diffs after the import line. What do they mean and
   what are your two options?
3. What does Terragrunt generate that plain Terraform can't parameterize, and why?
4. When is `removed { destroy = false }` the right call?

## 📚 References & videos

- 📖 [import blocks](https://developer.hashicorp.com/terraform/language/import) · [moved](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) · [removed](https://developer.hashicorp.com/terraform/language/resources/syntax#removing-resources)
- 📖 [Terragrunt quick start](https://terragrunt.gruntwork.io/docs/getting-started/quick-start/)
- 📖 [HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs) · [Atlantis](https://www.runatlantis.io/)
- 🎬 [DevOps Directive course — Terragrunt + workflow tooling chapters](https://www.youtube.com/watch?v=7xngnjfIlK4)

➡️ Next: [Module 20 — Capstone](../20-capstone-devsecops-platform/) — put all 19 modules together.
