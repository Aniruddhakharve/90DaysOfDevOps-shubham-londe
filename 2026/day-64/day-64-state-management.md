# Day 64 – Terraform State Management and Remote Backends

## Overview

**Goal:** Understand Terraform state, inspect state snapshots, migrate local state to an S3 remote backend, test DynamoDB and S3-native state locking, import an existing AWS resource, perform state surgery with `state mv` and `state rm`, and detect and reconcile infrastructure drift.

**Cloud provider:** AWS

**Cloud region:** Asia Pacific (Mumbai) – `ap-south-1`

**Terraform version:** `1.17.2`

**AWS provider version:** `5.100.0`

**Tools:** Terraform CLI, AWS CLI, AWS Management Console, Git Bash, Windows 11

The practical lab used the Day 63 Terraform configuration in the `terraform-aws-infra/` directory. The final backend uses S3 remote state with S3-native locking (`use_lockfile = true`). DynamoDB locking was tested as a legacy approach and then removed from the lab.

All 50 screenshots were verified in the local `screenshots/day-64/` directory. The numbered audit found exactly 50 PNG files, with one file for every number from 01 through 50 and no missing or duplicate numbers. All 50 verified PNG files are already stored in the `screenshots/` directory beside this Markdown file. Every image reference below has been validated.

## Repository structure

The documentation submission should have this structure:

```text
2026/
└── day-64/
    ├── day-64-state-management.md
    └── screenshots/
        ├── 01-terraform-and-aws-environment-check.png
        ├── 02-day64-project-and-local-state-check.png
        ├── ...
        └── 50-final-s3-native-backend-verification.png
```

The Terraform working directory was maintained separately in the `terraform_weekend` repository:

```text
terraform-aws-infra/
├── backend.tf
├── providers.tf
├── variables.tf
├── main.tf
├── outputs.tf
├── data-sources.tf
├── locals.tf
├── import.tf
├── terraform.tfvars
├── prod.tfvars
└── .terraform.lock.hcl
```

The local state backup (`terraform.tfstate.day64-backup`) was kept locally and was not committed. Terraform working files, state files, backup state files and local variable files must remain excluded from Git.

---

## 1. Verify the environment and inspect the Terraform project

I started by checking the Terraform CLI, AWS identity and configured AWS region.

```bash
terraform version
aws sts get-caller-identity
aws configure get region
```

The environment returned:

| Check | Result |
|---|---|
| Terraform | `1.17.2` |
| AWS region | `ap-south-1` |
| AWS identity | Verified with `aws sts get-caller-identity` |

The AWS account number and identity details are not repeated in this documentation.

### Inspect the Day 63 project directory

I changed into the Terraform working directory and checked whether a local state file or `.terraform/` directory existed.

```bash
cd /c/terraform_weekend/terraform-aws-infra
ls -la

if [ -f terraform.tfstate ]; then
  echo "Local state file exists"
else
  echo "No local state file found"
fi

if [ -d .terraform ]; then
  echo "Terraform working directory exists"
else
  echo "Terraform working directory is absent"
fi
```

At the beginning of Day 64, no local `terraform.tfstate` file and no `.terraform/` directory were present. The Day 63 Terraform configuration and `.terraform.lock.hcl` were retained.

### Initialize and validate the project

```bash
terraform init
terraform fmt -check
terraform validate
```

Terraform initialized successfully using AWS provider `5.100.0`. Formatting and validation checks passed.

### Plan and create the infrastructure for state inspection

The Day 63 configuration was used to create a fresh set of AWS resources and generate a local state file.

```bash
terraform plan
terraform apply
```

The plan proposed 12 additions. The apply completed successfully:

```text
Apply complete! Resources: 12 added, 0 changed, 0 destroyed.
```

Key resource identifiers from this run:

| Resource | Identifier |
|---|---|
| VPC | `vpc-0528d7738141cfe5f` |
| EC2 instance | `i-0655727abdf8bdb3f` |
| Subnet | `subnet-0967a21a5a73837fa` |
| Security group | `sg-0e2099a4f773a43ab` |
| Application S3 bucket | `terraweek-dev-app-logs` |

### Screenshots – environment and initial apply

**Screenshot 01 – Terraform and AWS environment check**

![Terraform and AWS environment check](screenshots/01-terraform-and-aws-environment-check.png)

**Screenshot 02 – Project directory and local state check**

![Project and local state check](screenshots/02-day64-project-and-local-state-check.png)

**Screenshot 03 – Terraform initialization and validation**

![Terraform init and validation](screenshots/03-terraform-init-and-validation.png)

**Screenshot 04 – Initial infrastructure plan**

![Initial infrastructure plan](screenshots/04-day64-local-state-infrastructure-plan.png)

**Screenshot 05 – Terraform apply complete**

![Terraform apply complete](screenshots/05-day64-terraform-apply-complete.png)

---

## 2. Inspect Terraform state

Terraform state records the mapping between the resource addresses in Terraform configuration and the real infrastructure objects managed by Terraform. It also stores resource attributes returned by providers.

### List resources tracked in state

```bash
terraform state list
```

The initial state contained 14 addresses:

- **12 managed resources** – AWS infrastructure objects managed by Terraform.
- **2 data sources** – the Amazon Linux AMI lookup and the Availability Zones lookup.

Data sources can appear in state, but they are not resources Terraform creates or destroys.

### Display the full state

```bash
terraform show
```

The human-readable output showed many attributes beyond the small set explicitly written in the `.tf` files. For example, the EC2 instance state included its instance ID, AMI, instance type, Availability Zone, network interface, private and public IP addresses, subnet, security group IDs, metadata options, root block device and tags.

### Inspect a specific EC2 instance and VPC

```bash
terraform state show aws_instance.main
terraform state show aws_vpc.main
```

Examples of attributes returned for the EC2 instance included:

| Attribute | Observed value |
|---|---|
| Instance ID | `i-0655727abdf8bdb3f` |
| AMI | `ami-03e774e57598ff6d2` |
| Instance type | `t2.micro` |
| Availability Zone | `ap-south-1a` |
| Private IP | `10.0.1.168` |
| Public IP | `3.109.184.135` |
| Network interface | `eni-087cd5894b4390621` |
| Root volume size | `8` GiB |
| Root volume type | `gp3` |

The VPC state included its ID, CIDR, DNS settings, default route table ID, default security group ID, default network ACL ID and owner ID.

### Inspect the state serial number

I searched the local state file for its `serial` property:

```bash
grep -n '"serial"' terraform.tfstate
```

Output:

```text
4:  "serial": 13,
```

The `serial` is the state snapshot sequence number. It increases as Terraform writes newer state snapshots. It is not the number of AWS resources and is not an AWS resource identifier.

### Screenshots – state inspection

**Screenshot 06 – Terraform state list**

![Terraform state list](screenshots/06-terraform-state-list.png)

**Screenshot 07 – EC2 instance state attributes**

![EC2 state show](screenshots/07-terraform-state-show-ec2.png)

**Screenshot 08 – VPC state attributes**

![VPC state show](screenshots/08-terraform-state-show-vpc.png)

**Screenshot 09 – State serial number**

![Terraform state serial number](screenshots/09-terraform-state-serial-number.png)

---

## 3. Create and secure the S3 remote state bucket

The local state file is risky when a project is shared because a lost or outdated local file can leave a team without the latest resource mapping. I created a dedicated S3 bucket for remote state.

**Remote state bucket:** `terraweek-state-aniruddha-20261217-6f2a9c`

**Region:** `ap-south-1`

**State object key:** `dev/terraform.tfstate`

The application bucket created by the Day 63 configuration was not reused for Terraform state. A dedicated backend bucket keeps application data and Terraform state separate.

### Create the bucket

```bash
aws s3api create-bucket \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

### Enable bucket versioning

```bash
aws s3api put-bucket-versioning \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c \
  --versioning-configuration Status=Enabled
```

Versioning preserves previous object versions when Terraform writes updated state snapshots. It provides a recovery path if a later state version needs to be reviewed or restored.

### Block public access

```bash
aws s3api put-public-access-block \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

### Enable default server-side encryption

```bash
aws s3api put-bucket-encryption \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

### Verify bucket protection

```bash
aws s3api get-bucket-versioning \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c

aws s3api get-public-access-block \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c

aws s3api get-bucket-encryption \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c
```

The verification confirmed:

| Setting | Result |
|---|---|
| Versioning | Enabled |
| Block Public Access | All four public-access-block settings enabled |
| Default encryption | SSE-S3 / `AES256` |
| Region | `ap-south-1` |

### Screenshots – S3 backend bucket

**Screenshot 10 – S3 state bucket security and versioning**

![S3 state bucket security and versioning](screenshots/10-s3-state-bucket-security-and-versioning.png)

---

## 4. Test legacy DynamoDB state locking

The original Day 64 instructions used an S3 backend with a DynamoDB table for state locking. This approach was tested as a legacy mechanism. In Terraform `1.17.2`, the `dynamodb_table` backend argument still worked but produced a deprecation warning recommending `use_lockfile`.

### Create the DynamoDB lock table

```bash
aws dynamodb create-table \
  --table-name terraweek-state-lock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region ap-south-1
```

The table used a string partition key named `LockID`, which is the key Terraform uses for the DynamoDB locking record.

I waited for the table and verified its schema:

```bash
aws dynamodb wait table-exists \
  --table-name terraweek-state-lock \
  --region ap-south-1

aws dynamodb describe-table \
  --table-name terraweek-state-lock \
  --region ap-south-1 \
  --query 'Table.{Name:TableName,Status:TableStatus,KeySchema:KeySchema,Attributes:AttributeDefinitions}' \
  --output table
```

The table reached `ACTIVE` status and showed `LockID` as a string (`S`) hash/partition key.

### Configure the initial S3 + DynamoDB backend

I created `backend.tf` with this legacy configuration:

```hcl
terraform {
  backend "s3" {
    bucket         = "terraweek-state-aniruddha-20261217-6f2a9c"
    key            = "dev/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraweek-state-lock"
    encrypt        = true
  }
}
```

Before migrating, I created a local state backup and checked that both files had identical SHA-256 hashes:

```bash
cp terraform.tfstate terraform.tfstate.day64-backup
ls -lh terraform.tfstate*
sha256sum terraform.tfstate terraform.tfstate.day64-backup
```

Both files produced this SHA-256 digest:

```text
96d7cb8f7758b79bea20e4c5a53a0e60fbb3c33d550b8a5812e478f78d430b36
```

### Migrate local state to S3

```bash
terraform init -migrate-state
```

Terraform detected the existing local state and asked whether to copy it to the new S3 backend. I answered `yes`. The migration completed and Terraform initialized successfully.

The CLI displayed a deprecation warning for `dynamodb_table`, but this was a warning rather than an initialization failure.

### Verify the remote object and migrated state

```bash
aws s3 ls s3://terraweek-state-aniruddha-20261217-6f2a9c/dev/

aws s3api head-object \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c \
  --key dev/terraform.tfstate \
  --query '{Size:ContentLength,LastModified:LastModified,VersionId:VersionId,Encryption:ServerSideEncryption}' \
  --output table

terraform state list
terraform plan
```

The object appeared at `dev/terraform.tfstate`, its metadata showed `AES256` encryption and a version ID, and Terraform still saw the original 12 managed resources and 2 data sources. The plan reported:

```text
No changes. Your infrastructure matches the configuration.
```

This verified that the state migration preserved the resource mapping.

### Test DynamoDB locking with two terminals

I started `terraform apply` in Terminal 1 and left it waiting for approval after adding a temporary EC2 tag change. In Terminal 2, I ran `terraform plan` against the same backend.

Terminal 2 received an error similar to:

```text
Error: Error acquiring the state lock

ConditionalCheckFailedException: The conditional request failed
```

The lock information identified the pending operation as `OperationTypeApply`. This demonstrated that DynamoDB rejected the concurrent operation while Terminal 1 held the state lock.

I cancelled the pending apply by entering `no`, removed the temporary tag from `main.tf`, and confirmed that a later plan showed no changes.

### Screenshots – DynamoDB locking and migration

**Screenshot 11 – DynamoDB state lock table created**

![DynamoDB lock table](screenshots/11-dynamodb-state-lock-table-created.png)

**Screenshot 12 – S3 backend with DynamoDB configuration**

![S3 backend with DynamoDB](screenshots/12-s3-backend-dynamodb-configuration.png)

**Screenshot 13 – Local state backup before migration**

![Local state backup](screenshots/13-local-state-backup-before-migration.png)

**Screenshot 14 – Local-to-S3 state migration**

![Local to S3 migration](screenshots/14-terraform-local-to-s3-state-migration.png)

**Screenshot 15 – S3 remote state verified**

![S3 remote state verified](screenshots/15-s3-remote-terraform-state-verified.png)

**Screenshot 16 – No-changes plan after migration**

![Remote backend no changes plan](screenshots/16-remote-backend-no-changes-plan.png)

**Screenshot 17 – Apply waiting for approval**

![Terraform apply waiting for approval](screenshots/17-terraform-apply-waiting-for-approval.png)

**Screenshot 18 – DynamoDB concurrent operation blocked**

![DynamoDB state lock error](screenshots/18-dynamodb-state-lock-concurrent-operation-error.png)

**Screenshot 19 – DynamoDB lock released and clean plan**

![DynamoDB lock released](screenshots/19-dynamodb-lock-released-and-clean-plan.png)

---

## 5. Test the dual-locking migration configuration

A team migrating from DynamoDB locking to S3-native locking can temporarily configure both mechanisms. This allows existing users or pipelines using the legacy configuration and newer users using S3-native locking to transition in a controlled way.

### Configure both locking mechanisms

I updated `backend.tf` to include both `dynamodb_table` and `use_lockfile`:

```hcl
terraform {
  backend "s3" {
    bucket         = "terraweek-state-aniruddha-20261217-6f2a9c"
    key            = "dev/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraweek-state-lock"
    encrypt        = true
    use_lockfile   = true
  }
}
```

I then reinitialized the same backend configuration:

```bash
terraform init -reconfigure
terraform state list
terraform plan
```

The state remained in the same S3 bucket and key. All 12 managed resources and 2 data sources were still present, and the plan showed no changes. The `dynamodb_table` deprecation warning remained because the legacy parameter was still configured.

### Verify both lock records during an operation

I added a temporary `LockTest = "dual"` tag to the EC2 resource and started `terraform apply` in Terminal 1, leaving it at the approval prompt.

In Terminal 2, I checked the S3 objects:

```bash
aws s3 ls s3://terraweek-state-aniruddha-20261217-6f2a9c/dev/
```

The listing showed both:

```text
terraform.tfstate
terraform.tfstate.tflock
```

I also scanned the DynamoDB table:

```bash
aws dynamodb scan \
  --table-name terraweek-state-lock \
  --projection-expression "LockID" \
  --output table
```

The scan showed the active state lock record and the `-md5` state digest item. The `-md5` item is a consistency-checking record; it is not a second lock.

A concurrent operation was blocked while the first operation held the lock. I cancelled the pending apply, verified that the S3 `.tflock` object and active DynamoDB lock record were gone, and removed the temporary tag. A subsequent plan showed no changes.

### Screenshots – dual locking

**Screenshot 20 – S3 and DynamoDB dual-locking configuration**

![Dual locking configuration](screenshots/20-s3-and-dynamodb-dual-locking-configuration.png)

**Screenshot 21 – Dual-locking backend reinitialized**

![Dual locking backend reinitialized](screenshots/21-dual-locking-backend-reinitialized.png)

**Screenshot 22 – Dual-locking apply pending**

![Dual locking apply pending](screenshots/22-dual-locking-terraform-apply-pending.png)

**Screenshot 23 – S3 and DynamoDB lock records**

![Dual lock records](screenshots/23-dual-s3-and-dynamodb-lock-records.png)

**Screenshot 24 – Dual-locking concurrent operation blocked**

![Dual locking concurrent operation blocked](screenshots/24-dual-locking-concurrent-operation-blocked.png)

**Screenshot 25 – Dual-lock test cleanup and no-changes plan**

![Dual lock cleanup](screenshots/25-dual-lock-test-cleanup-no-changes.png)

---

## 6. Switch to S3-native locking only

S3-native locking uses a lockfile object in the same S3 bucket as the remote state. It does not require a DynamoDB table.

The backend setting is:

```hcl
use_lockfile = true
```

The lock object is created while a Terraform operation holds the lock. For this backend key, the lock object name is:

```text
dev/terraform.tfstate.tflock
```

### Update the final `backend.tf`

I removed the deprecated `dynamodb_table` parameter and retained the same bucket and state key:

```hcl
terraform {
  backend "s3" {
    bucket       = "terraweek-state-aniruddha-20261217-6f2a9c"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

### Reconfigure the backend

```bash
terraform init -reconfigure
terraform state list
terraform plan
```

The backend initialized successfully, the 12 managed resources and 2 data sources remained available, and the plan showed no changes. The DynamoDB deprecation warning disappeared.

`-reconfigure` updates Terraform's local backend configuration without asking it to migrate the state to a different backend location. The S3 bucket and object key remained unchanged.

### Test S3-native locking without DynamoDB

I added a temporary `LockTest = "s3-native"` EC2 tag and started `terraform apply` in Terminal 1, leaving it at the approval prompt.

In Terminal 2, I inspected the S3 prefix:

```bash
aws s3 ls s3://terraweek-state-aniruddha-20261217-6f2a9c/dev/
```

The S3-native lock object appeared beside the state object:

```text
terraform.tfstate
terraform.tfstate.tflock
```

I scanned the old DynamoDB table while it still existed. It contained only the `-md5` digest item and no active DynamoDB locking record. This showed that the active lock was being handled by S3-native locking alone.

After Terminal 1 had been cancelled, a second `terraform plan` in Terminal 2 was attempted while the `.tflock` object was still visible in S3. It failed with:

```text
Error: Error acquiring the state lock

StatusCode: 412
PreconditionFailed
```

The S3 conditional write failed because a lockfile already existed. This verified that Terraform would not proceed while the S3 lock object was present. Because Terminal 1 had already displayed `Apply cancelled`, this specific S3-only attempt demonstrated a lock conflict with a remaining lockfile (a stale-lock scenario), rather than a proven overlap between two still-running Terraform processes.

### S3-native lock cleanup observation

After entering `no` at the pending apply prompt, the first S3 listing still showed the `.tflock` object. A later `terraform force-unlock` attempt returned `404 NoSuchKey` because Terraform could no longer retrieve the lockfile. The subsequent S3 listing showed only `terraform.tfstate`, and a fresh `terraform plan` succeeded with no changes.

The force-unlock command did **not** report success, so this lab records it as an unsuccessful attempt against a lock object that was already absent. The successful subsequent plan and S3 listing verified that the backend was usable again. `terraform force-unlock` should only be used after confirming that no Terraform operation is active and that the lock is genuinely stale.

### Screenshots – S3-native locking

**Screenshot 26 – Final S3-native locking configuration**

![S3-native backend configuration](screenshots/26-final-s3-native-locking-backend-configuration.png)

**Screenshot 27 – S3-native backend initialized**

![S3-native backend initialized](screenshots/27-s3-native-only-backend-initialized.png)

**Screenshot 28 – S3-native apply pending**

![S3-native apply pending](screenshots/28-s3-native-locking-terraform-apply-pending.png)

**Screenshot 29 – S3-native lockfile without DynamoDB lock**

![S3-native lockfile without DynamoDB lock](screenshots/29-s3-native-lockfile-without-dynamodb-lock.png)

**Screenshot 30 – S3-native concurrent operation blocked**

![S3-native concurrent operation blocked](screenshots/30-s3-native-concurrent-operation-blocked.png)

**Screenshot 31 – S3-native lock recovery verified**

![S3-native lock recovery](screenshots/31-s3-native-lock-recovery-verified.png)

---

## 7. Import an existing S3 bucket into Terraform

Not every AWS resource is originally created by Terraform. The import workflow allows an existing resource to be brought under Terraform management.

### Create the bucket outside Terraform

I created this general-purpose S3 bucket manually through the AWS Management Console:

```text
terraweek-import-test-aniruddha-20261217-6f2a9c
```

The bucket was created in `ap-south-1`, with Block Public Access enabled and SSE-S3 default encryption. Bucket versioning was disabled for this import exercise.

I verified it with the AWS CLI:

```bash
aws s3api head-bucket \
  --bucket terraweek-import-test-aniruddha-20261217-6f2a9c

aws s3api get-bucket-location \
  --bucket terraweek-import-test-aniruddha-20261217-6f2a9c
```

The bucket existed and its region was `ap-south-1`.

### Add a matching resource block

I created `import.tf` with a minimal S3 bucket resource:

```hcl
resource "aws_s3_bucket" "imported" {
  bucket = "terraweek-import-test-aniruddha-20261217-6f2a9c"
}
```

The resource block describes the existing bucket. It does not create the bucket by itself.

### Import the existing bucket

```bash
terraform import aws_s3_bucket.imported terraweek-import-test-aniruddha-20261217-6f2a9c
```

Terraform prepared the S3 bucket import, refreshed its attributes and reported:

```text
Import successful!
```

The bucket was added to the remote Terraform state and was not recreated.

### Verify the imported resource

```bash
terraform state list
terraform state show aws_s3_bucket.imported
terraform plan
```

After import, the state contained 13 managed resources and 2 data sources. The imported bucket's state showed its ARN, bucket name, region, grants, default encryption and versioning settings.

The plan reported:

```text
No changes. Your infrastructure matches the configuration.
```

This indicated that the minimal configuration matched the relevant existing bucket configuration for this resource.

### Screenshots – resource import

**Screenshot 32 – Manually created S3 import bucket**

![Manually created S3 bucket](screenshots/32-manually-created-s3-import-bucket.png)

**Screenshot 33 – Existing bucket resource block**

![Existing S3 bucket resource block](screenshots/33-existing-s3-bucket-terraform-resource-block.png)

**Screenshot 34 – Terraform import existing S3 bucket**

![Terraform import successful](screenshots/34-terraform-import-existing-s3-bucket.png)

**Screenshot 35 – State show imported S3 bucket**

![State show imported S3 bucket](screenshots/35-terraform-state-show-imported-s3-bucket.png)

**Screenshot 36 – Imported S3 bucket no-changes plan**

![Imported bucket no changes plan](screenshots/36-imported-s3-bucket-no-changes-plan.png)

---

## 8. State surgery: rename and remove resources from state

Terraform provides state commands to change resource addresses or stop tracking resources without directly changing the corresponding AWS objects.

### Rename a resource with `terraform state mv`

The imported bucket initially had this Terraform address:

```text
aws_s3_bucket.imported
```

I moved its state address:

```bash
terraform state mv aws_s3_bucket.imported aws_s3_bucket.logs_bucket
```

Terraform reported that one object was successfully moved. The AWS bucket name did not change; only its Terraform state address changed.

I then updated `import.tf` to match the new address:

```hcl
resource "aws_s3_bucket" "logs_bucket" {
  bucket = "terraweek-import-test-aniruddha-20261217-6f2a9c"
}
```

I ran:

```bash
terraform fmt import.tf
terraform plan
```

The plan reported no changes. Updating the configuration after moving the state address is important; otherwise, the configuration and state would not describe the same resource address.

### Remove a resource from state with `terraform state rm`

I removed the bucket from Terraform state:

```bash
terraform state rm aws_s3_bucket.logs_bucket
```

Terraform reported:

```text
Removed aws_s3_bucket.logs_bucket
Successfully removed 1 resource instance(s).
```

I checked the state list and then checked the AWS bucket directly:

```bash
terraform state list

aws s3api head-bucket \
  --bucket terraweek-import-test-aniruddha-20261217-6f2a9c
```

The resource address was no longer present in Terraform state, but the AWS CLI confirmed that the bucket still existed. `terraform state rm` does not delete the AWS resource.

At this point the configuration still declared the bucket, so a plan would propose creating it again. I did not apply such a plan. Instead, I re-imported the existing bucket.

### Re-import the resource

```bash
terraform import aws_s3_bucket.logs_bucket terraweek-import-test-aniruddha-20261217-6f2a9c
terraform state list
terraform plan
```

The import succeeded, the `aws_s3_bucket.logs_bucket` address returned to state, and the plan reported no changes.

### When to use these state commands

| Command | Typical use | Does it directly destroy the AWS resource? |
|---|---|---|
| `terraform state mv` | Rename a resource address or move it during a refactor | No |
| `terraform state rm` | Stop Terraform tracking a resource that should remain in AWS | No |
| `terraform import` | Adopt an existing resource into Terraform management | No; it reads and records the existing object |

### Screenshots – state surgery

**Screenshot 37 – Resource address moved with state mv**

![Terraform state mv](screenshots/37-terraform-state-mv-resource-renamed.png)

**Screenshot 38 – Configuration matched after state mv**

![State mv configuration matched](screenshots/38-state-mv-configuration-matched-no-changes.png)

**Screenshot 39 – State rm without destroying the bucket**

![Terraform state rm](screenshots/39-terraform-state-rm-resource-without-destroy.png)

**Screenshot 40 – Resource re-imported**

![Terraform resource re-imported](screenshots/40-terraform-state-resource-reimported.png)

---

## 9. Simulate and reconcile infrastructure drift

Drift occurs when the real infrastructure is changed outside Terraform and no longer matches the desired configuration.

For this lab, I changed the EC2 instance's `Name` tag manually in the AWS Console.

### Simulate drift in AWS

The EC2 instance was:

```text
Instance ID: i-0655727abdf8bdb3f
```

The configured `Name` tag was:

```text
terraweek-dev-server
```

I manually changed the AWS tag value to:

```text
ManuallyChanged
```

Only the EC2 `Name` tag was modified; the instance type and other properties were left unchanged.

### Detect drift with `terraform plan`

```bash
terraform plan
```

Terraform refreshed the EC2 resource from AWS and showed the difference:

```text
"Name" = "ManuallyChanged" -> "terraweek-dev-server"
```

The plan summary was:

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

This was an in-place tag update; Terraform did not need to replace the EC2 instance.

### Reconcile drift with `terraform apply`

I chose Option A from the lab task: restore the AWS resource to match the Terraform configuration.

```bash
terraform apply
```

After reviewing the plan, I entered `yes`. Terraform reported:

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

I verified the actual AWS tag:

```bash
aws ec2 describe-tags \
  --filters "Name=resource-id,Values=i-0655727abdf8bdb3f" \
  --region ap-south-1 \
  --query "Tags[?Key=='Name']" \
  --output table
```

The result showed:

```text
Name = terraweek-dev-server
```

I then ran another plan:

```bash
terraform plan
```

Terraform reported:

```text
No changes. Your infrastructure matches the configuration.
```

### Important distinction: configuration, state and real infrastructure

| Component | Role |
|---|---|
| `.tf` configuration | Describes the desired configuration |
| Terraform state | Records the resource mapping and last-known attributes managed by Terraform |
| Real AWS infrastructure | The actual resources and values currently present in AWS |

Terraform refreshes its view of real resources during planning. It compares the refreshed information with the desired configuration and proposes changes to reconcile differences. `terraform apply` applies the approved changes. Therefore, Terraform does not simply copy every value from the state file into AWS; the `.tf` configuration defines the desired state.

### Screenshots – drift detection and reconciliation

**Screenshot 41 – EC2 Name tag manually changed in AWS**

![EC2 tag manually changed](screenshots/41-ec2-name-tag-manually-changed-in-aws.png)

**Screenshot 42 – Terraform plan detects EC2 tag drift**

![Terraform drift plan](screenshots/42-terraform-plan-detects-ec2-tag-drift.png)

**Screenshot 43 – Terraform apply reconciles EC2 drift**

![Terraform apply reconciles drift](screenshots/43-terraform-apply-reconciles-ec2-drift.png)

**Screenshot 44 – Drift resolved with no changes**

![Drift resolved](screenshots/44-terraform-drift-resolved-no-changes.png)

---

## 10. Final verification and AWS cleanup

Before cleanup, I inspected the remote state object in the AWS Console and checked the final Terraform inventory. The configuration contained 13 managed resources and 2 data sources, and the plan showed no changes.

### View the remote state object

The S3 object was located at:

```text
s3://terraweek-state-aniruddha-20261217-6f2a9c/dev/terraform.tfstate
```

The S3 Console view confirmed that the remote state object existed.

### Destroy the lab-managed infrastructure

After completing the exercises, I removed the lab-managed infrastructure to avoid ongoing charges:

```bash
terraform destroy
```

I reviewed the destruction plan and confirmed that it proposed 13 managed resources for destruction. The dedicated remote state backend bucket was not part of the managed resources in this configuration and was not included in the destroy plan.

Terraform reported:

```text
Destroy complete! Resources: 13 destroyed.
```

The resources destroyed included the EC2 instance, VPC, subnet, Internet Gateway, route table, route table association, security group, security group rules, application S3 bucket and imported test bucket.

### Verify that the remote backend remains available

```bash
aws s3 ls s3://terraweek-state-aniruddha-20261217-6f2a9c/dev/

aws s3api head-object \
  --bucket terraweek-state-aniruddha-20261217-6f2a9c \
  --key dev/terraform.tfstate \
  --query '{Size:ContentLength,LastModified:LastModified,VersionId:VersionId,Encryption:ServerSideEncryption}' \
  --output table

terraform state list
```

After destroy:

- The S3 backend bucket remained.
- `dev/terraform.tfstate` remained in S3.
- The state object was 181 bytes and encrypted with AES256.
- The Terraform state list was empty because all managed resources had been destroyed.

The state object was retained intentionally. Do not delete the backend bucket as part of the lab cleanup.

### Delete the legacy DynamoDB table

The final `backend.tf` used S3-native locking only, so the DynamoDB table was no longer required. I deleted it:

```bash
aws dynamodb delete-table \
  --table-name terraweek-state-lock \
  --region ap-south-1

aws dynamodb wait table-not-exists \
  --table-name terraweek-state-lock \
  --region ap-south-1

aws dynamodb describe-table \
  --table-name terraweek-state-lock \
  --region ap-south-1
```

The final `describe-table` returned `ResourceNotFoundException`, confirming that the legacy lock table had been deleted.

### Final S3-native backend configuration

The final `backend.tf` was:

```hcl
terraform {
  backend "s3" {
    bucket       = "terraweek-state-aniruddha-20261217-6f2a9c"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

The final checks confirmed that `terraform state list` was empty, the S3 state object still existed, and the backend configuration used `use_lockfile = true` without `dynamodb_table`.

**Important:** After destroying the lab resources, I did not run `terraform plan` again because the `.tf` files still described the destroyed infrastructure. A plan at that point would propose recreating it.

### Screenshots – final verification and cleanup

**Screenshot 45 – S3 remote state object in AWS Console**

![S3 remote state object in AWS Console](screenshots/45-s3-remote-state-object-in-aws-console.png)

**Screenshot 46 – Final Terraform state inventory before destroy**

![Final Terraform state inventory](screenshots/46-day64-final-terraform-state-inventory.png)

**Screenshot 47 – Terraform destroy complete**

![Terraform destroy complete](screenshots/47-day64-terraform-destroy-complete.png)

**Screenshot 48 – Remote S3 state preserved after destroy**

![Remote state preserved](screenshots/48-remote-s3-state-preserved-after-destroy.png)

**Screenshot 49 – Legacy DynamoDB lock table deleted**

![DynamoDB table deleted](screenshots/49-legacy-dynamodb-lock-table-deleted.png)

**Screenshot 50 – Final S3-native backend verification**

![Final S3-native backend verification](screenshots/50-final-s3-native-backend-verification.png)

---

## 11. Local state versus remote state architecture

The following diagram summarizes the migration and final backend design.

```mermaid
flowchart TD
    A[Terraform CLI on workstation] --> B[Local terraform.tfstate]
    B -->|terraform init -migrate-state| C[S3 remote backend]
    C --> D[dev/terraform.tfstate]
    D --> E[S3 version history]
    C --> F[dev/terraform.tfstate.tflock]
    F --> G[Temporary S3-native lock during an operation]
    C -. Legacy migration experiment only .-> H[DynamoDB LockID table]
    H -. Removed after transition .-> I[Final backend does not need DynamoDB]
```

### Local state

- The state file is stored on the workstation.
- It can be lost if the local file is deleted or the machine fails.
- It is difficult for multiple team members or CI/CD jobs to share safely.
- A local state backup is useful during backend migration, but it should not be committed to Git.

### S3 remote state with S3-native locking

- Terraform reads and writes the shared state object in S3.
- S3 versioning retains previous state object versions.
- Server-side encryption protects the stored object.
- S3 Block Public Access prevents public access to the backend bucket.
- The `.tflock` object coordinates concurrent Terraform operations.
- The S3 backend bucket must be protected and must not be destroyed with the application infrastructure.

---

## 12. Important state-management commands

| Command | Purpose |
|---|---|
| `terraform show` | Display the current state in human-readable form |
| `terraform state list` | List addresses tracked in the state |
| `terraform state show <address>` | Display attributes for one tracked object |
| `terraform init -migrate-state` | Copy state from the previously configured backend to a newly configured backend |
| `terraform init -reconfigure` | Reinitialize using the current backend configuration without migrating state from the previous backend configuration |
| `terraform plan` | Refresh and compare actual infrastructure with desired configuration; preview proposed changes |
| `terraform apply` | Apply approved changes and update state |
| `terraform apply -refresh-only` | Update state to reflect remote object changes without modifying the remote infrastructure |
| `terraform state mv <from> <to>` | Change a resource address in state without recreating the remote object |
| `terraform state rm <address>` | Remove a resource from state without destroying the remote object |
| `terraform import <address> <id>` | Import an existing resource into Terraform state |
| `terraform force-unlock <LOCK_ID>` | Remove a stale lock after confirming no operation is active |
| `terraform destroy` | Destroy resources managed by the current configuration and state |

### When would I use these commands?

**`terraform import`** – when an AWS resource already exists outside Terraform and I need to bring it under Terraform management. A matching resource block must also exist in configuration.

**`terraform state mv`** – when renaming a resource address or reorganizing resources during a refactor. I must update the configuration to match the new address.

**`terraform state rm`** – when Terraform should stop tracking a resource but the real AWS object should remain. The resource may need to be imported again later.

**`terraform force-unlock`** – only when a lock is genuinely stale and I have verified that no Terraform operation is still running. Removing a lock held by an active operation can allow competing state writes.

**`terraform apply -refresh-only`** – when I want to update Terraform's state with the current remote object attributes without changing the real infrastructure. I can use a refresh-only plan first to review the changes.

---

## 13. How teams prevent state drift in production

Teams reduce drift by making Terraform or another approved infrastructure-as-code workflow the standard path for infrastructure changes.

1. Restrict direct write access to production resources in the AWS Console.
2. Use IAM roles and least-privilege permissions for engineers and automation.
3. Require infrastructure changes to go through version-controlled Terraform configuration and code review.
4. Run `terraform plan` in CI/CD and review the proposed changes before applying.
5. Use a shared remote backend with state locking so concurrent operations cannot overwrite one another.
6. Schedule drift-detection plans or policy checks to identify out-of-band changes.
7. Document approved emergency changes and reconcile them back into Terraform configuration promptly.

Remote state locking prevents concurrent state operations; it does not prevent someone from manually changing AWS resources. Access controls, review processes and drift detection are still required.

---

## 14. Key takeaways

- Terraform state maps resource addresses to real infrastructure objects and stores their attributes.
- State serial numbers identify successive state snapshots; they are not resource counts.
- A remote backend makes shared state available to the team and CI/CD workflows.
- S3 versioning helps recover earlier state object versions.
- S3-native locking uses `use_lockfile = true` and does not require DynamoDB.
- The `dynamodb_table` S3 backend setting was deprecated in the installed Terraform version; it was tested for legacy understanding and then removed.
- During a migration, both DynamoDB and S3-native locking can be configured temporarily before the old DynamoDB mechanism is removed.
- `terraform import` adds an existing object to state; it does not create the object.
- `terraform state mv` changes a resource address in state; it does not rename the AWS object.
- `terraform state rm` stops Terraform tracking a resource; it does not destroy the AWS object.
- Terraform detects drift by refreshing remote objects and comparing them with the desired configuration.
- `terraform apply` reconciles approved differences with the configuration.
- The backend bucket is critical infrastructure and must be protected from accidental destruction.

---

## 15. Interview questions and answers

### Q1. What is Terraform state?

Terraform state is the record that maps Terraform resource addresses to real infrastructure objects. It stores resource identifiers and attributes so Terraform can determine what it manages and what changes are required.

### Q2. Why is remote state used?

Remote state allows a team and its automation to share one state snapshot instead of relying on a state file stored on a single workstation. It also allows supported backends to provide state locking.

### Q3. What is state locking?

State locking prevents multiple Terraform operations from modifying the same state at the same time. It helps prevent conflicting or overwritten state updates.

### Q4. Does S3-native locking require DynamoDB?

No. The S3 backend can use native locking with `use_lockfile = true`. DynamoDB is not required for a new S3 backend using this mechanism.

### Q5. What does `terraform init -migrate-state` do?

It initializes the newly configured backend and copies existing state from the previously configured backend when Terraform detects state to migrate and the user confirms the copy.

### Q6. What is the difference between `-migrate-state` and `-reconfigure`?

`-migrate-state` attempts to copy existing state to the newly configured backend. `-reconfigure` initializes Terraform with the current backend settings without migrating state from the previous backend configuration.

### Q7. What is the difference between `terraform import` and creating a resource from scratch?

Creating a resource from scratch asks Terraform to provision a new object. Import associates an already-existing object with a resource address in Terraform state. The configuration block must describe the existing object.

### Q8. What is the difference between `terraform state mv` and `terraform state rm`?

`state mv` changes a resource address in state. `state rm` removes the resource's tracking entry from state. Neither command directly destroys the AWS object.

### Q9. What is infrastructure drift?

Drift is a difference between the desired configuration and the real infrastructure, often caused by manual changes or another automation system.

### Q10. How do you reconcile drift?

Run `terraform plan` to identify the difference, review the proposed action, and run `terraform apply` when the desired configuration should be restored. If the manual change is intentional, update the Terraform configuration instead.

### Q11. What is `terraform force-unlock` used for?

It removes a stale state lock when an operation has ended unexpectedly and the lock remains. It should only be used after confirming that no Terraform operation is active.

### Q12. Does a remote backend prevent all state drift?

No. A remote backend and locking protect the state workflow. They do not stop out-of-band changes to AWS resources. IAM restrictions, CI/CD controls and drift detection are also needed.

---

## 16. Lab cleanup and retained backend resources

The lab-managed resources were destroyed. The legacy DynamoDB table was deleted after the final S3-native backend was configured.

The following backend resources were intentionally retained:

| Resource | Final status |
|---|---|
| S3 bucket `terraweek-state-aniruddha-20261217-6f2a9c` | Retained |
| S3 versioning | Enabled |
| S3 Block Public Access | Enabled |
| S3 default encryption | AES256 |
| `dev/terraform.tfstate` | Retained; empty state after destroy |
| S3-native lockfile | Created temporarily during operations; absent after operations |
| DynamoDB table `terraweek-state-lock` | Deleted |

The retained S3 bucket may incur small ongoing storage/request charges. It should only be deleted after the remote state is no longer needed and an appropriate backup has been preserved. Do not delete it while it is still configured as a Terraform backend.

---

## Submission checklist

- [x] Inspected local Terraform state and serial number.
- [x] Created a versioned, encrypted S3 backend bucket and blocked public access.
- [x] Migrated local state to S3 using `terraform init -migrate-state`.
- [x] Tested legacy DynamoDB locking.
- [x] Tested dual locking during migration.
- [x] Switched to S3-native locking only and tested concurrent-operation blocking.
- [x] Imported an existing S3 bucket.
- [x] Practised `terraform state mv` and `terraform state rm`.
- [x] Simulated EC2 tag drift and reconciled it.
- [x] Destroyed the 13 lab-managed resources.
- [x] Preserved and verified the S3 remote state backend.
- [x] Deleted the legacy DynamoDB lock table.
- [x] Verified all 50 screenshot files locally.
- [x] Add all 50 verified screenshots to `2026/day-64/screenshots/`.
- [x] Add `day-64-state-management.md` to `2026/day-64/`.
- [ ] Commit and push the Day 64 submission.

**Learn in Public**

> Mastered Terraform state management today — migrated local state to an S3 remote backend, tested DynamoDB and S3-native locking, imported existing AWS resources, performed state surgery, and simulated and reconciled infrastructure drift. State management is a foundation of reliable infrastructure as code.

`#90DaysOfDevOps #TerraWeek #DevOpsKaJosh #TrainWithShubham`
