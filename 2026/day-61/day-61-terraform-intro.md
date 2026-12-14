# Day 61 – Introduction to Terraform and Your First AWS Infrastructure

## 1. Overview

For Day 61 of the 90 Days of DevOps / TerraWeek challenge, I used Terraform to provision, inspect, modify, and destroy real AWS infrastructure. The lab created an Amazon S3 bucket and an EC2 instance in the Mumbai (`ap-south-1`) Region. I also inspected Terraform state, changed the EC2 Name tag in place, and verified that both resources were removed at the end.

**Project platform:** Windows 11, VS Code terminal / Git Bash  
**Working directory:** `C:\terraform_weekend\terraform-basics`  
**AWS Region:** `ap-south-1` (Asia Pacific – Mumbai)

## 2. Infrastructure as Code (IaC)

Infrastructure as Code means defining infrastructure in configuration files instead of manually creating every resource through a cloud console. I describe the resources and settings I want, and a tool such as Terraform works out the actions needed to reach that desired state. IaC makes infrastructure repeatable, reviewable, version-controllable, and easier to automate through CI/CD. It also reduces manual configuration mistakes and makes it easier to recreate consistent environments.

### Problems IaC helps solve

- Manual console steps are repetitive and can be performed inconsistently.
- Small configuration differences between development, staging, and production environments are harder to detect.
- Recreating infrastructure after a failure or for another environment takes longer when there is no code-based record.
- Reviewing and tracking infrastructure changes is harder when changes are made only through a console.
- Automated pipelines cannot reliably reproduce a process that depends on undocumented manual steps.

### Terraform compared with other tools

| Tool | Main use | Typical configuration / approach |
|---|---|---|
| Terraform | Provision and manage infrastructure across multiple providers | Declarative HCL configuration |
| AWS CloudFormation | Provision and manage AWS resources | Declarative YAML or JSON templates |
| Ansible | Configure servers, install software, and automate operational tasks; it can also manage some cloud resources | Playbooks written in YAML, generally task-oriented |
| Pulumi | Provision infrastructure using familiar programming languages | General-purpose languages such as Python, TypeScript, Go, and C# |

### Declarative and cloud-agnostic

- **Declarative:** I describe the desired end result, such as “one S3 bucket and one EC2 instance.” Terraform compares that configuration with its state and plans the actions required. I do not have to write every low-level API step myself.
- **Cloud-agnostic:** Terraform has providers for many platforms, including AWS, Azure, and Google Cloud. The workflow and language can be similar across providers, but provider-specific resources and arguments are still required; an AWS resource block is not automatically portable to another cloud.

## 3. Environment and tools

| Component | Version / configuration |
|---|---|
| Operating system | Windows 11 (64-bit) |
| Shell | Git Bash (MINGW64) |
| Terraform CLI | `v1.17.2` |
| AWS CLI | `2.43.5` |
| Terraform AWS provider | `hashicorp/aws` `6.75.0` |
| AWS Region | `ap-south-1` |
| AWS authentication | Existing shared AWS credentials and config files |

Terraform reported that `v1.17.3` was available while `v1.17.2` was installed. The lab was completed successfully with the installed version. AWS CLI identity verification succeeded using `aws sts get-caller-identity`; credentials themselves are not included in this document.

### Environment verification commands

```bash
terraform -version
aws --version
aws configure list
aws sts get-caller-identity
aws configure get region
```

The configured default region was `ap-south-1`. The AWS identity check returned the expected IAM user identity. Do not publish access keys, secret keys, session tokens, or credential files.

## 4. Project setup and Terraform configuration

The working directory was created at `C:\terraform_weekend\terraform-basics`.

```bash
mkdir -p terraform-basics
cd terraform-basics
mkdir -p ../screenshots/day-61
```

### Final resource configuration used for the lab

The following is the effective configuration used to create the two resources. The EC2 Name tag shown here is the final value after the in-place modification. The S3 bucket tag remained `TerraWeek-Day1`.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.75.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "day61_bucket" {
  bucket = "terraweek-aniruddha-day61-20261214-9f4c2a"

  tags = {
    Name        = "TerraWeek-Day1"
    Environment = "Learning"
    project     = "Terraform Basics"
  }
}

resource "aws_instance" "day61_ec2" {
  ami               = "ami-088eb9d59b000755d"
  instance_type     = "t2.micro"
  availability_zone = "ap-south-1a"

  tags = {
    Name        = "TerraWeek-Modified"
    Environment = "Learning"
    project     = "Terraform Basics"
  }
}
```

**Note on the EC2 settings:** The trainer's sample AMI was an Amazon Linux 2 AMI. Amazon Linux 2 reached end of support on June 30, 2026, so I used Amazon Linux 2023 instead. I resolved the regional AMI using the AWS-maintained public SSM parameter rather than guessing an AMI ID. AWS documents this public-parameter approach for retrieving current regional AMIs. See [AWS – Reference the latest AMIs using Systems Manager public parameters](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/finding-an-ami-parameter-store.html) and [Amazon Linux 2 FAQs](https://aws.amazon.com/amazon-linux-2/faqs/).

The instance type was `t2.micro`, as requested by the trainer. I checked its Availability Zone offerings and selected `ap-south-1a`. I also confirmed that a default subnet existed in that zone.

### AMI lookup command

```bash
aws ssm get-parameter \
  --name "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64" \
  --query "Parameter.Value" \
  --output text \
  --region ap-south-1
```

AMI returned during this lab: `ami-088eb9d59b000755d`.

### Availability Zone and default subnet checks

```bash
aws ec2 describe-instance-type-offerings \
  --location-type availability-zone \
  --filters Name=instance-type,Values=t2.micro \
  --query "InstanceTypeOfferings[].Location" \
  --output table \
  --region ap-south-1

aws ec2 describe-subnets \
  --filters Name=availability-zone,Values=ap-south-1a Name=default-for-az,Values=true \
  --query "Subnets[].{SubnetId:SubnetId,VpcId:VpcId}" \
  --output table \
  --region ap-south-1
```

The `t2.micro` availability check returned `ap-south-1a` and `ap-south-1b`. The default subnet check returned subnet `subnet-07b408c66e9afc2a1` in VPC `vpc-09659a1dce79687fe` for `ap-south-1a`.

## 5. Terraform workflow and S3 bucket creation

### Format and validate

```bash
terraform fmt
terraform validate
```

- `terraform fmt` formats Terraform configuration files consistently. It can complete without printing anything when no formatting changes are needed.
- `terraform validate` checks the configuration for syntax and internal configuration errors. It does not create infrastructure.

Validation returned:

```text
Success! The configuration is valid.
```

### Initialise the working directory

```bash
terraform init
```

Terraform successfully initialised the working directory and selected AWS provider `hashicorp/aws` version `6.75.0`. The command output showed that this version was reused from the dependency lock file and was already installed.

Files and directories created or used after initialisation:

| Item | Purpose |
|---|---|
| `.terraform/` | Local working data, including provider plugin files and initialization metadata |
| `.terraform.lock.hcl` | Records selected provider versions and checksums so provider selections can be reproduced |
| `main.tf` | Declares the provider and infrastructure resources |

The `.terraform/` directory is local working data and should normally be excluded from Git. The dependency lock file should normally be committed so other users of the configuration use the same provider selection.

### Preview the S3 bucket

```bash
terraform plan
```

The first plan showed:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

The plan proposed one `aws_s3_bucket.day61_bucket` resource in `ap-south-1`.

### Create the S3 bucket

```bash
terraform apply
```

After reviewing the plan, I entered `yes`. Terraform reported:

```text
aws_s3_bucket.day61_bucket: Creation complete
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

S3 bucket created:

`terraweek-aniruddha-day61-20261214-9f4c2a`

I verified it with:

```bash
aws s3api head-bucket \
  --bucket terraweek-aniruddha-day61-20261214-9f4c2a
```

AWS returned the bucket ARN and `BucketRegion` as `ap-south-1`. The bucket listing later returned no objects before the bucket was destroyed.

### What did Terraform initialise/download?

Terraform initialised the local working directory and prepared the AWS provider plugin required by the configuration. In this run the CLI explicitly reported reusing provider version `6.75.0` from `.terraform.lock.hcl` and using the previously installed provider, rather than showing a fresh download. The `.terraform/` directory contains the local provider plugin and related working data.

## 6. Add and create the EC2 instance

The EC2 resource used:

- AMI: `ami-088eb9d59b000755d` (Amazon Linux 2023, x86_64, resolved in `ap-south-1`).
- Instance type: `t2.micro`.
- Availability Zone: `ap-south-1a`.
- Name tag initially: `TerraWeek-Day1`.
- Environment tag: `Learning`.
- Project tag: `Terraform Basics`.

After adding the EC2 resource, I ran:

```bash
terraform fmt
terraform validate
terraform plan
```

The plan refreshed the existing S3 bucket from Terraform state and proposed only the EC2 instance:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

This demonstrates how Terraform knew the S3 bucket was already managed: the bucket was recorded in the local state file, so Terraform refreshed that existing resource and compared the configuration with the recorded state. Terraform does not automatically discover and manage every resource in the AWS account; it manages resources represented in its configuration and state (or explicitly imported into state).

I then ran `terraform apply`, reviewed the plan, and entered `yes`.

```text
aws_instance.day61_ec2: Creation complete
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

EC2 instance ID: `i-086815c2d9e69f57a`.

### EC2 verification

```bash
aws ec2 describe-instances \
  --instance-ids i-086815c2d9e69f57a \
  --query "Reservations[].Instances[].{ID:InstanceId,State:State.Name,Type:InstanceType,AZ:Placement.AvailabilityZone,IP:PublicIpAddress}" \
  --output table \
  --region ap-south-1
```

The AWS CLI confirmed the instance was `running`, type `t2.micro`, in `ap-south-1a`. A public IP was assigned. The instance was launched without a configured SSH key pair or custom inbound SSH rule because SSH access was not required for this exercise.

## 7. Understanding Terraform state

Terraform state records the relationship between Terraform resource addresses and real infrastructure objects, along with resource attributes needed to manage those objects. Terraform uses state to determine what it already manages and to calculate changes during future plans.

### Commands used to inspect state

```bash
terraform show
terraform state list
terraform state show aws_s3_bucket.day61_bucket
terraform state show aws_instance.day61_ec2
```

| Command | What it displays |
|---|---|
| `terraform show` | Human-readable representation of the current state and managed resources |
| `terraform state list` | Resource addresses managed by the current state |
| `terraform state show ADDRESS` | Detailed state information for one resource address |

Before destruction, `terraform state list` returned:

```text
aws_instance.day61_ec2
aws_s3_bucket.day61_bucket
```

The two resource addresses follow the pattern `resource_type.local_name`.

### Important information stored in state

The JSON state file includes top-level metadata such as the state format version, the Terraform version that last wrote it, a serial number, a lineage identifier, outputs (when configured), and the resource records. Resource records include details such as the resource mode, resource type, Terraform local name, provider reference, and one or more instances with attributes and IDs. For this lab, the state recorded identifiers and attributes for the S3 bucket and EC2 instance, including their AWS IDs, region, AMI or bucket name, tags, networking details, and other provider-computed values.

### Why state should not be edited manually

Terraform relies on the state-to-resource mapping. Manually changing JSON can break resource identity or attribute tracking and can lead to incorrect plans, accidental replacement, or loss of Terraform's ability to manage a resource safely. Use Terraform commands and documented state operations instead of editing the file directly.

### Why state should not be committed to Git

State can contain sensitive values and detailed infrastructure information. It is also mutable and can create conflicts when multiple people work on the same infrastructure. For collaborative projects, use a suitably protected remote backend and state locking where supported. Protect access to state as carefully as access to credentials.

### Recommended `.gitignore`

```gitignore
.terraform/
*.tfstate
*.tfstate.*
```

The `.terraform.lock.hcl` file should generally remain tracked in Git. Do not commit AWS credentials, access keys, secret keys, or session tokens.

## 8. Modify the EC2 tag and understand plan symbols

I changed the EC2 Name tag in `main.tf` from `TerraWeek-Day1` to `TerraWeek-Modified`. I left the S3 bucket Name tag unchanged.

Then I ran:

```bash
terraform fmt
terraform plan
```

Terraform showed:

```text
~ update in-place

"Name" = "TerraWeek-Day1" -> "TerraWeek-Modified"

Plan: 0 to add, 1 to change, 0 to destroy.
```

### Terraform plan symbols

| Symbol | Meaning |
|---|---|
| `+` | Create a resource |
| `-` | Destroy a resource |
| `~` | Update a resource in place |
| `-/+` | Destroy and then recreate a resource |

The Name tag change was an in-place update. The EC2 instance ID remained `i-086815c2d9e69f57a`; Terraform did not replace the instance.

I applied the change using `terraform apply` and verified the tag with:

```bash
aws ec2 describe-tags \
  --filters Name=resource-id,Values=i-086815c2d9e69f57a \
  --query "Tags[?Key=='Name']" \
  --output table \
  --region ap-south-1
```

AWS returned the Name tag value `TerraWeek-Modified`.

## 9. Destroy the infrastructure and verify cleanup

Before destroying the S3 bucket, I checked that it contained no objects:

```bash
aws s3 ls s3://terraweek-aniruddha-day61-20261214-9f4c2a
```

The command returned no object entries.

I reviewed the destroy plan:

```bash
terraform plan -destroy
```

Terraform planned exactly two resources for deletion:

```text
Plan: 0 to add, 0 to change, 2 to destroy.
```

I then ran:

```bash
terraform destroy
```

After reviewing the plan and entering `yes`, Terraform reported:

```text
Destroy complete! Resources: 2 destroyed.
```

### Verify AWS resources were removed

**EC2 verification:**

```bash
aws ec2 describe-instances \
  --instance-ids i-086815c2d9e69f57a \
  --query "Reservations[].Instances[].{ID:InstanceId,State:State.Name}" \
  --output table \
  --region ap-south-1
```

AWS returned the instance state as `terminated`.

**S3 verification:**

```bash
aws s3api list-buckets \
  --query "Buckets[?Name=='terraweek-aniruddha-day61-20261214-9f4c2a'].Name" \
  --output table
```

The query returned no matching bucket.

**Terraform state verification:**

```bash
terraform state list
```

The command returned no resource addresses, confirming that the current Terraform state no longer manages any resources.

## 10. Key lessons learned

1. Terraform configuration describes the desired infrastructure; it is not a sequence of console actions.
2. `terraform init` prepares the working directory and providers.
3. `terraform validate` checks the configuration, while `terraform plan` previews proposed changes.
4. `terraform apply` executes the reviewed plan after approval.
5. Terraform state maps configuration resource addresses to real infrastructure and stores attributes needed for management.
6. Terraform knew the S3 bucket already existed because it was recorded in state and refreshed during planning.
7. A tag-only EC2 change was applied in place without replacing the instance.
8. `terraform destroy` removed the two resources managed by this lab.
9. A successful cleanup should be verified in both the cloud provider and Terraform state.
10. Provider lock files should be retained; local provider data and state files should not be committed to a public repository.

## 11. Command reference

| Command | Purpose |
|---|---|
| `terraform -version` | Display installed Terraform version |
| `terraform fmt` | Format `.tf` files |
| `terraform init` | Initialise the working directory and providers |
| `terraform validate` | Validate configuration syntax and consistency |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Apply planned infrastructure changes after approval |
| `terraform show` | Display current state in human-readable form |
| `terraform state list` | List resource addresses in state |
| `terraform state show ADDRESS` | Inspect one resource in state |
| `terraform plan -destroy` | Preview resources that would be destroyed |
| `terraform destroy` | Destroy resources managed by the current configuration/state |

## 12. Screenshots

For the GitHub submission, place the image files in `2026/day-61/screenshots/` (a `screenshots/` folder beside this Markdown file). The image links below are relative to this document, so they will render on GitHub after you add the files. Keep your original local copies in `C:\terraform_weekend\screenshots\day-61\` if that is where you saved them, then copy them into the repository folder before pushing. Confirm each file is present before submitting; a Markdown link does not itself prove that the image file has been uploaded.

| Suggested filename | Evidence |
|---|---|
| `01-environment-verification.png` | Terraform, AWS CLI, configured region, and AWS identity checks |
| `02-s3-bucket-configuration.png` | `main.tf` with the S3 bucket resource |
| `03-terraform-init.png` | Successful `terraform init` and initialized directory |
| `04-s3-bucket-plan.png` | Plan showing one S3 bucket to add |
| `05-s3-bucket-terraform-apply.png` | Successful S3 bucket creation with Terraform |
| `06-s3-bucket-aws-console.png` | S3 bucket visible in the AWS Console |
| `07-amazon-linux-2023-ami.png` | SSM parameter lookup and returned AMI ID |
| `08-ec2-terraform-plan.png` | Final EC2 plan showing one instance to add |
| `09-ec2-terraform-apply.png` | Successful EC2 creation with Terraform |
| `10-ec2-aws-console.png` | EC2 instance visible in the AWS Console |
| `11-ec2-aws-cli-verification.png` | AWS CLI confirmation of the running EC2 instance |
| `12-terraform-show.png` | Human-readable Terraform state for both resources |
| `13-terraform-state-list.png` | Both Terraform resource addresses |
| `14-state-show-s3.png` | Detailed S3 bucket state |
| `15-state-show-ec2.png` | Detailed EC2 instance state |
| `16-terraform-state-json.png` | Terraform state JSON structure (avoid exposing sensitive values) |
| `17-ec2-tag-change-plan.png` | In-place Name tag update plan |
| `18-ec2-tag-update-apply.png` | Successful EC2 tag apply output, if captured |
| `18-ec2-tag-update-verified.png` | AWS CLI showing `TerraWeek-Modified` |
| `19-terraform-destroy-plan.png` | Destroy plan showing two resources to destroy |
| `20-terraform-destroy.png` | Successful Terraform destroy output |
| `21-aws-resource-cleanup.png` | AWS verification: EC2 terminated and S3 bucket absent |
| `22-empty-terraform-state.png` | Empty output from `terraform state list` after destroy |

The trainer's required evidence is covered by the S3 and EC2 apply screenshots, AWS Console screenshots, state inspection, and cleanup screenshots. Add the screenshots that you actually captured before submission. Never include credentials or sensitive state values in screenshots.

### Embedded screenshot references

The following image references are ready to render once the corresponding PNG files are added to `2026/day-61/screenshots/`. The optional EC2 apply screenshot is included only if you captured it.

#### Environment and S3

![Environment verification](screenshots/01-environment-verification.png)

![S3 bucket Terraform configuration](screenshots/02-s3-bucket-configuration.png)

![Terraform initialization](screenshots/03-terraform-init.png)

![S3 bucket plan](screenshots/04-s3-bucket-plan.png)

![S3 bucket Terraform apply](screenshots/05-s3-bucket-terraform-apply.png)

![S3 bucket in AWS Console](screenshots/06-s3-bucket-aws-console.png)

#### EC2 creation and verification

![Amazon Linux 2023 AMI lookup](screenshots/07-amazon-linux-2023-ami.png)

![EC2 Terraform plan](screenshots/08-ec2-terraform-plan.png)

![EC2 Terraform apply](screenshots/09-ec2-terraform-apply.png)

![EC2 instance in AWS Console](screenshots/10-ec2-aws-console.png)

![EC2 AWS CLI verification](screenshots/11-ec2-aws-cli-verification.png)

#### Terraform state inspection

![Terraform show](screenshots/12-terraform-show.png)

![Terraform state list](screenshots/13-terraform-state-list.png)

![S3 resource state](screenshots/14-state-show-s3.png)

![EC2 resource state](screenshots/15-state-show-ec2.png)

![Terraform state JSON structure](screenshots/16-terraform-state-json.png)

#### EC2 tag modification and cleanup

![EC2 tag change plan](screenshots/17-ec2-tag-change-plan.png)

![EC2 tag update apply](screenshots/18-ec2-tag-update-apply.png)

![Updated EC2 tag verification](screenshots/18-ec2-tag-update-verified.png)

![Terraform destroy plan](screenshots/19-terraform-destroy-plan.png)

![Terraform destroy result](screenshots/20-terraform-destroy.png)

![AWS resource cleanup verification](screenshots/21-aws-resource-cleanup.png)

![Empty Terraform state list](screenshots/22-empty-terraform-state.png)

## 13. Reflection

**What was hardest?** Understanding how Terraform state tracks real AWS resources and how Terraform uses that state during refresh and planning was one of the most important parts of the exercise. Choosing a valid instance type and Availability Zone also showed why infrastructure settings should be checked before applying a plan.

**What clicked?** The difference between configuration and state became clearer. The S3 bucket was already recorded in state, so after I added the EC2 resource, Terraform planned only one addition. Later, changing a tag produced an in-place update rather than replacing the EC2 instance.

**What would I add for production?** I would use a protected remote state backend with locking, follow least-privilege IAM, avoid public access unless required, use deliberate security groups and subnet placement, enable encryption for storage, define resource lifecycle and backup requirements, and run Terraform plan through a reviewed CI/CD workflow. I would also keep credentials outside the configuration and repository.

## 14. Completion summary

- [x] Understood Infrastructure as Code and compared Terraform with CloudFormation, Ansible, and Pulumi.
- [x] Verified Terraform and AWS CLI installations.
- [x] Verified AWS authentication and the Mumbai region.
- [x] Created an S3 bucket using Terraform.
- [x] Added and created an EC2 instance using Terraform.
- [x] Inspected Terraform state using `show`, `state list`, and `state show`.
- [x] Inspected the state JSON file without editing it.
- [x] Changed the EC2 Name tag and verified the in-place update.
- [x] Destroyed the EC2 instance and S3 bucket using Terraform.
- [x] Verified EC2 termination, S3 bucket deletion, and an empty Terraform resource list.
- [ ] Confirm that all required screenshots are present in `screenshots/day-61/`.
- [ ] Add this file to `2026/day-61/` in the challenge repository, then commit and push.

**Final result:** The Day 61 AWS infrastructure lab was completed. Both AWS resources were provisioned, inspected, modified where required, and destroyed using Terraform.

---

## References

- [Terraform – CLI command: init](https://developer.hashicorp.com/terraform/cli/commands/init)
- [Terraform – CLI command: plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Terraform – CLI command: apply](https://developer.hashicorp.com/terraform/cli/commands/apply)
- [Terraform – CLI command: state](https://developer.hashicorp.com/terraform/cli/commands/state)
- [Terraform – CLI command: destroy](https://developer.hashicorp.com/terraform/cli/commands/destroy)
- [AWS – Reference the latest AMIs using Systems Manager public parameters](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/finding-an-ami-parameter-store.html)
- [AWS – Amazon Linux 2 FAQs](https://aws.amazon.com/amazon-linux-2/faqs/)
