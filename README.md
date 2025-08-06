# TerraformAWS
Projects for Deploying Instances , Storge Buckets and much more on AWS Using Terraform

# 🌱 Terraform AWS Labs

Hey there! 👋  
This is a personal learning repo where I’m experimenting with **Terraform on AWS**.  
I’m building out small projects to get hands-on with things like launching EC2 instances, creating S3 buckets, and setting up other cloud resources.

Each folder here is its own mini-project with its own purpose, and I'll keep adding more as I learn.

---

## 🧭 What’s Inside

| Folder              | What it Does                                 |
|---------------------|-----------------------------------------------|
| `01-ec2-instance`   | Launches a basic EC2 Ubuntu instance          |
| `02-s3-bucket`      | Creates an S3 bucket with versioning enabled  |
| `03-rds-instance`   | (Coming soon) Set up a MySQL RDS instance     |

---

## 🔧 What You’ll Need

Before running any of the projects, make sure you’ve got:

- [Terraform installed](https://developer.hashicorp.com/terraform/downloads)
- [AWS CLI installed](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
- AWS credentials configured (via `aws configure` or environment variables)

---

## 🚀 Running a Project

Each folder is standalone. Just go into one and run Terraform from there.

```bash
cd 01-ec2-instance
terraform init
terraform apply
