# Week 09 — FinOps Cost Optimizer
AWS us-east-1 scenario: four always-on t3.xlarge instances, Multi-AZ PostgreSQL with 500 GB storage, 3 TB NAT processing, 2 TB internet egress, 5 TB S3 and 10 million monthly API requests. Decimal TB and 730 hours/month are assumed. The request volume is an editable scenario, not measured production traffic.

## Run
Open index.html or run `python3 -m http.server 8000` and visit http://localhost:8000. Run `node test.js` for model tests. No dependencies.

## Model and audit
Baseline $1,378.30; all optimizations $909.56; savings $468.74 (34.01%). Formula: quantity × rate; savings = baseline − optimized; percentage = savings / baseline × 100; unit cost = optimized / requests × 10,000 (N/A at zero). Compute commitment applies after right-sizing, not as an additive discount.

| Strategy | Trade-off / SLA | Standalone monthly savings |
|---|---|---:|
| Right-size EC2 | Load test CPU and memory headroom | $242.94 (17.63%) |
| Compute commitment | Assumed 25% discount; commitment risk | $121.47 (8.81%) |
| S3 gateway endpoint | Assumes 60% NAT bytes are eligible S3 traffic | $81.00 (5.88%) |
| S3 lifecycle | Assumes 60% eligible for Standard-IA; retrieval and minimum duration costs require review | $31.50 (2.29%) |
| Redis + smaller DB | Retain Multi-AZ DB; validate cache hit rate and failover | $52.56 (3.81%) |

Standalone savings are not additive because compute levers interact. No stateful Spot instances or removal of database redundancy.

## Pricing assumptions and verification sources
Rates are illustrative USD estimates, not live vendor quotes. Before submission verify region, instance type, deployment mode and discounts in [AWS Pricing Calculator](https://calculator.aws/). Official references: [EC2](https://aws.amazon.com/ec2/pricing/on-demand/), [RDS PostgreSQL](https://aws.amazon.com/rds/postgresql/pricing/), [VPC/NAT](https://aws.amazon.com/vpc/pricing/), [S3](https://aws.amazon.com/s3/pricing/), [ELB](https://aws.amazon.com/elasticloadbalancing/pricing/), [ElastiCache](https://aws.amazon.com/elasticache/pricing/), [Savings Plans](https://aws.amazon.com/savingsplans/).

Rates in model.js: EC2 $0.1664/hour or $0.0832/hour; DB $0.40 or $0.26/hour (illustrative Multi-AZ totals), DB storage $0.23/GB; NAT $0.045/hour and $0.045/GB (processing fee given in assignment); internet $0.09/GB after assumed 100 GB allowance; cross-AZ $0.02/GB combined on assumed 10% of NAT traffic; S3 $0.023/GB or $0.0125/GB Standard-IA, PUT $0.005/1000, GET $0.0004/1000; ALB $0.0225/hour plus one assumed LCU at $0.008/hour; two cache nodes $0.034/hour each. Simplified flat egress rate does not model volume tiers at extreme input. S3 retrieval, transition fees, taxes, support, CPU credits and extra network traffic are excluded. Verify these before treating results as production estimates.

Audit: explicitly included NAT processing, hourly NAT, cross-AZ and load balancer fees rather than assuming networking is free. No actual vendor-price discrepancy has yet been verified; record verified rates and corrections after checking official sources.

## AI disclosure
ChatGPT generated the initial implementation and documentation using the supplied Week 09 assignment and user request: “now do this quickly ?”. The assignment supplied the detailed sample prompt and requirements. AI produced a working scenario model and automated assertions; live vendor verification and browser checks remain the student's responsibility.

## QA
- PASS (Node): baseline equality, savings identity, all levers reduce combined cost, zero/negative/maximum/non-numeric input handling, zero-request unit cost.
- Pending manual: individual toggles, reset, desktop 1920×1080, mobile emulation, console and network tab. Record actual results after running.

## AWS Pricing Verification — November 29, 2026

Official AWS Pricing Calculator:
https://calculator.aws/#/estimate?id=0f4dbe58a4537ab833d1aca8cc45d9ce0e7b6cc0

| Service | AI Estimate | AWS Estimate |
|---|---:|---:|
| EC2 | $485.89 | $485.89 |
| NAT Gateway | $167.85 | $167.85 |
| S3 and Requests | $118.30 | $118.30 |
| RDS PostgreSQL | $407.00 | $512.85 |

EC2, NAT Gateway and S3 estimates matched official AWS pricing.

The RDS estimate differed by $105.85 because the AWS
calculator used db.m1.large instead of db.m5.large.
The original database estimate remains provisional.

The audit confirmed that NAT Gateway charges include
both hourly usage and data processing fees.

Remaining networking, load balancing, database and
optimization prices are illustrative estimates.

Multi-AZ database redundancy is preserved to protect
production availability.

