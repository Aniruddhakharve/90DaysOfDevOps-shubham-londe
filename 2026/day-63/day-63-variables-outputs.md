# Day 63 – Terraform Variables, Outputs, Data Sources and Expressions

## Overview

**Goal:** Parameterize Terraform configuration using input variables, use separate variable files for different environments, retrieve resource information through outputs, dynamically discover AWS resources using data sources, simplify configuration with locals, and practise Terraform functions and conditional expressions.

**Cloud region:** AWS Asia Pacific (Mumbai) – `ap-south-1`  
**Terraform provider:** `hashicorp/aws`  
**Version constraint:** `~> 5.0`  
**Provider version installed:** `5.100.0`  
**Instance type (Dev):** `t2.micro`  
**Instance type (Prod):** `t3.small`  
**Tools:** Terraform CLI, AWS CLI, Git Bash, Windows 11

All available screenshots are stored in the `screenshots/` directory beside this Markdown file. The image paths are relative so they render correctly on GitHub. Three data-source configuration screenshots (08–10) were not captured during the lab; those steps are documented without image embeds.

## Repository structure

```text
2026/
└── day-63/
    ├── day-63-variables-outputs.md
    └── screenshots/
        ├── 01-required-project-name-prompt.png
        ├── 02-parameterized-terraform-plan.png
        ├── ...
        └── 19-terraform-state-empty.png
```

The Terraform working directory was maintained separately in my `terraform_weekend` repository:

```text
terraform-aws-infra/
├── providers.tf
├── variables.tf
├── main.tf
├── outputs.tf
├── data-sources.tf
├── locals.tf
├── terraform.tfvars
├── prod.tfvars
└── .terraform.lock.hcl
```

The documentation and screenshots are maintained in the 90 Days of DevOps repository.

---

## 1. Parameterize the Terraform configuration using variables

I started by replacing hardcoded configuration values with Terraform input variables.

Instead of repeating values such as the AWS region, VPC CIDR, subnet CIDR and EC2 instance type directly inside resource blocks, I created reusable variables in `variables.tf`.

### `variables.tf`

The main variables created for this lab were:

| Variable | Type | Default / Value | Purpose |
|---|---|---|---|
| `region` | string | `ap-south-1` | AWS deployment region |
| `vpc_cidr` | string | `10.0.0.0/16` | VPC CIDR block |
| `subnet_cidr` | string | `10.0.1.0/24` | Public subnet CIDR |
| `instance_type` | string | `t2.micro` | EC2 instance type |
| `project_name` | string | Required | Project name |
| `environment` | string | `dev` | Deployment environment |
| `allowed_ports` | list(number) | `[22, 80, 443]` | Allowed inbound TCP ports |
| `extra_tags` | map(string) | `{}` | Additional custom resource tags |
| `ssh_cidr` | string | Current public IP `/32` | Restricts SSH access |
| `public_cidr` | string | `0.0.0.0/0` | Public internet CIDR |

I also declared the required AWS provider in `providers.tf` and configured the provider region using the variable:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.region
}
```

### Understanding variable references

For example:

```hcl
cidr_block = var.vpc_cidr
```

Here, `var.vpc_cidr` references the value assigned to the `vpc_cidr` input variable.

I also used string interpolation to create resource names dynamically:

```hcl
Name = "${var.project_name}-${var.environment}-vpc"
```

With the project name `terraweek` and environment `dev`, Terraform generates:

```text
terraweek-dev-vpc
```

### Required variables

I intentionally left `project_name` without a default value.

When I initially ran:

```bash
terraform plan
```

Terraform prompted me to provide the missing project name. I entered:

```text
terraweek
```

The plan then generated the expected resource names and showed:

```text
Plan: 12 to add, 0 to change, 0 to destroy.
```

This demonstrated the difference between required variables and variables with default values.

### Screenshots – variable configuration

**Screenshot 01 – Required project name prompt**

![Required project name prompt](screenshots/01-required-project-name-prompt.png)

**Screenshot 02 – Parameterized Terraform plan**

![Parameterized Terraform plan](screenshots/02-parameterized-terraform-plan.png)

---

## 2. Environment-specific variable files and variable precedence

I created separate variable files to manage different environments without modifying the main Terraform configuration.

### Development environment – `terraform.tfvars`

```hcl
project_name  = "terraweek"
environment   = "dev"
instance_type = "t2.micro"
```

Terraform automatically loads `terraform.tfvars` when running commands from the working directory.

I ran:

```bash
terraform plan
```

Terraform used the development values without asking me to enter the project name.

### Production environment – `prod.tfvars`

I created another file for production:

```hcl
project_name  = "terraweek"
environment   = "prod"
instance_type = "t3.small"

vpc_cidr    = "10.1.0.0/16"
subnet_cidr = "10.1.1.0/24"
```

To use these production values, I ran:

```bash
terraform plan -var-file="prod.tfvars"
```

The plan confirmed:

- Environment: `prod`
- Instance type: `t3.small`
- VPC CIDR: `10.1.0.0/16`
- Subnet CIDR: `10.1.1.0/24`
- Resource names: `terraweek-prod-*`

The development and production environments therefore used the same Terraform configuration with different input values.

### Override a variable using the CLI

I tested a command-line override:

```bash
terraform plan -var="instance_type=t2.nano"
```

The EC2 instance type changed to:

```text
instance_type = "t2.nano"
```

The remaining development configuration values stayed unchanged.

This demonstrated how a command-line variable can override a value supplied through `terraform.tfvars`.

### Test the `TF_VAR_*` environment variable

I exported an environment variable:

```bash
export TF_VAR_environment="staging"

echo "$TF_VAR_environment"
```

Output:

```text
staging
```

Then I ran:

```bash
terraform plan
```

Terraform still used:

```text
Environment = "dev"
Name        = "terraweek-dev-server"
```

This happened because the automatically loaded `terraform.tfvars` file has higher precedence than the `TF_VAR_*` environment variable.

After the test, I removed the environment variable:

```bash
unset TF_VAR_environment
echo "$TF_VAR_environment"
```

The output was empty, confirming that it had been unset.

### Terraform variable precedence

The practical tests demonstrated the following precedence, from lower to higher priority:

| Priority | Variable source |
|---:|---|
| 1 | Variable default values |
| 2 | `TF_VAR_*` environment variables |
| 3 | `terraform.tfvars` |
| 4 | `terraform.tfvars.json` |
| 5 | `*.auto.tfvars` and `*.auto.tfvars.json` files |
| 6 | CLI `-var` and `-var-file` arguments |

When multiple CLI variable arguments are supplied, later arguments take precedence over earlier ones.

### Screenshots – environment variables

**Screenshot 03 – Production variable file plan**

![Production variable file plan](screenshots/03-production-tfvars-plan.png)

**Screenshot 04 – CLI variable override**

![CLI variable override](screenshots/04-cli-variable-override.png)

**Screenshot 05 – TF_VAR environment variable precedence**

![TF_VAR environment variable precedence](screenshots/05-tf-var-environment-precedence.png)

---

## 3. Define and retrieve Terraform outputs

Terraform outputs allow us to display useful information about deployed resources.

Instead of manually searching for resource IDs and network information in the AWS Console, we can retrieve those values directly through Terraform.

I created a separate file named `outputs.tf`.

### `outputs.tf`

```hcl
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}

output "subnet_id" {
  description = "ID of the public subnet"
  value       = aws_subnet.public.id
}

output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.main.id
}

output "instance_public_ip" {
  description = "Public IP address of the EC2 instance"
  value       = aws_instance.main.public_ip
}

output "instance_public_dns" {
  description = "Public DNS name of the EC2 instance"
  value       = aws_instance.main.public_dns
}

output "security_group_id" {
  description = "ID of the security group"
  value       = aws_security_group.main.id
}
```

### Validate the output configuration

I ran:

```bash
terraform fmt
terraform validate
terraform plan
```

Terraform validated the configuration successfully.

The plan displayed the six configured outputs:

```text
Changes to Outputs:
  + instance_id         = (known after apply)
  + instance_public_dns = (known after apply)
  + instance_public_ip  = (known after apply)
  + security_group_id   = (known after apply)
  + subnet_id           = (known after apply)
  + vpc_id              = (known after apply)
```

The values were shown as `(known after apply)` because the resources had not yet been created.

### Screenshots – Terraform outputs

**Screenshot 06 – Terraform outputs configuration**

![Terraform outputs configuration](screenshots/06-terraform-outputs-configuration.png)

**Screenshot 07 – Terraform outputs plan preview**

![Terraform outputs plan preview](screenshots/07-terraform-outputs-plan-preview.png)

---

## 4. Retrieve AWS information dynamically using data sources

A Terraform resource block creates or manages infrastructure.

A Terraform data source retrieves information about an existing object or service without creating that object.

For this task, I used two AWS data sources:

1. `aws_ami` – to retrieve the latest matching Amazon Linux AMI.
2. `aws_availability_zones` – to retrieve available Availability Zones in the configured AWS region.

### Amazon Linux 2 and Amazon Linux 2023

The original task example used Amazon Linux 2.

For this implementation, I used Amazon Linux 2023 instead because Amazon Linux 2 had reached the end of its support lifecycle.

This allowed the lab to use a current Amazon Linux AMI rather than relying on an older image.

### `data-sources.tf`

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-kernel-*-x86_64"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  filter {
    name   = "root-device-type"
    values = ["ebs"]
  }

  filter {
    name   = "state"
    values = ["available"]
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}
```

### Understanding the AMI data source

| Argument | Purpose |
|---|---|
| `owners` | Restricts the search to Amazon-owned AMIs |
| `most_recent` | Selects the newest matching image |
| `filter` | Narrows the AMI search |
| `architecture` | Selects x86_64 architecture |
| `virtualization-type` | Selects HVM images |
| `root-device-type` | Selects EBS-backed images |
| `state` | Selects available AMIs |

I used an EBS-backed AMI filter rather than the older task's `gp2` root-volume filter. The root EBS volume type is a separate setting.

### Reference the data sources in `main.tf`

For the public subnet, I replaced a hardcoded Availability Zone with:

```hcl
availability_zone = data.aws_availability_zones.available.names[0]
```

For the EC2 instance, I replaced the hardcoded AMI ID with:

```hcl
ami = data.aws_ami.amazon_linux.id
```

Terraform now retrieves these values dynamically.

### Verify the data-source lookups

I ran:

```bash
terraform fmt
terraform validate
terraform plan
```

Both data sources were successfully read:

```text
data.aws_availability_zones.available: Read complete after 1s [id=ap-south-1]

data.aws_ami.amazon_linux: Read complete after 1s [id=ami-03e774e57598ff6d2]
```

The retrieved values were:

| Data source | Retrieved value |
|---|---|
| Amazon Linux 2023 AMI | `ami-03e774e57598ff6d2` |
| Availability Zone | `ap-south-1a` |

The Terraform plan used the retrieved AMI ID for the EC2 instance and selected `ap-south-1a` for the subnet.

### Screenshots – data sources

**Screenshot 08 – Data sources validation**

*Not captured during the lab. The successful validation result is documented above.*

**Screenshot 09 – Data-source references in main.tf**

*Not captured during the lab. The updated resource references are documented above.*

**Screenshot 10 – Dynamic AMI and Availability Zone references**

*Not captured during the lab. The successful data-source lookup is evidenced by Screenshot 11.*

**Screenshot 11 – Data-source lookup plan**

![Data-source lookup plan](screenshots/11-data-source-lookup-plan.png)

---

## 5. Simplify the configuration with Terraform locals

Terraform locals allow us to define reusable values inside the configuration.

Unlike input variables, which accept values from outside Terraform, locals help us avoid repeating expressions throughout the configuration.

I created a separate file named `locals.tf`.

### `locals.tf`

```hcl
locals {
  name_prefix = "${var.project_name}-${var.environment}"

  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

For the development environment, the local value becomes:

```text
local.name_prefix = "terraweek-dev"
```

The `common_tags` local contains three reusable tags:

| Tag | Value |
|---|---|
| Project | `terraweek` |
| Environment | `dev` |
| ManagedBy | `Terraform` |

### Use locals in resource names

Instead of repeatedly writing:

```hcl
"${var.project_name}-${var.environment}-vpc"
```

I used:

```hcl
"${local.name_prefix}-vpc"
```

I applied the same approach to the names of the subnet, Internet Gateway, route table, Security Group, EC2 instance and S3 bucket.

### Use `merge()` for common tags

I also used Terraform's `merge()` function to combine custom tags, common tags and resource-specific names.

Example:

```hcl
tags = merge(var.extra_tags, local.common_tags, {
  Name = "${local.name_prefix}-vpc"
})
```

The three maps serve different purposes:

- `var.extra_tags` adds custom tags.
- `local.common_tags` adds shared project tags.
- The final map adds the resource-specific Name tag.

When the same key exists in multiple maps, the value from the later map takes precedence.

### Effective resource tags

The final Terraform plan showed the following tags on the managed resources:

| Tag | Example value |
|---|---|
| Project | `terraweek` |
| Environment | `dev` |
| ManagedBy | `Terraform` |
| Name | `terraweek-dev-vpc` |

The resource-specific Name value changed according to the resource.

For example:

```text
terraweek-dev-vpc
terraweek-dev-subnet
terraweek-dev-igw
terraweek-dev-public-rt
terraweek-dev-sg
terraweek-dev-server
terraweek-dev-app-logs
```

### Screenshots – Terraform locals

**Screenshot 12 – Locals configuration**

![Terraform locals configuration](screenshots/12-locals-configuration.png)

**Screenshot 13 – Common locals and resource tags in the plan**

![Common locals applied to resources](screenshots/13-common-locals-applied.png)

---

## 6. Practise Terraform built-in functions and conditional expressions

Terraform provides built-in functions for working with strings, lists, maps, numbers and network addresses.

I used the interactive Terraform console to practise the functions without creating or modifying AWS resources.

I opened the console:

```bash
terraform console
```

### 6.1 `upper()`

Converts a string to uppercase.

```hcl
upper("terraweek")
```

Output:

```text
"TERRAWEEK"
```

### 6.2 `join()`

Combines strings from a list using a specified separator.

```hcl
join("-", ["terra", "week", "2026"])
```

Output:

```text
"terra-week-2026"
```

### 6.3 `format()`

Creates a formatted string using placeholders.

```hcl
format("arn:aws:s3:::%s", "my-bucket")
```

Output:

```text
"arn:aws:s3:::my-bucket"
```

The `%s` placeholder is replaced with the supplied string.

### 6.4 `length()`

Returns the number of elements in a list or the number of characters in a string.

```hcl
length(["a", "b", "c"])
```

Output:

```text
3
```

### 6.5 `lookup()`

Retrieves a value from a map using its key.

```hcl
lookup({dev = "t2.micro", prod = "t3.small"}, "dev")
```

Output:

```text
"t2.micro"
```

Terraform searches for the `dev` key and returns its corresponding instance type.

### 6.6 `toset()`

Converts a list into a set, removing duplicate elements.

```hcl
toset(["a", "b", "a"])
```

Output:

```text
toset([
  "a",
  "b",
])
```

The duplicate `"a"` is removed because sets contain unique values.

### 6.7 `cidrsubnet()`

Calculates a subnet CIDR from a parent network.

```hcl
cidrsubnet("10.0.0.0/16", 8, 1)
```

Output:

```text
"10.0.1.0/24"
```

Arguments:

- `10.0.0.0/16` – Parent network.
- `8` – Additional network bits.
- `1` – Subnet number.

The resulting network is `10.0.1.0/24`.

### Conditional expressions

Terraform conditional expressions select a value based on whether a condition is true or false.

Syntax:

```hcl
condition ? value_if_true : value_if_false
```

I tested the following expression:

```hcl
var.environment == "prod" ? "t3.small" : "t2.micro"
```

#### Development test

Using the automatically loaded development variable file:

```hcl
var.environment == "prod" ? "t3.small" : "t2.micro"
```

Output:

```text
"t2.micro"
```

Since the environment was `dev`, the condition evaluated to false.

#### Production test

I exited the console and reopened it with the production variable file:

```bash
terraform console -var-file="prod.tfvars"
```

Then I ran the same expression:

```hcl
var.environment == "prod" ? "t3.small" : "t2.micro"
```

Output:

```text
"t3.small"
```

Since the environment was `prod`, the condition evaluated to true.

**Note:** The conditional expression was tested in Terraform console. The EC2 resource continued to use `var.instance_type`, so the environment-specific instance type values in the `.tfvars` files remained effective.

### Key function results

| Function | Purpose | Result |
|---|---|---|
| `upper()` | Uppercase conversion | `TERRAWEEK` |
| `join()` | Join strings | `terra-week-2026` |
| `format()` | Format strings | `arn:aws:s3:::my-bucket` |
| `length()` | Count elements | `3` |
| `lookup()` | Retrieve map value | `t2.micro` |
| `toset()` | Remove duplicates | `a`, `b` |
| `cidrsubnet()` | Calculate subnet CIDR | `10.0.1.0/24` |
| Conditional | Select value based on condition | `t2.micro` or `t3.small` |

---

## 7. Final Terraform configuration validation

After completing all six learning tasks, I performed the final formatting, validation and planning checks.

I ran:

```bash
terraform fmt -check
terraform validate
terraform plan
```

Terraform validation returned:

```text
Success! The configuration is valid.
```

Both data sources were successfully retrieved:

```text
data.aws_availability_zones.available: Read complete after 0s [id=ap-south-1]

data.aws_ami.amazon_linux: Read complete after 1s [id=ami-03e774e57598ff6d2]
```

The final development plan showed:

```text
Plan: 12 to add, 0 to change, 0 to destroy.
```

The plan included all expected tags:

- `Project = terraweek`
- `Environment = dev`
- `ManagedBy = Terraform`
- Resource-specific `Name` tags.

It also confirmed the six configured outputs.

**Screenshot 14 – Final Terraform validation and plan**

![Final Terraform validation and plan](screenshots/14-day63-final-validation-plan.png)

## 8. Deploy the AWS infrastructure

After completing the configuration checks, I deployed the development infrastructure in AWS Mumbai.

I ran:

```bash
terraform apply
```

After reviewing the execution plan, I approved it by entering:

```text
yes
```

Terraform completed successfully:

```text
Apply complete! Resources: 12 added, 0 changed, 0 destroyed.
```

### Resources created

| Terraform resource | AWS resource |
|---|---|
| `aws_vpc.main` | VPC |
| `aws_subnet.public` | Public subnet |
| `aws_internet_gateway.igw` | Internet Gateway |
| `aws_route_table.public` | Public route table |
| `aws_route_table_association.public_association` | Route table association |
| `aws_security_group.main` | Security Group |
| `aws_vpc_security_group_ingress_rule.allow_ports["22"]` | SSH ingress rule |
| `aws_vpc_security_group_ingress_rule.allow_ports["80"]` | HTTP ingress rule |
| `aws_vpc_security_group_ingress_rule.allow_ports["443"]` | HTTPS ingress rule |
| `aws_vpc_security_group_egress_rule.allow_all_outbound` | Outbound rule |
| `aws_instance.main` | EC2 instance |
| `aws_s3_bucket.app_logs` | S3 bucket |

The EC2 instance used:

- Amazon Linux 2023 AMI retrieved through the data source.
- Instance type: `t2.micro`.
- Availability Zone: `ap-south-1a`.
- Public IPv4 association: enabled.

### Initial deployment outputs

The first successful apply returned:

```text
instance_id = "i-0e5f53a01a599376d"
instance_public_dns = ""
instance_public_ip = "43.205.116.202"
security_group_id = "sg-040ecb8f355d21eed"
subnet_id = "subnet-09060f6ddd0658780"
vpc_id = "vpc-0c503248ddba70e0b"
```

All resources were created successfully, but the public DNS output was initially empty.

---

## 9. Enable VPC DNS hostnames and refresh Terraform state

While checking the outputs, I noticed that the EC2 instance had a public IP address but its public DNS output was empty.

I reviewed the VPC configuration and enabled DNS hostnames.

### Update the VPC resource in `main.tf`

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  enable_dns_support   = true
  enable_dns_hostnames = true

  # Existing tags remain here.
}
```

I then ran:

```bash
terraform fmt
terraform validate
terraform plan
```

Terraform proposed an in-place update:

```text
enable_dns_hostnames = false -> true

Plan: 0 to add, 1 to change, 0 to destroy.
```

This was important because the existing VPC did not need to be recreated.

I applied the VPC update:

```bash
terraform apply
```

Terraform completed with:

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

However, the public DNS output was still empty in the immediate apply result.

### Refresh-only operation

I performed a refresh-only operation to retrieve the latest AWS resource information:

```bash
terraform apply -refresh-only
```

Terraform detected that AWS had assigned a public DNS hostname to the existing EC2 instance:

```text
public_dns = "ec2-43-205-116-202.ap-south-1.compute.amazonaws.com"
```

The output change was:

```text
instance_public_dns = "" -> "ec2-43-205-116-202.ap-south-1.compute.amazonaws.com"
```

I approved the refresh-only operation.

Terraform completed with:

```text
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
```

This operation updated the Terraform state with the current AWS information. It did not create, replace or modify the actual AWS infrastructure.

**Screenshot 15 – VPC DNS hostnames enabled**

![VPC DNS hostnames update](screenshots/15-vpc-dns-hostnames-enabled.png)

---

## 10. Retrieve and verify all Terraform outputs

After refreshing the Terraform state, all six outputs returned actual values.

### Display all outputs

```bash
terraform output
```

Output:

```text
instance_id = "i-0e5f53a01a599376d"
instance_public_dns = "ec2-43-205-116-202.ap-south-1.compute.amazonaws.com"
instance_public_ip = "43.205.116.202"
security_group_id = "sg-040ecb8f355d21eed"
subnet_id = "subnet-09060f6ddd0658780"
vpc_id = "vpc-0c503248ddba70e0b"
```

### Retrieve one specific output

```bash
terraform output instance_public_ip
```

Output:

```text
"43.205.116.202"
```

### Retrieve outputs in JSON format

```bash
terraform output -json
```

The JSON output contained all six outputs along with their type, sensitivity and actual value.

Example:

```json
{
  "instance_public_ip": {
    "sensitive": false,
    "type": "string",
    "value": "43.205.116.202"
  }
}
```

### Final output values

| Output | Actual value |
|---|---|
| `vpc_id` | `vpc-0c503248ddba70e0b` |
| `subnet_id` | `subnet-09060f6ddd0658780` |
| `instance_id` | `i-0e5f53a01a599376d` |
| `instance_public_ip` | `43.205.116.202` |
| `instance_public_dns` | `ec2-43-205-116-202.ap-south-1.compute.amazonaws.com` |
| `security_group_id` | `sg-040ecb8f355d21eed` |

**Screenshot 16 – Terraform output commands**

![Terraform output commands](screenshots/16-terraform-output-commands.png)

---

## 11. Inspect Terraform state

I used the following command to inspect the resources tracked by Terraform:

```bash
terraform state list
```

Before cleanup, Terraform showed the two data sources and twelve managed resource addresses.

The two data sources were:

```text
data.aws_ami.amazon_linux
data.aws_availability_zones.available
```

The remaining twelve entries represented the deployed AWS resources.

This helped distinguish between managed resources and data-source lookups.

**Screenshot 17 – Terraform state list**

![Terraform state list](screenshots/17-terraform-state-list.png)

---

## 12. Destroy the AWS infrastructure

After completing the output and state verification, I cleaned up the AWS infrastructure to avoid leaving billable resources running.

I reviewed the destroy operation:

```bash
terraform destroy
```

The plan showed:

```text
Plan: 0 to add, 0 to change, 12 to destroy.
```

After reviewing the resources, I approved the destruction by entering:

```text
yes
```

Terraform removed the resources in dependency order.

The final result was:

```text
Destroy complete! Resources: 12 destroyed.
```

All twelve managed AWS resources were successfully destroyed, including the EC2 instance, S3 bucket, VPC, subnet, Internet Gateway, route table, Security Group and standalone rules.

**Screenshot 18 – Terraform destroy complete**

![Terraform destroy complete](screenshots/18-terraform-destroy-complete.png)

### Verify that Terraform state is empty

Finally, I ran:

```bash
terraform state list
```

The command returned no output.

This confirmed that no managed resource addresses remained in Terraform state after the cleanup.

**Screenshot 19 – Empty Terraform state**

![Empty Terraform state](screenshots/19-terraform-state-empty.png)

---

## 13. Key concepts learned

| Concept | What I learned |
|---|---|
| Input variables | Accept reusable configuration values from outside Terraform. |
| Variable types | Used `string`, `number`, `list(number)` and `map(string)`. |
| Required variables | A variable without a default must receive a value. |
| `.tfvars` files | Supply different values for development and production. |
| Variable precedence | Understand how defaults, environment variables, variable files and CLI arguments interact. |
| CLI overrides | Override individual variables with `-var`. |
| Terraform outputs | Retrieve useful resource attributes after deployment. |
| Data sources | Dynamically retrieve existing AWS information such as AMIs and Availability Zones. |
| Locals | Define reusable expressions and values inside Terraform. |
| `merge()` | Combine maps such as common tags and custom tags. |
| Terraform functions | Practised `upper`, `join`, `format`, `length`, `lookup`, `toset` and `cidrsubnet`. |
| Conditional expressions | Select values based on true/false conditions. |
| Terraform console | Evaluate expressions interactively without deploying resources. |
| Refresh-only operation | Update Terraform state from existing infrastructure without changing remote resources. |
| Terraform state | Inspect managed resources and verify cleanup. |
| Infrastructure cleanup | Destroy all twelve AWS resources after completing the lab. |

## Screenshot index

All available screenshots are stored in the `screenshots/` directory beside this Markdown file. Entries marked “Not captured” have no corresponding image file and are intentionally shown as plain text.

| Screenshot | Evidence |
|---|---|
| [01-required-project-name-prompt.png](screenshots/01-required-project-name-prompt.png) | Required project name prompt |
| [02-parameterized-terraform-plan.png](screenshots/02-parameterized-terraform-plan.png) | Parameterized Terraform plan |
| [03-production-tfvars-plan.png](screenshots/03-production-tfvars-plan.png) | Production variable file plan |
| [04-cli-variable-override.png](screenshots/04-cli-variable-override.png) | CLI variable override |
| [05-tf-var-environment-precedence.png](screenshots/05-tf-var-environment-precedence.png) | Environment variable precedence |
| [06-terraform-outputs-configuration.png](screenshots/06-terraform-outputs-configuration.png) | Outputs configuration |
| [07-terraform-outputs-plan-preview.png](screenshots/07-terraform-outputs-plan-preview.png) | Output plan preview |
| 08 – Not captured | Data sources validation; no screenshot was saved during the lab. |
| 09 – Not captured | Main configuration validation; no screenshot was saved during the lab. |
| 10 – Not captured | Data-source references in `main.tf`; no screenshot was saved during the lab. |
| [11-data-source-lookup-plan.png](screenshots/11-data-source-lookup-plan.png) | AMI and Availability Zone lookup |
| [12-locals-configuration.png](screenshots/12-locals-configuration.png) | Locals configuration |
| [13-common-locals-applied.png](screenshots/13-common-locals-applied.png) | Common tags and naming |
| [14-day63-final-validation-plan.png](screenshots/14-day63-final-validation-plan.png) | Final configuration validation |
| [15-vpc-dns-hostnames-enabled.png](screenshots/15-vpc-dns-hostnames-enabled.png) | VPC DNS hostname update |
| [16-terraform-output-commands.png](screenshots/16-terraform-output-commands.png) | Terraform output commands |
| [17-terraform-state-list.png](screenshots/17-terraform-state-list.png) | Terraform state inspection |
| [18-terraform-destroy-complete.png](screenshots/18-terraform-destroy-complete.png) | Successful destruction |
| [19-terraform-state-empty.png](screenshots/19-terraform-state-empty.png) | Empty Terraform state |

## Final verification

Day 63 was completed successfully.

The Terraform configuration was formatted and validated, the AWS resources were deployed, all six outputs were retrieved, and the infrastructure was successfully destroyed.

Final cleanup result:

```text
Destroy complete! Resources: 12 destroyed.
```

The final `terraform state list` command returned no output.

**All twelve AWS resources were cleaned up successfully.**

## Repository and state-file note

The practical Terraform configuration was maintained separately in the `terraform_weekend` repository.

The Day 63 submission in this repository contains the learning notes, actual command results and screenshot evidence.

Terraform state files, the `.terraform/` working directory, credentials and local variable files should not be committed. The `.terraform.lock.hcl` file should be retained with the Terraform configuration.

Keep this Markdown file and the `screenshots/` directory together inside `2026/day-63/` so the relative screenshot paths continue to work on GitHub.