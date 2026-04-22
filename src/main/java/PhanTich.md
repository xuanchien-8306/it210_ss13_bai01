1. Vì sao thiếu hibernate.dialect gây lỗi?
   Vì Hibernate cần biết loại CSDL (MySQL, PostgreSQL, …) để sinh SQL đúng cú pháp.
   Không có → không biết dùng chuẩn SQL nào → lỗi khi khởi tạo.

2. Thuộc tính tự tạo bảng
   hibernate.hbm2ddl.auto

create: tạo mới toàn bộ
update: cập nhật bảng (dùng phổ biến)
validate: kiểm tra
none: không làm gì

Thường dùng: update để tự tạo/cập nhật bảng từ Entity.