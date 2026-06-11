# Module 3 — State: How Terraform Thinks

## 🎯 Objectives

- Explain what the state file is, what's in it, and why Terraform can't work without it
- Diagnose **drift** (real world ≠ state) and understand how `plan`/`apply` reconcile it
- Use `terraform state list / show`, `terraform refresh`, and read plans with confidence
- Know why state is a **security-sensitive artifact** (it can contain secrets!)

## 🧠 Concepts

### Why state exists

When you `apply`, Terraform records what it created in `terraform.tfstate` (JSON): every
resource, its real-world ID (`i-0abc123...`), and all attributes. State is Terraform's memory.
Without it, Terraform couldn't know that `aws_s3_bucket.demo` in your code *is* the bucket
`tf-course-darling-mole` in AWS — it would either duplicate resources or be unable to update them.

State answers three questions:

1. **Mapping** — which real resource corresponds to which code block?
2. **Dependencies** — what order must things be destroyed in (even after you delete the code)?
3. **Performance** — cached attributes let large plans avoid thousands of API calls.

### The three-way comparison (the heart of Terraform)

```
        your .tf code          ← what you WANT
              │
terraform plan ── compares ──► state file       ← what Terraform REMEMBERS
              │
              └──── refreshes ─► real cloud APIs ← what actually EXISTS
```

- Code changed, state matches cloud → normal change.
- Cloud changed behind Terraform's back (someone clicked in the console) → **drift**. Plan shows
  Terraform putting it *back* the way the code says. This is a feature: code is the source of truth.
- Resource deleted manually → plan shows `+ create` to restore it.

### State commands you'll actually use

```bash
terraform state list                       # all resources Terraform manages here
terraform state show aws_s3_bucket.demo    # full recorded attributes of one resource
terraform plan -refresh-only               # "what drifted?" without proposing code changes
terraform state mv  <old-addr> <new-addr>  # rename in state (Module 19 covers `moved` blocks, the better way)
terraform state rm  <addr>                 # forget a resource WITHOUT destroying it
```

`state rm` is the classic escape hatch: "Terraform should stop managing this, but don't delete it."

### State is sensitive — treat it like a credential

State stores attributes **in plaintext** — including ones marked sensitive: initial database
passwords, private keys a provider generated, tokens. Consequences:

- **Never commit `terraform.tfstate` to git** (our `.gitignore` already blocks it)
- In teams, state lives in a locked, encrypted, access-controlled backend (Module 8)
- Reading state = reading secrets, so backend access *is* a security boundary

This is a favorite DevSecOps interview question: *"Where do secrets leak in Terraform?"* —
answer: the state file, plan files, and CI logs.

## 🔬 Lab — Cause drift on purpose, then fix it

Reuse your Module 2 S3 config (or re-create it):

```bash
cd ~/tf-s3 && terraform apply
```

**1. Inspect state:**

```bash
terraform state list
terraform state show aws_s3_bucket.demo
python3 -m json.tool terraform.tfstate | less   # raw view — find "attributes"
```

**2. Create drift** — change the resource *outside* Terraform:

```bash
aws s3api put-bucket-tagging --bucket $(terraform output -raw bucket_name 2>/dev/null || terraform state show aws_s3_bucket.demo | grep -m1 'bucket ' | awk -F'"' '{print $2}') \
  --tagging 'TagSet=[{Key=Project,Value=CHANGED-IN-CONSOLE}]'
```

(Or simply edit the tag in the AWS web console — that's the realistic version.)

**3. Detect it:**

```bash
terraform plan -refresh-only   # shows what changed in the cloud
terraform plan                 # shows Terraform reverting the tag to match code
terraform apply                # code wins — drift corrected
```

**4. Experience why state matters** — simulate losing it:

```bash
cp terraform.tfstate /tmp/state-backup
rm terraform.tfstate
terraform plan    # Terraform wants to CREATE everything again — it has amnesia
mv /tmp/state-backup terraform.tfstate
terraform plan    # memory restored: no changes
terraform destroy
```

## 🌍 Real world

- Drift is constant in real orgs: an on-call engineer "quickly fixes" something in the console at
  3 AM. Mature teams run scheduled `plan -refresh-only` in CI to detect it (Module 18).
- "We lost our state file" is a genuine production incident class; it's why backends with
  versioning (S3) are mandatory practice — you'll set that up in Module 8.
- Security teams audit who can *read* state buckets precisely because of the plaintext-secrets issue.

## ✅ Checkpoint

1. What three sources does `plan` reconcile, and which one wins?
2. Someone edits a security group in the console. What does the next `terraform apply` do?
3. What's the difference between `terraform state rm` and `terraform destroy -target`?
4. Why is the state file a secret-management problem, not just an operational file?

## 📚 References & videos

- 📖 [State — purpose and internals](https://developer.hashicorp.com/terraform/language/state)
- 📖 [Sensitive data in state](https://developer.hashicorp.com/terraform/language/state/sensitive-data)
- 📖 [Manage resource drift — tutorial](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift)
- 🎬 [DevOps Directive course — state sections](https://www.youtube.com/watch?v=7xngnjfIlK4)
- 📖 [Gruntwork: How to manage Terraform state](https://blog.gruntwork.io/how-to-manage-terraform-state-28f5697e68fa) — classic article

➡️ Next: [Module 4 — Variables & Outputs](../04-variables-and-outputs/)
