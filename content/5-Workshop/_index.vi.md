---
title: "Workshop"
date: 2026-11-27
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# AWS Phishing Detection Engine

#### Tổng quan

**AWS Phishing Detection Engine** là hệ thống phát hiện và cảnh báo tấn công giả mạo (Phishing) và mã độc đa kênh do nhóm phát triển xây dựng hoàn toàn trên kiến trúc **100% Serverless** hướng sự kiện (Event-driven) trên nền tảng Amazon Web Services (AWS). Hệ thống được thiết kế tối ưu để nằm gọn trong **AWS Free Tier** (chi phí vận hành xấp xỉ $0/tháng ở mức tải thử nghiệm), hỗ trợ phân tích **Đường link (URL)**, **Nội dung Email** và **Tệp đính kèm (File)**, trả về **Trust Score (0–100)** kèm lý do giải thích rõ ràng bằng tiếng Việt.

Hệ thống xử lý 3 kênh kiểm tra chính:
1. **Phân tích Link (URL):** Đánh giá tuổi tên miền (RDAP), chuỗi chuyển hướng (redirect), chứng chỉ SSL, giả mạo thương hiệu, từ khóa nhạy cảm, Punycode/địa chỉ IP, đồng thời tra cứu nguồn uy tín bên ngoài (VirusTotal, Google Safe Browsing, URLhaus).
2. **Phân tích Email:** Đọc kết quả xác thực `SPF`/`DKIM`/`DMARC` từ header, phát hiện giả mạo `Reply-To`/`Return-Path`/tên hiển thị, nhận diện cụm từ hối thúc và đòi thông tin nhạy cảm song ngữ (tiếng Việt có dấu, không dấu và tiếng Anh), và chấm điểm đệ quy từng link/tệp đính kèm bên trong.
3. **Phân tích File:** Kiểm tra hash SHA-256/MD5, đuôi kép giả mạo, ký tự đảo chiều RLO, sai lệch magic bytes, luật chữ ký `YARA-lite`, macro/remote template trong Office, mã chủ động trong PDF, tệp thực thi trong file nén, form mật khẩu trong HTML, Shannon Entropy và tra cứu VirusTotal, MalwareBazaar.

---

#### Đặc điểm Kỹ thuật Nổi bật

- **Kiến trúc 100% Serverless & Tối ưu Free Tier:** Kết hợp Amazon API Gateway (HTTP API), AWS Lambda (`Python 3.12`, `arm64` Graviton2), Amazon SQS (Standard + DLQ), Amazon DynamoDB (Provisioned `5 RCU / 5 WCU` + TTL) và Amazon S3 (Presigned URL + Lifecycle rules).
- **Tách biệt Detector và Scoring Engine:** Các detector (`backend/detectors/`) chỉ phát hiện tín hiệu `Finding`, còn toàn bộ trọng số, mức trừ trần theo nhóm (`CATEGORY_CAPS`), trần điểm nghiêm trọng và câu lý do tiếng Việt (`reasons`) được tập trung tại `backend/common/scoring.py`.
- **Upload File Trực tiếp qua S3 Presigned URL:** Tệp tin được trình duyệt tải thẳng lên S3 thông qua Presigned URL có hiệu lực 5 phút, tránh giới hạn payload của API Gateway trước khi `FileDetectWorker` xử lý bất đồng bộ.
- **Thiết kế An toàn Bảo mật:** Tích hợp cơ chế Anti-SSRF (`backend/common/net.py`), quản lý ngân sách thời gian Lambda, chống XSS ở Frontend (`textContent`) và quản lý API key mã hóa qua AWS SSM Parameter Store (`SecureString`).
- **Kiểm thử Offline Độc lập:** Hỗ trợ công cụ dòng lệnh cục bộ (`scan_local.py`) cùng bộ `113` unit test (`unittest`) chạy hoàn toàn offline không cần AWS hay internet.

---

#### Nội dung Báo cáo

1. [Tổng quan Workshop](5.1-workshop-overview/)
2. [Yêu cầu & Chuẩn bị Môi trường](5.2-prerequisite/)
3. [Kiến trúc & Thiết kế Kỹ thuật](5.3-architecture-design/)
4. [Chiến lược Triển khai & Demo Thực tế](5.4-deployment-strategy/)
5. [Kiểm thử & Đảm bảo Chất lượng](5.5-quality-assurance/)
6. [Vận hành, Dọn dẹp & Đánh giá Kiến trúc](5.6-operations-cleanup/)
