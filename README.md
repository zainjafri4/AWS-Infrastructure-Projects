# AWS Architecture Labs

<div align="center">

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![VPC](https://img.shields.io/badge/VPC-Networking-orange?style=for-the-badge&logo=amazon-aws)
![Lambda](https://img.shields.io/badge/Lambda-Serverless-orange?style=for-the-badge&logo=aws-lambda&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?style=for-the-badge&logo=terraform)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

**Hands-on AWS architecture projects built from scratch — no wizards, no shortcuts.**

Each project covers a real-world cloud pattern with step-by-step documentation, architecture diagrams, and verified screenshots.

</div>

---

## Projects

| # | Project | AWS Services | Pattern |
|---|---------|-------------|---------|
| 01 | [VPC — Public/Private Subnets, NAT Gateway, Bastion Host](#01--vpc--publicprivate-subnets-nat-gateway--bastion-host) | VPC · EC2 · NAT GW · IGW · SG | Network isolation + secure admin access |
| 02 | [Application Load Balancer + EC2 Target Groups](#02--application-load-balancer--ec2-target-groups) | ALB · EC2 · Target Groups · SG | High availability + traffic distribution |
| 03 | [Serverless REST API — API Gateway, Lambda, DynamoDB](#03--serverless-rest-api--api-gateway-lambda-dynamodb) | API GW · Lambda · DynamoDB · IAM | Serverless API with persistent storage |

---

## 01 · VPC — Public/Private Subnets, NAT Gateway & Bastion Host

> **Pattern:** Secure network isolation — the foundation of any production AWS environment.

![VPC Architecture](screenshots/vpc-architecture-diagram.png)

### What was built

A custom VPC with two-tier subnet isolation:

- **Public subnet** hosts a bastion host (jump server) and the NAT Gateway
- **Private subnet** hosts a backend EC2 instance with no public IP
- **Bastion** is the only SSH entry point — its security group only allows SSH from a specific admin IP
- **Private EC2** can only be reached via SSH from the bastion's security group (SG referencing, not CIDR)
- **NAT Gateway** gives the private subnet outbound internet access (for `apt update`, `curl`) with zero inbound exposure

### Architecture at a glance

```
Internet
   │
   ▼
Internet Gateway (igw-lab)
   │
   ▼  ┌─────────────────────────────────────────────────────┐
      │  VPC: 10.0.0.0/16                                   │
      │                                                     │
      │  ┌──────────────────────┐  ┌──────────────────────┐ │
      │  │  Public Subnet       │  │  Private Subnet      │ │
      │  │  10.0.1.0/24         │  │  10.0.2.0/24         │ │
      │  │                      │  │                      │ │
      │  │  [bastion-host]  ─── SSH ──► [private-ec2]     │ │
      │  │  [NAT Gateway]   ◄──────────── outbound only   │ │
      │  └──────────────────────┘  └──────────────────────┘ │
      └─────────────────────────────────────────────────────┘
```

### Services used

`VPC` `EC2 (Ubuntu)` `Internet Gateway` `NAT Gateway` `Elastic IP` `Route Tables` `Security Groups` `SSH Agent Forwarding`

### Key concepts demonstrated

- Security group referencing (no hardcoded CIDRs for internal access)
- SSH agent forwarding to avoid copying private keys to the bastion
- Proven NAT connectivity with `curl -I https://www.google.com` from the private EC2

📄 [Full step-by-step guide](VPC%20with%20Public%20+%20Private%20Subnet%2C%20NAT%20Gateway%2C%20and%20Bastion%20Host.md)

---

## 02 · Application Load Balancer + EC2 Target Groups

> **Pattern:** High availability — traffic is distributed across EC2 instances in separate Availability Zones, with EC2 unreachable directly from the internet.

### What was built

A multi-AZ web tier behind an internet-facing ALB:

- **2 public subnets** in separate AZs (`eu-west-2a`, `eu-west-2b`)
- **ALB** spans both subnets, accepting HTTP from the internet on port 80
- **2 EC2 instances** (`web-a`, `web-b`) — each serving a distinct page, provisioned with Nginx via user-data
- **Security group chaining** — the `web` SG only accepts HTTP from the `alb` SG (not `0.0.0.0/0`), so EC2 is unreachable directly
- **Target group** with health checks on `/` confirming both instances are healthy before serving traffic

### Architecture at a glance

```
Internet
   │
   ▼
ALB (alb-lab) — SG: alb (HTTP :80 from 0.0.0.0/0)
   │                │
   ▼                ▼
[web-a]          [web-b]
eu-west-2a       eu-west-2b
public-subnet-a  public-subnet-b
SG: web          SG: web
(HTTP from alb SG only — no public IP)
```

### Services used

`Application Load Balancer` `EC2 (Ubuntu + Nginx)` `Target Groups` `Health Checks` `Security Groups` `Internet Gateway` `Route Tables`

### Key concepts demonstrated

- ALB routing to a target group — not directly to instances
- Security group chaining to prevent direct EC2 access (defence in depth)
- EC2 user-data for zero-touch web server provisioning
- Multi-AZ placement for fault tolerance

📄 [Full step-by-step guide](ALB%20+%20EC2%20target%20groups.md)

---

## 03 · Serverless REST API — API Gateway, Lambda, DynamoDB

> **Pattern:** Serverless backend — no servers to manage, scales to zero, pay-per-request pricing.

### What was built

A fully functional `POST /submit` REST API backed by serverless compute and a NoSQL database:

- **DynamoDB** table (`submissions`) with `submissionID` as the partition key, on-demand capacity
- **IAM role** with least-privilege inline policy — only `dynamodb:PutItem` on the specific table ARN
- **Lambda function** (`submitHandler`, Node.js) that validates required fields, generates a UUID, writes to DynamoDB, and returns structured JSON responses
- **API Gateway (REST API)** with a `/submit` resource, Lambda proxy integration, CORS enabled
- Deployed to a `prod` stage and verified end-to-end with `curl`

### Architecture at a glance

```
Client (curl / browser)
   │
   ▼  HTTPS POST /submit
API Gateway (submissions-api — prod stage)
   │  Lambda Proxy Integration
   ▼
Lambda: submitHandler (Node.js)
   │  validates fields → generates UUID → writes item
   ▼
DynamoDB: submissions table
   └── submissionID (PK) | name | email | message | createdAt
```

### Lambda handler (Node.js — AWS SDK v3)

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";
import crypto from "crypto";

const ddb = new DynamoDBClient({});
const docClient = DynamoDBDocumentClient.from(ddb);

export const handler = async (event) => {
  const body = JSON.parse(event.body);
  const { name, email, message } = body;

  if (!name || !email || !message) {
    return { statusCode: 400, body: JSON.stringify({ error: "name, email, and message are required" }) };
  }

  await docClient.send(new PutCommand({
    TableName: process.env.TABLE_NAME,
    Item: { submissionID: crypto.randomUUID(), createdAt: new Date().toISOString(), name, email, message },
  }));

  return { statusCode: 200, body: JSON.stringify({ ok: true }) };
};
```

### Services used

`API Gateway (REST)` `Lambda (Node.js)` `DynamoDB (On-demand)` `IAM Roles & Inline Policies` `CORS`

### Key concepts demonstrated

- Least-privilege IAM — inline policy scoped to a single table ARN and single action
- Lambda proxy integration — full HTTP request/response control in the function
- Environment variables for config (`TABLE_NAME`) — no hardcoded resource names
- CORS configured at both the API Gateway and Lambda response levels
- End-to-end verified: curl → API GW → Lambda → DynamoDB item confirmed

📄 [Full step-by-step guide](REST%20API%20with%20API%20Gateway%2C%20Lambda%2C%20and%20DynamoDB.md)

---

## Skills Demonstrated

| Domain | Skills |
|--------|--------|
| **Networking** | Custom VPC design, subnet segmentation, route tables, IGW, NAT Gateway |
| **Security** | Security group chaining, least-privilege IAM, bastion host pattern, private subnet isolation |
| **Compute** | EC2 launch config, user-data provisioning, instance placement across AZs |
| **Load Balancing** | ALB, target groups, health checks, multi-AZ routing |
| **Serverless** | Lambda (Node.js), API Gateway REST API, Lambda proxy integration, CORS |
| **Database** | DynamoDB table design, partition keys, on-demand capacity, PutItem |
| **IAM** | Roles, trust policies, inline policies, resource-scoped permissions |

---

## Repository Structure

```
aws/projects/
├── README.md                                              ← you are here
├── CLEANUP.md                                             ← teardown guides + cost estimates
├── VPC with Public + Private Subnet, NAT Gateway...md    ← Project 01
├── ALB + EC2 target groups.md                            ← Project 02
├── REST API with API Gateway, Lambda, and DynamoDB.md    ← Project 03
└── screenshots/                                          ← step-by-step screenshots
```

> **Before you leave:** See [CLEANUP.md](CLEANUP.md) for teardown instructions and estimated AWS costs for each project.

---

<div align="center">

Built by [Zain Raza Jafri](https://linkedin.com/in/zainjafri4) · [GitHub](https://github.com/zainjafri4)

</div>
