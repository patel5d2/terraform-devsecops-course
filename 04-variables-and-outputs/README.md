# Module 4 — Variables, Outputs, Locals, and Types

## 🎯 Objectives

- Parameterize configurations with input variables (types, defaults, validation, sensitivity)
- Expose results with outputs and consume them from the CLI
- Use locals to keep code DRY
- Know all the ways to set variables and their **precedence order**

## 🧠 Concepts

### Input variables — the module's API

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging, or prod."
  }
}

variable "instance_count" {
  type    = number
  default = 1            # a default makes the variable optional
}

variable "db_password" {
  type      = string
  sensitive = true       # redacted from plan/apply output (NOT from state!)
}
```

Reference with `var.environment`. Types can be rich:

```hcl
variable "allowed_cidrs" { type = list(string) }
variable "common_tags"   { type = map(string) }

variable "server_config" {
  type = object({
    instance_type = string
    disk_gb       = number
    monitoring    = optional(bool, false)   # optional attr with default
  })
}
```

**Validation blocks are a DevSecOps tool**: encode guardrails ("CIDR must not be 0.0.0.0/0",
"environment must be a known value") so bad inputs die at plan time, not in production.

### Ways to set variables — precedence (later wins)

1. Defaults in the `variable` block
2. `TF_VAR_name` environment variables (`export TF_VAR_db_password=...` — how CI injects secrets)
3. `terraform.tfvars` / `*.auto.tfvars` (auto-loaded)
4. `-var-file=prod.tfvars` (explicit — the per-environment pattern, Module 10)
5. `-var="instance_count=3"` on the CLI

> `.tfvars` files often contain real values per environment — our `.gitignore` excludes them by
> default; commit only sanitized `example.tfvars`.

### Outputs — the return values

```hcl
output "bucket_name" {
  description = "Name of the demo bucket"
  value       = aws_s3_bucket.demo.bucket
}

output "db_connection" {
  value     = "postgres://${aws_db_instance.main.endpoint}/app"
  sensitive = true
}
```

```bash
terraform output                  # all outputs
terraform output -raw bucket_name # script-friendly — pipe into other tools
terraform output -json            # machine-readable, used heavily in CI
```

Outputs matter for three reasons: humans (what did this deploy?), **module composition**
(Module 9 — parent reads child outputs), and **cross-stack wiring** (Module 8 —
`terraform_remote_state` reads another stack's outputs).

### Locals — named intermediate values

```hcl
locals {
  name_prefix = "${var.project}-${var.environment}"

  common_tags = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

# usage: local.name_prefix, local.common_tags
```

Rule of thumb: **variables** are what callers set; **locals** are what you compute.

## 🔬 Lab — Parameterize the S3 stack

Build on the Module 2 project. Add `variables.tf`:

```hcl
variable "project" {
  description = "Project slug used in resource names"
  type        = string
  default     = "tf-course"
}

variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging, or prod."
  }
}

variable "enable_versioning" {
  type    = bool
  default = true
}
```

`locals.tf`:

```hcl
locals {
  name_prefix = "${var.project}-${var.environment}"
  common_tags = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}
```

Update `main.tf` to use them:

```hcl
resource "aws_s3_bucket" "demo" {
  bucket = "${local.name_prefix}-${random_pet.suffix.id}"
  tags   = local.common_tags
}

resource "aws_s3_bucket_versioning" "demo" {
  bucket = aws_s3_bucket.demo.id
  versioning_configuration {
    status = var.enable_versioning ? "Enabled" : "Suspended"
  }
}
```

`outputs.tf`:

```hcl
output "bucket_name" { value = aws_s3_bucket.demo.bucket }
output "bucket_arn"  { value = aws_s3_bucket.demo.arn }
```

Exercise every input method:

```bash
terraform plan                               # prompts for environment (no default)
terraform plan -var="environment=dev"        # CLI flag
echo 'environment = "dev"' > terraform.tfvars
terraform apply                              # auto-loaded tfvars
export TF_VAR_environment=staging
terraform plan                               # which wins — env var or tfvars? (check!)
terraform plan -var="environment=qa"         # watch your validation block reject it
terraform output -raw bucket_name
terraform destroy
```

## 🌍 Real world

- Every serious Terraform codebase is one parameterized configuration deployed many times with
  different `tfvars` — the foundation of dev/stage/prod (Module 10).
- CI systems inject secrets exclusively via `TF_VAR_*` environment variables so they never touch
  disk or git (Modules 16–17).
- Validation blocks act as the first security gate: teams ban `0.0.0.0/0` ingress or oversized
  instance types right in the variable definition.

## ✅ Checkpoint

1. A variable is set in `terraform.tfvars` *and* as `TF_VAR_` — which wins?
2. What does `sensitive = true` protect, and what does it *not* protect?
3. When do you choose a `local` over a `variable`?
4. Write a validation that rejects CIDR blocks broader than /16. (Hint: `cidrnetmask`/`split`.)

## 📚 References & videos

- 📖 [Input variables](https://developer.hashicorp.com/terraform/language/values/variables)
- 📖 [Outputs](https://developer.hashicorp.com/terraform/language/values/outputs) · [Locals](https://developer.hashicorp.com/terraform/language/values/locals)
- 📖 [Custom validation rules](https://developer.hashicorp.com/terraform/language/expressions/custom-conditions)
- 🎬 [freeCodeCamp course — variables chapters](https://www.youtube.com/watch?v=SLB_c_ayRMo)

➡️ Next: [Module 5 — Dependencies & Lifecycle](../05-dependencies-and-lifecycle/)
