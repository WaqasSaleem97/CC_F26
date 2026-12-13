# Cloud Computing F26 – Student Projects

This directory contains ten project specifications based only on the concepts covered in Labs 01–15. Each project uses the same 100-mark structure and requires reproducible infrastructure, safe automation, verification, documentation and cleanup. Every project specification also includes a full-resolution architecture picture with a simple four-step explanation.

## Project Catalog

| No. | Project | Main Course Coverage |
|---:|---|---|
| 1 | [AWS Resource Inventory and Compliance Dashboard](Project1.md) | Labs 06–07 and 09–14 |
| 2 | [Tag-Driven Ephemeral Lab Environment Factory](Project2.md) | Labs 02–03 and 09–14 |
| 3 | [Secure Gitea Collaboration Platform with Backup and Restore](Project3.md) | Labs 07–08 and 11–14 |
| 4 | [Scheduled EC2 Cost-Control and Resource Lifecycle Manager](Project4.md) | Labs 06–07 and 09–13 |
| 5 | [Canary Release Platform with Nginx Weighted Routing](Project5.md) | Labs 03 and 10–15 |
| 6 | [Three Websites on One EC2 with Nginx Subdomains](Project6.md) | Labs 06–07 and 09–15 |
| 7 | [Terraform IAM Joiner-Mover-Leaver Automation](Project7.md) | Labs 02–03, 09 and 13–14 |
| 8 | [Multi-Application HTTPS Gateway with Certificate Rotation](Project8.md) | Labs 07 and 11–15 |
| 9 | [Web Infrastructure Disaster Recovery and Restore Validation](Project9.md) | Labs 09–15 |
| 10 | [Cloud Incident Evidence Collection and Response Workspace](Project10.md) | Labs 04, 06–07 and 09–15 |

## Common Submission Rules

- Complete the project listed for your group in the Allocation Table below.
- Use the exact specification, evidence filenames and repository structure in the assigned project file.
- Use Terraform for graded infrastructure and Ansible/Bash for the required configuration and operations.
- Do not commit credentials, private keys, Terraform state, real tfvars, passwords or generated secrets.
- Capture all evidence before cleanup and destroy every project-owned AWS resource.
- Use your existing public GitHub repository named `CC`.
- Store the assigned work under `CC/Projects/Project-<number>-<project-slug>/`.
- Submit the direct URL of that project directory and the required PDF report.

## Standard Marks Distribution

| Component | Marks |
|---|---:|
| Git Repository, Planning and Security Hygiene | 15 |
| Terraform Infrastructure | 30 |
| Project-Specific Automation | 25 |
| Verification and Scenario Drill | 20 |
| Documentation, Demonstration and Cleanup | 10 |
| **Total** | **100** |

## Allocation Table

**29 groups and 77 students:** 1 solo student, 8 pairs, and 20 groups of three. Nine projects have three groups each; Project 9 has two.

Groups are matched by the relative workload of the projects:

- **Lower workload — Projects 3, 6, and 7:** Pairs are assigned to the more contained projects. The solo student is assigned Project 6, which uses one EC2 instance to serve three static sites.
- **Moderate workload — Projects 1 and 10:** Groups of three handle the multi-host dashboard or evidence-collection workflow.
- **Higher workload — Projects 2, 4, 5, 8, and 9:** Groups of three handle lifecycle automation, canary release testing, HTTPS gateway setup, or disaster recovery.

| Assigned project | Students | Group size |
|---|---|---:|
| [Project 1](Project1.md) | Tayyaba Ziafat, Saleha Taj, Ayesha Maqsood Awan | 3 |
| [Project 1](Project1.md) | Umme Ammara, Sara Ajmal, Tayyaba Noor | 3 |
| [Project 1](Project1.md) | Fatima Ashraf, Isma Sajid, Nida Wajid | 3 |
| [Project 2](Project2.md) | Tuba Zainab, Fatima Jaleel, Maryum Nasim | 3 |
| [Project 2](Project2.md) | Minahil Ayub, Hajra Zafar, Pakeeza Tehseen | 3 |
| [Project 2](Project2.md) | Afifa Arooj, Wania Zainab, Niba Sadiq | 3 |
| [Project 3](Project3.md) | Laiba Saleem, Laiba Tariq | 2 |
| [Project 3](Project3.md) | Dua Malik, Alizeh Anwar | 2 |
| [Project 3](Project3.md) | Samreen Zia, Ayesha Kanwal | 2 |
| [Project 4](Project4.md) | Malaika Irfan, Zahra Akram, Muskan Zeeshan | 3 |
| [Project 4](Project4.md) | Ayesha Abbas, Momina Asim, Hira Faisal Khan | 3 |
| [Project 4](Project4.md) | Amna Sarwar, Shanza Anum, Eman Hussain | 3 |
| [Project 5](Project5.md) | Taanis Zahra, Fiza Jabbar, Mahnoor Pervaiz | 3 |
| [Project 5](Project5.md) | Laiba Amjad, Maleeha Nadeem, Umaiza Waseem | 3 |
| [Project 5](Project5.md) | Anoosha Irfan, Eman Tanveer, Areesha Tasawar | 3 |
| [Project 6](Project6.md) | Seerat Fatima, Laiba Malik | 2 |
| [Project 6](Project6.md) | Hifza Shakeel, Munazza Ishfaq Allies Shaista | 2 |
| [Project 6](Project6.md) | Muneeza Amber Ejaz | 1 |
| [Project 7](Project7.md) | Ayesha Asif, Faiqa Shazahad | 2 |
| [Project 7](Project7.md) | Laibah Bakhtawar, Hadia Eman Malik | 2 |
| [Project 7](Project7.md) | Noor ul Ain, Tanees Zahra | 2 |
| [Project 8](Project8.md) | Areeba Mahnoor Fatima, Samavia Zahid, Naila Abdullah | 3 |
| [Project 8](Project8.md) | Mahnoor Khan, Wajiha Majid, Zainab | 3 |
| [Project 8](Project8.md) | Sidra Iftikhar, Iraj Taimur Malik, Sehrish Fatima | 3 |
| [Project 9](Project9.md) | Maryum Amin, Maira Rizwan, Hafsa Tariq | 3 |
| [Project 9](Project9.md) | Kashaf Noor, Mantasha Shahzadi, Insa Ilyas | 3 |
| [Project 10](Project10.md) | Inshara Batool, Tehreem Mubashar, Sana Noor Bhatti | 3 |
| [Project 10](Project10.md) | Ayesha Afifa, Areeba Habib, Ayesha Maqsood | 3 |
| [Project 10](Project10.md) | Sidra Faisal, Maria Khan, Eman Kashif | 3 |
