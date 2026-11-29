---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---


# TỔNG KẾT SỰ KIỆN: NAVIGATING THE FUTURE OF CLOUD & AI IN VIETNAM

### Mục Đích Của Sự Kiện

Buổi chia sẻ **"Navigating the Future of Cloud & AI in Vietnam"** với diễn giả **Dr. Werner Vogels** (Giám đốc Công nghệ – CTO của Amazon) được tổ chức nhằm:
* **Giải đáp tương lai nghề kỹ sư phần mềm trong kỷ nguyên AI:** Trả lời thẳng thắn câu hỏi mà sinh viên và lập trình viên đều trăn trở — *"Liệu AI có thay thế lập trình viên?"* — bằng góc nhìn thực tế thay vì những lời trấn an sáo rỗng.
* **Chia sẻ bài học thực tế về kiến trúc Cloud và vận hành:** Rút ra từ chính lịch sử mở rộng hệ thống, thiết kế cơ sở dữ liệu và kỷ luật vận hành của Amazon để cho thấy tải trọng thực tế (workload) quyết định việc chọn công nghệ như thế nào.
* **Định hình chân dung "Renaissance Developer":** Chỉ ra những phẩm chất cốt lõi, tư duy hệ thống và tinh thần chịu trách nhiệm giúp kỹ sư phần mềm giữ vững giá trị khi làm việc cùng công cụ AI.

## Tổng quan về sự kiện

* **Thời gian, Địa điểm và Không khí:**
  * **Thời gian:** Ngày 02/10/2026.
  * **Địa điểm:** Văn phòng AWS Việt Nam, tầng 26, tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh.
  * Khán phòng chật kín sinh viên và kỹ sư chăm chú ghi chép. Mỗi khi Dr. Werner Vogels nhắc tới AI và tương lai nghề lập trình, cả hội trường lại trở nên im ắng rõ rệt để lắng nghe từng ý.

* **Các chủ đề trọng tâm:**
  * **Sự cố ngày mua sắm cao điểm & Thiết kế theo Workload:** Bài học quá tải cơ sở dữ liệu quan hệ thời kỳ đầu của Amazon và cách họ thiết kế lại dựa trên hành vi truy vấn thực tế.
  * **Kỷ luật vận hành và Khả năng phục hồi (Resilience):** Lý do không nên tin vào số liệu trung bình và cách Amazon chủ động diễn tập sự cố.
  * **Hình mẫu "Renaissance Developer" & AI như trình biên dịch ngôn ngữ tự nhiên:** 5 phẩm chất giúp kỹ sư luôn giữ vai trò trung tâm.
  * **Cảnh giác trước lối mòn tư duy:** Lời nhắc của Grace Hopper về câu nói nguy hiểm *"we've always done it this way"*.

## Những điều tôi học được từ sự kiện

### Sự cố ngày mua sắm cao điểm & Kiến trúc bám sát Workload
* Dr. Werner Vogels kể lại một sự cố thời kỳ đầu của Amazon vào mùa mua sắm cao điểm khi cơ sở dữ liệu quan hệ bị quá tải, gây gián đoạn suốt cả ngày và thiệt hại lớn.
* Khi nhà cung cấp phần mềm chỉ ra rằng Amazon đã đẩy sản phẩm vượt quá giới hạn thiết kế, Vogels thẳng thắn thừa nhận họ đúng.
* Thay vì vá lỗi tạm thời, đội ngũ kỹ sư Amazon đã lùi lại một bước để đo lường cách hệ thống thực sự được sử dụng. Khi nhận ra phần lớn truy vấn chỉ là tra cứu key-value đơn giản chứ không cần cơ sở dữ liệu quan hệ nặng nề, họ đã tạo ra **Dynamo** và sau đó là **Amazon DynamoDB**.

### Kỷ luật vận hành (Operational Discipline)
* Theo Vogels, dựa vào giá trị trung bình rất dễ khiến kỹ sư tự đánh lừa bản thân, vì con số trung bình che giấu trải nghiệm tồi tệ của người dùng ở phần đuôi (extreme ends).
* Kỹ sư cần giữ tư duy **"mọi thứ đều có thể hỏng bất cứ lúc nào" (everything fails all the time)**. Amazon rèn luyện điều này bằng các buổi diễn tập chủ động: cố tình ngắt một phần hạ tầng đang chạy thật để kiểm tra khả năng chịu lỗi của hệ thống.

### Hình mẫu "Renaissance Developer"
* Lập trình viên sẽ không trở nên lỗi thời nếu phát triển dựa trên 5 phẩm chất:
  * **Sự tò mò (Curiosity)** để luôn tìm hiểu bản chất hoạt động bên dưới.
  * **Tư duy hệ thống (Systems thinking)** để nhìn thấy bức tranh tổng thể thay vì chỉ các tính năng rời rạc.
  * **Tinh thần làm chủ (Ownership)** đối với độ tin cậy, bảo mật và chất lượng sản phẩm mình làm ra.
  * **Kiến thức rộng kết hợp chuyên môn sâu** trên toàn bộ vòng đời phát triển phần mềm.
  * **Kỹ năng giao tiếp (Communication skills)** để làm rõ bài toán đằng sau các yêu cầu mơ hồ và giải thích các đánh đổi kỹ thuật.
* Ông ví AI như một **"trình biên dịch ngôn ngữ tự nhiên" (natural-language compiler)** — cực kỳ nhanh nhưng vẫn dễ sinh ra sai sót, nên kết quả đầu ra luôn cần con người kiểm chứng.

### Cảnh giác với câu nói "We've Always Done It This Way"
* Khép lại bài nói chuyện, Dr. Werner Vogels trích lại lời cảnh báo nổi tiếng của Grace Hopper về cụm từ nguy hiểm nhất trong ngành phần mềm — nhắc nhở mỗi kỹ sư phải định kỳ rà soát và làm mới cách học, cách thiết kế cũng như cách viết code của chính mình.

## Bài học áp dụng vào công việc

Sau buổi chia sẻ, tôi đặt ra 5 nguyên tắc hành động cụ thể cho quá trình học và làm dự án:
1. **AI viết code, nhưng tôi là người chịu trách nhiệm:** Không bao giờ commit một dòng code do AI tạo ra mà bản thân không giải thích được. Trước khi chấp nhận code, phải tự kiểm tra các edge case, lỗ hổng bảo mật và điểm nghẽn hiệu năng.
2. **Nhìn toàn bộ hệ thống thay vì các tính năng đơn lẻ:** Tự vẽ lại toàn bộ luồng dữ liệu của dự án cá nhân từ giao diện (UI) xuống cơ sở dữ liệu và tự đặt câu hỏi: *điều gì sẽ xảy ra nếu thành phần này bị sập?* Phần lớn sự cố nghiêm trọng đều bắt nguồn từ những giả định không được kiểm chứng.
3. **Hiểu rõ Workload thực tế trước khi chọn Tech Stack:** Không chọn công cụ hay framework chỉ vì xu hướng. Trước khi quyết định, phải liệt kê rõ các loại truy vấn và nhu cầu xử lý dữ liệu thực sự của ứng dụng.
4. **Coi trọng kỹ năng giao tiếp:** Xem giao tiếp là năng lực cốt lõi để nắm bắt đúng vấn đề, giải thích các đánh đổi kỹ thuật cho người không chuyên, luyện viết tài liệu súc tích và chủ động thuyết trình nhiều hơn trong các dự án nhóm.
5. **Định kỳ rà soát lại kiến trúc và mã nguồn AI hỗ trợ:** Tránh đi theo lối mòn cũ bằng cách chủ động vẽ lại sơ đồ kiến trúc và kiểm tra lại toàn bộ đoạn code từng nhờ AI viết.

## Trải nghiệm cá nhân

* **Sự thay đổi trong nhận thức:**
  * Bước ra khỏi hội trường, tôi cảm thấy nhẹ nhõm thay vì lo âu. Điều đọng lại không phải là lời động viên chung chung kiểu *"đừng lo về AI"*, mà là góc nhìn rõ ràng về những giá trị AI chưa thể thay thế: khả năng phán đoán chuẩn xác, tư duy hệ thống, tinh thần trách nhiệm và niềm tự hào nghề nghiệp.
* **Hành động cụ thể ngay trong tuần:**
  * Bước đầu tiên tôi thực hiện ngay trong tuần này là vẽ lại sơ đồ kiến trúc cho dự án hiện tại và rà soát kỹ từng phần mã nguồn mà trước đây tôi đã để AI viết giúp.

#### Một số hình ảnh khi tham gia sự kiện
![Navigating the Future of Cloud & AI in Vietnam](/images/4-Event/event3.jpg)

> Tổng thể, buổi chia sẻ của Dr. Werner Vogels đã giúp tôi nhìn nhận lại vai trò của kỹ sư trong kỷ nguyên AI: tốc độ sinh code chỉ là công cụ hỗ trợ, còn giá trị thật nằm ở việc thấu hiểu workload, thiết kế hệ thống bền vững và chịu trách nhiệm đến cùng cho từng dòng code đưa lên vận hành.
