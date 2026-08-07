# mitto-terraform

Terraform Modules — reusable modules used by the orchestrator to provision user infrastructure.

## Modules
| Module | Description |
|--------|-------------|
| ecs-service | ECS Fargate service + task definition + ALB rule |
| static-site | S3 bucket + CloudFront distribution + ACM |
| rds-aurora | Aurora Serverless v2 cluster (PostgreSQL / MySQL) |
| elasticache | Redis Serverless |
| ecr-repo | ECR repository + lifecycle policy |
| domain | Route 53 record + ACM certificate |
| secrets | Secrets Manager secret + IAM policy |

## Usage
These modules are consumed internally by mitto-orchestrator via Terraform Cloud workspaces.
Users on Pro plan can export their own Terraform project (escape hatch feature).

## Requirements
- Terraform >= 1.6
- AWS Provider >= 5.0
