# Phân tích lỗi cấu hình Hibernate

## 1. Tại sao thiếu `hibernate.dialect` lại khiến Hibernate không thể khởi động?

Hibernate là một framework ORM (Object-Relational Mapping) được thiết kế để hoạt động độc lập với cơ sở dữ liệu (Database Independent). Tuy nhiên, mỗi hệ quản trị cơ sở dữ liệu (RDBMS) như MySQL, PostgreSQL, hay Oracle lại có những cú pháp SQL riêng biệt (ví dụ: cách thực hiện phân trang, các hàm ngày tháng, hoặc kiểu dữ liệu đặc thù).

**Hibernate Dialect** đóng vai trò là "thông dịch viên". Nó hướng dẫn Hibernate cách dịch các câu lệnh HQL (Hibernate Query Language) hoặc Criteria API sang ngôn ngữ SQL cụ thể của cơ sở dữ liệu mà ứng dụng đang kết nối.

Nếu không có `hibernate.dialect`, Hibernate sẽ không biết phải sử dụng cú pháp nào để giao tiếp với DB, dẫn đến việc không thể tạo ra các câu lệnh SQL hợp lệ, do đó nó bắt buộc người dùng phải khai báo rõ ràng (`explicitly set`) để đảm bảo tính toàn vẹn và chính xác.

## 2. Thuộc tính giúp Hibernate tự động tạo bảng từ Java Class

Để Hibernate tự động đồng bộ cấu trúc từ các Entity (như `Medicine`, `Prescription`) xuống Database, chúng ta sử dụng thuộc tính:

`hibernate.hbm2ddl.auto`

Các giá trị phổ biến bao gồm:
* `update`: Cập nhật cấu trúc bảng hiện có (không xóa dữ liệu).
* `create`: Luôn tạo mới bảng khi khởi chạy (xóa bảng cũ nếu tồn tại).
* `create-drop`: Tạo bảng khi khởi chạy và xóa bảng khi ứng dụng dừng.
* `validate`: Chỉ kiểm tra xem cấu trúc Java Class và Database có khớp nhau không.