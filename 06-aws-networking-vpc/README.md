# Module 6 — AWS Networking from Scratch: The VPC

## 🎯 Objectives

- Explain VPCs, subnets, route tables, internet/NAT gateways, and how packets actually flow
- Build a production-shaped network: public + private subnets across two AZs
- Make deliberate cost decisions (NAT Gateway is the classic surprise bill)

## 🧠 Concepts

### Why networking first?

Everything you deploy from here on (EC2, RDS, ALB, Lambda-in-VPC) lives inside a network you
define. Engineers who skip this stay permanently confused by "why can't my instance reach the
internet?" Master this module and the rest of AWS gets dramatically easier. It's also security
layer #1: network segmentation is the first control auditors look for.

### The building blocks

```
VPC 10.0.0.0/16  (your private slice of AWS, in one region)
│
├── AZ us-east-1a                         ├── AZ us-east-1b
│   ├── public  subnet 10.0.1.0/24       │   ├── public  subnet 10.0.2.0/24
│   └── private subnet 10.0.101.0/24     │   └── private subnet 10.0.102.0/24
│
├── Internet Gateway (IGW)   — VPC's door to the internet (free)
├── NAT Gateway              — lets PRIVATE subnets reach OUT (≈ $0.045/h — costs money!)
└── Route tables             — decide where each subnet's traffic goes
```

- A subnet is **"public"** only because its route table sends `0.0.0.0/0` → IGW.
- A subnet is **"private"** because it has no route to the IGW; outbound goes via NAT
  (or nowhere). Databases and app servers belong here.
- **Two AZs** = surviving a data-center failure; AWS requires ≥2 for load balancers anyway.

The golden architecture you'll see at every company: *load balancers in public subnets,
everything else in private subnets.*

### CIDR quick literacy

`10.0.0.0/16` = 65,536 addresses; `/24` = 256. Terraform's `cidrsubnet()` slices parent ranges:
`cidrsubnet("10.0.0.0/16", 8, 1)` → `10.0.1.0/24`. AWS reserves 5 IPs per subnet.

## 🔬 Lab — Build the classic 2-AZ VPC

> 💰 **Cost note:** VPC/subnets/IGW/route tables are free. The optional NAT Gateway step costs
> ~$0.05/hour — do it, observe it, destroy it.

```bash
mkdir ~/tf-vpc && cd ~/tf-vpc
```

`main.tf` (plus the usual `providers.tf`):

```hcl
locals {
  vpc_cidr = "10.0.0.0/16"
  azs      = slice(data.aws_availability_zones.available.names, 0, 2)
}

data "aws_availability_zones" "available" { state = "available" }

resource "aws_vpc" "main" {
  cidr_block           = local.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = { Name = "course-vpc" }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "course-igw" }
}

# --- Public subnets: one per AZ ---
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(local.vpc_cidr, 8, count.index + 1)   # 10.0.1.0/24, 10.0.2.0/24
  availability_zone       = local.azs[count.index]
  map_public_ip_on_launch = true
  tags = { Name = "public-${local.azs[count.index]}" }
}

# --- Private subnets: one per AZ ---
resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(local.vpc_cidr, 8, count.index + 101)       # 10.0.101.0/24, 10.0.102.0/24
  availability_zone = local.azs[count.index]
  tags = { Name = "private-${local.azs[count.index]}" }
}

# --- Routing: public subnets → IGW ---
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  tags = { Name = "public-rt" }
}

resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

output "vpc_id"             { value = aws_vpc.main.id }
output "public_subnet_ids"  { value = aws_subnet.public[*].id }
output "private_subnet_ids" { value = aws_subnet.private[*].id }
```

```bash
terraform init && terraform apply
```

Open the AWS console → VPC → your VPC → **Resource map**. Trace: which subnets attach to which
route table? Why do the private subnets show the default (local-only) route table?

**Optional — add NAT (then destroy promptly):**

```hcl
resource "aws_eip" "nat" { domain = "vpc" }

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id      # NAT lives IN a public subnet
  tags          = { Name = "course-nat" }
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }
}

resource "aws_route_table_association" "private" {
  count          = 2
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}
```

Apply, inspect the resource map again, then:

```bash
terraform destroy   # don't pay for idle NAT overnight
```

**Keep this code** — Modules 7 and 13 build on it, and in Module 9 you'll refactor it into a
reusable module.

## 🌍 Real world

- This exact topology (multi-AZ, public/private split, NAT) is the AWS Well-Architected baseline;
  you will recognize it in virtually every company's infra repo.
- Real teams rarely hand-roll it forever — they use the community
  [`terraform-aws-modules/vpc/aws`](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest)
  module. You build it by hand *once* so that module's 30 inputs make sense to you.
- Security reviews start at the network: "is the database in a private subnet?" is question #1.
- NAT Gateway data-processing fees are a notorious real-world cost trap (whole blog posts exist
  about $10k NAT bills) — cost-awareness here is a hireable skill.

## ✅ Checkpoint

1. What *exactly* makes a subnet public?
2. Why does a NAT Gateway live in a *public* subnet to serve *private* ones?
3. Why two AZs? What breaks with one?
4. An instance in a private subnet needs to download OS patches. Trace the packet path.

## 📚 References & videos

- 📖 [AWS VPC user guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- 📖 [aws_vpc resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc) · [cidrsubnet function](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet)
- 📖 [terraform-aws-modules/vpc source](https://github.com/terraform-aws-modules/terraform-aws-vpc) — read after building yours
- 🎬 [freeCodeCamp course — VPC + subnet practice project](https://www.youtube.com/watch?v=SLB_c_ayRMo)
- 🎬 [AWS VPC explainers — TechWorld with Nana channel](https://www.youtube.com/@TechWorldwithNana)

➡️ Next: [Module 7 — Compute: EC2](../07-aws-compute-ec2/)
