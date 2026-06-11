# AWS S3 Bucket Module

A simple Terraform module for creating an S3 bucket.

## Usage

\`\`\`hcl
module "terraform-aws-s3-bucket-hdrai" {
  source  = "app.terraform.io/policy-as-code-training-hdr/terraform-aws-s3-bucket-hdrai/aws"
  version = "1.0.1"
  bucket_name = "lab4-3-bucket-hdrai"
}
\`\`\`

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| bucket_name | Name of the S3 bucket | string | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| bucket_id | The name of the bucket |
| bucket_arn | The ARN of the bucket |