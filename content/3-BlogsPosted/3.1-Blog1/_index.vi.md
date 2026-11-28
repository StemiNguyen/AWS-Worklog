---
title: "Blog 1"
date: 2026-10-23
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Blog 1 – Tìm Hiểu và Giảm Thiểu Lỗ Hổng PHP2Shell RCE (CVE-2026-109618 & CVE-2026-109619) Trong AWS WAF

## Giới thiệu

Trong quá trình nghiên cứu và tìm hiểu về bảo mật đám mây, mình đã tổng hợp và nghiên cứu hai bài viết quan trọng từ **AWS Security Blog** liên quan đến các lỗ hổng thực thi mã từ xa (RCE) nghiêm trọng trong PHP core runtime mang tên **PHP2Shell** (CVE-2026-109618 và CVE-2026-109619), cũng như cách hệ thống thông tin đe dọa của Amazon phát hiện các cuộc tấn công sớm thông qua mạng lưới honeypot MadPot.

Mục tiêu của bài blog này là giúp bản thân và cộng đồng hiểu rõ bản chất của lỗ hổng PHP2Shell, cách sử dụng **AWS WAF** như một lớp phòng thủ chiều sâu (defense-in-depth) trong thời gian chờ vá lỗi, đồng thời nắm bắt các bài học về tốc độ khai thác lỗ hổng trong bối cảnh hiện đại.

## Quá trình thực hiện

Để hoàn thành nội dung nghiên cứu, mình đã thực hiện các bước sau:

- Đọc và phân tích hai bài viết chính thức từ AWS Security Blog về lỗ hổng PHP2Shell và báo cáo từ MadPot.
- Nghiên cứu cách AWS WAF cập nhật các quy tắc quản lý (`AWSManagedRulesPHPRuleSet`) bao gồm `PHP2Shell_BODY` và `PHP2Shell_BODY_Extended`.
- Tìm hiểu về các cơ chế giảm thiểu rủi ro ở tầng ứng dụng (WAF) và tầng máy chủ (server-side configurations).
- Phân tích các phát hiện về thông tin đe dọa (Threat Intelligence) khi lỗ hổng bị khai thác trước cả thời điểm công bố công khai.
- Tổng hợp và trình bày lại kiến thức dưới góc nhìn của một người đang tìm hiểu về bảo mật trên nền tảng AWS.

## Nội dung chính của bài viết

Trong bài blog, các nội dung trọng tâm được chia sẻ bao gồm:

- **Tổng quan về lỗ hổng PHP2Shell:** Hai lỗ hổng RCE không cần xác thực (CVE-2026-109618 và CVE-2026-109619) bắt nguồn từ cách PHP xử lý request dạng `multipart/form-data` và trạng thái toàn cục trong tiến trình làm việc.
- **Vai trò của AWS WAF:** Sử dụng bộ quy tắc quản lý `AWSManagedRulesPHPRuleSet` (phiên bản 2.3 và 2.4 trở lên) với các quy tắc `PHP2Shell_BODY` và `PHP2Shell_BODY_Extended` để phát hiện và chặn các mẫu request độc hại tại biên mạng.
- **Các quy tắc tùy chỉnh (Custom Rules):** Xây dựng các quy tắc chặn request multipart khi không cần thiết, giới hạn kích thước body request (`SizeRestrictions_BODY`), kiểm tra session upload progress, và giới hạn tần suất request (rate-limiting).
- **Biện pháp giảm thiểu phía máy chủ (Server-side Mitigations):** Nâng cấp PHP lên các phiên bản đã vá lỗi (8.5.12, 8.4.27, 8.3.36, 8.2.35), cấu hình `session.upload_progress.enabled=0`, `fatal_error_backtraces=0`, và quản lý `memory_limit`.
- **Thông tin đe dọa từ MadPot:** Phân tích cách hệ thống honeypot của AWS phát hiện các nỗ lực khai thác trước thời điểm công bố (embargo window), nhấn mạnh sự cần thiết phải đo lường thời gian vá lỗi bằng giờ thay vì tuần.

## Kiến thức và kỹ năng đạt được

Thông qua quá trình nghiên cứu, mình đã học hỏi được nhiều kiến thức giá trị:

- Hiểu sâu hơn về các lỗ hổng bảo mật cấp độ cao (CVSS 9.2) trong lõi PHP và cách xử lý request multipart.
- Nắm vững cách cấu hình, cập nhật phiên bản và tối ưu hóa các quy tắc bảo mật trong AWS WAF.
- Nhận thức rõ tầm quan trọng của việc phòng thủ nhiều lớp (defense-in-depth) kết hợp giữa biên mạng (WAF) và cấu hình máy chủ.
- Nâng cao kỹ năng phân tích các báo cáo sự cố bảo mật và thông tin đe dọa (threat intelligence) từ các nhà cung cấp lớn như AWS.

## Kết quả đạt được

Bài viết tổng hợp này đã được chia sẻ trong cộng đồng học tập nhằm lan tỏa kiến thức về bảo mật ứng dụng web và quản trị hạ tầng AWS an toàn. Trải nghiệm này giúp mình củng cố tư duy an toàn thông tin, chuẩn bị tốt hơn cho việc vận hành các hệ thống thực tế cũng như các chứng chỉ chuyên sâu về bảo mật của AWS trong tương lai.

## Hình ảnh
![AWS WAF PHP Protection](/images/3-BlogsPosted/blog1.jpg)

## Tài liệu tham khảo
- AWS Security Blog (PHP2Shell Mitigations):
  https://aws.amazon.com/blogs/security/using-aws-waf-to-apply-mitigations-for-php2shell-rce-vulnerabilities-cve-2026-109618-and-cve-2026-109619/

- AWS Security Blog (MadPot Threat Intelligence):
  https://aws.amazon.com/blogs/security/amazon-threat-intelligence-identifies-php2shell-exploitation-prior-to-public-disclosure-in-madpot/