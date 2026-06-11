# Module 20 — Capstone: Build a Production-Grade DevSecOps Platform

No new concepts. This module is a **spec** — you build it from everything in Modules 1–19.
Finishing it gives you a portfolio project that *is* the DevSecOps job description, plus a
certification plan to stamp the knowledge.

## 🎯 The mission

Build **"PetStart"**, a startup's complete infrastructure, as if you were their founding
platform engineer. Public GitHub repo, real AWS account, real pipelines.

### Functional requirements

1. **Two environments** (`dev`, `prod`) from one set of versioned modules (M9, M10)
2. **Network**: your VPC module — 2 AZ, public/private split; NAT in prod only (M6)
3. **App tier**: ALB → ASG (t3.micro, min 2) serving any web app via user_data (M7, M13)
4. **Data tier**: RDS PostgreSQL in private subnets, `manage_master_user_password = true`,
   `prevent_destroy` in prod (M12, M13, M5)
5. **A serverless automation**: Lambda that runs nightly and reports untagged resources to a
   log group — your first platform tool (M13, M18)

### Security requirements (the "Sec")

6. Remote state: S3 backend, encrypted, versioned, locked; one key per env per stack (M8)
7. OIDC for both CI systems — **zero stored cloud credentials anywhere** (M16, M17)
8. Split pipeline roles: read-only for PR plans, write for gated applies (M17 exercise)
9. SG chain ALB→app→db by reference; no `0.0.0.0/0` except 80/443 on the ALB; no port 22
   anywhere — SSM Session Manager only (M7, M12)
10. Trivy/Checkov + tflint + fmt gate in CI, `exit-code: 1` (M15)
11. OPA policies: required tags, no-public-SSH, region allowlist — enforced on plan JSON (M18)
12. `default_tags` on every provider block (M18)

### Automation requirements (the "DevOps")

13. GitHub Actions: plan-on-PR with plan comment, apply-on-merge with environment approval (M16)
14. GitLab mirror with the equivalent `.gitlab-ci.yml` (M17)
15. Scheduled drift detection, weekday mornings, fails loudly on exit code 2 (M18)
16. Module tests: `terraform test` on the VPC module, plan-only, run in CI on module changes (M15)
17. `pre-commit` config so contributors can't commit unformatted/insecure code (M15)

### Suggested repo layout

```
petstart-infra/
├── .github/workflows/        # terraform.yml, drift.yml, module-tests.yml
├── .gitlab-ci.yml
├── .pre-commit-config.yaml
├── policy/                   # OPA rego files
├── modules/
│   ├── vpc/        (+ tests/)
│   ├── web-service/          # ALB+ASG+SGs as ONE module — your design
│   └── postgres/
├── envs/
│   ├── dev/
│   └── prod/
├── bootstrap/                # state bucket + OIDC providers + CI roles (local state)
└── README.md                 # architecture diagram + how-to-run + design decisions
```

### Build order (resist the urge to skip ahead)

1. `bootstrap/` — state bucket, OIDC provider, two CI roles
2. `modules/vpc` with tests → `envs/dev` network → CI pipeline green on it
3. `web-service` module → dev app tier behind ALB
4. `postgres` module → dev data tier (this is where the SG chain proves itself)
5. Policies + scanners + drift detection — *then* fix everything they catch
6. `envs/prod` — should take under an hour. If it doesn't, your modules leak (M9)
7. The Lambda tagger. README + architecture diagram last.
8. **Demolition drill**: `terraform destroy` prod and rebuild it from scratch. Time it.
   Rebuild-from-zero time is the truest measure of your IaC quality.

> 💰 Full build running ≈ $2–4/day (ALB + RDS + NAT-in-prod). Build in sessions, destroy
> between them — with your modules, recreation is minutes. That workflow is itself the skill.

### Definition of done

- [ ] A stranger can clone the repo and understand the architecture from the README alone
- [ ] `git log` shows feature-branch → PR → reviewed-plan → merge history (no direct pushes)
- [ ] A PR adding an open-SSH rule **cannot be merged** (red CI) — screenshot it for the README
- [ ] Zero secrets in code, state bucket locked down, zero stored CI credentials
- [ ] Prod rebuild from zero < 30 minutes, one command per stack

---

## 🎓 Certification: HashiCorp Terraform Associate (003)

You've covered the full exam blueprint. Two weeks of targeted prep:

| Week | Do |
|---|---|
| 1 | [Official study guide](https://developer.hashicorp.com/terraform/tutorials/certification-003/associate-study-003) end-to-end; re-skim Modules 2–5, 8–11 (state, modules, workflow = most questions) |
| 2 | [Sample questions](https://developer.hashicorp.com/terraform/tutorials/certification-003/associate-questions); Bryan Krausen's practice exams on Udemy are the community standard; drill `terraform` CLI flags |

Exam: ~$70, online proctored, 1 hour. After it, the natural next stamps for your path:
**AWS Solutions Architect Associate** → **AWS Security Specialty** (the DevSecOps differentiator)
or **CKA** if you go the Kubernetes direction.

## 🧭 Where to grow next

- **Containers**: ECS/EKS via Terraform — your ALB/SG/VPC skills are 70% of it already
- **Packer + Ansible**: image baking and config management to complete the provisioning story
- **Observability as code**: CloudWatch/Datadog/Grafana providers
- **Kubernetes-native IaC**: Crossplane, GitOps with ArgoCD — the ecosystem your skills feed into
- Follow: [Anton Babenko](https://www.youtube.com/@AntonBabenkoLive), the
  [HashiCorp blog](https://www.hashicorp.com/blog), [Gruntwork blog](https://blog.gruntwork.io/),
  r/Terraform, and the [weekly.tf](https://weekly.tf/) newsletter

## ✅ Final checkpoint (interview dry-run)

Answer out loud, unaided:

1. Walk me through what happens, end to end, when you merge an infrastructure PR at your company.
2. How do you make sure a junior engineer *can't* deploy a public database?
3. Your state file is corrupted and the last apply half-finished. Recover.
4. Why OIDC over access keys? Why split plan/apply roles?
5. Design infra management for 3 accounts, 4 teams, 40 services. Go.

If those flow, you're not "learning Terraform" anymore. You're a platform engineer with a
portfolio to prove it. 🎉

## 📚 References

- 📖 [Terraform Associate 003 — study guide](https://developer.hashicorp.com/terraform/tutorials/certification-003/associate-study-003)
- 📖 [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — judge your capstone against it
- 📖 *Terraform: Up & Running*, 3rd ed. — read it now; after this course it reads like a conversation between peers
