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
> Khi temperature thấp, phản hồi có xu hướng chính xác, ngắn gọn và ít khác biệt. Khi temperature tăng, câu trả lời trở nên đa dạng hơn, sáng tạo hơn và đôi khi dài dòng hơn. Ở temperature 1.5, mô hình dễ tạo ra các ý tưởng bất ngờ hoặc diễn đạt mang tính tự do hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature khoảng 0.0–0.3 để đảm bảo phản hồi ổn định, chính xác và ít biến động. Chatbot hỗ trợ khách hàng cần độ tin cậy cao, nên ưu tiên câu trả lời nhất quán và không sáng tạo quá mức.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Với cùng workload, GPT-4o sẽ đắt hơn GPT-4o-mini khoảng 0.010 / 0.0006 ≈ 16.7 lần. Vì chi phí chỉ phụ thuộc vào giá trên 1K token, hệ số tỷ lệ không đổi với cùng lượng token.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng khi cần độ chính xác, hiểu ngữ cảnh sâu và phản hồi phức tạp, ví dụ hỗ trợ kỹ thuật chuyên sâu hoặc tạo nội dung sáng tạo cho marketing. GPT-4o-mini phù hợp cho các tác vụ đơn giản, đáp ứng nhanh và tiết kiệm chi phí, như trả lời FAQ, định danh yêu cầu, hoặc chatbot cơ bản với khối lượng lớn.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi người dùng chờ phản hồi dài hoặc khi trải nghiệm tương tác theo thời gian thực, vì nó giúp giảm cảm giác trễ và giữ chân người dùng. Non-streaming phù hợp hơn cho những tình huống đơn giản, phản hồi ngắn hoặc khi độ ổn định và xử lý lỗi dễ kiểm soát hơn, chẳng hạn trong API batch hoặc khi kết quả cần được trả về một lần.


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
