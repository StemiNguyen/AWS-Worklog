---
title: "Event 1"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---


# TỔNG KẾT SỰ KIỆN: AWS CLOUD AND AI DAY HANOI 2026 (HCMC WATCH PARTY)

### Mục Đích Của Sự Kiện

Khi sự kiện **AWS Cloud and AI Day Hanoi 2026** diễn ra tại Hà Nội, tôi không thể bay ra tham dự trực tiếp nên đã đăng ký tham gia buổi **Watch Party tại TP. Hồ Chí Minh** ở văn phòng AWS (tầng 26/36, tòa nhà Bitexco Financial Tower) do cộng đồng **AWS Study Group** tổ chức, với mục tiêu:
* **Cập nhật trực tiếp bước tiến công nghệ:** Theo dõi các giải pháp hạ tầng đám mây mới nhất cùng những đột phá về Generative AI và Agentic AI trên nền tảng AWS cùng cộng đồng builder tại TP.HCM.
* **Nắm bắt lộ trình chuyển dịch từ PoC sang Production:** Học hỏi kinh nghiệm thực tiễn về triển khai AI vào vận hành thực tế, tối ưu chi phí và bài toán hiệu quả đầu tư (ROI).
* **Giao lưu và thảo luận tại chỗ:** Biến việc xem livestream thành các cuộc trao đổi trực tiếp, cởi mở với các Solutions Architect và đồng nghiệp cùng tham dự tại văn phòng AWS.

## Tổng quan về sự kiện

* **Địa điểm, Quy mô và Không khí:**
  * **Địa điểm:** Văn phòng AWS, tầng 26/36, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh.
  * Căn phòng chật kín **hơn 300 builders** sẵn sàng gác lại công việc thường ngày để tham dự trọn vẹn cả ngày.
  * Không khí diễn ra ấm cúng nhưng rất sôi nổi: hễ màn hình livestream chuyển sang giờ giải lao là mọi người xung quanh lập tức quay sang thảo luận về những nội dung vừa nghe. Ban đầu tôi chỉ định đến xem livestream và cảm nhận không khí, nhưng hóa ra giá trị lớn nhất lại đến từ chính những cuộc trò chuyện bên lề đó.

* **Cấu trúc chương trình (Livestream từ Hà Nội & Thảo luận tại Watch Party TP.HCM):**
  * **Phiên toàn thể (Keynote) buổi sáng:**
    * Đại diện AWS Việt Nam (ông Eric Yeo) và các chuyên gia quốc tế điểm lại bức tranh chuyển đổi số và công bố khảo sát mới nhất về mức độ sẵn sàng ứng dụng AI tại Việt Nam.
    * Các câu chuyện thực tế (Case Studies) tiêu biểu từ **Techcombank** (chiến lược AI-First) và startup **Diaflow** (điều phối AI Agent trên AWS).
  * **Các phân ban chuyên đề (Breakout Tracks) & Thảo luận bàn tròn (Roundtable):**
    * *Track 1 – AI & Data Innovation:* Đi sâu vào Amazon Bedrock, Vector Databases, quy trình RAG nâng cao và Agentic AI.
    * *Track 2 – Cloud Architecture & Modern Infrastructure:* Tối ưu hạ tầng, FinOps, Platform Engineering và Serverless.
    * *Track 3 – Security & Governance:* Kiểm soát rủi ro, phân quyền IAM cho Agentic AI và bảo vệ dữ liệu doanh nghiệp.
    * *Phiên thảo luận bàn tròn tại Watch Party:* Các Solutions Architect và lập trình viên chia sẻ rất thẳng thắn về thực tế đưa AI Agent từ bản thử nghiệm (PoC) lên vận hành thật (production) cùng những cách tối ưu chi phí cloud thực tế.

## Những điều tôi học được từ sự kiện

### Sự trỗi dậy của Agentic AI
* Không còn dừng lại ở việc dùng LLM để sinh văn bản hay chatbot hỏi-đáp thông thường, trọng tâm năm nay là **Agentic AI** — các AI agent có khả năng tự phân tích mục tiêu, gọi API, truy vấn cơ sở dữ liệu nội bộ và phối hợp đa tác vụ (multi-agent orchestration) để xử lý các quy trình phức tạp.
* Bài toán phân quyền (IAM) cho các tác nhân AI trở thành ưu tiên sống còn nhằm ngăn chặn hành động ngoài ý muốn và lộ lọt dữ liệu nhạy cảm.

### Chuyển dịch từ PoC sang Production (Operational Maturity)
* Nhiều doanh nghiệp bị mắc kẹt ở giai đoạn PoC do thiếu chiến lược vận hành lâu dài (Day-2 Operations).
* Để đưa AI vào production an toàn, cần thiết lập đồng bộ:
  * **FinOps cho AI:** Theo dõi và dự báo chi phí token cũng như tài nguyên GPU.
  * **Observability:** Giám sát độ trễ, hiện tượng suy giảm độ chính xác (drift) và ảo giác (hallucination) theo thời gian thực.
  * **AI Guardrails:** Bộ lọc an toàn cho dữ liệu đầu vào và đầu ra.

### Dữ liệu là bệ phóng quyết định (Data Foundation)
* Mô hình AI chỉ thông minh khi được nuôi dưỡng bởi nguồn dữ liệu chất lượng. Một nền tảng dữ liệu hiện đại (Data Lakehouse, kết nối dữ liệu phân tán, tích hợp Vector Search) là điều kiện tiên quyết trước khi muốn mở rộng năng lực AI.

### Vai trò của Platform Engineering
* Nhóm hạ tầng đang dịch chuyển sang xây dựng Internal Developer Platforms (IDP), giúp đội ngũ sản phẩm tự phục vụ (self-service) tài nguyên cloud và môi trường AI mà vẫn tuân thủ các tiêu chuẩn kỹ thuật và bảo mật chung.

### Bức tranh thực tế tại Việt Nam
* Tỷ lệ doanh nghiệp Việt ứng dụng AI đạt khoảng 26% (ngành ngân hàng dẫn đầu với hơn 40%). Dù đa số doanh nghiệp tiên phong ghi nhận tín hiệu tích cực về doanh thu và hiệu suất, rào cản lớn nhất vẫn là **thiếu khung đo lường ROI chuẩn xác** và **thiếu hụt nhân sự chuyên sâu về Data/AI**.

## 4 bài học áp dụng ngay vào công việc

Nghe các kỹ sư đi trước phân tích thẳng các vướng mắc thực tế tại bàn tròn mang lại tác động mạnh hơn nhiều so với việc chỉ đọc slide. Tôi rút ra 4 thay đổi cụ thể cho dự án của mình:
1. **Bản demo chạy được mới chỉ là vạch xuất phát:** Khoảng cách từ một AI Agent chạy mượt trên máy cá nhân đến khi vận hành ổn định trên production là rất lớn. Với dự án cá nhân của mình, tôi sẽ bổ sung những phần trước đây hay bỏ qua: ghi log truy vết mọi hành động của agent, siết quyền truy cập theo nguyên tắc tối thiểu (least privilege) và thiết lập giám sát để phát hiện khi agent xử lý sai.
2. **Dữ liệu quyết định trần năng lực của AI:** Bài học về nền tảng dữ liệu khiến tôi nhìn thẳng vào dự án hiện tại — dữ liệu còn phân tán và quy ước đặt tên thiếu đồng nhất. Ngay trong tuần này, tôi sẽ gom gọn và chuẩn hóa lại bộ dữ liệu trước khi nghĩ đến việc nâng cấp mô hình hay làm agent "thông minh hơn".
3. **Chi phí là bài toán kiến trúc, không phải việc tính sau:** Trước đây tôi chỉ quan tâm làm sao cho hệ thống chạy được. Các buổi thảo luận nhắc tôi rằng kỹ sư chuyên nghiệp phải đưa bài toán chi phí vào ngay lúc vẽ sơ đồ kiến trúc thay vì đợi cuối tháng mới giật mình với hóa đơn. Tôi sẽ tập thói quen ước tính chi phí cho mọi dự án — kể cả dự án học tập — và đối chiếu với mức sử dụng thực tế sau 30 ngày.
4. **Đừng ngại bắt chuyện tại sự kiện:** Bản thân tôi vốn khá ngại bắt chuyện với người lạ, nhưng lần này tôi chủ động hỏi thăm công việc của vài người ngồi cạnh. Những cuộc trò chuyện ngắn đó mang lại góc nhìn thực tế hơn rất nhiều so với việc tự cày tài liệu ở nhà. Mục tiêu của tôi ở các sự kiện tới là làm quen ít nhất hai người mới và giữ liên hệ sau buổi gặp.

## Trải nghiệm cá nhân

* **Giá trị của việc học cùng cộng đồng:**
  * Rời buổi Watch Party, ngoài việc cập nhật xu hướng công nghệ mới nhất, bài học lớn nhất đối với tôi nằm ở *cách học*: cùng một bài keynote, nhưng xem một mình ở nhà và xem cùng hơn 300 người trong cộng đồng là hai trải nghiệm hoàn toàn khác biệt.
* **Bước hành động đầu tiên trong tuần:**
  * Việc đầu tiên tôi làm ngay trong tuần này là kiểm tra lại toàn bộ dự án AI Agent cá nhân theo ba trụ cột: **logging, chuẩn hóa dữ liệu và ước tính chi phí**.

#### Một số hình ảnh khi tham gia sự kiện
![AWS Cloud & AI Day 2026 HCMC Watch Party](/images/4-Event/event1.jpg)

> Tổng thể, buổi Watch Party tại tòa nhà Bitexco giúp tôi nhận ra rằng giá trị thực sự không chỉ đến từ sân khấu chính tại Hà Nội, mà còn từ những cuộc thảo luận thẳng thắn bên lề với cộng đồng—nhắc tôi luôn đặt yếu tố vận hành thực tế, dữ liệu sạch và chi phí ngay từ bước thiết kế đầu tiên.
