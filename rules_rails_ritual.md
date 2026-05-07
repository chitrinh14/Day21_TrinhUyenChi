**Dự án:** PapeBreak

**Risk lớn nhất:** AI hallucinate (bịa đặt) số liệu đánh giá hoặc kết quả nghiên cứu không có thật từ các bài báo khoa học.

### RULES

| Dòng | Yêu cầu | Nội dung thực tế |
| :--- | :--- | :--- |
| **Cấm cụ thể** | Vendor name + action | KHÔNG paste text từ PDF vào giao diện ChatGPT public/Claude web để trích xuất data thủ công. |
| **Allowed alternative**| Vendor + cost | DÙNG trực tiếp PapeBreak RAG pipeline (OpenAI API, budget test ~$25/tháng). |
| **Hậu quả vi phạm** | Concrete | Teammate review 1-1 → Reject Pull Request ngay lập tức. Hallucination do model generate sẽ được fix qua pipeline improvement. Hallucination do engineer bypass validator sẽ được xem là process violation. |
| **Update mechanism** | Notion link | Mọi thay đổi retrieval prompt, chunking logic hoặc hallucination validator phải update trong Notion ‘PapeBreak RAG Guidelines’ trước khi merge PR. |

### RAILS

* **Tool 1: Guardrails AI** (Open-source). Guardrails AI sẽ reject output nếu model tạo DOI, sample size, accuracy score hoặc citation không tồn tại trong retrieved chunk.
  * **Cost:** $0/tháng.
* **Tool 2: LangSmith** (Developer Plan của LangChain). LangSmith trace phải log rõ retrieval chunk ID, prompt version và final generated citation để debug hallucination
  * **Cost:** $39/tháng.

**Tổng cost RAILS:** $39/tháng.

### RITUAL

**Ritual hàng tuần:** 15 phút Code & Log Review vào chiều thứ Sáu hàng tuần với teammate.

**Required metrics:** 

“Trong tuần qua:
* có bao nhiêu hallucination logs?
* hallucination đến từ retrieval hay generation?
* validator có chặn thành công không?”

**Escalation trigger:** Nếu > 3 hallucination logs / 12 papers hoặc có hallucination leak ra production → freeze deployment cho đến khi update validator hoặc retrieval logic.