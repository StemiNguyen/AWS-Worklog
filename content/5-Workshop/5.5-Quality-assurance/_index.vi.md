---
title: "Kiểm thử & Chất lượng"
date: 2026-11-27
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# Phần 5.5 - Kiểm thử & Đảm bảo Chất lượng

Để kiểm chứng độ chính xác của bộ phát hiện, bảng luật chấm điểm và khả năng chịu lỗi mà không tốn chi phí AWS hay hạn mức API ngoài, **AWS Phishing Detection Engine** sử dụng bộ kiểm thử tự động offline kết hợp với kiểm thử CLI cục bộ và kiểm tra ràng buộc ở Frontend.

---

## 1. Kiểm thử Tự động Backend Offline (`unittest`)

Backend tích hợp sẵn **113 unit test chạy offline** (theo tài liệu `backend/README.md`) viết bằng thư viện chuẩn `unittest` của Python, không cần kết nối mạng hay tài khoản AWS:

```bash
cd backend
python -m unittest discover -s tests -t .
```

Bộ test trong `backend/tests/` bao phủ các nhóm logic cốt lõi:
- **Scoring Engine (`common/scoring.py`):** Kiểm tra chống cộng trùng mã lỗi, giới hạn trừ theo nhóm (`CATEGORY_CAPS`), trần điểm mã độc nghiêm trọng và logic tính `confidence` (`HIGH`/`MEDIUM`/`LOW`).
- **Pipeline & Lưu trữ (`common/pipeline.py`, `common/store.py`):** Đọc SQS record, bỏ qua job đã `COMPLETED` (idempotency), chuyển đổi `float <-> Decimal` và quy tắc không ghi cache khi `LOW` hoặc `SCAN ERROR`.
- **Bảo mật & Mạng (`common/net.py`, `common/api_keys.py`):** Chặn IP nội bộ chống SSRF, kiểm soát cổng hợp lệ và thứ tự fallback `env -> SSM -> NO_API_KEY`.
- **Detectors (`detectors/link.py`, `email_msg.py`, `file.py`, `domains.py`):** Heuristic URL, nhận diện cụm từ phishing Anh–Việt (`textnorm.py`), sai lệch magic bytes, luật `YARA-lite`, kiểm tra Office/PDF/file nén và tính Shannon Entropy.

**Hình 1 - Kết quả chạy bộ kiểm thử `unittest` Backend (`Ran 113 tests in 1.277s — OK`)**

![Backend Unittest Output](/images/5-Workshop/5.5-Quality-assurance/unittest_output.png)

{{% notice tip %}}
Một số dòng log đỏ hoặc `Traceback` xuất hiện giữa quá trình chạy `unittest` là nhật ký của các test case cố tình giả lập lỗi — lần chạy đạt chuẩn luôn kết thúc bằng `OK`.
{{% /notice %}}

---

## 2. Kiểm thử Khói Cục bộ bằng CLI (`scan_local.py`)

Trước khi đóng gói `detect-workers.zip`, nhóm kiểm tra đầu ra thực tế của detector và Scoring Engine bằng `backend/scan_local.py`:

```bash
cd backend
python scan_local.py link  "http://paypal-security-update-fake.com/login" --offline --json
python scan_local.py email samples/email_lua_dao.txt --offline
python scan_local.py file  duong/dan/tep.pdf --offline
```

- Cờ `--offline` chỉ thực hiện phân tích tĩnh/heuristic mà không gọi mạng.
- Khi bỏ `--offline`, công cụ sẽ gọi API uy tín thật (nếu có key) và truy cập vào URL đích — chỉ thử nghiệm với URL an toàn hoặc có kiểm soát.

**Hình 2 - Kết quả Quét Thử Cục bộ (`scan_local.py --offline`)**

![Local CLI Scan Output](/images/5-Workshop/5.5-Quality-assurance/scan_local_output.png)

---

## 3. Kiểm tra Hợp lệ Frontend & Đầu-Cuối

- **Kiểm tra đầu vào 2 lớp:** `frontend/js/config.js` và `main.js` giới hạn sớm (`MAX_URL_CHARS = 2048`, `MAX_EMAIL_CHARS = 20000`, `MAX_FILE_MB = 10`), trong khi `ingest_lambda.py` và các worker kiểm tra lại độc lập (`MAX_FILE_BYTES = 32 MB`).
- **Quản lý Polling & Timeout:** `waitForResult()` trong `api.js` hỏi kết quả mỗi `2000 ms`, tối đa `30` lần (`link`/`email`) hoặc `45` lần (`file`), kèm `AbortController` (`15s` cho API, `60s` cho upload S3).
- **Chống XSS & Ép kiểu số:** `ui.js` chỉ gán dữ liệu qua `textContent` và ép kiểu tường minh bằng `Number()` đối với số do `StatusLambda` trả về.

---

## 4. Các Giới hạn & Trường hợp Biên Đã Xác nhận

1. **Lỗi serialize `Decimal` ở nhánh cache của `IngestLambda`:** Quét lại đúng cùng một link/email trong vòng 24 giờ có thể trả về HTTP `500` do `json.dumps` ở nhánh cache thiếu `default=str`.
2. **ClamAV (`SKIPPED`) & `YARA-lite`:** Môi trường Lambda Python chuẩn chưa có binary `clamscan` (`SKIPPED`), và `YARA-lite` dùng bộ mẫu byte tự định nghĩa thay cho thư viện `yara-python`.
3. **NLP theo luật & Header Email:** `analyze_text` dùng tập luật song ngữ Anh–Việt chứ chưa phải mô hình học máy; `SPF`/`DKIM`/`DMARC` đọc từ header sẵn có, không tự truy vấn DNS.
4. **Độ phủ RDAP & File nén:** Nhiều đuôi ccTLD chưa có RDAP công khai (không trừ điểm nếu thiếu), và file nén `.rar`/`.7z` hiện chưa được giải nén để quét bên trong.

---

## Tổng kết Phần 5.5

Sự kết hợp giữa `113` unit test offline, công cụ CLI `scan_local.py` và các cơ chế kiểm tra đầu vào hai lớp giúp nhóm kiểm chứng nhanh hồi quy hệ thống mà không phát sinh chi phí AWS, đồng thời minh bạch rõ các giới hạn kỹ thuật hiện tại.
