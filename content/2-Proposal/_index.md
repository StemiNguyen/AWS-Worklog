---
title: "Proposal"
date: 2026-09-23
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Proposal: AWS Phishing Detection Engine (Trust Check)

> This proposal presents the problem statement, objectives, proposed architecture, technical implementation plan, timeline, budget estimation, risk assessment, and expected outcomes of the **AWS Phishing Detection Engine (Trust Check)** project submitted for mentor review prior to implementation.

---

## 1. Executive Summary

Our team proposes **AWS Phishing Detection Engine (Trust Check)**, a cloud-native cybersecurity web platform designed to help end users and organizations detect phishing and malware threats across three common attack vectors: **URLs (Links)**, **Email Content**, and **File Attachments**.

Instead of returning an opaque binary safe-or-unsafe verdict, the proposed system will combine rule-based technical heuristics, content and metadata inspection, and external threat intelligence services through a centralized Scoring Engine to produce an explainable **Trust Score (0–100)** alongside a risk classification (`SAFE`, `SUSPICIOUS`, `DANGEROUS`), a `confidence` level (`HIGH`, `MEDIUM`, `LOW`), and clear Vietnamese explanations.

To keep operational costs low and scale efficiently, the platform will adopt a **100% Serverless, Event-Driven Architecture** in the `ap-southeast-1` (Singapore) region using Amazon API Gateway (HTTP API), AWS Lambda (`Python 3.12`, `arm64`), Amazon SQS, Amazon DynamoDB, Amazon S3, and AWS Systems Manager (SSM) Parameter Store.

---

## 2. Problem Statement & Project Objectives

### 2.1. Problem Statement

Phishing remains one of the most pervasive cybersecurity attack vectors, causing credential theft, financial loss, and malware infection across three main channels:
1. **Deceptive Links (URLs):** Attackers register lookalike domains, abuse Punycode/IDN homographs, chain multiple HTTP redirects, host credential forms on free hosting services, and disguise destinations behind URL shorteners.
2. **Social-Engineered Emails:** Malicious emails forge display names or `Reply-To`/`Return-Path` headers, fail `SPF`/`DKIM`/`DMARC` checks, and combine urgent Vietnamese (accented or unaccented) and English lures with malicious links or attachments.
3. **Weaponized File Attachments:** Attackers hide executables behind double extensions or right-to-left override (`RLO`) characters, embed VBA macros or remote templates in Office documents, inject active content into PDFs, or pack malware inside compressed archives.

Existing solutions present two key limitations for everyday users and lightweight deployments:
- **Lack of Transparency:** Many tools output only a binary flag without explaining *which* technical or reputation signals triggered the warning, nor distinguishing between *"verified clean"* and *"external intelligence unavailable"*.
- **Cost & Synchronous Latency:** Maintaining always-on scanning servers incurs unnecessary idle costs, while synchronous HTTP scanning risks API timeouts when querying external threat-intelligence providers or inspecting multi-megabyte files.

### 2.2. Project Objectives

Our team aims to design and build **AWS Phishing Detection Engine** with the following core objectives:
- **Multi-Channel Inspection:** Support automated scanning for **Links**, **Emails**, and **Files** through dedicated detection modules.
- **Explainable Trust Score:** Generate a `0–100` score backed by transparent Vietnamese reasons and categorized penalty signals.
- **Honest Confidence Modeling:** Clearly separate technical heuristics from external threat-intelligence coverage (`HIGH` / `MEDIUM` / `LOW` confidence) so unverified inputs are never falsely labeled as guaranteed safe.
- **100% Serverless & Event-Driven Execution:** Decouple request ingestion from asynchronous scanning workloads via separate SQS queues for fast text/URL tasks and heavier file inspections.
- **Resource Optimization & Security:** Apply caching to minimize redundant scans while enforcing Anti-SSRF protections, direct S3 Presigned URL file uploads, XSS-safe DOM rendering, and encrypted secret storage.

---

## 3. Proposed Solution & Architecture

### 3.1. Solution Overview & Scoring Model

The platform will provide three specialized scanning workflows feeding into a centralized Scoring Engine:
1. **URL Detection:** Evaluates URL structure (HTTPS, IP hosts, risky TLDs, brand impersonation, Punycode, `@` userinfo, shorteners, free hosting), domain age via RDAP, redirect chains, SSL certificate validity, landing-page password forms, and lookups against VirusTotal, Google Safe Browsing, and URLhaus.
2. **Email Detection:** Inspects `SPF`/`DKIM`/`DMARC` header outcomes, detects `Reply-To`/`Return-Path`/display-name spoofing, evaluates bilingual (Vietnamese & English) urgency and credential-lure phrases, and recursively scores embedded links and attachments.
3. **File Detection:** Computes SHA-256 and MD5 hashes, verifies magic bytes against file extensions, detects double extensions and `RLO` tricks, applies custom byte-signature rules, inspects Office macros/remote templates, PDF active content, archive executables, HTML forms, Shannon entropy, and queries VirusTotal and MalwareBazaar.

Collected signals will be aggregated by a centralized Scoring Engine (starting at `100` points) with per-category deduction caps and critical malware ceilings:

| Trust Score | Risk Level | Meaning |
|---|---|---|
| `80 – 100` | `SAFE` | No significant phishing or malware indicators detected. |
| `50 – 79` | `SUSPICIOUS` | Potential risk signals detected; users should proceed with caution. |
| `0 – 49` | `DANGEROUS` | Strong phishing or malware indicators detected; interaction should be avoided. |
| `—` | `SCAN ERROR` | Analysis encountered an execution error and could not complete reliably. |

### 3.2. Proposed System Architecture

**Figure 1 - Proposed High-Level Serverless Architecture of AWS Phishing Detection Engine**

![AWS Phishing Detection Engine Architecture](/images/2-Proposal/architecture.jpg)

The proposed system is organized into six independent serverless layers in `ap-southeast-1`:
- **Presentation Layer (Frontend SPA):** A lightweight static web interface (Vanilla HTML, CSS, JavaScript) served via Amazon S3 and CloudFront (or run locally during development) that submits scan requests and polls results.
- **API & Ingestion Layer:** Amazon API Gateway (HTTP API with CORS) routes `POST /scan` to `IngestLambda` and `GET /scan/{job_id}` to `StatusLambda`.
- **Asynchronous Queue Layer:** Amazon SQS separates lightweight workloads (`phishing-fast-queue`, 60s visibility) from heavier file workloads (`phishing-file-queue`, 300s visibility), backed by a Dead-Letter Queue (`phishing-dlq`).
- **Detection & Scoring Workers:** Two pure-Python 3.12 AWS Lambda functions (`FastDetectWorker` for Link/Email, `FileDetectWorker` for File) sharing a unified deployment package on `arm64` Graviton2.
- **Data & Storage Layer:** Amazon DynamoDB stores job tracking states (`PhishingScanJobs`, 7-day TTL) and scan result caches (`PhishingScanCache`, 24-hour TTL), while Amazon S3 handles temporary file uploads and optional JSON audit logs.
- **Security & Secrets Layer:** AWS IAM least-privilege roles and AWS SSM Parameter Store (`SecureString` parameters) protect third-party API keys (VirusTotal, Google Safe Browsing, abuse.ch).

### 3.3. Proposed Asynchronous Workflow

1. **Submission & Cache Check:** The user submits a Link, Email, or File name via `POST /scan`. `IngestLambda` hashes the payload (`SHA-256`) and checks `PhishingScanCache`. On a valid cache hit, the stored result is returned immediately.
2. **Job Initialization & Dispatch:** On a cache miss, `IngestLambda` writes a `PENDING` record to `PhishingScanJobs` and pushes a task message to `phishing-fast-queue` (Link/Email) or `phishing-file-queue` (File).
3. **Direct File Upload (File Channel):** For file scans, `IngestLambda` generates a short-lived 5-minute S3 Presigned URL so the browser uploads the binary file directly to S3 without passing through API Gateway or Lambda payload limits.
4. **Worker Processing & Threat Intel:** The triggered worker marks the job `PROCESSING`, runs the corresponding detection module, queries external Threat-Intel APIs (skipping any unavailable provider rather than treating it as clean), and computes the Trust Score via the Scoring Engine.
5. **Persistence & Polling:** The worker saves the `COMPLETED` result to `PhishingScanJobs`, writes eligible results (excluding `LOW` confidence or error outcomes) to `PhishingScanCache` for 24 hours, and optionally writes a JSON log to S3 while the frontend polls `GET /scan/{job_id}` every 2 seconds.

---

## 4. Technical Implementation Plan

### 4.1. Proposed Technology Stack

| Layer | Technologies & Services |
|---|---|
| **Frontend** | Vanilla HTML5, CSS3, JavaScript SPA (modular configuration, API client, UI renderer, and controller) |
| **API Gateway** | Amazon API Gateway (HTTP API with CORS) |
| **Compute** | AWS Lambda (`Python 3.12`, `arm64` Graviton2 architecture, pure Python) |
| **Messaging** | Amazon SQS Standard Queues (`phishing-fast-queue`, `phishing-file-queue`, `phishing-dlq`) |
| **Database & Storage** | Amazon DynamoDB (Provisioned `5 RCU / 5 WCU` + TTL), Amazon S3 (Presigned URL + Lifecycle) |
| **Security & Secrets** | AWS IAM (least privilege), AWS SSM Parameter Store (`SecureString`), Anti-SSRF networking |
| **External Threat Intel** | VirusTotal, Google Safe Browsing (Lookup v4), URLhaus & MalwareBazaar (abuse.ch), RDAP |
| **Testing & Tooling** | Python `unittest` (offline suite), local CLI testing tool, AWS Console, Git/GitHub |

### 4.2. Implementation Phases

1. **Phase 1 — Architecture Design & AWS Foundation:** Define API specifications, DynamoDB table schemas (`PhishingScanJobs`, `PhishingScanCache`), SQS queues with DLQ, S3 buckets with Lifecycle policies, IAM least-privilege policies, and SSM Parameter Store configuration.
2. **Phase 2 — Core Backend, Detectors & Scoring Engine:** Implement `IngestLambda` and `StatusLambda`, build decoupled URL/Email/File detection modules and the centralized Scoring Engine, integrate external Threat-Intel clients with execution-time budgeting, and enforce Anti-SSRF controls.
3. **Phase 3 — Frontend SPA, Testing & AWS Deployment:** Build the responsive Vanilla JS web interface with XSS-safe DOM rendering, develop an offline `unittest` suite plus a local CLI verification tool, package and deploy the Lambda workers, and verify end-to-end execution on AWS.

---

## 5. Implementation Timeline & Key Milestones

The project is scheduled from **14 September 2026 to 30 November 2026** (targeting project submission on **30 November 2026**) within our team's **First Cloud AI Journey (FCAJ) – Workforce Bootcamp 2026** internship period (**14 September 2026 – 14 December 2026**):

| Phase | Period | Key Activities & Deliverables |
|---|---|---|
| **Phase 1** | `14/09/2026 – 13/10/2026` | Gather requirements, finalize multi-channel detection criteria, design the 6-layer Serverless architecture, and provision AWS core resources (API Gateway, SQS, DynamoDB, S3, IAM/SSM). |
| **Phase 2** | `14/10/2026 – 13/11/2026` | Develop `IngestLambda` and `StatusLambda`, implement Link/Email/File detection modules and the centralized Scoring Engine, and integrate VirusTotal, Google Safe Browsing, URLhaus, MalwareBazaar, and RDAP. |
| **Phase 3** | `14/11/2026 – 30/11/2026` | Build the Vanilla JS Frontend SPA, run offline `unittest` and local CLI smoke tests, deploy workers to AWS Lambda, perform end-to-end verification, complete documentation, and submit the project (`30/11/2026`). |

---

## 6. Budget Estimation

The project uses AWS managed services with consumption-based pricing models. Infrastructure costs depend on service configuration, resource consumption, deployment region, and actual scanning workload.

For planning purposes, our team adopts a preliminary estimate of approximately **USD 7.68 per month** for a hypothetical workload of **10,000 scanning requests per month** in the **Asia Pacific (Singapore, `ap-southeast-1`)** region. This estimate is calculated **before** applicable **AWS Free Tier** allowances and promotional credits, and should not be interpreted as a guaranteed monthly charge.

The primary cost drivers and planned cost-optimization strategies include:
- **Amazon API Gateway:** Request volume (using **HTTP API** instead of REST API to reduce gateway costs by ~70%).
- **AWS Lambda:** Invocations, memory allocation, and execution duration (running `Python 3.12` on **`arm64` Graviton2** for ~20% lower compute cost).
- **Amazon SQS:** Message processing across `phishing-fast-queue`, `phishing-file-queue`, and `phishing-dlq`.
- **Amazon DynamoDB:** Read/write capacity and storage (using Provisioned `5 RCU / 5 WCU` with TTL expiration to stay within Free Tier thresholds and avoid redundant scans via 24-hour caching).
- **Amazon S3:** Temporary file storage, Presigned URL requests, and audit log storage (with 1–7 day Lifecycle expiration rules).
- **Amazon CloudWatch:** Lambda execution logging and monitoring.
- **External Threat Intelligence:** VirusTotal, Google Safe Browsing, URLhaus, MalwareBazaar, and RDAP (using free API tiers).

Actual spending will be reviewed using **AWS Pricing Calculator**, **AWS Billing and Cost Management**, and **AWS Cost Explorer** throughout development and testing.

---

## 7. Risk Assessment & Mitigation

| Identified Risk | Potential Impact | Mitigation Strategy |
|---|---|---|
| **External API Rate Limits (VirusTotal Free)** | HTTP `429` throttling during bursts (4 req/min, 500/day limit). | Configure low Lambda reserved concurrency, support backup API keys, and cache results in DynamoDB for 24 hours. |
| **Missing Keys or External API Outages** | Incomplete reputation data leading to false trust if treated as clean. | Mark unavailable sources explicitly, lower `confidence` to `LOW`, append a user warning, and block caching for `LOW` or `SCAN ERROR` outcomes. |
| **SSRF Attacks on User-Submitted URLs** | Workers tricked into probing internal metadata or private networks. | Enforce strict Anti-SSRF checks in the networking layer (block private/loopback IPs, restrict outbound ports to `80/443/8080/8443`, and prevent DNS rebinding). |
| **Lambda Timeouts on Slow Targets or Large Files** | Unhandled timeouts leaving jobs stuck in `PROCESSING`. | Split `phishing-fast-queue` (60s) and `phishing-file-queue` (300s), reserve an execution safety margin before timeout to persist results, and attach `phishing-dlq`. |
| **Unauthorized Access to Uploaded Files** | Exposure of user-uploaded files or AWS credentials. | Issue short-lived 5-minute S3 Presigned URLs, restrict S3 bucket permissions, clean temporary files immediately after scanning, and enable 1–7 day Lifecycle expiration. |
| **XSS Injection via Malicious Payloads** | Script execution in browser when rendering untrusted URL/email strings. | Render all dynamic fields strictly via safe text-node assignment (never raw HTML injection) and validate input bounds on both frontend and backend. |

---

## 8. Expected Outcomes

Upon mentor approval and project completion by **30 November 2026**, our team expects to deliver:
1. **A Functional Multi-Channel Phishing Detection Web App:** Capable of scanning Links, Emails, and Files asynchronously via an accessible Vietnamese web interface and HTTP API.
2. **An Explainable Trust Score Engine:** Delivering `0–100` scores with transparent Vietnamese reasons, category caps, and honest `confidence` indicators.
3. **A Modular Serverless AWS Architecture:** Demonstrating API Gateway HTTP API, Lambda (`arm64`), SQS + DLQ, DynamoDB with TTL caching, S3 Presigned URLs, and SSM Parameter Store.
4. **Verified Reliability & Offline Test Coverage:** A pure-Python backend accompanied by an independent offline `unittest` suite and local CLI tool ensuring repeatable quality verification.
