# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## 1. Phương án lựa chọn: Phương án B

**Lý do chọn Phương án B:**
- **Khả năng nắm bắt ngữ cảnh toàn cục (Global Context):** Antigravity (với phiên bản 1.23+) có khả năng index toàn bộ codebase. Điều này cực kỳ quan trọng đối với luồng thanh toán (Checkout Flow) vì logic không nằm tập trung mà trải dài từ Security Filter (xác thực), Controller (tiếp nhận), Service (xử lý nghiệp vụ) đến Repository (lưu trữ). AI có thể tự truy vết mối quan hệ giữa các thành phần này để đưa ra cái nhìn tổng thể.
- **Tính chuyên nghiệp và nhất quán:** Bằng cách sử dụng Prompt "Act as a System Analyst", chúng ta định hướng AI tập trung vào việc trích xuất logic nghiệp vụ thay vì chỉ giải thích code thuần túy. Kết quả đầu ra sẽ tuân thủ đúng định dạng SRS (Pre-conditions, Main flow, Exceptions), giúp tiết kiệm thời gian biên tập lại.
- **Hiệu suất làm việc:** Thay vì phải mở từng file và ghép nối thủ công, Antigravity tự động hóa việc đọc và phân tích luồng đi của dữ liệu thông qua các lớp (layers), giúp giảm thiểu sai sót do con người bỏ lỡ thông tin.

## 2. Phân tích lỗ hổng và rủi ro của các phương án còn lại

### Phương án A (Mở lần lượt từng file trong VSCode + Copilot Chat)
- **Rủi ro thất thoát ngữ cảnh (Context Loss):** Khi yêu cầu giải thích từng đoạn code riêng lẻ, AI chỉ hiểu được logic cục bộ của file đó. Nó sẽ khó có thể nhận ra sự liên kết ngầm định (ví dụ: một attribute được set trong JWT Filter và được dùng ở Controller).
- **Gánh nặng tổng hợp (Synthesizing Overhead):** Người thực hiện phải tự mình chắp vá các câu trả lời rời rạc thành một luồng hoàn chỉnh. Việc này dễ dẫn đến sai lệch logic hoặc bỏ sót các bước chuyển giao dữ liệu quan trọng giữa các Service.

### Phương án C (Copy-paste thủ công vào ChatGPT/Gemini)
- **Giới hạn của việc lựa chọn thủ công:** Người dùng thường chỉ copy những file họ "nghĩ" là quan trọng. Trong các dự án lớn, một logic nghiệp vụ có thể bị ảnh hưởng bởi các file cấu hình, Constants, hoặc các Utility classes mà người dùng vô tình bỏ qua, dẫn đến tài liệu SRS bị thiếu sót.
- **Rủi ro bảo mật:** Việc đưa mã nguồn dự án lên giao diện web công cộng (nếu không dùng bản Enterprise) tiềm ẩn nguy cơ rò rỉ dữ liệu nhạy cảm của công ty.
- **Thiếu tính cập nhật:** Nếu code thay đổi, việc copy-paste lại 5-10 file rất tốn công so với việc chỉ cần yêu cầu AI phân tích lại dựa trên index đã có sẵn trong workspace.
