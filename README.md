# Terraform with AWS - Complete Course 🚀

Welcome to the comprehensive **Terraform with AWS** course! This repository contains all code samples and documentation corresponding to each session.

## 🎯 Course Overview

This course consists of sessions covering basic to advanced Terraform concepts with AWS cloud, including hands-on projects and real-world scenarios.

> **Note:** If you found the content helpful, consider giving the repository a star ⭐

---

## 📋 Prerequisites

- AWS free account or subscription
- AWS Fundamentals
- OSI model and protocols (`SSH`, `HTTP`, `HTTPS`, `TCP`, `UDP`, `SMTP`, etc.)
- Visual Studio Code or preferred IDE installed
- Git installed and working knowledge of Git and GitHub
- Linux, macOS, or WSL (Windows Subsystem for Linux)
- Linux and Shell scripting basics
- Basic understanding of YAML and JSON
- Deployment Strategies
- Networking Fundamentals & IP Addressing

---

## 📚 Course Curriculum

### Module 1: Core Concepts

<details>
<summary><strong>▶ Day 1: Introduction to Terraform</strong></summary>

- Understanding Infrastructure as Code (IaC)
- Why we need IaC
- What is Terraform and its benefits
- Challenges with the traditional approach
- Terraform Workflow
- Installing Terraform
- [Code Sample](./day-01)
</details>

<details>
<summary><strong>▶ Day 2: Terraform Provider</strong></summary>

- Terraform Providers
- Provider version vs. Terraform core version
- Why version matters
- Version constraints
- Operators for versions
- [Code Sample](./day-02)
</details>

<details>
<summary><strong>▶ Day 3: VPC and S3 Bucket</strong></summary>

- Authentication and Authorization to AWS resources
- Creating VPC
- S3 bucket management
- Understanding dependencies
- [Code Sample](./day-03)
</details>

<details>
<summary><strong>▶ Day 4: State File Management – Remote Backend</strong></summary>

- How Terraform updates infrastructure
- Terraform state file
- State file best practices
- Remote backend setup
- State management
- [Code Sample](./day-04)
</details>

<details>
<summary><strong>▶ Day 5: Variables</strong></summary>

- Input variables
- Output variables
- Locals
- Variable precedence
- Variable files (`tfvars`)
- [Code Sample](./day-05)
</details>

<details>
<summary><strong>▶ Day 6: File Structure</strong></summary>

- Terraform file organization
- Sequence of file loading
- Best practices for structure
- [Code Sample](./day-06)
</details>

<details>
<summary><strong>▶ Session 7: Type Constraints in Terraform</strong></summary>

- Primitive types: `string`, `number`, `bool`
- Complex types: `map`, `set`, `list`, `tuple`, `object`
- [Code Sample](./session-07)
</details>

<details>
<summary><strong>▶ Session 8: Meta-Arguments</strong></summary>

- Understanding `count`
- `for_each` loop
- `for` expressions
- Practical examples
- [Code Sample](./session-08)
</details>

<details>
<summary><strong>▶ Session 9: The Lifecycle Meta-Arguments</strong></summary>

- `create_before_destroy`
- `prevent_destroy`
- `ignore_changes`
- `replace_triggered_by`
- Custom conditions (`precondition` / `postcondition`)
- [Code Sample](./session-09)
</details>

<details>
<summary><strong>▶ Session 10: Dynamic Blocks and Expressions</strong></summary>

- Dynamic blocks
- Conditional expressions
- Splat expressions
- Practical examples
- [Code Sample](./session-10)
</details>

<details>
<summary><strong>▶ Session 11: Functions in Terraform</strong></summary>

- Built-in functions
- Practical examples
- Tasks for practice
- [Code Sample](./session-11)
</details>

<details>
<summary><strong>▶ Session 12: Functions in Terraform (Continued)</strong></summary>

- Built-in functions
- Practical examples
- Tasks for practice
- [Code Sample](./session-12)
</details>

<details>
<summary><strong>▶ Session 13: Data Sources</strong></summary>

- Using data sources
- Practical examples
- [Code Sample](./session-13)
</details>

---

### Module 2: AWS Resources Using Terraform

<details>
<summary><strong>▶ Session 14: Static Website Hosting (Mini Project 1)</strong></summary>

- S3 static website hosting
- CloudFront distribution
- [Code Sample](./session-14)
</details>

<details>
<summary><strong>▶ Session 15: VPC and Peering (Mini Project 2)</strong></summary>

- Virtual Private Cloud creation
- VPC peering setup
- [Code Sample](./session-15)
</details>

<details>
<summary><strong>▶ Session 16: IAM Authentication (Mini Project 3)</strong></summary>

- Authentication methods
- IAM roles and policies
- Service accounts
- [Code Sample](./session-16)
</details>

<details>
<summary><strong>▶ Session 17: AWS Web Apps (Mini Project 4)</strong></summary>

- Elastic Beanstalk creation
- Configuration
- Deployment
- [Code Sample](./session-17)
</details>

<details>
<summary><strong>▶ Session 18: AWS Lambda (Mini Project 5)</strong></summary>

- Lambda function setup
- Configuration
- [Code Sample](./session-18)
</details>

<details>
<summary><strong>▶ Session 19: Terraform Provisioners (Mini Project 6)</strong></summary>

- What are provisioners and their use cases
- `local-exec` vs. `remote-exec` vs. `file` provisioners
- Demo of all three provisioners
- [Code Sample](./session-19)
</details>

<details>
<summary><strong>▶ Session 20: EKS Cluster (Real-Time Project 1)</strong></summary>

- Kubernetes cluster setup
- EKS cluster with managed node groups
- Custom module usage
- Custom module creation for EKS, Secrets Manager, IAM, etc.
- Networking and security configuration
- [Code Sample](./session-20)
</details>

<details>
<summary><strong>▶ Session 21: AWS Policy and Governance (Mini Project 7)</strong></summary>

- Policy creation
- Governance setup
- [Code Sample](./session-21)
</details>

<details>
<summary><strong>▶ Session 22: RDS Database (Mini Project 8)</strong></summary>

- Database creation
- Configuration
- [Code Sample](./session-22)
</details>

<details>
<summary><strong>▶ Session 23: AWS Monitoring (Mini Project 9)</strong></summary>

- CloudWatch metrics alerts
- SNS topics
- CloudWatch logs & log alerts
- [Code Sample](./session-23)
</details>

<details>
<summary><strong>▶ Session 24: Highly Available / Scalable Infrastructure Deployment (Mini Project 10)</strong></summary>

- Creating EC2 Instances
- Auto Scaling Groups & Auto Scaling rules
- Security Groups
- Application Load Balancer, NAT Gateway, Elastic IP
- [Code Sample](./session-24)
</details>

---

### Module 3: Advanced Concepts

<details>
<summary><strong>▶ Session 25: Terraform Import (Real-Time Project 2)</strong></summary>

- Different ways of importing AWS resources to Terraform
- Importing live infrastructure using `terraform import`
- Importing live infrastructure using AWS Config
- Terraformer
- [Code Sample](./session-25)
</details>

<details>
<summary><strong>▶ Session 26: Terraform Cloud and Workspaces</strong></summary>

- Terraform Cloud setup
- Workspace management
- [Code Sample](./session-26)
</details>

<details>
<summary><strong>▶ Session 27: AWS DevOps with Terraform (Real-Time Project 3)</strong></summary>

- CI/CD pipeline setup
- Automation
- [Code Sample](./session-27)
</details>

<details>
<summary><strong>▶ Session 28: 3-Tier Architecture (Real-Time Project 5)</strong></summary>

- Complete architecture setup
- Web tier, Application tier, Database tier
- Load balancing and auto-scaling
- Best practices
- [Code Sample](./session-28)
</details>

<details>
<summary><strong>▶ Session 29: GitOps with Terraform (Real-Time Project 4)</strong></summary>

- GitOps workflow implementation
- ArgoCD setup with Terraform
- Git-based infrastructure management
- Automated deployments
- [Code Sample](./session-29)
</details>

<details>
<summary><strong>▶ Bonus Session: Terraform Drift Detection Using Terraform Cloud</strong></summary>

- Drift detection setup
- Monitoring infrastructure changes
- [Code Sample](./drift-detection)
</details>

---

## 🎓 Learning Path

1. Follow the sessions in sequence.
2. Complete hands-on exercises in `task.md`.
3. Implement the mini and real-time projects.
4. Practice with the provided code samples.

---

## 📝 License

MIT License — see the [LICENSE](./LICENSE) file for details.

---

## 🔗 Resources

- [Terraform Documentation](https://hashicorp.com)
- [AWS Documentation](https://amazon.com)
- [Course Support Forum](#)
