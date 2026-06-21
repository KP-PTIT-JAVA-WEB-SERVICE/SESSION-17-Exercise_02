## Phân tích logic lỗi trong JwtAuthenticationFilter

Lỗi `403 Forbidden` xảy ra do quy trình xác thực bị đứt gãy ngay tại bộ lọc (Filter) khiến thông tin người dùng không thể nạp vào ngữ cảnh bảo mật của Spring (`SecurityContextHolder`). Cụ thể:

### 1. Sự bất nhất trong tham số của `validateToken`
* Trong điều kiện `if`, hệ thống gọi hàm `tokenProvider.validateToken(jwt, null)`. 
* Việc truyền giá trị `null` thay vì một đối tượng `UserDetails` hợp lệ khiến cơ chế kiểm tra tính toàn vẹn của Token bị phá vỡ. Hàm `validateToken` (theo chuẩn quy ước) cần đối sánh tên người dùng (`username`) trong Token với tên người dùng thực tế trong hệ thống để đảm bảo Token đó thuộc về chính chủ. 

### 2. Hệ quả logic (Hiệu ứng Domino)
* Khi truyền `null`, hàm `validateToken` sẽ hoặc là trả về `false`, hoặc là ném ra ngoại lệ `NullPointerException` khi cố gắng gọi hàm `.getUsername()` từ biến `null`.
* Hệ quả là luồng xử lý bên trong khối `if` bị bỏ qua hoàn toàn. Dòng lệnh tải thông tin `UserDetails userDetails = userDetailsService.loadUserByUsername(username);` không bao giờ được chạm tới.

### 3. Nguyên nhân cốt lõi gây lỗi 403
Do khối lệnh bên trong `if` không chạy, đối tượng `UsernamePasswordAuthenticationToken` không được khởi tạo và cũng không được set vào `SecurityContextHolder.getContext().setAuthentication(...)`. Spring Security quét qua chuỗi lọc thấy `SecurityContext` trống rỗng, coi đây là một yêu cầu chưa xác thực và ngay lập tức từ chối truy cập bằng mã lỗi `403 Forbidden`.