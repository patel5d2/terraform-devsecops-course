# Module 17 — CI/CD II: GitLab CI for Terraform

## 🎯 Objectives

- Translate your GitHub Actions mental model to GitLab CI (`.gitlab-ci.yml`)
- Build the plan-on-MR / apply-on-main pipeline with manual gates
- Use GitLab's **OIDC (ID tokens)** to AWS — same zero-stored-keys story
- Know GitLab-specific goodies: managed Terraform state, merge request widgets

## 🧠 Concepts

### Concept mapping (you already know all of this)

| GitHub Actions | GitLab CI |
|---|---|
| Workflow `.github/workflows/*.yml` | One `.gitlab-ci.yml` (can include others) |
| Job / step | Job / `script` lines |
| `on: pull_request` | `rules:` with `$CI_PIPELINE_SOURCE == "merge_request_event"` |
| Runner | Runner (shared or self-hosted) |
| `environment:` approval gate | `when: manual` + protected environments |
| Artifact | `artifacts:` (passes `tfplan` between stages) |
| Repo/Org secrets | CI/CD variables (mask + protect them) |
| OIDC `id-token: write` | `id_tokens:` keyword |

Biggest structural difference: GitLab pipelines are organized into ordered **stages**
(validate → plan → apply); jobs in a stage run in parallel, stages run in sequence.

### GitLab OIDC to AWS

Identical concept to Module 16, different token plumbing:

```yaml
my_job:
  id_tokens:
    AWS_TOKEN:
      aud: https://gitlab.com
```

The AWS IAM OIDC provider points at `https://gitlab.com`, and the role trust policy matches
`gitlab.com:sub` like `project_path:yourgroup/yourrepo:ref_type:branch:ref:main`. Same
short-lived-credentials security story; only the claim names change.

### GitLab-managed Terraform state

GitLab offers an HTTP state backend built into every project (versioned, locked,
access-controlled by project membership) — handy when you want zero AWS bootstrap. Trade-off:
state lives in GitLab, not your cloud account. Teams with strict data-residency or
state-is-secret policies usually keep S3; small teams love the convenience.

## 🔬 Lab — The MR pipeline

> Use gitlab.com's free tier; push a mirror of your course repo there
> (`git remote add gitlab git@gitlab.com:you/repo.git && git push gitlab main`).

`.gitlab-ci.yml`:

```yaml
stages: [validate, plan, apply]

default:
  image:
    name: hashicorp/terraform:1.9
    entrypoint: [""]

variables:
  TF_DIR: envs/dev
  AWS_REGION: us-east-1

.aws_oidc: &aws_oidc
  id_tokens:
    GITLAB_OIDC_TOKEN:
      aud: https://gitlab.com
  before_script:
    - >
      export $(printf "AWS_ACCESS_KEY_ID=%s AWS_SECRET_ACCESS_KEY=%s AWS_SESSION_TOKEN=%s"
      $(aws sts assume-role-with-web-identity
      --role-arn "$AWS_ROLE_ARN"
      --role-session-name "gitlab-${CI_PIPELINE_ID}"
      --web-identity-token "$GITLAB_OIDC_TOKEN"
      --duration-seconds 3600
      --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]'
      --output text))

fmt-validate:
  stage: validate
  script:
    - terraform fmt -check -recursive
    - terraform -chdir=$TF_DIR init -backend=false
    - terraform -chdir=$TF_DIR validate

trivy:
  stage: validate
  image: aquasec/trivy:latest
  script:
    - trivy config --exit-code 1 .

plan:
  stage: plan
  <<: *aws_oidc
  script:
    - terraform -chdir=$TF_DIR init
    - terraform -chdir=$TF_DIR plan -out=tfplan
  artifacts:
    paths: ["$TF_DIR/tfplan"]
    expire_in: 1 day
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"

apply:
  stage: apply
  <<: *aws_oidc
  script:
    - terraform -chdir=$TF_DIR init
    - terraform -chdir=$TF_DIR apply tfplan
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual            # ← the human gate: someone clicks ▶ in the UI
  environment:
    name: production
```

(The `aws sts assume-role-with-web-identity` line needs the AWS CLI in the image — either use an
image with both, or `apk add aws-cli` in `before_script`. Simplification for the lab: set
`AWS_ROLE_ARN` as a protected CI/CD variable.)

**Run the loop:** branch → change a tag → push → open MR → watch validate+plan stages → merge →
pipeline on main waits at `apply` → click ▶ → applied. Same GitOps, different UI.

**Exercise:** GitLab tells the AWS role *which project and branch* is calling via the `sub`
claim — write the trust-policy condition that only allows `main` of your project to assume the
apply role, while MRs can only assume a *read-only plan* role. (Two roles, two trust conditions —
this plan/apply privilege split is a genuinely strong pattern; it works on GitHub too.)

## 🌍 Real world

- Enterprises split roughly between GitHub and GitLab (GitLab is big in regulated/self-hosted
  environments) — job ads list either; you now speak both natively.
- The plan-role/apply-role privilege split you just designed is exactly how mature orgs limit
  blast radius: a compromised MR pipeline can *look*, not *touch*.
- GitLab's built-in Terraform features (state backend, MR plan widget) make it a popular
  all-in-one DevSecOps platform choice — worth knowing when consulting on tool selection.

## ✅ Checkpoint

1. Map: workflow→?, environment gate→?, artifact→? in GitLab terms.
2. How does AWS know a GitLab job is allowed to assume the role? Name the claim.
3. Trade-offs of GitLab-managed state vs S3?
4. Why give MR pipelines a read-only role?

## 📚 References & videos

- 📖 [GitLab CI/CD docs](https://docs.gitlab.com/ee/ci/) · [`.gitlab-ci.yml` reference](https://docs.gitlab.com/ee/ci/yaml/)
- 📖 [GitLab OIDC with AWS](https://docs.gitlab.com/ee/ci/cloud_services/aws/)
- 📖 [GitLab-managed Terraform state](https://docs.gitlab.com/ee/user/infrastructure/iac/terraform_state.html)
- 🎬 [GitLab CI crash courses — TechWorld with Nana](https://www.youtube.com/@TechWorldwithNana) (search "GitLab CI/CD Tutorial")

➡️ Next: [Module 18 — Governance, Policy, and Cost](../18-governance-policy-cost/)
