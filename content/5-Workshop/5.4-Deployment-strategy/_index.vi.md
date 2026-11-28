---
title: "Chiến lược Triển khai"
date: 2026-11-27
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Phần 5.4 - Chiến lược Triển khai & Demo Thực tế

Phần này hướng dẫn chi tiết quy trình đóng gói và triển khai các **Detect Worker**, cấu hình tài nguyên AWS liên quan, chạy **Frontend SPA** và kiểm chứng hệ thống đầu-cuối.

---

## 1. Đóng gói & Triển khai Detect Workers

Cả `FastDetectWorker` và `FileDetectWorker` dùng chung một gói mã nguồn Python thuần được tạo bởi `backend/build_zip.py` (đóng gói `fast_detect_worker.py`, `file_detect_worker.py`, `common/` và `detectors/`).

### Bước 1: Đóng gói File Zip
```bash
cd backend
python build_zip.py
# Kết quả: backend/dist/detect-workers.zip
```

**Hình 1 - Kết quả lệnh `python build_zip.py` tạo gói `detect-workers.zip`**

![Build Worker Zip](/images/5-Workshop/5.4-Deployment-strategy/build_zip.png)

### Bước 2: Upload & Cấu hình Lambda Workers
Upload **cùng một file `detect-workers.zip`** lên cả hai hàm tại **Lambda → Code → Upload from → .zip file**, sau đó thiết lập runtime và tài nguyên:

| Cấu hình | `FastDetectWorker` | `FileDetectWorker` |
|---|---|---|
| Runtime | `Python 3.12` (khuyến nghị `arm64` Graviton2) | `Python 3.12` (khuyến nghị `arm64` Graviton2) |
| Handler | `fast_detect_worker.lambda_handler` | `file_detect_worker.lambda_handler` |
| Timeout | `45 giây` | `90 giây` |
| Memory | `512 MB` | `1024 MB` |
| Ephemeral Storage | Mặc định (`512 MB`) | `1024 MB` |
| SQS Trigger | `phishing-fast-queue` (Batch size: `1`) | `phishing-file-queue` (Batch size: `1`) |
| Reserved Concurrency | Khuyến nghị `1–2` (tránh chạm giới hạn VirusTotal free) | Khuyến nghị `1–2` |

**Hình 2 - Cấu hình Lambda & SQS Trigger trên AWS Console**

![Lambda Worker Config](/images/5-Workshop/5.4-Deployment-strategy/lambda_worker_config.png)

### Bước 3: Biến Môi trường cho Workers

| Biến | Áp dụng | Ghi chú |
|---|---|---|
| `JOBS_TABLE` | Cả hai | Tên bảng DynamoDB lưu job (`PhishingScanJobs`) |
| `CACHE_TABLE` | Cả hai | Tên bảng DynamoDB cache (`PhishingScanCache`) |
| `REPORTS_BUCKET` | Cả hai | *(Tùy chọn)* Bucket S3 lưu audit log JSON (`logs/{job_id}.json`) |
| `SSM_PREFIX` | Cả hai | *(Tùy chọn)* Ví dụ `/phishing` khi đọc API key từ SSM Parameter Store |
| `VT_UPLOAD_UNKNOWN_FILES` | `FileDetectWorker` | Mặc định `true`: tải file chưa có lên VirusTotal; đặt `false` nếu cần bảo mật riêng tư |
| `VT_POLL_MAX_WAIT` / `VT_POLL_INTERVAL` | Cả hai | Thời gian chờ / chu kỳ hỏi kết quả VirusTotal (mặc định `12` / `4` giây) |
| `MAX_FILE_BYTES` / `S3_WAIT_SECONDS` | `FileDetectWorker` | Mặc định: `33554432` (32 MB) / `30` giây |

---

## 2. Cấu hình Hạ tầng AWS Liên quan

- **Amazon API Gateway (HTTP API):** Định tuyến `POST /scan` tới `IngestLambda` và `GET /scan/{job_id}` tới `StatusLambda`, bật CORS cho trình duyệt.
- **Amazon SQS:** Khởi tạo `phishing-fast-queue` (Visibility `60s`), `phishing-file-queue` (Visibility `300s`) và `phishing-dlq` (gắn Redrive Policy).
- **Amazon DynamoDB:** Tạo `PhishingScanJobs` (PK: `job_id`, TTL trên `expires_at`) và `PhishingScanCache` (PK: `target_hash`, TTL trên `expires_at`) ở chế độ **Provisioned `5 RCU / 5 WCU`** để nằm trọn trong gói Always Free.
- **Amazon S3:** Tạo `RAW_BUCKET` (bật CORS cho phép `PUT` từ nguồn frontend và Lifecycle Rule tự xóa file sau 1–7 ngày) cùng `REPORTS_BUCKET` (tùy chọn).

---

## 3. Cấu hình & Chạy Frontend SPA

1. Kiểm tra `API_BASE` trong `frontend/js/config.js`:
   ```javascript
   const CONFIG = {
     API_BASE: "https://kp3je8ijff.execute-api.ap-southeast-1.amazonaws.com",
     POLL_INTERVAL_MS: 2000,
     POLL_MAX_ATTEMPTS: { link: 30, email: 30, file: 45 },
     MAX_FILE_MB: 10,
     MAX_URL_CHARS: 2048,
     MAX_EMAIL_CHARS: 20000,
   };
   ```
2. Khởi chạy cục bộ trong `frontend/` (hoặc đưa lên S3/CloudFront):
   ```bash
   cd frontend
   python -m http.server 8000
   # Mở trình duyệt tại http://localhost:8000/index.html
   ```

---

## 4. Demo Thực tế & Kiểm chứng Đầu-Cuối

### A. Demo CLI Offline trên Máy (`backend/scan_local.py`)
```bash
cd backend
python scan_local.py link  "http://paypal-security-update-fake.com/login" --offline
python scan_local.py email samples/email_lua_dao.txt --offline
python scan_local.py file  duong/dan/tep.pdf --offline
```

### B. Demo API Trực tiếp trên AWS (PowerShell)
```powershell
$base = "https://kp3je8ijff.execute-api.ap-southeast-1.amazonaws.com"
$job  = Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" `
        -Body (@{type="link"; payload="http://paypal-security-update-fake.com/login"} | ConvertTo-Json)
$job
Start-Sleep 20
$r = Invoke-RestMethod -Uri "$base/scan/$($job.job_id)"
$r.status
$r.result.risk_level
$r.result.confidence
$r.result.reasons
```

**Hình 3 - Kết quả Demo API Thực tế trên PowerShell**

![PowerShell API Demo](/images/5-Workshop/5.4-Deployment-strategy/powershell_api_demo.png)

---

## 5. Bảng Xử lý Sự cố Thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Kết quả thiếu `confidence` / `reasons` | Lambda vẫn chạy bản cũ | Upload lại `detect-workers.zip` và kiểm tra Handler |
| Lỗi `Unable to import module` trong log | Sai Handler hoặc sai cấu trúc nén zip | Đảm bảo `fast_detect_worker.py` nằm ở **gốc** file zip |
| `virustotal_report.status = NO_API_KEY` | Thiếu biến hoặc đặt sai tên parameter SSM | Kiểm tra đúng tên biến hoặc `/phishing/*` trên SSM |
| Log `[api_keys] ... AccessDeniedException` | Role thiếu quyền `ssm:GetParameter` | Gắn policy `ReadPhishingKeys` đúng region `ap-southeast-1` |
| `virustotal_report` ghi `HTTP 429` | Vượt hạn mức miễn phí VirusTotal | Giảm concurrency worker hoặc thêm `VT_BACKUP_API_KEYS` |
| File báo lỗi không nhận được tệp tải lên | Quá 5 phút hiệu lực `upload_url` | Tạo job `/scan` mới và `PUT` file lên ngay |
| HTTP 500 khi quét lại link cũ trong 24h | Lỗi nhánh cache trong `IngestLambda` thiếu `default=str` cho `Decimal` | Sửa `json.dumps(body, default=str)` trong `ingest_lambda.py` |
| Trình duyệt báo lỗi CORS ở `localhost` | API Gateway hoặc S3 chưa mở nguồn `localhost` | Bổ sung origin vào cấu hình CORS của API Gateway & `RAW_BUCKET` |

---

## Tổng kết Phần 5.4

Phần này đã trình bày quy trình đóng gói `detect-workers.zip`, cấu hình hai worker Lambda và hạ tầng AWS liên quan, cách chạy giao diện SPA và kiểm thử trực tiếp qua PowerShell cùng bảng xử lý sự cố thực tế.
