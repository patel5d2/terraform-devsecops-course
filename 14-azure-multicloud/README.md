# Module 14 — Azure & Multi-Cloud: Your Skills Transfer

## 🎯 Objectives

- Set up the `azurerm` provider and authenticate with the Azure CLI
- Map every AWS concept you know to its Azure equivalent
- Deploy a resource group + VNet + subnet + storage account on Azure
- Understand what's *identical* across clouds (the entire Terraform skill) and what isn't

## 🧠 Concepts

### The big realization

Terraform knowledge is ~80% transferable. Workflow, state, variables, modules, for_each,
CI/CD patterns — **identical**. What changes is the provider's resource vocabulary and each
cloud's mental model. That's why this course taught Terraform deeply on one cloud first.

### AWS → Azure translation table

| Concept | AWS | Azure |
|---|---|---|
| Resource grouping | Tags / accounts | **Resource Groups** (first-class, mandatory) |
| Account boundary | AWS Account | Subscription |
| Network | VPC | VNet |
| Subnet | Subnet | Subnet (but SGs attach *to subnets/NICs*) |
| Firewall | Security Group | Network Security Group (NSG) |
| VM | EC2 instance | Virtual Machine |
| Object storage | S3 bucket | Storage Account + Blob Container |
| Managed Postgres | RDS | Azure Database for PostgreSQL |
| Serverless fn | Lambda | Azure Functions |
| IAM | IAM policies/roles | Entra ID + RBAC role assignments |
| Secrets | SSM/Secrets Manager | Key Vault |
| TF state backend | S3 | Storage Account (`azurerm` backend) |
| CLI auth | `aws configure` | `az login` |

Two structural differences that surprise AWS people:

1. **Everything lives in a Resource Group** — delete the group, everything in it dies. Great for
   labs (one-command cleanup), important for prod (RBAC and lifecycle attach at group level).
2. **Explicitness**: Azure makes you declare things AWS implies (e.g., a VM needs an explicit
   NIC resource; the azurerm provider block requires a `features {}` block).

### Provider setup

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}        # required, even when empty
  # auth comes from `az login` locally; from OIDC/service principal in CI
}
```

## 🔬 Lab — Hello Azure

> 💰 Resource groups, VNets, and a storage account cost ~nothing. Skip the optional VM step or
> destroy it promptly.

**1. Auth:**

```bash
brew install azure-cli
az login                 # browser flow
az account show          # confirm subscription
```

**2. Deploy** (`~/tf-azure/main.tf`):

```hcl
resource "azurerm_resource_group" "lab" {
  name     = "tf-course-lab"
  location = "eastus"
  tags     = { ManagedBy = "terraform" }
}

resource "azurerm_virtual_network" "lab" {
  name                = "lab-vnet"
  resource_group_name = azurerm_resource_group.lab.name
  location            = azurerm_resource_group.lab.location
  address_space       = ["10.50.0.0/16"]
}

resource "azurerm_subnet" "app" {
  name                 = "app"
  resource_group_name  = azurerm_resource_group.lab.name
  virtual_network_name = azurerm_virtual_network.lab.name
  address_prefixes     = ["10.50.1.0/24"]
}

resource "random_string" "sa" {
  length  = 8
  upper   = false
  special = false
}

resource "azurerm_storage_account" "lab" {
  name                     = "tfcourse${random_string.sa.result}"   # lowercase+digits only, globally unique
  resource_group_name      = azurerm_resource_group.lab.name
  location                 = azurerm_resource_group.lab.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

output "resource_group" { value = azurerm_resource_group.lab.name }
```

```bash
terraform init && terraform apply
az resource list --resource-group tf-course-lab --output table
terraform destroy
```

**3. Reflection exercise (the actual lesson):** open your AWS VPC module next to this file and
write the Azure version of its *interface* (variables/outputs only). Notice the module design,
validation, naming, tagging discipline — all carry over unchanged.

**Stretch:** configure an `azurerm` backend (Storage Account + container) mirroring Module 8.

## 🌍 Real world

- Large enterprises are overwhelmingly multi-cloud (often AWS + Azure because of Microsoft 365 /
  Entra ID gravity). "Terraform across both" is precisely what platform teams hire for.
- The azurerm backend + Azure DevOps/GitHub Actions pipeline mirrors everything in Modules 16–17 —
  one mental model, two clouds.
- Multi-cloud rarely means "same app on both"; it means *different workloads on each*, managed
  with one IaC toolchain. Set expectations accordingly in interviews.

## ✅ Checkpoint

1. What's the Azure equivalent of: VPC, S3, IAM role, SSM Parameter Store?
2. What does deleting a resource group do, and why is that both convenient and dangerous?
3. Which of your Terraform skills required *zero* changes to use Azure?
4. Where does the azurerm provider get credentials locally vs in CI?

## 📚 References & videos

- 📖 [azurerm provider docs](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- 📖 [Tutorial: Azure get started](https://developer.hashicorp.com/terraform/tutorials/azure-get-started)
- 📖 [azurerm backend](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- 📖 [freeCodeCamp: Terraform + Azure dev environment](https://www.freecodecamp.org/news/learn-terraform-and-azure-by-building-a-dev-environment/)
- 🎬 [Azure comparisons for AWS users — TechWorld with Nana](https://www.youtube.com/@TechWorldwithNana)

➡️ Next: [Module 15 — Security II: Quality Gates](../15-testing-and-quality-gates/)
