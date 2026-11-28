---
title: "Yêu cầu & Chuẩn bị"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Phần 5.2 - Yêu cầu Hệ thống & Môi trường

Để triển khai, kiểm thử và vận hành **AWS Phishing Detection Engine**, tài khoản AWS và máy trạm phát triển cần đáp ứng các điều kiện tiên quyết sau.

---

## 1. Tài khoản AWS & Quyền IAM Tối thiểu

- **Tài khoản AWS & Region:** Triển khai tại vùng `ap-southeast-1` (Singapore) để tối ưu độ trễ cho người dùng tại Việt Nam và gom toàn bộ dịch vụ về cùng một region.
- **Quyền IAM tối thiểu cho Detect Workers (`FastDetectWorker`, `FileDetectWorker`):**
  - **Amazon SQS:** `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` trên `phishing-fast-queue` và `phishing-file-queue`.
  - **Amazon DynamoDB:** `dynamodb:GetItem`, `dynamodb:UpdateItem`, `dynamodb:PutItem` trên bảng `PhishingScanJobs` và `PhishingScanCache`.
  - **Amazon S3:** `s3:GetObject` và `s3:ListBucket` trên `RAW_BUCKET` (để `head_object` trả về `404` thay vì `403` trong lúc chờ tệp upload), cùng `s3:PutObject` trên `REPORTS_BUCKET` (nếu bật lưu log JSON).
  - **AWS SSM Parameter Store (Tùy chọn):** `ssm:GetParameter` trên `arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/phishing/*` (thêm `kms:Decrypt` nếu dùng khóa KMS tự tạo).

---

## 2. Đăng ký API Key Threat-Intelligence (Gói Miễn phí)

Hệ thống đối chiếu thêm dữ liệu từ các nguồn uy tín bên ngoài qua HTTPS. Mọi API key đều **không bắt buộc** — nếu thiếu key nào, nguồn đó được ghi nhận `NO_API_KEY`, làm giảm mức `confidence` chứ không đánh dấu là an toàn:

| Tên biến / Parameter | Nhà cung cấp | Cách lấy (Free Tier) | Thành phần sử dụng |
|---|---|---|---|
| `VT_API_KEY` | VirusTotal | `virustotal.com` → Avatar → API Key (giới hạn: 4 lượt/phút, 500 lượt/ngày) | `FastDetectWorker`, `FileDetectWorker` |
| `VT_BACKUP_API_KEYS` | VirusTotal (Tùy chọn) | Các key dự phòng ngăn cách bằng dấu phẩy khi gặp `HTTP 429` | `FastDetectWorker`, `FileDetectWorker` |
| `GSB_API_KEY` | Google Safe Browsing | Google Cloud Console → Bật **Safe Browsing API** → Tạo API key (~10.000 truy vấn/ngày) | `FastDetectWorker` |
| `ABUSECH_AUTH_KEY` | abuse.ch | Đăng ký Auth-Key miễn phí tại `auth.abuse.ch` | URLhaus (`FastDetectWorker`), MalwareBazaar (`FileDetectWorker`) |

{{% notice warning %}}
**Tuyệt đối không đưa API key hoặc bí mật vào mã nguồn**, `README.md`, `frontend/js/config.js` hay commit lên Git công khai. Mọi file trong `frontend/` đều có thể xem được trực tiếp trên trình duyệt.
{{% /notice %}}

---

## 3. Công cụ trên Máy Cục bộ (Local Toolchain)

Do các worker backend được viết bằng **Python thuần** (không cần thư viện biên dịch C) và frontend sử dụng **Vanilla HTML/CSS/JS**, nhóm không cần cài đặt Docker, Node.js hay AWS SAM CLI cho codebase hiện tại:

- **Python 3.10+** (tương thích runtime `Python 3.12` của Lambda): Dùng để chạy bộ test `unittest`, công cụ `scan_local.py`, đóng gói `build_zip.py` và chạy web cục bộ qua `python -m http.server 8000`.
- **PowerShell / Terminal & Trình duyệt Web:** Dùng để kiểm thử API (`Invoke-RestMethod`) và giao diện SPA.
- **AWS CLI v2 (Tùy chọn):** Hỗ trợ kiểm tra bảng DynamoDB, hàng đợi SQS hoặc upload gói zip Lambda từ dòng lệnh.

```bash
python --version
```

**Hình 1 - Kiểm tra công cụ cục bộ (`python --version`)**

![Toolchain Verification](/images/5-Workshop/5.2-Prerequisite/toolchain_check.png)

---

## 4. Cơ chế Lấy API Key & Cấu hình AWS SSM

Module `backend/common/api_keys.py` đọc API key theo thứ tự ưu tiên nghiêm ngặt:
1. **Biến môi trường Lambda** (`os.environ`).
2. **AWS SSM Parameter Store** (`SSM_PREFIX`, ví dụ `/phishing`, chỉ đọc một lần khi container khởi động lạnh và cache trong RAM; nếu lỗi sẽ cache trạng thái lỗi trong `120s` theo `FAILURE_TTL_SECONDS`).
3. **Bỏ qua nguồn đó** (trả về chuỗi rỗng → đánh dấu `NO_API_KEY`, làm giảm `confidence`).

### Cách 1: Dùng Biến Môi trường Lambda (Đơn giản)
Thêm trực tiếp trong **Lambda → Configuration → Environment variables** (dán key trần, không dấu ngoặc kép):
- `FastDetectWorker`: `VT_API_KEY`, `GSB_API_KEY`, `ABUSECH_AUTH_KEY`
- `FileDetectWorker`: `VT_API_KEY`, `ABUSECH_AUTH_KEY`

### Cách 2: Dùng AWS SSM Parameter Store (Khuyến nghị)
1. Tại **AWS Systems Manager → Parameter Store** (region `ap-southeast-1`), tạo các parameter tier **Standard**, kiểu **SecureString**: `/phishing/VT_API_KEY`, `/phishing/GSB_API_KEY`, `/phishing/ABUSECH_AUTH_KEY` và `/phishing/VT_BACKUP_API_KEYS` (tùy chọn).
2. Gắn inline IAM policy tên `ReadPhishingKeys` vào role thực thi của hai worker (thay `<ACCOUNT_ID>` bằng mã tài khoản 12 chữ số):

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

3. Đặt biến môi trường `SSM_PREFIX=/phishing` cho cả hai worker và **xóa** các biến chứa key cũ (vì biến môi trường luôn được ưu tiên hơn SSM).

**Hình 2 - Cấu hình Parameter Store trên AWS Systems Manager (`/phishing/*`)**

![SSM Parameter Store](/images/5-Workshop/5.2-Prerequisite/ssm_parameters.png)

---

## Tổng kết Phần 5.2

Sau khi chuẩn bị Python 3.10+, các API key Threat-Intel miễn phí, quyền IAM tối thiểu và cấu hình SSM Parameter Store tại `ap-southeast-1`, hệ thống đã sẵn sàng cho bước thiết kế kiến trúc (`5.3`) và triển khai (`5.4`).
