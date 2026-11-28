---
title: "Blog 3"
date: 2026-11-04
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Blog 3 – Khi AI Trở Thành "Điều Tra Viên" An Ninh Mạng: Tìm Hiểu Amazon GuardDuty Investigation Agent

## Giới thiệu

Trong quá trình tìm hiểu về Cloud Security và ứng dụng AI trong vận hành an ninh mạng, mình đã nghiên cứu bài viết giới thiệu từ **AWS Security Blog** về **Amazon GuardDuty Investigation Agent** (ra mắt ngày 20/07/2026). Trước đây, mình từng nghĩ khi hệ thống bảo mật phát hiện hoạt động đáng ngờ và gửi cảnh báo, công việc tiếp theo chỉ đơn giản là kiểm tra xem cảnh báo đó có nguy hiểm hay không. Nhưng thực tế, một cảnh báo chỉ là điểm khởi đầu—Security Analyst thường phải mất hàng giờ để kiểm tra log, đối chiếu sự kiện và xác định tài nguyên bị ảnh hưởng trên nhiều AWS account.

Mục tiêu của bài blog này là tìm hiểu cách AWS tích hợp AI Agent trực tiếp vào GuardDuty để tự động hóa quá trình thu thập bằng chứng, liên kết cảnh báo và đưa ra đánh giá rủi ro có cấu trúc—giúp rút ngắn thời gian điều tra từ hàng giờ xuống còn vài phút—đồng thời chia sẻ những kiến thức thực tế này tới cộng đồng AWS Study Group.

## Quá trình thực hiện

Để hoàn thành bài viết, mình đã thực hiện các bước nghiên cứu sau:

- Đọc bài viết chính thức trên AWS Security Blog và tài liệu Amazon GuardDuty User Guide về tính năng Investigation Agent.
- Hệ thống hóa các khái niệm nền tảng trong phát hiện mối đe dọa trên đám mây: Amazon GuardDuty, Security Finding, AI Agent, Threat Investigation và framework MITRE ATT&CK.
- Phân tích quy trình điều tra tự động 4 bước và làm rõ sự khác biệt quan trọng giữa hai chỉ số **Risk Level** và **Confidence**.
- Nghiên cứu ví dụ thực tế về báo cáo điều tra một worker node Amazon EKS bị xâm nhập để hiểu cách AI tổng hợp nhiều tín hiệu tấn công.
- Tìm hiểu cách tích hợp Investigation Agent vào quy trình giám sát tự động qua EventBridge, AWS Lambda và SIEM, cùng các lưu ý về phân quyền IAM và xử lý dữ liệu đa vùng.
- Tổng hợp và biên soạn lại nội dung theo góc nhìn của một sinh viên đang học tập và nghiên cứu về bảo mật trên AWS.

## Nội dung chính của bài viết

Trong bài blog, các nội dung trọng tâm được chia sẻ bao gồm:

- **Bài toán thực tế & Các khái niệm cốt lõi:** Một cảnh báo GuardDuty đơn lẻ (như IAM credential đăng nhập từ vị trí lạ) chưa đủ để kết luận chắc chắn về một cuộc tấn công. Investigation Agent giải quyết bài toán quá tải cảnh báo bằng cách tự động thu thập bối cảnh và ánh xạ hành vi đáng ngờ theo framework **MITRE ATT&CK**.
- **Quy trình 4 bước AI Agent điều tra cảnh báo:**
  - *Bước 1 – Xác định phạm vi điều tra:* Khởi tạo qua AWS Management Console, CLI, API hoặc SDK theo một GuardDuty Finding ID cụ thể, một AWS account hoặc toàn bộ tổ chức (AWS Organization), hỗ trợ thêm ngữ cảnh ngôn ngữ tự nhiên qua `--trigger-prompt` (tối đa 2.048 ký tự).
  - *Bước 2 – Thu thập và liên kết bằng chứng:* Thay vì xem xét từng cảnh báo rời rạc, Agent đối chiếu các GuardDuty findings liên quan, lịch sử API call và trạng thái tài nguyên để xây dựng bức tranh tổng thể.
  - *Bước 3 – Đánh giá mối đe dọa:* Trả về báo cáo có cấu trúc gồm **Risk Level** (`Info`, `Low`, `Medium`, `High`, `Critical`), **Confidence** (`Unknown`, `Low`, `Medium`, `High`), **Summary** (tóm tắt phát hiện), **MITRE ATT&CK Mapping** và **Resource Mapping**.
  - *Bước 4 – Đề xuất hướng xử lý:* Đưa ra các hành động khắc phục được sắp xếp theo mức độ ưu tiên, kèm theo các câu lệnh AWS CLI cụ thể để hỗ trợ xử lý nhanh.
- **Điểm đáng chú ý – Phân biệt Risk Level và Confidence:** Hiểu rõ **Risk Level** phản ánh mức độ nghiêm trọng của mối đe dọa, trong khi **Confidence** thể hiện độ tin cậy của kết luận dựa trên bằng chứng hiện có. Chẳng hạn, cảnh báo `Risk: High | Confidence: Low` cho thấy tác động tiềm ẩn lớn nhưng bằng chứng chưa đủ mạnh, cần Security Analyst kiểm tra thêm trước khi hành động.
- **Ví dụ thực tế & 3 bước trải nghiệm:** Phân tích báo cáo mẫu trên Amazon EKS (phát hiện root reverse shell, truy cập Docker socket và ~500 tín hiệu runtime với mức đánh giá `Risk Level: Critical | Confidence: High`), cùng 3 bước bật tính năng, khởi tạo điều tra (khoảng 2–5 phút cho phạm vi tài khoản và 10–12 phút cho một finding ở giai đoạn preview) và đọc báo cáo kết quả.
- **Tích hợp vào Security Workflow tự động:** Xây dựng luồng xử lý tự động theo kiến trúc `GuardDuty -> EventBridge -> AWS Lambda -> Investigation Agent -> SIEM` để phân loại và đẩy các sự cố nghiêm trọng vào hàng đợi ưu tiên.
- **Những lưu ý quan trọng khi áp dụng:** Luôn cần con người kiểm chứng trước các quyết định nhạy cảm (khóa tài khoản, cô lập tài nguyên); cấu hình đúng quyền IAM (`guardduty:CreateInvestigation`, `guardduty:GetInvestigation`, `guardduty:ListInvestigations`); lưu ý cơ chế Cross-Region Inference đối với vị trí xử lý dữ liệu; và kiểm tra giới hạn Public Preview (hỗ trợ tại 10 Regions, miễn phí tối đa 10 cuộc điều tra/tài khoản/ngày và 100 cuộc trong suốt giai đoạn preview).

## Kiến thức và kỹ năng đạt được

Thông qua quá trình nghiên cứu và viết bài, mình đã:

- Hiểu rõ rằng phát hiện mối đe dọa chỉ là bước đầu tiên; giá trị cốt lõi của điều tra sự cố nằm ở khả năng liên kết nguyên nhân và đánh giá mức độ ảnh hưởng.
- Nắm được cách AI Agent giúp giảm tải công việc đối chiếu log lặp lại, giúp Security Analyst tập trung vào việc xác minh kết quả và ra quyết định ứng phó.
- Rèn luyện tư duy phân tích cảnh báo chính xác thông qua việc kết hợp cả mức độ rủi ro (`Risk Level`) lẫn độ tin cậy bằng chứng (`Confidence`).
- Nâng cao kiến thức thiết kế quy trình SecOps tự động hóa trên AWS gắn liền với quản trị phân quyền IAM và giám sát của con người.

## Kết quả đạt được

Sau khi hoàn thành, bài viết đã được chia sẻ tới cộng đồng **AWS Study Group** nhằm mang đến một góc nhìn thực tế về cách ứng dụng AI trong an ninh mạng hiện đại: không chỉ dừng ở việc phát hiện bất thường mà còn hỗ trợ con người hiểu rõ bản chất sự cố và ưu tiên phương án xử lý.

Trải nghiệm nghiên cứu về Amazon GuardDuty Investigation Agent giúp mình củng cố nền tảng tư duy về Cloud Security, thấy rõ vai trò bổ trợ đắc lực của tự động hóa và AI đối với con người, đồng thời là hành trang hữu ích cho các dự án thực tế và các chứng chỉ bảo mật AWS trong tương lai.

## Hình ảnh
![Amazon GuardDuty Investigation Agent](/images/3-BlogsPosted/blog3.jpg)

## Tài liệu tham khảo
- AWS Security Blog (Introducing the Amazon GuardDuty investigation agent: on-demand AI-powered threat assessment):
  https://aws.amazon.com/blogs/security/introducing-the-amazon-guardduty-investigation-agent-on-demand-ai-powered-threat-assessment/

- Amazon GuardDuty User Guide:
  https://docs.aws.amazon.com/guardduty/