---
title: "Tổng quan Workshop"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Phần 5.1 - Tổng quan Workshop

## Tóm tắt Dự án

**AWS Phishing Detection Engine** là nền tảng phát hiện tấn công giả mạo (Phishing) và mã độc đa kênh do nhóm phát triển xây dựng theo kiến trúc **100% Serverless** hướng sự kiện gồm 6 tầng trên AWS. Thay vì xử lý đồng bộ dễ gây timeout khi gọi các API uy tín bên ngoài hoặc phân tích tệp kích thước lớn, hệ thống tiếp nhận yêu cầu tức thì, lưu trạng thái vào DynamoDB, điều phối qua các hàng đợi SQS tách biệt và trả về **Trust Score (0–100)** kèm `risk_level`, `confidence`, `reasons` (tiếng Việt) và `signals`.

**Hình 1 - Sơ đồ Kiến trúc Tổng quan AWS Phishing Detection Engine**

![AWS Phishing Detection Engine Architecture](/images/5-Workshop/5.1-Workshop-overview/architecture.jpg)

Sơ đồ trên minh họa luồng dữ liệu đầu-cuối của hệ thống:
1. Người dùng gửi **Link**, **Email** hoặc **File** từ giao diện tĩnh **Frontend SPA** (`frontend/index.html`).
2. Yêu cầu `POST /scan` đi qua **Amazon API Gateway (HTTP API)** tới `IngestLambda`. Hàm này băm nội dung (`SHA-256`) để tra cứu `PhishingScanCache` trong **Amazon DynamoDB**. Nếu chưa có cache, `IngestLambda` tạo job `PENDING` trong `PhishingScanJobs` và đẩy message vào `phishing-fast-queue` (Link/Email) hoặc `phishing-file-queue` (File, đồng thời trả về **S3 Presigned URL** hiệu lực 5 phút để trình duyệt upload thẳng tệp lên S3).
3. Hai worker `FastDetectWorker` và `FileDetectWorker` đọc SQS tương ứng, thực hiện phân tích kỹ thuật và tra cứu uy tín, chấm điểm qua **Scoring Engine** (`common/scoring.py`), cập nhật trạng thái `COMPLETED` vào DynamoDB (và ghi log JSON vào `REPORTS_BUCKET` trên S3 nếu cấu hình), trong khi Frontend gọi `GET /scan/{job_id}` qua `StatusLambda` mỗi 2 giây để nhận kết quả.

---

## Bài toán Thực tế

Trong vận hành thực tế, người dùng và tổ chức thường đối mặt với các hình thức tấn công phishing đa dạng vượt qua các bộ lọc đơn giản:
1. **Đường link (URL) giả mạo tinh vi:** Kẻ tấn công đăng ký tên miền gần giống thương hiệu (như `paypa1`, `rnicrosoft`), lợi dụng ký tự quốc tế Punycode/IDN, tạo chuỗi chuyển hướng qua nhiều trang, dùng dịch vụ lưu trữ miễn phí/rút gọn link hoặc trang đích mới đăng ký chứa biểu mẫu đánh cắp mật khẩu.
2. **Email lừa đảo kỹ thuật xã hội:** Email giả danh tên hiển thị hoặc sai lệch `Reply-To`/`Return-Path`, không đạt xác thực `SPF`/`DKIM`/`DMARC`, sử dụng cụm từ gây áp lực hối thúc hoặc dụ dỗ bằng cả tiếng Việt (có dấu lẫn không dấu) và tiếng Anh kèm đường link/tệp độc hại.
3. **Tệp đính kèm chứa mã độc:** Tệp sử dụng đuôi kép hoặc ký tự đảo chiều (`RLO`) để ngụy trang tệp thực thi, nhúng macro VBA hoặc template từ xa trong Office, chứa mã JavaScript/mã chủ động trong PDF, hoặc ẩn tệp thực thi trong file nén/mã hóa với Shannon Entropy cao.
4. **Ràng buộc chi phí & độ trễ:** Vận hành server 24/7 gây lãng phí khi không có người dùng, trong khi API đồng bộ dễ gặp lỗi quá thời gian chờ khi đối chiếu nhiều nguồn threat-intelligence hoặc tải file lớn.

---

## Công nghệ Sử dụng

- **Frontend:** HTML5, CSS3 và Vanilla JavaScript SPA (không sử dụng framework hay công cụ đóng gói phức tạp).
- **API & Xử lý (Compute):** Amazon API Gateway (HTTP API bật CORS), AWS Lambda (`Python 3.12` thuần, kiến trúc chip `arm64` Graviton2).
- **Hàng đợi (Messaging):** Amazon SQS Standard Queue (`phishing-fast-queue`, `phishing-file-queue`) và Dead-Letter Queue (`phishing-dlq`).
- **Cơ sở dữ liệu & Lưu trữ:** Amazon DynamoDB (`PhishingScanJobs`, `PhishingScanCache` cấu hình Provisioned `5 RCU / 5 WCU` + TTL), Amazon S3 (`RAW_BUCKET` nhận file upload, `REPORTS_BUCKET` lưu audit log JSON).
- **Quản lý Bí mật:** AWS Systems Manager (SSM) Parameter Store (`SecureString` dưới tiền tố `SSM_PREFIX=/phishing`), có cơ chế fallback sang biến môi trường Lambda.
- **Nguồn Threat Intelligence ngoài (Free Tier):** VirusTotal, Google Safe Browsing (Lookup v4), URLhaus & MalwareBazaar (abuse.ch), và RDAP công khai.

---

## Danh mục Lambda Backend (4 Functions)

Toàn bộ khối xử lý backend gồm **4 AWS Lambda function** tách biệt theo chức năng:

| # | Tên Function | Handler | Trigger | Mục đích chính |
|---|---|---|---|---|
| 1 | `IngestLambda` | `ingest_lambda.lambda_handler` | API Gateway (`POST /scan`) | Kiểm tra đầu vào, tra cứu `PhishingScanCache`, tạo job `PENDING`, cấp S3 Presigned URL (nếu là file), đẩy message vào SQS. |
| 2 | `StatusLambda` | `status_lambda.lambda_handler` | API Gateway (`GET /scan/{job_id}`) | Truy vấn trạng thái (`PENDING` / `PROCESSING` / `COMPLETED`) và `result` từ bảng `PhishingScanJobs`. |
| 3 | `FastDetectWorker` | `fast_detect_worker.lambda_handler` | SQS (`phishing-fast-queue`) | Chạy detector cho `link` và `email` cùng Scoring Engine thông qua `common/pipeline.py`. |
| 4 | `FileDetectWorker` | `file_detect_worker.lambda_handler` | SQS (`phishing-file-queue`) | Chờ tệp xuất hiện trên S3, tải về `/tmp`, chạy `file` detector + Scoring Engine và xóa file tạm. |

---

## Cấu trúc Frontend SPA

Giao diện người dùng trong thư mục `frontend/` được tổ chức theo mô hình Vanilla JS phân tách rõ trách nhiệm:

| Đường dẫn | Vai trò |
|---|---|
| `frontend/index.html` | Bố cục trang web và 3 tab nhập liệu (**Link**, **Email**, **File**). |
| `frontend/css/style.css` | Toàn bộ định dạng giao diện (màu sắc, thẻ, badge mức rủi ro, khung kết quả). |
| `frontend/js/config.js` | Cấu hình công khai: `API_BASE`, chu kỳ polling (`2000 ms`), số lần thử tối đa (`30`/`45`), giới hạn đầu vào. |
| `frontend/js/api.js` | Lớp giao tiếp mạng (`fetch` + `AbortController`): `submitScan`, `getScan`, `uploadToS3`, `waitForResult`. |
| `frontend/js/ui.js` | Hiển thị kết quả lên DOM an toàn (chỉ dùng `textContent`), chuyển đổi dữ liệu thành cảnh báo tiếng Việt. |
| `frontend/js/main.js` | Điều phối chuyển tab, kiểm tra đầu vào phía client và luồng gọi quét. |

**Hình 2 - Giao diện Web UI: Kết quả Quét Link**

![Link Scan UI](/images/5-Workshop/5.1-Workshop-overview/ui_link_scan_results.png)

**Hình 3 - Giao diện Web UI: Kết quả Quét Email**

![Email Scan UI](/images/5-Workshop/5.1-Workshop-overview/ui_email_scan_results.png)

**Hình 4 - Giao diện Web UI: Tải lên và Quét File**

![File Scan UI](/images/5-Workshop/5.1-Workshop-overview/ui_file_scan_results.png)

---

## Danh mục API Endpoint

Cổng HTTP API được triển khai trên Amazon API Gateway tại địa chỉ:
- **Base URL:** `https://kp3je8ijff.execute-api.ap-southeast-1.amazonaws.com`

| Phương thức | Đường dẫn | Lambda xử lý | Yêu cầu / Chức năng |
|---|---|---|---|
| `POST` | `/scan` | `IngestLambda` | Nhận JSON `{"type": "link" \| "email" \| "file", "payload": "..."}`. Trả về `job_id`, `status: "PENDING"` và `upload_url` (chỉ có khi `type="file"`, hiệu lực 300 giây). |
| `GET` | `/scan/{job_id}` | `StatusLambda` | Trả về `status` (`PENDING` → `PROCESSING` → `COMPLETED`), `type`, `trust_score` và đối tượng `result` (`risk_level`, `confidence`, `reasons`, `signals`, `details`, `scoring_version`, `scanned_at`). |

{{% notice info %}}
**Lưu ý ép kiểu dữ liệu:** `StatusLambda` serialize bản ghi DynamoDB bằng `json.dumps(body, default=str)`, nên các trường số như `trust_score` có thể trả về dạng chuỗi (ví dụ `"10"`). Phía client (như `frontend/js/ui.js`) cần ép kiểu tường minh bằng `Number(...)`.
{{% /notice %}}

---

## Cấu trúc Thư mục Dự án

```text
AWS-Phishing-Detection-main - V2.0/
├── frontend/                      # SPA tĩnh (HTML, CSS, Vanilla JS)
│   ├── index.html
│   ├── css/style.css
│   └── js/                        # config.js, api.js, ui.js, main.js
├── backend/
│   ├── ingest_lambda.py           # Nhận request, kiểm tra cache, tạo job, điều phối SQS, cấp Presigned URL
│   ├── status_lambda.py           # Tra cứu trạng thái & kết quả từ DynamoDB
│   ├── fast_detect_worker.py      # Worker xử lý Link & Email
│   ├── file_detect_worker.py      # Worker xử lý File
│   ├── common/                    # scoring.py, pipeline.py, store.py, net.py, api_keys.py, reputation.py, textnorm.py
│   ├── detectors/                 # base.py, link.py, email_msg.py, file.py, domains.py
│   ├── tests/                     # 113 unit test chạy offline (unittest)
│   ├── samples/                   # Email mẫu để chạy thử
│   ├── scan_local.py              # Công cụ quét thử trên máy (--offline, --json)
│   └── build_zip.py               # Đóng gói dist/detect-workers.zip cho Lambda
├── BackUp/                        # Bản lưu cũ, KHÔNG phải mã đang chạy
├── README.md
├── HUONG_DAN_SU_DUNG.md
└── GEMINI.md
```

---

## Tổng kết Phần 5.1

Phần tổng quan đã trình bày bài toán thực tế, tập dịch vụ AWS cốt lõi, 4 hàm Lambda, đặc tả API và cấu trúc mã nguồn của **AWS Phishing Detection Engine**. Các phần tiếp theo sẽ đi sâu vào yêu cầu chuẩn bị (`5.2`), thiết kế kiến trúc (`5.3`), chiến lược triển khai và demo (`5.4`), kiểm thử chất lượng (`5.5`) và vận hành dọn dẹp (`5.6`).
