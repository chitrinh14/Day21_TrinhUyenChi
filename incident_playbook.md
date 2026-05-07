### Tình huống
9h30 sáng. Customer tweet screenshot: AI của PapeBreak bịa đặt thông tin sai về gói cước/policy cho khách. 200 retweets trong 30 phút. Đang có signal viral.

---

### Verify
- **Check log ở đâu:** Truy cập trực tiếp vào dashboard LangSmith. Filter theo khoảng thời gian timestamp trên tweet hoặc tìm exact match 1 cụm từ trong screenshot.
- **Cách verify (Thật vs Photoshop):** Mở `run_id` tương ứng trong LangSmith. Nếu phần "Output" của LLM ghi nhận chính xác đoạn text y hệt trong screenshot → **Lỗi thật**. Nếu không có log nào chứa đoạn text đó trong khoảng thời gian đó → **Photoshop / Fake**.

### Stop the bleeding
- **Lựa chọn:** Soft kill (Tạm tắt tính năng tự do chat/hỏi đáp policy với AI, hard-code giao diện trả về câu: *"Tính năng tư vấn đang bảo trì, vui lòng xem policy tại [Link]"*). Vẫn giữ nguyên luồng cốt lõi là upload PDF và trích xuất bảng biểu.
- **Lý do:** Vụ việc đang viral (200 RTs), chắc chắn sẽ có hàng chục user khác nhảy vào test thử để "bắt lỗi" AI tiếp. 
  - *Tại sao không Block 1 user?* Vô dụng, những người khác vẫn có thể tái hiện lỗi.
  - *Tại sao không Tighten prompt?* Sửa prompt khẩn cấp trong lúc hoảng loạn dễ gây ra lỗi dây chuyền (regression bug) khác.
  - *Tại sao không Hard kill?* Tắt toàn bộ web sẽ làm chết chùm các sinh viên đang chạy deadline khóa luận, dẫn đến phốt chồng phốt.

### Customer comm
*(Gửi DM trực tiếp cho user đăng tweet)*

"Chào bạn, mình là Chi — founder của PapeBreak. Mình vừa đọc được tweet của bạn về việc AI tư vấn sai policy. Lỗi hoàn toàn thuộc về mình khi chưa thiết lập guardrails đủ chặt cho trường hợp này. 

Mình đã tạm tắt tính năng chat đó để fix triệt để. Mình vừa trực tiếp refund 475.000 VNĐ (gói tháng) qua cổng thanh toán vào tài khoản của bạn hôm nay, đồng thời cộng thêm 3 tháng dùng miễn phí coi như lời xin lỗi. 

Mình rất muốn lắng nghe thêm feedback để khắc phục. Bạn có thể reply tin nhắn này, hoặc book mình cuộc gọi 5 phút ở đây nhé. Cảm ơn bạn đã chỉ ra lỗi này!"

### Public response

**Tweet từ account cá nhân của founder (Hoặc quote retweet bài gốc):**

> "Hi mọi người — mình là Chi, founder PapeBreak. Mình vừa thấy issue chatbot báo sai policy. Mình đã tạm tắt tính năng AI này để fix tận gốc lỗi hallucination. Sẽ có update trong 24h tới. Mình đang nhắn tin trực tiếp cho [@customer] để hoàn tiền và xử lý. — Chi"
