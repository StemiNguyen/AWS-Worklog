---
title: "Kiến trúc & Thiết kế"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# Phần 5.3 - Kiến trúc & Thiết kế Kỹ thuật

**AWS Phishing Detection Engine** được thiết kế dựa trên 4 trụ cột kiến trúc cốt lõi: **Xử lý Bất đồng bộ Hướng Sự kiện (Event-Driven)**, **Tách biệt Detector và Scoring Engine**, **Mô hình Độ tin cậy Trung thực**, và **Bảo mật Đa lớp (Defense-in-Depth)**.

---

## 1. Kiến trúc Tổng quan Hệ thống (6 Tầng)

Hệ thống tách biệt hoàn toàn tầng tiếp nhận request khỏi tầng phân tích chuyên sâu thông qua 6 tầng Serverless độc lập:

**Hình 1 - Sơ đồ Kiến trúc Serverless Hướng Sự kiện Đầu-Cuối**

![End-to-End Architecture](/images/5-Workshop/5.3-Architecture-design/Architecture-design.jpg)

1. **Tầng Client (`frontend/`):** SPA tĩnh kiểm tra đầu vào cơ bản, gửi `POST /scan`, tải thẳng file lên S3 nếu cần và hỏi kết quả `GET /scan/{job_id}` mỗi 2 giây.
2. **Tầng API (`API Gateway HTTP API` + `IngestLambda` / `StatusLambda`):** Chọn HTTP API thay cho REST API giúp giảm ~70% chi phí gọi cổng API, bật CORS đầy đủ.
3. **Tầng Hàng đợi (`Amazon SQS`):** Đệm và tách riêng luồng quét Link/Email khỏi luồng quét File nặng, gắn kèm `phishing-dlq`.
4. **Tầng Tính toán (`FastDetectWorker` / `FileDetectWorker`):** Chạy Python 3.12 thuần trên chip `arm64` Graviton2 (tiết kiệm ~20% chi phí so với x86_64).
5. **Tầng Phát hiện & Chấm điểm (`detectors/` + `common/scoring.py`):** Thu thập các tín hiệu `Finding` trung lập và tổng hợp thành Trust Score (`0–100`).
6. **Tầng Lưu trữ & Bí mật (`DynamoDB`, `S3`, `SSM Parameter Store`):** Lưu trạng thái job, bộ đệm 24 giờ, audit log JSON tùy chọn và các API key đã mã hóa.

---

## 2. Tách luồng Hàng đợi SQS & Dead-Letter Queue

Để việc tải file lớn hoặc chờ VirusTotal không làm nghẽn các tác vụ quét Link/Email nhanh, hệ thống sử dụng hai hàng đợi SQS Standard riêng biệt:

| Tên Hàng đợi | Visibility Timeout | Consumer | Đặc điểm Tải |
|---|---|---|---|
| `phishing-fast-queue` | `60 giây` | `FastDetectWorker` (timeout 45s, 512 MB) | Phân tích Link & Email |
| `phishing-file-queue` | `300 giây` | `FileDetectWorker` (timeout 90s, 1024 MB) | Tải file từ S3 + phân tích tĩnh & mã độc |
| `phishing-dlq` | — | Dead-Letter Queue | Hứng các message lỗi lặp lại, ngăn vòng lặp retry vô tận |

Cả hai worker đều đặt **SQS Batch Size = 1**, đảm bảo mỗi lần kích hoạt Lambda có toàn bộ ngân sách thời gian cho một job duy nhất và thực hiện kiểm tra idempotency (`store.job_status(job_id) == 'COMPLETED'`).

---

## 3. Luồng Upload File An toàn qua S3 Presigned URL

Để vượt qua giới hạn kích thước payload của API Gateway và không đẩy tệp nhị phân qua `IngestLambda`, hệ thống áp dụng cơ chế upload trực tiếp lên S3:

```text
Trình duyệt ──(1. POST /scan {type: "file"})──► IngestLambda ──(2. upload_url, 300s)──► Trình duyệt
                                                     │                                       │
                                        (đẩy s3_bucket/key)                          (3. HTTP PUT file)
                                                     ▼                                       ▼
                                            phishing-file-queue ──► FileDetectWorker ◄── S3 (RAW_BUCKET)
```

1. Trình duyệt gửi `POST /scan` với `{"type": "file", "payload": "<tên_file>"}`.
2. `IngestLambda` tạo key `uploads/{job_id}/{payload}` trong `RAW_BUCKET`, sinh S3 `put_object` Presigned URL hiệu lực 5 phút (`ExpiresIn=300`), đẩy message `{job_id, type, s3_bucket, s3_key}` vào `phishing-file-queue` và trả về `upload_url`.
3. Trình duyệt thực hiện HTTP `PUT` trực tiếp lên S3 (`uploadToS3`, timeout 60 giây).
4. `FileDetectWorker` gọi `wait_for_object()` (`head_object` kiểm tra mỗi 2 giây, tối đa `S3_WAIT_SECONDS=30`), kiểm tra giới hạn `MAX_FILE_BYTES` (mặc định `32 MB` ở backend; `10 MB` ở `frontend/js/config.js`), tải về `/tmp`, chạy `analyze_file()` và xóa tệp tạm trong khối `finally`.
5. `RAW_BUCKET` cấu hình Lifecycle Rules tự động xóa tệp rác sau 1–7 ngày.

---

## 4. Thiết kế DynamoDB & Cơ chế Cache

| Tên bảng | Partition Key | TTL | Mục đích |
|---|---|---|---|
| `PhishingScanJobs` | `job_id` (String) | 7 ngày (`created_at + 7*86400`) | Lưu `status` (`PENDING` → `PROCESSING` → `COMPLETED`), `type`, `target_hash`, `trust_score`, `result`. |
| `PhishingScanCache` | `target_hash` (SHA-256 String) | 24 giờ (`CACHE_TTL_SECONDS = 86400`) | Lưu đệm kết quả theo mã băm SHA-256 của nội dung/file để tránh gọi lại API ngoài. |

- **Chuyển đổi kiểu `Decimal` (`common/store.py`):** Do DynamoDB (`boto3` resource) không nhận kiểu `float`, `to_dynamo()` chuyển `float` thành `Decimal` khi ghi và `from_dynamo()` chuyển ngược lại khi worker đọc.
- **Quy tắc Không Cache Kết quả Thiếu Nguồn/Lỗi (`common/pipeline.py`):** Hàm `_is_cacheable()` không cho phép ghi cache nếu `risk_level == 'SCAN ERROR'` hoặc `confidence == 'LOW'`, tránh tình trạng lỗi mạng nhất thời hay thiếu API key làm sai lệch cache suốt 24 giờ.

---

## 5. Tách biệt Detector & Scoring Engine (`common/scoring.py`)

Các detector trong `backend/detectors/` (`link.py`, `email_msg.py`, `file.py`) trả về đối tượng `Analysis(details, findings, reputation_ok, reputation_needed)` chứa danh sách `Finding(code, value, detail)` — **tuyệt đối không** tự tính điểm. Mọi trọng số, câu lý do tiếng Việt (`reasons`), giới hạn nhóm và điểm trần nằm tập trung tại bảng `RULES` trong `backend/common/scoring.py` (`SCORING_VERSION = '2.0'`).

- **Thang phân loại rủi ro:** `>= 80` → `SAFE` | `50–79` → `SUSPICIOUS` | `< 50` → `DANGEROUS` | Lỗi xử lý → `SCAN ERROR`.
- **Chống trừ điểm quá tay:** Mỗi `code` chỉ tính một lần và mỗi nhóm bị giới hạn bởi `CATEGORY_CAPS`:

| Nhóm tín hiệu | Điểm trừ tối đa (`CATEGORY_CAPS`) | Các tín hiệu chính được đánh giá |
|---|---|---|
| `reputation` | `100` | `VT_MALICIOUS`, `VT_SUSPICIOUS`, `GSB_MATCH`, `URLHAUS_LISTED`, `FILE_VT_MALICIOUS`, `FILE_VT_SUSPICIOUS`, `MALWAREBAZAAR_HIT`, `CLAMAV_INFECTED` |
| `url` | `55` | `NO_HTTPS`, `IP_HOST`, `SUSPICIOUS_TLD`, `URL_KEYWORDS`, `BRAND_IMPERSONATION`, `PUNYCODE_IDN`, `USERINFO_AT`, `MANY_HYPHENS`, `MANY_SUBDOMAINS`, `URL_SHORTENER`, `NONSTANDARD_PORT`, `FREE_HOSTING` |
| `domain` | `40` | `DOMAIN_NEW` (RDAP), `REDIRECT_CHAIN`, `REDIRECT_CROSS_DOMAIN`, `SSL_INVALID`, `LANDING_PASSWORD_FORM`, `FORM_ACTION_EXTERNAL` |
| `sender` | `45` | `SPF_FAIL`, `SPF_SOFTFAIL`, `DKIM_FAIL`, `DMARC_FAIL`, `REPLYTO_MISMATCH`, `RETURNPATH_MISMATCH`, `DISPLAY_NAME_SPOOF`, `SENDER_BRAND_MISMATCH` |
| `content` | `60` | `URGENT_PHRASES` (Anh–Việt có dấu & không dấu qua `textnorm.py`), `CREDENTIAL_REQUEST`, `LURE_PHRASES`, `LINK_TEXT_MISMATCH` |
| `links` | `70` | `EMAIL_LINK_RISK` (điểm trừ tỷ lệ theo điểm rủi ro của từng link trong email) |
| `attachment` | `90` | `EMAIL_ATTACHMENT_RISK` (điểm trừ tỷ lệ theo rủi ro của tệp đính kèm) |
| `file` | `80` | `HIGH_RISK_EXT`, `DOUBLE_EXTENSION`, `RLO_FILENAME`, `EXEC_DISGUISED`, `MAGIC_MISMATCH`, `YARA_MATCH` (`YARA-lite`), `OFFICE_MACRO`, `OFFICE_REMOTE_TEMPLATE`, `PDF_ACTIVE_CONTENT`, `ARCHIVE_CONTAINS_EXECUTABLE`, `ARCHIVE_ENCRYPTED`, `HTML_CREDENTIAL_FORM`, `HIGH_ENTROPY` (> 7.5) |

- **Trần điểm nghiêm trọng:** Tín hiệu xác nhận mã độc áp đặt trần điểm cuối bất kể các chỉ số khác (`CLAMAV_INFECTED`, `MALWAREBAZAAR_HIT`, hoặc `FILE_VT_MALICIOUS >= 5` → trần `0`; `GSB_MATCH` hoặc `URLHAUS_LISTED` → trần `20`).
- **Mức độ tin cậy (`confidence`):** `HIGH` (>= 2 nguồn uy tín trả lời), `MEDIUM` (1 nguồn, hoặc email chỉ có chữ), `LOW` (0 nguồn trả lời; tự động chèn thêm cảnh báo vào `reasons`).

---

## 6. Cơ chế Bảo mật & Chống Lỗi

- **Chống SSRF (`backend/common/net.py`):** Khi `link.py` theo dõi chuyển hướng hoặc đọc trang đích, `net.py` chặn toàn bộ IP nội bộ/loopback/dành riêng, chỉ cho phép cổng `80`, `443`, `8080`, `8443` và kết nối thẳng tới IP đã kiểm tra để chống tấn công DNS rebinding.
- **Quản lý Ngân sách Thời gian Lambda (`common/pipeline.py`):** Worker đọc `context.get_remaining_time_in_millis()` và chừa `SAFETY_MARGIN_SECONDS = 6.0` giây trước khi hết giờ để kịp ghi kết quả vào DynamoDB và S3.
- **Chống XSS ở Frontend (`frontend/js/ui.js`):** Mọi dữ liệu đầu vào và phản hồi từ API đều được đưa vào DOM bằng `textContent`, không dùng `innerHTML`, kết hợp kiểm tra hợp lệ 2 lớp ở cả trình duyệt lẫn backend.

---

## Tổng kết Phần 5.3

Nhờ kết hợp hàng đợi SQS tách luồng, upload S3 Presigned URL, Scoring Engine tập trung theo `RULES` và các lớp bảo vệ Anti-SSRF/không cache khi `LOW`, kiến trúc đảm bảo tốc độ phản hồi, tính giải thích cao và chi phí tối ưu trong AWS Free Tier.
