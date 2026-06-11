# Module 9 — Reusable Modules: Don't Repeat Your Infrastructure

## 🎯 Objectives

- Explain what a Terraform module is (you've been writing one all along)
- Refactor your VPC code into a clean, reusable module with an input/output contract
- Consume modules from the public **Terraform Registry** safely (version pinning, source review)
- Know what makes a *good* module vs. a leaky one

## 🧠 Concepts

### Every directory is a module

A module is just a directory of `.tf` files. The one you run `apply` in is the **root module**;
anything you pull in with a `module` block is a **child module**:

```hcl
module "vpc" {
  source = "./modules/vpc"        # local path

  name            = "prod"
  cidr            = "10.0.0.0/16"
  az_count        = 2
  enable_nat      = true
}

# consume its outputs:
# module.vpc.private_subnet_ids
```

Variables are the module's **arguments**; outputs are its **return values**. Everything else is
encapsulated — callers can't reach inside. That contract is what makes modules composable.

### Module sources

```hcl
source = "./modules/vpc"                                  # local path
source = "terraform-aws-modules/vpc/aws"                  # public registry
source = "git::https://github.com/org/modules.git//vpc?ref=v1.2.0"  # git (pin a tag!)
```

**Always pin registry/git modules to a version.** An unpinned module is a supply-chain risk: the
author pushes a change, your next `init` pulls it, your next `apply` runs someone else's new
code against your production account.

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  # ...
}
```

### What makes a good module

- **One responsibility** — "a VPC", "a service", not "all our infrastructure"
- **Small required surface** — few required variables, sensible defaults for the rest
- **Rich outputs** — expose IDs/ARNs callers will need; you can't know which
- **No hidden context** — no provider blocks inside reusable modules; no hardcoded
  regions/accounts; secure defaults (encryption on) so the easy path is the safe path
- **Versioned & documented** — README with usage example; git tags for releases

### Standard module layout

```
modules/vpc/
├── main.tf          # resources
├── variables.tf     # inputs (the API)
├── outputs.tf       # return values
├── versions.tf      # required_providers constraints (no provider config!)
└── README.md        # what it builds, usage example
```

## 🔬 Lab — Modularize your VPC

**1. Restructure** your Module 6 work into:

```
~/tf-course/
├── modules/
│   └── vpc/
│       ├── main.tf  variables.tf  outputs.tf  versions.tf
└── envs/
    └── dev/
        ├── main.tf  providers.tf   (backend "s3" with key = "course/dev/network")
```

`modules/vpc/variables.tf`:

```hcl
variable "name"     { type = string }
variable "cidr"     { type = string }
variable "az_count" {
  type    = number
  default = 2
  validation {
    condition     = var.az_count >= 2
    error_message = "Production-shaped networks need at least 2 AZs."
  }
}
variable "enable_nat" {
  type    = bool
  default = false      # cost-safe default
}
variable "tags" {
  type    = map(string)
  default = {}
}
```

`modules/vpc/main.tf`: your Module 6 resources, with `count = var.az_count`,
`cidrsubnet(var.cidr, 8, ...)`, names like `"${var.name}-public-..."`, NAT resources wrapped in
`count = var.enable_nat ? 1 : 0`, and `tags = merge(var.tags, {...})`.

`modules/vpc/outputs.tf`:

```hcl
output "vpc_id"             { value = aws_vpc.this.id }
output "public_subnet_ids"  { value = aws_subnet.public[*].id }
output "private_subnet_ids" { value = aws_subnet.private[*].id }
```

`envs/dev/main.tf`:

```hcl
module "vpc" {
  source     = "../../modules/vpc"
  name       = "dev"
  cidr       = "10.10.0.0/16"
  enable_nat = false
  tags       = { Environment = "dev", ManagedBy = "terraform" }
}

output "vpc_id" { value = module.vpc.vpc_id }
```

```bash
cd envs/dev
terraform init && terraform plan   # read it: every resource is now module.vpc.xxx
terraform apply
```

**2. Feel the payoff:** create `envs/staging/` with a different `cidr` — a second full network
in ~6 lines.

**3. Compare with the pros:** read the inputs of
[`terraform-aws-modules/vpc/aws`](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest)
— you'll now recognize what every knob does. Swap your module for it in `envs/staging` as an
exercise if you like.

```bash
terraform destroy   # both envs
```

## 🌍 Real world

- This `modules/` + `envs/` shape is the most common real-world Terraform repo layout — you've
  just built the skeleton of a production infra repo.
- Platform teams publish blessed internal modules ("golden paths") with security baked in:
  app teams get compliant infra by default. That's DevSecOps working at scale.
- [terraform-aws-modules](https://github.com/terraform-aws-modules) (Anton Babenko) powers
  thousands of companies' AWS estates — knowing its VPC/ALB/RDS modules is practical job currency.
- Supply-chain attacks on IaC modules are a real, growing vector — version pinning plus reading
  the source of third-party modules is a security control, not paranoia.

## ✅ Checkpoint

1. What is a module's "contract" and why does encapsulation matter?
2. Why must reusable modules not contain `provider` blocks?
3. What exact risk does an unpinned module source create?
4. You need the same app stack in 3 regions. Sketch the layout.

## 📚 References & videos

- 📖 [Modules — language docs](https://developer.hashicorp.com/terraform/language/modules)
- 📖 [Module creation best practices](https://developer.hashicorp.com/terraform/language/modules/develop)
- 📖 [Terraform Registry](https://registry.terraform.io/browse/modules)
- 🎬 [DevOps Directive course — modules chapter](https://www.youtube.com/watch?v=7xngnjfIlK4)
- 🎬 [Anton Babenko's channel](https://www.youtube.com/@AntonBabenkoLive) — module patterns from the terraform-aws-modules author

➡️ Next: [Module 10 — Environments](../10-environments/)
