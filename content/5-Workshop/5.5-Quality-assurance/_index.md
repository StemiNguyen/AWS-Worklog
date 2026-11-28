---
title: "Testing & Quality"
date: 2026-11-27
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# Section 5.5 - Testing & Quality Assurance

To verify detection accuracy, scoring rules, and fault resilience without incurring AWS costs or consuming external API quotas, **AWS Phishing Detection Engine** uses an offline automated test suite paired with local CLI smoke checks and frontend validation guards.

---

## 1. Backend Offline Unit Testing (`unittest`)

The backend ships with **113 offline unit tests** (as documented in `backend/README.md`) built with Python's standard `unittest` framework. Every test runs locally with zero AWS credentials or internet access:

```bash
cd backend
python -m unittest discover -s tests -t .
```

The test suite under `backend/tests/` covers:
- **Scoring Engine (`common/scoring.py`):** Rule deduplication, `CATEGORY_CAPS` enforcement, critical malware ceilings, and `HIGH`/`MEDIUM`/`LOW` confidence derivation.
- **Pipeline & Persistence (`common/pipeline.py`, `common/store.py`):** SQS record parsing, idempotency skips for `COMPLETED` jobs, `Decimal` round-trip conversion, and the no-cache rule for `LOW`/`SCAN ERROR` results.
- **Security & Networking (`common/net.py`, `common/api_keys.py`):** Anti-SSRF private-IP blocking, allowed port enforcement, and `env -> SSM -> NO_API_KEY` fallback logic.
- **Detectors (`detectors/link.py`, `email_msg.py`, `file.py`, `domains.py`):** URL heuristics, bilingual Vietnamese/English phishing rules (`textnorm.py`), magic-byte mismatches, `YARA-lite`, archive/PDF/Office checks, and entropy calculation.

**Figure 1 - Backend `unittest` Execution Output (`Ran 113 tests in 1.277s — OK`)**

![Backend Unittest Output](/images/5-Workshop/5.5-Quality-assurance/unittest_output.png)

{{% notice tip %}}
Note that red log lines or `Traceback` messages printed mid-run during `unittest` belong to intentional error-handling test cases—a clean run always concludes with `OK`.
{{% /notice %}}

---

## 2. Local CLI Smoke Testing (`scan_local.py`)

Before packaging `detect-workers.zip`, our team validates end-to-end detector + scoring output using `backend/scan_local.py`:

```bash
cd backend
python scan_local.py link  "http://paypal-security-update-fake.com/login" --offline --json
python scan_local.py email samples/email_lua_dao.txt --offline
python scan_local.py file  path/to/test_file.pdf --offline
```

- `--offline` runs pure static/heuristic analysis without making external HTTP calls.
- Omitting `--offline` queries live reputation APIs (if keys are exported) and fetches target URLs—only run live mode against safe/controlled test URLs.

**Figure 2 - Local CLI Scan Output (`scan_local.py --offline`)**

![Local CLI Scan Output](/images/5-Workshop/5.5-Quality-assurance/scan_local_output.png)

---

## 3. Frontend & End-to-End Validation Checks

- **Two-Layer Input Validation:** `frontend/js/config.js` and `main.js` enforce early bounds (`MAX_URL_CHARS = 2048`, `MAX_EMAIL_CHARS = 20000`, `MAX_FILE_MB = 10`), while `ingest_lambda.py` and workers independently validate payloads and `MAX_FILE_BYTES` (`32 MB`).
- **Polling & Timeout Safety:** `waitForResult()` in `api.js` polls every `2000 ms` up to `30` attempts (`link`/`email`) or `45` attempts (`file`), backed by `AbortController` request timeouts (`15s` API calls, `60s` S3 upload).
- **XSS Prevention & Type Casting:** `ui.js` writes all server strings strictly via `textContent` and casts numeric fields returned by `StatusLambda` with `Number()`.

---

## 4. Known Limitations & Verified Edge Cases

1. **IngestLambda Cache-Hit `Decimal` Serialization Bug:** Rescanning the exact same link/email within 24 hours can trigger an HTTP `500` in `ingest_lambda.py` because its cache-hit branch lacks `default=str` in `json.dumps`.
2. **ClamAV (`SKIPPED`) & `YARA-lite`:** Standard Python Lambda lacks the `clamscan` binary (`SKIPPED`), and `YARA-lite` uses custom byte-pattern matching rather than compiled `yara-python`.
3. **Rule-Based Email NLP & Header Reliance:** `analyze_text` uses bilingual EN/VI keyword rules rather than ML; `SPF`/`DKIM`/`DMARC` checks inspect existing headers without querying live DNS.
4. **RDAP & Archive Coverage:** Some ccTLDs lack public RDAP endpoints (no penalty applied when unavailable), and `.rar`/`.7z` archives are not unpacked for inner inspection.

---

## Section Summary

Combining `113` offline unit tests, `scan_local.py` CLI verification, and frontend/backend validation safeguards ensures rapid regression checks with zero cloud spend while clearly documenting known system boundaries.
