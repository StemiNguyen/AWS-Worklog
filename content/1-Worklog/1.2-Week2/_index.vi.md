---
title: "Worklog Tuần 2"
date: 2026-09-27
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Nắm vững vai trò của AWS Identity and Access Management (IAM) trong việc quản lý danh tính và kiểm soát quyền truy cập.
- Tìm hiểu chức năng của các thành phần cốt lõi trong IAM gồm User, Group, Role và Policy.
- Thực hành khởi tạo, quản lý tài khoản và phân quyền trên nền tảng AWS.
- Làm quen với các nguyên tắc bảo mật nền tảng khi vận hành hệ thống trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Ôn tập các khái niệm của Tuần 1 bao gồm AWS CLI và Amazon EC2.<br>- Tìm hiểu mục đích của AWS Identity and Access Management (IAM) và cách dịch vụ này bảo mật các tài nguyên AWS. | 21/09/2026 | 21/09/2026 | https://000002.awsfcaj.com/vi/ |
| 3 | - Tìm hiểu các thành phần cốt lõi của IAM: Users (Người dùng), Groups (Nhóm), Roles (Vai trò) và Policies (Chính sách).<br>- Học về Nguyên tắc đặc quyền tối thiểu (Principle of Least Privilege) và tầm quan trọng của nó trong kiến trúc bảo mật đám mây. | 22/09/2026 | 22/09/2026 | https://000002.awsfcaj.com/vi/ |
| 4 | - Tạo IAM Users và IAM Groups.<br>- Gắn (Attach) Policies vào Users và Groups.<br>- Kiểm tra và xác thực các quyền thực tế được cấp cho từng danh tính (identity). | 23/09/2026 | 23/09/2026 | https://000002.awsfcaj.com/vi/2-create-admin-user-and-group/ |
| 5 | - Tạo và kiểm thử IAM Roles.<br>- Thực hành cấp quyền liên dịch vụ (cross-service permissions) trên AWS bằng IAM Roles.<br>- Ôn tập các bài thực hành (labs) trong tuần và tổng hợp các kiến thức trọng tâm. | 24/09/2026 | 24/09/2026 | https://000002.awsfcaj.com/vi/3-aws-role/ |
| 6 | - Khám phá cơ chế Chuyển đổi vai trò (Switch Role).<br>- Thực hành quản lý quyền mà không làm thay đổi cấu hình gốc của IAM User. | 25/09/2026 | 25/09/2026 | https://000002.awsfcaj.com/vi/4-switch-roles/ |

### Kết quả đạt được tuần 2:

- Hiểu rõ vai trò của **AWS Identity and Access Management (IAM)** trong việc quản lý danh tính và kiểm soát quyền truy cập vào tài nguyên AWS.
- Phân biệt được chức năng của từng thành phần trong IAM, bao gồm:
  - IAM User
  - IAM Group
  - IAM Role
  - IAM Policy
- Nắm bắt nguyên tắc **Least Privilege** và biết cách áp dụng để cấp quyền hợp lý cho từng đối tượng.
- Khởi tạo và quản lý thành công:
  - IAM User
  - IAM Group
  - IAM Role
  - IAM Policy
- Thực hành gán quyền cho User và Group, đồng thời kiểm chứng quyền truy cập sau khi áp dụng Policy.
- Tìm hiểu và quản lý quyền trên cơ chế Chuyển đổi vai trò (Switch Role) nhằm nâng cao mức độ bảo mật cho tài khoản AWS.
- Sử dụng thành thạo thao tác quản lý người dùng và phân quyền cơ bản trên IAM, đồng thời nhận thức rõ tầm quan trọng của bảo mật tài khoản trong môi trường Cloud.
- Hoàn thành toàn bộ bài thực hành của tuần 2, tạo tiền đề vững chắc cho các chủ đề về Networking và hạ tầng AWS ở những tuần tiếp theo.