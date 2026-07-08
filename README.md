# 📱 Hệ Thống Quản Lý Cửa Hàng & Bán Hàng E-Commerce (Java Swing + Oracle DB)

Dự án này là một ứng dụng Desktop hoàn chỉnh được xây dựng trên nền tảng **Java Swing** hiện đại kết hợp với cơ sở dữ liệu **Oracle Database**. Ứng dụng cung cấp các phân hệ quản lý mạnh mẽ dành cho Admin, Nhân viên và giao diện tương tác mua sắm cho Khách hàng.

---

## 🛠️ Công Nghệ Sử Dụng (Tech Stack)

- **Ngôn ngữ**: Java 21 (JDK 21)
- **Framework & Quản lý dự án**: Maven (Project Object Model - `pom.xml`)
- **Giao diện người dùng (UI)**:
  - **FlatLaf (FlatLightLaf)**: Đem lại giao diện phẳng, hiện đại và chuyên nghiệp.
  - **JFreeChart**: Hiển thị biểu đồ phân tích thống kê kinh doanh trực quan.
  - **Swing Datetime Picker**: Bộ chọn thời gian/ngày tháng trực quan.
  - **Modal Dialog**: Quản lý hộp thoại động.
- **Cơ sở dữ liệu**: Oracle Database (kết nối qua **OJDBC8** driver).
- **Bảo mật**:
  - **jBCrypt**: Băm và xác thực mật khẩu an toàn.
  - **Token-based Authentication**: Quản lý phiên đăng nhập của người dùng.
- **Tiện ích khác**: **JavaMail API** (javax.mail) dùng để gửi mã OTP xác nhận tài khoản/khôi phục mật khẩu.

---

## 📁 Cấu Trúc Chi Tiết Thư Mục Dự Án (Project Structure)

Dưới đây là cấu trúc tổ chức mã nguồn của hệ thống:

```text
java-project-2025/
└── demoproject/
    ├── pom.xml                               # File cấu hình thư viện và build Maven
    └── src/
        └── main/
            ├── java/
            │   ├── com/mycompany/demoproject/
            │   │   ├── Demoproject.java       # Điểm chạy ứng dụng chính (Main class)
            │   │   └── ConcurrencyDemo.java   # Chương trình chạy demo luồng xử lý đồng thời
            │   │
            │   ├── ConnectDB/                 # Quản lý kết nối Cơ sở dữ liệu
            │   │   ├── ConnectionOracle.java  # Cấu hình kết nối Oracle Database cụ thể
            │   │   ├── ConnectionUtils.java   # Tiện ích mở/đóng kết nối JDBC
            │   │   └── TestDB.java            # File kiểm tra kết nối nhanh
            │   │
            │   ├── Common/                    # Các dịch vụ & Tiện ích dùng chung (Helper/Utility)
            │   │   ├── ConfigHelper.java      # Đọc và quản lý cấu hình hệ thống
            │   │   ├── EmailService.java      # Gửi mã OTP xác nhận qua Email
            │   │   ├── HashUtil.java          # Mã hóa mật khẩu bằng BCrypt
            │   │   ├── LoadingOverlay.java    # Hiệu ứng chờ tải dữ liệu (loading screen)
            │   │   └── TokenManager.java      # Lưu trữ và xác thực phiên đăng nhập hiện tại
            │   │
            │   ├── Model/                     # Các lớp Thực thể (Entity Model) đại diện bảng CSDL
            │   │   ├── SanPham.java           # Thông tin sản phẩm chung
            │   │   ├── BienTheSanPham.java    # Các biến thể của sản phẩm (màu sắc, kích cỡ, cấu hình)
            │   │   ├── LoaiSanPham.java       # Danh mục loại sản phẩm
            │   │   ├── SerialNumber.java      # Quản lý số IMEI/Serial của từng mặt hàng cụ thể
            │   │   ├── KhachHang.java         # Thông tin khách hàng
            │   │   ├── ChiNhanh.java          # Danh sách chi nhánh cửa hàng
            │   │   ├── DichVu.java            # Dịch vụ cung cấp (bảo hành, sửa chữa...)
            │   │   ├── CartItem.java          # Vật phẩm trong giỏ hàng
            │   │   └── CartManager.java       # Quản lý giỏ hàng của khách
            │   │
            │   ├── Controller/                # Tầng DAO (Data Access Object) xử lý logic tương tác CSDL
            │   │   ├── Admin/                 # Phân hệ xử lý dữ liệu của Admin/Manager
            │   │   │   ├── ChamCong/
            │   │   │   │   └── ChamCongDAO.java     # Quản lý ca làm việc, chấm công và bảng lương
            │   │   │   ├── BaoHanh/
            │   │   │   │   ├── BaoHanhDAO.java      # Nghiệp vụ tiếp nhận/xử lý bảo hành chung
            │   │   │   │   └── BaoHanhAdminDAO.java # Quản lý trạng thái và danh sách bảo hành từ Admin
            │   │   │   ├── DonDatHang/
            │   │   │   │   └── DonDatHangDAO.java   # Nghiệp vụ tạo đơn hàng, bán hàng, thanh toán
            │   │   │   ├── PhieuNhap/
            │   │   │   │   └── PhieuNhapDAO.java    # Nhập kho, quản lý chứng từ nhập từ nhà cung cấp
            │   │   │   ├── TonKho/
            │   │   │   │   └── TonKhoDAO.java       # Quản lý kiểm kho, luân chuyển kho giữa các chi nhánh
            │   │   │   ├── KhuyenMai/               # Quản lý các chương trình ưu đãi, giảm giá
            │   │   │   ├── DashboardDAO.java        # Truy vấn dữ liệu doanh thu, số liệu cho biểu đồ
            │   │   │   ├── HoaDonDAO.java           # Quản lý và tra cứu thông tin hóa đơn
            │   │   │   ├── KhachHangDAO.java        # Quản lý cơ sở dữ liệu khách hàng
            │   │   │   ├── NhanVienDAO.java         # Quản lý thông tin và tài khoản nhân viên
            │   │   │   └── PermissionService.java   # Xử lý phân quyền chi tiết cho tài khoản
            │   │   │
            │   │   ├── SignIn/                # Xử lý bảo mật & Xác thực tài khoản
            │   │   │   ├── AuthProcess.java     # Kiểm tra trạng thái token đăng nhập
            │   │   │   └── LoginProcess.java    # Xử lý thông tin đăng nhập từ màn hình Login
            │   │   │
            │   │   ├── SanPhamDAO.java        # Thao tác CSDL Sản phẩm
            │   │   ├── BienTheSanPhamDAO.java # Thao tác CSDL Biến thể sản phẩm
            │   │   ├── LoaiSanPhamDAO.java    # Thao tác CSDL Loại sản phẩm
            │   │   ├── SerialNumberDAO.java   # Thao tác CSDL Số Serial/IMEI
            │   │   ├── DichVuDAO.java         # Thao tác CSDL Dịch vụ cửa hàng
            │   │   ├── ChiNhanhDAO.java       # Thao tác CSDL Chi nhánh
            │   │   └── TonKhoDAO.java         # Thao tác CSDL Tồn kho
            │   │
            │   ├── View/                      # Tầng Giao diện (Java Swing Forms & Panels)
            │   │   ├── SignIn/                # Màn hình Đăng nhập
            │   │   ├── CreateAccount/         # Màn hình Đăng ký
            │   │   ├── ForgottedPassword/     # Màn hình Khôi phục mật khẩu qua mã OTP Email
            │   │   │
            │   │   ├── Admin/                 # Giao diện dành riêng cho Admin (Trang Quản Trị)
            │   │   │   ├── Main.java          # Frame chính chứa Sidebar Menu và các Panel nội dung
            │   │   │   ├── Menu.java          # Sidebar điều hướng
            │   │   │   ├── DashBoard/         # Báo cáo thống kê, biểu đồ doanh thu (JFreeChart)
            │   │   │   ├── CreateInvoice/     # Form tạo hóa đơn bán hàng trực tiếp tại quầy
            │   │   │   ├── Product/           # Quản lý thông tin, phân loại sản phẩm
            │   │   │   ├── Warehouse/         # Quản lý lượng hàng hóa thực tế
            │   │   │   ├── Procurement/       # Quản lý nhập hàng
            │   │   │   ├── Bill/              # Tra cứu và xuất hóa đơn
            │   │   │   ├── Customer/          # Quản lý và chăm sóc khách hàng
            │   │   │   ├── Employee/          # Quản lý hồ sơ nhân viên
            │   │   │   ├── Attendance/        # Giao diện chấm công và theo dõi ca làm việc
            │   │   │   ├── Service/           # Quản lý dịch vụ cửa hàng
            │   │   │   ├── Voucher/           # Thiết lập mã giảm giá, khuyến mãi
            │   │   │   └── Warranty/          # Quản lý tiếp nhận thiết bị bảo hành
            │   │   │
            │   │   └── Customers/             # Giao diện tương tác mua sắm dành cho Khách hàng
            │   │       ├── Main.java          # Giao diện mua sắm chính
            │   │       ├── ProductPanel/      # Danh sách sản phẩm, bộ lọc, xem chi tiết
            │   │       ├── Cart/              # Giỏ hàng cá nhân, tiến hành thanh toán trực tuyến
            │   │       ├── Warranty/          # Tự tra cứu hạn bảo hành theo IMEI sản phẩm
            │   │       ├── PurchaseHistory/   # Lịch sử đơn hàng đã mua
            │   │       ├── Promotion/         # Xem các chương trình khuyến mãi hiện hành
            │   │       ├── StockPanel/        # Kiểm tra nhanh số lượng sản phẩm ở từng chi nhánh
            │   │       └── UserAccount/       # Cập nhật thông tin hồ sơ khách hàng
            │   │
            │   │   # Các file cài đặt và kiểm thử CSDL trực tiếp trên Java
            │   ├── CheckDb.java               # Kiểm tra cấu trúc CSDL hiện tại
            │   ├── DeployUpdatedTrigger.java  # Tự động triển khai các Trigger lên Oracle DB từ Java
            │   ├── FixTrigger.java            # Công cụ sửa lỗi và đồng bộ hóa Trigger CSDL
            │   ├── TestDB.java                # Kiểm tra kết nối JDBC
            │   └── TestJDBC.java              # Đo hiệu năng truy vấn JDBC
            │
            └── resources/                     # Tài nguyên của ứng dụng (Assets)
                ├── Default/                   # Chứa Icon mặc định, cấu hình Theme (FlatLaf)
                └── Login/                     # Hình ảnh phục vụ cho giao diện Đăng nhập
```

---

## ⚙️ Các Phân Hệ Chính & Quy Trình Hoạt Động (Key Workflows)

### 1. Phân Hệ Xác Thực & Phân Quyền
- Khi ứng dụng khởi chạy (`Demoproject.java`), hệ thống sử dụng `AuthProcess.validateToken()` để kiểm tra token phiên làm việc hiện tại của người dùng.
- Tùy vào quyền hạn của tài khoản truy cập:
  - **ADMIN**: Mở bảng điều khiển quản trị (`View.Admin.Main`).
  - **CUSTOMER/EMPLOYEE**: Mở màn hình khách hàng tương ứng để tra cứu và mua sắm (`View.Customers.Main`).
  - **Khác**: Điều hướng người dùng về màn hình đăng nhập (`SignInView`).

### 2. Phân Hệ Quản Trị Viên (Admin Controls)
- **Báo cáo kinh doanh (Dashboard)**: Tích hợp KPI số liệu kết hợp biểu đồ động `JFreeChart` nhằm theo dõi doanh thu thực tế theo ngày/tháng/năm và xếp hạng sản phẩm bán chạy.
- **Quản lý Nhân sự & Chấm công**: Thiết lập ca làm việc, chấm công hàng ngày cho nhân viên và tự động tính toán bảng lương thông qua `ChamCongDAO`.
- **Thanh toán tại quầy (Create Invoice)**: Hỗ trợ Admin tạo nhanh đơn hàng khi bán trực tiếp cho khách tại cửa hàng, trừ tồn kho tương ứng của biến thể sản phẩm.

### 3. Phân Hệ Mua Sắm Khách Hàng (Customer Shopping UI)
- **Xem sản phẩm & Tồn kho**: Khách hàng có thể tìm kiếm sản phẩm và tra cứu trực quan số lượng tồn kho của từng biến thể theo từng chi nhánh cụ thể.
- **Giỏ hàng & Thanh toán**: Thêm sản phẩm vào giỏ hàng (`CartItem`), lựa chọn Voucher giảm giá và thực hiện thanh toán để sinh hóa đơn trong hệ thống.
- **Tra cứu bảo hành**: Khách hàng nhập số Serial/IMEI của sản phẩm để truy vấn thời hạn bảo hành thực tế.

---

## 🚀 Hướng Dẫn Cài Đặt & Chạy Dự Án

### Yêu Cầu Hệ Thống
1. **JDK**: Java 21 hoặc cao hơn.
2. **Database**: Oracle Database (đã cấu hình sẵn các bảng, trigger và stored procedures).
3. **IDE đề xuất**: NetBeans IDE, IntelliJ IDEA hoặc VS Code (đã cài Java Extension Pack).

### Các Bước Thực Hiện

1. **Clone dự án về máy**:
   ```bash
   git clone <url-cua-repository>
   ```

2. **Cấu hình kết nối Database**:
   Mở file kết nối cơ sở dữ liệu `ConnectionOracle.java` trong gói `ConnectDB` và điều chỉnh thông tin kết nối phù hợp với môi trường Oracle Database của bạn (URL, Username, Password).

3. **Cài đặt các Trigger cơ sở dữ liệu (Tùy chọn)**:
   Nếu cần khởi tạo hoặc cập nhật các trigger tự động trên Oracle DB, bạn có thể chạy trực tiếp file trợ giúp:
   - `DeployUpdatedTrigger.java` hoặc `FixTrigger.java` để tự động deploy các logic ràng buộc lên hệ quản trị cơ sở dữ liệu.

4. **Biên dịch và chạy ứng dụng**:
   Sử dụng Maven để build dự án từ thư mục `demoproject`:
   ```bash
   mvn clean install
   mvn exec:java -Dexec.mainClass="com.mycompany.demoproject.Demoproject"
   ```
