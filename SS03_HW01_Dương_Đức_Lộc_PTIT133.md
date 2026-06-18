# Đáp án lựa chọn: **B**

## Phân tích tại sao phương án B tối ưu nhất

Phương án B đáp ứng đầy đủ **5 thành phần cốt lõi của Prompt Engineering** gồm:

| Thành phần                    | Nội dung trong phương án B                                                                                                                               | Vai trò                                                                                                                                         |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Role (Vai trò)**            | "Hãy đóng vai trò là một Java Developer chuyên nghiệp"                                                                                                   | Định hướng AI trả lời theo góc nhìn của một lập trình viên giàu kinh nghiệm, giúp mã nguồn có chất lượng tốt hơn, tuân thủ các thực hành chuẩn. |
| **Goal (Mục tiêu)**           | "Viết class UserService xử lý đăng ký tài khoản (registerUser)"                                                                                          | Xác định rõ nhiệm vụ cần thực hiện, tránh việc AI sinh ra các thành phần không liên quan.                                                       |
| **Context (Ngữ cảnh)**        | "Dự án sử dụng Spring Boot 3.x và Java 17"                                                                                                               | Cung cấp môi trường công nghệ cụ thể để AI sử dụng đúng cú pháp, annotation và API tương thích.                                                 |
| **Constraint (Ràng buộc)**    | "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder" | Mô tả chính xác các quy tắc nghiệp vụ bắt buộc phải tuân thủ.                                                                                   |
| **Format (Định dạng đầu ra)** | "Trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước"                                                            | Đảm bảo đầu ra đúng nhu cầu sử dụng, dễ đọc, dễ học và giảm thời gian chỉnh sửa.                                                                |

### Vì sao B cho kết quả chính xác nhất?

Prompt B mô tả đầy đủ:

* Vai trò của AI.
* Mục tiêu cụ thể cần tạo.
* Bối cảnh công nghệ.
* Toàn bộ ràng buộc nghiệp vụ.
* Cách trình bày kết quả.

Nhờ đó AI có đủ thông tin để sinh ra lớp `UserService` gần như hoàn chỉnh ngay từ lần đầu tiên, giảm đáng kể việc phải sửa lại mã nguồn hoặc bổ sung yêu cầu sau đó.

---

## Phân tích phương án A chưa đạt chuẩn

**Prompt A:**

> "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

### Các thành phần có mặt

* Goal: Có (xử lý đăng ký tài khoản).
* Constraint: Có một phần (mã hóa mật khẩu, kiểm tra email).

### Các thành phần bị thiếu

| Thành phần thiếu    | Hệ quả                                                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Role                | AI không được định hướng đóng vai trò chuyên gia Java nên chất lượng thiết kế có thể không tối ưu.                        |
| Context             | Không nêu Java 17, Spring Boot 3.x nên AI có thể sử dụng cách triển khai không phù hợp với dự án.                         |
| Constraint chi tiết | Không chỉ rõ phải dùng `userRepository.existsByEmail()` hay ném `DuplicateEmailException`. AI có thể chọn giải pháp khác. |
| Format              | Không yêu cầu chú thích tiếng Việt hoặc cấu trúc lớp cụ thể nên đầu ra có thể không đúng mong muốn.                       |

### Kết luận

Prompt A quá ngắn, thiếu nhiều thông tin quan trọng nên kết quả dễ không đáp ứng đầy đủ yêu cầu nghiệp vụ.

---

## Phân tích phương án C chưa đạt chuẩn

**Prompt C:**

> "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

### Các thành phần có mặt

* Goal: Có (tạo hàm đăng ký tài khoản).
* Constraint: Có một phần (kiểm tra email và ném lỗi).
* Format: Có (code Java).

### Các thành phần bị thiếu

| Thành phần thiếu       | Hệ quả                                                                                                            |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Role                   | Không định hướng chuyên môn của AI.                                                                               |
| Context                | Chỉ nói Spring Boot chung chung, không có Java 17 hoặc Spring Boot 3.x.                                           |
| Constraint chưa đầy đủ | Không đề cập việc mã hóa mật khẩu bằng `PasswordEncoder`. Không yêu cầu sử dụng `userRepository.existsByEmail()`. |
| Format chưa chi tiết   | Chỉ yêu cầu code Java, không yêu cầu chú thích tiếng Việt hay cấu trúc OOP rõ ràng.                               |

### Kết luận

Prompt C tốt hơn A ở chỗ có chỉ định định dạng đầu ra và exception cần dùng, nhưng vẫn thiếu nhiều thông tin nghiệp vụ quan trọng nên kết quả có thể chưa hoàn chỉnh.

---
