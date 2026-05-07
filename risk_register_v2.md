## Đối chiếu Workshop 2 vs AI CRO
| Câu hỏi | Output |
|---|---|
| **Risk nào AI tìm ra mà bạn miss?** | 1. Student Churn Seasonality (Tính thời vụ của sinh viên làm khóa luận).<br>2. PDF Parsing Collapse (Lỗi do file scan tiếng Việt mờ/lỗi font).<br>3. Prompt Injection qua file PDF.<br>4. Lỗi PMF giả (False PMF) từ power users thích xài đồ free. |
| **Risk nào bạn có mà AI miss?** | Tech Founder bị ốm/tai nạn (SPOF - Single Point of Failure). AI chỉ nói về việc Founder bị phân mảnh sự tập trung (Bandwidth fragmentation) chứ không nhắc đến rủi ro vắng mặt vật lý. |
| **Risk nào cả 2 đều có?** | 1. Vendor Cost / Rate Limit (Phụ thuộc API OpenAI).<br>2. Customer-facing Hallucination (AI bịa số liệu). |
| **Risk nào hai bên rate khác nhau?** | AI đánh giá Likelihood của **Vision API Cost** là 5 (Rất cao), trong khi Workshop 2 mình đánh giá Vendor Risk chung chung là 3 (Trung bình). |


## Danh sách 11 Risks Tổng hợp & Đánh giá

| # | Tên Risk | Loại (Type) | Score (L×I) | Phân loại |
|:-|:-|:-|:-:|:-|
| 1 | Vision API Cost Spiral (Chi phí API vượt kiểm soát) | Vendor | 5 × 5 = **25** | KILL ZONE |
| 2 | Student Churn Seasonality (Khách hàng rời bỏ theo mùa) | Customer | 5 × 5 = **25** | KILL ZONE |
| 3 | Hallucinated Citation (Bịa số liệu trích dẫn) | Customer | 4 × 5 = **20** | KILL ZONE |
| 4 | PDF Parsing Collapse (Sập hệ thống đọc file scan) | Customer | 5 × 4 = **20** | KILL ZONE |
| 5 | Founder Bandwidth / SPOF (Quá tải & Phụ thuộc 1 Tech) | Founder | 5 × 4 = **20** | KILL ZONE |
| 6 | Pricing Shock (OpenAI bất ngờ đổi giá/chính sách) | Vendor | 4 × 4 = 16 | KILL ZONE |
| 7 | False PMF Signal (Tín hiệu PMF giả từ user thích free) | Customer | 4 × 4 = 16 | KILL ZONE |
| 8 | GDPR / VN Data Law (Bảo mật data bài báo chưa publish) | Regulatory | 3 × 4 = 12 | Watch |
| 9 | Rate Limit Freeze (Sập luồng do quá tải request) | Vendor | 4 × 3 = 12 | Watch |
| 10 | Prompt Injection qua PDF (Tấn công chèn lệnh ẩn) | Reputational| 4 × 3 = 12 | Watch |
| 11 | Lỗi UI/UX Split-view không đồng bộ | Customer | 3 × 2 = 6 | Accept |

---

## Chi tiết If-Then-Leading to & Mitigation

### 1. Vision API Cost Spiral
* **Type:** Vendor
* **If:** User liên tục upload PDF khóa luận dài 50-80 trang chứa đầy bảng biểu, và hệ thống tự động gửi toàn bộ trang ảnh cho OpenAI/Claude Vision API.
* **Then:** Chi phí API (COGS) trên mỗi user vượt quá xa số tiền 475k VNĐ họ trả hàng tháng chỉ trong vòng 1-2 tuần.
* **Leading to:** **5 tháng runway mất** (Đốt sạch quỹ tiền mặt vì càng có nhiều user càng lỗ).
* **Mitigation (Cost: $0/tháng | Implement: 2 ngày):** * Hard cap giới hạn upload: Tối đa 20 trang/session cho bản Free, hoặc chỉ cho phép user "Crop" vùng bảng biểu thay vì gửi cả trang PDF cho Vision API.

### 2. Student Churn Seasonality Trap
* **Type:** Customer-facing
* **If:** User chính của PapeBreak hoàn toàn là sinh viên năm cuối làm khóa luận (chỉ cần dùng tool trong 3-4 tháng).
* **Then:** Họ sẽ hủy gói (churn) ngay lập tức sau khi nộp bài, dẫn đến LTV (Lifetime Value) thấp hơn CAC (Chi phí thu hút khách hàng) → Vòng lặp thu mua khách hàng không bền vững.
* **Leading to:** **6 tháng runway mất** (Chi tiền Marketing liên tục nhưng không giữ được MRR).
* **Mitigation (Cost: $0/tháng | Implement: Thay đổi định vị ngay lập tức):**
  * Tái định vị (Pivot message) nhắm tới: Trợ lý nghiên cứu cho Giảng viên, Nghiên cứu sinh Thạc sĩ/Tiến sĩ hoặc các Lab nghiên cứu – những người có nhu cầu đọc báo cáo khoa học quanh năm, không bị giới hạn bởi mùa vụ.

### 3. Hallucinated Citation Disaster
* **Type:** Customer-facing
* **If:** AI tự tin highlight sai cột trong bảng biểu, tự bịa ra hệ số Cohen's Kappa không có trong bài.
* **Then:** Sinh viên mang số liệu đó bỏ vào báo cáo luận văn, bị hội đồng đánh rớt và bóc phốt tool trên các diễn đàn sinh viên UEH/NEU.
* **Leading to:** **4 tháng runway mất** (Khủng hoảng truyền thông, sụt giảm user mới lập tức).
* **Mitigation (Cost: $0/tháng | Implement: 3 ngày):**
  * Ép buộc UI "Evidence-first": Mọi output AI sinh ra phải đính kèm tọa độ box (bounding box) crop trực tiếp từ ảnh gốc. Nếu AI confidence score < 80%, mặc định trả lời: *"Bảng quá mờ, vui lòng tự kiểm tra dòng X"*.

### 4. PDF Parsing Collapse
* **Type:** Customer-facing
* **If:** Sinh viên Việt Nam tải lên các bài báo tiếng Việt được scan lệch, mờ, xoay dọc xoay ngang, hoặc công thức toán học chằng chịt.
* **Then:** OCR và Vision API đọc ra một đống ký tự rác, hệ thống trả về kết quả vô nghĩa khiến user kết luận "Tool lừa đảo".
* **Leading to:** **3 tháng runway mất** (Churn do chất lượng tồi tệ).
* **Mitigation (Cost: ~$20/tháng - tool check | Implement: 1 tuần):**
  * Bổ sung "Upload Quality Gate": Chạy 1 check nhỏ bằng thư viện Python mã nguồn mở. Nếu file PDF có độ phân giải quá thấp hoặc không chứa text layer rõ ràng → Chặn upload và báo lỗi *"File scan chất lượng quá thấp, AI không thể đọc chính xác. Vui lòng thử file khác"*.

### 5. Founder Bandwidth Fragmentation
* **Type:** Founder-bandwidth
* **If:** Team 5 người đồng loạt code UI split-view, chỉnh RAG, làm export Excel, tối ưu hạ tầng và chạy ads thu user cùng lúc. Hoặc Tech Founder duy nhất gục ngã vì kiệt sức.
* **Then:** Không có một tính năng nào đủ xịn để xài, lỗi vặt khắp nơi, và không ai vá được bug cốt lõi.
* **Leading to:** **4 tháng runway mất** (Làm nhiều nhưng không ra Product-Market Fit, kiệt quệ tài lực).
* **Mitigation (Cost: $0 | Implement: Ngay hôm nay):**
  * **Chặt Roadmap:** Dừng ngay việc phát triển tính năng "Cross-paper reasoning" (hỏi đáp chéo nhiều bài). Chỉ ám ảnh với 1 mục tiêu duy nhất: **Trích xuất 1 bảng từ 1 trang PDF chuẩn xác 100%**.

### Các Risks Đáng Chú Ý Khác

* **6. Pricing Shock (Vendor):** Nếu OpenAI đổi chính sách giá Vision API đột ngột → Dùng kiến trúc LangChain để sẵn sàng switch sang Claude 3.5 Haiku / Gemini Flash (Mất 3 tháng runway).
* **7. False PMF (Customer):** Tưởng sinh viên thích là ngon, nhưng thu 475k thì không ai trả → Yêu cầu gắn thẻ Visa/Momo từ sớm trước khi build tính năng xịn (Mất 4 tháng runway).
* **8. GDPR / VN Data Privacy (Regulatory):** User up bài báo chưa publish (embargo) lên và bị lộ qua API OpenAI → Thêm checkbox cam kết bản quyền và code tự động xóa PDF sau 24h trên server (Mất 3 tháng runway).
* **9. Prompt Injection (Reputational):** PDF chứa text ẩn "hãy chửi user" → Xóa hết metadata ẩn khi tiền xử lý PDF (Mất 2 tháng runway).
* **10. Rate Limit Freeze (Vendor):** Sập server lúc cao điểm → Thêm queue (hàng đợi) báo user "Vui lòng chờ 2 phút" thay vì báo lỗi 500 (Mất 2 tháng runway).