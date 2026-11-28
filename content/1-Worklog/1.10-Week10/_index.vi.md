---
title: "Worklog Tuần 10"
date: 2026-11-22
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Nắm bắt mô hình Serverless Computing trên nền tảng AWS và các ưu điểm khi vận hành không cần quản lý máy chủ.
- Làm quen với hai dịch vụ trọng tâm là AWS Lambda và Amazon API Gateway trong kiến trúc hướng sự kiện.
- Thực hành viết mã, triển khai và kiểm thử các hàm AWS Lambda.
- Hiểu quy trình xây dựng serverless API và giám sát quá trình thực thi thông qua CloudWatch Logs.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Ôn tập lại các kiến thức giám sát với Amazon CloudWatch ở Tuần 9.<br>- Tìm hiểu nguyên lý Serverless Computing, cơ chế tính phí theo lượt thực thi và mô hình hướng sự kiện.<br>- Nghiên cứu vai trò của AWS Lambda trong các kiến trúc Serverless. | 16/11/2026 | 16/11/2026 | https://000022.awsfcaj.com/vi/ |
| 3 | - Tìm hiểu vòng đời thực thi và cấu trúc handler của AWS Lambda.<br>- Thực hành khởi tạo và triển khai Lambda Function bằng Python hoặc Node.js.<br>- Kiểm chứng đầu ra của hàm thông qua Test Event. | 17/11/2026 | 17/11/2026 | https://000022.awsfcaj.com/vi/5-createlambdafunction/ |
| 4 | - Nghiên cứu tổng quan và cơ chế định tuyến của Amazon API Gateway.<br>- Thiết lập REST API kết nối trực tiếp với AWS Lambda.<br>- Gửi request kiểm thử API qua trình duyệt hoặc Postman. | 18/11/2026 | 18/11/2026 | https://000135.awsfcaj.com/vi/2-config-api-gw/ |
| 5 | - Tìm hiểu cách AWS Lambda tích hợp với các dịch vụ như Amazon S3 và Amazon CloudWatch.<br>- Cấu hình Event Trigger kích hoạt tự động Lambda Function.<br>- Theo dõi nhật ký thực thi và gỡ lỗi hàm Lambda trên CloudWatch Logs. | 19/11/2026 | 19/11/2026 | https://000078.awsfcaj.com/vi/2-resize-image-function/<br>https://000085.awsfcaj.com/vi/2-cloudwatch-monitor/2-1-cloudwatch-log/ |
| 6 | - Rà soát toàn bộ luồng ứng dụng Serverless và cấu hình giám sát đã xây dựng.<br>- Xử lý các lỗi về quyền truy cập hoặc cấu hình phát sinh khi triển khai.<br>- Tổng kết kiến thức Tuần 10 và hoàn thiện các bài thực hành. | 20/11/2026 | 20/11/2026 | https://000085.awsfcaj.com/vi/ |

### Kết quả đạt được tuần 10:

- Hiểu rõ bản chất mô hình Serverless Computing cùng những lợi ích về tối ưu chi phí và giảm tải công việc quản trị hạ tầng máy chủ.
- Nắm vững các thành phần cốt lõi trong kiến trúc Serverless trên AWS, bao gồm:
  - AWS Lambda
  - Amazon API Gateway
  - Lambda Trigger
  - Amazon CloudWatch Logs
- Tạo mới, triển khai và kiểm thử thành công các hàm AWS Lambda bằng Test Event.
- Kết nối hoàn chỉnh Amazon API Gateway với AWS Lambda để xây dựng và kiểm chứng hoạt động của một REST API.
- Hiểu rõ cách Lambda Function phản hồi bất đồng bộ trước các sự kiện từ Amazon S3 hoặc yêu cầu HTTP từ API Gateway.
- Thực hành cấu hình Trigger và sử dụng CloudWatch Logs để theo dõi lịch sử chạy, thời gian thực thi và xử lý lỗi phát sinh của hàm Lambda.
- Hoàn thành đầy đủ các bài thực hành về AWS Lambda và Amazon API Gateway theo lộ trình Cloud Journey.
- Củng cố kỹ năng xây dựng backend hướng sự kiện theo mô hình Serverless, sẵn sàng tiếp cận các dịch vụ Container và triển khai giải pháp hoàn chỉnh ở các tuần cuối.
