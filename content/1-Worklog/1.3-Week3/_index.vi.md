---
title: "Worklog Tuần 3"
date: 2026-10-04
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Nắm vững các khái niệm nền tảng về Amazon Virtual Private Cloud (VPC).
- Tìm hiểu cách AWS thiết kế và quản lý hạ tầng mạng trên nền tảng đám mây.
- Thực hành khởi tạo và cấu hình một VPC tùy chỉnh hoàn chỉnh.
- Triển khai và kiểm tra kết nối của EC2 trong môi trường VPC.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Ôn tập kiến thức IAM từ Tuần 2.<br>- Tìm hiểu các khái niệm cơ bản về Amazon VPC và kiến trúc mạng Cloud.<br>- Nắm rõ dải CIDR, địa chỉ IPv4 và cấu trúc VPC. | 28/09/2026 | 28/09/2026 | https://000003.awsfcaj.com/vi/ |
| 3 | - Tạo một VPC tùy chỉnh.<br>- Cấu hình Public Subnet và Private Subnet.<br>- Tìm hiểu cơ chế định tuyến của Route Table trong VPC. | 29/09/2026 | 29/09/2026 | https://000003.awsfcaj.com/vi/3-prerequisite/ |
| 4 | - Khởi tạo và cấu hình Internet Gateway.<br>- Liên kết Route Table với các Subnet tương ứng.<br>- Kiểm tra khả năng kết nối Internet từ Public Subnet. | 30/09/2026 | 30/09/2026 | https://000003.awsfcaj.com/vi/3-prerequisite/3.3-createigw/ |
| 5 | - Khởi tạo một EC2 Instance bên trong VPC vừa tạo.<br>- Thiết lập Security Group và Network ACL.<br>- Kiểm tra kết nối SSH tới EC2 Instance. | 01/10/2026 | 01/10/2026 | https://000003.awsfcaj.com/vi/4-createec2server/ |
| 6 | - Rà soát lại kiến trúc VPC đã xây dựng trong tuần.<br>- Xử lý các vướng mắc về kết nối mạng (nếu phát sinh).<br>- Hoàn thiện bài thực hành và tổng kết kiến thức. | 02/10/2026 | 02/10/2026 | https://000003.awsfcaj.com/vi/6-cleanup/ |

### Kết quả đạt được tuần 3:

- Hiểu rõ vai trò của Amazon Virtual Private Cloud (VPC) trong việc xây dựng mạng riêng tư, cô lập và an toàn trên AWS.
- Nắm vững chức năng của các thành phần cốt lõi trong VPC, bao gồm:
  - VPC
  - Subnet
  - Route Table
  - Internet Gateway
  - Security Group
  - Network ACL
- Tạo thành công VPC tùy chỉnh cùng cấu hình Public Subnet và Private Subnet.
- Thiết lập Route Table và Internet Gateway để cho phép các tài nguyên trong Public Subnet truy cập ra Internet.
- Triển khai thành công EC2 trong VPC và kết nối tới máy chủ qua SSH.
- Phân biệt rõ sự khác nhau giữa Security Group và Network ACL cũng như vai trò bảo vệ lớp mạng của từng thành phần trên AWS.
- Hiểu cách các thành phần mạng phối hợp vận hành để cho phép giao tiếp giữa các tài nguyên AWS trong khi vẫn đảm bảo an toàn.
- Hoàn thành đầy đủ các bài thực hành về Amazon VPC theo lộ trình Cloud Journey, củng cố nền tảng hạ tầng mạng trên AWS.
- Tạo tiền đề vững chắc để tiếp tục nghiên cứu các dịch vụ AWS chuyên sâu hơn ở các tuần tiếp theo.