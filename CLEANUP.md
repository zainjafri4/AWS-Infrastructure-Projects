# Cleanup & Cost Guide

**Read this before walking away from any project.**

AWS bills for resources even when idle. The NAT Gateway alone costs ~$32/month if you forget it. This guide gives you exact teardown steps for each project and the estimated cost if left running.

---

## Cost Summary

| Project | Most expensive resource | Est. monthly cost if left running |
|---------|------------------------|----------------------------------|
| 01 — VPC + Bastion | NAT Gateway + 2× EC2 | ~$40–50/month |
| 02 — ALB + EC2 | ALB + 2× EC2 | ~$30–40/month |
| 03 — Serverless API | Effectively free at low volume | < $1/month |

> Prices are approximate, based on eu-west-2 / eu-north-1 on-demand rates (2025). Always check the [AWS Pricing Calculator](https://calculator.aws) for current figures.

---

## Project 01 — VPC + Bastion Host + NAT Gateway

### Why it's expensive if forgotten

| Resource | Cost |
|----------|------|
| NAT Gateway | ~$0.045/hr (~$32/month) + $0.045/GB data processed |
| EC2 t3.micro (×2) | ~$0.0104/hr each (~$7.50/month each, outside free tier) |
| Elastic IP (unattached) | $0.005/hr if not associated with a running instance |

### Teardown order

> Delete in this order — AWS will block deletions if dependencies still exist.

- [ ] **Terminate EC2 instances** — EC2 → Instances → select `bastion-host` and `private-ec2` → Instance state → Terminate
- [ ] **Delete NAT Gateway** — VPC → NAT Gateways → select `nat-gateway-01` → Actions → Delete
  - Wait for status to show **Deleted** before proceeding
- [ ] **Release Elastic IP** — VPC → Elastic IPs → select the EIP → Actions → Release
  - Only possible after NAT Gateway is fully deleted
- [ ] **Delete subnets** — VPC → Subnets → delete `public-subnet-1a` and `private-subnet-1a`
- [ ] **Delete route tables** — VPC → Route Tables → delete `rt-public` and `rt-private`
  - You cannot delete the main route table directly; delete the custom ones first
- [ ] **Detach and delete Internet Gateway** — VPC → Internet Gateways → select `igw-lab` → Actions → Detach from VPC → then Delete
- [ ] **Delete Security Groups** — EC2 → Security Groups → delete `bastion` and `private-ec2`
  - Delete in the right order: `private-ec2` first (it references `bastion`), then `bastion`
- [ ] **Delete VPC** — VPC → Your VPCs → select `vpc-lab` → Actions → Delete
- [ ] **Delete key pair** (optional) — EC2 → Key Pairs → delete `vpc-lab`

---

## Project 02 — Application Load Balancer + EC2 Target Groups

### Why it costs money if forgotten

| Resource | Cost |
|----------|------|
| ALB | ~$0.008/hr (~$6/month) + $0.008/LCU-hr |
| EC2 t3.micro (×2) | ~$0.0104/hr each (~$7.50/month each, outside free tier) |

### Teardown order

- [ ] **Delete the Load Balancer** — EC2 → Load Balancers → select `alb-lab` → Actions → Delete load balancer
  - Wait for it to fully delete before touching target groups
- [ ] **Delete Target Group** — EC2 → Target Groups → select `tg-web` → Actions → Delete
- [ ] **Terminate EC2 instances** — EC2 → Instances → select `web-a` and `web-b` → Instance state → Terminate
- [ ] **Delete Security Groups** — EC2 → Security Groups → delete `web` first (references `alb`), then `alb`
- [ ] **Delete subnets** — VPC → Subnets → delete `public-subnet-a` and `public-subnet-b`
- [ ] **Delete route table** — VPC → Route Tables → delete `alb-lab-rt-public`
- [ ] **Detach and delete Internet Gateway** — VPC → Internet Gateways → select `alb-lab-igw` → Detach → Delete
- [ ] **Delete VPC** — VPC → Your VPCs → select `alb-lab-vpc` → Delete
- [ ] **Delete key pairs** (optional) — EC2 → Key Pairs → delete `web-a`

---

## Project 03 — Serverless REST API (API Gateway + Lambda + DynamoDB)

### Cost profile

This stack is nearly free at low/test volume:

| Resource | Free tier / cost |
|----------|-----------------|
| Lambda | 1M free requests/month + 400,000 GB-seconds compute |
| API Gateway | 1M REST API calls free for 12 months |
| DynamoDB | 25 GB storage + 25 WCU/RCU free permanently (on-demand: $1.25/million writes) |

At test scale you will pay **$0.00**. The only cleanup reason here is hygiene — leaving unused resources in your account adds noise.

### Teardown order

- [ ] **Delete API Gateway** — API Gateway → APIs → select `submissions-api` → Actions → Delete API
- [ ] **Delete Lambda function** — Lambda → Functions → select `submitHandler` → Actions → Delete function
- [ ] **Delete DynamoDB table** — DynamoDB → Tables → select `submissions` → Actions → Delete table
  - Type `confirm` when prompted — this is irreversible
- [ ] **Delete IAM role** — IAM → Roles → search for `lambda-dynamodb-submissions-role` → Delete
  - Inline policies are removed automatically with the role
- [ ] **Delete CloudWatch Log Groups** (optional) — CloudWatch → Log groups → delete `/aws/lambda/submitHandler`
  - Lambda auto-creates these; they're cheap but worth cleaning up

---

## General Tips

**Check for leftover resources after every session:**

```bash
# NAT Gateways are the most common forgotten resource
# Check in the AWS Console: VPC → NAT Gateways → filter by "available"

# Elastic IPs cost money when unattached
# Check: EC2 → Elastic IPs → look for any with no association
```

**Set a billing alert** (one-time setup, highly recommended):

1. AWS Console → Billing → Budgets → Create budget
2. Type: **Cost budget**
3. Amount: `$5` (or whatever your threshold is)
4. Alert at: 80% actual spend
5. Notification: your email

This catches forgotten resources before the bill arrives.

**AWS Cost Explorer** — free tool to see exactly what's accruing charges:
- Billing → Cost Explorer → View by Service → filter to last 7 days
