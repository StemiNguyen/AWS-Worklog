---
title: "Prerequisites & Setup"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Section 5.2 - System Requirements & Prerequisites

To deploy, test, and operate **AWS Phishing Detection Engine**, your AWS environment and local workstation must meet the following prerequisites.

---

## 1. AWS Account & Minimum IAM Permissions

- **AWS Account & Region:** Deployed in `ap-southeast-1` (Singapore) to minimize latency for users in Vietnam and keep all resources in one region.
- **Minimum IAM Permissions for Detect Workers (`FastDetectWorker`, `FileDetectWorker`):**
  - **Amazon SQS:** `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` on `phishing-fast-queue` and `phishing-file-queue`.
  - **Amazon DynamoDB:** `dynamodb:GetItem`, `dynamodb:UpdateItem`, `dynamodb:PutItem` on `PhishingScanJobs` and `PhishingScanCache`.
  - **Amazon S3:** `s3:GetObject` and `s3:ListBucket` on `RAW_BUCKET` (so `head_object` returns `404` rather than `403` while waiting for uploads), plus `s3:PutObject` on `REPORTS_BUCKET` (if audit logging is enabled).
  - **AWS SSM Parameter Store (Optional):** `ssm:GetParameter` on `arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/phishing/*` (plus `kms:Decrypt` if using a customer-managed KMS key).

---

## 2. External Threat-Intelligence API Keys (Free Tier)

Our system queries external reputation providers over HTTPS. All keys are **optional**—if any key is omitted, that provider is marked `NO_API_KEY`, excluded from `confidence` calculation, and never treated as clean:

| Variable / Parameter Name | Provider | How to Obtain (Free Tier) | Used By |
|---|---|---|---|
| `VT_API_KEY` | VirusTotal | `virustotal.com` → Avatar → API Key (limit: 4 req/min, 500 req/day) | `FastDetectWorker`, `FileDetectWorker` |
| `VT_BACKUP_API_KEYS` | VirusTotal (Optional) | Comma-separated backup keys to handle HTTP 429 rate limits | `FastDetectWorker`, `FileDetectWorker` |
| `GSB_API_KEY` | Google Safe Browsing | Google Cloud Console → Enable **Safe Browsing API** → Create API key (~10,000 queries/day) | `FastDetectWorker` |
| `ABUSECH_AUTH_KEY` | abuse.ch | Register free Auth-Key at `auth.abuse.ch` | URLhaus (`FastDetectWorker`), MalwareBazaar (`FileDetectWorker`) |

{{% notice warning %}}
**Never commit API keys or secrets** into source code, `README.md`, `frontend/js/config.js`, or public Git repositories. Everything in `frontend/` is publicly readable in the user's browser.
{{% /notice %}}

---

## 3. Local Development Toolchain

Because the backend workers are written in **pure Python** (no compiled C extensions) and the frontend is **Vanilla HTML/CSS/JS**, no Docker, Node.js, or AWS SAM CLI installation is required to run or package the current codebase:

- **Python 3.10+** (matches AWS Lambda `Python 3.12` runtime): Required for running `unittest`, `scan_local.py`, `build_zip.py`, and serving `frontend/` locally via `python -m http.server 8000`.
- **PowerShell / Terminal & Web Browser:** Used to invoke API endpoints (`Invoke-RestMethod`) and test the static web UI.
- **AWS CLI v2 (Optional):** Useful for inspecting DynamoDB tables, SQS queues, or uploading Lambda packages from the terminal.

```bash
python --version
```

**Figure 1 - Local Toolchain Verification (`python --version`)**

![Toolchain Verification](/images/5-Workshop/5.2-Prerequisite/toolchain_check.png)

---

## 4. API Key Resolution & AWS SSM Setup

`backend/common/api_keys.py` resolves each API key in strict order:
1. **Lambda Environment Variables** (`os.environ`).
2. **AWS SSM Parameter Store** (`SSM_PREFIX`, e.g., `/phishing`, fetched once per container cold start and cached in memory; failures are cached for `120s` via `FAILURE_TTL_SECONDS`).
3. **Skip Provider** (returns empty string → recorded as `NO_API_KEY`, reducing `confidence`).

### Option A: Lambda Environment Variables (Quick Setup)
Add keys directly in **Lambda → Configuration → Environment variables** (no quotes):
- `FastDetectWorker`: `VT_API_KEY`, `GSB_API_KEY`, `ABUSECH_AUTH_KEY`
- `FileDetectWorker`: `VT_API_KEY`, `ABUSECH_AUTH_KEY`

### Option B: AWS SSM Parameter Store (Recommended)
1. In **AWS Systems Manager → Parameter Store** (`ap-southeast-1`), create **Standard** tier, **SecureString** parameters: `/phishing/VT_API_KEY`, `/phishing/GSB_API_KEY`, `/phishing/ABUSECH_AUTH_KEY`, and optionally `/phishing/VT_BACKUP_API_KEYS`.
2. Attach an inline IAM policy named `ReadPhishingKeys` to the worker execution role (replace `<ACCOUNT_ID>` with your 12-digit AWS account ID):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:GetParameter",
      "Resource": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/phishing/*"
    }
  ]
}
```

3. Set `SSM_PREFIX=/phishing` in Lambda environment variables and **remove** any duplicate key variables so SSM values take effect.

**Figure 2 - AWS Systems Manager Parameter Store Configuration (`/phishing/*`)**

![SSM Parameter Store](/images/5-Workshop/5.2-Prerequisite/ssm_parameters.png)

---

## Section Summary

With Python 3.10+, free-tier Threat-Intel API keys, least-privilege IAM permissions, and SSM Parameter Store configured in `ap-southeast-1`, the environment is ready for architectural review (`5.3`) and deployment (`5.4`).
