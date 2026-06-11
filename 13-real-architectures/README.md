# Module 13 — Real Architectures: ALB, Auto Scaling, RDS, Lambda

## 🎯 Objectives

- Assemble the canonical AWS web architecture: **ALB → Auto Scaling Group → RDS**, all in the
  right subnets with a least-privilege security-group chain
- Deploy a **serverless** stack: Lambda + function URL/API Gateway
- Practice reading large plans (~30 resources) calmly

## 🧠 Concepts

### The classic three-tier shape

```
Internet
   │
   ▼
[ALB]            in PUBLIC subnets, SG: 80/443 from world
   │
   ▼
[Auto Scaling Group]  in PRIVATE subnets, SG: app port from ALB-SG ONLY
   │
   ▼
[RDS]            in PRIVATE subnets, SG: 5432 from app-SG ONLY
```

Three ideas make this production-grade:

1. **Load balancer + target group**: the ALB health-checks instances and only routes to healthy
   ones; the ASG replaces unhealthy ones. Self-healing without anyone paged.
2. **Launch template + ASG**: you stop managing instances and start managing a *template*;
   `create_before_destroy` (Module 5) + `instance_refresh` give rolling deploys.
3. **The SG chain** (Module 7's references): each tier only accepts traffic from the previous
   tier's *security group*. No IPs, no broad CIDRs, survives all scaling events.

### Serverless — the other half of modern AWS

Lambda inverts the model: no network to manage (unless you opt in), no instances, pay per
request. Terraform's job shrinks to: function + IAM role + trigger. Many "DevSecOps automation"
tasks (auto-tagging, drift alerts, compliance responders) are exactly a small Lambda deployed by
Terraform — this is your automation building block.

### Reading big plans

From here on plans get long. Technique: run `terraform plan -out=tfplan`, then
`terraform show tfplan | less`. Scan for `-/+` first, then `~`, then skim `+`. Counting and
categorizing before approving is the habit that prevents incidents.

## 🔬 Lab A — ALB + ASG (the big one)

> 💰 ALB ≈ $0.0225/h + t3.micro instances. A focused 2-hour session costs well under $1.
> **Destroy the same day.** Build on your VPC (public subnets are enough for the learning
> version: put instances there to skip NAT; the README of your module should note prod uses
> private+NAT).

Key resources (assemble around your Module 6/9 VPC — `alb.tf`):

```hcl
resource "aws_lb" "app" {
  name               = "course-alb"
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id
}

resource "aws_lb_target_group" "app" {
  name     = "course-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id
  health_check {
    path                = "/"
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = data.aws_ami.al2023.id
  instance_type = "t3.micro"
  vpc_security_group_ids = [aws_security_group.app.id]
  user_data = base64encode(<<-EOF
    #!/bin/bash
    dnf install -y nginx
    echo "<h1>$(hostname) reporting for duty</h1>" > /usr/share/nginx/html/index.html
    systemctl enable --now nginx
  EOF
  )
  lifecycle { create_before_destroy = true }
}

resource "aws_autoscaling_group" "app" {
  name_prefix         = "app-asg-"
  min_size            = 2
  max_size            = 4
  desired_capacity    = 2
  vpc_zone_identifier = aws_subnet.public[*].id
  target_group_arns   = [aws_lb_target_group.app.arn]
  health_check_type   = "ELB"

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  instance_refresh {
    strategy = "Rolling"
    preferences { min_healthy_percentage = 50 }
  }

  lifecycle { ignore_changes = [desired_capacity] }   # Module 5 pays off
}

output "alb_dns" { value = "http://${aws_lb.app.dns_name}" }
```

Plus two SGs: `alb` (80 from `0.0.0.0/0`) and `app` (80 **from the ALB SG only** — use
`referenced_security_group_id`).

**Run the experiments that teach:**

```bash
terraform apply && terraform output -raw alb_dns
# 1. Refresh the page repeatedly — hostname alternates: load balancing, visible.
# 2. Self-healing: terminate an instance in the console → watch the ASG replace it (~2 min).
#    That console click is also DRIFT the ASG fixes itself — Terraform doesn't even notice. Why?
# 3. Rolling deploy: change the <h1>, apply → instance_refresh replaces instances gradually
#    while the site stays up.
terraform destroy
```

**Optional RDS extension** (db.t3.micro, free-tier; takes ~10 min to create): an
`aws_db_subnet_group` over your private subnets + `aws_db_instance` with
`manage_master_user_password = true` — AWS generates and stores the password in Secrets Manager,
so it never enters your state. Connect Module 12's lesson to this flag.

## 🔬 Lab B — Lambda in ~40 lines

```bash
mkdir ~/tf-lambda && cd ~/tf-lambda
echo 'export const handler = async () => ({ statusCode: 200, body: "Hello from Terraform-deployed Lambda!" });' > index.mjs
```

```hcl
data "archive_file" "fn" {
  type        = "zip"
  source_file = "${path.module}/index.mjs"
  output_path = "${path.module}/fn.zip"
}

resource "aws_iam_role" "lambda" {
  name_prefix        = "hello-lambda-"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Action = "sts:AssumeRole",
                   Principal = { Service = "lambda.amazonaws.com" } }]
  })
}

resource "aws_iam_role_policy_attachment" "logs" {
  role       = aws_iam_role.lambda.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

resource "aws_lambda_function" "hello" {
  function_name    = "tf-course-hello"
  role             = aws_iam_role.lambda.arn
  runtime          = "nodejs20.x"
  handler          = "index.handler"
  filename         = data.archive_file.fn.output_path
  source_code_hash = data.archive_file.fn.output_base64sha256
}

resource "aws_lambda_function_url" "hello" {
  function_name      = aws_lambda_function.hello.function_name
  authorization_type = "NONE"     # public demo endpoint — fine for hello-world, a finding in prod
}

output "url" { value = aws_lambda_function_url.hello.function_url }
```

`apply`, `curl` the URL, edit the message, `apply` (note `source_code_hash` driving the update),
destroy. Lambda has no idle cost, but clean up anyway.

## 🌍 Real world

- ALB+ASG+RDS is still the workhorse behind a huge share of production web apps (the
  container version — ECS/EKS — keeps the identical ALB/SG/subnet skeleton).
- `manage_master_user_password`-style "let AWS own the secret" designs are the direction the
  industry is moving — less state-borne secret material.
- Terraform-deployed Lambdas are the standard implementation for security automation:
  auto-remediation, drift detection (Module 18), notification hooks.

## ✅ Checkpoint

1. Trace an HTTP request from browser to instance, naming each SG check on the way.
2. Why does the ASG's self-healing not show up as Terraform drift?
3. What does `health_check_type = "ELB"` change vs `"EC2"`?
4. What does `source_code_hash` do, and what breaks without it?

## 📚 References & videos

- 📖 [aws_lb](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb) · [aws_autoscaling_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group) · [aws_lambda_function](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function)
- 📖 [Tutorial: ALB + ASG with Terraform](https://developer.hashicorp.com/terraform/tutorials/aws/aws-asg)
- 📖 [aws_db_instance — manage_master_user_password](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)
- 🎬 [freeCodeCamp Derek Morgan — Terraform+AWS dev environment build](https://www.freecodecamp.org/news/learn-terraform-and-aws-by-building-a-dev-environment/)

➡️ Next: [Module 14 — Azure & Multi-Cloud](../14-azure-multicloud/)
