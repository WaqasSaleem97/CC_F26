# Lab 11: Terraform Variables, Collections, and EC2 Provisioning

**Estimated duration:** 3 hours  
**Submission repository:** `CC`  
**Submission directory:** `Labs/Lab11`  
**Screenshot directory:** `Labs/Lab11/screenshots`

Use GitHub CLI on your Windows host to connect to the Codespace for your `CC` repository. Run the Terraform and AWS CLI commands in the Linux Codespace. Keep your submission files in your existing `CC` repository.

## Lab Objective

Practice Terraform inputs, locals, outputs, and state, then use Terraform to provision a network and an EC2 instance that serves nginx.

By the end of this lab, you will be able to:

- test Terraform variable precedence, validation, and defaults;
- observe how sensitive and ephemeral inputs behave;
- define project locals and use maps, objects, lists, tuples, sets, nulls, and dynamic values;
- exclude Terraform state and private files from Git;
- provision a VPC, subnet, internet gateway, routes, security group, and EC2 instance in AWS;
- connect over SSH and compare inline and file based EC2 user data; and
- verify the lab setup and remove the resources after the exercise.

## Prerequisites

- A Windows host with PowerShell, a browser, and a local checkout of your GitHub repository named exactly `CC`.
- GitHub CLI and Codespaces access for your `CC` repository, following [Lab 10, Task 1](../Lab10/README.md#task-1-set-up-github-cli-and-connect-to-a-codespace).
- AWS CLI and Terraform installed in the Codespace, following [Lab 10, Task 2](../Lab10/README.md#task-2-install-aws-cli-and-terraform-and-configure-the-aws-provider). Use Terraform 1.10 or later for the ephemeral variable exercise.
- An AWS lab operator with permission to inspect subnets and to create and remove the lab VPC, networking resources, EC2 instance, and key pairs in `ap-southeast-1`. Task 3 needs the ID of an existing public subnet in `ap-southeast-1a`.

Use your assigned AWS lab account and complete cleanup when you finish the exercise.

## Required Folder Structure

Your completed Lab 11 directory must follow this structure:

```text
CC/
└── Labs/
    └── Lab11/
        ├── README.md
        ├── Lab11_Solution.pdf
        └── screenshots/
            ├── taskA_codespace_create_and_list.png
            └── ...
```

Keep the original evidence in `Labs/Lab11/screenshots/`. The `Labs/Lab11/workspace/` directory is where you do the Terraform work in your Codespace. You may also submit your configuration, script, and workspace `.gitignore`. Leave private keys, `terraform.tfvars`, provider downloads, and state files out of Git.

## Task List

- [Screenshot Rules](#screenshot-rules)
- [Required Screenshot Filenames](#required-screenshot-filenames)
- [Getting Started](#getting-started)
- [Task 0: Set Up the Codespace](#task-0-set-up-the-codespace)
- [Task 1: Configure the AWS Provider and Test Variable Precedence](#task-1-configure-the-aws-provider-and-test-variable-precedence)
- [Task 2: Validate Variables and Compare Sensitive and Ephemeral Values](#task-2-validate-variables-and-compare-sensitive-and-ephemeral-values)
- [Task 3: Define Project Variables, Locals, and Outputs](#task-3-define-project-variables-locals-and-outputs)
- [Task 4: Use Map and Object Variables](#task-4-use-map-and-object-variables)
- [Task 5: Compare Lists, Tuples, and Sets](#task-5-compare-lists-tuples-and-sets)
- [Task 6: Use Null and Dynamic Variable Types](#task-6-use-null-and-dynamic-variable-types)
- [Task 7: Ignore State, Provider Files, and Private Keys in Git](#task-7-ignore-state-provider-files-and-private-keys-in-git)
- [Task 8: Create a VPC, Subnet, and Internet Route](#task-8-create-a-vpc-subnet-and-internet-route)
- [Task 9: Launch EC2 and Install nginx with User Data](#task-9-launch-ec2-and-install-nginx-with-user-data)
- [Cleanup: Destroy Lab Resources and Check the Workspace](#cleanup-destroy-lab-resources-and-check-the-workspace)
- [Troubleshooting and Notes](#troubleshooting-and-notes)
- [Summary](#summary)
- [Submission](#submission)
- [Final Submission Checklist](#final-submission-checklist)

---

## Screenshot Rules

1. Save every required screenshot inside `Labs/Lab11/screenshots/`.
2. Use the exact filename and capitalization specified for each step.
3. Terminal evidence must show the actual prompt, requested command, and relevant output.
4. Show your registered GitHub username in the GitHub CLI account check. Show the actual Codespace prompt or `ec2-user` prompt as requested for remote work.
5. GitHub username comparison is case-insensitive, but its spelling must match your Student Marks Portal registration.
6. Use `ap-southeast-1` for AWS console checks. Include the browser address bar for the nginx page.
7. When commands or windows are grouped into one screenshot, include the requested evidence together. For long output, show the command and the relevant entries.
8. Keep evidence readable and unedited. Place the browser and terminal side by side when both are required.
9. Keep real passwords, access keys, tokens, device codes, private keys, and AWS credential files out of your screenshots and Git. Use the dummy token in Task 2.
10. Capture your own work. Do not copy or reuse another student's evidence.
11. Commit and push the complete `Labs/Lab11` submission before the deadline.

Missing, unclear, incorrectly named, misplaced, edited, or copied evidence may receive zero marks for the affected check.

### Required Screenshot Filenames

These are the 64 required Lab 11 guided-task screenshot filenames, including cleanup evidence. Save them inside `Labs/Lab11/screenshots/` using the exact names below. Exam evaluation screenshots, if assigned separately, are not graded as part of this lab.

```text
taskA_codespace_create_and_list.png
taskA_codespace_ssh_connected.png
task1_touch_main_tf.png
task1_main_tf_provider.png
task1_terraform_init.png
task1_variable_and_output_added.png
task1_apply_prompt_for_var.png
task1_apply_with_default.png
task1_env_var_set_and_apply.png
task1_terraform_tfvars_and_apply.png
task1_var_override_with_dash_var.png
task1_printenv_tf_var_and_unset.png
task2_subnet_variable_with_validation.png
task2_subnet_validation_error.png
task2_api_token_variable_added.png
task2_api_token_apply_sensitive.png
task2_check_terraform_state_api_token.png
task2_api_token_ephemeral_error.png
task2_api_token_default_apply.png
task3_variables_added.png
task3_terraform_tfvars_populated.png
task3_locals_tf_created.png
task3_outputs_apply.png
task4_tags_variable_added.png
task4_tags_output.png
task4_server_config_output.png
task5_collections_defined.png
task5_compare_collections.png
task5_locals_mutations.png
task5_mutation_comparison.png
task6_optional_tag_variable.png
task6_locals_merge.png
task6_optional_tag_no_value.png
task6_optional_tag_with_value.png
task6_dynamic_value_string.png
task6_dynamic_value_number.png
task6_dynamic_value_list.png
task6_dynamic_value_map.png
task6_dynamic_value_null.png
task7_gitignore_created.png
task8_clean_files.png
task8_variables_recreated.png
task8_vpc_resources_added.png
task8_subnet_resources_added.png
task8_terraform_tfvars_vpc_values.png
task8_vpc_subnet_apply.png
task8_igw_route_table_before_apply.png
task8_igw_route_table_after_apply.png
task8_association_apply.png
task8_default_route_table.png
task8_default_route_table_apply.png
task9_my_ip_variable_added.png
task9_public_ip_curl.png
task9_security_group_apply.png
task9_keypair_created_and_saved.png
task9_instance_type_set.png
task9_ec2_apply_and_public_ip.png
task9_ssh_into_ec2.png
task9_ssh_keypair_and_ssh.png
task9_nginx_local_curl.png
task9_nginx_browser_page.png
cleanup_destroy.png
cleanup_state_files.png
cleanup_verify_no_secrets.png
```

## Getting Started

1. In Windows PowerShell, open the root of your local `CC` checkout and create the evidence directory:

   ```powershell
   New-Item -ItemType Directory -Force -Path .\Labs\Lab11\screenshots | Out-Null
   ```

2. Save this lab README at `Labs/Lab11/README.md`. Capture your evidence on Windows and keep the submission files in your local checkout.
3. Complete the tasks in order. Use the Lab 11 workspace for Terraform and the same AWS account and region through cleanup.

---

## Task 0: Set Up the Codespace

Goal: Use the Codespace for your existing `CC` repository and prepare a separate Terraform workspace for Lab 11.

### Steps

1. In Windows PowerShell, use the GitHub CLI account you set up in [Lab 10, Task 1](../Lab10/README.md#task-1-set-up-github-cli-and-connect-to-a-codespace). Reuse your `CC` Codespace. If you need to create one, replace `GITHUB_USERNAME` and run:

   ```powershell
   gh codespace create --repo GITHUB_USERNAME/CC --branch main
   ```

   Verify the active GitHub account and list your Codespaces:

   ```powershell
   gh auth status --hostname github.com
   ```

   ```powershell
   gh codespace list
   ```

   - Save screenshot as: `taskA_codespace_create_and_list.png` — show your GitHub username and the Codespace for your `CC` repository. Include the creation result if you created it in this lab.

2. Open the Codespace and select it when prompted:

   ```powershell
   gh codespace ssh
   ```

   - Save screenshot as: `taskA_codespace_ssh_connected.png` — show the command and the Linux Codespace prompt after connecting.

3. In the Codespace terminal, open the root of your `CC` checkout, normally `/workspaces/CC`. Create a new working directory for this lab and open it:

   ```bash
   mkdir -p Labs/Lab11/workspace
   ```

   ```bash
   cd Labs/Lab11/workspace
   ```

   Use this directory for Tasks 1–9 and cleanup. Use the AWS CLI and Terraform setup from [Lab 10, Task 2](../Lab10/README.md#task-2-install-aws-cli-and-terraform-and-configure-the-aws-provider), with `ap-southeast-1` as the default AWS region. Keep state from other labs out of this directory.

**Screenshots Required:**

- `taskA_codespace_create_and_list.png`
- `taskA_codespace_ssh_connected.png`

---

## Task 1: Configure the AWS Provider and Test Variable Precedence

Goal: Compare a Terraform variable's default, environment value, variable file value, and command line override.

### Steps

1. Create the Terraform configuration file in the Lab 11 workspace:

   ```bash
   touch main.tf
   ```

   - Save screenshot as: `task1_touch_main_tf.png` — show the command in your Lab 11 workspace.

2. Open `main.tf` in your editor and add the AWS provider block:

   ```hcl
   provider "aws" {
     shared_config_files      = ["~/.aws/config"]
     shared_credentials_files = ["~/.aws/credentials"]
   }
   ```

   - Save screenshot as: `task1_main_tf_provider.png` — show the saved provider block.

3. Initialize Terraform:

   ```bash
   terraform init
   ```

   - Save screenshot as: `task1_terraform_init.png` — show the successful initialization.

4. Add a string variable and an output to `main.tf`:

   ```hcl
   variable "subnet_cidr_block" {
     type = string
   }

   output "subnet_cidr_block_output" {
     value = var.subnet_cidr_block
   }
   ```

   - Save screenshot as: `task1_variable_and_output_added.png` — show both blocks in `main.tf`.

5. Apply without a default:

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task1_apply_prompt_for_var.png` — show Terraform prompting for `subnet_cidr_block`.

   After capturing the prompt, enter `10.0.0.0/24` to finish the apply.

6. Replace the variable block with the version below. Keep the output block.

   ```hcl
   variable "subnet_cidr_block" {
     type    = string
     default = "10.0.0.0/24"
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task1_apply_with_default.png` — show the output using `10.0.0.0/24` without a variable prompt.

7. Set an environment value and apply again:

   ```bash
   export TF_VAR_subnet_cidr_block=10.0.20.0/24
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task1_env_var_set_and_apply.png` — show the export, the apply, and the output value `10.0.20.0/24`.

8. Create `terraform.tfvars`:

   ```bash
   touch terraform.tfvars
   ```

   Write this assignment in the file, then save it:

   ```hcl
   subnet_cidr_block = "10.0.30.0/24"
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task1_terraform_tfvars_and_apply.png` — show the `terraform.tfvars` assignment and the apply output using `10.0.30.0/24`.

9. Override the value on the command line:

   ```bash
   terraform apply -auto-approve -var "subnet_cidr_block=10.0.40.0/24"
   ```

   - Save screenshot as: `task1_var_override_with_dash_var.png` — show the command and the output using `10.0.40.0/24`.

10. Check and unset the environment variable. Keep `terraform.tfvars` for the next task.

    ```bash
    printenv | grep '^TF_VAR_subnet_cidr_block='
    ```

    ```bash
    unset TF_VAR_subnet_cidr_block
    ```

    ```bash
    printenv | grep '^TF_VAR_subnet_cidr_block='
    ```

    - Save screenshot as: `task1_printenv_tf_var_and_unset.png` — show the value before `unset` and the empty result afterward.

**Screenshots Required:**

- `task1_touch_main_tf.png`
- `task1_main_tf_provider.png`
- `task1_terraform_init.png`
- `task1_variable_and_output_added.png`
- `task1_apply_prompt_for_var.png`
- `task1_apply_with_default.png`
- `task1_env_var_set_and_apply.png`
- `task1_terraform_tfvars_and_apply.png`
- `task1_var_override_with_dash_var.png`
- `task1_printenv_tf_var_and_unset.png`

---

## Task 2: Validate Variables and Compare Sensitive and Ephemeral Values

Goal: Observe a validation error and compare terminal redaction with what Terraform writes to state.

### Steps

1. Replace the `subnet_cidr_block` variable block in `main.tf`. Keep its output and the valid `terraform.tfvars` value from Task 1.

   ```hcl
   variable "subnet_cidr_block" {
     type        = string
     default     = "10.0.0.0/24"
     description = "CIDR block to assign to the application subnet"
     sensitive   = false
     nullable    = false
     ephemeral   = false

     validation {
       condition     = can(cidrnetmask(var.subnet_cidr_block))
       error_message = "The subnet_cidr_block must be a valid CIDR notation string, such as 10.0.0.0/24."
     }
   }
   ```

   - Save screenshot as: `task2_subnet_variable_with_validation.png` — show the variable and its validation block.

2. Pass an invalid value to test the validation rule:

   ```bash
   terraform apply -auto-approve -var "subnet_cidr_block=10.0.0"
   ```

   - Save screenshot as: `task2_subnet_validation_error.png` — show the command and expected validation error.

3. Add the sensitive variable and output. Use the dummy value `my_API_session_Token` throughout this exercise. Keep actual credentials out of the Terraform configuration, command line, and evidence.

   ```hcl
   variable "api_session_token" {
     type        = string
     default     = ""
     description = "Short‑lived API session token used during apply operations"
     sensitive   = true
     nullable    = false
     ephemeral   = false

     validation {
       condition     = can(regex("^[A-Za-z0-9_-]{20,}$", var.api_session_token))
       error_message = "The API session token must be at least 20 characters and contain only letters, numbers, hyphens, or underscores."
     }
   }

   output "api_session_token_output" {
     value     = var.api_session_token
     sensitive = true
   }
   ```

   - Save screenshot as: `task2_api_token_variable_added.png` — show the variable and output marked sensitive.

4. Apply with the dummy token:

   ```bash
   terraform apply -auto-approve -var "api_session_token=my_API_session_Token"
   ```

   - Save screenshot as: `task2_api_token_apply_sensitive.png` — show the output marked `<sensitive>`.

5. Inspect the state for this exercise:

   ```bash
   cat terraform.tfstate
   ```

   For example, the `outputs` section contains:

   ```json
   {
     "api_session_token_output": {
       "value": "my_API_session_Token",
       "type": "string",
       "sensitive": true
     }
   }
   ```

   `sensitive` hides the value in normal terminal output. The dummy value is still stored in state.

   - Save screenshot as: `task2_check_terraform_state_api_token.png` — show only this lab's dummy token entry with `sensitive: true`.

6. In `variable "api_session_token"`, set `ephemeral = true`. Keep the root output in place and repeat the apply:

   ```bash
   terraform apply -auto-approve -var "api_session_token=my_API_session_Token"
   ```

   This error is expected. Terraform cannot use an ephemeral value in a root module output.

   - Save screenshot as: `task2_api_token_ephemeral_error.png` — show the error for the root output referencing an ephemeral variable.

7. Restore `ephemeral = false` in the variable block. Replace its default with `default = "my_API_session_Token"` and keep `sensitive = true`. Apply without a command line override:

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task2_api_token_default_apply.png` — show that apply succeeds with the dummy default and the output stays masked.

**Screenshots Required:**

- `task2_subnet_variable_with_validation.png`
- `task2_subnet_validation_error.png`
- `task2_api_token_variable_added.png`
- `task2_api_token_apply_sensitive.png`
- `task2_check_terraform_state_api_token.png`
- `task2_api_token_ephemeral_error.png`
- `task2_api_token_default_apply.png`

---

## Task 3: Define Project Variables, Locals, and Outputs

Goal: Combine project inputs into named values and report the results.

### Steps

1. Add the project variables to `main.tf`:

   ```hcl
   variable "environment" {}
   variable "project_name" {}
   variable "primary_subnet_id" {}
   variable "subnet_count" {}
   variable "monitoring" {}
   ```

   - Save screenshot as: `task3_variables_added.png` — show the five variable declarations.

2. Look up subnet IDs in `ap-southeast-1a`:

   ```bash
   aws ec2 describe-subnets \
     --filters "Name=availability-zone,Values=ap-southeast-1a" \
     --query "Subnets[].SubnetId" \
     --output text
   ```

   Choose an existing public subnet from the results. Add these assignments to `terraform.tfvars`, replacing the example subnet ID with your own. Keep the assignments from the earlier tasks.

   ```hcl
   environment = "dev"
   project_name = "lab_work"
   primary_subnet_id = "subnet-EXAMPLE1234567890"
   subnet_count = 3
   monitoring = true
   ```

   - Save screenshot as: `task3_terraform_tfvars_populated.png` — show the subnet lookup and the matching value in `terraform.tfvars`.

3. Add the project locals in a file named `locals.tf`:

   ```hcl
   locals {
     resource_name         = "${var.project_name}-${var.environment}"
     primary_public_subnet = var.primary_subnet_id
     subnet_count          = var.subnet_count
     is_production         = var.environment == "prod"
     monitoring_enabled    = var.monitoring || local.is_production
   }
   ```

   - Save screenshot as: `task3_locals_tf_created.png` — show the saved `locals.tf` file.

4. Add the outputs to `main.tf` and apply:

   ```hcl
   output "resource_name" {
     value = local.resource_name
   }
   output "primary_public_subnet" {
     value = local.primary_public_subnet
   }
   output "subnet_count" {
     value = local.subnet_count
   }
   output "is_production" {
     value = local.is_production
   }
   output "monitoring_enabled" {
     value = local.monitoring_enabled
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task3_outputs_apply.png` — show all five project outputs.

**Screenshots Required:**

- `task3_variables_added.png`
- `task3_terraform_tfvars_populated.png`
- `task3_locals_tf_created.png`
- `task3_outputs_apply.png`

---

## Task 4: Use Map and Object Variables

Goal: Compare a map of string values with an object that has named attributes and types.

### Steps

1. Add a map variable and its output to `main.tf`:

   ```hcl
   variable "tags" {
     type = map(string)
   }

   output "tags" {
     value = var.tags
   }
   ```

   - Save screenshot as: `task4_tags_variable_added.png` — show the tags variable and output blocks.

2. Add the tag values in `terraform.tfvars` and apply:

   ```hcl
   tags = {
     Environment = "dev"
     Project     = "sample-app"
     Owner       = "platform-team"
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task4_tags_output.png` — show the returned tags.

3. Add the object variable and output to `main.tf`:

   ```hcl
   variable "server_config" {
     type = object({
       name            = string
       instance_type   = string
       monitoring      = bool
       storage_gb      = number
       backup_enabled  = bool
     })
   }

   output "server_config" {
     value = var.server_config
   }
   ```

   Add its value in `terraform.tfvars`:

   ```hcl
   server_config = {
     name            = "web-server"
     instance_type   = "t3.micro"
     monitoring      = true
     storage_gb      = 20
     backup_enabled  = false
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task4_server_config_output.png` — show the `server_config` object in the output.

**Screenshots Required:**

- `task4_tags_variable_added.png`
- `task4_tags_output.png`
- `task4_server_config_output.png`

---

## Task 5: Compare Lists, Tuples, and Sets

Goal: Observe the ordering, element types, and duplicates in Terraform collections, then derive new collection values with locals.

| Feature         | List | Tuple | Set |
|-----------------|:----:|:-----:|:---:|
| Order preserved | ✅   | ✅    | ❌  |
| Allows duplicates | ✅ | ✅    | ❌  |
| Mixed types     | ❌   | ✅    | ❌  |
| Fixed size      | ❌   | ✅    | ❌  |
| Mutable         | ✅   | ❌    | ✅  |
| Best for        | **Flexible sequences** | **Structured records** | **Unique collections** |

### Steps

1. Define three collection variables and an output in `main.tf`:

   ```hcl
   variable "server_names" {
     type    = list(string)
     default = ["web-2", "web-1", "web-2"]
   }

   variable "server_metadata" {
     type    = tuple([string, number, bool])
     default = ["web-1", 4, true]
   }

   variable "availability_zones" {
     type    = set(string)
     default = ["ap-southeast-1b", "ap-southeast-1a", "ap-southeast-1b"]
   }

   output "compare_collections" {
     value = {
       list_example  = var.server_names
       tuple_example = var.server_metadata
       set_example   = var.availability_zones
     }
   }
   ```

   - Save screenshot as: `task5_collections_defined.png` — show the list, tuple, set, and comparison output.

2. Apply and compare the results. Check which collections retain duplicates and which preserve order.

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task5_compare_collections.png` — show the three collections in the output.

3. Add a new `locals` block to `locals.tf`. Keep the earlier project locals. Use `concat` for sequences and `setunion` for a set. The original variable values stay the same.

   ```hcl
   locals {
     mutated_list  = concat(var.server_names, ["web-3"])
     mutated_tuple = concat(var.server_metadata, ["web-2"])
     mutated_set   = setunion(var.availability_zones, ["ap-southeast-1c"])
   }
   ```

   - Save screenshot as: `task5_locals_mutations.png` — show the three derived values in `locals.tf`.

4. Add the comparison output to `main.tf` and apply:

   ```hcl
   output "mutation_comparison" {
     value = {
       original_tuple = var.server_metadata
       mutated_tuple  = local.mutated_tuple
     }
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task5_mutation_comparison.png` — show the original tuple and the result with `web-2` appended.

**Screenshots Required:**

- `task5_collections_defined.png`
- `task5_compare_collections.png`
- `task5_locals_mutations.png`
- `task5_mutation_comparison.png`

---

## Task 6: Use Null and Dynamic Variable Types

Goal: Use a nullable value for an optional tag and compare inputs declared with type `any`.

### Steps

#### A. Optional tag

1. Add a nullable variable to `main.tf`:

   ```hcl
   variable "optional_tag" {
     type        = string
     description = "A tag that may or may not be provided"
     default     = null
   }
   ```

   - Save screenshot as: `task6_optional_tag_variable.png` — show the optional variable with the `null` default.

2. Add these locals in `locals.tf`. Keep the earlier locals.

   ```hcl
   locals {
     server_tags = merge(
       { Name = "web-server" },
       var.optional_tag != null ? { Custom = var.optional_tag } : {}
     )
   }
   ```

   - Save screenshot as: `task6_locals_merge.png` — show the merge expression and conditional tag.

3. Add the output to `main.tf` and apply with no `optional_tag` assignment in `terraform.tfvars`:

   ```hcl
   output "optional_tag" {
     value = local.server_tags
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task6_optional_tag_no_value.png` — show the `Name` tag in the output.

4. Set the optional tag in `terraform.tfvars` and apply again:

   ```hcl
   optional_tag = "dev"
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task6_optional_tag_with_value.png` — show the `Custom` tag alongside `Name`.

#### B. Dynamic input

Add the following variable and output to `main.tf`:

```hcl
variable "dynamic_value" {
  type        = any
  description = "A variable that can accept any data type"
  default     = null
}

output "value_received" {
  value = var.dynamic_value
}
```

1. **String.** Set `dynamic_value` in `terraform.tfvars` to the following value. Replace its previous assignment each time.

   ```hcl
   dynamic_value = "hello"
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task6_dynamic_value_string.png` — show the output for `"hello"`.

2. **Number.** Set `dynamic_value` in `terraform.tfvars` to the following value. Replace its previous assignment each time.

   ```hcl
   dynamic_value = 42
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task6_dynamic_value_number.png` — show the output for `42`.

3. **List.** Set `dynamic_value` in `terraform.tfvars` to the following value. Replace its previous assignment each time.

   ```hcl
   dynamic_value = ["a", "b", "c"]
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task6_dynamic_value_list.png` — show the three values in order.

4. **Object.** Set `dynamic_value` in `terraform.tfvars` to the following value. Replace its previous assignment each time.

   ```hcl
   dynamic_value = {
     name = "server"
     cpu  = 4
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task6_dynamic_value_map.png` — show both attributes in the output.

5. **Null.** Set `dynamic_value` in `terraform.tfvars` to the following value. Replace its previous assignment each time.

   ```hcl
   dynamic_value = null
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task6_dynamic_value_null.png` — show the apply result indicating that `value_received` was removed or is no longer displayed.

**Screenshots Required:**

- `task6_optional_tag_variable.png`
- `task6_locals_merge.png`
- `task6_optional_tag_no_value.png`
- `task6_optional_tag_with_value.png`
- `task6_dynamic_value_string.png`
- `task6_dynamic_value_number.png`
- `task6_dynamic_value_list.png`
- `task6_dynamic_value_map.png`
- `task6_dynamic_value_null.png`

---

## Task 7: Ignore State, Provider Files, and Private Keys in Git

Goal: Exclude generated and private files from the Terraform workspace in Git.

### Steps

1. In `Labs/Lab11/workspace/`, create its own `.gitignore`:

   ```bash
   touch .gitignore
   ```

2. Add the entries below to that file. Keep this file in place when you move to the infrastructure tasks.

   ```text
   .terraform/
   *.tfstate
   *.tfstate.*
   *.tfvars
   *.pem
   ```

   - Save screenshot as: `task7_gitignore_created.png` — show the saved rules in the workspace `.gitignore`.

**Screenshots Required:**

- `task7_gitignore_created.png`

---

## Task 8: Create a VPC, Subnet, and Internet Route

Goal: Build the network for Task 9 and compare a custom route table with the VPC's main route table.

### Steps

1. Clear the variable assignments from `terraform.tfvars` and the practice locals from `locals.tf`. Replace `main.tf` with the provider block below. Keep the workspace `.gitignore` and the state files in place.

   ```hcl
   provider "aws" {
     shared_config_files      = ["~/.aws/config"]
     shared_credentials_files = ["~/.aws/credentials"]
   }
   ```

   - Save screenshot as: `task8_clean_files.png` — show the provider-only `main.tf` and the cleared variable and locals files.

2. Add the four infrastructure variables below the provider block:

   ```hcl
   variable "vpc_cidr_block" {}
   variable "subnet_cidr_block" {}
   variable "availability_zone" {}
   variable "env_prefix" {}
   ```

   - Save screenshot as: `task8_variables_recreated.png` — show the four declarations in `main.tf`.

3. Add the new VPC to `main.tf`:

   ```hcl
   resource "aws_vpc" "myapp_vpc" {
     cidr_block = var.vpc_cidr_block
     tags = {
       Name = "${var.env_prefix}-vpc"
     }
   }
   ```

   - Save screenshot as: `task8_vpc_resources_added.png` — show the VPC resource block.

4. Add the subnet resource. It references the VPC you just declared.

   ```hcl
   resource "aws_subnet" "myapp_subnet_1" {
     vpc_id            = aws_vpc.myapp_vpc.id
     cidr_block        = var.subnet_cidr_block
     availability_zone = var.availability_zone
     tags = {
       Name = "${var.env_prefix}-subnet-1"
     }
   }
   ```

   - Save screenshot as: `task8_subnet_resources_added.png` — show the subnet block and its VPC reference.

5. Set the following values in `terraform.tfvars`:

   ```hcl
   vpc_cidr_block    = "10.0.0.0/16"
   subnet_cidr_block = "10.0.10.0/24"
   availability_zone = "ap-southeast-1a"
   env_prefix        = "dev"
   ```

   - Save screenshot as: `task8_terraform_tfvars_vpc_values.png` — show the VPC CIDR, subnet CIDR, Availability Zone, and prefix.

6. Initialize if needed and apply:

   ```bash
   terraform init
   ```

   ```bash
   terraform apply -auto-approve
   ```

   Open the VPC console in `ap-southeast-1` and verify that `dev-vpc` and `dev-subnet-1` exist.

   - Save screenshot as: `task8_vpc_subnet_apply.png` — show the successful apply and the lab VPC or subnet in the console.

7. Add an internet gateway and a custom route table to `main.tf`:

   ```hcl
   resource "aws_internet_gateway" "myapp_igw" {
     vpc_id = aws_vpc.myapp_vpc.id
     tags = {
       Name = "${var.env_prefix}-igw"
     }
   }

   resource "aws_route_table" "myapp_route_table" {
     vpc_id = aws_vpc.myapp_vpc.id

     route {
       cidr_block = "0.0.0.0/0"
       gateway_id = aws_internet_gateway.myapp_igw.id
     }

     tags = {
       Name = "${var.env_prefix}-rt"
     }
   }
   ```

   Before applying, inspect the internet gateways and route tables for the lab VPC in the console.

   - Save screenshot as: `task8_igw_route_table_before_apply.png` — show the lab VPC's current networking before the new gateway and custom route table are created.

   Apply and verify that the gateway is attached and the custom table contains the default route:

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task8_igw_route_table_after_apply.png` — show the successful apply and the new gateway or route table in the console.

8. Associate the custom route table with the subnet:

   ```hcl
   resource "aws_route_table_association" "a_rtb_subnet" {
     subnet_id      = aws_subnet.myapp_subnet_1.id
     route_table_id = aws_route_table.myapp_route_table.id
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   In the VPC console, select the lab subnet and verify its route table association.

   - Save screenshot as: `task8_association_apply.png` — show the successful creation of the association.

9. Remove the custom `aws_route_table.myapp_route_table` and the `aws_route_table_association.a_rtb_subnet` blocks from `main.tf`. Keep the internet gateway. Add this block to manage the lab VPC's main route table:

   ```hcl
   resource "aws_default_route_table" "main_rt" {
     default_route_table_id = aws_vpc.myapp_vpc.default_route_table_id

     route {
       cidr_block = "0.0.0.0/0"
       gateway_id = aws_internet_gateway.myapp_igw.id
     }

     tags = {
       Name = "${var.env_prefix}-rt"
     }
   }
   ```

   - Save screenshot as: `task8_default_route_table.png` — show the main route table block pointing to the lab VPC and gateway.

   ```bash
   terraform apply -auto-approve
   ```

   Verify that the lab subnet now uses the main table and that its `0.0.0.0/0` route points to the lab gateway.

   - Save screenshot as: `task8_default_route_table_apply.png` — show the successful apply for the main route table update.

**Screenshots Required:**

- `task8_clean_files.png`
- `task8_variables_recreated.png`
- `task8_vpc_resources_added.png`
- `task8_subnet_resources_added.png`
- `task8_terraform_tfvars_vpc_values.png`
- `task8_vpc_subnet_apply.png`
- `task8_igw_route_table_before_apply.png`
- `task8_igw_route_table_after_apply.png`
- `task8_association_apply.png`
- `task8_default_route_table.png`
- `task8_default_route_table_apply.png`

---

## Task 9: Launch EC2 and Install nginx with User Data

Goal: Configure SSH access to a lab EC2 instance, compare two key pair workflows, and install nginx at launch.

### Steps

1. Add two variables to `main.tf`:

   ```hcl
   variable "my_ip" {}

   variable "instance_type" {}
   ```

   - Save screenshot as: `task9_my_ip_variable_added.png` — show the new variable declarations.

2. Get the Codespace's public IPv4 address:

   ```bash
   curl icanhazip.com
   ```

   Set these values in `terraform.tfvars`. Replace `<your_ip>` with the public IPv4 address. If the lookup returns an IPv6 address, rerun it with `curl -4 icanhazip.com`. Update the existing `availability_zone` and `env_prefix` assignments in place and keep the VPC and subnet CIDRs from Task 8.

   ```hcl
   my_ip         = "<your_ip>/32"
   instance_type = "t3.micro"
   availability_zone = "ap-southeast-1a"
   env_prefix = "dev"
   ```

   - Save screenshot as: `task9_public_ip_curl.png` — show the public IPv4 lookup and its matching `my_ip` assignment.

3. Add the security group configuration for the lab VPC. Allow SSH only from the Codespace IPv4 address and allow HTTP for the nginx test.

   ```hcl
   resource "aws_default_security_group" "myapp_sg" {
     vpc_id = aws_vpc.myapp_vpc.id

     ingress {
       from_port   = 22
       to_port     = 22
       protocol    = "tcp"
       cidr_blocks = [var.my_ip]
     }

     ingress {
       from_port   = 80
       to_port     = 80
       protocol    = "tcp"
       cidr_blocks = ["0.0.0.0/0"]
     }

     egress {
       from_port       = 0
       to_port         = 0
       protocol        = "-1"
       cidr_blocks     = ["0.0.0.0/0"]
       prefix_list_ids = []
     }

     tags = {
       Name = "${var.env_prefix}-sg"
     }
   }
   ```

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task9_security_group_apply.png` — show the successful apply and the SSH and HTTP rules for the lab VPC.

4. In the Lab 11 workspace, create a key pair using AWS CLI and save the private key to a file. Use a fresh name if `MyED25519Key` is already in use, and use that name consistently in the instance and cleanup commands.

   ```bash
   aws ec2 create-key-pair \
     --key-name MyED25519Key \
     --key-type ed25519 \
     --key-format pem \
     --query 'KeyMaterial' \
     --output text > MyED25519Key.pem
   ```

   ```bash
   chmod 600 MyED25519Key.pem
   ```

   The workspace's `*.pem` rule keeps this file out of Git. Keep the private key contents out of screenshots.

   - Save screenshot as: `task9_keypair_created_and_saved.png` — show the key creation and permissions commands, with the private key contents out of view.

5. In the EC2 console for `ap-southeast-1`, find an x86_64 Amazon Linux 2023 AMI. Replace the example AMI ID with the ID from that region. Add the instance and its output to `main.tf`:

   ```hcl
   resource "aws_instance" "myapp-server" {
     ami                         = "ami-EXAMPLE1234567890"
     instance_type               = var.instance_type
     subnet_id                   = aws_subnet.myapp_subnet_1.id
     vpc_security_group_ids      = [aws_default_security_group.myapp_sg.id]
     availability_zone           = var.availability_zone
     associate_public_ip_address = true
     key_name                    = "MyED25519Key"

     tags = {
       Name = "${var.env_prefix}-ec2-instance"
     }
   }

   output "aws_instance_public_ip" {
     value = aws_instance.myapp-server.public_ip
   }
   ```

   - Save screenshot as: `task9_instance_type_set.png` — show the instance configuration and its `var.instance_type` reference.

   ```bash
   terraform apply -auto-approve
   ```

   - Save screenshot as: `task9_ec2_apply_and_public_ip.png` — show the successful apply and `aws_instance_public_ip` result.

6. Connect from the Codespace. Replace `INSTANCE_PUBLIC_IPV4` with the current output.

   ```bash
   ssh -i MyED25519Key.pem ec2-user@INSTANCE_PUBLIC_IPV4
   ```

   - Save screenshot as: `task9_ssh_into_ec2.png` — show the command and the connected `ec2-user` prompt.

   After capturing the screenshot, exit the EC2 shell to return to the Codespace.

   ```bash
   exit
   ```

7. In the Codespace, generate the second SSH key pair. If `~/.ssh/id_ed25519` already exists, use a different filename and use its matching public key below.

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
   ```

   Add the following resource to `main.tf` to register the public key:

   ```hcl
   resource "aws_key_pair" "ssh_key" {
     key_name   = "serverkey"
     public_key = file("~/.ssh/id_ed25519.pub")
   }
   ```

   In the existing instance block, replace the `key_name` assignment:

   ```hcl
   key_name = aws_key_pair.ssh_key.key_name
   ```

   ```bash
   terraform apply -auto-approve
   ```

   Use the latest IP from the apply output for the next connection.

8. Connect using the newly registered key. SSH looks for `~/.ssh/id_ed25519` by default. If you used a different path in Step 7, pass it with `-i`.

   ```bash
   ssh ec2-user@INSTANCE_PUBLIC_IPV4
   ```

   - Save screenshot as: `task9_ssh_keypair_and_ssh.png` — show the successful SSH session using the generated key.

   Exit to the Codespace before editing Terraform again.

   ```bash
   exit
   ```

9. Add these settings inside the existing instance block. Enabling replacement on user data changes gives each script a fresh first boot.

   ```hcl
   user_data_replace_on_change = true
   user_data = <<-EOF
     #!/bin/bash
     yum update -y
     yum install -y nginx
     systemctl start nginx
     systemctl enable nginx
   EOF
   ```

   ```bash
   terraform apply -auto-approve
   ```

   Connect with the key from Step 8 and the latest public IP. After nginx starts, run this command in the EC2 shell:

   ```bash
   curl localhost
   ```

   - Save screenshot as: `task9_nginx_local_curl.png` — show the response from nginx inside the EC2 instance.

   In your browser, open `http://INSTANCE_PUBLIC_IPV4` with the current IP and check that the nginx page loads. Return to the Codespace before the next step.

10. Create `entry-script.sh` in the Lab 11 workspace:

    ```bash
    cat > entry-script.sh <<'EOF'
    #!/bin/bash
    yum update -y
    yum install -y nginx
    systemctl start nginx
    systemctl enable nginx
    EOF
    ```

    In `main.tf`, replace the inline `user_data` assignment with the reference below. Keep `user_data_replace_on_change = true`.

    ```hcl
    user_data = file("entry-script.sh")
    ```

    ```bash
    terraform apply -auto-approve
    ```

    Open the current public IP over HTTP in your browser to confirm nginx is still served. Terraform may report no changes when the file supplies the same script as the inline version.

    - Save screenshot as: `task9_nginx_browser_page.png` — show the address bar and the nginx default page after applying the file based configuration.

**Screenshots Required:**

- `task9_my_ip_variable_added.png`
- `task9_public_ip_curl.png`
- `task9_security_group_apply.png`
- `task9_keypair_created_and_saved.png`
- `task9_instance_type_set.png`
- `task9_ec2_apply_and_public_ip.png`
- `task9_ssh_into_ec2.png`
- `task9_ssh_keypair_and_ssh.png`
- `task9_nginx_local_curl.png`
- `task9_nginx_browser_page.png`

---

## Cleanup: Destroy Lab Resources and Check the Workspace

### Steps

1. In the same Lab 11 Terraform workspace, destroy the resources managed by Terraform. After the destroy finishes, delete the key pair you created separately with the AWS CLI. Use its actual name if you changed it in Task 9.

   ```bash
   terraform destroy -auto-approve
   ```

   ```bash
   aws ec2 delete-key-pair --key-name MyED25519Key
   ```

   - Save screenshot as: `cleanup_destroy.png` — show the successful Terraform destroy result and the command that removes the AWS CLI key pair.

2. Check the current state and its backup:

   ```bash
   cat terraform.tfstate
   ```

   ```bash
   cat terraform.tfstate.backup
   ```

   Confirm that the current state's `resources` list is empty. The backup can still show resources from before the destroy.

   - Save screenshot as: `cleanup_state_files.png` — show the state checks and the empty current resources list, with private values out of view.

3. Verify the workspace's ignore rules and Git status:

   ```bash
   cat .gitignore
   ```

   ```bash
   git status
   ```

   - Save screenshot as: `cleanup_verify_no_secrets.png` — show the ignore rules and confirm that private keys, variable files, and state files are not staged.

**Screenshots Required:**

- `cleanup_destroy.png`
- `cleanup_state_files.png`
- `cleanup_verify_no_secrets.png`

---

## Troubleshooting and Notes

- If GitHub CLI cannot find your Codespace, check that you are signed in with the account that owns or can access the `CC` repository.
- For a wrong AWS account or region, check your Lab 10 AWS CLI settings. Select an AMI from the same region as the lab subnet and EC2 instance.
- If you cannot connect over SSH, confirm the current public IP, the key in use, and the port 22 source rule. If the Codespace's public IPv4 address changed, update its `/32` value in the lab variables and reapply.
- If nginx does not load after apply, give the new instance time to run its user data. Recheck the latest public IP, port 80 rule, and internet gateway route.
- Use `terraform plan` to preview infrastructure changes. Keep the lab state until cleanup succeeds.

References: [GitHub CLI and Codespaces](https://docs.github.com/en/codespaces/developing-in-a-codespace/using-github-codespaces-with-github-cli), [Terraform input variables](https://developer.hashicorp.com/terraform/language/values/variables), [Terraform sensitive and ephemeral values](https://developer.hashicorp.com/terraform/language/manage-sensitive-data), [Terraform EC2 instance arguments](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance), and [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html).

---

## Summary

- You compared variable sources and Terraform collection types and inspected the state behavior of a sensitive dummy value.
- You built the lab network, launched EC2, and used two SSH key workflows.
- You installed nginx using inline user data and a script file, then removed the lab resources.

## Submission

1. Prepare a solution document with your complete name, registration number, course code, section, and GitHub username on the title page. Add headings for Tasks 0–9 and cleanup. Insert evidence in lab order and add a short caption below each screenshot.
2. Export the document as `Lab11_Solution.pdf` and save it in `Labs/Lab11/`.
3. Keep every original screenshot in `Labs/Lab11/screenshots/`. Check the evidence and PDF for real credentials before committing.
4. In your local `CC` checkout, run:

   ```powershell
   git status
   ```

   ```powershell
   git add -- Labs/Lab11/README.md Labs/Lab11/screenshots
   ```

   ```powershell
   git add -f -- Labs/Lab11/Lab11_Solution.pdf
   ```

   ```powershell
   git commit -m "Submit Lab 11 evidence"
   ```

   ```powershell
   git push origin main
   ```

5. Confirm that `Labs/Lab11/` in your `CC` repository contains the complete submission.
6. After cleanup and saving your work, stop the Codespace from Windows PowerShell. Replace `CODESPACE_NAME` with its name from Task 0.

   ```powershell
   gh codespace stop -c CODESPACE_NAME
   ```

---

## Final Submission Checklist

- [ ] `README.md` remains inside `Labs/Lab11/`.
- [ ] `Lab11_Solution.pdf` is inside `Labs/Lab11/` and opens correctly.
- [ ] All 64 required screenshots are inside `Labs/Lab11/screenshots/` with the listed filenames.
- [ ] Terminal and browser evidence follows the screenshot and identity rules.
- [ ] The PDF includes Tasks 0–9 and AWS cleanup.
- [ ] I destroyed the Terraform resources, removed the separate lab key pair, and verified the current state.
- [ ] My evidence and Git repository contain no real credentials or private keys. I kept state and variable files out of Git.
- [ ] I committed and pushed my lab submission to my GitHub repository named exactly `CC`.
