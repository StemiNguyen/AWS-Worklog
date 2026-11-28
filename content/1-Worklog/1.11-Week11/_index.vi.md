---
title: "Worklog Tuần 11"
date: 2026-11-29
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Tìm hiểu nguyên lý container hóa (Containerization) và quy trình làm việc với Docker.
- Nắm vững vai trò của Amazon Elastic Container Registry (Amazon ECR) và Amazon Elastic Container Service (Amazon ECS).
- Thực hành đóng gói ứng dụng thành Docker Image, lưu trữ trên ECR và triển khai vận hành trên Amazon ECS.
- Hiểu rõ lợi ích của mô hình Container đối với tính nhất quán môi trường và khả năng mở rộng ứng dụng trên đám mây.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Ôn tập lại kiến thức Serverless Computing đã học ở Tuần 10.<br>- Nghiên cứu tổng quan về Containerization và kiến trúc của Docker.<br>- So sánh sự khác biệt giữa máy ảo (Virtual Machine) truyền thống và Container về hiệu năng và mức độ cô lập. | 23/11/2026 | 23/11/2026 | https://000015.awsfcaj.com/vi/ |
| 3 | - Cài đặt Docker và thực hành các câu lệnh Docker CLI cơ bản.<br>- Viết Dockerfile để đóng gói ứng dụng thành Docker Image.<br>- Build và chạy thử nghiệm Container trên môi trường cục bộ. | 24/11/2026 | 24/11/2026 | https://000015.awsfcaj.com/vi/2-deploy-local/ |
| 4 | - Tìm hiểu dịch vụ Amazon Elastic Container Registry (Amazon ECR).<br>- Tạo Private Container Repository trên AWS.<br>- Xác thực và đẩy (push) Docker Image từ máy cá nhân lên Amazon ECR. | 25/11/2026 | 25/11/2026 | https://000016.awsfcaj.com/vi/3-prepare-for-deployment/3.1-push-image-to-ecr/ |
| 5 | - Nghiên cứu cấu trúc vận hành của Amazon Elastic Container Service (Amazon ECS).<br>- Khởi tạo ECS Cluster, cấu hình Task Definition và thiết lập ECS Service.<br>- Triển khai ứng dụng Container lên Amazon ECS. | 26/11/2026 | 26/11/2026 | https://000016.awsfcaj.com/vi/5-create-ecs-cluster/ |
| 6 | - Kiểm tra khả năng hoạt động và truy cập của ứng dụng Container sau triển khai.<br>- Giám sát trạng thái các Container Task và khắc phục sự cố phát sinh.<br>- Tổng kết kiến thức Tuần 11 và hoàn thành đầy đủ bài thực hành. | 27/11/2026 | 27/11/2026 | https://000016.awsfcaj.com/vi/9-test-result/ |

### Kết quả đạt được tuần 11:

- Hiểu rõ bản chất công nghệ Container hóa và lý do Container giúp khởi động nhanh, tiết kiệm tài nguyên và đồng bộ môi trường tốt hơn máy ảo truyền thống.
- Nắm vững các thành phần cốt lõi trong hệ sinh thái Docker, bao gồm:
  - Docker Image
  - Docker Container
  - Dockerfile
  - Docker Hub
- Tự xây dựng được Docker Image từ Dockerfile và khởi chạy ứng dụng Container ổn định trên máy cục bộ.
- Hiểu vai trò của Amazon Elastic Container Registry (Amazon ECR) trong việc lưu trữ, quản lý phiên bản và bảo mật Container Image trên AWS.
- Khởi tạo thành công Repository riêng tư trên Amazon ECR và đẩy Docker Image lên AWS.
- Nắm vững quy trình điều phối Container trên Amazon Elastic Container Service (Amazon ECS) qua các thành phần:
  - ECS Cluster
  - Task Definition
  - ECS Service
- Triển khai thành công ứng dụng dạng Container lên Amazon ECS và xác minh dịch vụ vận hành đúng kỳ vọng.
- Rèn luyện kỹ năng theo dõi trạng thái Task, kiểm tra log và xử lý các lỗi cấu hình thường gặp khi triển khai Container.
- Hoàn tất toàn bộ bài thực hành về Docker, Amazon ECR và Amazon ECS trong lộ trình Cloud Journey, tạo nền tảng vững chắc cho kiến trúc Cloud-Native hiện đại.
