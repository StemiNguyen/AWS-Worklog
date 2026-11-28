---
title: "Worklog Tuần 6"
date: 2026-10-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Tìm hiểu dịch vụ cân bằng tải Elastic Load Balancing (ELB) trên AWS.
- Nắm vững vai trò của Auto Scaling trong việc tự động mở rộng và duy trì tính sẵn sàng cao cho hệ thống.
- Thực hành triển khai Application Load Balancer kết hợp cùng Auto Scaling Group.
- Nghiên cứu phương pháp kiến trúc hệ thống có khả năng chịu tải lớn và co giãn linh hoạt trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Ôn tập kiến thức về Amazon RDS từ tuần trước.<br>- Nghiên cứu các khái niệm nền tảng của Elastic Load Balancing (ELB) và phân loại các Load Balancer trên AWS. | 19/10/2026 | 19/10/2026 | https://000006.awsfcaj.com/vi/ |
| 3 | - Tìm hiểu cơ chế định tuyến của Application Load Balancer (ALB).<br>- Thực hành khởi tạo Target Group và thiết lập Health Check cho các EC2 Instance. | 20/10/2026 | 20/10/2026 | https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.1-create-target-group/ |
| 4 | - Tìm hiểu dịch vụ Amazon EC2 Auto Scaling.<br>- Khởi tạo Launch Template và Auto Scaling Group.<br>- Cấu hình chính sách mở rộng tự động (Scaling Policy) dựa trên mức sử dụng CPU. | 21/10/2026 | 21/10/2026 | https://000006.awsfcaj.com/vi/3-create-launch-template/ |
| 5 | - Triển khai Application Load Balancer.<br>- Đăng ký nhiều EC2 Instance vào Target Group.<br>- Kiểm tra cơ chế phân phối lưu lượng truy cập giữa các EC2 Instance. | 22/10/2026 | 22/10/2026 | https://000006.awsfcaj.com/vi/4-setup-load-balancer/ |
| 6 | - Kiểm thử khả năng vận hành đồng bộ của Load Balancer và Auto Scaling Group.<br>- Mô phỏng lưu lượng truy cập để quan sát quá trình Scale Out và Scale In.<br>- Ôn tập nội dung trong tuần và hoàn thành bài thực hành. | 23/10/2026 | 23/10/2026 | https://000006.awsfcaj.com/vi/5-test/ |

### Kết quả đạt được tuần 6:

- Hiểu rõ vai trò của Elastic Load Balancing (ELB) trong việc điều phối và phân tán lưu lượng truy cập giữa nhiều EC2 Instance.
- Nắm vững các thành phần cấu thành Elastic Load Balancing, bao gồm:
  - Application Load Balancer (ALB)
  - Target Group
  - Listener
  - Health Check
- Khởi tạo thành công Application Load Balancer và cấu hình Target Group cho cụm EC2 Instance.
- Hiểu cách thức hoạt động của Health Check và cách giám sát trạng thái sức khỏe của các máy chủ phía sau Load Balancer.
- Nắm bắt cơ chế vận hành của Amazon EC2 Auto Scaling trong việc tự động tăng hoặc giảm số lượng EC2 Instance theo nhu cầu tải thực tế.
- Thực hành thiết lập hoàn chỉnh:
  - Launch Template
  - Auto Scaling Group
  - Scaling Policy
- Trực tiếp quan sát quá trình Scale Out và Scale In khi mô phỏng biến động tải, qua đó hiểu rõ cách AWS tự động duy trì hiệu năng và tính sẵn sàng của ứng dụng.
- Hoàn thành toàn bộ bài thực hành về Elastic Load Balancing và Auto Scaling theo lộ trình Cloud Journey.
- Xây dựng nền tảng vững chắc để tiếp tục nghiên cứu các mô hình triển khai ứng dụng có tính sẵn sàng cao và kiến trúc hệ thống chuyên sâu trên AWS trong những tuần tiếp theo.