# Self-Service DevOps Platform on AWS

This project implements a production-grade self-service DevOps platform using:

- AWS EKS
- Terraform
- GitHub Actions
- OPA / Conftest
- ArgoCD
- Helm
- FastAPI
- S3
- IAM IRSA
- Drift Detection
- Monitoring

## Architecture Flow

Developer Portal → GitHub PR → GitHub Actions → OPA Policy Check → Terraform Apply → ArgoCD → EKS

## Features

- Self-service namespace provisioning
- S3 bucket creation
- IAM role with IRSA
- RBAC and ResourceQuota
- GitOps delivery using ArgoCD
- Helm-based application deployment
- Policy-as-code validation
- Terraform drift detection
