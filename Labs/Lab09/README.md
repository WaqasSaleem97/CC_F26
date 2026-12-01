# Lab 09: GitHub Codespaces, AWS CLI, EC2, and IAM

**Estimated duration:** 3 hours  
**Submission repository:** `CC`  
**Submission directory:** `Labs/Lab09`  
**Screenshot directory:** `Labs/Lab09/screenshots`

Use GitHub CLI on your Windows host to create and connect to a Codespace for your `CC` repository. Run the AWS commands in the Linux Codespace. Use the browser for AWS console checks and keep your submission files in your existing `CC` repository.

## Lab Objective

Practice managing AWS resources from a GitHub Codespace without relying on the console for each operation.

By the end of this lab, you will be able to:

- authenticate GitHub CLI and connect to a Codespace;
- configure AWS CLI and verify the active AWS identity;
- create security groups and key pairs, launch an EC2 instance, and manage its lifecycle;
- inspect EC2 and VPC resources using `describe-*` commands;
- create an IAM group and user, attach policies, and test CLI access with environment variables;
- use `--filters` to select resources and `--query` to format results; and
- remove the AWS resources created for the lab.

## Prerequisites

- A Windows host with PowerShell, a browser, and a local clone of your GitHub repository named exactly `CC`.
- GitHub Codespaces access for that repository and a Linux x86_64 Codespace that can use `sudo`.
- An AWS lab account with `me-central-1` enabled, an authorized IAM lab operator, and an existing VPC with a public subnet. The operator needs permission to manage the lab EC2 and IAM resources.
- A secure location outside Git for SSH keys and AWS credentials. Use your authorized lab operator's credentials for AWS CLI.

EC2 and its storage and public IP, as well as Codespaces, can incur charges. Use the assigned lab account and complete cleanup after collecting your screenshots.

## Required Folder Structure

Your completed Lab 09 directory must follow this structure:

```text
CC/
└── Labs/
    └── Lab09/
        ├── README.md
        ├── Lab9_Solution.pdf
        └── screenshots/
            ├── task1_gh_install.png
            └── ...
```

Keep the original evidence in `Labs/Lab09/screenshots/`. Save credentials, key files, and installer files outside the repository.

## Task List

- [Screenshot Rules](#screenshot-rules)
- [Required Screenshot Filenames](#required-screenshot-filenames)
- [Getting Started](#getting-started)
- [Task 1: Set Up GitHub CLI and Connect to a Codespace](#task-1-set-up-github-cli-and-connect-to-a-codespace)
- [Task 2: Install and Configure AWS CLI in the Codespace](#task-2-install-and-configure-aws-cli-in-the-codespace)
- [Task 3: Create a Security Group and Add Ingress Rules](#task-3-create-a-security-group-and-add-ingress-rules)
- [Task 4: Create a Key Pair and Launch an EC2 Instance](#task-4-create-a-key-pair-and-launch-an-ec2-instance)
- [Task 5: Inspect AWS Resources with Describe Commands](#task-5-inspect-aws-resources-with-describe-commands)
- [Task 6: Manage IAM Users, Policies, and Access Keys](#task-6-manage-iam-users-policies-and-access-keys)
- [Task 7: Filter EC2 Instances by Tag, Type, Subnet, and VPC](#task-7-filter-ec2-instances-by-tag-type-subnet-and-vpc)
- [Task 8: Format AWS CLI Output with Queries](#task-8-format-aws-cli-output-with-queries)
- [Cleanup: Remove Lab Resources](#cleanup-remove-lab-resources)
- [Troubleshooting and Notes](#troubleshooting-and-notes)
- [Summary](#summary)
- [Submission](#submission)
- [Final Submission Checklist](#final-submission-checklist)

---

## Screenshot Rules

1. Save every required screenshot inside `Labs/Lab09/screenshots/`.
2. Use the exact filename and capitalization specified for each step.
3. Terminal evidence must show the actual prompt, the requested command, and the relevant output.
4. Show your registered GitHub username in the GitHub CLI account check. Show the actual Codespace and `ec2-user` prompts for remote terminal work. The local Ubuntu VM prompt `<github-username>@ubuntu` does not apply to these two environments.
5. GitHub username comparison is case-insensitive, but its spelling must match your Student Marks Portal registration.
6. AWS screenshots must show the requested account, resource, or result. Show `me-central-1` for EC2 and VPC console evidence. IAM is global.
7. If a step groups commands into one screenshot, show the relevant commands and outputs together. For a long result, show the command and the entries requested in the step.
8. Keep evidence readable and unedited. Tile the browser and terminal before capture when both are required.
9. Keep passwords, private keys, full access keys, tokens, device codes, recovery codes, and payment details out of evidence and Git. Capture the verification result after entering credentials.
10. Capture your own work. Do not copy or reuse another student's evidence.
11. Commit and push the complete `Labs/Lab09` directory before the deadline.

Missing, unclear, incorrectly named, misplaced, edited, or copied evidence may receive zero marks for the affected check.

### Required Screenshot Filenames

These are the 43 required Lab 9 guided-task screenshot filenames, including cleanup evidence. Save them inside `Labs/Lab09/screenshots/` using the exact names below. Exam evaluation screenshots, if assigned separately, are not part of this list.

```text
task1_gh_install.png
task1_gh_auth_login.png
task1_codespace_list.png
task1_codespace_ssh_connected.png
task2_aws_install_and_version.png
task2_aws_get_caller_identity.png
task3_create_security_group_output.png
task3_describe_sg_before_ingress.png
task3_codespace_public_ip.png
task3_authorize_ssh_and_describe.png
task3_authorize_http_and_describe.png
task3_describe_sg_final.png
task4_create_keypair_output.png
task4_describe_keypairs.png
task4_run_instances_output.png
task4_describe_instances_public_ip.png
task4_ssh_permissions_and_connection.png
task4_stop_and_start.png
task5_describe_security_groups.png
task5_describe_vpcs.png
task5_describe_subnets.png
task5_describe_instances.png
task5_describe_regions.png
task5_describe_availability_zones.png
task6_create_group_and_user.png
task6_add_user_to_group_and_verify.png
task6_policy_list_and_attach.png
task6_create_login_profile_and_signin.png
task6_create_access_key_output.png
task6_env_exports_and_get_user_error.png
task6_after_logout_and_get_user_success.png
task7_filter_by_tag_public_ip.png
task7_filter_by_instance_type.png
task7_filter_by_subnet.png
task7_filter_by_vpc.png
task8_query_table_instances_name_ip.png
task8_query_table_instance_state.png
task8_query_table_instance_type_az.png
cleanup_terminate_instance.png
cleanup_delete_volumes_snapshots.png
cleanup_delete_security_group_and_keypair.png
cleanup_iam_users_deleted.png
cleanup_summary.png
```

## Getting Started

1. In Windows PowerShell, open the root of your local `CC` checkout and create the evidence directory:

   ```powershell
   New-Item -ItemType Directory -Force -Path .\Labs\Lab09\screenshots | Out-Null
   ```

2. Save this lab README at `Labs/Lab09/README.md`. Use the local checkout for your submission files. Capture screenshots on Windows, including the Codespace or EC2 terminal where requested.
3. Carry out the AWS tasks in order. Replace the example usernames, Codespace name, and AWS resource IDs with your own values as directed.

---

## Task 1: Set Up GitHub CLI and Connect to a Codespace

Goal: Use GitHub CLI on Windows to create a Codespace for your `CC` repository, then connect to its Linux shell.

### Steps

1. In Windows PowerShell, install GitHub CLI if it is missing. Reopen PowerShell after installing it.

   ```powershell
   winget install --id GitHub.cli
   ```

   If GitHub CLI is already installed, go straight to the version check:

   ```powershell
   gh --version
   ```

   - Save screenshot as: `task1_gh_install.png` — show the installed GitHub CLI version and the install result if you installed it in this lab.

2. Sign in as the GitHub user registered in the Student Marks Portal. Complete the browser authorization before capturing evidence.

   ```powershell
   gh auth login --hostname github.com --web --scopes codespace
   ```

   After sign-in, check the active GitHub account:

   ```powershell
   gh auth status --hostname github.com
   ```

   - Save screenshot as: `task1_gh_auth_login.png` — show successful authentication and your GitHub username. Leave the one-time code and token out of the screenshot.

3. Create a Codespace for your own `CC` repository. Replace `GITHUB_USERNAME` with the name of your GitHub account.

   ```powershell
   gh codespace create --repo GITHUB_USERNAME/CC --branch main --machine basicLinux32gb
   ```

   If that machine type is unavailable, run the command without `--machine basicLinux32gb` and select an available Linux x86_64 machine. If you already have a Codespace for this repository, reuse it.

   ```powershell
   gh codespace list
   ```

   - Save screenshot as: `task1_codespace_list.png` — show the Codespace name and its `CC` repository in the CLI listing.

4. Connect to the Codespace from Windows PowerShell.

   ```powershell
   gh codespace ssh
   ```

   Select the Codespace for your `CC` repository when prompted. At the Linux prompt, check your working directory:

   ```bash
   pwd
   ```

   Run Tasks 2–8 and the AWS cleanup inside this Codespace. Keep the AWS resource IDs you record in the guided steps so you can use them if you reconnect.

   - Save screenshot as: `task1_codespace_ssh_connected.png` — show the SSH command and the resulting Codespace terminal prompt.

**Screenshots Required:**

- `task1_gh_install.png`
- `task1_gh_auth_login.png`
- `task1_codespace_list.png`
- `task1_codespace_ssh_connected.png`

---

## Task 2: Install and Configure AWS CLI in the Codespace

Goal: Configure AWS CLI on the Codespace and verify the AWS identity used for the lab.

### Steps

1. In the Codespace, install AWS CLI v2 if it is missing. Keep the installer outside your Git checkout.

   ```bash
   mkdir -p "$HOME/lab09-aws-cli"
   ```

   ```bash
   cd "$HOME/lab09-aws-cli"
   ```

   ```bash
   curl -fL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
   ```

   ```bash
   unzip awscliv2.zip
   ```

   ```bash
   sudo ./aws/install
   ```

   If AWS CLI v2 was already installed, skip straight to this check:

   ```bash
   aws --version
   ```

   - Save screenshot as: `task2_aws_install_and_version.png` — show the AWS CLI v2 version and completed installation if applicable.

2. Run `aws configure` with your authorized AWS lab operator's credentials.

   ```bash
   aws configure
   ```

   When prompted, enter:

   - AWS Access Key ID
   - AWS Secret Access Key
   - Default region name: `me-central-1`
   - Default output format: `json`

3. Check the two files created by AWS CLI in your own terminal.

   ```bash
   cat ~/.aws/credentials
   ```

   ```bash
   cat ~/.aws/config
   ```

   No screenshot is required for `aws configure` or either file check. The credentials file shows your access keys. Clear those values from the visible terminal before capturing the next screenshot, and keep them out of Git and your solution PDF.

4. Verify the operator identity. Use this account for the resource creation and cleanup steps.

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

   Check the returned `Arn` and confirm it is your authorized lab operator.

   - Save screenshot as: `task2_aws_get_caller_identity.png` — show the command and the returned lab identity.

**Screenshots Required:**

- `task2_aws_install_and_version.png`
- `task2_aws_get_caller_identity.png`

---

## Task 3: Create a Security Group and Add Ingress Rules

Goal: Create a security group in your lab VPC, then allow SSH and HTTP from the Codespace's public IPv4 address.

### Steps

1. In the AWS VPC console for `me-central-1`, find your lab VPC. Replace `vpc-EXAMPLE1234567890` in the command with your VPC ID.

   ```bash
   aws ec2 create-security-group --group-name 'MySecurityGroup' \
     --description 'My Security Group' \
     --vpc-id 'vpc-EXAMPLE1234567890'
   ```

   Note the `GroupId` in the output. Replace `sg-EXAMPLE1234567890` with that ID wherever it appears in the lab.

   - Save screenshot as: `task3_create_security_group_output.png` — show the create command and its returned security group ID.

2. Inspect the group before adding any ingress rules.

   ```bash
   aws ec2 describe-security-groups --group-ids sg-EXAMPLE1234567890
   ```

   - Save screenshot as: `task3_describe_sg_before_ingress.png` — show the new group and its empty `IpPermissions` list.

3. Find the public IP address from inside the Codespace.

   ```bash
   curl icanhazip.com
   ```

   Use the IPv4 address in the next two steps. If the output is an IPv6 address, repeat the lookup with `curl -4 https://icanhazip.com`.

   - Save screenshot as: `task3_codespace_public_ip.png` — show the lookup and the public IPv4 address from the Codespace.

4. Add inbound TCP port 22 for the Codespace. Replace `<XXX.XXX.XXX.XXX>` with the IPv4 address from Step 3, keeping the `/32` suffix to allow just that address.

   ```bash
   aws ec2 authorize-security-group-ingress \
     --group-id sg-EXAMPLE1234567890 \
     --protocol tcp \
     --port 22 \
     --cidr '<XXX.XXX.XXX.XXX>/32'
   ```

   ```bash
   aws ec2 describe-security-groups --group-ids sg-EXAMPLE1234567890
   ```

   - Save screenshot as: `task3_authorize_ssh_and_describe.png` — show the SSH rule creation and port 22 with the `/32` source in the verification output.

5. Add inbound TCP port 80 from the same IPv4 address. Replace `<XXX.XXX.XXX.XXX>` again inside the JSON.

   ```bash
   aws ec2 authorize-security-group-ingress \
     --group-id 'sg-EXAMPLE1234567890' \
     --ip-permissions '{"FromPort":80,"ToPort":80,"IpProtocol":"tcp","IpRanges":[{"CidrIp":"<XXX.XXX.XXX.XXX>/32"}]}'
   ```

   - Save screenshot as: `task3_authorize_http_and_describe.png` — show the HTTP rule command and its response.

6. Verify both rules together.

   ```bash
   aws ec2 describe-security-groups --group-ids sg-EXAMPLE1234567890
   ```

   - Save screenshot as: `task3_describe_sg_final.png` — show port 22 and port 80 and the expected `/32` source for each.

**Screenshots Required:**

- `task3_create_security_group_output.png`
- `task3_describe_sg_before_ingress.png`
- `task3_codespace_public_ip.png`
- `task3_authorize_ssh_and_describe.png`
- `task3_authorize_http_and_describe.png`
- `task3_describe_sg_final.png`

---

## Task 4: Create a Key Pair and Launch an EC2 Instance

Goal: Launch an Amazon Linux 2023 instance in the task's VPC, connect through SSH, then stop and start it.

### Steps

1. Create an ED25519 key pair and save the PEM file outside your Git checkout. Use a fresh key-pair name and path if one already exists; use the same name and path in the later commands.

   ```bash
   mkdir -p "$HOME/.ssh"
   ```

   ```bash
   umask 077
   ```

   ```bash
   aws ec2 create-key-pair \
     --key-name MyED25519Key \
     --key-type ed25519 \
     --key-format pem \
     --query 'KeyMaterial' \
     --output text > "$HOME/.ssh/MyED25519Key.pem"
   ```

   ```bash
   ls -l "$HOME/.ssh/MyED25519Key.pem"
   ```

   - Save screenshot as: `task4_create_keypair_output.png` — show the create command and the new PEM filename and permissions. Keep the file contents private.

2. Confirm that AWS lists the key pair.

   ```bash
   aws ec2 describe-key-pairs --key-names MyED25519Key
   ```

   - Save screenshot as: `task4_describe_keypairs.png` — show the key-pair description. Keep the key pair until cleanup.

3. Choose a public subnet in the same VPC as the security group you created in Task 3. The subnet needs a route to an internet gateway. Look up the current Amazon Linux 2023 x86_64 AMI for `me-central-1`:

   ```bash
   aws ssm get-parameter \
     --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --query 'Parameter.Value' --output text
   ```

   If your lab operator cannot read the SSM parameter, copy the Amazon Linux 2023 x86_64 AMI ID from the EC2 launch page in `me-central-1`. Replace `ami-EXAMPLE1234567890`, `sg-EXAMPLE1234567890`, and `subnet-EXAMPLE1234567890` in the launch command with your AMI, security group, and subnet IDs.

   ```bash
   aws ec2 run-instances \
     --image-id ami-EXAMPLE1234567890 \
     --count 1 \
     --instance-type t3.micro \
     --key-name MyED25519Key \
     --security-group-ids sg-EXAMPLE1234567890 \
     --subnet-id subnet-EXAMPLE1234567890 \
     --associate-public-ip-address \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=MyServer}]' \
     --query 'Instances[0].{InstanceId:InstanceId,State:State.Name}' --output table
   ```

   Note the returned instance ID. Replace `i-EXAMPLE1234567890` with that ID in all remaining commands.

   - Save screenshot as: `task4_run_instances_output.png` — show the launch command and its returned instance ID.

4. Wait for the instance checks to pass, then display its public IPv4 address.

   ```bash
   aws ec2 wait instance-status-ok --instance-ids i-EXAMPLE1234567890
   ```

   ```bash
   aws ec2 describe-instances --instance-ids i-EXAMPLE1234567890 \
     --query 'Reservations[].Instances[].[InstanceId,PublicIpAddress]' --output table
   ```

   - Save screenshot as: `task4_describe_instances_public_ip.png` — show your instance ID and public IP in the table.

5. Set the private key permissions and SSH from the Codespace into the EC2 instance. Replace `EC2_PUBLIC_IP` with the address from the previous step.

   ```bash
   chmod 400 "$HOME/.ssh/MyED25519Key.pem"
   ```

   ```bash
   ssh -i "$HOME/.ssh/MyED25519Key.pem" ec2-user@EC2_PUBLIC_IP
   ```

   If SSH prompts you to trust the host key, verify it against the instance's system log in the EC2 console. After capturing the connected terminal, return to the Codespace:

   ```bash
   exit
   ```

   - Save screenshot as: `task4_ssh_permissions_and_connection.png` — show `chmod 400`, the SSH command, and the Amazon Linux `ec2-user` prompt together, before running `exit`.

6. Back in the Codespace, stop the instance, wait until it stops, and start it again.

   ```bash
   aws ec2 stop-instances --instance-ids i-EXAMPLE1234567890
   ```

   ```bash
   aws ec2 wait instance-stopped --instance-ids i-EXAMPLE1234567890
   ```

   ```bash
   aws ec2 start-instances --instance-ids i-EXAMPLE1234567890
   ```

   ```bash
   aws ec2 wait instance-running --instance-ids i-EXAMPLE1234567890
   ```

   The public IP can change after a stop and start. Keep the instance running for Tasks 5–8. Terminate it during cleanup.

   - Save screenshot as: `task4_stop_and_start.png` — show the stop and start commands with the state changes for the same instance.

**Screenshots Required:**

- `task4_create_keypair_output.png`
- `task4_describe_keypairs.png`
- `task4_run_instances_output.png`
- `task4_describe_instances_public_ip.png`
- `task4_ssh_permissions_and_connection.png`
- `task4_stop_and_start.png`

---

## Task 5: Inspect AWS Resources with Describe Commands

Goal: Use the EC2 `describe-*` commands to find AWS resources and regional settings.

### Steps

1. Describe security groups from the Codespace.

   ```bash
   aws ec2 describe-security-groups
   ```

   - Save screenshot as: `task5_describe_security_groups.png` — show the command and the security group you created.

2. Describe VPCs from the Codespace.

   ```bash
   aws ec2 describe-vpcs
   ```

   - Save screenshot as: `task5_describe_vpcs.png` — show the command and your VPC ID and CIDR.

3. Describe subnets from the Codespace.

   ```bash
   aws ec2 describe-subnets
   ```

   - Save screenshot as: `task5_describe_subnets.png` — show the command and your EC2 subnet and its availability zone.

4. Describe instances from the Codespace.

   ```bash
   aws ec2 describe-instances
   ```

   - Save screenshot as: `task5_describe_instances.png` — show the command and your `MyServer` instance and state.

5. Describe regions from the Codespace.

   ```bash
   aws ec2 describe-regions
   ```

   - Save screenshot as: `task5_describe_regions.png` — show the command and the enabled region entries.

6. Describe availability zones from the Codespace.

   ```bash
   aws ec2 describe-availability-zones
   ```

   - Save screenshot as: `task5_describe_availability_zones.png` — show the command and the availability zones for the configured region.

**Screenshots Required:**

- `task5_describe_security_groups.png`
- `task5_describe_vpcs.png`
- `task5_describe_subnets.png`
- `task5_describe_instances.png`
- `task5_describe_regions.png`
- `task5_describe_availability_zones.png`

---

## Task 6: Manage IAM Users, Policies, and Access Keys

Goal: Create the practice IAM group and user. Give the user console access, then compare the practice user's CLI permissions with the lab operator's permissions.

### Steps

1. Create and verify `MyGroupCli` and `MyUserCli` in the lab account. Use names that are available for this exercise.

   ```bash
   aws iam create-group --group-name MyGroupCli --query 'Group.GroupName' --output text
   ```

   ```bash
   aws iam get-group --group-name MyGroupCli --query 'Group.Arn' --output text
   ```

   ```bash
   aws iam create-user --user-name MyUserCli --query 'User.UserName' --output text
   ```

   ```bash
   aws iam get-user --user-name MyUserCli --query 'User.Arn' --output text
   ```

   - Save screenshot as: `task6_create_group_and_user.png` — show the group and user creation commands and their verification outputs together.

2. Add the practice user to the group and verify the membership.

   ```bash
   aws iam add-user-to-group --user-name MyUserCli --group-name MyGroupCli
   ```

   ```bash
   aws iam get-group --group-name MyGroupCli --query 'Users[].UserName' --output table
   ```

   - Save screenshot as: `task6_add_user_to_group_and_verify.png` — show the add command and `MyUserCli` in the group.

3. List a few AWS managed policies with `EC2` in their names and look up the ARN for `AmazonEC2FullAccess`.

   ```bash
   aws iam list-policies --scope AWS \
     --query "Policies[?contains(PolicyName, 'EC2')].PolicyName | [0:5]" --output table
   ```

   ```bash
   aws iam list-policies --scope AWS \
     --query 'Policies[?PolicyName==`AmazonEC2FullAccess`].{Name:PolicyName,Arn:Arn}' \
     --output table
   ```

   Attach the policy to the practice group in your lab account and confirm it is listed:

   ```bash
   aws iam attach-group-policy --group-name MyGroupCli \
     --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess
   ```

   ```bash
   aws iam list-attached-group-policies --group-name MyGroupCli \
     --query 'AttachedPolicies[].PolicyName' --output table
   ```

   - Save screenshot as: `task6_policy_list_and_attach.png` — show the policy lookup, attach command, and the attached policy in the verification output.

4. Create a console login for `MyUserCli`. Temporarily attach the password-change policy, then enter a password that meets the lab account's policy. Bash keeps the typed password hidden.

   ```bash
   aws iam attach-group-policy --group-name MyGroupCli \
     --policy-arn arn:aws:iam::aws:policy/IAMUserChangePassword
   ```

   ```bash
   read -r -s -p 'Temporary password for MyUserCli: ' LAB9_PASSWORD
   ```

   ```bash
   aws iam create-login-profile --user-name MyUserCli \
     --password "$LAB9_PASSWORD" --password-reset-required
   ```

   ```bash
   unset LAB9_PASSWORD
   ```

   Use the IAM account sign-in URL in a private browser window. Sign in as `MyUserCli` and set a new password at the reset prompt. Once signed in, use your lab operator's Codespace shell to detach the temporary policy:

   ```bash
   aws iam detach-group-policy --group-name MyGroupCli \
     --policy-arn arn:aws:iam::aws:policy/IAMUserChangePassword
   ```

   - Save screenshot as: `task6_create_login_profile_and_signin.png` — show the login profile result and the signed-in practice user with the terminal and browser tiled. Keep all password fields out of frame.

5. Create a key for the practice user and save the two values directly to a protected file in your Codespace home directory. Do this once. Keep the file for the authentication test and cleanup.

   ```bash
   umask 077
   ```

   ```bash
   aws iam create-access-key --user-name MyUserCli \
     --query 'AccessKey.[AccessKeyId,SecretAccessKey]' --output text \
     > "$HOME/.aws/lab9-MyUserCli-key.tsv"
   ```

   Display only the key's user, creation time, and status:

   ```bash
   aws iam list-access-keys --user-name MyUserCli \
     --query 'AccessKeyMetadata[].{User:UserName,Status:Status,Created:CreateDate}' \
     --output table
   ```

   - Save screenshot as: `task6_create_access_key_output.png` — show the create command with its output redirected and the active key metadata. Keep the key values private.

6. Start a child Bash shell. Load and export the practice user's credentials in this shell so the parent shell keeps the lab operator credentials.

   ```bash
   bash
   ```

   ```bash
   read -r AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY < "$HOME/.aws/lab9-MyUserCli-key.tsv"
   ```

   ```bash
   export AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY
   ```

   ```bash
   unset AWS_SESSION_TOKEN AWS_SECURITY_TOKEN
   ```

   ```bash
   aws sts get-caller-identity --query Arn --output text
   ```

   Confirm the ARN ends with `user/MyUserCli`, then try the IAM lookup. `AccessDenied` is expected when this user only has the EC2 policy.

   ```bash
   aws iam get-user --user-name MyUserCli
   ```

   - Save screenshot as: `task6_env_exports_and_get_user_error.png` — show the export command, practice user ARN, and IAM lookup result. Keep both credential values out of the screenshot.

7. Exit only the child shell. Check that the parent shell is back to the lab operator identity, then repeat `get-user`.

   ```bash
   exit
   ```

   ```bash
   aws sts get-caller-identity --query Arn --output text
   ```

   ```bash
   aws iam get-user --user-name MyUserCli
   ```

   - Save screenshot as: `task6_after_logout_and_get_user_success.png` — show the operator ARN and the successful lookup of `MyUserCli`.

**Screenshots Required:**

- `task6_create_group_and_user.png`
- `task6_add_user_to_group_and_verify.png`
- `task6_policy_list_and_attach.png`
- `task6_create_login_profile_and_signin.png`
- `task6_create_access_key_output.png`
- `task6_env_exports_and_get_user_error.png`
- `task6_after_logout_and_get_user_success.png`

---

## Task 7: Filter EC2 Instances by Tag, Type, Subnet, and VPC

Goal: Use `--filters` to select instances before using `--query` to extract the fields you need.

### Steps

1. Find the public IP for the instance tagged `MyServer`.

   ```bash
   aws ec2 describe-instances \
     --filters 'Name=tag:Name,Values=MyServer' \
     --query 'Reservations[].Instances[].PublicIpAddress' --output text
   ```

   - Save screenshot as: `task7_filter_by_tag_public_ip.png` — show the tag filter and the public IP.

2. List instance IDs for the `t3.micro` type.

   ```bash
   aws ec2 describe-instances \
     --filters 'Name=instance-type,Values=t3.micro' \
     --query 'Reservations[].Instances[].InstanceId' --output table
   ```

   - Save screenshot as: `task7_filter_by_instance_type.png` — show the instance-type filter and the matching instance IDs.

3. List the instances in the subnet selected in Task 4. Replace `subnet-EXAMPLE1234567890` with your subnet ID.

   ```bash
   aws ec2 describe-instances \
     --filters "Name=subnet-id,Values=subnet-EXAMPLE1234567890" \
     --query 'Reservations[].Instances[].InstanceId' --output table
   ```

   - Save screenshot as: `task7_filter_by_subnet.png` — show the subnet filter and the matching instance IDs.

4. List the instances in the VPC selected in Task 3. Replace `vpc-EXAMPLE1234567890` with your VPC ID.

   ```bash
   aws ec2 describe-instances \
     --filters "Name=vpc-id,Values=vpc-EXAMPLE1234567890" \
     --query 'Reservations[].Instances[].InstanceId' --output table
   ```

   - Save screenshot as: `task7_filter_by_vpc.png` — show the VPC filter and the matching instance IDs.

**Screenshots Required:**

- `task7_filter_by_tag_public_ip.png`
- `task7_filter_by_instance_type.png`
- `task7_filter_by_subnet.png`
- `task7_filter_by_vpc.png`

---

## Task 8: Format AWS CLI Output with Queries

Goal: Use `--query` and table output to report specific fields from `describe-instances`.

### Steps

1. Report the instance ID, Name tag, and public IP for `MyServer`.

   ```bash
   aws ec2 describe-instances \
     --filters 'Name=tag:Name,Values=MyServer' \
     --query "Reservations[].Instances[].{ID:InstanceId,IP:PublicIpAddress,Name:Tags[?Key=='Name'].Value | [0]}" \
     --output table
   ```

   - Save screenshot as: `task8_query_table_instances_name_ip.png` — show the query and the ID, Name, and IP columns.

2. Report instance IDs and their states.

   ```bash
   aws ec2 describe-instances \
     --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name}' --output table
   ```

   - Save screenshot as: `task8_query_table_instance_state.png` — show the query and the instance state table.

3. Report instance IDs, types, and availability zones.

   ```bash
   aws ec2 describe-instances \
     --query 'Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,AZ:Placement.AvailabilityZone}' \
     --output table
   ```

   - Save screenshot as: `task8_query_table_instance_type_az.png` — show the query and the instance type and availability zone table.

**Screenshots Required:**

- `task8_query_table_instances_name_ip.png`
- `task8_query_table_instance_state.png`
- `task8_query_table_instance_type_az.png`

---

## Cleanup: Remove Lab Resources

Goal: Remove the resources created for this lab after capturing the guided evidence. Keep using your lab operator credentials in `me-central-1` for EC2.

### Steps

1. Before terminating `MyServer`, look up its root EBS volume ID. Replace `i-EXAMPLE1234567890` with your instance ID in each command.

   ```bash
   aws ec2 describe-instances --instance-ids i-EXAMPLE1234567890 \
     --query 'Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.VolumeId' --output text
   ```

   ```bash
   aws ec2 terminate-instances --instance-ids i-EXAMPLE1234567890
   ```

   ```bash
   aws ec2 wait instance-terminated --instance-ids i-EXAMPLE1234567890
   ```

   - Save screenshot as: `cleanup_terminate_instance.png` — show the termination response for the instance you launched in Task 4.

2. Check whether the root volume remains. Replace `vol-EXAMPLE1234567890` with the volume ID from Step 1.

   ```bash
   aws ec2 describe-volumes --filters "Name=volume-id,Values=vol-EXAMPLE1234567890" \
     --query 'Volumes[].{Volume:VolumeId,State:State}' --output json
   ```

   If the root volume is still listed and its state is `available`, remove the lab volume and repeat the check:

   ```bash
   aws ec2 delete-volume --volume-id vol-EXAMPLE1234567890
   ```

   This lab does not create snapshots. If you created any during the exercise, delete only those lab snapshots in the EC2 console.

   - Save screenshot as: `cleanup_delete_volumes_snapshots.png` — show that the lab volume is gone (`[]` from the check), and any lab snapshot cleanup if applicable.

3. Delete the lab security group and key pair once the instance has terminated. Replace `sg-EXAMPLE1234567890` with your security group ID from Task 3.

   ```bash
   aws ec2 delete-security-group --group-id sg-EXAMPLE1234567890
   ```

   ```bash
   aws ec2 delete-key-pair --key-name MyED25519Key
   ```

   Verify that both resources are gone:

   ```bash
   aws ec2 describe-security-groups --filters "Name=group-id,Values=sg-EXAMPLE1234567890" \
     --query 'SecurityGroups[].GroupId' --output json
   ```

   ```bash
   aws ec2 describe-key-pairs --filters 'Name=key-name,Values=MyED25519Key' \
     --query 'KeyPairs[].KeyName' --output json
   ```

   - Save screenshot as: `cleanup_delete_security_group_and_keypair.png` — show both deletion commands and the empty results from the checks.

4. Delete the practice key, login profile, user, and group created in Task 6.

   ```bash
   LAB_USER_KEY_ID=$(cut -f1 "$HOME/.aws/lab9-MyUserCli-key.tsv")
   ```

   ```bash
   aws iam delete-access-key --user-name MyUserCli --access-key-id "$LAB_USER_KEY_ID"
   ```

   ```bash
   aws iam delete-login-profile --user-name MyUserCli
   ```

   ```bash
   aws iam remove-user-from-group --user-name MyUserCli --group-name MyGroupCli
   ```

   ```bash
   aws iam delete-user --user-name MyUserCli
   ```

   If `IAMUserChangePassword` is still attached, detach it as shown in Task 6. Then detach the EC2 policy and delete the group:

   ```bash
   aws iam detach-group-policy --group-name MyGroupCli \
     --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess
   ```

   ```bash
   aws iam delete-group --group-name MyGroupCli
   ```

   Verify that the lookups report `NoSuchEntity`:

   ```bash
   aws iam get-user --user-name MyUserCli
   ```

   ```bash
   aws iam get-group --group-name MyGroupCli
   ```

   - Save screenshot as: `cleanup_iam_users_deleted.png` — show the user and group deletion and the `NoSuchEntity` checks.

5. Verify your final EC2 state in the AWS console. In `me-central-1`, filter the instance list by the instance ID from Task 4. A terminated instance can still appear temporarily.

   Confirm there is no running lab instance and check for any remaining lab storage. If your account has access to Billing, review resource charges there. After deleting the AWS key pair and the practice access key, remove their local copies from the Codespace:

   ```bash
   rm "$HOME/.ssh/MyED25519Key.pem" "$HOME/.aws/lab9-MyUserCli-key.tsv"
   ```

   - Save screenshot as: `cleanup_summary.png` — show the filtered EC2 console with the instance terminated or absent.

**Screenshots Required:**

- `cleanup_terminate_instance.png`
- `cleanup_delete_volumes_snapshots.png`
- `cleanup_delete_security_group_and_keypair.png`
- `cleanup_iam_users_deleted.png`
- `cleanup_summary.png`

---

## Troubleshooting and Notes

- If your Codespace is missing from the list, confirm that GitHub CLI is signed in as the registered account and that your `CC` repository is available to it.
- If your AWS credentials or region are wrong, check your default settings with `aws configure` and repeat `aws sts get-caller-identity`. Leave the child shell from Task 6 before running operator commands.
- If EC2 SSH times out, recheck the current public EC2 IP, the public subnet route, and the Codespace IPv4 address in the port 22 rule. Update the allowed source to the current Codespace `/32` if it changed.
- If the private key permissions are too open, apply `chmod 400` before connecting. If AWS reports a resource name already exists, use a new lab name and update later references consistently.
- A bill can include usage that occurred before cleanup. Verify the status of the resources you created and review costs if Billing access is available.

References: [GitHub CLI and Codespaces](https://docs.github.com/en/codespaces/developing-in-a-codespace/using-github-codespaces-with-github-cli), [AWS CLI configuration files](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html), [Amazon Linux 2023 on EC2](https://docs.aws.amazon.com/linux/al2023/ug/ec2.html), and [AWS CLI filtering and querying](https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-filter.html).

---

## Summary

- You created a Codespace with GitHub CLI and configured AWS CLI inside it.
- You created a security group and key pair, launched and connected to EC2, and practiced stopping and starting the instance.
- You used `describe-*`, `--filters`, and `--query` to inspect and report AWS resources.
- You compared the practice IAM user's identity and permissions with the lab operator's, then removed the lab resources.

## Submission

1. Prepare a solution document with a title page showing your complete name, registration number, course code, section, and GitHub username. Add headings for Tasks 1–8 and cleanup, then insert the evidence in the same order as this README with a short caption below each screenshot.
2. Export the document as `Lab9_Solution.pdf` and place it in `Labs/Lab09/`.
3. Keep every original screenshot in `Labs/Lab09/screenshots/`. Check the evidence and the PDF for credential values before committing.
4. In your local `CC` repository, run:

   ```powershell
   git status
   ```

   ```powershell
   git add -- Labs/Lab09/README.md Labs/Lab09/screenshots
   ```

   ```powershell
   git add -f -- Labs/Lab09/Lab9_Solution.pdf
   ```

   ```powershell
   git commit -m "Submit Lab 09 evidence"
   ```

   ```powershell
   git push origin main
   ```

5. Open your `CC` repository on GitHub and confirm `Labs/Lab09/` contains the complete submission.
6. When you finish the AWS cleanup and save your work, stop the Codespace from your Windows terminal. Replace `CODESPACE_NAME` with the name you used in Task 1:

   ```powershell
   gh codespace stop -c CODESPACE_NAME
   ```

---

## Final Submission Checklist

- [ ] `README.md` remains inside `Labs/Lab09/`.
- [ ] `Lab9_Solution.pdf` is inside `Labs/Lab09/` and opens correctly.
- [ ] All 43 required screenshots are inside `Labs/Lab09/screenshots/` with the listed filenames.
- [ ] Terminal and console evidence follows the screenshot and identity rules.
- [ ] The PDF includes Tasks 1–8 and the AWS cleanup evidence.
- [ ] I removed the EC2 instance, any remaining lab storage, the security group, key pair, and temporary IAM resources.
- [ ] My evidence and Git repository contain no login passwords, private keys, tokens, or credential exports.
- [ ] I committed and pushed the full lab directory to my GitHub repository named exactly `CC`.
