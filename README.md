# VSport
 
VSport là website thương mại điện tử bán đồ bóng đá, viết bằng Java Servlet và JSP. Người dùng xem và tìm sản phẩm, quản lý giỏ hàng, đặt hàng, theo dõi đơn hàng và đổi xu lấy mã giảm giá. Trang quản trị dành cho admin. Trạng thái đơn hàng được cập nhật theo thời gian thực qua WebSocket.
 
## Tính năng
 
- Danh mục giày, bóng, phụ kiện và sản phẩm theo đội bóng, có biến thể theo size
- Tìm kiếm, yêu thích và đánh giá sản phẩm
- Giỏ hàng, thanh toán và mã giảm giá
- Tích xu hằng ngày và đổi xu lấy mã giảm giá
- Quản lý đơn hàng, hủy đơn và yêu cầu trả hàng
- Cập nhật trạng thái đơn hàng theo thời gian thực qua WebSocket
- Chat
- Đăng nhập và quản lý hồ sơ cá nhân
- Khu vực quản trị cho admin
 
## Công nghệ
 
- Java Servlet, JSP
- MySQL
- WebSocket (`@ServerEndpoint`)
- GlassFish (`glassfish-web.xml`)
- NetBeans (project file trong `nbproject/`)
 
## Cấu trúc thư mục
 
```text
vsport/
├── src/java/
│   ├── controller/   # Servlet xử lý từng chức năng
│   ├── dao/          # Truy vấn cơ sở dữ liệu
│   ├── model/        # Lớp thực thể (sản phẩm, đơn hàng, người dùng, ...)
│   ├── websocket/    # Kênh cập nhật đơn hàng theo thời gian thực
│   ├── filter/       # Lọc request (mã hóa UTF-8)
│   ├── listener/     # Lắng nghe vòng đời ứng dụng
│   └── utils/
├── web/              # Trang JSP, CSS, JavaScript, hình ảnh
│   └── WEB-INF/
└── build.xml
```
 
## Cài đặt
 
1. Tạo cơ sở dữ liệu MySQL tên `vsport` chạy trên `localhost:3306`.
2. Import dữ liệu mẫu vào cơ sở dữ liệu.
3. Cập nhật thông tin kết nối MySQL trong lớp kết nối của project.
4. Mở project bằng NetBeans.
5. Build project và deploy lên GlassFish.
6. Truy cập ứng dụng trên trình duyệt.
 
## Tác giả
 
Lê Trung Kiên
 
