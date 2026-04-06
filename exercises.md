# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> *Tôi nhận thấy temperature càng thấp (0.0), câu trả lời càng mang tính xác định, rập khuôn và tập trung vào dữ kiện cố định. Khi temperature tăng dần lên mức cao (1.0 - 1.5), mô hình phản hồi đa dạng hơn, sáng tạo hơn trong cách dùng từ, nhưng đôi khi dễ bị lan man hoặc sinh ra thông tin kém tự nhiên.*

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Tôi sẽ đặt temperature ở mức thấp, khoảng 0.1 đến 0.3. Lý do là chatbot hỗ trợ khách hàng cần sự chính xác, nhất quán, chuyên nghiệp và phải tuân thủ đúng chính sách của công ty, chứ không cần sự sáng tạo hay bay bổng có thể dẫn đến việc đưa ra thông tin sai lệch cho khách hàng.*

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Theo bảng giá ước tính (GPT-4o giá 0.010 USD/1K token; GPT-4o-mini giá 0.0006 USD/1K token), chi phí của GPT-4o đắt gấp khoảng 16.67 lần (0.010 / 0.0006) so với GPT-4o-mini cho cùng một lượng workload.*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Dùng GPT-4o (Đắt nhưng xứng đáng): Khi hệ thống cần xử lý các tác vụ suy luận logic cực kỳ phức tạp, phân tích dữ liệu chuyên sâu, viết hoặc debug các đoạn code khó, hoặc cần độ hiểu biết ngữ cảnh đa ngôn ngữ tinh tế.Dùng GPT-4o-mini (Tốt hơn và tiết kiệm): Khi cần thực hiện các tác vụ khối lượng lớn, lặp đi lặp lại và không quá phức tạp như: tóm tắt văn bản, trích xuất thực thể (entity extraction), phân loại dữ liệu người dùng, hoặc các chatbot hỏi đáp cơ bản dựa trên tài liệu có sẵn.*

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Streaming đặc biệt quan trọng khi xây dựng các ứng dụng có giao diện trò chuyện trực tiếp (Chatbot UI/UX) vì nó giúp giảm mạnh thời gian chờ đợi nhận token đầu tiên (Time-To-First-Token). Việc nhìn thấy chữ hiện ra liên tục mang lại cảm giác hệ thống phản hồi tức thì, giữ chân người dùng. Ngược lại, non-streaming phù hợp hơn khi chạy các Data Pipeline ngầm (ETL), phân tích dữ liệu hàng loạt (batch processing), hoặc khi hệ thống backend cần nhận trọn vẹn một cấu trúc dữ liệu chuẩn (như file JSON đầy đủ) để code chạy phân tích các bước tiếp theo, vì việc stream từng phần JSON sẽ làm lỗi trình phân tích cú pháp (parser).*


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
