# Day 65 – Terraform Modules: Build Reusable Infrastructure

## Overview

**Goal:** Understand Terraform modules, create reusable custom EC2 and Security Group modules, call the same module multiple times, use an official Terraform Registry VPC module, explore module versioning, inspect module addresses in Terraform state, and apply module best practices.

**Cloud provider:** AWS

**Cloud region:** Asia Pacific (Mumbai) – `ap-south-1`

**Terraform CLI requirement:** `>= 1.5.0`

**AWS provider version:** `6.75.0`

**AWS VPC Registry module version:** `5.21.0`

**Tools:** Terraform CLI, AWS CLI, Terraform Registry, Git Bash, Windows 11

This lab focused on moving from large, monolithic Terraform configurations to reusable infrastructure modules.

Two custom modules were developed:

- `ec2-instance` – creates reusable EC2 instances.
- `security-group` – creates a Security Group with dynamically generated ingress rules.

The same EC2 module was called twice to deploy a Web Server and an API Server.

The hand-written VPC configuration was then replaced with the official `terraform-aws-modules/vpc/aws` Registry module.

Both deployments were successfully tested, verified and destroyed.

All 28 screenshots were verified and copied into the `screenshots/` directory alongside this documentation. Every screenshot reference below uses the verified filename.

---

## Repository structure

The Day 65 Terraform project was maintained separately from the previous Day 62–64 project.

### Terraform working directory

```text
terraform_weekend/
├── terraform-aws-infra/
│   └── ... existing Day 62–64 project
│
├── terraform-modules/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── providers.tf
│   ├── terraform.tfvars
│   ├── .terraform.lock.hcl
│   │
│   └── modules/
│       ├── ec2-instance/
│       │   ├── main.tf
│       │   ├── variables.tf
│       │   ├── outputs.tf
│       │   └── README.md
│       │
│       └── security-group/
│           ├── main.tf
│           ├── variables.tf
│           ├── outputs.tf
│           └── README.md
│
└── screenshots/
    └── day-65/
        ├── 01-terraform-module-project-structure.png
        ├── ...
        └── 28-registry-vpc-final-destroy-and-cleanup.png
```

### Documentation submission directory

```text
2026/
└── day-65/
    ├── day-65-modules.md
    └── screenshots/
        ├── 01-terraform-module-project-structure.png
        ├── ...
        └── 28-registry-vpc-final-destroy-and-cleanup.png
```

The Terraform working directory and documentation submission directory were maintained separately.

The local `terraform.tfvars` file contains the SSH CIDR value and is excluded from Git. Generated `.terraform/` files and Terraform state files are also excluded.

---

## 1. Understand Terraform module structure

A Terraform module is a directory containing Terraform configuration files.

A module can contain:

- `main.tf` – resource and module configurations.
- `variables.tf` – input variables.
- `outputs.tf` – exported values.
- `providers.tf` – provider configuration, usually in the root module.

### Root module

The root module is the main Terraform configuration directory where Terraform commands are executed.

For this lab:

```text
terraform-modules/
```

Commands such as the following were executed from this directory:

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform destroy
```

The root module defines infrastructure and calls other child modules.

### Child module

A child module is a reusable Terraform configuration called by another module.

For this lab:

```text
modules/ec2-instance/
modules/security-group/
```

The root module calls these child modules and passes their required input values.

### Root module versus child module

| Root module | Child module |
|---|---|
| Main Terraform working directory | Reusable Terraform configuration |
| Executes Terraform commands | Called by another module |
| Calls child modules | Receives input variables |
| Can create resources directly | Can create resources or call other modules |
| Consumes outputs from child modules | Exposes outputs to its caller |

**Important:** A directory containing Terraform configuration files is a module. The directory from which Terraform is executed is the root module, while modules called from it are child modules.

### Screenshot – module directory structure

**Screenshot 01 – Terraform module project structure**

![Terraform module project structure](screenshots/01-terraform-module-project-structure.png)

---

## 2. Build a custom EC2 module

The first custom module was created under:

```text
modules/ec2-instance/
├── main.tf
├── variables.tf
└── outputs.tf
```

The purpose of this module is to create reusable EC2 instances without duplicating the same `aws_instance` resource configuration.

### 2.1 Define input variables

File: `modules/ec2-instance/variables.tf`

```hcl
variable "ami_id" {
  description = "AMI ID used to launch the EC2 instance"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}

variable "subnet_id" {
  description = "Subnet where the EC2 instance will be launched"
  type        = string
}

variable "security_group_ids" {
  description = "List of security group IDs attached to the EC2 instance"
  type        = list(string)
}

variable "instance_name" {
  description = "Name tag for the EC2 instance"
  type        = string
}

variable "tags" {
  description = "Additional tags for the EC2 instance"
  type        = map(string)
  default     = {}
}
```

### Understanding the variable types

| Type | Meaning | Example |
|---|---|---|
| `string` | Single text value | `"t2.micro"` |
| `list(string)` | Collection of strings | `["sg-123", "sg-456"]` |
| `map(string)` | Key-value collection with string values | `{Environment = "Dev"}` |

The `security_group_ids` variable uses `list(string)` because an EC2 instance can have multiple Security Groups attached.

The `tags` variable uses `map(string)` because AWS tags are key-value pairs.

The following variables are required inputs:

- `ami_id`
- `subnet_id`
- `security_group_ids`
- `instance_name`

The instance type defaults to `t2.micro`, while additional tags default to an empty map `{}`.

The values for required variables are supplied by the root module when it calls the EC2 module.

### 2.2 Create the EC2 resource

File: `modules/ec2-instance/main.tf`

```hcl
resource "aws_instance" "this" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = var.subnet_id
  vpc_security_group_ids = var.security_group_ids

  tags = merge(var.tags, {
    Name = var.instance_name
  })
}
```

**Important concepts:**

- `var.ami_id` receives the AMI ID passed by the root module.
- `var.instance_type` receives the EC2 instance type.
- `var.subnet_id` receives the target subnet ID.
- `var.security_group_ids` receives a list of Security Group IDs.
- `merge()` combines additional tags with the instance Name tag.

### Understanding merge()

The `merge()` function combines multiple maps into one map.

Example:

```hcl
merge(
  {
    Environment = "Dev"
    Project     = "TerraWeek"
  },
  {
    Name = "terraweek-web"
  }
)
```

Result:

```hcl
{
  Environment = "Dev"
  Project     = "TerraWeek"
  Name        = "terraweek-web"
}
```

When the same key exists in more than one map, the value from the map on the right takes precedence.

This ensures that the module can assign its own instance Name while preserving additional tags supplied by the root module.

### 2.3 Define module outputs

File: `modules/ec2-instance/outputs.tf`

```hcl
output "instance_id" {
  description = "The ID of the EC2 instance"
  value       = aws_instance.this.id
}

output "public_ip" {
  description = "Public IP address of the EC2 instance"
  value       = aws_instance.this.public_ip
}

output "private_ip" {
  description = "Private IP address of the EC2 instance"
  value       = aws_instance.this.private_ip
}
```

Outputs expose useful information from a child module to its caller.

For example, the root module can retrieve the public IP using:

```hcl
module.web_server.public_ip
```

The child module hides its internal resource implementation behind its outputs.

### Screenshots – custom EC2 module

**Screenshot 02 – EC2 module input variables**

![EC2 module variables](screenshots/02-ec2-module-input-variables.png)

**Screenshot 03 – Custom EC2 module resource**

![Custom EC2 resource](screenshots/03-custom-ec2-module-resource.png)

**Screenshot 04 – EC2 module outputs**

![EC2 module outputs](screenshots/04-ec2-module-outputs.png)

---

## 3. Build a custom Security Group module

The second custom module was created under:

```text
modules/security-group/
├── main.tf
├── variables.tf
└── outputs.tf
```

This module creates an AWS Security Group and dynamically generates inbound TCP rules from a list of port numbers.

### 3.1 Define input variables

File: `modules/security-group/variables.tf`

```hcl
variable "vpc_id" {
  description = "VPC ID where the security group will be created"
  type        = string
}

variable "sg_name" {
  description = "Name of the security group"
  type        = string
}

variable "ingress_ports" {
  description = "List of inbound ports allowed by the security group"
  type        = list(number)
  default     = [22, 80]
}

variable "tags" {
  description = "Additional tags for the security group"
  type        = map(string)
  default     = {}
}

variable "ssh_cidr" {
  description = "Public IPv4 CIDR allowed to access SSH"
  type        = string
}
```

The `ingress_ports` variable uses `list(number)` because port numbers are numeric values.

For example:

```hcl
ingress_ports = [22, 80, 443]
```

This list represents:

| Port | Service |
|---:|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

The additional `ssh_cidr` variable was introduced to restrict SSH access to a specific IPv4 CIDR.

### 3.2 Create the Security Group resource

File: `modules/security-group/main.tf`

```hcl
resource "aws_security_group" "this" {
  name        = var.sg_name
  description = "Security group created using a custom Terraform module"
  vpc_id      = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_ports

    content {
      description = "Allow TCP port ${ingress.value}"
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"

      cidr_blocks = ingress.value == 22 ? [var.ssh_cidr] : ["0.0.0.0/0"]
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = merge(var.tags, {
    Name = var.sg_name
  })
}
```

### Understanding dynamic blocks

A dynamic block generates repeated nested blocks from a collection.

Example:

```hcl
dynamic "ingress" {
  for_each = var.ingress_ports

  content {
    from_port = ingress.value
    to_port   = ingress.value
    protocol  = "tcp"
  }
}
```

Suppose the root module passes:

```hcl
ingress_ports = [22, 80, 443]
```

Terraform iterates through the list and generates three ingress blocks.

| Iteration | `ingress.value` | Generated port |
|---|---:|---:|
| 1 | 22 | 22 |
| 2 | 80 | 80 |
| 3 | 443 | 443 |

- `dynamic "ingress"` defines the repeated nested block.
- `for_each` iterates through the collection.
- `ingress.value` retrieves the current item.
- `content {}` defines the configuration of every generated block.

Without the dynamic block, we would need to manually write separate ingress blocks for every port.

### Understanding the ternary operator

The Security Group module uses:

```hcl
cidr_blocks = ingress.value == 22 ? [var.ssh_cidr] : ["0.0.0.0/0"]
```

The ternary operator follows this syntax:

```hcl
condition ? true_value : false_value
```

In this configuration:

- If the current port is `22`, use the supplied SSH CIDR.
- Otherwise, allow traffic from `0.0.0.0/0`.

Therefore:

| Port | Allowed source |
|---:|---|
| 22 | Supplied SSH IPv4 CIDR |
| 80 | `0.0.0.0/0` |
| 443 | `0.0.0.0/0` |

### Egress rule

The egress block allows all outbound IPv4 traffic:

```hcl
egress {
  from_port   = 0
  to_port     = 0
  protocol    = "-1"
  cidr_blocks = ["0.0.0.0/0"]
}
```

The protocol `-1` represents all protocols.

### Tag merging

```hcl
tags = merge(var.tags, {
  Name = var.sg_name
})
```

This combines additional tags with the Security Group Name tag.

### 3.3 Define Security Group output

File: `modules/security-group/outputs.tf`

```hcl
output "sg_id" {
  description = "ID of the created security group"
  value       = aws_security_group.this.id
}
```

The root module can retrieve the Security Group ID using:

```hcl
module.web_sg.sg_id
```

This output is passed to the EC2 module.

### Screenshots – custom Security Group module

**Screenshot 05 – Security Group module input variables**

![Security Group module variables](screenshots/05-security-group-module-input-variables.png)

**Screenshot 06 – Dynamic ingress resource**

![Dynamic Security Group ingress](screenshots/06-security-group-dynamic-ingress-resource.png)

**Screenshot 07 – Security Group module output**

![Security Group output](screenshots/07-security-group-module-output.png)

---

## 4. Configure the root module

The root module was responsible for:

- AWS provider configuration.
- Common tags.
- Initial networking resources.
- Amazon Linux AMI lookup.
- Calling the custom Security Group module.
- Calling the custom EC2 module twice.
- Exposing the public IP addresses of both instances.

### 4.1 Configure the AWS provider

File: `providers.tf`

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

The AWS provider version constraint was `~> 6.0`.

Terraform selected provider version `6.75.0`, which was recorded in `.terraform.lock.hcl`.

### 4.2 Define root input variables

File: `variables.tf`

```hcl
variable "aws_region" {
  description = "AWS region for the infrastructure"
  type        = string
  default     = "ap-south-1"
}

variable "ssh_cidr" {
  description = "Your public IPv4 address in CIDR notation for SSH access"
  type        = string
}
```

### 4.3 Supply the SSH CIDR

A local `terraform.tfvars` file was created in the root module directory.

```hcl
ssh_cidr = "YOUR_PUBLIC_IP/32"
```

The actual public IPv4 address was kept in the local variable file and is not included in this documentation.

The `/32` CIDR restricts the SSH rule to one IPv4 address.

The value flows through the following path:

```text
terraform.tfvars
      |
      v
Root variable: var.ssh_cidr
      |
      v
module.web_sg input: ssh_cidr
      |
      v
Child module variable: var.ssh_cidr
      |
      v
SSH ingress rule
```

The EC2 module does not need the SSH CIDR because it receives the Security Group ID rather than configuring the inbound rules itself.

The `terraform.tfvars` file is excluded from Git.

### 4.4 Create common tags

The root module uses a local value to avoid repeating the same tags throughout the configuration.

```hcl
locals {
  common_tags = {
    Project     = "TerraWeek-Day65"
    Environment = "Dev"
    ManagedBy   = "Terraform"
  }
}
```

The value `local.common_tags` is passed to both custom modules and the VPC Registry module.

### 4.5 Create the initial hand-written VPC

For the first deployment, the root module directly created five networking resources:

1. VPC.
2. Public subnet.
3. Internet Gateway.
4. Public route table.
5. Route table association.

The VPC used CIDR `10.0.0.0/16`, and the public subnet used `10.0.1.0/24`.

The subnet had public IPv4 assignment enabled, and its route table contained a default route through the Internet Gateway.

The initial configuration was used to test the custom EC2 and Security Group modules before replacing the networking configuration with the Registry module.

### 4.6 Find the Amazon Linux AMI

The root module used an AWS data source rather than hardcoding the AMI ID.

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}
```

The AMI ID was accessed using:

```hcl
data.aws_ami.amazon_linux.id
```

This allowed Terraform to find the latest matching Amazon Linux 2023 image from Amazon.

### 4.7 Call the custom Security Group module

The root module called the local Security Group module:

```hcl
module "web_sg" {
  source        = "./modules/security-group"
  vpc_id        = aws_vpc.main.id
  sg_name       = "terraweek-web-sg"
  ingress_ports = [22, 80, 443]
  tags          = local.common_tags
  ssh_cidr      = var.ssh_cidr
}
```

The root module passes the VPC ID and other input values into the Security Group module.

The module returns the created Security Group ID through:

```hcl
module.web_sg.sg_id
```

### 4.8 Call the same EC2 module twice

The custom EC2 module was called twice.

**Web Server:**

```hcl
module "web_server" {
  source             = "./modules/ec2-instance"
  ami_id             = data.aws_ami.amazon_linux.id
  instance_type      = "t2.micro"
  subnet_id          = aws_subnet.public.id
  security_group_ids = [module.web_sg.sg_id]
  instance_name      = "terraweek-web"
  tags               = local.common_tags
}
```

**API Server:**

```hcl
module "api_server" {
  source             = "./modules/ec2-instance"
  ami_id             = data.aws_ami.amazon_linux.id
  instance_type      = "t2.micro"
  subnet_id          = aws_subnet.public.id
  security_group_ids = [module.web_sg.sg_id]
  instance_name      = "terraweek-api"
  tags               = local.common_tags
}
```

Both calls use the same source directory:

```hcl
source = "./modules/ec2-instance"
```

However, their module names and instance Name tags are different.

Terraform identifies the resources using separate module addresses:

```text
module.web_server.aws_instance.this
module.api_server.aws_instance.this
```

There is no resource naming conflict because each module call has its own scope.

The Security Group ID is passed using:

```hcl
security_group_ids = [module.web_sg.sg_id]
```

Square brackets create a list containing the Security Group ID, matching the `list(string)` input expected by the EC2 module.

### 4.9 Define root outputs

File: `outputs.tf`

```hcl
output "web_server_ip" {
  description = "Public IP of the web server"
  value       = module.web_server.public_ip
}

output "api_server_ip" {
  description = "Public IP of the API server"
  value       = module.api_server.public_ip
}
```

The root module retrieves the public IP addresses through the child module outputs.

The output reference follows this structure:

```text
module.<module_call_name>.<child_module_output>
```

### Screenshots – root module configuration

**Screenshot 08 – Root provider and variables**

![Root provider and variables](screenshots/08-root-provider-and-variables.png)

**Screenshot 09 – Handwritten VPC configuration**

![Handwritten VPC](screenshots/09-root-module-handwritten-vpc.png)

**Screenshot 10 – AMI data source and Security Group module**

![AMI data source and Security Group module](screenshots/10-root-ami-data-source-and-security-group-module.png)

**Screenshot 11 – Two EC2 module calls**

![Two EC2 module calls](screenshots/11-root-module-two-ec2-module-calls.png)

**Screenshot 12 – Root module outputs**

![Root module outputs](screenshots/12-root-module-outputs.png)

---

## 5. Initialize, validate and deploy the custom modules

### 5.1 Initialize Terraform

The root working directory was:

```bash
cd /c/terraform_weekend/terraform-modules
```

The configuration was initialized:

```bash
terraform init
```

Terraform initialized three module calls:

```text
- web_server in modules/ec2-instance
- api_server in modules/ec2-instance
- web_sg in modules/security-group
```

The AWS provider was installed at version `6.75.0`.

The provider lock file `.terraform.lock.hcl` was created.

### 5.2 Format and validate

```bash
terraform fmt -check -recursive
terraform validate
```

Validation completed successfully:

```text
Success! The configuration is valid.
```

### 5.3 Review the initial plan

```bash
terraform plan
```

The plan showed:

```text
Plan: 8 to add, 0 to change, 0 to destroy.
```

The eight resources were:

| Resource | Count |
|---|---:|
| VPC | 1 |
| Public subnet | 1 |
| Internet Gateway | 1 |
| Route table | 1 |
| Route table association | 1 |
| Custom Security Group | 1 |
| Web EC2 instance | 1 |
| API EC2 instance | 1 |
| **Total** | **8** |

The AMI lookup was a data source and was not counted as a managed resource.

The plan confirmed:

- Both EC2 instances used the same Amazon Linux AMI.
- Both used instance type `t2.micro`.
- Both used the same subnet.
- Both used the same Security Group.
- The Name tags were different.

The Security Group plan showed the expected three ingress rules and an outbound rule allowing all IPv4 traffic.

SSH was restricted to the supplied `/32` CIDR.

### 5.4 Apply the configuration

```bash
terraform apply
```

The deployment completed successfully:

```text
Apply complete! Resources: 8 added, 0 changed, 0 destroyed.
```

The resulting output values were:

| Output | Public IP |
|---|---|
| `web_server_ip` | `35.154.58.2` |
| `api_server_ip` | `15.207.51.74` |

### 5.5 Verify the EC2 instances

```bash
terraform state list
```

Important resource addresses:

```text
module.web_server.aws_instance.this
module.api_server.aws_instance.this
module.web_sg.aws_security_group.this
```

AWS CLI verification:

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Project,Values=TerraWeek-Day65" \
  --region ap-south-1 \
  --query "Reservations[].Instances[].[Tags[?Key=='Name']|[0].Value,InstanceId,State.Name,InstanceType,PublicIpAddress,SecurityGroups[0].GroupId]" \
  --output table
```

Both instances were running and had the same Security Group ID.

| Instance | Instance type | State |
|---|---|---|
| `terraweek-web` | `t2.micro` | running |
| `terraweek-api` | `t2.micro` | running |

Both used Security Group:

```text
sg-0bedc1d747d6165ed
```

### Screenshots – custom module deployment

**Screenshot 13 – Terraform initialization**

![Terraform custom modules initialization](screenshots/13-terraform-init-custom-modules.png)

**Screenshot 14 – Configuration validation**

![Terraform configuration validation](screenshots/14-terraform-configuration-validation.png)

**Screenshot 15 – Custom modules Terraform plan**

![Custom modules Terraform plan](screenshots/15-custom-modules-terraform-plan.png)

**Screenshot 16 – Custom modules apply complete**

![Custom modules apply complete](screenshots/16-custom-modules-terraform-apply-complete.png)

**Screenshot 17 – Two running EC2 instances**

![Two EC2 instances running with shared Security Group](screenshots/17-two-ec2-instances-running-shared-sg.png)

### 5.6 Destroy the initial deployment

After verifying the initial custom module deployment, the resources were destroyed before moving to the Registry VPC module.

```bash
terraform destroy
```

The cleanup completed successfully:

```text
Destroy complete! Resources: 8 destroyed.
```

The following command returned no managed resource addresses:

```bash
terraform state list
```

### Screenshot – initial deployment cleanup

**Screenshot 18 – Handwritten VPC deployment destroyed**

![Initial deployment cleanup](screenshots/18-handwritten-vpc-deployment-destroyed.png)

---

## 6. Use the official Terraform Registry VPC module

Instead of managing every networking resource directly, the hand-written VPC configuration was replaced with the official public Registry module.

**Registry source:**

`terraform-aws-modules/vpc/aws`

**Registry page:**

https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws

The configured version constraint was:

```hcl
version = "~> 5.0"
```

### 6.1 Understand the version constraint

The `~> 5.0` constraint permits compatible 5.x versions, but does not permit version 6.0.0 or later.

Terraform selected module version:

```text
5.21.0
```

### 6.2 Replace the handwritten VPC resources

The five hand-written networking resources were removed from the root configuration:

- `aws_vpc.main`
- `aws_subnet.public`
- `aws_internet_gateway.igw`
- `aws_route_table.public`
- `aws_route_table_association.public_association`

They were replaced by the following module configuration:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "terraweek-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["ap-south-1a", "ap-south-1b"]
  private_subnets = ["10.0.3.0/24", "10.0.4.0/24"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]

  enable_nat_gateway      = false
  enable_vpn_gateway      = false
  enable_dns_hostnames    = true
  map_public_ip_on_launch = true

  tags = local.common_tags
}
```

The module creates:

- One VPC.
- Two public subnets.
- Two private subnets.
- Internet Gateway.
- Public and private route tables.
- Route table associations.
- Default network ACL management.
- Default route table management.
- Default Security Group management.
- Public Internet Gateway route.

NAT Gateway and VPN Gateway creation were disabled.

Public IP assignment was explicitly enabled using:

```hcl
map_public_ip_on_launch = true
```

This is important because our EC2 instances are deployed into public subnets and require public IPv4 addresses for internet connectivity.

### 6.3 Update custom module references

Previously, the custom Security Group module received the VPC ID from a directly defined resource:

```hcl
vpc_id = aws_vpc.main.id
```

After introducing the Registry module, the value became:

```hcl
vpc_id = module.vpc.vpc_id
```

The Web Server was configured to use the first public subnet:

```hcl
subnet_id = module.vpc.public_subnets[0]
```

The API Server was configured to use the second public subnet:

```hcl
subnet_id = module.vpc.public_subnets[1]
```

The output `public_subnets` is a list of subnet IDs.

The `[0]` index selects the first subnet, while `[1]` selects the second.

### 6.4 Final root main.tf

The complete final root configuration was:

```hcl
locals {
  common_tags = {
    Project     = "TerraWeek-Day65"
    Environment = "Dev"
    ManagedBy   = "Terraform"
  }
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "terraweek-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["ap-south-1a", "ap-south-1b"]
  private_subnets = ["10.0.3.0/24", "10.0.4.0/24"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]

  enable_nat_gateway      = false
  enable_vpn_gateway      = false
  enable_dns_hostnames    = true
  map_public_ip_on_launch = true

  tags = local.common_tags
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

module "web_sg" {
  source        = "./modules/security-group"
  vpc_id        = module.vpc.vpc_id
  sg_name       = "terraweek-web-sg"
  ingress_ports = [22, 80, 443]
  tags          = local.common_tags
  ssh_cidr      = var.ssh_cidr
}

module "web_server" {
  source             = "./modules/ec2-instance"
  ami_id             = data.aws_ami.amazon_linux.id
  instance_type      = "t2.micro"
  subnet_id          = module.vpc.public_subnets[0]
  security_group_ids = [module.web_sg.sg_id]
  instance_name      = "terraweek-web"
  tags               = local.common_tags
}

module "api_server" {
  source             = "./modules/ec2-instance"
  ami_id             = data.aws_ami.amazon_linux.id
  instance_type      = "t2.micro"
  subnet_id          = module.vpc.public_subnets[1]
  security_group_ids = [module.web_sg.sg_id]
  instance_name      = "terraweek-api"
  tags               = local.common_tags
}
```

### 6.5 Initialize the Registry module

After adding the Registry module source, Terraform was initialized again:

```bash
terraform init
```

The output confirmed:

```text
Downloading registry.terraform.io/terraform-aws-modules/vpc/aws 5.21.0 for vpc...
- vpc in .terraform/modules/vpc
```

The provider version `6.75.0` was reused from the existing dependency lock file.

### 6.6 Understand where Registry modules are downloaded

Terraform downloads Registry modules into:

```text
.terraform/modules/
```

The downloaded VPC module was located at:

```text
.terraform/modules/vpc/
```

Terraform also maintained module metadata in:

```text
.terraform/modules/modules.json
```

The metadata identified:

- Module call name: `vpc`
- Source: `registry.terraform.io/terraform-aws-modules/vpc/aws`
- Selected version: `5.21.0`
- Download location: `.terraform/modules/vpc`

Local modules remain in their original source directories:

```text
modules/ec2-instance/
modules/security-group/
```

The `.terraform/` directory is generated locally and should not be committed.

### 6.7 Validate and review the Registry plan

```bash
terraform fmt -check -recursive
terraform validate
terraform plan
```

Validation succeeded:

```text
Success! The configuration is valid.
```

The final plan showed:

```text
Plan: 20 to add, 0 to change, 0 to destroy.
```

The two public subnets showed:

```hcl
map_public_ip_on_launch = true
```

The two private subnets showed:

```hcl
map_public_ip_on_launch = false
```

This ensured public IP assignment was enabled only for the public subnets.

### 6.8 Handwritten VPC versus Registry VPC comparison

The original hand-written VPC configuration managed five networking resources.

The Registry VPC module's plan showed 17 managed networking resource addresses.

| Networking resource | Handwritten configuration | Registry module |
|---|---:|---:|
| VPC | 1 | 1 |
| Public subnets | 1 | 2 |
| Private subnets | 0 | 2 |
| Internet Gateway | 1 | 1 |
| Public route table | 1 | 1 |
| Private route tables | 0 | 2 |
| Route table associations | 1 | 4 |
| Public Internet Gateway route | Included in route table | 1 separate resource |
| Default network ACL management | 0 | 1 |
| Default route table management | 0 | 1 |
| Default Security Group management | 0 | 1 |
| **Total managed resources** | **5** | **17** |

The Registry module managed more supporting networking components than the basic hand-written configuration.

The complete deployment plan was:

| Component | Resource count |
|---|---:|
| Registry VPC module | 17 |
| Custom EC2 modules | 2 |
| Custom Security Group module | 1 |
| **Total** | **20** |

The AMI data source was not counted as a managed resource.

### Screenshots – Registry VPC module

**Screenshot 19 – Registry VPC module configuration**

![Registry VPC module configuration](screenshots/19-registry-vpc-module-configuration.png)

**Screenshot 20 – Terraform Registry module downloaded**

![Registry module download](screenshots/20-terraform-registry-vpc-module-downloaded.png)

**Screenshot 21 – Registry VPC configuration validation**

![Registry VPC validation](screenshots/21-registry-vpc-configuration-validation.png)

**Screenshot 22 – Registry VPC Terraform plan**

![Registry VPC plan](screenshots/22-registry-vpc-terraform-plan.png)

---

## 7. Deploy and verify the Registry VPC architecture

### 7.1 Apply the Registry VPC configuration

```bash
terraform apply
```

The apply completed successfully:

```text
Apply complete! Resources: 20 added, 0 changed, 0 destroyed.
```

The output values were:

| Output | Public IP |
|---|---|
| `web_server_ip` | `65.2.151.235` |
| `api_server_ip` | `16.4.140.223` |

### 7.2 Verify Terraform state

```bash
terraform state list
```

The state contained module addresses such as:

```text
module.api_server.aws_instance.this

module.vpc.aws_default_network_acl.this[0]
module.vpc.aws_default_route_table.default[0]
module.vpc.aws_default_security_group.this[0]
module.vpc.aws_internet_gateway.this[0]
module.vpc.aws_route.public_internet_gateway[0]

module.vpc.aws_route_table.private[0]
module.vpc.aws_route_table.private[1]
module.vpc.aws_route_table.public[0]

module.vpc.aws_route_table_association.private[0]
module.vpc.aws_route_table_association.private[1]
module.vpc.aws_route_table_association.public[0]
module.vpc.aws_route_table_association.public[1]

module.vpc.aws_subnet.private[0]
module.vpc.aws_subnet.private[1]
module.vpc.aws_subnet.public[0]
module.vpc.aws_subnet.public[1]

module.vpc.aws_vpc.this[0]

module.web_server.aws_instance.this
module.web_sg.aws_security_group.this
```

There were 20 managed resource addresses and one data source address.

### 7.3 Verify both EC2 instances

The instances were deployed into separate public subnets and Availability Zones.

AWS CLI command:

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Project,Values=TerraWeek-Day65" \
  --region ap-south-1 \
  --query "Reservations[].Instances[].[Tags[?Key=='Name']|[0].Value,InstanceId,State.Name,Placement.AvailabilityZone,SubnetId,PublicIpAddress,SecurityGroups[0].GroupId]" \
  --output table
```

The two new instances were verified:

| Attribute | Web Server | API Server |
|---|---|---|
| Name | `terraweek-web` | `terraweek-api` |
| Instance ID | `i-0ff870efe10378322` | `i-0f8437efb5564dac9` |
| State | running | running |
| Instance type | `t2.micro` | `t2.micro` |
| Availability Zone | `ap-south-1a` | `ap-south-1b` |
| Private IP | `10.0.1.5` | `10.0.2.36` |
| Public IP | `65.2.151.235` | `16.4.140.223` |
| Security Group | Same shared Security Group | Same shared Security Group |

Both instances used:

```text
sg-0cf9c307b38ae6e0c
```

This verified that:

- The same custom EC2 module created two separate instances.
- Different module calls supplied different instance names and subnet IDs.
- The same custom Security Group module output was passed to both EC2 instances.
- The instances were distributed across two Availability Zones.

AWS also returned two old terminated instances from the first deployment in its historical instance listing. Those old instances were not part of the current Terraform state or running infrastructure.

### 7.4 Inspect individual module resources

The Web Server was inspected using:

```bash
terraform state show module.web_server.aws_instance.this
```

The API Server was inspected using:

```bash
terraform state show module.api_server.aws_instance.this
```

The state showed their separate instance IDs, Availability Zones, subnet IDs, public IP addresses, private IP addresses and shared Security Group ID.

### Screenshots – Registry VPC deployment and verification

**Screenshot 23 – Registry VPC apply complete**

![Registry VPC apply complete](screenshots/23-registry-vpc-terraform-apply-complete.png)

**Screenshot 24 – Two EC2 instances verified in separate Availability Zones**

![Registry VPC EC2 verification](screenshots/24-registry-vpc-two-ec2-instances-verified.png)

---

## 8. Module versioning and upgrades

Terraform modules can use version constraints to control which module versions are acceptable.

The Registry VPC module used:

```hcl
version = "~> 5.0"
```

Terraform selected version `5.21.0`.

### Common module version constraints

| Constraint | Meaning |
|---|---|
| `"5.1.0"` | Exact version 5.1.0 |
| `"~> 5.0"` | Compatible 5.x versions below 6.0 |
| `">= 5.0, < 6.0"` | Any version from 5.0 up to, but excluding, 6.0 |

### Inspect the selected version

```bash
cat .terraform/modules/modules.json
```

The module metadata showed:

```json
{
  "Key": "vpc",
  "Source": "registry.terraform.io/terraform-aws-modules/vpc/aws",
  "Version": "5.21.0",
  "Dir": ".terraform/modules/vpc"
}
```

### Upgrade module dependencies

```bash
terraform init -upgrade
```

This command checks for newer versions permitted by the current version constraints and upgrades eligible dependencies.

During this lab, Terraform checked the VPC module and retained version `5.21.0`.

The AWS provider remained at `6.75.0`.

The initialization completed successfully.

**Important:** `terraform init -upgrade` does not mean that Terraform must upgrade every dependency. It selects versions that satisfy the declared constraints.

### Screenshot – module versioning

**Screenshot 25 – Terraform module version and upgrade**

![Module version and upgrade](screenshots/25-terraform-module-version-and-upgrade.png)

---

## 9. Inspect module addresses in Terraform state

One important benefit of Terraform modules is that resources are organized under module-specific addresses.

The state was inspected using:

```bash
terraform state list
```

Examples:

| State address | Meaning |
|---|---|
| `module.vpc.aws_vpc.this[0]` | VPC managed by Registry module |
| `module.vpc.aws_subnet.public[0]` | First public subnet |
| `module.vpc.aws_subnet.public[1]` | Second public subnet |
| `module.web_sg.aws_security_group.this` | Custom Security Group resource |
| `module.web_server.aws_instance.this` | Web EC2 instance |
| `module.api_server.aws_instance.this` | API EC2 instance |

### Understand the module address

Consider:

```text
module.web_server.aws_instance.this
```

Breaking it down:

- `module.web_server` – the root module's child module call name.
- `aws_instance` – the AWS resource type.
- `this` – the resource name inside the child module.

The API Server has its own separate address:

```text
module.api_server.aws_instance.this
```

The same child module source can therefore be called multiple times without resource address conflicts.

### Inspect individual resources

```bash
terraform state show module.web_server.aws_instance.this

terraform state show module.api_server.aws_instance.this
```

The commands displayed the complete state attributes for each instance.

### Screenshot – Terraform state addresses

**Screenshot 26 – Terraform state module addresses**

![Terraform state module addresses](screenshots/26-terraform-state-module-addresses.png)

---

## 10. Custom module documentation

Each custom module was given its own README file.

The final module structure was:

```text
modules/
├── ec2-instance/
│   ├── README.md
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
└── security-group/
    ├── README.md
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

### EC2 module README

The EC2 module README documents:

- Module purpose.
- Input variable names and types.
- Required and default values.
- Available outputs.
- Example module usage.

### Security Group module README

The Security Group module README documents:

- Module purpose.
- Input variable names and types.
- Ingress port configuration.
- SSH CIDR restriction.
- Security Group ID output.
- Example module usage.

README files make custom modules easier for other engineers to understand and reuse without having to inspect every internal Terraform resource.

### Screenshot – custom module documentation

**Screenshot 27 – Custom module README documentation**

![Custom module README files](screenshots/27-custom-module-readme-documentation.png)

---

## 11. Five Terraform module best practices

### 1. Always pin Registry module versions

Use explicit version constraints for public Registry modules.

Example:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
}
```

Version constraints help prevent unexpected module upgrades and make dependency changes easier to control.

### 2. Keep modules focused

Each module should handle one main responsibility.

Examples:

- EC2 module – creates EC2 instances.
- Security Group module – creates Security Groups.
- VPC module – manages networking resources.

Focused modules are easier to test, maintain and reuse.

### 3. Use input variables instead of hardcoding values

Use variables for configuration values that may change between environments.

Examples:

```hcl
variable "instance_type" {
  type    = string
  default = "t2.micro"
}
```

The same module can then create different instance types without duplicating resource definitions.

### 4. Define outputs for useful resource information

Outputs allow other modules and the root module to access information created inside a child module.

Example:

```hcl
output "sg_id" {
  value = aws_security_group.this.id
}
```

The caller can reference:

```hcl
module.web_sg.sg_id
```

### 5. Add a README.md to every custom module

Every module should explain:

- Its purpose.
- Required input variables.
- Optional input variables and defaults.
- Available outputs.
- How to call the module.

Good documentation makes modules easier to share and maintain across teams.

---

## 12. Final cleanup

After completing the module versioning, state inspection and documentation exercises, the Registry VPC deployment was destroyed.

Command:

```bash
terraform destroy
```

The destroy operation completed successfully:

```text
Destroy complete! Resources: 20 destroyed.
```

All 20 managed infrastructure resources were destroyed, including:

- Two EC2 instances.
- Custom Security Group.
- Registry VPC.
- Two public subnets.
- Two private subnets.
- Internet Gateway.
- Route tables.
- Route table associations.
- Default networking resources managed by the Registry module.

### Verify Terraform state cleanup

```bash
terraform state list
```

The command returned no managed resource addresses.

The AMI data source was a data-only reference and was not an active managed infrastructure resource.

### Verify no running Day 65 instances remain

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Project,Values=TerraWeek-Day65" "Name=instance-state-name,Values=running" \
  --region ap-south-1 \
  --query "Reservations[].Instances[].[InstanceId,State.Name]" \
  --output table
```

The command returned no running instances for the Day 65 project.

### Screenshots – final cleanup

**Screenshot 28 – Registry VPC final destroy and cleanup**

![Registry VPC final cleanup](screenshots/28-registry-vpc-final-destroy-and-cleanup.png)

---

## 13. Key learnings and interview revision

### What is a Terraform module?

A module is a collection of Terraform configuration files grouped into a directory. It allows infrastructure code to be reused and organized.

### What is the difference between a root module and a child module?

The root module is where Terraform commands are executed. Child modules are reusable configurations called by the root module or another module.

### Why do we use modules?

Modules reduce duplicate code, improve organization, allow reuse and make large Terraform configurations easier to maintain.

### How do you call a local module?

```hcl
module "web_server" {
  source = "./modules/ec2-instance"
}
```

### How do you call a public Registry module?

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
}
```

### How do you access a child module output?

```hcl
module.web_server.public_ip
```

### What is the difference between `list(string)` and `map(string)`?

- `list(string)` stores an ordered collection of string values.
- `map(string)` stores key-value pairs whose values are strings.

### What is `merge()`?

`merge()` combines two or more maps into one map.

### What is a dynamic block?

A dynamic block generates repeated nested configuration blocks from a collection.

### What is `ingress.value`?

It represents the current element being processed by the dynamic block's iteration.

### What is the purpose of `for_each`?

`for_each` iterates over a collection and is used to create repeated instances or nested blocks.

### What is a ternary operator?

A ternary operator evaluates a condition and returns one of two values.

Syntax:

```hcl
condition ? true_value : false_value
```

### Where are Registry modules downloaded?

Terraform downloads Registry modules into:

```text
.terraform/modules/
```

### How can you inspect module resources in Terraform state?

```bash
terraform state list
```

The module prefix identifies which module call owns each resource.

### How do you upgrade module dependencies?

```bash
terraform init -upgrade
```

This checks for newer versions permitted by the declared version constraints.

---

## 14. Final lab summary

| Exercise | Result |
|---|---|
| Created root and child module structure | Completed |
| Built reusable EC2 module | Completed |
| Built reusable Security Group module | Completed |
| Used `list(number)` for ingress ports | Completed |
| Used dynamic ingress blocks and `for_each` | Completed |
| Used ternary operator for SSH CIDR selection | Completed |
| Used `merge()` for resource tags | Completed |
| Called the EC2 module twice | Completed |
| Created initial infrastructure using a handwritten VPC | Completed |
| Replaced handwritten VPC with Registry module | Completed |
| Downloaded and inspected Registry module | Completed |
| Tested module versioning and `init -upgrade` | Completed |
| Inspected module addresses in Terraform state | Completed |
| Added README files to custom modules | Completed |
| Applied and verified both deployments | Completed |
| Destroyed all Day 65 infrastructure | Completed |
| Created 28 verified screenshots | Completed |

### Final resource comparison

| Deployment | Resources created | Resources destroyed |
|---|---:|---:|
| Handwritten VPC + custom modules | 8 | 8 |
| Registry VPC + custom modules | 20 | 20 |

Both deployments were successfully destroyed.

The Day 65 AWS infrastructure was cleaned up, and no Day 65 EC2 instances remained running.

---

## Conclusion

Day 65 helped me understand how Terraform modules make infrastructure code reusable and easier to maintain.

I created two custom modules from scratch:

- An EC2 module that can be called multiple times with different inputs.
- A Security Group module that generates ingress rules dynamically using `list(number)`, `for_each`, and the ternary operator.

I also used the official Terraform Registry VPC module and compared its networking resources with my original handwritten configuration.

The most important lesson was understanding how modules communicate through input variables and outputs, and how multiple module calls can reuse the same resource configuration.

**Day 65 completed – Terraform Modules: Build Reusable Infrastructure.**