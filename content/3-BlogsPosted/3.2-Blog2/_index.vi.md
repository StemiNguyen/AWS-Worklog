---
title: "Blog 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Blog 2 – Tự Động Hóa Kiểm Thử Xâm Nhập (Penetration Testing) Trong Mọi Lần Triển Khai CI/CD Với AWS Continuum

## Giới thiệu

Trong quá trình tìm hiểu về DevSecOps và các giải pháp bảo mật tự động trên đám mây, mình đã nghiên cứu tài liệu hướng dẫn và bài viết kỹ thuật từ **AWS Security Blog** về **AWS Continuum** (trước đây là AWS Security Agent). Đây là một giải pháp đột phá sử dụng các AI Agent để tự động hóa việc kiểm thử xâm nhập (penetration testing) và xác thực các lỗ hổng có thể bị khai thác thực tế trên ứng dụng đang chạy.

Mục tiêu của bài blog này là tìm hiểu cách chuyển đổi quy trình pentest truyền thống (vốn định kỳ, tốn nhiều thời gian và chi phí) thành một cổng kiểm soát bảo mật (security gate) tự động ngay trong pipeline CI/CD trước khi đưa mã nguồn lên môi trường Production, đồng thời chia sẻ các kiến thức này đến cộng đồng AWS Study Group.

## Quá trình thực hiện

Để hoàn thành bài viết, mình đã thực hiện các bước nghiên cứu sau:

- Đọc kỹ tài liệu User Guide chính thức của AWS Security Agent / AWS Continuum về quy trình thiết lập một bài kiểm thử xâm nhập.
- Nghiên cứu bài viết kỹ thuật trên AWS Security Blog về mô hình kiểm thử theo từng lần deploy (*"Penetration testing every deployment with AWS Continuum"*).
- Phân tích cơ chế giới hạn phạm vi kiểm thử theo commit thay đổi (*change-scoped testing*) so với kiểm thử toàn bộ ứng dụng.
- Tìm hiểu quy trình xác thực không dùng khóa tĩnh (keyless authentication) qua OpenID Connect (OIDC) giữa các nền tảng CI/CD (GitHub Actions, GitLab CI/CD) và AWS STS.
- Khảo sát các bước cấu hình thực tế: kiểm tra tính hợp lệ của domain, cấp quyền qua IAM role, kết nối VPC nội bộ, giả lập thông tin đăng nhập và thiết lập ngân sách task-hours.
- Tổng hợp, hệ thống hóa kiến thức và biên soạn lại bài viết dưới góc nhìn thực hành kỹ thuật.

## Nội dung chính của bài viết

Trong bài blog, các nội dung trọng tâm được chia sẻ bao gồm:

- **Sự chuyển dịch từ kiểm thử định kỳ sang Continuous Pentesting:** Khác với các công cụ SAST/DAST chỉ cảnh báo theo mẫu quy tắc, AWS Continuum sử dụng AI Agent để mô phỏng hành vi tấn công thực tế và xác minh tính khả thi của lỗ hổng.
- **Cơ chế kiểm thử theo phạm vi thay đổi (Change Scoping):** Thay vì quét toàn bộ ứng dụng mỗi lần chạy, Continuum xác định khoảng commit (giữa `base commit` đã được thông qua và `head commit` mới) để chỉ kiểm thử những thay đổi mới, giúp giảm chi phí và thời gian chạy trong pipeline.
- **Quy trình 5 bước cấu hình Penetration Test:**
  - *Penetration test details:* Chọn phạm vi (Web application hoặc Generative AI application), khai báo URL mục tiêu đã xác minh và cấu hình custom headers.
  - *VPC Resources:* Kết nối an toàn vào các ứng dụng nội bộ thông qua Subnets và Security Groups.
  - *Credentials & AI Login Prompt:* Cung cấp tài khoản thử nghiệm kèm hướng dẫn ngôn ngữ tự nhiên (prompt) để AI Agent tự đăng nhập vào hệ thống.
  - *Network Configuration:* Phân loại các miền mạng rõ ràng (`Target`, `Accessible`, `Out of scope`) nhằm tránh việc AI tấn công nhầm vào các dịch vụ bên thứ ba hoặc các thao tác nhạy cảm.
  - *Additional Configuration:* Đính kèm tài liệu kiến trúc, API Swagger, kho mã nguồn GitHub, giới hạn giờ hoạt động (`Max task hours`) và cơ chế tự động dọn dẹp tài nguyên (Resource cleanup).
- **Mô hình kiến trúc Gate CI/CD (GitHub Actions ví dụ):** Triển khai topology gồm 3 job: Deploy lên Staging -> Chạy kiểm thử tự động với Continuum qua OIDC -> Tự động chặn hoặc cho phép thăng cấp (promote) lên Production dựa trên ngưỡng nghiêm trọng (`severity-threshold`).
- **Chiến lược triển khai an toàn:** Áp dụng chế độ chỉ báo cáo (`report-only mode`) trong các giai đoạn đầu, quản lý điểm mốc `baseline marker`, và kích hoạt `fail-on-infrastructure-error` khi đã đưa vào vận hành chính thức.

## Kiến thức và kỹ năng đạt được

Thông qua việc nghiên cứu chủ đề này, mình đã:

- Nắm vững tư duy tích hợp kiểm thử bảo mật nâng cao vào quy trình phân phối phần mềm liên tục (CI/CD pipeline).
- Hiểu cách các AI Agent phân tích ngữ cảnh ứng dụng, tự động lập kế hoạch và thực thi kịch bản tấn công có kiểm soát.
- Nâng cao kỹ năng thiết kế bảo mật định danh với IAM OIDC, loại bỏ rủi ro rò rỉ AWS credentials dài hạn trong runner CI/CD.
- Nắm rõ cách quản lý phạm vi mạng, tối ưu hóa chi phí task-hours và đảm bảo kiểm thử an toàn trên các môi trường staging.
- Hoàn thiện kỹ năng đọc tài liệu chuyên sâu của AWS và truyền tải kiến thức kỹ thuật phức tạp thành quy trình thực hành dễ hiểu.

## Kết quả đạt được

Sau khi hoàn thành bài viết, nội dung đã được chia sẻ tới cộng đồng **AWS Study Group** nhằm cung cấp một góc nhìn mới về việc ứng dụng Generative AI và tự động hóa trong an toàn thông tin đám mây.

Việc tìm hiểu sâu về AWS Continuum không chỉ giúp mình mở rộng tư duy bảo mật ứng dụng mà còn là hành trang quý giá để áp dụng vào các dự án thực tế, các quy trình DevSecOps tiêu chuẩn doanh nghiệp, cũng như chuẩn bị cho các kỳ thi chứng chỉ chuyên ngành bảo mật của AWS.

## Hình ảnh
![AWS Continuum CI/CD Gate Architecture](/images/3-BlogsPosted/blog2.png)

## Tài liệu tham khảo
- AWS Documentation (Create a penetration test - AWS Continuum):
  https://docs.aws.amazon.com/securityagent/latest/userguide/perform-penetration-test.html

- AWS Security Blog (Penetration testing every deployment with AWS Continuum):
  https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum/