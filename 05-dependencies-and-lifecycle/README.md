# Module 5 — Dependencies, Lifecycle, and Data Sources

## 🎯 Objectives

- Explain how Terraform builds its **dependency graph** and orders operations
- Use `depends_on` correctly (and know why you rarely need it)
- Control resource replacement with `lifecycle` rules
- Query existing infrastructure with **data sources**
- Know what provisioners are — and why modern practice avoids them

## 🧠 Concepts

### The dependency graph

Terraform doesn't run your file top-to-bottom. It builds a **directed acyclic graph (DAG)** from
references between resources, then creates independent resources **in parallel** and dependent
ones in order:

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "my-logs"
}

resource "aws_s3_bucket_policy" "logs" {
  bucket = aws_s3_bucket.logs.id   # ← implicit dependency: policy waits for bucket
  policy = data.aws_iam_policy_document.logs.json
}
```

**Implicit dependencies** (references like `aws_s3_bucket.logs.id`) cover ~95% of cases.
**Explicit `depends_on`** is for hidden, out-of-band ordering Terraform can't see:

```hcl
resource "aws_instance" "app" {
  # ...
  depends_on = [aws_iam_role_policy.app]  # app code needs the policy live at boot,
}                                          # but no attribute reference exists
```

Overusing `depends_on` slows applies (kills parallelism) and usually signals a design smell.

### Lifecycle rules — controlling replacement

```hcl
resource "aws_launch_template" "app" {
  # ...
  lifecycle {
    create_before_destroy = true    # build the new one before killing the old (zero-downtime)
  }
}

resource "aws_db_instance" "prod" {
  # ...
  lifecycle {
    prevent_destroy = true          # plan ERRORS if anything would destroy this. Seatbelt for prod data.
  }
}

resource "aws_autoscaling_group" "app" {
  # ...
  lifecycle {
    ignore_changes = [desired_capacity]  # autoscaler manages this; don't fight it
  }
}
```

These three flags map to three real problems: downtime during replacement, accidental
data-destruction, and **shared ownership** (Terraform manages the resource, another system
manages one attribute).

### Data sources — read, don't manage

`resource` = Terraform owns it. `data` = Terraform *reads* something that already exists:

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

data "aws_caller_identity" "current" {}   # your account ID
data "aws_availability_zones" "available" { state = "available" }

# usage: data.aws_ami.amazon_linux.id, data.aws_caller_identity.current.account_id
```

Data sources keep configs portable (no hardcoded AMI IDs or account numbers) and let Terraform
coexist with infrastructure it doesn't own — the normal situation in any real company.

### Provisioners — the escape hatch you should avoid

`provisioner "remote-exec"` / `"local-exec"` run scripts at create time. HashiCorp's own docs
call them a **last resort**: they're not idempotent, not tracked in state, and fail in ways
Terraform can't reconcile. Modern replacements:

- Boot-time config → `user_data` / cloud-init (Module 7)
- Pre-baked machine images → **Packer**
- Post-boot config management → Ansible
- Containers → bake a Docker image, deploy to ECS/EKS

Know provisioners exist (they appear in legacy code and interviews); don't build on them.

## 🔬 Lab — Graph, lifecycle, and data sources

```bash
mkdir ~/tf-lifecycle && cd ~/tf-lifecycle
```

`main.tf` (providers block as in Module 2):

```hcl
data "aws_caller_identity" "current" {}
data "aws_availability_zones" "available" { state = "available" }

resource "random_pet" "suffix" { length = 2 }

resource "aws_s3_bucket" "a" {
  bucket = "tf-graph-a-${random_pet.suffix.id}"
}

resource "aws_s3_bucket" "b" {
  bucket = "tf-graph-b-${random_pet.suffix.id}"
  lifecycle {
    prevent_destroy = true
  }
}

output "account_id" { value = data.aws_caller_identity.current.account_id }
output "azs"        { value = data.aws_availability_zones.available.names }
```

**1. See the graph:**

```bash
terraform init && terraform apply
terraform graph                    # DOT format; note random_pet feeding both buckets
# optional pretty picture: brew install graphviz && terraform graph | dot -Tpng > graph.png
```

**2. Trip the seatbelt:**

```bash
terraform destroy    # ERROR: bucket "b" has prevent_destroy
```

Read the error carefully — you'll meet it in production someday. Remove the `lifecycle` block,
then `terraform apply` (updates the seatbelt) and `terraform destroy` (now succeeds).

**3. Force replacement awareness:** add `force_destroy = true` then rename bucket `a`'s
`bucket` argument — run `terraform plan` and find the `-/+ destroy and then create replacement`
marker and the `# forces replacement` annotation on the changed attribute. This annotation is
how you audit *why* something is being replaced.

## 🌍 Real world

- `create_before_destroy` + launch templates is the standard zero-downtime pattern for
  rolling out new AMIs behind a load balancer (you'll build it in Module 13).
- `prevent_destroy` on databases/state buckets is a common org-wide policy — and Module 18 shows
  enforcing it automatically with OPA.
- `ignore_changes` shows up wherever autoscalers, cost tools, or Kubernetes operators mutate
  attributes Terraform also declares — knowing it prevents perpetual-diff bugs.

## ✅ Checkpoint

1. How does Terraform usually know resource order *without* `depends_on`?
2. Your plan shows `-/+` on an RDS instance. Which two lifecycle/argument tools could you
   reach for, and what are their trade-offs?
3. When is `ignore_changes` correct, and when is it hiding a real problem?
4. Why are provisioners considered an anti-pattern for boot configuration?

## 📚 References & videos

- 📖 [Resource graph internals](https://developer.hashicorp.com/terraform/internals/graph)
- 📖 [lifecycle meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- 📖 [Data sources](https://developer.hashicorp.com/terraform/language/data-sources)
- 📖 [Provisioners are a last resort](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax)
- 🎬 [DevOps Directive course — resources & data sources](https://www.youtube.com/watch?v=7xngnjfIlK4)

➡️ Next: [Module 6 — AWS Networking: VPC](../06-aws-networking-vpc/) — Phase 2 begins: real infrastructure.
