---
title: "Workshop"
date: 2026-11-27
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# AWS Phishing Detection Engine

#### Overview

**AWS Phishing Detection Engine** is a multi-channel phishing and malware detection system built by our team on a **100% Serverless, Event-Driven Architecture** on Amazon Web Services (AWS). Designed to stay within the **AWS Free Tier** (operating cost ~$0/month under light workloads), the platform analyzes **Links (URLs)**, **Email content**, and **File attachments**, returning an interpretable **Trust Score (0–100)** along with clear Vietnamese explanations.

The system handles 3 core inspection channels:
1. **Link (URL) Analysis:** Evaluates domain age (RDAP), redirect chains, SSL validity, brand impersonation, suspicious URL keywords, Punycode/IP hosts, and cross-checks external threat intelligence (VirusTotal, Google Safe Browsing, URLhaus).
2. **Email Analysis:** Parses `SPF`/`DKIM`/`DMARC` header results, detects `Reply-To`/`Return-Path`/display-name spoofing, matches bilingual (Vietnamese & English) urgency/credential-lure phrases, and recursively scores embedded links and attachments.
3. **File Analysis:** Inspects SHA-256/MD5 hashes, double extensions, RLO characters, magic-byte mismatches, `YARA-lite` byte signatures, Office macros/remote templates, PDF active content, archive executables, HTML password forms, Shannon entropy, and reputation lookups (VirusTotal, MalwareBazaar).

---

#### Technical Highlights

- **100% Serverless & Free Tier Optimized:** Uses Amazon API Gateway (HTTP API), AWS Lambda (`Python 3.12`, `arm64` Graviton2), Amazon SQS (Standard + DLQ), Amazon DynamoDB (Provisioned `5 RCU / 5 WCU` + TTL), and Amazon S3 (Presigned URLs + Lifecycle rules).
- **Decoupled Detector & Scoring Engine:** Detectors (`backend/detectors/`) emit neutral `Finding` signals, while all weights, category caps (`CATEGORY_CAPS`), critical ceilings, and Vietnamese `reasons` live centrally in `backend/common/scoring.py`.
- **Direct S3 Presigned Upload:** Large files bypass API Gateway payload limits by uploading directly from the browser via a 5-minute S3 Presigned URL before being scanned asynchronously by `FileDetectWorker`.
- **Security-First Design:** Enforces Anti-SSRF protections (`backend/common/net.py`), time budgeting against Lambda timeouts, XSS-safe DOM rendering (`textContent`), and encrypted key retrieval via AWS SSM Parameter Store (`SecureString`).
- **Offline Testability:** Includes a local CLI (`scan_local.py`) and a `113`-test offline `unittest` suite requiring zero AWS credentials or network access.

---

#### Report Contents

1. [Workshop Overview](5.1-workshop-overview/)
2. [Prerequisites & Setup](5.2-prerequisite/)
3. [Architecture & Technical Design](5.3-architecture-design/)
4. [Deployment Strategy & End-to-End Demo](5.4-deployment-strategy/)
5. [Testing & Quality Assurance](5.5-quality-assurance/)
6. [Operations, Cleanup & Architecture Review](5.6-operations-cleanup/)
