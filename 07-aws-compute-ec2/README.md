# Module 7 — Compute: EC2, Security Groups, and user_data

## 🎯 Objectives

- Launch an EC2 instance into *your* VPC with Terraform
- Write security groups with least-privilege thinking
- Bootstrap software at boot with `user_data` (cloud-init)
- Look up AMIs dynamically instead of hardcoding IDs
- Deploy a working web server end-to-end and reach it in a browser

## 🧠 Concepts

### Security groups — stateful firewalls per resource

A security group (SG) is a firewall attached to a network interface. Key properties:

- **Stateful**: if inbound traffic is allowed, the reply is automatically allowed out.
- **Default deny inbound, allow all outbound.**
- Rules can reference **other SGs** instead of IPs — this is the idiomatic AWS pattern:

```hcl
# "The database accepts 5432 from anything wearing the app SG" — no IPs involved
resource "aws_vpc_security_group_ingress_rule" "db_from_app" {
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = aws_security_group.app.id
  from_port = 5432
  to_port   = 5432
  ip_protocol = "tcp"
}
```

SG-to-SG references survive autoscaling and IP churn; IP-based rules don't. In security reviews,
`0.0.0.0/0` on anything but 80/443 on a load balancer is an automatic finding — especially SSH
(port 22) open to the world.

### user_data — boot-time bootstrapping

`user_data` passes a script to cloud-init on first boot. It's the modern answer to "how do I
install my app?" (instead of provisioners — Module 5):

- Changing `user_data` **replaces the instance** by default — instances are cattle, not pets.
- For real fleets, you graduate to pre-baked AMIs (Packer) or containers; user_data remains the
  glue even then.

### AMI lookups

Hardcoded AMI IDs rot (they're region-specific and deprecate). Use the data source you learned in
Module 5 — `data.aws_ami` with an owner + name filter — so every apply finds the current image.

### SSH — or rather, avoiding it

Classic access is a key pair + port 22. The modern, DevSecOps-preferred answer is **AWS Systems
Manager Session Manager**: no open ports, no keys to leak, every session logged in CloudTrail.
The lab uses SSM; we open port 22 to *your IP only* as an optional exercise.

## 🔬 Lab — Web server in your VPC

> 💰 `t3.micro` is Free Tier (750 h/month). Destroy when done anyway.

Reuse the Module 6 VPC project (no NAT needed). Add `ec2.tf`:

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

# --- SG: web traffic in, everything out ---
resource "aws_security_group" "web" {
  name_prefix = "web-"
  vpc_id      = aws_vpc.main.id
  tags        = { Name = "web-sg" }
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"      # public web server — 80 to the world is intentional
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all_out" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

# --- IAM role so SSM Session Manager works (no SSH needed) ---
resource "aws_iam_role" "ec2_ssm" {
  name_prefix = "ec2-ssm-"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.ec2_ssm.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "ec2_ssm" {
  name_prefix = "ec2-ssm-"
  role        = aws_iam_role.ec2_ssm.name
}

# --- The instance ---
resource "aws_instance" "web" {
  ami                    = data.aws_ami.al2023.id
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public[0].id
  vpc_security_group_ids = [aws_security_group.web.id]
  iam_instance_profile   = aws_iam_instance_profile.ec2_ssm.name

  user_data = <<-EOF
    #!/bin/bash
    dnf install -y nginx
    echo "<h1>Deployed by Terraform on $(hostname)</h1>" > /usr/share/nginx/html/index.html
    systemctl enable --now nginx
  EOF

  root_block_device {
    volume_size = 8
    encrypted   = true            # encrypt by default — scanners check this (Module 15)
  }

  tags = { Name = "course-web" }
}

output "web_url" { value = "http://${aws_instance.web.public_ip}" }
```

```bash
terraform apply
terraform output -raw web_url    # open in browser (give cloud-init ~1 min)
```

**Shell in without SSH** (requires the [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)):

```bash
aws ssm start-session --target $(terraform state show aws_instance.web | awk '/^ *id +=/{print $3}' | tr -d '"')
# inside: curl localhost; cat /var/log/cloud-init-output.log; exit
```

**Cattle-not-pets exercise:** edit the `<h1>` text in user_data → `terraform plan` → note the
instance is **replaced**, not updated. Apply, refresh browser. Then `terraform destroy`.

## 🌍 Real world

- SG-references-SG is the pattern in every real AWS architecture diagram: ALB-SG → app-SG → db-SG,
  a chain you'll complete in Module 13.
- Session Manager instead of SSH bastions is now the default at security-mature orgs — "no
  inbound 22 anywhere" is a checkable, enforceable policy (Module 18 enforces it with OPA).
- Single instances like this are for learning; production runs Auto Scaling Groups behind load
  balancers (Module 13) — but every ASG is built from exactly these parts.

## ✅ Checkpoint

1. Why is SG-to-SG referencing more robust than CIDR rules?
2. Why does changing `user_data` replace the instance, and why is that *good*?
3. What three security wins does Session Manager give over SSH?
4. Where in this lab did IAM sneak in, and what was it for?

## 📚 References & videos

- 📖 [aws_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance) · [aws_security_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group)
- 📖 [cloud-init / user data docs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- 📖 [Session Manager guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- 🎬 [freeCodeCamp course — the full webserver walkthrough project](https://www.youtube.com/watch?v=SLB_c_ayRMo)

➡️ Next: [Module 8 — Remote State & Backends](../08-remote-state-backends/)
