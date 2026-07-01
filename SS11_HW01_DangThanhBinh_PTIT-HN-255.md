# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Đáp án lựa chọn

- **Chọn: Phương án B**

## Lý do chọn phương án B

- **Role (Vai trò):** Chỉ định AI đóng vai _Senior Java Developer_ nên
  câu trả lời phù hợp với môi trường dự án.
- **Task (Nhiệm vụ):** Xác định rõ cần viết class `PaymentValidator`
  để kiểm tra thẻ tín dụng.
- **Context (Ngữ cảnh):** Nêu rõ hệ thống E-commerce và mục đích
  validate trước khi gọi API thanh toán.
- **Constraints (Ràng buộc):**
  - Java 17.
  - Dùng thuật toán Luhn.
  - Ném `IllegalArgumentException` khi dữ liệu rỗng hoặc chứa chữ
    cái.
- **Output Format (Định dạng đầu ra):**
  - Chỉ trả về mã nguồn Java trong một code block.
  - Không kèm giải thích.
- Prompt đầy đủ 5 thành phần nên giảm sai lệch, tạo kết quả đúng yêu
  cầu và dễ tích hợp vào dự án.

## Phân tích phương án A

- Prompt quá ngắn và thiếu ngữ cảnh.
- Không chỉ định phiên bản Java.
- Không có ràng buộc xử lý ngoại lệ.
- Không quy định định dạng đầu ra.
- AI có thể sinh mã nguồn thiếu kiểm tra lỗi hoặc không phù hợp chuẩn
  dự án.
- Dễ xảy ra sai lệch yêu cầu và kết quả không nhất quán.

## Phân tích phương án C

- Phạm vi yêu cầu vượt quá bài toán.
- Thêm SQL, Database và JDBC không liên quan đến nhiệm vụ.
- AI dễ tập trung vào phần phụ, làm giảm chất lượng class
  `PaymentValidator`.
- Tăng nguy cơ hallucination do tự suy diễn cấu trúc cơ sở dữ liệu
  hoặc cách triển khai.
- Kết quả dài, khó kiểm thử và không đúng mục tiêu ban đầu.

## Kết luận

- **Phương án B** là lựa chọn tối ưu vì đáp ứng đầy đủ cấu trúc Prompt
  gồm: **Role, Task, Context, Constraints và Output Format**, giúp AI
  tạo mã nguồn chính xác, nhất quán và phù hợp với yêu cầu của dự án.
