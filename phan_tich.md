# Phân tích logic: Tích hợp Spring Security cơ bản

## 1. Nguyên nhân `/products` truy cập được không cần đăng nhập

Ban đầu project Spring Boot chưa tích hợp dependency `spring-boot-starter-security`, vì vậy ứng dụng chưa có cơ chế bảo mật mặc định của Spring Security.

Khi chưa có Spring Security, mọi request từ client sẽ được DispatcherServlet chuyển trực tiếp đến Controller tương ứng nếu URL khớp với mapping. Endpoint `/products` được khai báo bằng `@GetMapping("/products")`, nên bất kỳ ai truy cập URL này đều có thể nhận được danh sách sản phẩm.

Nói cách khác, hệ thống chỉ xử lý request ở tầng Controller mà không có tầng kiểm tra xác thực trước đó. Do đó, ứng dụng không biết người dùng là ai, đã đăng nhập hay chưa, và có được phép xem dữ liệu sản phẩm hay không.

## 2. Rủi ro bảo mật

Vì `/products` hiển thị danh sách sản phẩm trong kho, nếu endpoint này công khai thì bất kỳ người nào có URL đều có thể xem dữ liệu. Điều này có thể dẫn đến lộ thông tin hàng hóa, ảnh hưởng đến nghiệp vụ quản lý kho và làm giảm tính an toàn của hệ thống.

## 3. Hướng khắc phục

Để khắc phục, cần thêm dependency `spring-boot-starter-security` vào project. Khi dependency này được thêm vào, Spring Security sẽ tạo một filter chain để kiểm tra request trước khi request đi vào Controller.

Sau đó, cấu hình `SecurityFilterChain` để:

- Cho phép truy cập công khai vào đường dẫn `/`.
- Yêu cầu tất cả request còn lại phải được xác thực bằng `authenticated()`.
- Bật form login mặc định để người dùng có thể đăng nhập.
- Cấu hình tài khoản `admin` và mật khẩu `password123` trong file `application.properties`.

Với cấu hình này, người dùng có thể truy cập trang chủ `/` mà không cần đăng nhập, nhưng khi truy cập `/products`, hệ thống sẽ yêu cầu đăng nhập trước. Sau khi đăng nhập thành công bằng tài khoản hợp lệ, người dùng mới có thể xem danh sách sản phẩm.