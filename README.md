

# Week 01 - Secure S3 Infrastructure with Terraform



![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform)

![AWS](https://img.shields.io/badge/AWS-S3-FF9900?logo=amazonaws)

![Environment](https://img.shields.io/badge/Environment-Floci%20Local%20Emulator-blue)

![Status](https://img.shields.io/badge/Status-Completed-success)



## Project Overview



This project demonstrates Infrastructure as Code (IaC) using Terraform to provision a secure S3-compatible storage bucket.



The infrastructure is provisioned and tested locally using Floci, an AWS emulator.



The project focuses on reusable Terraform configuration, storage security, infrastructure validation, and CLI-based verification.



\*\*Note:\*\* This project was tested using a local AWS emulator. It is not a deployment to a real AWS account.



## Objectives



\- Provision an S3-compatible bucket using Terraform.

\- Enable bucket versioning.

\- Configure AES256 server-side encryption.

\- Block public access to the bucket.

\- Use Terraform variables for reusable configuration.

\- Validate infrastructure using Terraform CLI.

\- Verify security configurations using AWS CLI.



## Architecture



See \[architecture.md](./architecture.md) for the architecture diagram.



## Technologies Used



| Technology | Purpose |

|---|---|

| Terraform | Infrastructure as Code |

| AWS Provider | S3 resource provisioning |

| Floci | Local AWS emulation |

| AWS CLI | Infrastructure verification |

| Git \& GitHub | Version control |



## Infrastructure Components



| Resource | Configuration |

|---|---|

| S3 Bucket | `kenath-terraform-state` |

| Versioning | Enabled |

| Encryption | AES256 |

| Block Public ACLs | Enabled |

| Ignore Public ACLs | Enabled |

| Block Public Policies | Enabled |

| Restrict Public Buckets | Enabled |



## Project Structure



```text

week-01-terraform-infrastructure/

â”œâ”€â”€ bootstrap/

â”‚   â”œâ”€â”€ main.tf

â”‚   â”œâ”€â”€ variables.tf

â”‚   â””â”€â”€ .terraform.lock.hcl

â”œâ”€â”€ evidence/

â”‚   â”œâ”€â”€ versioning.json

â”‚   â”œâ”€â”€ encryption.json

â”‚   â””â”€â”€ public-access-block.json

â”œâ”€â”€ architecture.md

â”œâ”€â”€ .gitignore

â””â”€â”€ README.md

```



## Validation and Testing



Terraform configuration was formatted and validated.



```powershell

terraform fmt

terraform validate

terraform plan

```



Result:



\- Terraform formatting completed.

\- Configuration validation passed.

\- Terraform plan reported no infrastructure changes.



### Security Verification



The following AWS CLI commands were used against the local Floci endpoint:



```powershell

aws s3api get-bucket-versioning --bucket kenath-terraform-state



aws s3api get-bucket-encryption --bucket kenath-terraform-state



aws s3api get-public-access-block --bucket kenath-terraform-state

```



All three security configurations were successfully verified.



Raw JSON results are available in the `evidence/` directory.



## How to Run



### Prerequisites



\- Terraform

\- AWS CLI

\- Docker

\- Floci local emulator



### Steps



1\. Start the Floci local emulator.

2\. Configure the AWS CLI to use the local endpoint.

3\. Navigate to the Terraform configuration directory.



```powershell

$env:AWS\_ENDPOINT\_URL = "http://localhost:4566"

Set-Location .\\bootstrap

terraform init

terraform fmt

terraform validate

terraform plan

```



Review the plan before applying any changes.



## Security Considerations



\- S3 bucket versioning is enabled.

\- Server-side encryption uses AES256.

\- All four S3 public access block settings are enabled.

\- Terraform state files are excluded from Git using `.gitignore`.

\- Test credentials are used only for local emulator access.



## Limitations



\- Tested locally using Floci.

\- No real AWS infrastructure was provisioned.

\- Real AWS deployment, IAM policies, and production access controls are outside the scope of this project.



## Author



\*\*Kenath\*\*



GitHub: \[@Kenath07](https://github.com/Kenath07)




