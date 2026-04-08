# Phân tích chatbot VNA NEO

## 1) Đánh giá theo từng path trải nghiệm

| Path | Trải nghiệm thực tế (Evidence) | Nhận xét UX & Kỹ thuật |
|---|---|---|
| **1. Khi AI đúng** | Khi hỏi về chất lỏng hoặc giá vé Mỹ (ở ảnh trước), AI trả lời bằng dữ liệu có sẵn khá tốt. | **Tốt:** Đóng vai trò như một bộ máy tìm kiếm (search engine) trên tập dữ liệu FAQ hiệu quả. |
| **2. Khi không chắc** | User hỏi chặng bay cụ thể (HN - HCM ngày mai), AI không đưa ra lịch bay mà chỉ đưa link website bắt user tự tìm lại từ đầu. | **Yếu:** Thay vì gọi API lịch bay để hiển thị kết quả trực tiếp (smart), AI lại chọn cách "đẩy" user ra khỏi khung chat bằng một đường link chung chung. |
| **3. Khi AI sai** | User mắng "Tôi ghét Vietnam Airlines", AI phản hồi bằng câu chào mặc định vô hồn: "Xin chào. Xin cảm ơn bạn...". | **Gãy hoàn toàn:** AI không có bộ lọc cảm xúc (Sentiment Analysis). Trả lời theo kịch bản chuẩn mực khi khách hàng đang giận dữ làm tăng sự ức chế (friction). |
| **4. Khi mất tin** | User phàn nàn "trả lời lâu", "không muốn đặt ở đây nữa". AI im lặng rồi quay lại kịch bản cũ (scripted). | **Tệ:** Không có cơ chế nhận diện khách hàng sắp rời bỏ (churn detection) để kích hoạt hỗ trợ nhân viên ngay lập tức. |

## 2) Kết luận theo chất lượng xử lý

- **Path xử lý tốt nhất:** Path 1 (Khi AI đúng).  
  Sản phẩm này thực chất là một chatbot dựa trên kịch bản (Rule-based) nhiều hơn là Generative AI linh hoạt. Nó giỏi trong việc đưa ra các thông tin mang tính quy định/văn bản.

- **Path yếu nhất:** Path 3 (Khi AI sai) và Path 4 (Mất tin).  
  Hệ thống thiếu sự kết nối giữa chatbot và con người (không xác định được trạng thái cảm xúc của user, đặc biệt các trạng thái tiêu cực)

## 3) Kỳ vọng Marketing vs Thực tế

- **Marketing:** Hứa hẹn NEO là "Trợ lý ảo thông minh", "giải đáp thắc mắc hiệu quả và nhanh chóng".
- **Thực tế:** NEO chỉ là một giao diện chat cho trang FAQ. Khi user cung cấp thông tin cụ thể (chặng bay), nhưng chatbot không hỏi lại cho rõ hoặc gợi ý các chuyến bay; thời gian phản hồi lâu => UX không tốt 
