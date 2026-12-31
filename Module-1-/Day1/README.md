# Day 1: Introduction to Terraform & Environment Setup

## Topics Covered

- Understanding Infrastructure as Code (IaC)
- Why we need IaC
- What is Terraform and its benefits
- Terraform Workflow
- Installing Terraform on Windows
- Creating an AWS Account & IAM Admin User
- Installing & Updating AWS CLI v2 on Windows

---

## 1. Key Learning Points

### What is Infrastructure as Code?
Provisioning and managing your infrastructure through code instead of manual console processes.

### Why Infrastructure as Code?
- **Consistency:** Identical environments across dev, staging, and production
- **Time Efficiency:** Automated provisioning saves hours of manual work
- **Cost Management:** Easy to track costs and automate resource cleanup
- **Scalability:** Deploy to hundreds of servers with the same effort as one
- **Version Control:** Track infrastructure changes in Git
- **Reduced Human Error:** Eliminate manual configuration mistakes
- **Collaboration:** Teams can review and work together on infrastructure code

### Benefits of IaC
- Consistent environment deployment
- Easy to track and manage costs
- Write once, deploy many (single codebase)
- Time-saving automation and scheduled destruction
- Reduced human error
- Version control for infrastructure changes
- More developer focus on application development
- Easy creation of identical production environments for troubleshooting

### What is Terraform?
Terraform is an Infrastructure as Code tool that helps you set up and manage cloud resources—like servers, storage, or databases—using declarative text files. It supports multi-cloud environments, allowing consistent and efficient infrastructure management.

Instead of clicking through a web console to create a cloud server, you describe the desired state in a Terraform file. Terraform compares that description with what already exists and makes the required changes.

### How Terraform Works
`Write Terraform files` → `Run Terraform commands` → `Call AWS APIs through Terraform Provider`

**Terraform Workflow Phases:**
1. `terraform init` — Initialize the working directory and download providers
2. `terraform validate` — Validate the configuration files for syntax and consistency
3. `terraform plan` — Create and preview an execution plan
4. `terraform apply` — Apply the changes to reach the desired state
5. `terraform destroy` — Destroy the managed infrastructure when no longer needed

---

## 2. How to Install Terraform (Windows)

### Step 1: Download Terraform
1. Search **Terraform** on Google and open the official **HashiCorp Terraform Install Page**.
2. Scroll down to **Operating System** and select **Windows**.
3. Under **Binary download**, click **Download** next to **386** *(Note: Windows 11 is 64-bit, so if 386 gives any issues later, use **AMD64** instead)*.

### Step 2: Extract & Copy the Folder Path
1. Open your **Downloads** folder.
2. Right-click the downloaded `.zip` file and click **Extract All...** > **Extract**.
3. Open the newly extracted folder (make sure `terraform.exe` is visible inside).
4. Click the address bar at the top of File Explorer and press **Ctrl + C** to copy the folder path.

### Step 3: Add to Windows Environment Variables
1. Click the Windows Search bar, type `env`, and select **Edit the system environment variables**.
2. Click the **Environment Variables...** button at the bottom.
3. Under **System variables** (the bottom section), find and select **Path**, then click **Edit...**
4. Click **New** and press **Ctrl + V** to paste the copied folder path.
5. Click **OK** > **OK** > **OK** to close and save all three windows.

### Step 4: Verify in Terminal
1. Open a **new** Terminal (Command Prompt or PowerShell).
2. Run:
   ```powershell
   terraform --version
   ```
3. Confirm that the Terraform version prints on the screen.

---

## 3. Create an AWS Account

1. **Start Sign-Up:** Go to the **AWS Account Sign-Up Page** and click **Create a new AWS account**.
2. **Verify Your Email:** Enter your root email address and an account name, then enter the verification code sent to your inbox.
3. **Set a Root Password:** Create a strong password for your root user and click **Continue**.
4. **Enter Contact Details:** Choose **Personal** (for learning or individual projects), fill in your name, phone number, and address, and accept the customer agreement.
5. **Add Billing Info:** Enter your credit card, debit card, or UPI details *(in India, a refundable ₹2 verification charge applies; PAN is optional)*.
6. **Confirm Your Identity:** Enter your phone number, complete the CAPTCHA, and enter the verification code sent via SMS or voice call.
7. **Choose a Support Plan:** Select **Basic support - Free** and click **Complete sign up**.

---

## 4. IAM User Setup (`tf-user`)

### Step 1: Open IAM and Start User Creation
1. Log in to the **AWS Management Console** using your **Root user** email and password.
2. In the top search bar, type **IAM** and select **IAM** from the services list.
3. In the left navigation menu, click **Users**, then click **Create user**.

### Step 2: Set User Details & Password
1. Under **User name**, type `tf-user`.
2. Check the box for **Provide user access to the AWS Management Console - *optional***.
3. Select **I want to create an IAM user**.
4. Under **Console password**, select **Custom password** and type a strong password *(uncheck "Users must create a new password at next sign-in" if you do not want to reset it immediately)*.
5. Click **Next**.

### Step 3: Create the `Admin` Group & Set Permissions
1. On the **Set permissions** page, keep **Add user to group** selected and click **Create group** (opens a pop-up window).
2. Under **User group name**, type `Admin`.
3. In the **Permissions policies** search bar, search for and check **AdministratorAccess**.
4. Click **Create user group**.
5. Back on the user setup screen, ensure the **Admin** group checkbox is selected, then click **Next**.

### Step 4: Create User & Save Credentials
1. Review your settings on the **Review and create** page and click **Create user**.
2. Click **Download .csv file** to save your console sign-in URL, username, and password, and store it securely.
3. Click **Return to users list**.

### Step 5: Log In as `tf-user`
1. Click your account name in the top-right corner of the AWS Console and click **Sign out**.
2. Open the **Console sign-in URL** from your downloaded `.csv` file (or go to the **AWS Sign-In Page**, select **IAM user**, and enter your 12-digit **Account ID**).
3. Enter `tf-user` and your custom password, then click **Sign in**.

---

## 5. AWS CLI v2 Setup on Windows

The official PowerShell installer script (`install.ps1`) downloads the Windows MSI, verifies its DigiCert/AWS Authenticode signature, and silently installs AWS CLI v2.

### Fresh Installation (User-Local — No Admin Required)
1. Open **PowerShell** on Windows 11.
2. Run the following command to install under `%LOCALAPPDATA%\Programs\Amazon\AWSCLIV2\`:
   ```powershell
   irm https://awscli.amazonaws.com/v2/install.ps1 | iex
   ```
3. Wait until you see the green message: `AWS CLI <version> installed to ...`
4. Close PowerShell, open a **new** PowerShell or Command Prompt window, and verify:
   ```powershell
   aws --version
   ```

*(Optional)* **System-Wide Installation (Requires Admin):**  
To install to `C:\Program Files\Amazon\AWSCLIV2\` instead, open an elevated PowerShell and run:
```powershell
& ([scriptblock]::Create((irm https://awscli.amazonaws.com/v2/install.ps1))) -System
```

### Updating an Existing AWS CLI Installation
If you already have AWS CLI v2 installed via the script, update it to the latest release with:
```powershell
aws update
```
