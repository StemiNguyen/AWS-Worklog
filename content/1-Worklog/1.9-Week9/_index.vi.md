---
title: "Worklog Tuần 9"
date: 2026-11-15
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Tìm hiểu các khái niệm nền tảng của Amazon CloudWatch trong việc quan sát hạ tầng và ứng dụng trên AWS.
- Nắm vững cách theo dõi chỉ số hiệu năng tài nguyên cũng như thu thập, tập trung nhật ký hệ thống và ứng dụng.
- Thực hành thiết kế CloudWatch Dashboard và cấu hình CloudWatch Alarm kết hợp gửi cảnh báo qua Amazon SNS.
- Làm quen với quản trị CloudWatch Logs, thiết lập thời gian lưu trữ log, truy vấn bằng Logs Insights và tạo Metric Filter.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Ôn tập lại quy trình và kiến thức CI/CD đã học ở Tuần 8.<br>- Nghiên cứu tổng quan về dịch vụ Amazon CloudWatch.<br>- Hiểu tầm quan trọng của việc giám sát và ghi log tập trung trong môi trường đám mây. | 09/11/2026 | 09/11/2026 | https://000008.awsfcaj.com/vi/ |
| 3 | - Tìm hiểu CloudWatch Metrics, Logs và Dashboards.<br>- Thực hành theo dõi các chỉ số hiệu năng của máy chủ Amazon EC2.<br>- Xây dựng CloudWatch Dashboard tùy chỉnh để trực quan hóa trạng thái vận hành hệ thống. | 10/11/2026 | 10/11/2026 | https://000008.awsfcaj.com/vi/6-cloud-watch-dashboard/ |
| 4 | - Thiết lập CloudWatch Alarm dựa trên ngưỡng CPU Utilization và Memory Usage.<br>- Kiểm thử cơ chế gửi thông báo cảnh báo tự động thông qua Amazon SNS.<br>- Theo dõi trạng thái chuyển đổi của Alarm và lịch sử các Metrics. | 11/11/2026 | 11/11/2026 | https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/ |
| 5 | - Thực hành quản lý CloudWatch Logs, Log Groups, Log Streams và cấu hình chính sách lưu trữ (retention).<br>- Sử dụng CloudWatch Logs Insights để lọc và truy vấn các sự kiện nhật ký hệ thống và ứng dụng.<br>- Tạo Metric Filter nhằm trích xuất chỉ số định lượng trực tiếp từ dữ liệu log. | 12/11/2026 | 12/11/2026 | https://000008.awsfcaj.com/vi/4-cloud-watch-logs/ |
| 6 | - Rà soát lại toàn bộ cấu hình giám sát và ghi log đã triển khai trong tuần.<br>- Kiểm tra lại hoạt động của CloudWatch Dashboard, Alarm và Log Groups.<br>- Dọn dẹp tài nguyên thực hành, tổng hợp kiến thức và hoàn thiện bài tập Tuần 9. | 13/11/2026 | 13/11/2026 | https://000008.awsfcaj.com/vi/7-clean-up-resources/ |

### Kết quả đạt được tuần 9:

- Hiểu rõ vai trò cốt lõi của hoạt động giám sát chủ động và ghi log tập trung trong việc đảm bảo độ tin cậy, khả năng quan sát và kiểm soát chi phí cho hệ thống trên AWS.
- Nắm vững các thành phần trọng tâm của Amazon CloudWatch, bao gồm:
  - Metrics
  - Logs (Log Groups, Log Streams, Logs Insights và Metric Filters)
  - Dashboards
  - Alarms
- Thực hành theo dõi hiệu năng Amazon EC2 qua CloudWatch Metrics và thiết kế thành công Dashboard trực quan hóa các chỉ số vận hành theo thời gian thực.
- Cấu hình hoàn chỉnh CloudWatch Alarm theo ngưỡng tài nguyên và kiểm chứng thành công luồng gửi cảnh báo qua Amazon SNS.
- Thành thạo các thao tác với CloudWatch Logs như kiểm tra nhật ký hệ thống/ứng dụng, giới hạn vòng đời lưu trữ log, truy vấn sự kiện bằng Logs Insights và chuyển đổi dữ liệu log thành chỉ số thông qua Metric Filter.
- Tích lũy kinh nghiệm thực tế trong việc phát hiện nút thắt hiệu năng, khoanh vùng log bất thường và dọn dẹp tài nguyên giám sát an toàn sau khi thử nghiệm.
- Hoàn thành trọn vẹn các bài thực hành Amazon CloudWatch theo lộ trình Cloud Journey, tạo nền tảng quan sát vững chắc trước khi bước vào các chuyên đề Serverless và Container ở những tuần tiếp theo.
