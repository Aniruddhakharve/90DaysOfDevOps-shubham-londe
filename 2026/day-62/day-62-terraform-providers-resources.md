# Day 62 – Terraform Providers, Resources and Dependencies

## Overview

**Goal:** Provision a small AWS network and compute environment with Terraform, practise implicit and explicit dependencies, inspect the dependency graph, explore lifecycle meta-arguments, and safely destroy the lab infrastructure.

**Cloud region:** AWS Asia Pacific (Mumbai) – `ap-south-1`  
**Terraform provider:** `hashicorp/aws`  
**Version constraint:** `~> 5.0`  
**Provider version installed:** `5.100.0`  
**Tools:** Terraform CLI, AWS CLI, Git Bash, Windows 11, Graphviz

All screenshots referenced in this document are stored in the `screenshots/` directory beside this Markdown file. The image paths are relative so they render when this file is viewed in the `2026/day-62/` directory on GitHub.

## Repository structure

```text
2026/
└── day-62/
    ├── day-62-terraform-providers-resources.md
    └── screenshots/
        ├── 01-provider-configuration.png
        ├── 02-terraform-init-lockfile.png
        ├── ...
        └── 24-terraform-destroy-complete.png
```

## 1. Configure the AWS provider

I created a separate Terraform working directory named `terraform-aws-infra` and configured the AWS provider to use the Mumbai region.

### `providers.tf`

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
  region = "ap-south-1"
}
```

The `required_providers` block declares the provider source and version constraint. The `provider` block configures the AWS region used by the lab.

I initialized the working directory and checked the selected provider:

```bash
terraform init
terraform providers
```

Terraform installed AWS provider `5.100.0` (which satisfies `~> 5.0`) and generated `.terraform.lock.hcl`. The lock file records the selected provider version and checksums, so it should be committed to version control.

**Screenshot 01 – AWS provider configuration**

![AWS provider configuration](screenshots/01-provider-configuration.png)

**Screenshot 02 – Terraform initialization and provider lock file**

![Terraform init and lock file](screenshots/02-terraform-init-lockfile.png)

## 2. Build the VPC network

I created the network in stages and reviewed the Terraform plan before applying the complete configuration.

### Resources created

| Terraform resource | Configuration | Purpose |
|---|---|---|
| `aws_vpc.main` | `10.0.0.0/16` | Creates the VPC. |
| `aws_subnet.public` | `10.0.1.0/24` | Creates a public subnet and enables public IPv4 assignment on launch. |
| `aws_internet_gateway.igw` | Attached to the VPC | Provides an internet gateway for the VPC. |
| `aws_route_table.public` | `0.0.0.0/0` through the IGW | Adds the internet-bound route. |
| `aws_route_table_association.public_association` | Public subnet + public route table | Associates the subnet with the route table. |

The route table's default route was configured as:

```hcl
route {
  cidr_block = "0.0.0.0/0"
  gateway_id = aws_internet_gateway.igw.id
}
```

The subnet and other network resources reference the VPC ID. The route table references the Internet Gateway ID, and the route table association references both the subnet and route table. These references create **implicit dependencies**; I did not need to add `depends_on` for these relationships.

### Plan and apply

I used the following commands while building and checking the network:

```bash
terraform fmt
terraform validate
terraform plan
```

The completed network plan showed:

```text
Plan: 5 to add, 0 to change, 0 to destroy.
```

I then created the five networking resources:

```bash
terraform apply -auto-approve
```

### Screenshots – network build

**Screenshot 03 – Initial VPC plan**

![Initial VPC plan](screenshots/03-vpc-terraform-plan.png)

**Screenshot 04 – VPC, subnet and Internet Gateway plan**

![VPC subnet and Internet Gateway plan](screenshots/04-vpc-subnet-igw-plan.png)

**Screenshot 05 – Complete five-resource network plan**

![Complete network plan](screenshots/05-vpc-complete-network-plan.png)

**Screenshot 06 – Terraform apply for the VPC network**

![VPC network Terraform apply](screenshots/06-vpc-network-terraform-apply.png)

**Screenshot 07 – AWS Console network verification**

![AWS Console VPC network resource map](screenshots/07-vpc-network-aws-console.png)

**Screenshot 08 – AWS CLI network verification**

![AWS CLI network verification](screenshots/08-vpc-network-cli-verification.png)

The AWS CLI checks confirmed the VPC CIDR, subnet CIDR and public-IP setting, Internet Gateway attachment, default route, and route table association.

## 3. Create a Security Group with standalone rules

I created the Security Group separately from its rules. Instead of defining inline `ingress` and `egress` blocks inside `aws_security_group`, I used the standalone rule resources recommended by the AWS provider documentation.

### Resources and rules

| Resource | Direction | Protocol / port | CIDR |
|---|---|---|---|
| `aws_security_group.main` | Security Group | — | Associated with the lab VPC |
| `aws_vpc_security_group_ingress_rule.allow_ssh` | Inbound | TCP `22` | My public IPv4 address with a `/32` mask |
| `aws_vpc_security_group_ingress_rule.allow_http` | Inbound | TCP `80` | `0.0.0.0/0` |
| `aws_vpc_security_group_egress_rule.allow_all_outbound` | Outbound | All protocols | `0.0.0.0/0` |

The SSH rule was restricted to one public IPv4 address (`/32`) rather than opening SSH to the internet. HTTP was allowed from `0.0.0.0/0`. The outbound rule used `ip_protocol = "-1"` to allow all outbound protocols.

The HTTP rule description shown in the apply/CLI output remained `HTTP from my public IP`, although its actual CIDR was `0.0.0.0/0`. The description is only explanatory metadata; the CIDR controls the permitted source. For clarity, the description should be updated to `HTTP from the internet` in the local Terraform configuration before the next apply.

Each standalone rule references `aws_security_group.main.id`, which creates an implicit dependency on the Security Group.

I checked the configuration and plan with:

```bash
terraform fmt
terraform validate
terraform plan
```

The plan showed four resources to add: the Security Group and its three standalone rules. I applied them with:

```bash
terraform apply -auto-approve
```

Then I verified the rules directly in AWS:

```bash
aws ec2 describe-security-group-rules \
  --filters Name=group-id,Values=<security-group-id> \
  --query "SecurityGroupRules[*].[IsEgress,IpProtocol,FromPort,ToPort,CidrIpv4,Description]" \
  --output table \
  --region ap-south-1
```

The CLI output showed the SSH, HTTP and outbound rules with the intended ports and CIDRs.

> **Screenshot note:** `09-security-group-ec2-plan.png` was not present in the final screenshots directory, so there is no image reference for screenshot 09. The Security Group apply and CLI verification are included below.

**Screenshot 10 – Security Group and standalone rules apply**

![Security Group rules Terraform apply](screenshots/10-security-group-rules-apply.png)

**Screenshot 11 – Security Group rules verified with AWS CLI**

![Security Group rules AWS CLI verification](screenshots/11-security-group-cli-verification.png)

## 4. Create and verify the EC2 instance

I retrieved the current Amazon Linux 2023 x86_64 AMI ID from the AWS public SSM parameter in `ap-south-1`:

```bash
aws ssm get-parameter \
  --name "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64" \
  --query "Parameter.Value" \
  --output text \
  --region ap-south-1
```

The returned AMI was `ami-088eb9d59b000755d`.

I then defined the EC2 instance with these settings:

- AMI: Amazon Linux 2023 x86_64.
- Instance type: `t2.micro`.
- Subnet: `aws_subnet.public.id`.
- Security Group: `aws_security_group.main.id`.
- Public IPv4 association: enabled.

The subnet and Security Group references create implicit dependencies. Terraform therefore creates those resources before the EC2 instance.

I ran `terraform fmt`, `terraform validate` and `terraform plan`. The plan showed one resource to add. I applied the instance:

```bash
terraform apply -auto-approve
```

I verified the instance using AWS CLI:

```bash
aws ec2 describe-instances \
  --instance-ids <instance-id> \
  --query "Reservations[].Instances[].{Instance:InstanceId,State:State.Name,Type:InstanceType,AMI:ImageId,AZ:Placement.AvailabilityZone,PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress,Subnet:SubnetId,VPC:VpcId,SecurityGroups:SecurityGroups[*].GroupId}" \
  --output table \
  --region ap-south-1
```

The instance was reported as `running`, with type `t2.micro`, a private and public IPv4 address, the expected subnet and VPC, and the lab Security Group attached.

**Access limitation:** I did not configure an EC2 key pair, so SSH login was not demonstrated. I also did not install a web server, so the HTTP rule only allowed traffic at the Security Group layer; no web application response was tested.

**Screenshot 12 – EC2 Terraform apply**

![EC2 Terraform apply](screenshots/12-ec2-instance-terraform-apply.png)

**Screenshot 13 – EC2 instance AWS CLI verification**

![EC2 instance CLI verification](screenshots/13-ec2-instance-cli-verification.png)

## 5. Add an explicit dependency with `depends_on`

I created an S3 bucket for the lab and added an explicit dependency on the EC2 instance:

```hcl
resource "aws_s3_bucket" "app_logs" {
  bucket     = "terraweek-app-logs-20261215-7k3m9q"
  depends_on = [aws_instance.main]

  tags = {
    Name        = "TerraWeek-App-Logs"
    Environment = "Lab"
  }
}
```

The S3 bucket does not use an EC2 attribute as one of its arguments. Terraform cannot infer a dependency from a resource reference in this case, so `depends_on` explicitly specifies that the EC2 instance must be created before the bucket.

I ran `terraform fmt`, `terraform validate` and `terraform plan`. The plan showed one resource to add. After applying, I verified the bucket with:

```bash
aws s3api head-bucket \
  --bucket terraweek-app-logs-20261215-7k3m9q \
  --region ap-south-1
```

AWS returned the bucket ARN and confirmed its region as `ap-south-1`.

**Screenshot 14 – S3 bucket Terraform apply**

![S3 bucket Terraform apply](screenshots/14-s3-bucket-terraform-apply.png)

**Screenshot 15 – S3 bucket AWS CLI verification**

![S3 bucket CLI verification](screenshots/15-s3-bucket-cli-verification.png)

## 6. Generate and inspect the Terraform dependency graph

I generated a DOT-format graph from the Terraform configuration:

```bash
terraform graph > dependency-graph.dot
```

Graphviz was installed on Windows, but the `dot` command was not initially available in Git Bash's `PATH`. I located the executable at `C:\Program Files\Graphviz\bin\dot.exe` and used its Git Bash path to render the graph:

```bash
"/c/Program Files/Graphviz/bin/dot.exe" -Tpng dependency-graph.dot -o dependency-graph.png
```

The graph showed the relationships between the VPC, subnet, Internet Gateway, route table, route table association, Security Group, Security Group rules, EC2 instance and S3 bucket.

Examples from the generated graph:

- `aws_subnet.public` → `aws_vpc.main`
- `aws_internet_gateway.igw` → `aws_vpc.main`
- `aws_route_table.public` → `aws_internet_gateway.igw`
- `aws_route_table_association.public_association` → subnet and route table
- `aws_instance.main` → subnet and Security Group
- Each standalone Security Group rule → Security Group
- `aws_s3_bucket.app_logs` → `aws_instance.main` through `depends_on`

In Terraform's DOT graph, the edge is drawn from a resource to the resource it depends on. The S3-to-EC2 edge makes the explicit dependency visible.

**Screenshot 16 – Rendered Terraform dependency graph**

![Terraform dependency graph rendered with Graphviz](screenshots/16-terraform-dependency-graph.png)

## 7. Practise Terraform lifecycle meta-arguments

I used the EC2 resource to demonstrate the three lifecycle meta-arguments from this task.

### 7.1 `create_before_destroy`

The original EC2 instance used AMI `ami-088eb9d59b000755d`. I selected another available Amazon Linux 2023 x86_64 AMI in the same region, `ami-03bdb1b129bc4e668`, and added:

```hcl
lifecycle {
  create_before_destroy = true
}
```

Because changing the AMI forces an EC2 replacement, the plan showed:

```text
+/- create replacement and then destroy
Plan: 1 to add, 0 to change, 1 to destroy.
```

I applied the change. Terraform created replacement instance `i-0d8a0d2cca847fd4f` and then terminated the original instance `i-0f2959cba30c06ae4`. AWS CLI verification showed the replacement in `running` state with the new AMI and the old instance in `terminated` state.

The replacement received a different public IP address. `create_before_destroy` controls the replacement order; it does not preserve an instance's public IP address.

**Screenshot 17 – `create_before_destroy` replacement plan**

![Create before destroy plan](screenshots/17-lifecycle-create-before-destroy-plan.png)

**Screenshot 18 – EC2 replacement apply**

![EC2 replacement apply](screenshots/18-lifecycle-replacement-apply.png)

**Screenshot 19 – Old and replacement EC2 verification**

![Old and new EC2 instance verification](screenshots/19-lifecycle-replacement-verification.png)

### 7.2 `prevent_destroy`

I temporarily added the following lifecycle setting to `aws_instance.main`:

```hcl
lifecycle {
  prevent_destroy = true
}
```

I tested the protection with:

```bash
terraform plan -destroy
```

Terraform returned an error stating that `aws_instance.main` could not be destroyed because `lifecycle.prevent_destroy` was set. This was only a plan test; it did not destroy any resources.

`prevent_destroy` is a Terraform configuration safeguard. It is not an AWS-side deletion lock, and the protection is no longer present if the resource configuration or lifecycle rule is removed. I removed this setting after the demonstration so the lab could be destroyed during cleanup.

*No separate screenshot for the `prevent_destroy` error was saved in the screenshots folder; the result was checked in the terminal during the lab.*

### 7.3 `ignore_changes`

I configured Terraform to ignore changes to the EC2 tags:

```hcl
lifecycle {
  create_before_destroy = true
  ignore_changes        = [tags]
}
```

The EC2 Name tag originally used `TerraWeek-Server`. I changed the configured value to `TerraWeek-Server-Updated` and ran:

```bash
terraform fmt
terraform validate
terraform plan
```

Terraform returned:

```text
No changes. Your infrastructure matches the configuration.
```

I then checked the actual AWS tag:

```bash
aws ec2 describe-tags \
  --filters "Name=resource-id,Values=<instance-id>" \
            "Name=key,Values=Name" \
  --query "Tags[*].[Key,Value]" \
  --output table \
  --region ap-south-1
```

AWS still showed `TerraWeek-Server`. This demonstrated that Terraform ignored the selected tag difference; it did not update the tag in AWS.

The final EC2 lifecycle block retained `create_before_destroy` and `ignore_changes`. I removed `prevent_destroy` after its demonstration.

**Screenshot 20 – `ignore_changes` plan showing no changes**

![Ignore changes Terraform plan](screenshots/20-lifecycle-ignore-changes-plan.png)

**Screenshot 21 – Actual EC2 tag checked in AWS**

![AWS EC2 tag verification](screenshots/21-ignore-changes-aws-tag-verification.png)

## 8. Review the destroy plan and clean up the lab

Before destroying the lab, I removed `prevent_destroy` from the EC2 lifecycle block and reviewed the destruction plan:

```bash
terraform fmt
terraform validate
terraform plan -destroy
```

The plan showed:

```text
Plan: 0 to add, 0 to change, 11 to destroy.
```

The 11 managed resources were the VPC, subnet, Internet Gateway, route table, route table association, Security Group, three standalone Security Group rules, EC2 instance and S3 bucket.

Before destroying the S3 bucket, I checked that it was empty:

```bash
aws s3api list-objects-v2 \
  --bucket terraweek-app-logs-20261215-7k3m9q \
  --max-keys 1 \
  --region ap-south-1
```

The AWS response contained `KeyCount: 0` and `IsTruncated: false`, confirming that the bucket had no objects. The bucket used `force_destroy = false`, so checking that it was empty was important before deletion.

**Screenshot 22 – Terraform destroy plan**

![Terraform destroy plan](screenshots/22-terraform-destroy-plan.png)

**Screenshot 23 – S3 bucket empty verification**

![S3 bucket empty verification](screenshots/23-s3-bucket-empty-verification.png)

I then destroyed the infrastructure:

```bash
terraform destroy -auto-approve
```

Terraform completed with:

```text
Destroy complete! Resources: 11 destroyed.
```

Finally, I checked Terraform state:

```bash
terraform state list
```

The command returned no resource addresses, confirming that the Terraform state no longer tracked any lab resources.

**Screenshot 24 – Successful destruction of all 11 resources**

![Terraform destroy complete](screenshots/24-terraform-destroy-complete.png)

## 9. Final verification

After cleanup, I ran the formatting, validation and provider checks:

```bash
terraform fmt
terraform validate
terraform providers
```

The configuration validated successfully, and `terraform providers` confirmed the AWS provider requirement `~> 5.0`. The AWS lab infrastructure was destroyed and `terraform state list` returned no resources.

## Key concepts learned

| Concept | What I practised |
|---|---|
| Provider configuration | Declared `hashicorp/aws`, used the `~> 5.0` constraint and configured `ap-south-1`. |
| Provider lock file | Used `.terraform.lock.hcl` to retain the selected provider version and checksums. |
| Terraform resources | Created AWS networking, Security Group, EC2 and S3 resources. |
| Implicit dependency | Used resource attribute references such as VPC IDs, subnet IDs and Security Group IDs. |
| Explicit dependency | Used `depends_on` to make the S3 bucket wait for the EC2 instance. |
| Dependency graph | Generated a DOT graph with `terraform graph` and rendered it using Graphviz. |
| `create_before_destroy` | Created the replacement EC2 instance before terminating the original. |
| `prevent_destroy` | Confirmed Terraform blocks a destroy plan for a protected resource. |
| `ignore_changes` | Confirmed Terraform ignores changes to selected attributes such as tags. |
| Cleanup and state | Destroyed all 11 resources and confirmed an empty Terraform state. |

## Screenshot index

All available screenshots are embedded in the relevant sections above. The filenames are listed here for quick reference. Keep this Markdown file and the `screenshots/` directory together in `2026/day-62/` so the relative image paths continue to work.

| Screenshot | Evidence |
|---|---|
| [01-provider-configuration.png](screenshots/01-provider-configuration.png) | AWS provider configuration |
| [02-terraform-init-lockfile.png](screenshots/02-terraform-init-lockfile.png) | `terraform init` and lock file |
| [03-vpc-terraform-plan.png](screenshots/03-vpc-terraform-plan.png) | Initial VPC plan |
| [04-vpc-subnet-igw-plan.png](screenshots/04-vpc-subnet-igw-plan.png) | VPC, subnet and Internet Gateway plan |
| [05-vpc-complete-network-plan.png](screenshots/05-vpc-complete-network-plan.png) | Complete network plan |
| [06-vpc-network-terraform-apply.png](screenshots/06-vpc-network-terraform-apply.png) | Network apply |
| [07-vpc-network-aws-console.png](screenshots/07-vpc-network-aws-console.png) | AWS Console network view |
| [08-vpc-network-cli-verification.png](screenshots/08-vpc-network-cli-verification.png) | Network CLI verification |
| `09-security-group-ec2-plan.png` | Not captured / not present in the screenshots folder |
| [10-security-group-rules-apply.png](screenshots/10-security-group-rules-apply.png) | Security Group rules apply |
| [11-security-group-cli-verification.png](screenshots/11-security-group-cli-verification.png) | Security Group rules CLI verification |
| [12-ec2-instance-terraform-apply.png](screenshots/12-ec2-instance-terraform-apply.png) | EC2 apply |
| [13-ec2-instance-cli-verification.png](screenshots/13-ec2-instance-cli-verification.png) | EC2 CLI verification |
| [14-s3-bucket-terraform-apply.png](screenshots/14-s3-bucket-terraform-apply.png) | S3 bucket apply |
| [15-s3-bucket-cli-verification.png](screenshots/15-s3-bucket-cli-verification.png) | S3 bucket CLI verification |
| [16-terraform-dependency-graph.png](screenshots/16-terraform-dependency-graph.png) | Graphviz dependency graph |
| [17-lifecycle-create-before-destroy-plan.png](screenshots/17-lifecycle-create-before-destroy-plan.png) | Replacement plan |
| [18-lifecycle-replacement-apply.png](screenshots/18-lifecycle-replacement-apply.png) | Replacement apply |
| [19-lifecycle-replacement-verification.png](screenshots/19-lifecycle-replacement-verification.png) | Old/new instance verification |
| [20-lifecycle-ignore-changes-plan.png](screenshots/20-lifecycle-ignore-changes-plan.png) | `ignore_changes` plan |
| [21-ignore-changes-aws-tag-verification.png](screenshots/21-ignore-changes-aws-tag-verification.png) | AWS tag verification |
| [22-terraform-destroy-plan.png](screenshots/22-terraform-destroy-plan.png) | Destroy plan |
| [23-s3-bucket-empty-verification.png](screenshots/23-s3-bucket-empty-verification.png) | S3 empty-bucket check |
| [24-terraform-destroy-complete.png](screenshots/24-terraform-destroy-complete.png) | Successful cleanup |

## Repository and state-file note

The Terraform working directory used for the practical was maintained separately in the `terraform_weekend` repository. Terraform state files, the `.terraform/` working directory, credentials and secret variable files should not be committed. The provider lock file should be retained with the Terraform configuration. This trainer submission contains the step-by-step notes and screenshot evidence for the lab.