# Module 2 — The Core Workflow: HCL, Providers, and Your First AWS Resource

## 🎯 Objectives

- Read and write basic HCL (HashiCorp Configuration Language)
- Explain what providers are and how version pinning protects you
- Run and *explain* `init → plan → apply → destroy`
- Deploy and destroy your first real AWS resource (an S3 bucket)

## 🧠 Concepts

### HCL anatomy

Terraform files end in `.tf`. Everything is a **block** with **arguments**:

```hcl
resource "aws_s3_bucket" "demo" {
  bucket = "my-unique-bucket-name"

  tags = {
    Environment = "learning"
  }
}
#  └──────┬─────┘ └─┬─┘
#   resource TYPE   local NAME (your label, used only inside Terraform)
```

- The **type** (`aws_s3_bucket`) tells Terraform what to create; it's defined by a provider.
- The **name** (`demo`) is how *you* refer to it elsewhere: `aws_s3_bucket.demo.id`.
- Terraform reads **all `.tf` files in the directory** and merges them — file names are for
  humans. Convention: `main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`.

### Providers: Terraform's plugins

Terraform core knows nothing about AWS. **Providers** are plugins that translate HCL into API
calls — there are ~4,000 of them ([registry.terraform.io](https://registry.terraform.io)): AWS,
Azure, GitHub, Kubernetes, Datadog, Cloudflare, even Domino's Pizza. This is Terraform's
superpower: one language and workflow for *everything*, which is why it's the default glue tool
in DevSecOps.

```hcl
terraform {
  required_version = ">= 1.9"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"   # any 5.x, never 6.x — protects you from breaking changes
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

`terraform init` downloads providers and writes `.terraform.lock.hcl` — a lockfile recording
exact versions + checksums. **Commit the lockfile**; it guarantees teammates and CI resolve the
same provider builds (this is also a supply-chain security control).

### The workflow

| Command | What it really does |
|---|---|
| `terraform init` | Downloads providers/modules, sets up the backend. Safe to re-run anytime. |
| `terraform plan` | Compares: your code ↔ state file ↔ real cloud. Prints a diff. **Changes nothing.** |
| `terraform apply` | Computes a plan, asks for approval, executes it. |
| `terraform destroy` | Plans and executes deletion of everything Terraform manages here. |

Reading a plan is the core daily skill of a Terraform user:

```
+ create    ~ update in-place    -/+ destroy and then create (replacement!)    - destroy
```

**Always read for `-/+` before approving** — replacement means the old resource is deleted.
A "small" change like renaming an RDS instance can mean *your database gets destroyed*. The plan
tells you; you just have to read it.

## 🔬 Lab — Deploy an S3 bucket (Free Tier)

```bash
mkdir ~/tf-s3 && cd ~/tf-s3
```

`providers.tf`:

```hcl
terraform {
  required_version = ">= 1.9"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

`main.tf` (bucket names are globally unique — `random_pet` keeps yours collision-free):

```hcl
resource "random_pet" "suffix" {
  length = 2
}

resource "aws_s3_bucket" "demo" {
  bucket = "tf-course-${random_pet.suffix.id}"

  tags = {
    Project   = "terraform-course"
    ManagedBy = "terraform"
  }
}

resource "aws_s3_bucket_versioning" "demo" {
  bucket = aws_s3_bucket.demo.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

Run it:

```bash
terraform init
terraform fmt        # auto-formats your code — make this a habit
terraform validate   # catches syntax/type errors before touching the cloud
terraform plan       # expect: 3 to add
terraform apply

aws s3 ls | grep tf-course   # verify it's real
```

Now experience the **diff workflow** — change the versioning `status` to `"Suspended"`, then:

```bash
terraform plan   # note: ~ update in-place, only the changed attribute
terraform apply
terraform destroy   # always clean up
```

**Explore:** open `terraform.tfstate` in your editor (don't edit it!). Find your bucket's
attributes. Module 3 is entirely about this file.

## 🌍 Real world

- S3 buckets via Terraform is one of the most common real tasks: app asset buckets, log archives,
  data-lake layers — and (Module 8) the backend that stores Terraform's own state.
- The `plan` output is the artifact teams review in pull requests; in Module 16 you'll build a
  pipeline that posts the plan as a PR comment automatically.
- Misconfigured S3 buckets caused many famous breaches (Capital One 2019 among them). In Module
  15 a scanner will flag this lab's bucket for missing encryption/public-access blocks — on purpose.

## ✅ Checkpoint

1. What three things does `terraform plan` compare?
2. What does `~> 5.0` allow and forbid? Why pin at all?
3. Why is `-/+` in a plan the symbol you respect most?
4. Why should `.terraform.lock.hcl` be committed to git?

## 📚 References & videos

- 📖 [HCL syntax](https://developer.hashicorp.com/terraform/language/syntax/configuration)
- 📖 [AWS provider docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) — bookmark this; you'll live here
- 📖 [Tutorial: AWS get started](https://developer.hashicorp.com/terraform/tutorials/aws-get-started)
- 🎬 [freeCodeCamp Terraform course — "Basic Usage" chapters](https://www.youtube.com/watch?v=SLB_c_ayRMo)
- 🎬 [DevOps Directive course — HCL + workflow sections](https://www.youtube.com/watch?v=7xngnjfIlK4)

➡️ Next: [Module 3 — State](../03-state/)
