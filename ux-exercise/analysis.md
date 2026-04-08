# BÁO CÁO PHÂN TÍCH TRẢI NGHIỆM CHATBOT NEO - VIETNAM AIRLINES

**Người thực hiện:** Mai Việt Hoàng
**Mã số:** 2A202600476

---

## I. Phần 1: Khám phá (Exploration)

### 1. Định vị Marketing
* **Tên trợ lý:** Neo - Trợ lý thông minh.
* **Vai trò:** Hỗ trợ giải đáp thắc mắc của khách hàng mọi lúc, mọi nơi.
* **Công việc chính:** Tìm kiếm thông tin, đặt vé, kiểm tra chuyến bay, giải đáp thắc mắc về hành lý.

### 2. Trải nghiệm thực tế
* **Ưu điểm:** Phản hồi nhanh (khoảng 2 giây). Truy vấn có cấu trúc rõ ràng. Giải quyết tốt các quy định bay cụ thể (ví dụ: việc mang mắm tôm).
* **Hạn chế:**
    * **Lỗi chính tả:** Các từ thỉnh thoảng không có dấu cách (ví dụ: "braj ???").
    * **Lỗi kỹ thuật:** Khi trả lời có một số liên kết bị hỏng (die link), tuy nhiên hệ thống vẫn biết tự điều hướng về trang chủ.
    * **Kết nối con người:** Chuyển sang tư vấn bằng nhân viên thì phản hồi chậm.
    * **Giọng điệu:** Lịch sự nhưng rập khuôn và không cảm xúc.

---

## II. Phần 2: Phân tích 4 Paths (Luồng trải nghiệm)

| Tình huống | Trạng thái hệ thống | Phản ứng của người dùng |
| :--- | :--- | :--- |
| **Khi AI đúng** | Thông tin trình bày gọn gàng. | Tin tưởng và sử dụng kết quả. |
| **Khi AI không chắc chắn** | Đưa ra câu trả lời bao quát hoặc gợi ý tiếp theo (ví dụ: gợi ý vé HN-HCM, tra cứu theo số vé). | Người dùng nhận ra kết quả sai sau khi đọc lướt. Phải tự nghĩ từ khóa khác để hỏi lại từ đầu. |

### Đánh giá chuyên sâu:
* **Path tốt nhất:** Path 1, vì bản chất là Rule-based kết hợp NLP cơ bản nếu dùng từ khóa chuẩn.
* **Path yếu nhất:** Path 3, do thiếu bộ nhớ ngữ cảnh và thiếu vòng lặp phản hồi.
* **Khoảng trống kỳ vọng:** Nằm ở kỹ năng suy luận và hội thoại (conversational). Neo không trả lời được khi người dùng nói sai hoặc nói tắt.

---

## III. Phần 3: Sketch "Làm tốt hơn"

| Trạng thái hiện tại (As-is) | Đề xuất cải thiện (To-be) |
| :--- | :--- |
| **User:** "Muốn gặp người thật, mệt quá rồi". | **User:** "Tôi muốn gặp người thật". |
| **AI:** Trả lời ở ngữ cảnh cũ gây ức chế. | **AI:** "Tôi sẽ chuyển đoạn chat này đến nhân viên nhé!". |
| **Kết quả:** Bế tắc, không có nút thoát. | **UI:** Xuất hiện nút bấm "Gặp nhân viên" hoặc "Gọi tổng đài". |

---

## IV. Phần 4: Chia sẻ & Đề xuất (Share)

* **Nút thoát (Escape):** Thêm nút "Escape" để kết nối trực tiếp với người thật.
* **Tối ưu nội dung:** Bớt các câu trả lời FAQ dài dòng khi người dùng đang ức chế.
* **Ưu tiên nhận diện:** Cần ưu tiên nhận diện ý định "Thoát" cao hơn các từ khóa (keyword) thông thường.
* **Khắc phục lỗi logic:** Tránh tình trạng AI "ngáo" (tiếp tục tư vấn về mắm tôm khi khách đang bực muốn gặp người thật).
* **Chủ động hỗ trợ:** Đề xuất nhân viên tư vấn ngay khi AI nhận thấy người dùng đã hết kiên nhẫn.