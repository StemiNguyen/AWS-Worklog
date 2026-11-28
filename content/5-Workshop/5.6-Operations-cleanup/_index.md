---
title: "Operations & Cleanup"
date: 2026-11-27
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# Section 5.6 - Operations, Resource Cleanup & Architecture Review

This final section covers the manual teardown checklist to avoid residual AWS charges, summarizes the Free Tier cost profile and engineering lessons learned, and outlines the future roadmap for **AWS Phishing Detection Engine**.

---

## 1. AWS Resource Teardown Checklist

Because the project's AWS components (`IngestLambda`, `StatusLambda`, `FastDetectWorker`, `FileDetectWorker`, API Gateway, SQS, DynamoDB, S3, SSM) are currently provisioned manually via AWS Console / ZIP upload rather than an IaC stack (such as SAM or Terraform), follow this ordered teardown checklist when decommissioning the environment:

1. **Amazon API Gateway:** Delete the HTTP API endpoint (`kp3je8ijff`) to halt incoming public requests.
2. **AWS Lambda Functions:** Delete `IngestLambda`, `StatusLambda`, `FastDetectWorker`, and `FileDetectWorker` (and remove SQS event source mappings).
3. **Amazon SQS Queues:** Purge and delete `phishing-fast-queue`, `phishing-file-queue`, and `phishing-dlq`.
4. **Amazon DynamoDB Tables:** Delete `PhishingScanJobs` and `PhishingScanCache` (back up any needed scan records beforehand).
5. **Amazon S3 Buckets:** Empty all objects inside `RAW_BUCKET` and `REPORTS_BUCKET`, then delete both buckets (plus any static frontend hosting bucket if provisioned).
6. **AWS SSM Parameter Store & IAM:** Delete `/phishing/VT_API_KEY`, `/phishing/GSB_API_KEY`, `/phishing/ABUSECH_AUTH_KEY`, and `/phishing/VT_BACKUP_API_KEYS`, along with custom IAM execution roles and the `ReadPhishingKeys` inline policy.
7. **Amazon CloudWatch Log Groups:** Delete `/aws/lambda/IngestLambda`, `/aws/lambda/StatusLambda`, `/aws/lambda/FastDetectWorker`, and `/aws/lambda/FileDetectWorker` to prevent long-term log storage accumulation.

---

## 2. Free Tier Cost Strategy & Breakdown

The architecture is explicitly engineered to operate at **~$0.00/month** inside AWS Free Tier quotas under workshop/academic workloads:

| Component | Configuration & Optimization Choice | AWS Free Tier / Cost Profile |
|---|---|---|
| **Amazon API Gateway** | **HTTP API** instead of REST API | ~70% cheaper than REST API; 1M requests/month Free Tier (first 12 months) |
| **AWS Lambda** | `Python 3.12` on **`arm64` (Graviton2)** | ~20% cheaper than x86_64; 1M requests + 400,000 GB-seconds/month Always Free |
| **Amazon SQS** | Standard Queues + DLQ (Batch size `1`) | 1M requests/month Always Free |
| **Amazon DynamoDB** | **Provisioned `5 RCU / 5 WCU`** + TTL (24h / 7d) | Well within 25 RCU / 25 WCU + 25 GB Always Free |
| **Amazon S3** | Direct Presigned Upload + 1–7d Lifecycle Rules | Minimal storage footprint; 5 GB Standard Free Tier (first 12 months) |
| **AWS SSM Parameter Store** | **Standard** tier `SecureString` | No charge for Standard parameters |
| **External Threat Intel** | VirusTotal, GSB, URLhaus, MalwareBazaar, RDAP | Free API tiers (VT capped at 4 req/min, 500/day) |

---

## 3. Architecture Summary & Lessons Learned

1. **Separating Detection from Scoring Simplifies Tuning:** Isolating signal extraction (`detectors/`) from penalty weights and Vietnamese messages (`common/scoring.py`) allowed our team to iterate on rule sensitivity and add unit tests without touching detector parsing logic.
2. **"Unknown" Must Never Equal "Safe":** Treating missing API keys or rate-limited responses as `LOW` confidence—and refusing to cache `LOW` or `SCAN ERROR` outcomes—prevents false reassurance during transient outages.
3. **Defense-in-Depth for Serverless URLs:** Fetching user-submitted links inside Lambda requires strict Anti-SSRF controls (`common/net.py`) and execution-time margins (`SAFETY_MARGIN_SECONDS = 6.0`) so slow targets neither expose internal endpoints nor cause unhandled timeouts.

---

## 4. Future Direction

- **Fix `IngestLambda` Cache Serialization:** Add `default=str` to `json.dumps` in the cache-hit branch of `backend/ingest_lambda.py` so repeated scans within 24 hours do not raise `Decimal` serialization errors.
- **Containerized Malware Scanning:** Package `FileDetectWorker` as a Lambda Container Image with **ClamAV** (`clamscan`) + virus definitions and real **`yara-python`** rules replacing `YARA-lite`.
- **ML-Enhanced Email NLP & Archive Support:** Upgrade rule-based `analyze_text` to a lightweight ML classifier or Amazon Comprehend, integrate a full Public Suffix List, and support `.rar`/`.7z` inspection.
- **PDF Report Export & Infrastructure as Code (IaC):** Restore/implement PDF report generation (currently absent from active V2.0 code) and codify all AWS resources using **AWS SAM** or **Terraform** with CI/CD automation.

---

## Section Summary

Following the 7-step teardown checklist prevents lingering AWS costs, while the Free Tier architectural choices and prioritized roadmap provide a solid foundation for evolving **AWS Phishing Detection Engine** into a production-ready platform.
