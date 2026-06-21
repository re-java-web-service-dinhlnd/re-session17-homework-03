## So sánh @Secured và @PreAuthorize trong phân quyền nâng cao

Đối với yêu cầu *"chỉ người tạo ra một tác vụ hoặc PO mới được phép xóa tác vụ đó"*, **`@PreAuthorize` chắc chắn là lựa chọn được ưu tiên hàng đầu** thay vì `@Secured`.

### 1. Sự khác biệt cốt lõi
* **`@Secured`:** Là annotation đời đầu của Spring Security. Nó rất thô sơ vì **chỉ hỗ trợ kiểm tra tĩnh dựa trên tên Vai trò (Role)** (Ví dụ: `@Secured("ROLE_PO")`). Nó hoàn toàn bất lực khi gặp các logic động cần kiểm tra dữ liệu thực tế tại thời điểm chạy (runtime).
* **`@PreAuthorize`:** Hỗ trợ ngôn ngữ biểu diễn **SpEL (Spring Expression Language)** cực kỳ mạnh mẽ. Nó cho phép truy cập vào tham số truyền vào của hàm (như `taskId`), gọi các Bean/Service khác để check DB, và lấy thông tin người dùng hiện tại từ Security Context (`principal`).

### 2. Lý do lựa chọn `@PreAuthorize` cho nghiệp vụ xóa task
Yêu cầu xóa task đòi hỏi một logic phức tạp kết hợp giữa **Quyền hạn (Role-based)** và **Sở hữu tài nguyên (Instance-based)**:
1. Kiểm tra xem user hiện tại có phải là `PO` hay không.
2. Nếu không phải `PO`, hệ thống phải vào DB kiểm tra xem `username` của người đang đăng nhập có trùng với `username` của người tạo ra `taskId` đó hay không.

`@Secured` không thể đọc được `taskId` từ tham số truyền vào, cũng không thể gọi sang `taskService` để đối chiếu, trong khi `@PreAuthorize` làm việc này rất dễ dàng thông qua cú pháp SpEL.