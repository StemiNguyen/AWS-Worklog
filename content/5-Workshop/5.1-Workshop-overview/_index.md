---
title: "Workshop Overview"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Section 5.1 - Workshop Overview

## Project Summary

**AWS Phishing Detection Engine** is a multi-channel phishing and malware inspection platform built by our team using a 6-layer asynchronous Event-Driven Serverless architecture on AWS. Instead of blocking HTTP requests while running external threat-intelligence lookups or heavy static file inspections, the system immediately accepts scan requests, persists job states in DynamoDB, dispatches tasks through separate SQS queues, and returns an interpretable **Trust Score (0–100)** with `risk_level`, `confidence`, `reasons`, and `signals`.

**Figure 1 - AWS Phishing Detection Engine High-Level Architecture Diagram**

![AWS Phishing Detection Engine Architecture](/images/5-Workshop/5.1-Workshop-overview/architecture.jpg)

The diagram above illustrates the end-to-end data flow across the system:
1. Users submit a **Link**, **Email**, or **File** through the static **Frontend SPA** (`frontend/index.html`).
2. `POST /scan` reaches **Amazon API Gateway (HTTP API)** and triggers `IngestLambda`, which hashes the input (`SHA-256`) to check `PhishingScanCache` in **Amazon DynamoDB**. On a cache miss, it creates a `PENDING` record in `PhishingScanJobs` and routes the message to either `phishing-fast-queue` (for Link/Email) or `phishing-file-queue` (for File, while returning a 5-minute **S3 Presigned URL** for direct upload).
3. `FastDetectWorker` and `FileDetectWorker` poll their respective SQS queues, execute technical + reputation checks, compute the final score via the **Scoring Engine** (`common/scoring.py`), write `COMPLETED` results back to DynamoDB (and optional JSON logs to `REPORTS_BUCKET` on S3), while the frontend polls `GET /scan/{job_id}` via `StatusLambda` every 2 seconds.

---

## The Real-World Problem

Organizations and everyday users face increasingly sophisticated multi-channel phishing attacks that traditional single-layer checks miss:
1. **Deceptive Links (URLs):** Attackers register lookalike domains (e.g., `paypa1`, `rnicrosoft`), abuse Punycode/IDN homographs, chain redirects, use free hosting or URL shorteners, and host credential-harvesting forms behind freshly registered domains.
2. **Social-Engineered Emails:** Phishing emails spoof display names or `Reply-To`/`Return-Path` headers, fail `SPF`/`DKIM`/`DMARC`, and combine high-urgency Vietnamese (both accented and unaccented) or English lures with malicious links or attachments.
3. **Weaponized File Attachments:** Attackers disguise executables using double extensions or right-to-left override (`RLO`) characters, embed VBA macros or remote templates in Office files, inject active JavaScript/actions in PDFs, or pack malware inside encrypted/executable-bearing archives.
4. **Cost & Latency Constraints:** Running always-on scanning servers wastes resources during idle periods, whereas synchronous API calls time out when querying multiple threat-intelligence APIs or scanning multi-megabyte files.

---

## Technology Stack

- **Frontend:** Vanilla HTML5, CSS3, and JavaScript SPA (zero build tools or external frameworks).
- **API & Compute:** Amazon API Gateway (HTTP API with CORS), AWS Lambda (`Python 3.12` pure-Python runtime, `arm64` Graviton2 architecture).
- **Messaging:** Amazon SQS Standard Queues (`phishing-fast-queue`, `phishing-file-queue`) + Dead-Letter Queue (`phishing-dlq`).
- **Database & Storage:** Amazon DynamoDB (`PhishingScanJobs`, `PhishingScanCache` with Provisioned `5 RCU / 5 WCU` & TTL), Amazon S3 (`RAW_BUCKET` for uploads, `REPORTS_BUCKET` for JSON audit logs).
- **Secrets Management:** AWS Systems Manager (SSM) Parameter Store (`SecureString` under `SSM_PREFIX=/phishing`) with fallback to Lambda environment variables.
- **External Threat Intelligence (Free Tier):** VirusTotal, Google Safe Browsing (Lookup v4), URLhaus & MalwareBazaar (abuse.ch), and public RDAP endpoints.

---

## Backend Lambda Inventory (4 Functions)

The serverless backend comprises **4 AWS Lambda functions** separated by responsibility:

| # | Function Name | Handler | Trigger | Primary Purpose |
|---|---|---|---|---|
| 1 | `IngestLambda` | `ingest_lambda.lambda_handler` | API Gateway (`POST /scan`) | Validates input, checks `PhishingScanCache`, creates `PENDING` job, issues S3 Presigned URL (for files), dispatches to SQS. |
| 2 | `StatusLambda` | `status_lambda.lambda_handler` | API Gateway (`GET /scan/{job_id}`) | Reads job status (`PENDING` / `PROCESSING` / `COMPLETED`) and scan `result` from `PhishingScanJobs`. |
| 3 | `FastDetectWorker` | `fast_detect_worker.lambda_handler` | SQS (`phishing-fast-queue`) | Executes `link` and `email` detectors + Scoring Engine via `common/pipeline.py`. |
| 4 | `FileDetectWorker` | `file_detect_worker.lambda_handler` | SQS (`phishing-file-queue`) | Waits for S3 upload, downloads to `/tmp`, runs `file` detector + Scoring Engine, cleans up temp file. |

---

## Frontend SPA Structure

The client interface under `frontend/` is a static single-page application organized into modular scripts:

| File | Purpose |
|---|---|
| `frontend/index.html` | Page layout and 3 input tabs (**Link**, **Email**, **File**). |
| `frontend/css/style.css` | Visual styling (layout, cards, risk badges, result breakdown). |
| `frontend/js/config.js` | Public configuration: `API_BASE`, polling interval (`2000 ms`), max attempts (`30`/`45`), input size limits. |
| `frontend/js/api.js` | Network layer using `fetch` + `AbortController`: `submitScan`, `getScan`, `uploadToS3`, `waitForResult`. |
| `frontend/js/ui.js` | Safe DOM rendering (`textContent` only) translating server `result` into Vietnamese risk cards & reasons. |
| `frontend/js/main.js` | Tab switching, client-side input validation, and scan orchestration. |

**Figure 2 - Frontend Web UI: Link Scan Result**

![Link Scan UI](/images/5-Workshop/5.1-Workshop-overview/ui_link_scan_results.png)

**Figure 3 - Frontend Web UI: Email Scan Result**

![Email Scan UI](/images/5-Workshop/5.1-Workshop-overview/ui_email_scan_results.png)

**Figure 4 - Frontend Web UI: File Upload & Scan Result**

![File Scan UI](/images/5-Workshop/5.1-Workshop-overview/ui_file_scan_results.png)

---

## API Endpoint Catalog

The HTTP API is deployed on Amazon API Gateway at:
- **Base URL:** `https://kp3je8ijff.execute-api.ap-southeast-1.amazonaws.com`

| Method | Path | Lambda | Request / Purpose |
|---|---|---|---|
| `POST` | `/scan` | `IngestLambda` | Accepts `{"type": "link" \| "email" \| "file", "payload": "..."}`. Returns `job_id`, `status: "PENDING"`, and `upload_url` (only when `type="file"`, valid for 300s). |
| `GET` | `/scan/{job_id}` | `StatusLambda` | Returns current `status` (`PENDING` → `PROCESSING` → `COMPLETED`), `type`, `trust_score`, and full `result` object (`risk_level`, `confidence`, `reasons`, `signals`, `details`, `scoring_version`, `scanned_at`). |

{{% notice info %}}
**Numeric casting note:** `StatusLambda` serializes DynamoDB items using `json.dumps(body, default=str)`, so numeric values such as `trust_score` can be returned as strings (e.g., `"10"`). Clients such as `frontend/js/ui.js` should explicitly cast numeric fields (e.g., `Number(...)`).
{{% /notice %}}

---

## Repository Structure

```text
AWS-Phishing-Detection-main - V2.0/
├── frontend/                      # Static HTML/CSS/Vanilla JS SPA
│   ├── index.html
│   ├── css/style.css
│   └── js/                        # config.js, api.js, ui.js, main.js
├── backend/
│   ├── ingest_lambda.py           # API entry: cache check, job creation, SQS dispatch, S3 Presigned URL
│   ├── status_lambda.py           # API polling: read job status & result from DynamoDB
│   ├── fast_detect_worker.py      # SQS worker handler for Link & Email
│   ├── file_detect_worker.py      # SQS worker handler for File
│   ├── common/                    # scoring.py, pipeline.py, store.py, net.py, api_keys.py, reputation.py, textnorm.py
│   ├── detectors/                 # base.py, link.py, email_msg.py, file.py, domains.py
│   ├── tests/                     # 113 offline unit tests (unittest)
│   ├── samples/                   # Sample emails for local CLI testing
│   ├── scan_local.py              # Local CLI scanner (--offline, --json)
│   └── build_zip.py               # Packages dist/detect-workers.zip for Lambda deployment
├── BackUp/                        # Legacy archive only (NOT active runtime code)
├── README.md
├── HUONG_DAN_SU_DUNG.md
└── GEMINI.md
```

---

## Section Summary

This overview establishes the problem domain, core AWS services, 4 Lambda functions, API contract, and codebase layout of **AWS Phishing Detection Engine**. Subsequent sections cover prerequisites (`5.2`), detailed architecture (`5.3`), deployment and demo steps (`5.4`), quality assurance (`5.5`), and resource teardown (`5.6`).
