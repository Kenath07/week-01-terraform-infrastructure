# Week 01 - Secure S3 Infrastructure with Terraform

[![Terraform](https://img.shields.io/badge/Terraform-1.5%2B-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![AWS Provider](https://img.shields.io/badge/AWS%20Provider-v5.0%2B-FF9900?logo=amazonaws&logoColor=white)](https://registry.terraform.io/providers/hashicorp/aws/latest)
[![Environment](https://img.shields.io/badge/Environment-Floci%20Local%20Emulator-007ACC?logo=docker&logoColor=white)](http://localhost:4566)
[![Region](https://img.shields.io/badge/Region-ap--south--1-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Security](https://img.shields.io/badge/Security-AES256%20%7C%20Versioning%20%7C%20Private-success)](https://aws.amazon.com/s3/)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)](#)

---

## 📌 Project Overview

This project is part of the **DevOps Portfolio (Week 01)**. It demonstrates **Infrastructure as Code (IaC)** principles using **Terraform** to provision a security-hardened, S3-compatible cloud storage bucket.

The bucket is engineered following AWS security benchmarks—specifically designed for sensitive workloads such as **Terraform Remote State storage**. Infrastructure is provisioned and validated locally using **Floci** (a local AWS cloud emulator) running on `http://localhost:4566`, enabling zero-cloud-cost development, reproducible test cycles, and rapid validation.

> [!NOTE]
> This project was developed and tested against a local AWS emulator (Floci). No live AWS cloud charges or accounts were incurred.

---

## 🎯 Key Objectives

- **Infrastructure as Code**: Manage storage resources declaratively using Terraform and HashiCorp AWS Provider `~> 5.0`.
- **Object Versioning**: Enable S3 Bucket Versioning to guard against accidental deletions and state overwrites.
- **Server-Side Encryption**: Enforce default at-rest encryption via `AES256` (SSE-S3).
- **Public Access Prevention**: Fully enforce all four S3 Public Access Block settings to prevent data leakage.
- **Parametrization & Modularity**: Use input variables (`variables.tf`) for reusable bucket naming.
- **Automated Validation**: Format and validate Terraform configuration using `terraform fmt` and `terraform validate`.
- **CLI Security Auditing**: Verify deployed cloud security configurations using `aws-cli` and export verifiable JSON evidence.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    subgraph Local_Workstation["Local Workstation"]
        TF["Terraform CLI<br/>(v1.5+)"]
        HCL["IaC Code<br/>(main.tf, variables.tf)"]
        AWS_CLI["AWS CLI<br/>(Auditing & Verification)"]
    end

    subgraph Emulation_Layer["Floci Local AWS Emulator (:4566)"]
        S3_API["S3 API Endpoint<br/>(ap-south-1)"]
        
        subgraph Bucket["S3 Bucket: kenath-terraform-state"]
            direction TB
            VER["Versioning<br/>✅ Status: Enabled"]
            ENC["Encryption<br/>🔒 AES256 (SSE-S3)"]
            PAB["Public Access Block<br/>🛡️ 4/4 Rules Enforced"]
        end
    end

    HCL --> TF
    TF -->|Provisions via S3 API| S3_API
    S3_API --> Bucket
    AWS_CLI -->|Audits Configurations| S3_API

    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef security fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;
    class VER,ENC,PAB security;
```

For more details on the architectural design decisions, refer to [architecture.md](file:///c:/Users/DELL/DevOps-Portfolio/week-01-terraform/architecture.md).

---

## 🛠️ Technologies Used

| Category | Technology | Version / Specification | Purpose |
|---|---|---|---|
| **IaC Tool** | [Terraform](https://www.terraform.io/) | `~> 1.5+` | Declarative cloud resource provisioning |
| **Provider** | [HashiCorp AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest) | `~> 5.0` (v5.100.0) | S3 resource definitions and lifecycle |
| **Local Cloud Emulator** | [Floci](https://github.com/) | Local Endpoint (`:4566`) | Local AWS S3 API service emulation |
| **CLI & Verification** | [AWS CLI](https://aws.amazon.com/cli/) | v2 | S3 security configuration inspection and audit |
| **VCS** | Git & GitHub | `main` | Source code management & configuration tracking |

---

## 📦 Infrastructure Components & Specifications

| Resource Name in Code | AWS Resource Type | Property | Configured Value | Security Benefit |
|---|---|---|---|---|
| `aws_s3_bucket.terraform_state` | `AWS::S3::Bucket` | `bucket` | `kenath-terraform-state` | Standardized, parameterized naming |
| `aws_s3_bucket_versioning.terraform_state` | `AWS::S3::BucketVersioning` | `status` | `Enabled` | Preserves object history; prevents accidental deletion |
| `aws_s3_bucket_server_side_encryption_configuration.terraform_state` | `AWS::S3::BucketServerSideEncryptionConfiguration` | `sse_algorithm` | `AES256` | Enforces default encryption-at-rest |
| `aws_s3_bucket_public_access_block.terraform_state` | `AWS::S3::BucketPublicAccessBlock` | `block_public_acls` | `true` | Rejects newly uploaded objects with public ACLs |
| | | `ignore_public_acls` | `true` | Disregards all existing public ACLs on bucket/objects |
| | | `block_public_policy` | `true` | Prevents adding any public bucket policy |
| | | `restrict_public_buckets` | `true` | Restricts access exclusively to authorized identities |

---

## 📂 Repository Structure

```text
week-01-terraform/
├── bootstrap/
│   ├── .terraform.lock.hcl     # Pinned provider dependency versions
│   ├── main.tf                 # Primary S3 infrastructure definition
│   └── variables.tf            # Input variable declarations
├── evidence/
│   ├── encryption.json         # CLI output verifying AES256 encryption
│   ├── public-access-block.json# CLI output verifying S3 Public Access Block
│   └── versioning.json         # CLI output verifying enabled versioning
├── .gitignore                  # Ignores .tfstate, lockfiles, and temp directories
├── architecture.md             # Visual architecture workflow & details
└── README.md                   # Project documentation
```

---

## 🚀 Step-by-Step Execution Guide

### 1. Prerequisites

Ensure you have the following tools installed on your system:
- **Terraform** (`>= 1.5.0`)
- **AWS CLI** (configured with dummy keys for local emulation)
- **Floci / Local AWS Emulator** running on `http://localhost:4566`

### 2. Environment Configuration

Point your AWS CLI and session to the local emulator endpoint:

**PowerShell (Windows):**
```powershell
$env:AWS_ACCESS_KEY_ID = "test"
$env:AWS_SECRET_ACCESS_KEY = "test"
$env:AWS_DEFAULT_REGION = "ap-south-1"
$env:AWS_ENDPOINT_URL = "http://localhost:4566"
```

**Bash (Linux/macOS):**
```bash
export AWS_ACCESS_KEY_ID="test"
export AWS_SECRET_ACCESS_KEY="test"
export AWS_DEFAULT_REGION="ap-south-1"
export AWS_ENDPOINT_URL="http://localhost:4566"
```

### 3. Terraform Lifecycle Workflow

Navigate to the `bootstrap` directory:

```powershell
cd .\bootstrap
```

#### Step 3.1: Initialize Terraform
Initializes the working directory and downloads HashiCorp AWS provider v5.x:
```powershell
terraform init
```

#### Step 3.2: Format & Validate
Ensure idiomatic HCL code style and validate syntax integrity:
```powershell
terraform fmt
terraform validate
```
*Output: `Success! The configuration is valid.`*

#### Step 3.3: Execution Plan
Generate an execution plan to preview resource creations:
```powershell
terraform plan
```

#### Step 3.4: Apply Changes
Apply the configuration to provision the S3 bucket on Floci:
```powershell
terraform apply -auto-approve
```

---

## 🔍 Security Audit & Verification

Verification was executed via AWS CLI against the local emulator endpoint to audit the actual bucket state.

### 1. Bucket Versioning Verification

**Command:**
```powershell
aws s3api get-bucket-versioning --bucket kenath-terraform-state --endpoint-url http://localhost:4566
```

**Evidence:** [[versioning.json](file:///c:/Users/DELL/DevOps-Portfolio/week-01-terraform/evidence/versioning.json)]
```json
{
    "Status": "Enabled"
}
```

---

### 2. Server-Side Encryption Verification

**Command:**
```powershell
aws s3api get-bucket-encryption --bucket kenath-terraform-state --endpoint-url http://localhost:4566
```

**Evidence:** [[encryption.json](file:///c:/Users/DELL/DevOps-Portfolio/week-01-terraform/evidence/encryption.json)]
```json
{
    "ServerSideEncryptionConfiguration": {
        "Rules": [
            {
                "ApplyServerSideEncryptionByDefault": {
                    "SSEAlgorithm": "AES256"
                },
                "BucketKeyEnabled": false
            }
        ]
    }
}
```

---

### 3. S3 Public Access Block Verification

**Command:**
```powershell
aws s3api get-public-access-block --bucket kenath-terraform-state --endpoint-url http://localhost:4566
```

**Evidence:** [[public-access-block.json](file:///c:/Users/DELL/DevOps-Portfolio/week-01-terraform/evidence/public-access-block.json)]
```json
{
    "PublicAccessBlockConfiguration": {
        "BlockPublicAcls": true,
        "IgnorePublicAcls": true,
        "BlockPublicPolicy": true,
        "RestrictPublicBuckets": true
    }
}
```

---

## 🔐 Security Best Practices Implemented

1. **Defense in Depth**:
   - Every object uploaded is encrypted using standard AES-256 server-side encryption (`aws_s3_bucket_server_side_encryption_configuration`).
   - Versioning safeguards against accidental file deletions, corruption, and unwanted state updates.
2. **Zero Public Exposure**:
   - All four public access block flags are set to `true`, preventing data leaks via erroneous ACLs or misconfigured bucket policies.
3. **Repository Cleanliness**:
   - `.gitignore` strictly prevents local state files (`*.tfstate`), plan artifacts (`*.tfplan`), and `.terraform` runtime caches from leaking into source control.
4. **Isolated Provider Credentials**:
   - The provider configuration uses local mock credentials (`test`/`test`) and explicitly skips AWS account ID checks and metadata lookups, preventing unwanted outbound calls.

---

## 🔮 Production Roadmap & Next Steps

When transitioning this design into an AWS Production environment:
- [ ] **State Locking**: Integrate an **AWS DynamoDB table** (`hash_key = "LockID"`) to enforce distributed state locking.
- [ ] **AWS KMS Integration**: Upgrade encryption from standard `AES256` (SSE-S3) to customer-managed keys (SSE-KMS) with automated rotation.
- [ ] **Bucket Policies**: Implement strict IAM least-privilege policies restricting bucket access solely to designated CI/CD pipelines (e.g., GitHub Actions OIDC role).
- [ ] **Lifecycle Policies**: Transition non-current object versions to S3 Glacier Flexible Retrieval / Deep Archive after 90 days.

---

## 👤 Author

**Kenath**  
- **GitHub:** [@Kenath07](https://github.com/Kenath07)  
- **Project:** DevOps Portfolio — Week 01 (Terraform IaC)
