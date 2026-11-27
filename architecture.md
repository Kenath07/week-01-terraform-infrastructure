
# Week 01 - Terraform S3 Infrastructure Architecture

```mermaid
flowchart TD
    A["Terraform Configuration"]
    B["Terraform AWS Provider"]
    C["Floci Local AWS Emulator"]
    D["S3 Bucket: kenath-terraform-state"]

    E["Versioning: Enabled"]
    F["Encryption: AES256"]
    G["Public Access: Blocked"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
```

## Architecture Description

1. Terraform defines infrastructure using reusable configuration files.
2. The AWS provider communicates with the local Floci emulator.
3. Floci provisions an S3-compatible bucket.
4. The bucket has versioning, AES256 encryption, and public access protection enabled.

**Environment:** Local AWS emulation using Floci. This is not a real AWS deployment.
