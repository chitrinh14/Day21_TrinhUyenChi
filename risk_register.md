### Define 3 Risks

**1. Vendor Risk (OpenAI Vision API)**
* **If** [cause]: OpenAI đột ngột thay đổi policy tính phí đối với Vision API (tăng giá token hình ảnh lên 300%) hoặc siết chặt rate limit chặn các request xử lý PDF quá nặng (nhiều trang).
* **Then** [event]: Chi phí API (COGS) vượt quá doanh thu trên mỗi user (ARPU 475k VNĐ), buộc startup phải tạm đóng tính năng core hoặc gánh lỗ ròng trên mỗi lượt truy vấn bảng biểu của sinh viên.
* **Leading to** [runway lost]: **4 tháng runway mất** (Phải đền bù user, dừng thu MRR mới, và tốn kém nguồn lực dev để migrate pipeline sang Claude 3.5 Sonnet / Gemini Flash).

**2. Customer-facing AI Risk (Hallucination)**
* **If** [cause]: Model OCR + Vision parser tự sinh thêm 1 hàng hoặc 1 cột numeric khi đọc bảng merged-cell PDF scan >15 trang, dù source chunk không chứa dữ liệu đó.
* **Then** [event]: Sinh viên sử dụng số liệu sai này nộp báo cáo nghiên cứu dẫn đến bị đánh rớt môn/bài báo, gây phốt truyền thông trên các group đại học (Customer Churn hàng loạt) và yêu cầu refund quy mô lớn.
* **Leading to** [runway lost]: **2 tháng runway mất** (Sụt giảm hoàn toàn dòng tiền MRR tháng đó + chi phí đền bù/Marketing xử lý khủng hoảng tương đương 90 triệu đồng).

**3. Founder-bandwidth Risk (Single Point of Failure)**
* **If** [cause]: Tech Founder (người duy nhất nắm logic chia chunk PDF và code tích hợp Multimodal RAG) bị ốm hoặc tai nạn không thể làm việc trong 1 tuần vào đúng "mùa cao điểm" sinh viên làm luận văn.
* **Then** [event]: Bug tại async queue hoặc PDF chunking service làm request upload >25MB bị timeout và khiến toàn bộ extraction pipeline treo, nhưng không ai trong team (CS, Marketing) có khả năng can thiệp source code để hotfix.
* **Leading to** [runway lost]: **1.5 tháng runway mất** (Mất khách hàng tiềm năng cao điểm, lãng phí chi phí chạy ads thu hút user (CAC) đã chi trong tuần đó).

---

### Đánh giá Likelihood & Impact

| Risk | Likelihood (1-5) | Runway Lost | Impact (1-5) | Score (L × I) | Phân loại |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Vendor Risk** | 3 | 4 tháng | 4 | **12** | Mitigate |
| **2. Customer-facing AI** | 4 | 2 tháng | 4 | **16** | **KILL ZONE** |
| **3. Founder-bandwidth**| 3 | 1.5 tháng | 2 | **6** | Accept |

*(Bảng Impact check: <0.5 tháng = 1, 0.5-1.5 tháng = 2, 1.5-3 tháng = 3, 3-6 tháng = 4, >6 tháng = 5)*

---

### 2x2 Matrix & Kết luận

![alt text](image.png)

**KILL ZONE (Score ≥ 15):** Risk số 2 (Customer-facing AI - Lỗi AI bịa đặt số liệu/Hallucination).

Dựa trên ma trận, rủi ro về mặt đối mặt với khách hàng (Customer-facing) đang là mối đe dọa lớn nhất đối với sự sống còn của dự án.

* Lý do: Khả năng xảy ra rủi ro này rất cao (điểm 4 - vì các mô hình AI hiện nay vẫn thường xuyên bị ảo giác khi đọc hiểu các bảng biểu/ảnh phức tạp) và hậu quả cực kỳ nghiêm trọng (điểm 4 - làm mất uy tín trực tiếp với tệp sinh viên/nghiên cứu sinh, dẫn đến khủng hoảng truyền thông, tẩy chay và sụt giảm dòng tiền đột ngột).
