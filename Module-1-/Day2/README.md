Day 2: Create an EC2 Instance with Terraform

In this lesson, we define an AWS EC2 instance in Terraform. We set its Amazon Machine Image (AMI), instance type, and tag in a separate `main.tf` configuration file.

> **Note:** This lesson's configuration belongs in `main.tf`. It is separate from this Markdown lesson file.

## What you need

- Terraform installed
- AWS CLI installed and configured with an identity allowed to create EC2 resources
- An AWS region and an AMI ID that is available in that region

## The `main.tf` configuration

Create a file named `main.tf` in your Terraform working directory and add:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.75.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "myserver" {
  ami           = "ami-0960c2f9139091f16"
  instance_type = "t3.micro"

  tags = {
    Name = "Sample Server-1"
  }
}
```

### What each part means

- `required_providers` tells Terraform to use the AWS provider from HashiCorp.
- `provider "aws"` sets the AWS region to Mumbai (`ap-south-1`).
- `aws_instance` describes an EC2 virtual server.
- `ami` selects the machine image used to launch the server. AMI IDs are region-specific; confirm this ID is available in `ap-south-1` and suitable for your account before applying.
- `instance_type` sets the server's size. Check current AWS availability and pricing for your account and region.
- `tags` add a label to help identify the resource. AWS tag keys are case-sensitive; `Name` is the conventional key used for an EC2 instance name.

## Run the Terraform workflow

Run these commands from the folder containing `main.tf`:

```powershell
terraform init
terraform fmt
terraform validate
terraform plan
```

- `init` downloads the AWS provider and prepares the working directory.
- `fmt` formats the Terraform files.
- `validate` checks the configuration for errors.
- `plan` previews the changes Terraform intends to make.

Read the plan carefully. If it shows the expected EC2 instance and you are ready for AWS to create it, run:

```powershell
terraform apply
```

Terraform asks for confirmation. Type `yes` only after reviewing the plan. Creating an EC2 instance can incur charges.

## Clean up when finished

If you no longer need the instance, preview its removal:

```powershell
terraform plan -destroy
```

Then remove it when you are sure:

```powershell
terraform destroy
```

Review the destroy plan before confirming. It removes resources managed by this Terraform configuration.

## Important reminders

- Keep AWS credentials out of `main.tf` and out of GitHub.
- Do not commit Terraform state files (`terraform.tfstate`) or secret files to a public repository.
- The AMI ID may change or may not be available in another AWS region. Check the current AMI in the AWS Console or use a data source to look it up dynamically.
- The example pins the AWS provider to version `6.75.0`; Terraform will use that version when available. If `terraform init` reports that the version cannot be found, check the current provider releases and update the constraint.
