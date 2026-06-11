# Module 12 — Security I: IAM, Least Privilege, and Secrets

## 🎯 Objectives

- Read and write IAM policies fluently (identity vs resource policies, roles vs users)
- Author policies the Terraform-native way: `aws_iam_policy_document`
- Manage secrets with SSM Parameter Store / Secrets Manager — and know every place
  Terraform can *leak* a secret
- Replace your learning-phase admin user with a scoped Terraform role (conceptually)

## 🧠 Concepts

### IAM in five sentences

**Principals** (users, roles) make requests. **Policies** (JSON documents) allow or deny
**actions** (`s3:GetObject`) on **resources** (ARNs), optionally under **conditions**. Everything
is deny-by-default; an explicit `Deny` beats any `Allow`. **Roles** are assumable identities with
*temporary* credentials — machines (EC2, Lambda, CI pipelines) should always use roles, never
long-lived user keys. You already used one: Module 7's instance profile.

### Policies as code — the idiomatic way

You could `jsonencode()` a policy, but the data source gives you validation and composability:

```hcl
data "aws_iam_policy_document" "app_s3" {
  statement {
    sid       = "ReadAppBucket"
    effect    = "Allow"
    actions   = ["s3:GetObject", "s3:ListBucket"]
    resources = [
      aws_s3_bucket.app.arn,
      "${aws_s3_bucket.app.arn}/*",
    ]
  }
}

resource "aws_iam_policy" "app_s3" {
  name_prefix = "app-s3-read-"
  policy      = data.aws_iam_policy_document.app_s3.json
}
```

**Least privilege in practice:** start from what the workload *does* (read one bucket), grant
exactly that, scope `resources` to specific ARNs. `"Action": "*"`, `"Resource": "*"` is the
finding every scanner and every auditor flags. Real teams iterate: deploy narrow → check
CloudTrail/Access Analyzer for denials → widen *specifically*.

### Secrets: the four leak points in Terraform

1. **Code** — a password literal in `.tf` → it's in git forever. Never.
2. **State** — even `sensitive = true` values are **plaintext in state** (Module 3). Mitigate:
   encrypted, access-controlled backend; prefer designs where the secret never enters state.
3. **Plan output / CI logs** — `sensitive` redacts here. Mark sensitive things sensitive.
4. **tfvars files** — gitignored, but still plaintext on disk; CI should use `TF_VAR_` env vars
   from its own secret store.

### The two AWS secret stores

| | SSM Parameter Store | Secrets Manager |
|---|---|---|
| Cost | Standard tier: free | ~$0.40/secret/month |
| Rotation | DIY | Built-in (RDS, etc.) |
| Use for | Config, non-rotating secrets | DB credentials, anything rotating |

**The pattern that keeps secrets out of state where possible:** Terraform creates the *container*
(the secret resource, permissions to read it); the *value* is written out-of-band or generated and
rotated by AWS; applications read it at runtime via IAM. Terraform manages access, not the secret
value itself. When Terraform must generate one (`random_password`), accept it lives in state and
protect the state accordingly.

## 🔬 Lab — Least-privilege role + a secret done right

```bash
mkdir ~/tf-iam && cd ~/tf-iam   # usual providers.tf
```

```hcl
resource "random_pet" "suffix" { length = 2 }

resource "aws_s3_bucket" "app_data" {
  bucket = "app-data-${random_pet.suffix.id}"
}

# --- Role assumable by EC2, allowed to read exactly one bucket ---
data "aws_iam_policy_document" "assume_ec2" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

data "aws_iam_policy_document" "read_app_data" {
  statement {
    sid       = "ReadOnlyAppData"
    actions   = ["s3:GetObject", "s3:ListBucket"]
    resources = [aws_s3_bucket.app_data.arn, "${aws_s3_bucket.app_data.arn}/*"]
  }
}

resource "aws_iam_role" "app" {
  name_prefix        = "app-role-"
  assume_role_policy = data.aws_iam_policy_document.assume_ec2.json
}

resource "aws_iam_role_policy" "app_read" {
  name_prefix = "read-app-data-"
  role        = aws_iam_role.app.id
  policy      = data.aws_iam_policy_document.read_app_data.json
}

# --- A secret: generated, stored in SSM, never printed ---
resource "random_password" "db" {
  length  = 24
  special = true
}

resource "aws_ssm_parameter" "db_password" {
  name  = "/course/dev/db_password"
  type  = "SecureString"          # KMS-encrypted at rest
  value = random_password.db.result
}

# --- Grant the role permission to read ONLY that parameter ---
data "aws_iam_policy_document" "read_secret" {
  statement {
    actions   = ["ssm:GetParameter"]
    resources = [aws_ssm_parameter.db_password.arn]
  }
}

resource "aws_iam_role_policy" "app_secret" {
  name_prefix = "read-db-secret-"
  role        = aws_iam_role.app.id
  policy      = data.aws_iam_policy_document.read_secret.json
}
```

```bash
terraform apply
```

**Verify the security properties:**

```bash
terraform state show aws_ssm_parameter.db_password   # value: (sensitive value) — in OUTPUT
grep -o '"value":"[^"]*"' terraform.tfstate | head -1  # ...but PLAINTEXT in state. Lesson 1.
aws ssm get-parameter --name /course/dev/db_password --with-decryption --query Parameter.Value --output text
```

**Exercise:** add `resources = ["*"]` to the read policy, apply, and run
`aws accessanalyzer validate-policy` or just note what Checkov says when you scan this directory
in Module 15. Revert to scoped ARNs. Then `terraform destroy`.

**Stretch:** write the IAM policy a *Terraform CI role* itself would need to deploy only the
Module 9 VPC module — this is real DevSecOps work, and Module 16's OIDC role will need it.

## 🌍 Real world

- "Terraform runs as admin" is the default sin of young platforms; scoping the pipeline role is a
  classic security-hardening project you can now articulate in interviews.
- The role-reads-secret-at-runtime pattern (instead of secrets in env vars/files) is the
  AWS-native standard; ECS, Lambda, and EKS all integrate with SSM/Secrets Manager natively.
- IAM misconfiguration — not exotic zero-days — drives most cloud breaches; tooling that audits
  IAM-as-code (Checkov, Access Analyzer) exists precisely because policies live in Terraform now.

## ✅ Checkpoint

1. Role vs user — why should a CI pipeline never have an IAM *user*?
2. List the four places Terraform can leak a secret and one mitigation each.
3. Why is `aws_iam_policy_document` better than a heredoc JSON string?
4. What does "Terraform manages access, not the value" mean, and when is it impossible?

## 📚 References & videos

- 📖 [IAM policy reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- 📖 [aws_iam_policy_document](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document)
- 📖 [aws_ssm_parameter](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_parameter) · [Secrets Manager docs](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- 📖 [HashiCorp: sensitive data in state](https://developer.hashicorp.com/terraform/language/state/sensitive-data)
- 🎬 [TechWorld with Nana — IAM/secrets explainers](https://www.youtube.com/@TechWorldwithNana)

➡️ Next: [Module 13 — Real Architectures](../13-real-architectures/)
