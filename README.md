# Valery Nyandja Chuimi

**Cloud & DevOps Engineer** · Microsoft Certified Azure Administrator Associate (AZ-104) · [LinkedIn](https://www.linkedin.com/in/valery-nyandja-831a07173/)

I work with AWS, Azure and Linux. I use Terraform to make infrastructure repeatable and CI pipelines to catch configuration mistakes before deployment.

## Featured project · [Private web servers behind an AWS load balancer](https://github.com/valery199/aws-terraform-infrastructure)

[![Terraform CI](https://github.com/valery199/aws-terraform-infrastructure/actions/workflows/terraform.yml/badge.svg)](https://github.com/valery199/aws-terraform-infrastructure/actions)

I designed a two-zone AWS network where the load balancer is public and both EC2 instances stay private. The servers accept application traffic only from the load balancer. They use encrypted root volumes and require IMDSv2.

| Explore the project | What to look for |
| --- | --- |
| [Networking](https://github.com/valery199/aws-terraform-infrastructure/blob/main/modules/network/main.tf) | Separate routes for public and private subnets across two Availability Zones |
| [Linux and security](https://github.com/valery199/aws-terraform-infrastructure/blob/main/modules/web/main.tf) | Security group rules and a systemd service that starts without internet access |
| [Automated tests](https://github.com/valery199/aws-terraform-infrastructure/blob/main/tests/network.tftest.hcl) | Subnet and instance counts checked with a mocked AWS provider |

## Tools I use

- **Cloud and infrastructure** · AWS, Azure, Terraform, Ansible
- **Delivery and containers** · GitHub Actions, Jenkins, Docker, Kubernetes
- **Systems and scripting** · Linux, Windows Server, Bash, PowerShell
