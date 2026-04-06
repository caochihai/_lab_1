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
> *Câu trả lời của bạn*
Khi temperature thấp (0.0–0.5), câu trả lời có xu hướng ổn định, ít sáng tạo và gần như giống nhau giữa các lần gọi. Khi temperature tăng (1.0–1.5), câu trả lời trở nên đa dạng hơn, sáng tạo hơn nhưng cũng có thể kém chính xác hoặc lan man hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Câu trả lời của bạn*
Tôi sẽ chọn temperature khoảng 0.2–0.5 vì chatbot hỗ trợ khách hàng cần câu trả lời chính xác, nhất quán và dễ kiểm soát, không cần quá sáng tạo.
---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Câu trả lời của bạn*
Dựa trên pricing thực tế, GPT-4o thường đắt hơn khoảng 5–10 lần so với GPT-4o-mini (tùy input/output). Với workload lớn như trên, sự chênh lệch chi phí là rất đáng kể và có thể lên tới hàng chục lần chi phí mỗi tháng.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*
Dùng GPT-4o khi: Khi cần chất lượng cao như phân tích tài liệu phức tạp, reasoning sâu, hoặc các tác vụ quan trọng như y tế, pháp lý.

Dùng GPT-4o-mini khi: Khi cần scale lớn, chi phí thấp như chatbot cơ bản, FAQ, hoặc xử lý dữ liệu số lượng lớn.
---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Câu trả lời của bạn*
Streaming đặc biệt quan trọng trong các ứng dụng tương tác thời gian thực như chatbot, nơi người dùng cần phản hồi nhanh và cảm giác “AI đang suy nghĩ”. Nó giúp giảm perceived latency và cải thiện trải nghiệm người dùng. Ngược lại, non-streaming phù hợp khi cần xử lý batch, logging, hoặc khi toàn bộ câu trả lời cần hoàn chỉnh trước khi sử dụng, ví dụ như generate báo cáo hoặc lưu vào database.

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