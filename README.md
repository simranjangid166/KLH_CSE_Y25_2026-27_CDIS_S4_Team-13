# Cloud-Based Document Verification and Approval Workflow System

A web-based document workflow application where users submit documents, authorized reviewers verify them, and administrators track approval or rejection status. It is designed for deployment on AWS using Docker on EC2 with Auto Scaling and load balancing.

> College project, AWS Cloud Computing.
> Academic Project Details

Project Title: Cloud-Based Document Verification and Approval Workflow System

Project Domain: Cloud Computing

Guided By: Dr. V. Sireesha

## Team

| Name | Student ID |
|------|------------|
| J. Chandra Hasini | 2520030086 |
| S. Vaibhava Sree | 2520030398 |
| Simran Jangid | 2520030166 |

## Overview

Traditional document verification relies on paperwork, emails and manual follow-ups, which causes delays, lost documents and no clear view of status. This project moves the whole process online:

- Users upload documents securely.
- Authorized reviewers examine them and approve or reject them with remarks.
- Administrators monitor document status and manage users.
- AWS services provide secure storage, scalability, availability and monitoring.

**Main goal:** a secure, scalable and efficient platform for managing document verification and approval.

## Problem Statement

Problems with manual and traditional systems:

1. Manual document verification consumes time.
2. Tracking approval status is difficult.
3. Documents may get lost or misplaced.
4. Managing multiple users and reviewers is challenging.
5. Security and unauthorized access are major concerns.
6. Traditional systems may struggle with increasing users.

**Proposed solution:** a cloud-based application that lets users submit documents, authorized reviewers verify them, and administrators track approval or rejection status. It uses Docker-based EC2 deployment, Auto Scaling, load balancing, secure VPC networking, cloud object storage, a database, and CloudWatch monitoring.

## Features

| Feature | Description |
|---------|-------------|
| User registration and login | Users can securely register and log in. |
| Document upload | Users upload documents for verification. |
| Document verification | Reviewers view and examine submitted documents. |
| Approval / rejection | Reviewers approve or reject documents. |
| Status tracking | Users can see whether a document is pending, approved or rejected. |
| Admin dashboard | Administrators manage users and monitor activity. |
| Role-based access control | Different permissions for users, reviewers and administrators. |
| Notifications | Users receive updates about document status. |
| Monitoring | Administrators can monitor application performance and errors. |

## User Roles

| Role | Responsibilities |
|------|------------------|
| **User** | Registers, logs in, uploads documents, tracks status. |
| **Reviewer** | Views submitted documents, approves or rejects them with remarks. |
| **Administrator** | Manages users, monitors document status and system activity. |

## Document Approval Workflow

```mermaid
flowchart TD
    A[User logs in] --> B[Secure authentication]
    B --> C[Upload document]
    C --> D[(Document stored in Amazon S3<br/>Metadata saved in Amazon RDS)]
    D --> E[Reviewer verification]
    E --> F{Document valid?}
    F -- Yes --> G[Approved]
    F -- No --> H[Rejected]
    G --> I[User notified]
    H --> I
    I --> J[Admin dashboard: track status]
```

## AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon EC2** | Hosts the application and provides computing resources. |
| **Docker** | Packages the application into containers that run on EC2. |
| **Amazon S3** | Stores uploaded documents in cloud object storage. |
| **Amazon RDS** | Stores user details, document metadata, approval records and workflow information. |
| **Elastic Load Balancing** | Distributes incoming requests across multiple EC2 instances. |
| **EC2 Auto Scaling** | Increases or decreases EC2 instances based on demand. |
| **Amazon VPC** | Provides a secure network with public and private subnets, route tables and security groups. |
| **AWS IAM** | Controls access to AWS resources using permissions and roles. |
| **Amazon CloudWatch** | Provides centralized logs, monitoring dashboards, metrics and alarms. |


