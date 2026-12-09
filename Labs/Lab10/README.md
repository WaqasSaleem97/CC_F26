# Lab 10: AWS VPC and Subnet Automation with Terraform

**Estimated duration:** 3 hours  
**Submission repository:** `CC`  
**Submission directory:** `Labs/Lab10`  
**Screenshot directory:** `Labs/Lab10/screenshots`

Use GitHub CLI on your Windows host to connect to a Codespace for your `CC` repository. Run AWS CLI and Terraform in the Linux Codespace. Keep your submission files in your existing `CC` repository.

## Lab Objective

Use Terraform to create and manage AWS networking resources from a Codespace.

By the end of this lab, you will be able to:

- authenticate GitHub CLI and connect to a Codespace;
- configure AWS CLI, verify the active AWS identity, and initialize the Terraform AWS provider;
- create a VPC and subnets and verify them with AWS CLI;
- use an existing VPC as a data source, target a single resource for destruction, and update tags;
- compare state snapshots and inspect resources with Terraform state commands; and
- report resource attributes with outputs and remove the resources created for the lab.

## Prerequisites

- A Windows host with PowerShell, a browser, and a local checkout of your GitHub repository named exactly `CC`.
- GitHub Codespaces access for that repository and a Linux x86_64 Codespace that can use `sudo`.
- An authorized AWS lab operator with permission to create, tag, describe, and delete VPCs and subnets in `ap-southeast-1`.
- A default VPC in `ap-southeast-1` for Task 4, with `172.31.48.0/20` available inside its address range.

Use your assigned AWS lab account. Keep the Terraform state and AWS credentials outside Git and complete the cleanup after collecting your evidence.

## Required Folder Structure

Your completed Lab 10 directory must follow this structure:

```text
CC/
└── Labs/
    └── Lab10/
        ├── README.md
        ├── Lab10_Solution.pdf
        └── screenshots/
            ├── task1_gh_install.png
            └── ...
```

Keep the original evidence in `Labs/Lab10/screenshots/`. If you include your Terraform configuration, you may put `main.tf` and `.terraform.lock.hcl` in `Labs/Lab10/workspace/`. Keep credentials, installers, the `.terraform/` directory, and `terraform.tfstate*` out of your submission.

## Task List

- [Screenshot Rules](#screenshot-rules)
- [Required Screenshot Filenames](#required-screenshot-filenames)
- [Getting Started](#getting-started)
- [Task 1: Set Up GitHub CLI and Connect to a Codespace](#task-1-set-up-github-cli-and-connect-to-a-codespace)
- [Task 2: Install AWS CLI and Terraform and Configure the AWS Provider](#task-2-install-aws-cli-and-terraform-and-configure-the-aws-provider)
- [Task 3: Create and Verify a VPC and Subnet](#task-3-create-and-verify-a-vpc-and-subnet)
- [Task 4: Use a Data Source, Targeted Destroy, and Tags](#task-4-use-a-data-source-targeted-destroy-and-tags)
- [Task 5: Inspect Terraform State and Backups](#task-5-inspect-terraform-state-and-backups)
- [Task 6: Report VPC and Subnet Attributes with Terraform Outputs](#task-6-report-vpc-and-subnet-attributes-with-terraform-outputs)
- [Cleanup: Remove Lab Resources and Check State](#cleanup-remove-lab-resources-and-check-state)
- [Troubleshooting and Notes](#troubleshooting-and-notes)
- [Summary](#summary)
- [Submission](#submission)
- [Final Submission Checklist](#final-submission-checklist)

---

## Screenshot Rules

1. Save every required screenshot inside `Labs/Lab10/screenshots/`.
2. Use the exact filename and capitalization specified for each step.
3. Terminal evidence must show the actual prompt, the requested command, and the relevant output.
4. Show your registered GitHub username in the GitHub CLI account check and the actual Codespace prompt for work in the Codespace. The local Ubuntu VM prompt `<github-username>@ubuntu` does not apply here.
5. GitHub username comparison is case-insensitive, but its spelling must match your Student Marks Portal registration.
6. AWS evidence must show the requested identity, resource, or result. Use `ap-southeast-1` for the VPC and subnet checks.
7. If a step groups commands into one screenshot, show the relevant commands and outputs together. For a long result, show the command and the entries requested in the step.
8. Keep evidence readable and unedited.
9. Keep passwords, access keys, tokens, device codes, and credential file contents out of evidence and Git. Capture verification after entering credentials.
10. Capture your own work. Do not copy or reuse another student's evidence.
11. Commit and push the complete `Labs/Lab10` directory before the deadline.

Missing, unclear, incorrectly named, misplaced, edited, or copied evidence may receive zero marks for the affected check.

### Required Screenshot Filenames

These are the 40 required Lab 10 guided-task screenshot filenames, including cleanup evidence. Save them inside `Labs/Lab10/screenshots/` using the exact names below. Exam evaluation screenshots, if assigned separately, are not graded as part of this lab.

```text
task1_gh_install.png
task1_gh_auth_login.png
task1_codespace_list.png
task1_codespace_ssh_connected.png
task2_aws_install_and_version.png
task2_aws_get_caller_identity.png
task2_terraform_install_and_version.png
task2_provider_file_creation.png
task2_provider_block.png
task2_terraform_init_output.png
task2_terraform_lock_hcl.png
task2_terraform_dir_ls.png
task3_main_tf_resource_add.png
task3_terraform_apply_vpc_subnet.png
task3_aws_cli_verify_subnet.png
task3_aws_cli_verify_vpc.png
task4_main_tf_datasource_resource_add.png
task4_terraform_apply_datasource_resource.png
task4_terraform_destroy_targeted.png
task4_terraform_refresh_state.png
task4_terraform_apply_after_refresh.png
task4_terraform_destroy_all.png
task4_terraform_plan_output.png
task4_terraform_apply_after_destroy.png
task4_main_tf_tagging.png
task4_terraform_apply_tagging.png
task4_terraform_plan_remove_tag.png
task4_terraform_apply_remove_tag.png
task5_terraform_destroy.png
task5_terraform_state_file_empty.png
task5_terraform_state_backup_prev.png
task5_terraform_apply_recreated.png
task5_terraform_state_file_populated.png
task5_terraform_state_backup_empty.png
task5_terraform_state_list.png
task5_terraform_state_show_resource.png
task6_terraform_outputs_basic.png
task6_expanded_outputs.png
cleanup_destroy_resources.png
cleanup_state_files.png
```

## Getting Started

1. In Windows PowerShell, open the root of your local `CC` checkout and create the evidence directory:

   ```powershell
   New-Item -ItemType Directory -Force -Path .\Labs\Lab10\screenshots | Out-Null
   ```

2. Save this lab README at `Labs/Lab10/README.md`. Use the local checkout for submission files and capture screenshots on Windows.
3. Carry out the tasks in order. Use the same AWS account, region, and Terraform working directory for all the AWS tasks and cleanup.

---

## Task 1: Set Up GitHub CLI and Connect to a Codespace

Goal: Use GitHub CLI on Windows to connect to the Linux Codespace for your `CC` repository.

### Steps

1. In Windows PowerShell, install GitHub CLI if it is missing. Reopen PowerShell after installation.

   ```powershell
   winget install --id GitHub.cli
   ```

   Check the installed version:

   ```powershell
   gh --version
   ```

   - Save screenshot as: `task1_gh_install.png` — show the version and the installation result if you installed it in this lab.

2. Sign in as the GitHub user registered in the Student Marks Portal. Choose GitHub.com and complete the browser authorization when prompted.

   ```powershell
   gh auth login -s codespace
   ```

   After sign-in, check the active account:

   ```powershell
   gh auth status --hostname github.com
   ```

   - Save screenshot as: `task1_gh_auth_login.png` — show successful authentication and your GitHub username. Leave tokens and one-time codes out of the screenshot.

3. Reuse the Codespace for your `CC` repository. If you do not have one, follow [Lab 09, Task 1](../Lab09/README.md#task-1-set-up-github-cli-and-connect-to-a-codespace) to create it. List your Codespaces:

   ```powershell
   gh codespace list
   ```

   - Save screenshot as: `task1_codespace_list.png` — show the Codespace name and its `CC` repository.

4. Connect from Windows PowerShell and select the Codespace for `CC` when prompted:

   ```powershell
   gh codespace ssh
   ```

   Run Tasks 2–6 and the AWS cleanup in this Linux shell.

   - Save screenshot as: `task1_codespace_ssh_connected.png` — show the SSH command and the resulting Codespace prompt.

**Screenshots Required:**

- `task1_gh_install.png`
- `task1_gh_auth_login.png`
- `task1_codespace_list.png`
- `task1_codespace_ssh_connected.png`

---

## Task 2: Install AWS CLI and Terraform and Configure the AWS Provider

Goal: Verify your AWS identity and initialize Terraform with the AWS provider.

### Steps

Work in a separate directory in the Codespace so Terraform only manages this lab's resources. Keep the installers and Terraform state outside your Git checkout.

```bash
mkdir -p ~/cc-lab10-terraform
```

```bash
cd ~/cc-lab10-terraform
```

#### A. Install and configure AWS CLI

1. If AWS CLI v2 is missing, install it in the Codespace:

   ```bash
   curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
   ```

   ```bash
   unzip awscliv2.zip
   ```

   ```bash
   sudo ./aws/install
   ```

   Check the version, even if AWS CLI v2 was already installed:

   ```bash
   aws --version
   ```

   - Save screenshot as: `task2_aws_install_and_version.png` — show the CLI version and the installation result if applicable.

2. Configure AWS CLI with the credentials of your authorized AWS lab operator:

   ```bash
   aws configure
   ```

   Enter the AWS Access Key ID and AWS Secret Access Key when prompted. Set the default region to `ap-southeast-1` and the output format to `json`.

   Check the files privately:

   ```bash
   cat ~/.aws/credentials
   ```

   ```bash
   cat ~/.aws/config
   ```

   No screenshot is required for `aws configure` or either file check. Clear the credential values from view before taking the next screenshot.

3. Verify the AWS identity:

   ```bash
   aws sts get-caller-identity
   ```

   Expected output (example):

   ```json
   {
     "UserId": "EXAMPLEUSERID1234567890",
     "Account": "123456789012",
     "Arn": "arn:aws:iam::123456789012:user/ExampleUser"
   }
   ```

   Confirm that the returned `Arn` belongs to your lab operator.

   - Save screenshot as: `task2_aws_get_caller_identity.png` — show the command and the returned lab identity.

#### B. Install Terraform CLI

1. If Terraform is missing, install it in the Codespace:

   ```bash
   wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
   ```

   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
   ```

   ```bash
   sudo apt update
   ```

   ```bash
   sudo apt install terraform
   ```

   Check the executable and version:

   ```bash
   which terraform
   ```

   ```bash
   terraform --version
   ```

   - Save screenshot as: `task2_terraform_install_and_version.png` — show the executable path, version, and installation result if applicable.

#### C. Configure the AWS provider

1. Open a new `main.tf` in Vim:

   ```bash
   vim main.tf
   ```

   - Save screenshot as: `task2_provider_file_creation.png` — show the command or the new file open in Vim.

2. Add the provider block:

   ```hcl
   provider "aws" {
     shared_config_files      = ["~/.aws/config"]
     shared_credentials_files = ["~/.aws/credentials"]
   }
   ```

   - Save screenshot as: `task2_provider_block.png` — show the full provider block in `main.tf`.

   Press **Esc**, type `:wq`, and press **Enter** to save and quit.

3. Initialize Terraform:

   ```bash
   terraform init
   ```

   - Save screenshot as: `task2_terraform_init_output.png` — show successful initialization and the installed AWS provider version.

4. View the dependency lock file:

   ```bash
   cat .terraform.lock.hcl
   ```

   - Save screenshot as: `task2_terraform_lock_hcl.png` — show the AWS provider entry and its selected version.

5. List the Terraform working files:

   ```bash
   ls .terraform/
   ```

   - Save screenshot as: `task2_terraform_dir_ls.png` — show the listing.

**Screenshots Required:**

- `task2_aws_install_and_version.png`
- `task2_aws_get_caller_identity.png`
- `task2_terraform_install_and_version.png`
- `task2_provider_file_creation.png`
- `task2_provider_block.png`
- `task2_terraform_init_output.png`
- `task2_terraform_lock_hcl.png`
- `task2_terraform_dir_ls.png`

---

## Task 3: Create and Verify a VPC and Subnet

Goal: Provision a VPC and a subnet with Terraform, then verify them with AWS CLI.

### Steps

1. Open `main.tf` in Vim. Keep the AWS provider block and add these resources:

   ```hcl
   resource "aws_vpc" "development_vpc" {
     cidr_block = "10.0.0.0/16"
   }

   resource "aws_subnet" "dev_subnet_1" {
     vpc_id            = aws_vpc.development_vpc.id
     cidr_block        = "10.0.10.0/24"
     availability_zone = "ap-southeast-1a"
   }
   ```

   - Save screenshot as: `task3_main_tf_resource_add.png` — show both resource blocks in `main.tf`.

2. Apply the configuration. Review the plan and type `yes` when prompted.

   ```bash
   terraform apply
   ```

   Record the VPC and subnet IDs from the output.

   - Save screenshot as: `task3_terraform_apply_vpc_subnet.png` — show the successful creation of both resources.

3. Verify the subnet. Replace `<subnet-id>` with the subnet ID from the apply output.

   ```bash
   aws ec2 describe-subnets --filters "Name=subnet-id,Values=<subnet-id>"
   ```

   - Save screenshot as: `task3_aws_cli_verify_subnet.png` — show the subnet ID, CIDR block, and availability zone.

4. Verify the VPC. Replace `<vpc-id>` with the VPC ID from the apply output.

   ```bash
   aws ec2 describe-vpcs --filters "Name=vpc-id,Values=<vpc-id>"
   ```

   - Save screenshot as: `task3_aws_cli_verify_vpc.png` — show the VPC ID and CIDR block.

**Screenshots Required:**

- `task3_main_tf_resource_add.png`
- `task3_terraform_apply_vpc_subnet.png`
- `task3_aws_cli_verify_subnet.png`
- `task3_aws_cli_verify_vpc.png`

---

## Task 4: Use a Data Source, Targeted Destroy, and Tags

Goal: Read the existing default VPC, create a subnet in it, and practice updating Terraform resources and tags.

### Steps

#### A. Look up the default VPC and create a subnet

1. Add these blocks to `main.tf`:

   ```hcl
   data "aws_vpc" "existing_vpc" {
     default = true
   }

   resource "aws_subnet" "dev_subnet_1_existing" {
     vpc_id            = data.aws_vpc.existing_vpc.id
     cidr_block        = "172.31.48.0/20"
     availability_zone = "ap-southeast-1a"
   }
   ```

   The data source looks up the existing default VPC. Terraform manages the new subnet created inside it.

   - Save screenshot as: `task4_main_tf_datasource_resource_add.png` — show the data source and the new resource block.

2. Apply the configuration and confirm that it creates only the new subnet.

   ```bash
   terraform apply
   ```

   - Save screenshot as: `task4_terraform_apply_datasource_resource.png` — show the successful creation of the subnet in the default VPC.

#### B. Destroy, refresh, plan, and reapply

1. Destroy only the subnet you created in the default VPC. Check the target in the plan before approving.

   ```bash
   terraform destroy -target=aws_subnet.dev_subnet_1_existing
   ```

   - Save screenshot as: `task4_terraform_destroy_targeted.png` — show the target and the successful deletion of one resource.

2. Refresh Terraform's view of the remaining resources:

   ```bash
   terraform refresh
   ```

   - Save screenshot as: `task4_terraform_refresh_state.png` — show the command and refresh output.

3. Apply the configuration to recreate the targeted subnet:

   ```bash
   terraform apply
   ```

   - Save screenshot as: `task4_terraform_apply_after_refresh.png` — show successful recreation of the subnet.

4. Destroy all resources managed by this lab's configuration. Review the plan and type `yes` when prompted.

   ```bash
   terraform destroy
   ```

   - Save screenshot as: `task4_terraform_destroy_all.png` — show the successful destroy result for the lab VPC and two lab subnets.

5. Preview what Terraform will create from `main.tf`:

   ```bash
   terraform plan
   ```

   - Save screenshot as: `task4_terraform_plan_output.png` — show the plan summary for recreating the resources.

6. Apply again:

   ```bash
   terraform apply
   ```

   - Save screenshot as: `task4_terraform_apply_after_destroy.png` — show the resources created again.

#### C. Add and remove tags

1. Add the `tags` maps shown below to the existing resource blocks in `main.tf`. Keep the provider and data source blocks.

   ```hcl
   resource "aws_vpc" "development_vpc" {
     cidr_block = "10.0.0.0/16"
     tags = {
       Name    = "development"
       vpc_env = "dev"
     }
   }

   resource "aws_subnet" "dev_subnet_1" {
     vpc_id            = aws_vpc.development_vpc.id
     cidr_block        = "10.0.10.0/24"
     availability_zone = "ap-southeast-1a"
     tags = {
       Name = "subnet-1-dev"
     }
   }

   resource "aws_subnet" "dev_subnet_1_existing" {
     vpc_id            = data.aws_vpc.existing_vpc.id
     cidr_block        = "172.31.48.0/20"
     availability_zone = "ap-southeast-1a"
     tags = {
       Name = "subnet-1-default"
     }
   }
   ```

   - Save screenshot as: `task4_main_tf_tagging.png` — show the tag maps in the three resource blocks.

2. Refresh and apply the tag changes. The `-auto-approve` flag skips the confirmation prompt.

   ```bash
   terraform refresh
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task4_terraform_apply_tagging.png` — show the successful application of the tag changes.

3. Remove `vpc_env = "dev"` from the `development_vpc` tags in `main.tf`. Keep the `Name` tag. Plan the change:

   ```bash
   terraform plan
   ```

   - Save screenshot as: `task4_terraform_plan_remove_tag.png` — show the plan removing `vpc_env`.

   Apply the change:

   ```bash
   terraform apply
   ```

   - Save screenshot as: `task4_terraform_apply_remove_tag.png` — show that the change applied successfully.

**Screenshots Required:**

- `task4_main_tf_datasource_resource_add.png`
- `task4_terraform_apply_datasource_resource.png`
- `task4_terraform_destroy_targeted.png`
- `task4_terraform_refresh_state.png`
- `task4_terraform_apply_after_refresh.png`
- `task4_terraform_destroy_all.png`
- `task4_terraform_plan_output.png`
- `task4_terraform_apply_after_destroy.png`
- `task4_main_tf_tagging.png`
- `task4_terraform_apply_tagging.png`
- `task4_terraform_plan_remove_tag.png`
- `task4_terraform_apply_remove_tag.png`

---

## Task 5: Inspect Terraform State and Backups

Goal: Compare state before and after provisioning and use Terraform's state commands to inspect resources.

### Steps

1. Destroy the lab resources:

   ```bash
   terraform destroy
   ```

   - Save screenshot as: `task5_terraform_destroy.png` — show the successful destroy result.

2. View the current state after destroy:

   ```bash
   cat terraform.tfstate
   ```

   - Save screenshot as: `task5_terraform_state_file_empty.png` — show that the current state's `resources` list is empty. The state file itself still contains metadata.

   View the prior snapshot:

   ```bash
   cat terraform.tfstate.backup
   ```

   - Save screenshot as: `task5_terraform_state_backup_prev.png` — show representative resource entries from the backup.

3. Recreate the resources:

   ```bash
   terraform apply
   ```

   - Save screenshot as: `task5_terraform_apply_recreated.png` — show the successful apply result.

4. Compare the current state with the backup after reapplying:

   ```bash
   cat terraform.tfstate
   ```

   - Save screenshot as: `task5_terraform_state_file_populated.png` — show the current state with the recreated resources.

   ```bash
   cat terraform.tfstate.backup
   ```

   - Save screenshot as: `task5_terraform_state_backup_empty.png` — show the backup snapshot from before the recreate.

5. List the addresses in Terraform state:

   ```bash
   terraform state list
   ```

   - Save screenshot as: `task5_terraform_state_list.png` — show the list of resource addresses.

6. Show the attributes for one address from the list, such as `aws_vpc.development_vpc`:

   ```bash
   terraform state show aws_vpc.development_vpc
   ```

   - Save screenshot as: `task5_terraform_state_show_resource.png` — show the attributes of the selected resource.

7. For reference only, do not run `terraform state rm <resource-name>`. It removes an entry from state while leaving the AWS resource in place.

**Screenshots Required:**

- `task5_terraform_destroy.png`
- `task5_terraform_state_file_empty.png`
- `task5_terraform_state_backup_prev.png`
- `task5_terraform_apply_recreated.png`
- `task5_terraform_state_file_populated.png`
- `task5_terraform_state_backup_empty.png`
- `task5_terraform_state_list.png`
- `task5_terraform_state_show_resource.png`

---

## Task 6: Report VPC and Subnet Attributes with Terraform Outputs

Goal: Use output blocks to report IDs, ARNs, and attributes from the resources in your configuration.

### Steps

1. Add these output blocks to `main.tf`:

   ```hcl
   output "dev-vpc-id" {
     value = aws_vpc.development_vpc.id
   }
   output "dev-subnet-id" {
     value = aws_subnet.dev_subnet_1.id
   }
   output "dev-vpc-arn" {
     value = aws_vpc.development_vpc.arn
   }
   output "dev-subnet-arn" {
     value = aws_subnet.dev_subnet_1.arn
   }
   ```

   Apply the configuration:

   ```bash
   terraform apply
   ```

   - Save screenshot as: `task6_terraform_outputs_basic.png` — show the VPC and subnet IDs and ARNs in the outputs.

2. Keep those blocks and add outputs for `cidr_block`, `region`, `tags.Name`, and `tags_all` for each resource. The AWS provider v6 exposes the `region` attribute. The subnet's region is `ap-southeast-1`, and its availability zone is `ap-southeast-1a`.

   ```hcl
   output "dev-vpc-cidr_block" {
     value = aws_vpc.development_vpc.cidr_block
   }
   output "dev-vpc-region" {
     value = aws_vpc.development_vpc.region
   }
   output "dev-vpc-tags_name" {
     value = aws_vpc.development_vpc.tags["Name"]
   }
   output "dev-vpc-tags_all" {
     value = aws_vpc.development_vpc.tags_all
   }
   output "dev-subnet-cidr_block" {
     value = aws_subnet.dev_subnet_1.cidr_block
   }
   output "dev-subnet-region" {
     value = aws_subnet.dev_subnet_1.region
   }
   output "dev-subnet-tags_name" {
     value = aws_subnet.dev_subnet_1.tags["Name"]
   }
   output "dev-subnet-tags_all" {
     value = aws_subnet.dev_subnet_1.tags_all
   }
   ```

   Apply again:

   ```bash
   terraform apply
   ```

   - Save screenshot as: `task6_expanded_outputs.png` — show the expanded outputs for both resources.

**Screenshots Required:**

- `task6_terraform_outputs_basic.png`
- `task6_expanded_outputs.png`

---

## Cleanup: Remove Lab Resources and Check State

### Steps

1. In the same Terraform working directory, destroy all resources managed by this lab. Review the plan and approve the destroy.

   ```bash
   terraform destroy
   ```

   - Save screenshot as: `cleanup_destroy_resources.png` — show the successful destroy result.

2. Check the current state and the backup:

   ```bash
   cat terraform.tfstate
   ```

   ```bash
   cat terraform.tfstate.backup
   ```

   - Save screenshot as: `cleanup_state_files.png` — show both commands and the relevant state entries. Confirm that the current state's `resources` list is empty.

3. Compare these files with the state and backup you inspected after reapplying in Task 5. If you reapply to repeat that comparison, repeat Steps 1 and 2 afterward and capture the final cleanup evidence.

**Screenshots Required:**

- `cleanup_destroy_resources.png`
- `cleanup_state_files.png`

---

## Troubleshooting and Notes

- If your Codespace is missing, verify the active GitHub account and check that the Codespace belongs to your `CC` repository.
- If AWS CLI or Terraform reaches the wrong account or region, check the configuration and repeat `aws sts get-caller-identity` before applying or destroying resources.
- If Terraform cannot find the default VPC or the Task 4 subnet range is already in use, check the VPC in `ap-southeast-1` with your instructor. Keep existing AWS resources in place.
- The `terraform refresh` command is retained for the state exercise. HashiCorp recommends `terraform apply -refresh-only` for new workflows.
- If `region` is unavailable in the Task 6 outputs, check that `terraform init` selected AWS provider v6 or later. A subnet's region and availability zone are different values.
- Keep the current state file until you have finished cleanup. A backup reflects previous state and may still list deleted resources.

References: [GitHub CLI and Codespaces](https://docs.github.com/en/codespaces/developing-in-a-codespace/using-github-codespaces-with-github-cli), [AWS CLI configuration files](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html), [AWS CLI subnet filters](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-subnets.html), [Install Terraform](https://developer.hashicorp.com/terraform/install), [Terraform refresh](https://developer.hashicorp.com/terraform/cli/commands/refresh), and [Terraform AWS provider region support](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/enhanced-region-support).

---

## Summary

- You connected to your Codespace and set up AWS CLI and Terraform.
- You created and verified a VPC and subnets, updated tags, and practiced targeted destruction and recreation.
- You inspected state and backups, reported resource attributes, and removed the lab resources.

## Submission

1. Prepare a solution document with your complete name, registration number, course code, section, and GitHub username on the title page. Add headings for Tasks 1–6 and cleanup. Insert evidence in lab order and add a short caption below each screenshot.
2. Export the document as `Lab10_Solution.pdf` and save it in `Labs/Lab10/`.
3. Keep every original screenshot in `Labs/Lab10/screenshots/`. Check the evidence and PDF for credential values before committing.
4. In your local `CC` repository, run:

   ```powershell
   git status
   ```

   ```powershell
   git add -- Labs/Lab10/README.md Labs/Lab10/screenshots
   ```

   ```powershell
   git add -f -- Labs/Lab10/Lab10_Solution.pdf
   ```

   ```powershell
   git commit -m "Submit Lab 10 evidence"
   ```

   ```powershell
   git push origin main
   ```

5. Open your `CC` repository on GitHub and confirm that `Labs/Lab10/` contains the complete submission.
6. When cleanup is complete and your work is saved, stop your Codespace from Windows PowerShell. Replace `CODESPACE_NAME` with its name from Task 1.

   ```powershell
   gh codespace stop -c CODESPACE_NAME
   ```

---

## Final Submission Checklist

- [ ] `README.md` remains inside `Labs/Lab10/`.
- [ ] `Lab10_Solution.pdf` is inside `Labs/Lab10/` and opens correctly.
- [ ] All 40 required screenshots are inside `Labs/Lab10/screenshots/` with the listed filenames.
- [ ] Terminal evidence follows the screenshot and identity rules.
- [ ] The PDF includes Tasks 1–6 and the AWS cleanup evidence.
- [ ] I destroyed the VPC and both subnets created for this lab and verified the current state.
- [ ] My evidence and Git repository contain no credentials or Terraform state files.
- [ ] I committed and pushed the full lab directory to my GitHub repository named exactly `CC`.
