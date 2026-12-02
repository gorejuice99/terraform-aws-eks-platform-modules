# Terraform AWS EKS Platform Modules

Reusable Terraform modules for provisioning a standardized Amazon EKS platform on AWS.

The project separates the shared infrastructure implementation from client-specific configuration. Each client environment consumes the same versioned Terraform modules while supplying its own networking, environment, Kubernetes, and compute configuration.

## Architecture

```text
Client Infrastructure Repository
│
├── variables / configuration
│
▼
Shared Terraform Modules
│
├── network
│   ├── VPC
│   ├── Public Subnets
│   ├── Private Subnets
│   ├── Internet Gateway
│   ├── Route Tables
│   └── Optional NAT Gateway
│
└── eks
    ├── Amazon EKS
    ├── Managed Node Group
    ├── IAM
    ├── Security Groups
    └── EKS Add-ons
        ├── Amazon VPC CNI
        ├── kube-proxy
        └── CoreDNS
```

## Repository Structure

```text
terraform-aws-eks-platform-modules/
├── modules/
│   ├── network/
│   │   ├── locals.tf
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   │
│   └── eks/
│       ├── locals.tf
│       ├── main.tf
│       ├── outputs.tf
│       └── variables.tf
│
├── .gitignore
└── README.md
```

## Network Module

The `network` module provisions the AWS networking foundation required by the platform.

### Resources

- VPC
- Two public subnets
- Two private subnets
- Internet Gateway
- Public route table
- Private route table
- Optional NAT Gateway