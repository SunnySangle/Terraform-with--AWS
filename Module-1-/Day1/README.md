# Day 1: Introduction to Terraform

## Learning goals

By the end of this lesson, you should be able to:

- Explain Infrastructure as Code (IaC) in simple terms.
- Describe why teams use IaC and Terraform.
- Recognize the basic Terraform workflow.
- Install Terraform and the AWS CLI on Windows.
- Prepare an AWS account and credentials for a learning environment.

## 1. What is Infrastructure as Code?

Infrastructure means the technology an application runs on, such as servers, networks, databases, and storage.

**Infrastructure as Code (IaC)** means describing and managing that infrastructure with files and automation instead of creating every resource by hand in a website.

Think of it like a recipe: the file describes what you want, and the tool follows the recipe to create or update it.

## 2. Why use IaC?

- **Consistency:** Create matching development, test, and production environments.
- **Speed:** Automate repeated setup instead of clicking through it each time.
- **Fewer mistakes:** Reuse reviewed instructions rather than relying on memory.
- **Version history:** Store changes in Git and see who changed what.
- **Scale:** Apply the same setup to one server or many.
- **Collaboration:** Teammates can review and share infrastructure changes.
- **Cost control:** Make resources easier to inventory and remove when they are no longer needed.
- **Recovery and troubleshooting:** Recreate an environment from its configuration.

IaC does not automatically make cloud resources cheap or secure. You still need to review what will be created, who can access it, and when it should be removed.

## 3. What is Terraform?

Terraform is an IaC tool from HashiCorp. You describe the cloud resources you want in configuration files, and Terraform uses a **provider** to communicate with a service such as AWS, Azure, or Google Cloud.

For example, a Terraform configuration can describe a small virtual server. Terraform checks the configuration against the current infrastructure and shows what it would change.

The configuration is the desired result; Terraform works out the steps to move the real environment toward that result.

## 4. Terraform workflow

A typical workflow is:

1. **Write** configuration files, commonly ending in `.tf`.
2. **Initialize** the folder and download the required provider plugins.
3. **Validate** the configuration syntax and structure.
4. **Plan** to preview the changes Terraform intends to make.
5. **Apply** the plan to create or update resources.
6. **Destroy** resources when you intentionally want to remove them.

Common commands:

```powershell
terraform init
terraform validate
terraform plan
terraform apply
terraform destroy
```

`terraform plan` is a preview. Read it before applying. `terraform destroy` can remove resources and their data, so use it only when you intend to tear down the environment.

## 5. Install Terraform on Windows

Use the official [HashiCorp Terraform install page](https://developer.hashicorp.com/terraform/install). For most Windows 11 computers, choose the **Windows AMD64** download. `386` is for 32-bit Windows and is not the usual choice for Windows 11.

1. Download the Windows AMD64 ZIP from the official page.
2. Extract the ZIP. The extracted folder should contain `terraform.exe`.
3. Move that folder to a stable location, such as `C:\Tools\Terraform`.
4. Add the folder containing `terraform.exe` to your Windows **Path** environment variable.
   - Search Windows for **Edit the system environment variables**.
   - Choose **Environment Variables**.
   - Select **Path** under your user variables (or system variables if you want it available to all users), then choose **Edit** and **New**.
   - Add the folder path, for example `C:\Tools\Terraform`.
5. Open a new PowerShell window and verify:

```powershell
terraform version
```

If Windows says the command is not found, check that Path points to the folder containing `terraform.exe`, then open a new terminal.

## 6. Create an AWS account

If you do not already have an AWS account, use the [AWS sign-up page](https://portal.aws.amazon.com/billing/signup). AWS may ask you to verify your email and phone number, provide billing details, and select a support plan. Review the current terms and charges shown during sign-up; cloud resources can incur costs.

After creating the account:

- Turn on multi-factor authentication (MFA) for the root user.
- Keep the root credentials private and use the root user only for account-level tasks.
- Do not create or use root access keys.
- Set a billing alert or budget before experimenting.

## 7. Set up an identity for learning

For production and team use, AWS recommends temporary credentials through IAM Identity Center or roles where possible. For a basic personal learning account, follow your course or organization’s current AWS access guidance.

If you create an IAM user for this exercise:

1. Sign in to the AWS Console as root only to perform the initial account setup.
2. Open **IAM → Users → Create user** and choose a username such as `tf-user`.
3. Grant only the permissions needed for the lesson. **AdministratorAccess gives broad control over the account**; avoid it for everyday use and do not use it in production.
4. Require MFA for console access.
5. Sign in as the new identity and confirm it works.

AWS changes its console screens over time, so the wording and order of these steps may differ. See [AWS IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) and [root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html).

## 8. Install the AWS CLI on Windows

Terraform's AWS provider needs AWS credentials to make authorized API calls. Install the AWS CLI using AWS's official [Windows installation instructions](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

After installation, open a new PowerShell window and check it:

```powershell
aws --version
```

To update an existing AWS CLI v2 installation, AWS documents:

```powershell
aws update
```

## 9. Configure AWS credentials

Prefer temporary credentials, such as those supplied through IAM Identity Center, when available. Follow AWS's [CLI configuration guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) for that setup.

If your course specifically requires an access key for a learning IAM user:

1. Create the key for that IAM user, never for the root user.
2. Treat the secret key like a password. Do not paste it into Terraform files, screenshots, chat, or Git.
3. Configure it with the AWS CLI's supported credential flow. Avoid saving the downloaded key CSV in your project folder.
4. Verify which AWS identity the CLI is using:

```powershell
aws sts get-caller-identity
```

Never commit credentials, `.csv` key downloads, or Terraform state files to a public repository. If an access key is exposed, deactivate it promptly and replace it.

## 10. Quick recap

- IaC describes infrastructure in reusable files.
- Terraform compares the desired setup with the current setup and proposes changes.
- `init`, `validate`, `plan`, and `apply` are common steps; `destroy` removes resources.
- Review a plan before applying it, and watch cloud costs.
- Protect AWS credentials and use the least access needed.

### Next lesson

Create a small Terraform configuration for AWS, initialize its provider, and inspect a plan before creating any resources.

## Official references

- [Install Terraform](https://developer.hashicorp.com/terraform/install)
- [AWS CLI installation for Windows](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [AWS IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- [AWS CLI configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)
