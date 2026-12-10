<p align="center"><img src="docs/assets/icon.svg" alt="SellingTicket" width="96" height="96"></p>

# SellingTicket (TicketBox) - web bán vé sự kiện

[English](README.md) | **Tiếng Việt** | [Kiến trúc](docs/ARCHITECTURE.md)

Ứng dụng web Servlet/JSP (Jakarta EE 10, Tomcat) bán vé sự kiện: khách xem sự kiện và mua vé, thanh toán chuyển khoản được xác nhận qua webhook SePay; nhà tổ chức quản lý sự kiện; admin duyệt sự kiện; nhân sự check-in vé. Dự án môn PRJ301 (nhóm 4, theo tên thư mục trong tài liệu có sẵn).

## Tính năng

- Vai trò trong code: customer, organizer, admin, support_agent; staff theo từng sự kiện qua bảng `EventStaff`.
- Xác thực: đăng ký, đăng nhập bằng session và JWT cookie, Google OAuth, đổi mật khẩu, theo dõi số lần đăng nhập sai.
- Sự kiện và loại vé: xem, tạo, sửa (organizer), duyệt hoặc từ chối (admin), danh mục, upload media (Cloudinary).
- Thanh toán đặt vé với giữ chỗ nguyên tử (`UPDLOCK, HOLDLOCK`) để không bán vượt vé; voucher.
- Thanh toán: nhà cung cấp cắm được (SePay QR / chuyển khoản), webhook SePay có kiểm tra API key và chống trùng, kiểm tra trạng thái thanh toán, admin xác nhận thủ công.
- Vé của tôi, xác nhận đơn, check-in vé cho organizer và staff.
- Ticket hỗ trợ, chat trực tiếp qua WebSocket, thông báo, nhật ký hoạt động.
- Dashboard admin và organizer: người dùng, sự kiện, đơn hàng, voucher, báo cáo, cài đặt, đội ngũ.
- Bảo mật: CSRF filter, filter xác thực và phân quyền, security headers, chặn truy cập trực tiếp file JSP.

## Công nghệ

Java 17, Jakarta Servlet 6.0, JSP với JSTL và custom tag, Tomcat, Microsoft SQL Server (JDBC), jBCrypt, JWT HMAC-SHA256 tự viết, Cloudinary SDK, Ant qua NetBeans. Thư viện được `nbproject/project.properties` trỏ tới `SellingTicketJava/src/webapp/WEB-INF/lib`, nhưng repo không commit file jar nào nên bạn phải tự bổ sung (API Servlet/JSP/JSTL, jBCrypt, mssql-jdbc, Cloudinary, httpclient được liệt kê ở đó).

## Kiến trúc tóm tắt

Filter (cache, security headers, CSRF, auth, quyền organizer và staff) đứng trước các controller chia theo vai trò; controller gọi service; service gọi DAO qua `DBContext` có pool nhỏ. Nhà cung cấp thanh toán đăng ký trong một factory. Endpoint WebSocket phục vụ chat hỗ trợ. Chi tiết: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Bộ tài liệu tiếng Việt có sẵn: `SellingTicketJava/docss/`.

## Chạy cục bộ

Yêu cầu: JDK 17, Apache Tomcat 10.x, SQL Server, NetBeans (Ant).

1. Tạo CSDL: chạy `SellingTicketJava/database/schema/full_reset_seed.sql` (tạo lại `SellingTicketDB`, bảng, index và dữ liệu mẫu). Chỉ cần schema thì dùng `ticketbox_schema.sql` (xem `SellingTicketJava/database/README.md`).
2. Điền giá trị của bạn vào các file properties trong `SellingTicketJava/src/java/` (`db.properties`, `seepay.properties`, `cloudinary.properties`, `google-oauth.properties`). Không commit thông tin thật. Biến môi trường `TICKETBOX_JWT_SECRET`, `TICKETBOX_ADMIN_KEY`, `TICKETBOX_PLATFORM_FEE_RATE` được `AppConstants` đọc.
3. Mở `SellingTicketJava` bằng NetBeans, Clean and Build, Run trên Tomcat. Redirect URI Google trong tài liệu giả định `http://localhost:8080/SellingTicketJava`.

## Cấu trúc thư mục

```
SellingTicketJava/
  src/java/com/sellingticket/   controller, service (payment/), dao, model, filter, security, util, websocket
  src/webapp/                   trang JSP (admin, organizer, staff), WEB-INF (web.xml, tags, lib), assets
  database/                     README và schema/ (README còn nhắc migrations/ và seeds/ nhưng repo không có)
  docss/                        bộ tài liệu hướng dẫn tiếng Việt có sẵn (00 đến 18)
full_reset_seed.sql             một phiên bản khác của script reset và seed ở thư mục gốc (khác bản trong database/schema)
```

## Đóng góp (theo lịch sử git)

2 commit, đều từ tài khoản của chủ repo. Số liệu lấy từ `git log`.
