---
title: "Bản đề xuất"
date: 2026-09-23
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Bản đề xuất: AWS Phishing Detection Engine (Trust Check)

> Bản đề xuất này trình bày bài toán thực tế, mục tiêu, kiến trúc giải pháp đề xuất, kế hoạch triển khai kỹ thuật, lộ trình thực hiện, ước tính ngân sách, đánh giá rủi ro và kết quả kỳ vọng của dự án **AWS Phishing Detection Engine (Trust Check)** nhằm trình mentor phê duyệt trước khi tiến hành xây dựng.

---

## 1. Tóm tắt Đề xuất

Nhóm phát triển đề xuất xây dựng **AWS Phishing Detection Engine (Trust Check)** — một nền tảng an ninh mạng trên nền tảng đám mây giúp người dùng cá nhân và tổ chức nhận diện nguy cơ lừa đảo trực tuyến (Phishing) và mã độc qua ba kênh phổ biến: **Đường link (URL)**, **Nội dung Email** và **Tệp đính kèm (File)**.

Thay vì chỉ trả về kết luận nhị phân thiếu giải thích, hệ thống đề xuất sẽ kết hợp phân tích heuristic kỹ thuật, kiểm tra nội dung/metadata và đối chiếu các dịch vụ Threat Intelligence bên ngoài thông qua một **Scoring Engine** tập trung, trả về **Trust Score (0–100)** kèm mức phân loại (`SAFE`, `SUSPICIOUS`, `DANGEROUS`), mức độ tin cậy (`HIGH`, `MEDIUM`, `LOW`) và lý do giải thích rõ ràng bằng tiếng Việt.

Để tối ưu chi phí vận hành và mở rộng linh hoạt, hệ thống được thiết kế theo kiến trúc **100% Serverless, hướng sự kiện (Event-Driven)** tại region `ap-southeast-1` (Singapore), tích hợp Amazon API Gateway (HTTP API), AWS Lambda (`Python 3.12`, `arm64`), Amazon SQS, Amazon DynamoDB, Amazon S3 và AWS Systems Manager (SSM) Parameter Store.

---

## 2. Vấn đề Đặt ra & Mục tiêu Dự án

### 2.1. Bài toán Thực tế

Các cuộc tấn công phishing ngày càng tinh vi và gây ra rủi ro đánh cắp thông tin đăng nhập, lừa đảo tài chính và phát tán mã độc trên cả ba kênh:
1. **Đường link (URL) giả mạo:** Kẻ tấn công đăng ký tên miền gần giống thương hiệu, lợi dụng ký tự quốc tế Punycode/IDN, tạo chuỗi chuyển hướng HTTP nhiều bước, dựng trang đăng nhập giả trên dịch vụ lưu trữ miễn phí hoặc dùng link rút gọn che giấu địa chỉ thật.
2. **Email lừa đảo kỹ thuật xã hội:** Email giả mạo tên hiển thị hoặc `Reply-To`/`Return-Path`, vi phạm `SPF`/`DKIM`/`DMARC`, kết hợp ngôn ngữ gây áp lực hối thúc bằng tiếng Việt (cả có dấu lẫn không dấu) và tiếng Anh kèm đường link hoặc tệp độc hại.
3. **Tệp đính kèm chứa mã độc:** Kẻ tấn công ngụy trang tệp thực thi bằng đuôi kép hoặc ký tự đảo chiều (`RLO`), nhúng macro VBA/template từ xa trong tài liệu Office, chèn mã chủ động vào PDF hoặc ẩn mã độc trong tệp nén.

Các giải pháp đơn giản hiện nay thường gặp hai hạn chế lớn:
- **Thiếu tính giải thích và minh bạch:** Nhiều công cụ chỉ báo an toàn hoặc nguy hiểm mà không giải thích *dấu hiệu nào* dẫn đến điểm số, cũng như không phân biệt giữa *"đã xác minh sạch"* với *"chưa tra cứu được nguồn ngoài"*.
- **Chi phí duy trì và độ trễ xử lý đồng bộ:** Vận hành server trực 24/7 gây lãng phí khi nhàn rỗi, trong khi xử lý đồng bộ trên một API duy nhất dễ gặp timeout khi gọi nhiều nguồn Threat-Intel hoặc quét tệp dung lượng lớn.

### 2.2. Mục tiêu Dự án

Nhóm hướng đến thiết kế và hiện thực hóa **AWS Phishing Detection Engine** với các mục tiêu trọng tâm:
- **Phát hiện đa kênh:** Hỗ trợ kiểm tra tự động **Link**, **Email** và **File** qua các mô-đun phát hiện chuyên biệt.
- **Trust Score có giải thích:** Cung cấp thang điểm `0–100` đi kèm danh sách lý do tiếng Việt và nhóm tín hiệu trừ điểm minh bạch.
- **Mô hình độ tin cậy trung thực:** Phân tách rạch ròi giữa phân tích kỹ thuật và dữ liệu Threat-Intel bên ngoài (`HIGH` / `MEDIUM` / `LOW`), không biến trạng thái thiếu thông tin thành "an toàn".
- **Xử lý Serverless hướng sự kiện:** Tách luồng tiếp nhận request khỏi luồng phân tích bất đồng bộ qua hai hàng đợi SQS riêng biệt cho Link/Email và File.
- **Tối ưu tài nguyên & An toàn bảo mật:** Áp dụng cơ chế cache để hạn chế quét lặp lại, tích hợp chống SSRF, upload tệp trực tiếp qua S3 Presigned URL, chống XSS trên giao diện và mã hóa khóa bí mật qua SSM Parameter Store.

---

## 3. Giải pháp & Kiến trúc Đề xuất

### 3.1. Tổng quan Giải pháp & Mô hình Chấm điểm

Hệ thống đề xuất ba luồng phân tích chuyên biệt cùng đổ dữ liệu tín hiệu về một Scoring Engine tập trung:
1. **Phát hiện Link (URL):** Kiểm tra cấu trúc URL (HTTPS, địa chỉ IP, TLD rủi ro, giả mạo thương hiệu, Punycode, ký tự `@`, link rút gọn, hosting miễn phí), tuổi tên miền qua RDAP, chuỗi redirect, chứng chỉ SSL, biểu mẫu nhập mật khẩu ở trang đích, kết hợp tra cứu VirusTotal, Google Safe Browsing và URLhaus.
2. **Phát hiện Email:** Đọc kết quả `SPF`/`DKIM`/`DMARC` từ header, phát hiện giả mạo `Reply-To`/`Return-Path`/tên hiển thị, nhận diện cụm từ hối thúc và đòi thông tin nhạy cảm song ngữ (tiếng Việt có dấu/không dấu và tiếng Anh), đồng thời chấm điểm đệ quy từng link và tệp đính kèm.
3. **Phát hiện File:** Tính mã băm SHA-256 và MD5, đối chiếu magic bytes với đuôi tệp, phát hiện đuôi kép và ký tự `RLO`, áp dụng luật mẫu byte, kiểm tra macro/remote template trong Office, mã chủ động trong PDF, tệp thực thi trong file nén, form mật khẩu trong HTML, Shannon Entropy và tra cứu VirusTotal, MalwareBazaar.

Các tín hiệu thu thập được tổng hợp qua một Scoring Engine tập trung (khởi điểm `100` điểm) có giới hạn trừ tối đa theo từng nhóm và trần điểm cho mã độc nghiêm trọng:

| Trust Score | Mức rủi ro (`risk_level`) | Ý nghĩa |
|---|---|---|
| `80 – 100` | `SAFE` | Không phát hiện dấu hiệu giả mạo hoặc mã độc đáng kể. |
| `50 – 79` | `SUSPICIOUS` | Có dấu hiệu rủi ro tiềm ẩn; người dùng cần thận trọng kiểm tra thêm. |
| `0 – 49` | `DANGEROUS` | Phát hiện dấu hiệu lừa đảo hoặc mã độc rõ rệt; cần tránh tương tác. |
| `—` | `SCAN ERROR` | Quá trình phân tích gặp sự cố nên chưa thể đưa ra kết luận tin cậy. |

### 3.2. Kiến trúc Hệ thống Đề xuất

**Hình 1 - Sơ đồ Kiến trúc Serverless Đề xuất của AWS Phishing Detection Engine**

![AWS Phishing Detection Engine Architecture](/images/2-Proposal/architecture.jpg)

Kiến trúc đề xuất gồm sáu tầng Serverless độc lập triển khai tại region `ap-southeast-1`:
- **Tầng Giao diện (Frontend SPA):** Ứng dụng web tĩnh nhẹ (Vanilla HTML, CSS, JavaScript) phục vụ qua Amazon S3 và CloudFront (hoặc chạy cục bộ khi phát triển), đảm nhận gửi yêu cầu và hỏi kết quả định kỳ.
- **Tầng API & Tiếp nhận:** Amazon API Gateway (HTTP API bật CORS) điều hướng `POST /scan` tới `IngestLambda` và `GET /scan/{job_id}` tới `StatusLambda`.
- **Tầng Hàng đợi Bất đồng bộ:** Amazon SQS tách tác vụ nhẹ (`phishing-fast-queue`, visibility 60s) khỏi tác vụ quét file (`phishing-file-queue`, visibility 300s), kết hợp Dead-Letter Queue (`phishing-dlq`).
- **Tầng Worker Phát hiện & Chấm điểm:** Hai hàm AWS Lambda chạy Python 3.12 thuần (`FastDetectWorker` cho Link/Email, `FileDetectWorker` cho File) dùng chung một gói triển khai trên kiến trúc `arm64` Graviton2.
- **Tầng Dữ liệu & Lưu trữ:** Amazon DynamoDB lưu trạng thái job (`PhishingScanJobs`, TTL 7 ngày) và bộ đệm kết quả (`PhishingScanCache`, TTL 24 giờ); Amazon S3 tiếp nhận tệp upload tạm và lưu audit log JSON tùy chọn.
- **Tầng Bảo mật & Bí mật:** AWS IAM phân quyền tối thiểu và AWS SSM Parameter Store (`SecureString`) bảo vệ các API key của VirusTotal, Google Safe Browsing và abuse.ch.

### 3.3. Quy trình Xử lý Bất đồng bộ Đề xuất

1. **Tiếp nhận & Tra cứu Cache:** Người dùng gửi Link, Email hoặc tên File qua `POST /scan`. `IngestLambda` băm nội dung (`SHA-256`) và tra cứu `PhishingScanCache`; nếu có kết quả hợp lệ sẽ trả về ngay.
2. **Khởi tạo Job & Điều phối:** Nếu chưa có cache, `IngestLambda` ghi bản ghi `PENDING` vào `PhishingScanJobs` và đẩy message vào `phishing-fast-queue` (Link/Email) hoặc `phishing-file-queue` (File).
3. **Upload File Trực tiếp (Kênh File):** Đối với quét file, `IngestLambda` cấp S3 Presigned URL có hiệu lực ngắn hạn 5 phút để trình duyệt tải thẳng tệp lên S3 mà không đi qua giới hạn payload của API Gateway/Lambda.
4. **Phân tích & Tra cứu Threat-Intel:** Worker tương ứng chuyển trạng thái sang `PROCESSING`, chạy mô-đun phát hiện tương ứng, đối chiếu các API Threat-Intel (bỏ qua nguồn không khả dụng thay vì đánh dấu sạch) và tính Trust Score qua Scoring Engine.
5. **Lưu Kết quả & Polling:** Worker cập nhật trạng thái `COMPLETED` vào `PhishingScanJobs`, lưu cache 24 giờ cho các kết quả đủ độ tin cậy (không lưu khi `confidence = LOW` hoặc lỗi quét), tùy chọn ghi log JSON lên S3, trong khi Frontend hỏi `GET /scan/{job_id}` mỗi 2 giây để hiển thị kết quả.

---

## 4. Kế hoạch Triển khai Kỹ thuật

### 4.1. Ngăn xếp Công nghệ Đề xuất

| Hạng mục | Công nghệ & Dịch vụ dự kiến |
|---|---|
| **Frontend** | Vanilla HTML5, CSS3, JavaScript SPA (tách mô-đun cấu hình, gọi API, hiển thị giao diện và điều phối) |
| **Cổng API** | Amazon API Gateway (HTTP API bật CORS) |
| **Compute** | AWS Lambda (`Python 3.12`, kiến trúc `arm64` Graviton2, thuần Python) |
| **Xử lý Bất đồng bộ** | Amazon SQS Standard Queue (`phishing-fast-queue`, `phishing-file-queue`, `phishing-dlq`) |
| **Cơ sở dữ liệu & Lưu trữ** | Amazon DynamoDB (Provisioned `5 RCU / 5 WCU` + TTL), Amazon S3 (Presigned URL + Lifecycle) |
| **Bảo mật & Bí mật** | AWS IAM (least privilege), AWS SSM Parameter Store (`SecureString`), Anti-SSRF |
| **Nguồn Threat-Intel** | VirusTotal, Google Safe Browsing (Lookup v4), URLhaus & MalwareBazaar (abuse.ch), RDAP |
| **Kiểm thử & Công cụ** | Python `unittest` (offline), công cụ kiểm thử CLI cục bộ, AWS Console, Git/GitHub |

### 4.2. Các Giai đoạn Thực hiện

1. **Giai đoạn 1 — Thiết kế Kiến trúc & Dựng Hạ tầng AWS:** Chốt đặc tả API, thiết kế bảng DynamoDB (`PhishingScanJobs`, `PhishingScanCache`), khởi tạo SQS queues kèm DLQ, cấu hình S3 buckets với Lifecycle Rules, thiết lập IAM policy tối thiểu và SSM Parameter Store.
2. **Giai đoạn 2 — Phát triển Backend, Detectors & Scoring Engine:** Xây dựng `IngestLambda` và `StatusLambda`, lập trình các mô-đun phát hiện Link/Email/File tách biệt cùng Scoring Engine tập trung, tích hợp các nguồn Threat-Intel có quản lý ngân sách thời gian và cơ chế Anti-SSRF.
3. **Giai đoạn 3 — Phát triển Frontend SPA, Kiểm thử & Triển khai:** Hoàn thiện giao diện web chống XSS, xây dựng bộ unit test offline (`unittest`) và công cụ CLI kiểm thử cục bộ, đóng gói triển khai các Lambda worker và kiểm thử đầu-cuối trên AWS.

---

## 5. Lộ trình Triển khai & Các mốc Thời gian

Dự án được lên kế hoạch thực hiện trong khung thời gian từ **14/09/2026 đến 30/11/2026** (mốc nộp project vào ngày **30/11/2026**), nằm trong kỳ thực tập **First Cloud AI Journey (FCAJ) – Workforce Bootcamp 2026** (**14/09/2026 – 14/12/2026**):

| Giai đoạn | Thời gian | Hoạt động & Sản phẩm bàn giao chính |
|---|---|---|
| **Giai đoạn 1** | `14/09/2026 – 13/10/2026` | Khảo sát bài toán, chốt tiêu chí phát hiện đa kênh, thiết kế kiến trúc Serverless 6 tầng và khởi tạo các dịch vụ nền tảng trên AWS (API Gateway, SQS, DynamoDB, S3, IAM/SSM). |
| **Giai đoạn 2** | `14/10/2026 – 13/11/2026` | Lập trình `IngestLambda`, `StatusLambda`, các mô-đun phát hiện Link/Email/File và Scoring Engine tập trung; tích hợp VirusTotal, Google Safe Browsing, URLhaus, MalwareBazaar và RDAP. |
| **Giai đoạn 3** | `14/11/2026 – 30/11/2026` | Hoàn thiện Frontend SPA, chạy bộ kiểm thử offline (`unittest`, CLI cục bộ), đóng gói triển khai worker lên AWS Lambda, kiểm chứng đầu-cuối trên AWS, hoàn thiện tài liệu và nộp project (`30/11/2026`). |

---

## 6. Ước tính Ngân sách

Dự án sử dụng các dịch vụ AWS được quản lý với mô hình tính phí theo mức độ sử dụng. Chi phí hạ tầng thực tế phụ thuộc vào cấu hình dịch vụ, mức tiêu thụ tài nguyên, khu vực triển khai và khối lượng yêu cầu quét.

Để lập kế hoạch ngân sách, nhóm sử dụng mức ước tính sơ bộ khoảng **7,68 USD mỗi tháng** cho khối lượng giả định **10.000 yêu cầu quét/tháng** tại khu vực **Asia Pacific (Singapore, `ap-southeast-1`)**. Mức ước tính này được tính **trước khi** áp dụng các ưu đãi **AWS Free Tier** hoặc tín dụng khuyến mại nếu đủ điều kiện, và không phải mức phí cố định bắt buộc hàng tháng.

Các yếu tố chi phí chính và định hướng tối ưu bao gồm:
- **Amazon API Gateway:** Số lượng request (chọn **HTTP API** thay cho REST API để tiết kiệm ~70% chi phí cổng API).
- **AWS Lambda:** Số lượt gọi, cấu hình bộ nhớ và thời gian thực thi (chạy `Python 3.12` trên **`arm64` Graviton2** giúp tiết kiệm ~20% chi phí compute).
- **Amazon SQS:** Xử lý thông điệp trên `phishing-fast-queue`, `phishing-file-queue` và `phishing-dlq`.
- **Amazon DynamoDB:** Năng lực đọc/ghi và lưu trữ (dùng Provisioned `5 RCU / 5 WCU` kết hợp TTL và cache 24 giờ để giảm truy vấn lặp lại).
- **Amazon S3:** Lưu trữ tệp upload tạm, yêu cầu Presigned URL và audit log (kèm Lifecycle tự xóa sau 1–7 ngày).
- **Amazon CloudWatch:** Ghi log và giám sát hoạt động của các hàm Lambda.
- **Nguồn Threat-Intel ngoài:** VirusTotal, Google Safe Browsing, URLhaus, MalwareBazaar và RDAP (sử dụng gói API miễn phí).

Chi phí thực tế sẽ được theo dõi và đối chiếu qua **AWS Pricing Calculator**, **AWS Billing and Cost Management** và **AWS Cost Explorer** trong suốt quá trình phát triển và kiểm thử.

---

## 7. Đánh giá Rủi ro & Giải pháp Giảm thiểu

| Rủi ro Nhận diện | Ảnh hưởng Tiềm ẩn | Biện pháp Giảm thiểu Dự kiến |
|---|---|---|
| **Giới hạn Rate Limit của API ngoài (VirusTotal Free)** | Gặp lỗi `HTTP 429` khi vượt ngưỡng 4 lượt/phút, 500 lượt/ngày. | Đặt `reserved concurrency` thấp cho worker, hỗ trợ API key dự phòng và dùng DynamoDB cache 24 giờ. |
| **Thiếu API Key hoặc Dịch vụ ngoài Gián đoạn** | Thiếu dữ liệu uy tín dễ gây nhận định sai là an toàn nếu xử lý thiếu chặt chẽ. | Đánh dấu rõ nguồn không khả dụng, hạ `confidence` xuống `LOW`, kèm cảnh báo và chặn ghi cache cho kết quả `LOW` hoặc lỗi quét. |
| **Tấn công SSRF qua URL Người dùng gửi** | Worker có nguy cơ bị lợi dụng truy vấn mạng nội bộ hoặc metadata endpoint. | Tích hợp kiểm soát Anti-SSRF chặt chẽ ở tầng mạng (chặn IP nội bộ/loopback, chỉ mở cổng `80/443/8080/8443`, kết nối thẳng IP đã kiểm tra chống DNS rebinding). |
| **Lambda Timeout với Trang chậm hoặc File lớn** | Tác vụ bị ngắt giữa chừng khiến job kẹt ở trạng thái `PROCESSING`. | Tách `phishing-fast-queue` (60s) và `phishing-file-queue` (300s), chừa khoảng thời gian an toàn trước timeout để kịp lưu kết quả và gắn `phishing-dlq`. |
| **Truy cập Trái phép vào Tệp Upload** | Rò rỉ tệp người dùng hoặc thông tin xác thực AWS. | Dùng S3 Presigned URL ngắn hạn 5 phút, giới hạn quyền bucket, xóa tệp tạm ngay sau khi quét và bật S3 Lifecycle xóa sau 1–7 ngày. |
| **Tấn công XSS qua Dữ liệu Hiển thị** | Thực thi mã độc trên trình duyệt khi hiển thị chuỗi URL/email độc hại. | Bắt buộc render dữ liệu động bằng phương thức gán văn bản an toàn (không chèn HTML thô) và kiểm tra hợp lệ đầu vào ở cả client lẫn backend. |

---

## 8. Kết quả Kỳ vọng

Sau khi được mentor phê duyệt và hoàn thành đúng tiến độ vào ngày **30/11/2026**, nhóm kỳ vọng bàn giao:
1. **Nền tảng Web Phát hiện Phishing Đa kênh Hoàn chỉnh:** Hỗ trợ kiểm tra Link, Email và File bất đồng bộ qua giao diện tiếng Việt trực quan và HTTP API.
2. **Động cơ Chấm điểm Trust Score Minh bạch:** Cung cấp thang điểm `0–100` kèm giải thích tiếng Việt, giới hạn trừ theo nhóm và mức độ tin cậy trung thực.
3. **Kiến trúc AWS Serverless Mô-đun:** Chứng minh khả năng phối hợp API Gateway HTTP API, Lambda (`arm64`), SQS + DLQ, DynamoDB với TTL caching, S3 Presigned URL và SSM Parameter Store.
4. **Hệ thống Dễ Kiểm thử & Bảo trì:** Mã nguồn Python thuần tách biệt rõ các mô-đun phát hiện và Scoring Engine, đi kèm bộ unit test offline (`unittest`) và công cụ kiểm thử CLI cục bộ.
