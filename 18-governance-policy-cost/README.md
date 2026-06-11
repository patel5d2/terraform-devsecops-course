# Module 18 — Governance: Policy as Code, Cost, Tagging, and Drift

## 🎯 Objectives

- Write **your own** infrastructure rules with OPA/Rego and enforce them with Conftest
- Add cost visibility to PRs with **Infracost**
- Design a tagging strategy and enforce it (provider `default_tags` + policy)
- Run scheduled **drift detection** so console cowboys get caught automatically

## 🧠 Concepts

### Policy as code — rules that are *yours*

Module 15's scanners ship generic best practices. Governance is about **organization-specific**
rules: "all resources tagged with a cost-center", "no resource outside us-east-1/eu-west-1",
"prod databases must be multi-AZ", "nobody creates IAM users". The standard open-source stack:

- **OPA** (Open Policy Agent) — a general policy engine; rules written in **Rego**
- **Conftest** — runs OPA policies against files, including Terraform **plan JSON**

The pipeline shape:

```
terraform plan -out=tfplan
terraform show -json tfplan > plan.json
conftest test plan.json        # your org's law, applied to the exact proposed change
```

A taste of Rego (`policy/deny_public_ssh.rego`):

```rego
package main

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "aws_vpc_security_group_ingress_rule"
  rc.change.after.from_port <= 22
  rc.change.after.to_port >= 22
  rc.change.after.cidr_ipv4 == "0.0.0.0/0"
  msg := sprintf("%s: SSH open to the world is forbidden", [rc.address])
}
```

Alternatives you should be able to name: **Sentinel** (HashiCorp's, in HCP Terraform/Enterprise)
and native **check/validation blocks** for simple cases. OPA is the portable, free one.

### Cost as a review concern — Infracost

[Infracost](https://www.infracost.io) reads a plan and prices it: *"This PR increases monthly
cost by $247 (+31%)"* as a PR comment. Cost regressions become visible at review time, exactly
like security findings. (FinOps and DevSecOps are converging — the person who automates one
usually owns both.)

### Tagging — boring, critical

Tags drive cost allocation, ownership lookup during incidents, and automation targeting. The
provider can stamp every resource automatically:

```hcl
provider "aws" {
  region = "us-east-1"
  default_tags {
    tags = {
      Project     = var.project
      Environment = var.environment
      ManagedBy   = "terraform"
      Repo        = "github.com/you/repo"
    }
  }
}
```

`default_tags` + an OPA rule requiring `CostCenter` on taggable resources = complete enforcement.

### Drift detection — closing the loop

Module 3 taught what drift is; governance means *detecting it continuously*: a scheduled CI job
runs `terraform plan -detailed-exitcode` (exit 0 = clean, **2 = drift**) and alerts. Manual
console changes now have a half-life measured in hours, not months.

## 🔬 Lab — Become the policy team

**1. Install & write policies:**

```bash
brew install conftest opa
mkdir -p policy
```

Write `policy/deny_public_ssh.rego` (above) plus a tagging rule:

```rego
package main

required_tags := {"Project", "Environment", "ManagedBy"}

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "aws_s3_bucket"
  rc.change.actions[_] == "create"
  tags := object.get(rc.change.after, "tags_all", {})
  missing := required_tags - {k | some k, _ in tags}
  count(missing) > 0
  msg := sprintf("%s: missing required tags %v", [rc.address, missing])
}
```

**2. Test against a real plan:**

```bash
cd envs/dev
terraform plan -out=tfplan && terraform show -json tfplan > plan.json
conftest test --policy ../../policy plan.json
```

Now add a violating SG rule (SSH from `0.0.0.0/0`) to the config, re-plan, re-test → **denied
with your message**. Remove it. Add `default_tags` to the provider and watch the tag rule pass
without touching any resource block.

**3. Wire into CI** — add to your Module 16 workflow, between plan and apply:

```yaml
      - name: OPA policy check
        run: |
          terraform -chdir=$TF_DIR show -json tfplan > plan.json
          conftest test --policy policy plan.json
```

**4. Drift detector** — new workflow `.github/workflows/drift.yml`:

```yaml
name: drift-detection
on:
  schedule: [{ cron: "0 6 * * 1-5" }]   # weekday mornings
  workflow_dispatch:
permissions: { id-token: write, contents: read }
jobs:
  drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with: { role-to-assume: "arn:aws:iam::ACCOUNT_ID:role/github-actions-terraform", aws-region: us-east-1 }
      - uses: hashicorp/setup-terraform@v3
      - run: terraform -chdir=envs/dev init
      - id: plan
        run: terraform -chdir=envs/dev plan -detailed-exitcode -no-color
        continue-on-error: true
      - if: steps.plan.outputs.exitcode == 2
        run: |
          echo "::error::DRIFT DETECTED in envs/dev"
          exit 1
```

Test it: change a tag in the AWS console, trigger the workflow manually, watch it go red.

**5. Infracost (optional, free API key):** `brew install infracost`, `infracost auth login`, then
`infracost breakdown --path envs/dev` — see your NAT-gateway decision priced in dollars.

## 🌍 Real world

- Platform/security teams at scale *are* policy authors: hundreds of engineers self-serve infra,
  and Rego/Sentinel encodes the guardrails that make that safe. This lab is that job in miniature.
- Drift detection on a schedule is a standard SOC 2 control implementation ("changes to
  production are authorized") — you can now build the evidence pipeline auditors ask for.
- Infracost PR comments famously change engineer behavior more than any cost-review meeting ever did.

## ✅ Checkpoint

1. Scanner (Trivy) vs policy (OPA) — what's the dividing line?
2. Why test policies against the *plan JSON* rather than the `.tf` source?
3. What do exit codes 0/1/2 mean for `plan -detailed-exitcode`?
4. Sketch the three layers that together guarantee every resource is tagged.

## 📚 References & videos

- 📖 [OPA docs](https://www.openpolicyagent.org/docs/latest/) · [Conftest](https://www.conftest.dev/) · [OPA Terraform tutorial](https://www.openpolicyagent.org/docs/latest/terraform/)
- 📖 [Infracost docs](https://www.infracost.io/docs/) · [default_tags](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/resource-tagging)
- 📖 [JSON plan format](https://developer.hashicorp.com/terraform/internals/json-format)
- 🎬 [OPA / policy-as-code intros — search "OPA Rego tutorial" on the CNCF channel](https://www.youtube.com/@cncf)

➡️ Next: [Module 19 — Scaling Terraform](../19-scaling-terragrunt-stacks/)
