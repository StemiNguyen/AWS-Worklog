---
title: "Architecture & Design"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# Section 5.3 - Technical Architecture & Design

**AWS Phishing Detection Engine** is engineered around four core architectural principles: **Asynchronous Event-Driven Decoupling**, **Detector–Scoring Separation**, **Honest Confidence Modeling**, and **Defense-in-Depth Security**.

---

## 1. System Overview Architecture (6 Layers)

The platform separates user-facing ingestion from deep inspection across six independent serverless layers:

**Figure 1 - End-to-End Event-Driven Serverless Architecture**

![End-to-End Architecture](/images/5-Workshop/5.3-Architecture-design/Architecture-design.jpg)

1. **Client Layer (`frontend/`):** Static SPA handles input validation, calls `POST /scan`, uploads files directly to S3 when required, and polls `GET /scan/{job_id}` every 2 seconds.
2. **API Layer (`API Gateway HTTP API` + `IngestLambda` / `StatusLambda`):** Uses HTTP API instead of REST API to cut API Gateway costs by ~70%, with CORS enabled.
3. **Queueing Layer (`Amazon SQS`):** Buffers workloads asynchronously between fast text/URL analysis and heavier file analysis, backed by `phishing-dlq`.
4. **Compute Layer (`FastDetectWorker` / `FileDetectWorker`):** Runs pure Python 3.12 on `arm64` Graviton2 (~20% lower compute cost than x86_64).
5. **Detection & Scoring Layer (`detectors/` + `common/scoring.py`):** Extracts neutral signals (`Finding`) and computes final Trust Scores (`0–100`).
6. **Persistence & Secrets Layer (`DynamoDB`, `S3`, `SSM Parameter Store`):** Stores job states, 24-hour scan caches, optional JSON audit logs, and encrypted API keys.

---

## 2. Asynchronous Queue Separation & DLQ

To prevent slow file downloads or VirusTotal polling from starving lightweight Link/Email checks, workloads are split across two Standard SQS queues:

| Queue Name | Visibility Timeout | Consumer | Workload Profile |
|---|---|---|---|
| `phishing-fast-queue` | `60 seconds` | `FastDetectWorker` (45s timeout, 512 MB) | Link & Email inspections |
| `phishing-file-queue` | `300 seconds` | `FileDetectWorker` (90s timeout, 1024 MB) | S3 file download + static & malware checks |
| `phishing-dlq` | — | Dead-Letter Queue | Captures repeatedly failing messages to prevent infinite retry loops |

Both workers are configured with **SQS Batch Size = 1**, ensuring each Lambda invocation dedicates its full timeout budget to a single job and executes clean idempotency checks (`store.job_status(job_id) == 'COMPLETED'`).

---

## 3. Secure File Upload Flow via S3 Presigned URL

To bypass API Gateway payload limits and avoid routing binary files through `IngestLambda`, the system uses a direct-to-S3 upload flow:

```text
Browser ──(1. POST /scan {type: "file"})──► IngestLambda ──(2. upload_url, 300s)──► Browser
                                                 │                                      │
                                    (push s3_bucket/key)                        (3. HTTP PUT file)
                                                 ▼                                      ▼
                                        phishing-file-queue ──► FileDetectWorker ◄── S3 (RAW_BUCKET)
```

1. The browser calls `POST /scan` with `{"type": "file", "payload": "<filename>"}`.
2. `IngestLambda` creates object key `uploads/{job_id}/{payload}` in `RAW_BUCKET`, generates a 5-minute (`ExpiresIn=300`) S3 `put_object` Presigned URL, pushes `{job_id, type, s3_bucket, s3_key}` to `phishing-file-queue`, and returns `upload_url`.
3. The browser executes an HTTP `PUT` directly to S3 (`uploadToS3` with 60s timeout).
4. `FileDetectWorker` calls `wait_for_object()` (`head_object` polling every 2s up to `S3_WAIT_SECONDS=30`), enforces `MAX_FILE_BYTES` (`32 MB` default; `10 MB` enforced early in `frontend/js/config.js`), downloads the file to `/tmp`, runs `analyze_file()`, and deletes the temp file in a `finally` block.
5. `RAW_BUCKET` applies S3 Lifecycle Rules to auto-expire uploaded files after 1–7 days.

---

## 4. DynamoDB Design & Cache Integrity

| Table Name | Partition Key | TTL | Purpose |
|---|---|---|---|
| `PhishingScanJobs` | `job_id` (String) | 7 days (`created_at + 7*86400`) | Stores `status` (`PENDING` → `PROCESSING` → `COMPLETED`), `type`, `target_hash`, `trust_score`, `result`. |
| `PhishingScanCache` | `target_hash` (SHA-256 String) | 24 hours (`CACHE_TTL_SECONDS = 86400`) | Caches scan results by content/file SHA-256 hash to avoid redundant API calls. |

- **Decimal Conversion (`common/store.py`):** Because `boto3` DynamoDB resources reject Python `float`, `to_dynamo()` converts floats to `Decimal` before writing and `from_dynamo()` converts them back when read by workers.
- **No-Cache Rule for Uncertain/Failed Scans (`common/pipeline.py`):** `_is_cacheable()` explicitly blocks caching whenever `risk_level == 'SCAN ERROR'` or `confidence == 'LOW'`, guaranteeing transient network failures or missing API keys never poison the cache for 24 hours.

---

## 5. Decoupled Detector & Scoring Engine (`common/scoring.py`)

Detectors in `backend/detectors/` (`link.py`, `email_msg.py`, `file.py`) return an `Analysis(details, findings, reputation_ok, reputation_needed)` object containing `Finding(code, value, detail)` records—they **never** calculate numeric scores directly. All weights, Vietnamese `reasons`, category limits, and ceilings are centralized in `RULES` inside `backend/common/scoring.py` (`SCORING_VERSION = '2.0'`).

- **Risk Classification:** `>= 80` → `SAFE` | `50–79` → `SUSPICIOUS` | `< 50` → `DANGEROUS` | Exception → `SCAN ERROR`.
- **Anti-Over-Penalization:** Each `code` is counted at most once, and each signal category has a strict deduction cap (`CATEGORY_CAPS`):

| Category | Max Deduction (`CATEGORY_CAPS`) | Key Signals Evaluated |
|---|---|---|
| `reputation` | `100` | `VT_MALICIOUS`, `VT_SUSPICIOUS`, `GSB_MATCH`, `URLHAUS_LISTED`, `FILE_VT_MALICIOUS`, `FILE_VT_SUSPICIOUS`, `MALWAREBAZAAR_HIT`, `CLAMAV_INFECTED` |
| `url` | `55` | `NO_HTTPS`, `IP_HOST`, `SUSPICIOUS_TLD`, `URL_KEYWORDS`, `BRAND_IMPERSONATION`, `PUNYCODE_IDN`, `USERINFO_AT`, `MANY_HYPHENS`, `MANY_SUBDOMAINS`, `URL_SHORTENER`, `NONSTANDARD_PORT`, `FREE_HOSTING` |
| `domain` | `40` | `DOMAIN_NEW` (RDAP), `REDIRECT_CHAIN`, `REDIRECT_CROSS_DOMAIN`, `SSL_INVALID`, `LANDING_PASSWORD_FORM`, `FORM_ACTION_EXTERNAL` |
| `sender` | `45` | `SPF_FAIL`, `SPF_SOFTFAIL`, `DKIM_FAIL`, `DMARC_FAIL`, `REPLYTO_MISMATCH`, `RETURNPATH_MISMATCH`, `DISPLAY_NAME_SPOOF`, `SENDER_BRAND_MISMATCH` |
| `content` | `60` | `URGENT_PHRASES` (EN/VI accented & unaccented via `textnorm.py`), `CREDENTIAL_REQUEST`, `LURE_PHRASES`, `LINK_TEXT_MISMATCH` |
| `links` | `70` | `EMAIL_LINK_RISK` (proportional penalty from embedded URL scores) |
| `attachment` | `90` | `EMAIL_ATTACHMENT_RISK` (proportional penalty from attachment scores) |
| `file` | `80` | `HIGH_RISK_EXT`, `DOUBLE_EXTENSION`, `RLO_FILENAME`, `EXEC_DISGUISED`, `MAGIC_MISMATCH`, `YARA_MATCH` (`YARA-lite`), `OFFICE_MACRO`, `OFFICE_REMOTE_TEMPLATE`, `PDF_ACTIVE_CONTENT`, `ARCHIVE_CONTAINS_EXECUTABLE`, `ARCHIVE_ENCRYPTED`, `HTML_CREDENTIAL_FORM`, `HIGH_ENTROPY` (> 7.5) |

- **Critical Ceilings:** Verified malware hits enforce hard score caps regardless of other signals (`CLAMAV_INFECTED`, `MALWAREBAZAAR_HIT`, or `FILE_VT_MALICIOUS >= 5` → ceiling `0`; `GSB_MATCH` or `URLHAUS_LISTED` → ceiling `20`).
- **Confidence Levels:** `HIGH` (>= 2 external reputation providers answered), `MEDIUM` (1 provider, or text-only email), `LOW` (0 providers answered; triggers an extra warning line in `reasons`).

---

## 6. Security & Resilience Mechanisms

- **Anti-SSRF Protection (`backend/common/net.py`):** When `link.py` follows redirects or inspects landing pages, `net.py` blocks private/loopback/reserved IP ranges, restricts outbound ports to `80`, `443`, `8080`, and `8443`, and connects directly to the validated IP to prevent DNS rebinding attacks.
- **Lambda Time Budgeting (`common/pipeline.py`):** Workers read `context.get_remaining_time_in_millis()` and reserve `SAFETY_MARGIN_SECONDS = 6.0` seconds before timeout so DynamoDB and S3 writes complete cleanly.
- **Frontend Anti-XSS (`frontend/js/ui.js`):** All user input and API response fields are inserted using `textContent`, never `innerHTML`. Input bounds are validated on both frontend (`main.js`) and backend.

---

## Section Summary

By combining two-queue SQS decoupling, S3 Presigned URLs, centralized `RULES`-based scoring, and strict Anti-SSRF/no-cache-on-LOW safeguards, the architecture delivers fast, explainable phishing analysis within AWS Free Tier limits.
