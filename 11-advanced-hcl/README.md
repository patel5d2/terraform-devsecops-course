# Module 11 — Advanced HCL: count, for_each, dynamic, and Functions

## 🎯 Objectives

- Choose correctly between `count` and `for_each` (and explain the destructive difference)
- Generate nested blocks with `dynamic`
- Use the function library fluently: `merge`, `lookup`, `try`, string/collection functions
- Write conditionals, splats, and `for` expressions
- Use `terraform console` as your HCL playground

## 🧠 Concepts

### count vs for_each — the interview classic

```hcl
# count: identical copies, addressed by INDEX
resource "aws_subnet" "public" {
  count      = 3
  cidr_block = cidrsubnet(var.cidr, 8, count.index)
}
# → aws_subnet.public[0], [1], [2]

# for_each: distinct items, addressed by KEY
resource "aws_subnet" "public" {
  for_each   = { a = "10.0.1.0/24", b = "10.0.2.0/24", c = "10.0.3.0/24" }
  cidr_block = each.value
  tags       = { Name = "public-${each.key}" }
}
# → aws_subnet.public["a"], ["b"], ["c"]
```

**The trap:** with `count`, identity is the *position*. Remove the first element of a 3-item list
and items 2→1 and 3→2 shift — Terraform sees that as **destroy and recreate** of resources that
didn't change. With `for_each`, identity is the *key*: remove `"a"` and only `"a"` is destroyed.

> Rule: `count` for "N identical things" or boolean toggles (`count = var.enabled ? 1 : 0`);
> `for_each` for any collection that can grow/shrink/change. When in doubt, `for_each`.

### for expressions and splat

```hcl
[for s in var.subnets : upper(s)]                      # list → list
{for name, cfg in var.servers : name => cfg.type}      # map → map
[for s in var.subnets : s if s.public]                 # filtering
aws_subnet.public[*].id                                 # splat: all ids from a counted resource
values(aws_subnet.public)[*].id                         # for_each version
```

### dynamic blocks — generating nested blocks

Some arguments are *blocks*, not values (e.g., `ingress` in the legacy SG syntax). `dynamic`
loops over those:

```hcl
variable "ingress_rules" {
  type = list(object({ port = number, cidr = string, description = string }))
}

resource "aws_security_group" "app" {
  name_prefix = "app-"
  vpc_id      = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      description = ingress.value.description
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = [ingress.value.cidr]
    }
  }
}
```

Use sparingly — deeply dynamic code is hard to review, and *reviewability is a security
property*. If a `dynamic` needs a comment to explain, consider plain repetition.

### Functions worth memorizing

| Family | Stars |
|---|---|
| Collections | `merge`, `concat`, `flatten`, `keys`, `values`, `zipmap`, `length`, `contains` |
| Strings | `format`, `join`, `split`, `replace`, `lower`, `trimspace`, `substr` |
| Encoding | `jsonencode`, `jsondecode`, `base64encode`, `yamldecode`, `templatefile` |
| Network | `cidrsubnet`, `cidrhost` |
| Safety | `try(expr, fallback)`, `coalesce`, `can` |
| Types | `tostring`, `tolist`, `toset`, `sensitive` |

`templatefile()` deserves a call-out — it renders a file with variables and replaces most ugly
inline heredocs (user_data scripts, IAM policies, config files):

```hcl
user_data = templatefile("${path.module}/init.sh.tpl", { app_port = 8080 })
```

## 🔬 Lab — Console first, then refactor

**1. `terraform console`** (run in any initialized directory) — your REPL:

```
> cidrsubnet("10.0.0.0/16", 8, 5)
> merge({a=1}, {b=2})
> [for i in range(3) : cidrsubnet("10.0.0.0/16", 8, i)]
> {for az in ["us-east-1a","us-east-1b"] : az => cidrsubnet("10.0.0.0/16", 8, index(["us-east-1a","us-east-1b"], az))}
> try(var.does_not_exist, "fallback")
```

**2. Refactor your VPC module from `count` to `for_each`:**

```hcl
locals {
  azs = slice(data.aws_availability_zones.available.names, 0, var.az_count)
  public_subnets = {
    for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i + 1)
  }
}

resource "aws_subnet" "public" {
  for_each          = local.public_subnets
  vpc_id            = aws_vpc.this.id
  availability_zone = each.key
  cidr_block        = each.value
  tags              = { Name = "${var.name}-public-${each.key}" }
}

output "public_subnet_ids" { value = values(aws_subnet.public)[*].id }
```

Plan against an *existing* deployment and observe Terraform wanting to replace
`public[0]` with `public["us-east-1a"]` — same cloud resource, new address. Fix it without
destroying anything using `moved` blocks (preview of Module 19):

```hcl
moved {
  from = aws_subnet.public[0]
  to   = aws_subnet.public["us-east-1a"]
}
```

Plan again: replacements become pure renames. This count→for_each migration with `moved` is a
genuine real-world maintenance task.

**3. Build the dynamic SG** from the concepts section with three ingress rules from a variable.
Apply, then remove one rule from the middle of the list and check the plan — why is this less
scary than it would be with three `count`-indexed rule resources?

Destroy everything when done.

## 🌍 Real world

- Popular registry modules are built almost entirely from these constructs — after this module
  you can *read their source*, which is how strong engineers debug them.
- count→for_each migrations (with `moved`) are bread-and-butter maintenance in older codebases.
- `templatefile` + `jsonencode` is how real teams keep IAM policies and cloud-init scripts
  reviewable instead of string-concatenated.

## ✅ Checkpoint

1. Removing the middle element of a list feeding `count` — what happens and why?
2. When is `count` still the right tool?
3. What does a `moved` block change, in code and in the cloud?
4. Rewrite `{ for s in var.subnets : s.name => s.cidr if s.public }` in English.

## 📚 References & videos

- 📖 [for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) · [count](https://developer.hashicorp.com/terraform/language/meta-arguments/count) · [dynamic blocks](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks)
- 📖 [Function reference](https://developer.hashicorp.com/terraform/language/functions)
- 📖 [Expressions](https://developer.hashicorp.com/terraform/language/expressions)
- 🎬 [DevOps Directive course — advanced language features](https://www.youtube.com/watch?v=7xngnjfIlK4)

➡️ Next: [Module 12 — Security I: IAM & Secrets](../12-security-iam-secrets/)
