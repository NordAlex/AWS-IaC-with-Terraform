AWS Infrastructure as Code with Terraform

This repository contains 14 hands-on labs that provision and manage AWS infrastructure with Terraform.
- Built VPCs with public subnets, an internet gateway, route tables, and security groups. Launched EC2 instances with SSH access and set up S3 storage and IAM permissions.
- Used Terraform outputs, data sources, and S3-backed remote state to share values and look up existing AWS resources. Practiced migrating state, moving resource state between configurations, and importing an existing IAM policy.
- Deployed an Auto Scaling group behind an Application Load Balancer and configured weighted traffic routing for a blue-green deployment.
- Refactored the network, security, and application configurations into reusable Terraform modules.
Each numbered directory contains a lab. Some labs depend on AWS resources provisioned by the training environment.
