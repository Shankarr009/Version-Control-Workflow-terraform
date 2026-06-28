# Terraform Cloud VCS Integration Lab

## Overview

This lab demonstrates how to integrate Terraform Cloud with GitHub using Version Control System (VCS) integration. Once connected, Terraform Cloud automatically detects changes pushed to a GitHub repository, generates execution plans, and applies infrastructure changes on AWS without requiring Terraform commands to be executed locally.

---

# Architecture

GitHub Repository → Terraform Cloud Workspace → AWS Account

Workflow:

1. Developer modifies Terraform code.
2. Code is pushed to GitHub.
3. Terraform Cloud detects the new commit.
4. Terraform Cloud performs:

   * terraform init
   * terraform plan
   * terraform apply
5. AWS infrastructure is created or updated.
6. Terraform state is stored remotely in Terraform Cloud.

---

# Prerequisites

* AWS Account
* GitHub Account
* Terraform Cloud Account
* AWS Access Key
* AWS Secret Access Key
* GitHub Repository

---

# Step 1: Create GitHub Repository

Create a repository on GitHub.

Example:

```
terraform-vcs-lab
```

Clone the repository locally:

```bash
git clone <repository-url>
cd terraform-vcs-lab
```

---

# Step 2: Create Terraform Configuration

Create a file named:

```bash
main.tf
```

Example configuration:

```hcl
terraform {
  cloud {
    organization = "Vesper"

    workspaces {
      name = "CLI-Test"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "simple-vpc"
  }
}
```

---

# Step 3: Push Code to GitHub

Initialize Git:

```bash
git init
git add .
git commit -m "Initial Terraform configuration"
git push origin main
```

The Terraform code is now available in GitHub.

---

# Step 4: Create Terraform Cloud Workspace

1. Login to Terraform Cloud.
2. Select:

   * Create Workspace
   * Version Control Workflow
3. Connect GitHub.
4. Select the repository.
5. Create the workspace.

Terraform Cloud now continuously monitors the repository.

---

# Step 5: Configure AWS Credentials

Inside Terraform Cloud Workspace:

Settings → Variables

Add Environment Variables:

```
AWS_ACCESS_KEY_ID
```

```
AWS_SECRET_ACCESS_KEY
```

Mark both variables as Sensitive.

Terraform Cloud uses these credentials to create resources in AWS.

---

# Step 6: Automatic Infrastructure Deployment

Whenever code is pushed:

```bash
git add .
git commit -m "Update infrastructure"
git push origin main
```

Terraform Cloud automatically performs:

1. Fetch latest code from GitHub
2. Initialize providers
3. Generate execution plan
4. Show resource changes
5. Apply changes
6. Update remote state

No manual terraform apply command is required.

---

# Step 7: Monitoring Runs

Navigate to:

Workspace → Runs

Each execution displays:

* Commit ID
* Plan output
* Apply output
* Resource changes
* Execution status

This provides complete visibility into infrastructure deployments.

---

# Benefits of VCS Workflow

* Infrastructure changes are version controlled.
* Automatic deployments.
* Remote state management.
* Team collaboration.
* Audit history of every change.
* No dependency on local Terraform installation.

---

# Infrastructure Modification Example

Suppose the VPC tag is changed:

```hcl
tags = {
  Name = "production-vpc"
}
```

Push the change:

```bash
git add .
git commit -m "Updated VPC tag"
git push origin main
```

Terraform Cloud automatically detects the change and updates the AWS resource.

---

# Destroying Infrastructure in VCS Workflow

Unlike local execution, we do not usually run:

```bash
terraform destroy
```

inside the VCS workflow.

Instead, resources are destroyed by removing or commenting out resource blocks from the code.

Example:

Before:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}
```

After:

```hcl
# resource removed
```

Push the change:

```bash
git add .
git commit -m "Remove VPC"
git push origin main
```

Terraform Cloud compares:

Current State:

* VPC exists

Desired State:

* VPC removed

Terraform generates a destroy plan automatically and deletes the VPC during apply.

---

# Alternative Workspace Destruction

Terraform Cloud also provides:

Workspace → Settings → Destruction and Deletion

Options:

* Queue Destroy Plan
* Force Unlock
* Delete Workspace

A Destroy Run can be triggered directly from the Terraform Cloud UI when required.

---

# Key Learning Outcomes

After completing this lab, you should understand:

* Terraform Cloud VCS workflow
* GitHub integration
* Remote state management
* Automated plan and apply operations
* AWS credential management in Terraform Cloud
* Infrastructure lifecycle management
* Resource destruction through code changes
* CI/CD principles for Infrastructure as Code

---

# Conclusion

Terraform Cloud VCS integration enables a GitOps-style workflow where infrastructure is managed entirely through Git repositories. Every change is version controlled, automatically planned, and applied through Terraform Cloud, providing a scalable and collaborative approach to Infrastructure as Code.

# Author

**Shankar Suthar**

B.Tech Student | Cloud & DevOps Enthusiast

### Skills

* Terraform
* AWS Cloud
* Docker
* Kubernetes
* Git & GitHub
* Linux
* CI/CD

### Lab Objective

This lab was completed to gain hands-on experience with Terraform Cloud VCS-driven workflows, remote state management, GitHub integration, and automated AWS infrastructure provisioning using Infrastructure as Code (IaC).

### Connect

* GitHub: https://github.com/Shankarr009
* LinkedIn: https://www.linkedin.com/in/shankarsuthar-/ 

---

© 2026 Shankar Suthar. All rights reserved.



