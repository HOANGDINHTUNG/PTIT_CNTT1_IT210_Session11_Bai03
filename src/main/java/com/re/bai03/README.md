# Bài tập 3 - Module Cấu hình thông số Bệnh viện (application.properties)

## 1. Mục tiêu bài tập

Bài tập giúp tìm hiểu cách Spring Boot quản lý cấu hình ứng dụng thông qua file `application.properties`.

Ngoài ra, bài tập còn giúp:
- Hiểu vai trò của file cấu hình
- Biết cách tách dữ liệu cấu hình khỏi code Java
- Hiểu cách sử dụng `@Value` để đọc dữ liệu từ file cấu hình

---

# 2. Vấn đề của Hard-code trong Java

Trong hệ thống hiện tại, lập trình viên đang viết trực tiếp thông tin bệnh viện trong code Java.

Ví dụ:
- Tên bệnh viện
- Hotline
- Địa chỉ Database Server

được ghi cố định trong source code.

Cách làm này gọi là:
## Hard-code

---

# 3. Tác hại của việc Hard-code

## 3.1 Khó bảo trì

Khi bệnh viện đổi tên:
- Phải mở nhiều file Java
- Tìm từng dòng code
- Sửa thủ công

Điều này:
- Tốn thời gian
- Dễ bỏ sót
- Dễ gây lỗi

---

## 3.2 Khó tái sử dụng

Nếu triển khai hệ thống cho:
- Chi nhánh khác
- Bệnh viện khác
- Môi trường khác

thì phải sửa lại source code.

Điều này làm giảm tính linh hoạt của ứng dụng.

---

## 3.3 Không an toàn

Một số thông tin như:
- IP Database
- Username
- Password
- API Key

không nên ghi trực tiếp trong code.

Nếu đưa lên GitHub:
- Dễ lộ thông tin hệ thống
- Gây mất an toàn bảo mật

---

## 3.4 Mỗi lần đổi cấu hình phải build lại project

Khi thay đổi:
- Hotline
- Tên bệnh viện
- IP Server

thì phải:
- Sửa code
- Build lại project
- Deploy lại hệ thống

Điều này không tối ưu.

---

# 4. Vai trò của application.properties

Spring Boot cung cấp file:
## application.properties

để lưu:
- Thông số hệ thống
- Cấu hình ứng dụng
- Dữ liệu môi trường

Ví dụ:
- Tên bệnh viện
- Hotline
- Port server
- Database URL

---

# 5. Lợi ích của application.properties

## 5.1 Dễ bảo trì

Chỉ cần sửa một file cấu hình thay vì sửa nhiều file Java.

---

## 5.2 Tách biệt cấu hình và logic chương trình

Code Java chỉ xử lý nghiệp vụ.

Thông tin cấu hình được quản lý riêng.

Điều này giúp:
- Source code sạch hơn
- Dễ đọc hơn
- Chuyên nghiệp hơn

---

## 5.3 Dễ triển khai nhiều môi trường

Có thể dùng:
- Development
- Testing
- Production

với các cấu hình khác nhau mà không cần sửa code.

---

## 5.4 Dễ thay đổi thông tin hệ thống

Khi bệnh viện đổi:
- Tên
- Hotline
- Server

chỉ cần cập nhật file properties.

---

# 6. Vai trò của @Value trong Spring Boot

Spring Boot hỗ trợ annotation:
## @Value

để đọc dữ liệu từ:
- application.properties
- application.yml

vào biến Java.

Nhờ đó:
- Không cần hard-code
- Dữ liệu được inject tự động

---

# 7. Ý nghĩa của @Component

`@Component` giúp Spring Boot:
- Tự động quản lý object
- Tự động tạo Bean
- Cho phép inject dữ liệu cấu hình

Khi ứng dụng khởi động:
- Spring sẽ tạo object
- Đọc dữ liệu từ properties
- Gán vào các biến Java

---

# 8. Quy trình hoạt động

## Bước 1
Khai báo dữ liệu trong:
`application.properties`

---

## Bước 2
Spring Boot đọc file cấu hình khi khởi động.

---

## Bước 3
`@Value` lấy dữ liệu từ properties.

---

## Bước 4
Component sử dụng dữ liệu để hiển thị hoặc xử lý nghiệp vụ.

---

# 9. Kết luận

Việc sử dụng `application.properties` giúp:
- Loại bỏ hard-code
- Dễ bảo trì hệ thống
- Dễ triển khai nhiều môi trường
- Tăng tính chuyên nghiệp
- Tăng tính bảo mật

Kết hợp với:
- `@Value`
- `@Component`

Spring Boot giúp việc quản lý cấu hình trở nên đơn giản và hiệu quả hơn rất nhiều.