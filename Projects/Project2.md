# 🏭 Project 2 – Tag-Driven Ephemeral Lab Environment Factory

**Due Date:** To be announced  
**Total Marks:** 100  
**Submission Format:** GitHub Repository + PDF Report  
**Course Coverage:** Labs 02–03 and 09–14

---

## 📋 Project Overview

Build a self-service factory that runs multiple temporary EC2 labs at the same time. Each lab has its own owner, environment, software profile, Terraform state and expiry time. Every EC2 instance serves its own lab landing page, and scheduled automation removes each lab when its own `ExpiresAt` time is reached.

### Problem to Solve

**Think of this as:** a vending machine that creates temporary cloud laboratories when students need them.

Creating development, testing and demonstration labs manually takes time and often leaves unused AWS resources running. Different users also need different software profiles, while each environment must remain isolated and easy to remove.

### Scope

- Profiles: web (Nginx), php (Nginx + PHP-FPM) and devops (Docker + Compose)
- Environments: `dev`, `test` and `demo`. More than one lab can be active at once, each in its own Terraform workspace or separate state directory.
- Mandatory tags: `Owner` (responsible student/team), `Environment` (lab type), `Profile` (software to install) and `ExpiresAt` (that lab’s expiry timestamp in UTC, e.g. `2026-12-10T12:00:00Z`).
- Maximum of three EC2 instances per environment; no ASG, ECS, EKS or Lambda

### Expected Final Result

For example, `team-03-dev` can run the `web` profile while `team-03-test` runs the `php` profile. Every instance in a lab uses that lab’s profile and has a browser URL showing its owner, environment, profile and expiry. When the first lab expires, the scheduled check starts its teardown automatically while the other lab stays online. Expiry is per lab, not a deadline shared across all environments.

### Mandatory Rules

- Use only the AWS services and course tools explicitly listed in this specification.
- Create infrastructure through Terraform; do not substitute manual AWS Console creation for graded resources.
- Use Ansible and/or Bash for configuration tasks as specified; repeated runs must be safe.
- Never commit AWS credentials, private keys, passwords, Terraform state, real tfvars, or generated secret files.
- Plan expiry times so evidence can be captured before automatic teardown. Use only disposable project-owned labs, and remove any remaining chargeable resources immediately after verification.

---

## 🎯 Learning Objectives

- Build reusable Terraform modules controlled by maps and validated variables
- Isolate environments and state safely
- Use EC2 tags as the contract between Terraform and Ansible dynamic inventory
- Create idempotent profile roles and lifecycle scripts
- Schedule automatic teardown of expired labs without interrupting active ones

---

## 🧱 Architecture Overview

![Project 2 architecture overview showing the components and workflow](images/project2-architecture.png)

**Color guide:** Blue represents users or control, purple represents Terraform, orange represents Ansible or Bash automation, green represents running AWS services, and gold represents storage or reports.

### Simple Project Flow

1. **Request:** Choose the lab owner, environment, software profile and UTC expiry time.
2. **Provision:** Terraform creates tagged EC2 instances with separate state for this lab so other labs can run alongside it.
3. **View:** Ansible configures the selected profile on each instance and publishes a landing page on its assigned port.
4. **Expire:** A scheduled check removes only the lab whose own expiry time has been reached.

> The picture is a conceptual guide. Your report must include your own architecture diagram using the actual resource names, network design and security rules from your implementation.

Create your own architecture diagram in the report. Show network boundaries, traffic direction, security controls, the Terraform/Ansible/Bash responsibilities and how the scheduler selects an expired lab’s state without touching active labs.

---

## 📝 Requirements

### Part 1: Git Repository, Planning and Security Hygiene (15 marks)

#### 1.1 Repository Structure (5 marks)

Use this minimum structure and extend it where required:

```text
Project2/
├── README.md
├── .gitignore
├── terraform/modules/network
├── terraform/modules/lab_instance
├── terraform/environments/
├── ansible/inventory/aws_ec2.yml
├── ansible/roles/common
├── ansible/roles/web
├── ansible/roles/php
├── ansible/roles/devops
├── scripts/provision-lab.sh
├── scripts/verify-lab.sh
├── scripts/destroy-lab.sh
├── scripts/expire-labs.sh
├── screenshots/
├── docs/
└── report/
```

**Tasks:**

- [ ] Create the documented folder structure.
- [ ] Explain each major directory in README.md.
- [ ] Keep generated files separate from source code.

**Required evidence:**

- `project2_part1_project_structure.png` — readable `tree` output

#### 1.2 Git Workflow (5 marks)

**Tasks:**

- [ ] Create at least two feature branches.
- [ ] Merge changes through pull requests with meaningful descriptions.
- [ ] Preserve readable commits and add a final release tag named `project2-v1.0`.

**Required evidence:**

- `project2_part1_git_history.png` — branch/commit graph and release tag
- `project2_part1_pull_request.png` — merged pull request

#### 1.3 .gitignore and Secret Protection (5 marks)

Your .gitignore must exclude at minimum:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
terraform.tfvars
*.pem
*.key
*.crt
.aws/
.env
__pycache__/
```

Commit example files only, such as `terraform.tfvars.example`. Search staged files and Git history before submission to confirm no credential or private key was committed.

**Required evidence:**

- `project2_part1_gitignore.png` — ignore rules and a clean status/secret check

---

### Part 2: Terraform Infrastructure (30 marks)

#### 2.1 Reusable network module (10 marks)

**Tasks:**

- [ ] Create VPC, subnet, routing and a security group whose allowed ports depend on the selected profile.
- [ ] Restrict SSH to the supplied administrator CIDR. Allow each profile’s landing-page port only from the approved test client network.
- [ ] Output network identifiers for the lab-instance module.

**Required evidence:**

- `project2_part2_section1_code.png` — relevant Terraform code
- `project2_part2_section1_result.png` — validation, plan, apply, output or AWS verification

#### 2.2 Profile-aware lab-instance module (10 marks)

**Tasks:**

- [ ] Create 1–3 instances per lab with `for_each` or `count`. Every instance in a lab must use the same selected profile and expiry time, with all mandatory tags.
- [ ] Validate the profile, environment and instance count. Require a valid future `ExpiresAt` value in UTC before provisioning.
- [ ] Output each instance’s ID, public IP and published landing-page URL, along with its selected profile.

**Required evidence:**

- `project2_part2_section2_code.png` — relevant Terraform code
- `project2_part2_section2_result.png` — validation, plan, apply, output or AWS verification

#### 2.3 Workspace and state isolation (10 marks)

**Tasks:**

- [ ] Demonstrate `dev`, `test` and `demo` workspace/state isolation. Give each lab a unique name (for example, `team-03-dev`) with its own state and expiry so multiple labs can run at the same time.
- [ ] Prove that no resources belonging to another lab are in a lab’s Terraform state. Keep any shared controller or infrastructure outside the disposable lab states.
- [ ] Document how the scripts select the exact state for the requested lab, without relying on the last workspace used in a terminal.

**Required evidence:**

- `project2_part2_section3_code.png` — relevant Terraform code
- `project2_part2_section3_result.png` — validation, plan, apply, output or AWS verification

---

### Part 3: Profile Configuration and Lifecycle Automation (25 marks)

#### 3.1 Dynamic inventory contract (8 marks)

**Tasks:**

- [ ] Filter the `amazon.aws.aws_ec2` inventory to the requested lab by `Owner` and `Environment`, then group its hosts by `Profile` and `Environment`.
- [ ] Reject an inventory run when required tags are absent.
- [ ] Use ansible-inventory --graph as evidence.

**Required evidence:**

- `project2_part3_section1_code.png` — playbook, role, template or script
- `project2_part3_section1_run.png` — successful execution and relevant result

#### 3.2 Reusable software-profile roles (12 marks)

**Tasks:**

- [ ] Create common, web, php and devops roles with handlers.
- [ ] Install only the software required by the selected profile. For the `devops` profile, a Compose service can serve the landing page without installing a separate host web server.
- [ ] Serve a landing page on **every** EC2 instance’s published port. Show `Owner`, `Environment`, `Profile`, `ExpiresAt` and a hostname or instance ID to distinguish instances. Do not expose secrets.
- [ ] Verify each page at `http://<public-ip>:<port>/` (omit `:80` when using port 80). Instances can use the same port because they have different public IPs; no primary instance or load balancer is required.
- [ ] Prove role idempotence with a second run.

**Required evidence:**

- `project2_part3_section2_code.png` — playbook, role, template or script
- `project2_part3_section2_run.png` — successful execution and relevant result

#### 3.3 Lifecycle wrappers and automatic expiry (5 marks)

**Tasks:**

- [ ] `provision-lab.sh` must select or create the lab’s state, apply Terraform and run Ansible. Record the lab ID, owner, environment, approved expiry and exact workspace/state for the scheduler. Setting `ExpiresAt` at provisioning authorizes scheduled teardown of that disposable lab.
- [ ] `verify-lab.sh` must check tags, services and the HTTP landing page of every instance in the requested lab.
- [ ] `destroy-lab.sh` must still require confirmation when run manually. The scheduled path must not prompt for manual confirmation, but it must verify the precise lab, workspace/state and expiry before teardown.
- [ ] Run `expire-labs.sh` from cron every minute on a controller that stays running independently of the disposable labs. At the first check at or after a lab’s `ExpiresAt`, start Terraform teardown of that lab’s state only. Do not destroy active labs or resources outside that state.
- [ ] Skip and report records with missing or invalid expiry data, inconsistent tags or ambiguous state. Prevent overlapping teardown attempts for the same lab, and log when each cleanup starts and whether it succeeds.

**Required evidence:**

- `project2_part3_section3_code.png` — playbook, role, template or script
- `project2_part3_section3_run.png` — successful execution and relevant result

---

### Part 4: Isolation and Expiry Drill (20 marks)

#### 4.1 Concurrent two-profile test (10 marks)

**Tasks:**

- [ ] Keep two labs active at the same time, using different profiles and different expiry times.
- [ ] Open both labs’ landing pages in separate browser tabs. Verify each instance in each lab has the right profile, page details and URL.
- [ ] Show separate Terraform state lists and tag-filtered inventories.

**Required evidence:**

- `project2_part4_section1_before.png` — the two labs’ names, distinct states and expiry times
- `project2_part4_section1_after.png` — both labs’ landing pages reachable at the same time

#### 4.2 Automatic expiry and safe teardown (10 marks)

**Tasks:**

- [ ] Show both labs active before the first expiry. Give one lab an earlier deadline and keep the other lab valid long enough to verify it after teardown.
- [ ] Let the first lab reach its expiry and prove that cron starts teardown automatically. Do not invoke the cleanup script yourself during the drill.
- [ ] Use the scheduler log and AWS/Terraform checks to confirm only the expired lab’s resources were removed. Verify the later-expiring lab’s landing page is still reachable and its state is unchanged.

**Required evidence:**

- `project2_part4_section2_before.png` — both active labs and their different expiry times
- `project2_part4_section2_after.png` — automatic teardown result for the expired lab and successful verification of the still-active lab

---

### Part 5: Documentation, Demonstration and Cleanup (10 marks)

#### 5.1 Documentation and Demonstration (5 marks)

README.md and the PDF report must include:

1. Project overview and architecture diagram
2. Prerequisites and exact deployment sequence
3. Terraform variables, modules, outputs and state strategy
4. Ansible inventory/roles and Bash automation
5. Verification results and screenshots in task order
6. Security decisions and known limitations
7. Troubleshooting and rollback/recovery instructions
8. Scheduled expiry setup, the controller’s placement and cleanup instructions

**Required evidence:**

- `project2_part5_readme_report.png` — rendered README and report contents
- `project2_part5_final_demo.png` — final working system

#### 5.2 Cleanup (5 marks)

**Tasks:**

- [ ] Capture all evidence before cleanup.
- [ ] Remove application data that blocks Terraform destroy only through the documented safe method.
- [ ] Confirm that each expired lab was automatically destroyed. Use the confirmed manual teardown wrapper for any remaining project labs, then remove the project’s scheduled expiry job.
- [ ] Verify that project EC2 instances, volumes, security groups, S3 objects/buckets and other chargeable resources are removed.
- [ ] Keep only source code, sanitized reports and screenshots in GitHub.

**Required evidence:**

- `project2_part5_terraform_destroy.png` — successful destroy
- `project2_part5_aws_cleanup.png` — AWS CLI verification showing no project resources remain

---

## 📦 Submission Guidelines

### GitHub Repository

Use your existing public GitHub repository named `CC`. Store your assigned project in:

```text
CC/Projects/Project-2-ephemeral-lab-factory/
```

Submit the direct GitHub URL of this exact project directory. The repository must contain source files, example variables, documentation, screenshots and the final report. It must not contain credentials, private keys, state files or real tfvars.

### PDF Report

Name the report:

```text
Project2_<YourName>_<YourRollNumber>.pdf
```

The report must contain a cover page, table of contents, architecture, implementation, testing, security analysis, challenges, cleanup evidence and conclusion.

---

## 📊 Grading Rubric

| Component | Marks |
|---|---:|
| Part 1: Git Repository, Planning and Security Hygiene | 15 |
| Part 2: Terraform Infrastructure | 30 |
| Part 3: Profile Configuration and Lifecycle Automation | 25 |
| Part 4: Isolation and Expiry Drill | 20 |
| Part 5: Documentation, Demonstration and Cleanup | 10 |
| **Total** | **100** |

Work that cannot be reproduced, exposes credentials, uses prohibited services, or lacks cleanup evidence may lose marks in the relevant sections.

---

## 💡 Tips for Success

- Start with the smallest working Terraform configuration, then add modules.
- Run `terraform fmt -recursive`, `terraform validate` and review `terraform plan` before every apply.
- Use tags consistently because they connect Terraform, AWS CLI and Ansible.
- Test Ansible twice and investigate any unexpected change on the second run.
- Build failure/recovery tests early rather than at the end.
- Destroy test resources as soon as the evidence is complete.

---

## 🐞 Common Issues and Checks

- **Dynamic inventory is empty:** verify AWS credentials, region and tag filters.
- **Ansible cannot connect:** verify key file permissions, username, public IP and security-group source CIDR.
- **Terraform wants unexpected replacement:** inspect the plan and state before applying.
- **Nginx reload fails:** run `nginx -t` and fix the rendered template first.
- **AWS CLI returns no targets:** run the same command without `--query` and confirm tags/region.
- **Automatic teardown did not run:** check the controller’s cron entry, UTC expiry, lab/state mapping and scheduler log before retrying.
- **Destroy fails:** identify dependencies, remove only project-owned data and rerun the verified lab’s teardown.

---

## 📚 Official References

- [GitHub Docs: Pull requests](https://docs.github.com/en/pull-requests)
- [Terraform: Modules](https://developer.hashicorp.com/terraform/language/modules)
- [Terraform: State](https://developer.hashicorp.com/terraform/language/state)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Ansible: Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [Ansible: Amazon EC2 dynamic inventory](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html)
- [AWS CLI EC2 Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/)
- [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/)
- [NGINX Documentation](https://nginx.org/en/docs/)

---

## ❓ FAQ

**Can I use a service not listed in the project?**  
No. Request instructor approval before adding a service outside the stated scope.

**Can I configure graded resources manually in the AWS Console?**  
No. The final reproducible implementation must use Terraform and the specified automation. The Console may be used only to inspect results.

**May my team use AI-generated code?**  
Follow the course academic-integrity policy. Every team member must understand, explain and reproduce all submitted work. Cite external assistance where required.

**What if exact AWS values differ from the sample?**  
Resource IDs and IP addresses will differ. Your architecture, tags, security rules, behavior and evidence must satisfy the specification.

---

## 📜 Academic Integrity

Team size and project allocation will be announced by the instructor. Discussion of concepts is allowed, but copying another team's implementation, screenshots, report or Git history is not allowed. Every member must be able to explain the complete solution.

---

## ✅ Final Checklist

- [ ] Repository structure and README are complete.
- [ ] Feature branches, pull requests and release tag are visible.
- [ ] No secrets, keys, state or real tfvars are committed.
- [ ] Terraform format, validation, plan and apply succeed.
- [ ] Required Terraform modules, variables, outputs and tags are present.
- [ ] Ansible inventory, roles/playbooks and scripts work repeatedly.
- [ ] At least two labs ran concurrently, each instance’s landing page was verified, and automatic expiry removed only the due lab.
- [ ] All exact screenshot filenames are present under screenshots/.
- [ ] PDF report is complete and matches repository evidence.
- [ ] Every project-owned AWS resource has been destroyed and verified.
