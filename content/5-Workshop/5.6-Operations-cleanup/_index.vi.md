---
title: "Vận hành & Dọn dẹp"
date: 2026-11-27
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# Phần 5.6 - Vận hành, Dọn dẹp Tài nguyên & Đánh giá Kiến trúc

Phần cuối cùng trình bày danh mục kiểm tra tiêu hủy tài nguyên để tránh phát sinh chi phí AWS ngoài ý muốn, tổng kết chiến lược tối ưu Free Tier cùng các bài học kỹ thuật và định hướng phát triển tiếp theo cho **AWS Phishing Detection Engine**.

---

## 1. Danh mục Kiểm tra Dọn dẹp Tài nguyên AWS

Do các thành phần AWS hiện tại (`IngestLambda`, `StatusLambda`, `FastDetectWorker`, `FileDetectWorker`, API Gateway, SQS, DynamoDB, S3, SSM) được khởi tạo và cập nhật thủ công qua AWS Console / file ZIP (chưa dùng stack SAM hoặc Terraform), khi ngừng sử dụng hệ thống cần dọn dẹp theo đúng trình tự sau:

1. **Amazon API Gateway:** Xóa HTTP API endpoint (`kp3je8ijff`) để ngắt toàn bộ lưu lượng truy cập công khai.
2. **AWS Lambda Functions:** Xóa `IngestLambda`, `StatusLambda`, `FastDetectWorker` và `FileDetectWorker` (kèm các SQS event source mapping).
3. **Amazon SQS Queues:** Làm rỗng (Purge) và xóa `phishing-fast-queue`, `phishing-file-queue` và `phishing-dlq`.
4. **Amazon DynamoDB Tables:** Xóa bảng `PhishingScanJobs` và `PhishingScanCache` (sao lưu dữ liệu cần thiết trước nếu có).
5. **Amazon S3 Buckets:** Xóa toàn bộ object bên trong `RAW_BUCKET` và `REPORTS_BUCKET`, sau đó xóa cả hai bucket (cùng bucket chứa frontend tĩnh nếu có tạo).
6. **AWS SSM Parameter Store & IAM:** Xóa các parameter `/phishing/VT_API_KEY`, `/phishing/GSB_API_KEY`, `/phishing/ABUSECH_AUTH_KEY`, `/phishing/VT_BACKUP_API_KEYS`, cùng các IAM execution role và inline policy `ReadPhishingKeys`.
7. **Amazon CloudWatch Log Groups:** Xóa `/aws/lambda/IngestLambda`, `/aws/lambda/StatusLambda`, `/aws/lambda/FastDetectWorker` và `/aws/lambda/FileDetectWorker` để tránh tích lũy phí lưu trữ log.

---

## 2. Chiến lược Chi phí & Tối ưu AWS Free Tier

Kiến trúc được thiết kế nhằm giữ chi phí vận hành ở mức **~0 USD/tháng** trong phạm vi AWS Free Tier cho đồ án và thử nghiệm:

| Thành phần | Lựa chọn Cấu hình & Tối ưu | Hạn mức Free Tier / Chi phí |
|---|---|---|
| **Amazon API Gateway** | Chọn **HTTP API** thay cho REST API | Rẻ hơn ~70% so với REST API; miễn phí 1 triệu request/tháng (12 tháng đầu) |
| **AWS Lambda** | `Python 3.12` trên **`arm64` (Graviton2)** | Tiết kiệm ~20% so với x86_64; miễn phí 1 triệu request + 400.000 GB-giây/tháng (Always Free) |
| **Amazon SQS** | Standard Queue + DLQ (Batch size `1`) | Miễn phí 1 triệu request/tháng (Always Free) |
| **Amazon DynamoDB** | **Provisioned `5 RCU / 5 WCU`** + TTL (24h / 7 ngày) | Nằm gọn trong 25 RCU / 25 WCU + 25 GB Always Free |
| **Amazon S3** | Upload trực tiếp qua Presigned URL + Lifecycle 1–7 ngày | Lưu lượng lưu trữ rất nhỏ; 5 GB Standard Free Tier (12 tháng đầu) |
| **AWS SSM Parameter Store** | Tier **Standard** kiểu `SecureString` | Không tính phí lưu trữ cho Standard parameter |
| **Nguồn Threat Intel ngoài** | VirusTotal, GSB, URLhaus, MalwareBazaar, RDAP | Gói miễn phí (VirusTotal giới hạn 4 lượt/phút, 500 lượt/ngày) |

---

## 3. Tổng kết Kiến trúc & Bài học Kinh nghiệm

1. **Tách Detector khỏi Scoring giúp tinh chỉnh nhanh:** Việc cô lập khâu phát hiện tín hiệu (`detectors/`) khỏi trọng số và câu giải thích tiếng Việt (`common/scoring.py`) giúp nhóm dễ dàng điều chỉnh độ nhạy luật và viết unit test mà không làm xáo trộn logic phân tích.
2. **"Không hỏi được" không đồng nghĩa "An toàn":** Coi các trường hợp thiếu API key hoặc quá hạn mức là mức tin cậy `LOW` — đồng thời từ chối ghi cache cho kết quả `LOW` hay `SCAN ERROR` — giúp tránh tạo cảm giác an toàn giả tạo khi dịch vụ ngoài gián đoạn.
3. **Bảo mật Đa lớp cho Serverless Fetch:** Khi Lambda truy cập URL do người dùng gửi lên, bắt buộc phải có lớp chống SSRF (`common/net.py`) và dự phòng thời gian xử lý (`SAFETY_MARGIN_SECONDS = 6.0`) để tránh lộ mạng nội bộ hoặc lỗi timeout giữa chừng.

---

## 4. Hướng Phát triển Tương lai

- **Sửa lỗi Serialize `Decimal` ở `IngestLambda`:** Bổ sung `default=str` vào `json.dumps` tại nhánh đọc cache của `backend/ingest_lambda.py` để tránh lỗi HTTP 500 khi quét lại cùng một link/email trong vòng 24 giờ.
- **Đóng gói Container Image cho Quét Mã độc Chuyên sâu:** Triển khai `FileDetectWorker` dưới dạng Lambda Container Image tích hợp **ClamAV** (`clamscan`) kèm cơ sở dữ liệu chữ ký và thư viện **`yara-python`** thật thay cho `YARA-lite`.
- **Nâng cấp NLP & Định dạng Tệp:** Thay thế `analyze_text` dạng rule-based bằng mô hình ML hoặc Amazon Comprehend, tích hợp Public Suffix List đầy đủ và hỗ trợ giải nén quét tệp `.rar`/`.7z`.
- **Xuất Báo cáo PDF & Hạ tầng dạng Mã (IaC):** Bổ sung tính năng xuất báo cáo PDF (hiện chưa có trong mã V2.0) và chuẩn hóa toàn bộ hạ tầng bằng **AWS SAM** hoặc **Terraform** kết hợp CI/CD.

---

## Tổng kết Phần 5.6

Tuân thủ danh mục dọn dẹp 7 bước giúp đảm bảo không tồn dư chi phí AWS, trong khi các quyết định tối ưu Free Tier và lộ trình nâng cấp rõ ràng tạo tiền đề vững chắc để phát triển **AWS Phishing Detection Engine** lên quy mô vận hành thực tế.
