# Module 8 — Remote State & Backends: Working Like a Team

## 🎯 Objectives

- Explain why local state breaks the moment a second person (or a CI runner) appears
- Configure an **S3 backend** with encryption, versioning, and locking
- Migrate existing local state into the backend safely
- Share data between stacks with `terraform_remote_state`
- Treat the state bucket as the security-critical asset it is

## 🧠 Concepts

### Why local state doesn't scale

With `terraform.tfstate` on your laptop: teammates can't see it, CI can't use it, your laptop is
a single point of failure, and two people applying at once corrupt the world. The fix is a
**backend** — a shared, remote home for state.

### The S3 backend (AWS standard)

```hcl
terraform {
  backend "s3" {
    bucket       = "yourname-tf-state-123456789012"   # must already exist
    key          = "course/network/terraform.tfstate" # path: one key per stack
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true        # S3-native locking (Terraform ≥1.10; replaces the old DynamoDB table)
  }
}
```

- **Locking**: while an apply runs, a lock object prevents concurrent applies. (Older codebases
  use a DynamoDB table for this — you'll still see `dynamodb_table = ...` everywhere; know both.)
- **Versioning** on the bucket = time machine for state. Corrupted state? Restore yesterday's.
- **Chicken-and-egg**: something must create the state bucket itself. Standard answer: a tiny
  one-time "bootstrap" stack (or manual creation) whose own state stays local. Every company
  has this wart; now you know why.

### One state per stack — the blast-radius principle

Don't put your whole company in one state file. Split by domain and lifecycle:
`network/`, `database/`, `app/` — each with its own backend `key`. Small states mean faster
plans, fewer lock conflicts, and a mistake in one stack can't destroy another. This idea grows
into full repo architecture in Module 19.

### Reading another stack's outputs

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "yourname-tf-state-123456789012"
    key    = "course/network/terraform.tfstate"
    region = "us-east-1"
  }
}

# usage: data.terraform_remote_state.network.outputs.private_subnet_ids
```

This is how the `app` stack finds the `network` stack's subnets without hardcoding IDs.

### State security checklist (DevSecOps lens)

- ✅ Bucket: encryption on, versioning on, **public access block on**
- ✅ IAM: only the Terraform role/CI can read state (state contains secrets — Module 3)
- ✅ Enable bucket access logging in regulated environments — reads of state are security events

## 🔬 Lab — Bootstrap a backend and migrate to it

**1. Bootstrap stack** (`~/tf-backend-bootstrap/main.tf`) — its own state stays local, forever:

```hcl
data "aws_caller_identity" "current" {}

resource "aws_s3_bucket" "tf_state" {
  bucket = "tfstate-${data.aws_caller_identity.current.account_id}"
  lifecycle { prevent_destroy = true }
}

resource "aws_s3_bucket_versioning" "tf_state" {
  bucket = aws_s3_bucket.tf_state.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "tf_state" {
  bucket = aws_s3_bucket.tf_state.id
  rule {
    apply_server_side_encryption_by_default { sse_algorithm = "aws:kms" }
  }
}

resource "aws_s3_bucket_public_access_block" "tf_state" {
  bucket                  = aws_s3_bucket.tf_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

output "state_bucket" { value = aws_s3_bucket.tf_state.bucket }
```

```bash
terraform init && terraform apply
```

**2. Migrate your VPC project** — add to `~/tf-vpc/providers.tf`:

```hcl
terraform {
  backend "s3" {
    bucket       = "tfstate-<YOUR_ACCOUNT_ID>"
    key          = "course/network/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

```bash
cd ~/tf-vpc
terraform init -migrate-state   # Terraform offers to copy local → S3. Say yes.
terraform plan                  # "No changes" = migration succeeded
aws s3 ls s3://tfstate-<ACCOUNT_ID>/course/network/   # see it live
rm terraform.tfstate terraform.tfstate.backup          # local copies now obsolete
```

**3. See locking work:** run `terraform apply` in one terminal, and while it waits for
confirmation, run `terraform plan` in a second terminal → **lock acquisition error**. That error
is the feature.

**4. Cross-stack read:** make a new folder `~/tf-app-demo` with a `terraform_remote_state` data
source (snippet above) and an `output` echoing `...outputs.vpc_id`. `apply` and confirm it reads
the network stack's values.

## 🌍 Real world

- S3 + locking is *the* AWS-shop standard; interviews routinely ask "how do you manage state in a
  team?" — this module is the answer, including the bootstrap chicken-and-egg.
- CI/CD (Modules 16–17) is impossible without remote state: every pipeline runner must see the
  same state.
- Alternatives you'll encounter: HCP Terraform / Spacelift (managed backends + UI, Module 19),
  GitLab's built-in HTTP state backend (Module 17), `azurerm` backend on Azure (Module 14).

## ✅ Checkpoint

1. Name three concrete failures of laptop-local state in a team.
2. What does locking protect against, and what does *versioning* protect against?
3. Why does the bootstrap stack keep local state? What's the alternative?
4. Why is one-giant-state-file an availability *and* security problem?

## 📚 References & videos

- 📖 [S3 backend docs](https://developer.hashicorp.com/terraform/language/backend/s3) (note `use_lockfile`)
- 📖 [terraform_remote_state](https://developer.hashicorp.com/terraform/language/state/remote-state-data)
- 📖 [Gruntwork: How to manage Terraform state](https://blog.gruntwork.io/how-to-manage-terraform-state-28f5697e68fa)
- 🎬 [DevOps Directive course — remote backend chapter](https://www.youtube.com/watch?v=7xngnjfIlK4)

➡️ Next: [Module 9 — Reusable Modules](../09-reusable-modules/)
