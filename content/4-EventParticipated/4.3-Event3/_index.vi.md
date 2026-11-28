---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---


# TỔNG KẾT SỰ KIỆN: FIRST CLOUD AI JOURNEY MEETUP

### Mục Đích Của Sự Kiện

Buổi meetup **First Cloud AI Journey** vào sáng thứ Bảy ngày 24/10/2026 được tổ chức nhằm:
* **Chia sẻ góc nhìn triển khai thực tế:** Quy tụ các Tech Lead và kỹ sư đang trực tiếp vận hành hệ thống để chia sẻ cách đưa Cloud và AI Agent vào môi trường production.
* **Trình diễn các kịch bản ứng dụng AWS & AI:** Giới thiệu từ hệ thống tổng đài Voice AI tiếng Việt độ trễ thấp, bảo mật hạ tầng theo hướng shift-left cho đến **Amazon Bedrock AgentCore** và các AI Agent chạy liên tục (**Kiro Crew**).
* **Kết nối cộng đồng kỹ sư:** Tạo không gian gần gũi để sinh viên và người học Cloud trao đổi trực tiếp với các chuyên gia trong phiên Q&A, từ đó rèn luyện tư duy kỹ thuật chuẩn production.

## Tổng quan về sự kiện

* **Thời gian, Địa điểm và Không khí:**
  * **Thời gian:** 09:00 – 12:00, Thứ Bảy ngày 24/10/2026.
  * **Địa điểm:** Tầng 26, tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh.
  * Không khí buổi gặp gỡ rất cởi mở và gần gũi, nhưng cứ hễ bắt đầu phần demo trực tiếp hoặc Q&A là cả phòng lại im phăng phắc và tập trung ghi chép.

* **Cấu trúc chương trình (5 phiên liên tiếp trong 3 giờ):**
  * **Phiên 1 – Tổng đài Voice AI tiếng Việt trên AWS:** Phân tích bài toán độ trễ trong giao tiếp thoại và trình diễn demo trực tiếp AI gọi điện thoại thực tế bằng tiếng Việt để phỏng vấn sàng lọc vòng đầu cho vị trí Cloud Engineer.
  * **Phiên 2 & 3 – Bảo mật Cloud và Hạ tầng:**
    * *Quản trị đa tài khoản (Cross-Account):* Chia sẻ tài nguyên trong AWS Organization với ranh giới phân quyền (permission boundaries) chặt chẽ để không người dùng nào vượt quá phạm vi cho phép.
    * *Dịch chuyển bảo mật hạ tầng sang trái (Shift-Left Security):* Quét Infrastructure-as-Code (IaC) ngay tại bước Pull Request và triển khai adversarial user-persona agent để rà soát môi trường staging trước khi đưa lên production.
  * **Phiên 4 – Đưa AI Agent lên Production với Amazon Bedrock AgentCore:** Chia sẻ cách vận hành Agent trong môi trường thực tế và quản lý bộ nhớ bằng cách tách biệt bộ nhớ ngắn hạn (short-term) và bộ nhớ dài hạn (long-term) nhằm giữ đúng ngữ cảnh người dùng.
  * **Phiên 5 – Kiro Crew & Phiên Q&A bế mạc:** Giới thiệu mô hình chạy các AI Agent liên tục để hỗ trợ code review và kiểm tra hệ thống, nối tiếp bằng phần Q&A thực chiến về xử lý tràn context window, theo dõi chi phí token, cắt tỉa bộ nhớ cũ và thiết lập guardrails an toàn.

## Những điều tôi học được từ sự kiện

### Voice AI đã bước ra khỏi trang slide
* Trong các ứng dụng giao tiếp bằng giọng nói, chỉ một độ trễ nhỏ cũng khiến cuộc hội thoại mất tự nhiên.
* Màn demo AI gọi điện phỏng vấn sàng lọc ứng viên bằng tiếng Việt một cách mượt mà đã chứng minh công nghệ này đã sẵn sàng cho môi trường vận hành thực tế chứ không còn chỉ nằm trên lý thuyết.

### Đưa bảo mật lên đầu quy trình và siết chặt phân quyền
* Cả hai phiên về bảo mật đều hội tụ ở một nguyên tắc cốt lõi: **phát hiện rủi ro càng sớm thì chi phí khắc phục càng thấp**.
* Việc kết hợp ranh giới quyền hạn trong AWS Organization, quét IaC ngay ở bước Pull Request và dùng agent giả lập kiểm thử trên staging giúp chặn đứng sai sót cấu hình trước khi lên production.

### Tách biệt bộ nhớ khi vận hành Agent thực tế
* Khi triển khai với **Amazon Bedrock AgentCore**, việc phân tách rõ ràng giữa **bộ nhớ ngắn hạn** (trạng thái phiên làm việc hiện tại) và **bộ nhớ dài hạn** (ngữ cảnh người dùng xuyên suốt) là yếu tố then chốt giúp Agent giữ thông tin chính xác mà không làm phình ngữ cảnh.

### Kiểm soát chi phí, Context và Guardrails cho AI Agent
* Qua phiên **Kiro Crew** và phần Q&A bế mạc, các diễn giả nhấn mạnh kỷ luật vận hành gồm:
  * **Quản trị Context & Token:** Xử lý khi đầy context window, đo lường mức tiêu thụ token theo từng thành phần và dọn bỏ bộ nhớ lỗi thời để tránh chi phí tăng vọt.
  * **Thiết lập Guardrails chặt chẽ:** Đảm bảo AI Agent không bao giờ vô tình xóa nhầm hạ tầng hay làm rò rỉ dữ liệu nhạy cảm.

## Thói quen thay đổi và áp dụng vào công việc

Sau buổi sáng hôm đó, tôi rút ra 5 thói quen kỹ thuật cần thay đổi ngay trong quá trình làm dự án:
1. **Agent càng tự chủ, Guardrails càng phải mạnh:** Luôn tự hỏi *"Nếu nó chạy sai thì sao?"* trước khi hỏi *"Nó làm được gì?"*. Với dự án coding-assistant nhỏ của mình, tôi sẽ rà soát toàn bộ access keys, đảm bảo không có secrets nằm trong repository và giới hạn quyền của các công cụ ở mức tối thiểu (least privilege).
2. **Xem Context và Bộ nhớ là tài nguyên đắt đỏ:** Thay vì dán toàn bộ dữ liệu lớn vào prompt, tôi sẽ chia nhỏ tác vụ, mở phiên làm việc mới cho từng việc cụ thể và chỉ đưa vào đúng thông tin thực sự cần thiết để vừa tiết kiệm chi phí vừa giúp mô hình không bị nhiễu.
3. **Đưa kiểm tra bảo mật lên đầu quy trình:** Thay đổi thói quen "làm cho chạy trước rồi tính bảo mật sau"; rà soát cấu hình hạ tầng và danh sách phân quyền trước mọi lần triển khai, kể cả các bản dựng thử nghiệm.
4. **Học từ những người trực tiếp vận hành Production:** Thu hẹp khoảng cách giữa bài tập trên lớp và hệ thống thực tế bằng cách tự xây dựng một agent gọn nhẹ có logging đầy đủ và ghi chép lại bài học rút ra.
5. **Chủ động kết nối cộng đồng:** Vượt qua sự ngại ngùng khi giao tiếp với người lạ bằng mục tiêu đặt ít nhất một câu hỏi trong phần Q&A và làm quen với hai người bạn mới ở những sự kiện tiếp theo.

## Trải nghiệm cá nhân

* **Nhận thức và Tư duy kỹ thuật:**
  * Điều đọng lại lớn nhất sau khi rời Bitexco không phải là một công cụ cụ thể, mà là tư duy kỹ thuật: làm cho AI chạy được mới chỉ là bước một; giữ cho nó an toàn, tối ưu chi phí và nằm trong tầm kiểm soát mới là công việc thực sự của kỹ sư.
* **Hành động cụ thể ngay trong tuần:**
  * Tôi bắt đầu ngay với hai việc: kiểm tra lại toàn bộ phân quyền và secrets trong dự án hiện tại, đồng thời thực hành quản lý context tinh gọn hơn mỗi khi làm việc với AI.

#### Một số hình ảnh khi tham gia sự kiện
![First Cloud AI Journey Meetup](/images/4-Event/event3.jpg)

> Tổng thể, ba giờ đồng hồ sáng thứ Bảy tại tầng 26 Bitexco mang lại giá trị vượt xa mong đợi, giúp tôi củng cố tư duy về bảo mật sớm, tối ưu chi phí ngữ cảnh và kỹ năng xây dựng AI Agent thực tế trên AWS.
