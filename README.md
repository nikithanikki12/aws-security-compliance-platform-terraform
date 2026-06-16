# AWS Security Compliance Platform using Terraform

## Overview

This project automates AWS security monitoring infrastructure using Terraform.

## Services Used

- AWS CloudTrail
- Amazon S3
- Amazon Athena
- Amazon SNS
- IAM
- Terraform

## Architecture

CloudTrail → S3 → Athena → Security Analysis

## Features

- Centralized audit logging
- Encrypted S3 storage
- S3 versioning enabled
- Athena-based log analytics
- SNS email notifications
- Infrastructure as Code using Terraform

## Validation

- CloudTrail logs successfully stored in S3
- Athena database created
- Athena queries executed successfully
- End-to-end deployment validated
