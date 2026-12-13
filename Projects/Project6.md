# 🌐 Project 6 – Three Websites on One EC2 with Nginx Subdomains

**Due Date:** To be announced  
**Total Marks:** 100  
**Submission Format:** GitHub Repository + PDF Report  
**Course Coverage:** Labs 06–07 and 09–15

---

## 📋 Project Overview

Build a small hosting service on **one Ubuntu EC2 instance**. Install **one Nginx server** and use it to serve three different static websites. Every website uses the same public IP and the same HTTP port. Nginx chooses the website by the requested hostname, so students can open each site's home page at `/`.

### Problem to Solve

**Think of this as:** three different websites sharing one physical address. The subdomain tells Nginx which website the visitor wants.

A student team needs a portfolio, a course information site and a help site. Renting one server for each would be unnecessary for these small sites. The team needs to host them together while keeping their content, configuration and logs separate.

### Scope

- One Ubuntu EC2 instance with a VPC, public subnet, internet access and a security group configured through Terraform.
- One Nginx installation on that instance. Three static sites, three exact `server_name` entries and three document roots. Serve the files directly from this instance.
- Use local test subdomains by default. A purchased domain, Route 53, a public hosted zone and HTTPS are not required for the graded lab.
- No additional backends, load balancer, containers or reverse proxy are required. Do not route the three sites using paths such as `/site1/` or different ports.

### Expected Final Result

From the testing computer, the three addresses below open three different home pages. They all reach the same EC2 public IPv4 address on port 80. An unconfigured hostname returns HTTP `404` instead of displaying one of the websites.

| Address | Website | Document root on EC2 |
|---|---|---|
| `http://site1.project6.test/` | Portfolio | `/var/www/project6/site1` |
| `http://site2.project6.test/` | Course information | `/var/www/project6/site2` |
| `http://site3.project6.test/` | Help page | `/var/www/project6/site3` |

Use these names for local testing. If you already control a domain, you may substitute its three subdomains; document the mapping and use the same names throughout your code, tests and evidence.

### Mandatory Rules

- Provision graded cloud resources with Terraform. Configure Nginx and deploy site files with Ansible; a second run must be safe.
- Restrict SSH and lab HTTP access to the documented client/admin IP ranges. Serve only sample content. Do not include real personal information or login forms in the lab sites.
- Never commit AWS credentials, private keys, passwords, Terraform state, real tfvars or generated secret files.
- Capture evidence before cleanup and remove chargeable resources after verification.

---

## 🎯 Learning Objectives

- Distinguish DNS name resolution from Nginx hostname selection.
- Use separate Nginx virtual hosts and document roots on one instance.
- Provision the instance with Terraform and configure it with an Ansible role.
- Verify correct hostnames, reject unknown names and update one site independently.

---

## 🧱 Architecture Overview

![Architecture: the testing computer sends three hostnames to one Nginx server on one Ubuntu EC2. Each hostname selects a different local document root.](images/project6-architecture.png)

### Simple Project Flow

1. **Resolve:** The testing computer maps all three names to the same EC2 public IP.
2. **Connect:** The browser connects to Nginx on HTTP port `80` and sends the requested hostname.
3. **Match:** Nginx selects the corresponding `server_name` and serves that site's local files.
4. **Verify:** All three URLs respond at `/` with distinct content. An unconfigured name returns `404`.

Your report must include your own architecture diagram showing the network boundary, approved inbound traffic and actual hostname-to-directory mapping. Identify what Terraform provisions and what Ansible configures.

### Can I use the EC2 public DNS name?

**You cannot create public subdomains beneath the AWS-assigned hostname.** For example, `site1.ec2-....compute.amazonaws.com` does not automatically resolve to your EC2 instance. AWS provides the instance name; it does not delegate the corresponding DNS zone to you. Adding that name to Nginx's `server_name` alone cannot create a DNS record.

- **No domain required (recommended for class):** Use the three `.test` names above in the testing computer's `hosts` file. These names work only on computers where you add the mapping. For curl-only tests, `--resolve` does the same job for one command.
- **If you control a public domain:** At your DNS provider, create one record per subdomain. Use three `A` records pointing to the same EC2 public IPv4 address, or three `CNAME` records pointing to the same AWS-provided EC2 **public** DNS name. Visitors open your subdomain names; Nginx selects a site using those names, not the CNAME target. Recheck your target if the EC2 public address changes.

Add a line like this to the **computer running the browser**. This is not a change to DNS on the server:

```text
<EC2_PUBLIC_IP> site1.project6.test site2.project6.test site3.project6.test
```

On Linux and macOS, use `/etc/hosts`. On Windows, use `C:\Windows\System32\drivers\etc\hosts` with administrator rights. Substitute the instance's actual public IPv4 address.

---

## 📝 Requirements

### Part 1: Git Repository, Planning and Security Hygiene (15 marks)

#### 1.1 Repository Structure (5 marks)

Use this minimum structure and extend it where needed:

```text
Project-6-nginx-subdomain-hosting/
├── README.md
├── .gitignore
├── terraform/
│   ├── terraform.tfvars.example
│   └── modules/
│       ├── network/
│       └── web/
├── ansible/
│   ├── group_vars/
│   ├── playbooks/site.yml
│   └── roles/nginx_sites/
│       ├── files/
│       │   ├── site1/
│       │   ├── site2/
│       │   └── site3/
│       └── templates/
├── scripts/verify-sites.sh
├── screenshots/
└── report/
```

**Tasks:**

- [ ] Create the folder structure and document the purpose of each major directory.
- [ ] Keep each site's source files in its own folder. Keep generated files separate from source code.

**Required evidence:**

- `project6_part1_project_structure.png` — readable folder tree.

#### 1.2 Git Workflow (5 marks)

**Tasks:**

- [ ] Create at least two feature branches and merge them through pull requests with useful descriptions.
- [ ] Preserve readable commits and create the release tag `project6-v1.0`.

**Required evidence:**

- `project6_part1_git_history.png` — branch/commit graph and release tag.
- `project6_part1_pull_request.png` — merged pull request.

#### 1.3 .gitignore and Secret Protection (5 marks)

**Tasks:**

- [ ] Ignore `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfvars`, `*.tfvars.json`, `*.pem`, `*.key`, `.aws/` and `.env`. Commit only example variables.
- [ ] Inspect staged files and Git history before submission. Do not display secret values in evidence.

**Required evidence:**

- `project6_part1_gitignore.png` — ignore rules and a clean repository check.

---

### Part 2: Terraform Infrastructure (30 marks)

#### 2.1 Network and Security Group (10 marks)

**Tasks:**

- [ ] Create one VPC, one public subnet and a route to the internet gateway. Enable VPC DNS support and DNS hostnames.
- [ ] Allow inbound SSH (`22`) from the admin IP range and HTTP (`80`) from the intended testing IP range. Explain both rules.

**Required evidence:**

- `project6_part2_section1_code.png` — network and security-group configuration.
- `project6_part2_section1_result.png` — applied routes and inbound rules.

#### 2.2 Single EC2 Instance (10 marks)

**Tasks:**

- [ ] Provision one Ubuntu EC2 instance with a public IPv4 address and SSH key access. Use a compute module.
- [ ] Tag the instance with `Project`, `Environment` and `Owner`. Output the instance ID, public IPv4 address and EC2 public DNS name.
- [ ] Use the same instance for all three sites. Keep the private SSH key outside Git.

**Required evidence:**

- `project6_part2_section2_code.png` — compute module and outputs.
- `project6_part2_section2_result.png` — one EC2 instance, outputs and working SSH access.

#### 2.3 Validation and Handoff to Ansible (10 marks)

**Tasks:**

- [ ] Run `terraform fmt -check -recursive` and `terraform init`, then `terraform validate`, `terraform plan` and `terraform apply`.
- [ ] Use the Terraform output to populate the Ansible inventory. Verify that the inventory targets the single project instance.
- [ ] Record the deployment sequence so another student can reproduce it with their own variables.

**Required evidence:**

- `project6_part2_section3_code.png` — Terraform outputs and inventory setup without credentials.
- `project6_part2_section3_result.png` — successful validation and an Ansible connection check.

---

### Part 3: Nginx Subdomain Hosting (25 marks)

#### 3.1 Create Three Independent Websites (8 marks)

**Tasks:**

- [ ] Write three static home pages. Give each a recognizably different title and design.
- [ ] Include one unique test marker per home page: `PROJECT6-SITE1`, `PROJECT6-SITE2` and `PROJECT6-SITE3`, respectively.
- [ ] Deploy the files to the three separate document roots using Ansible. Nginx must be able to read the files but must not need permission to write them.

**Required evidence:**

- `project6_part3_section1_code.png` — the site source directories and deployment task.
- `project6_part3_section1_run.png` — deployed document roots and site file ownership/permissions.

#### 3.2 Configure Hostname-Based Virtual Hosts (12 marks)

**Tasks:**

- [ ] Install and enable Nginx with an Ansible role. Use variables and a reusable template to generate one `server` block per hostname.
- [ ] Set each block's exact `server_name` and matching `root`. All three must listen on port 80 and serve their home page at `/`.
- [ ] Define one default server for port 80 that returns `404` for unconfigured hostnames or a direct IP request. On the new lab instance, disable the stock default site before enabling its replacement. Do not change unrelated sites.

Example of one site block; the second and third blocks use their own names and roots:

```nginx
server {
    listen 80;
    server_name site1.project6.test;
    root /var/www/project6/site1;
    index index.html;
    access_log /var/log/nginx/project6-site1.access.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Use a separate block for unmatched requests:

```nginx
server {
    listen 80 default_server;
    server_name _;
    return 404;
}
```

**Required evidence:**

- `project6_part3_section2_code.png` — mapping variables, reusable server-block template and fallback.
- `project6_part3_section2_run.png` — rendered hostname and document root for each of the three enabled sites.

#### 3.3 Validate, Reload and Log (5 marks)

**Tasks:**

- [ ] Give each website its own Nginx access log. Generate one request per site and identify its log entry.
- [ ] Run `nginx -t` before reloading. Use an Ansible handler so a failed configuration test prevents a reload and an unchanged configuration does not trigger one.
- [ ] Re-run the playbook without changing inputs and show that it makes no unnecessary changes.

**Required evidence:**

- `project6_part3_section3_code.png` — per-site log setup and validate/reload handler.
- `project6_part3_section3_run.png` — successful validation, repeat-run result and separate log entries.

---

### Part 4: Routing Verification and Change Drill (20 marks)

#### 4.1 Prove All Three URLs Use the Same Server (10 marks)

**Tasks:**

- [ ] Open each URL at `/` in a browser. Each tab must show its own hostname and content.
- [ ] Write `scripts/verify-sites.sh` to check HTTP status `200` and the unique expected marker for each hostname. Use the same EC2 public IPv4 for all three requests and report PASS or FAIL per hostname.
- [ ] Test an unconfigured hostname against the same IP and confirm it returns `404`. The script should exit nonzero if any test fails.

For example, this checks name-based routing from a testing terminal without editing its hosts file:

```bash
EC2_PUBLIC_IP="REPLACE_WITH_YOUR_EC2_PUBLIC_IPV4"
curl --resolve "site1.project6.test:80:${EC2_PUBLIC_IP}" http://site1.project6.test/
```

**Required evidence:**

- `project6_part4_site1.png`, `project6_part4_site2.png` and `project6_part4_site3.png` — one browser screenshot per site showing the URL and unique page.
- `project6_part4_section1_tests.png` — script output for the three successful requests and the rejected hostname.

#### 4.2 Change One Site Without Changing the Others (10 marks)

**Tasks:**

- [ ] Record the response from all three home pages. Make a visible change only to Site 2 without changing its marker, then deploy again.
- [ ] Show that Site 2 displays the change and that Site 1 and Site 3 have the same content as before. Use before/after body hashes or a content comparison.
- [ ] Re-run the routing checks and explain why the three sites remain independent even though they use one Nginx service.

**Required evidence:**

- `project6_part4_section2_before.png` — initial content or hashes for the three sites.
- `project6_part4_section2_after.png` — Site 2 changed, Site 1 and Site 3 unchanged and all route tests passing.

---

### Part 5: Documentation, Demonstration and Cleanup (10 marks)

#### 5.1 Documentation and Demonstration (5 marks)

README.md and the PDF report must include:

1. The architecture and the three hostname-to-document-root mappings.
2. The Terraform and Ansible deployment sequence.
3. The name-resolution method used and why the EC2 public DNS name does not grant public subdomains.
4. The three browser tests, the unknown-host test and the independent-update test, with screenshots in task order.
5. Security choices, troubleshooting, limitations and cleanup instructions.

**Required evidence:**

- `project6_part5_readme_report.png` — rendered README and report contents.
- `project6_part5_final_demo.png` — final demo with all three sites verified.

#### 5.2 Cleanup (5 marks)

**Tasks:**

- [ ] Capture the required evidence. Remove only the hosts-file entries or optional DNS records that you added for this project.
- [ ] Run `terraform destroy` for your project resources. Verify that the EC2 instance is terminated, and that project-owned volumes and network resources are removed.

**Required evidence:**

- `project6_part5_terraform_destroy.png` — successful destroy.
- `project6_part5_aws_cleanup.png` — AWS CLI verification using the project resource IDs or tags.

---

## 📦 Submission Guidelines

### GitHub Repository

Use your existing public GitHub repository named `CC`. Store this project in:

```text
CC/Projects/Project-6-nginx-subdomain-hosting/
```

Submit the direct GitHub URL of this directory. Include source files, example variables, documentation, sanitized screenshots and the final report. Do not include credentials, private keys, real tfvars or Terraform state.

### PDF Report

Name the report `Project6_<YourName>_<YourRollNumber>.pdf`. Include a cover page, table of contents, architecture, implementation, verification, security notes, cleanup evidence and conclusion.

---

## 📊 Grading Rubric

| Component | Marks |
|---|---:|
| Part 1: Git Repository, Planning and Security Hygiene | 15 |
| Part 2: Terraform Infrastructure | 30 |
| Part 3: Nginx Subdomain Hosting | 25 |
| Part 4: Routing Verification and Change Drill | 20 |
| Part 5: Documentation, Demonstration and Cleanup | 10 |
| **Total** | **100** |

---

## 💡 Tips for Success

- First make one site work by hostname; then use the same template for the other two.
- Put both the hostname and the expected page marker in each test so a shared default page cannot pass all three checks.
- Keep the EC2 instance's security group narrow and destroy the instance after the demo.

## 🐞 Common Issues and Checks

- **Name does not resolve:** Confirm that the hosts-file entry is on the browser's computer, not only on EC2, and points to the current public IP. Test with `curl --resolve` to separate name-resolution trouble from Nginx trouble.
- **All names show the same page:** Check the exact `server_name` and document root for each block. Check which site configuration files are enabled.
- **Nginx reports a duplicate default server:** Ensure only one enabled block declares `default_server` on port 80.
- **Connection times out:** Verify the public IPv4 address, subnet route, security-group source and Nginx service status.
- **The browser tries HTTPS automatically:** Use the explicit `http://` URL for the restricted lab or verify with curl. For real public hosting, configure HTTPS with a certificate valid for the hostnames you serve; HTTPS is outside the graded scope here.

---

## 📚 Official References

- [NGINX: Name-based virtual servers and request processing](https://nginx.org/en/docs/http/request_processing.html)
- [NGINX: The server_name directive](https://nginx.org/en/docs/http/server_names.html)
- [AWS: View DNS hostnames for your EC2 instance](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-dns-viewing.html)
- [AWS: Point a domain to an EC2 instance](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-ec2-instance.html)
- [AWS: Supported A and CNAME record types](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
- [RFC 2606: The reserved .test domain](https://www.rfc-editor.org/rfc/rfc2606#section-2)
- [curl: The --resolve option](https://curl.se/docs/manpage.html#--resolve)
- [Terraform: Modules](https://developer.hashicorp.com/terraform/language/modules)
- [Ansible: Handlers](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html)

---

## ❓ FAQ

**Do I need three EC2 instances or three ports?**  
No. One Ubuntu instance runs one Nginx service on port 80. The hostname distinguishes the sites.

**Do I need to buy a domain?**  
No. Use the three `.test` names on the browser's computer. A real domain is optional.

**How is this different from Project 8?**  
[Project 8](Project8.md) proxies different paths on one hostname to separate application backends. Here, the **hostname** changes while the path is still `/`, and Nginx serves every site directly from the **same host**.

---

## 📜 Academic Integrity

Follow the course academic-integrity policy. Each team member must understand and be able to reproduce the submitted work. Do not copy another team's code, screenshots, report or Git history.

---

## ✅ Final Checklist

- [ ] One Ubuntu EC2 instance provisioned through Terraform.
- [ ] Three websites served at `/` by three exact hostnames on one Nginx service.
- [ ] Three document roots, separate access logs and one default 404 response.
- [ ] Ansible configuration validated and repeatable.
- [ ] Browser tests, automated routing checks and one-site change drill verified.
- [ ] GitHub submission, PDF report and screenshots complete.
- [ ] Project resources and test-name mappings cleaned up.
