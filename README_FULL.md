# Ứng Dụng Thương Mại Điện Tử - E-Commerce Platform

## I. MÔ TẢ TỔNG QUAN

Dự án này là một nền tảng thương mại điện tử hoàn chỉnh được xây dựng bằng công nghệ hiện đại. Ứng dụng cung cấp các tính năng mua bán sản phẩm trực tuyến, quản lý đơn hàng, xác thực người dùng bằng OTP, thanh toán qua Momo, gửi hóa đơn qua email, tương tác cộng đồng thông qua blog và bình luận, cùng với bảng điều khiển quản trị toàn diện.

Phiên bản: 1.0.0 (Beta)
Tác giả: NguyenHieuDavitDev
Ngôn ngữ: Vietnamese

---

## II. KIẾN TRÚC HỆ THỐNG

### 2.1 Tổng Thể

Dự án được chia thành 3 thành phần chính:

1. Backend API (NestJS) - Port 3001
2. Frontend Web Application (React + Vite) - Port 5173
3. MySQL Database

Sơ đồ kiến trúc:

```
┌─────────────────────────────────────────────────────┐
│           Client Layer (React + Vite)               │
│  - User Interface                                   │
│  - Product Browsing                                 │
│  - Shopping Cart & Checkout                         │
│  - User Dashboard & Admin Panel                     │
│  - Blog & Comments Section                          │
└────────────────────┬────────────────────────────────┘
                     │ HTTP/REST API (Axios)
                     │
┌────────────────────▼────────────────────────────────┐
│           API Server Layer (NestJS)                 │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ Modules:                                    │   │
│  │ - Authentication (JWT + OTP)                │   │
│  │ - Product Management                        │   │
│  │ - Order Processing                          │   │
│  │ - Payment (Momo Integration)                │   │
│  │ - Email Service (Invoice, OTP)              │   │
│  │ - Blog & Comments                           │   │
│  │ - User Management                           │   │
│  │ - Category Management                       │   │
│  │ - Flash Sale                                │   │
│  │ - Statistics & Reporting                    │   │
│  │ - Supplier Management                       │   │
│  │ - Role & Permission Management              │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
└────────────────────┬────────────────────────────────┘
                     │ TypeORM
                     │
┌────────────────────▼────────────────────────────────┐
│          Data Layer (MySQL Database)                │
│  - User Table                                       │
│  - Product Table                                    │
│  - Order & OrderItem Tables                         │
│  - Payment Transaction Table                        │
│  - OTP Table                                        │
│  - Blog & Comment Tables                            │
│  - Category & Category Product Tables               │
│  - Supplier Table                                   │
│  - Other Supporting Tables                          │
└─────────────────────────────────────────────────────┘
```

### 2.2 Flow Quy Trình Chính

#### Quy Trình Đăng Ký

User -> Frontend (nhập email/password)
      -> Backend (validate dữ liệu)
      -> Hash password (bcrypt)
      -> Lưu vào database
      -> Gửi OTP qua email
      -> Email Service (Nodemailer)
      -> User verify OTP
      -> Tài khoản được kích hoạt

#### Quy Trình Đặt Hàng & Thanh Toán

User -> Chọn sản phẩm
     -> Thêm vào giỏ hàng
     -> Điền thông tin giao hàng
     -> Chọn phương thức thanh toán (Momo)
     -> Frontend gửi request tới Backend
     -> Backend tạo đơn hàng
     -> Gọi Momo API để tạo link thanh toán
     -> User thanh toán qua Momo
     -> Momo callback tới Backend
     -> Cập nhật trạng thái đơn hàng
     -> Gửi email xác nhận hóa đơn
     -> Email Service gửi hóa đơn (PDF)

---

## III. CÁC TÍNH NĂNG NỔIBẬT

### 3.1 Xác Thực và Bảo Mật

Ứng dụng sử dụng JWT (JSON Web Token) kết hợp với OTP (One Time Password) cho bảo mật cao:

1. Đăng Ký:
   - Nhập email, mật khẩu, thông tin cá nhân
   - Mật khẩu được hash bằng bcrypt (salt rounds: 10)
   - Gửi OTP qua email người dùng
   - User xác thực OTP
   - Tài khoản được kích hoạt

2. Đăng Nhập:
   - Nhập email và mật khẩu
   - Xác minh thông tin tin cấp
   - Gửi OTP qua email (6 chữ số, hết hạn trong 5 phút)
   - User nhập OTP
   - Backend xác thực OTP
   - Phát hành JWT token (access token + refresh token)
   - Frontend lưu token vào localStorage
   - Sử dụng token trong header Authorization cho các request tiếp theo

3. Token Management:
   - Access Token: Thời gian sống 15 phút
   - Refresh Token: Thời gian sống 7 ngày
   - Tự động làm mới access token khi hết hạn

### 3.2 Thanh Toán Qua Momo

Tính năng thanh toán tích hợp Momo wallet:

1. Quy Trình:
   - Người dùng chọn phương thức thanh toán là Momo
   - Frontend gửi thông tin đơn hàng tới Backend
   - Backend tạo đơn hàng trong database (trạng thái: PENDING)
   - Backend gọi Momo API để tạo link thanh toán
   - Momo trả về link thanh toán
   - Frontend điều hướng user tới link Momo
   - User nhập thông tin Momo wallet và xác nhận
   - Momo gửi callback tới Backend
   - Backend cập nhật trạng thái đơn hàng thành CONFIRMED
   - Lưu thông tin giao dịch vào bảng PaymentTransaction
   - Gửi email xác nhận hóa đơn

2. Các Thông Tin Được Lưu:
   - Momo Transaction ID
   - Số tiền thanh toán
   - Trạng thái giao dịch (SUCCESS, FAILED, PENDING)
   - Thời gian giao dịch
   - Response từ Momo API

3. Xử Lý Lỗi:
   - Nếu Momo callback không nhận được: User có thể chọn "Kiểm tra lại thanh toán"
   - Backend sẽ query Momo API để kiểm tra trạng thái giao dịch
   - Cập nhật trạng thái đơn hàng tương ứng

### 3.3 Email Service - Gửi Hóa Đơn và OTP

Hệ thống email tích hợp đầy đủ:

1. Loại Email:
   - Welcome Email: Gửi khi đăng ký tài khoản
   - OTP Email: Gửi mã OTP khi đăng ký/đăng nhập
   - Order Confirmation: Xác nhận đơn hàng
   - Invoice Email: Gửi hóa đơn (PDF) sau khi thanh toán
   - Shipping Notification: Thông báo giao hàng
   - Delivery Confirmation: Xác nhận đã nhận hàng
   - Password Reset: Gửi link reset mật khẩu
   - Newsletter: Thông báo khuyến mãi

2. Hóa Đơn (Invoice):
   - Format PDF
   - Chứa thông tin đơn hàng đầy đủ
   - Thông tin sản phẩm (tên, giá, số lượng, thành tiền)
   - Tổng tiền hàng, phí vận chuyển, tổng cộng
   - Thông tin giao hàng
   - Ngày tạo hóa đơn
   - Được tạo bằng PDFKit/PDFMake

3. Configuration:
   - SMTP Server: Configurable via environment variables
   - Email Address: Từ .env
   - Password/API Key: Từ .env
   - Support multiple email templates

### 3.4 Quản Lý Sản Phẩm

Các tính năng quản lý sản phẩm toàn diện:

1. CRUD Operations:
   - Create: Thêm sản phẩm mới
   - Read: Xem danh sách, chi tiết sản phẩm
   - Update: Cập nhật thông tin sản phẩm
   - Delete: Xóa sản phẩm (soft delete)

2. Quản Lý Hình Ảnh:
   - Hỗ trợ upload multiple images
   - Lưu trữ trong thư mục /uploads/products
   - Hiển thị URL tĩnh thông qua Express.static

3. Tìm Kiếm và Lọc:
   - Tìm kiếm theo tên sản phẩm
   - Lọc theo danh mục
   - Lọc theo khoảng giá
   - Sắp xếp (giá, tên, ngày tạo, đánh giá)
   - Pagination

4. Tồn Kho (Inventory):
   - Theo dõi số lượng tồn kho
   - Cập nhật tồn kho khi tạo đơn hàng
   - Cảnh báo khi hết stock
   - Admin có thể thêm hàng

### 3.5 Quản Lý Đơn Hàng

Hệ thống quản lý đơn hàng đầy đủ:

1. Trạng Thái Đơn Hàng:
   - PENDING: Đơn hàng vừa tạo, chưa thanh toán
   - CONFIRMED: Đã thanh toán thành công
   - PROCESSING: Đang chuẩn bị hàng
   - SHIPPED: Đã gửi hàng (có mã tracking)
   - DELIVERED: Đã giao hàng thành công
   - CANCELLED: Đơn hàng bị hủy
   - REFUNDED: Hoàn tiền

2. Tính Năng:
   - Xem lịch sử đơn hàng
   - Xem chi tiết từng đơn hàng
   - Theo dõi trạng thái real-time
   - Hủy đơn hàng (nếu chưa shipped)
   - Yêu cầu hoàn tiền
   - Đánh giá sản phẩm sau khi nhận hàng
   - Tải hóa đơn (PDF)

3. Admin Functions:
   - Xem tất cả đơn hàng
   - Cập nhật trạng thái
   - Tạo mã tracking
   - Gửi thông báo cập nhật trạng thái
   - Xử lý hoàn tiền
   - Filter/Search đơn hàng

### 3.6 Blog và Bình Luận

Tính năng tương tác cộng đồng:

1. Blog:
   - Tạo, chỉnh sửa, xóa bài viết
   - Hỗ trợ rich text editor
   - Upload hình ảnh
   - Phân loại bài viết
   - Lịch sử xuất bản

2. Bình Luận:
   - Bình luận trên sản phẩm
   - Bình luận trên blog
   - Nested comments (trả lời bình luận)
   - Upload hình ảnh trong bình luận
   - Rating/vote bình luận
   - Admin moderator (duyệt bình luận trước khi hiển thị)
   - Xóa spam/offensive comments

### 3.7 Flash Sale

Tính năng khuyến mãi giới hạn thời gian:

1. Các Thông Tin:
   - Tên chương trình flash sale
   - Thời gian bắt đầu và kết thúc
   - Danh sách sản phẩm
   - Giá sale
   - Phần trăm chiết khấu
   - Số lượng hàng còn lại
   - Status (ACTIVE, INACTIVE, UPCOMING)

2. Frontend:
   - Hiển thị countdown
   - Hiển thị "FLASH SALE" badge
   - Ưu tiên hiển thị sản phẩm flash sale
   - Thông báo khi flash sale sắp bắt đầu

### 3.8 Danh Mục Sản Phẩm

Phân loại sản phẩm có cấu trúc:

1. Tính Năng:
   - Tạo danh mục cha/con
   - Hỗ trợ cây thư mục sâu
   - Gán sản phẩm vào danh mục
   - Tìm kiếm sản phẩm theo danh mục
   - Hiển thị số lượng sản phẩm trong danh mục

2. Ví Dụ Cấu Trúc:
   - Electronics
     - Computers
       - Laptops
       - Desktops
     - Mobile
     - Accessories

### 3.9 Quản Lý Người Dùng

Tính năng quản lý tài khoản:

1. User Profile:
   - Họ và tên
   - Email
   - Số điện thoại
   - Avatar
   - Địa chỉ (multiple addresses)
   - Ngày sinh
   - Giới tính
   - Ngày tham gia

2. Tính Năng:
   - Cập nhật thông tin cá nhân
   - Đổi mật khẩu
   - Reset mật khẩu
   - Upload avatar
   - Quản lý địa chỉ
   - Xem lịch sử mua hàng
   - Xem wishlist
   - Notification preferences

3. Admin Functions:
   - Xem danh sách người dùng
   - Xem chi tiết user
   - Suspend/Activate tài khoản
   - Xóa tài khoản
   - Gán role
   - Xem thống kê user

### 3.10 Phân Quyền (Role-Based Access Control)

Hệ thống phân quyền dựa trên role:

1. Các Role:
   - ADMIN: Toàn quyền quản lý hệ thống
   - MODERATOR: Kiểm duyệt nội dung
   - SUPPLIER: Nhà cung cấp hàng
   - USER: Người dùng thường

2. Permission Cho Mỗi Role:
   - ADMIN: Tất cả operations
   - MODERATOR: Duyệt blog, bình luận, xóa spam
   - SUPPLIER: Quản lý hàng của mình, xem doanh số
   - USER: Xem sản phẩm, đặt hàng, bình luận

3. Implementation:
   ```typescript
   @UseGuards(JwtAuthGuard)
   @Roles('ADMIN')
   @Post('products')
   createProduct() {
     // Chỉ ADMIN mới có thể tạo sản phẩm
   }
   ```

### 3.11 Thống Kê và Báo Cáo

Dashboard thống kê cho Admin:

1. Chỉ Số Chính:
   - Tổng doanh thu (hôm nay, tháng, năm)
   - Số đơn hàng (tổng, hoàn thành, hủy, đang chờ)
   - Số người dùng mới
   - Số khách hàng quay lại
   - Tỷ lệ chuyển đổi

2. Sản Phẩm:
   - Sản phẩm bán chạy nhất (Top 10)
   - Sản phẩm ít bán nhất
   - Sản phẩm hết stock
   - Sản phẩm sắp hết

3. Người Dùng:
   - Khách hàng mới
   - Khách hàng VIP
   - Tỷ lệ người dùng hoạt động
   - Địa phương khách hàng

4. Biểu Đồ:
   - Doanh thu theo ngày/tháng/năm (Chart.js)
   - Số đơn hàng theo trạng thái
   - Phân bố khách hàng theo tỉnh/thành phố

---

## IV. CÀI ĐẶT VÀ CHẠY DỰ ÁN

### 4.1 Yêu Cầu Hệ Thống

Trước khi cài đặt, hãy đảm bảo máy tính của bạn đã cài đặt:

1. Node.js (phiên bản 16.0.0 trở lên)
   - Download: https://nodejs.org/
   - Kiểm tra: `node --version` và `npm --version`

2. MySQL (phiên bản 5.7 trở lên)
   - Download: https://www.mysql.com/downloads/
   - Hoặc dùng XAMPP, WAMP có sẵn MySQL

3. Git (để clone repository)
   - Download: https://git-scm.com/

4. Text Editor/IDE (VS Code, WebStorm, etc.)
   - Khuyến nghị: Visual Studio Code

### 4.2 Hướng Dẫn Cài Đặt Backend

#### Bước 1: Clone Repository

```bash
cd /đường/dẫn/bạn/muốn
git clone https://github.com/NguyenHieuDavitDev/ecommerce.git
cd ProjectCuoiKy
```

#### Bước 2: Cài Đặt Dependency

```bash
cd backend
npm install
```

Lệnh này sẽ cài đặt tất cả package cần thiết từ package.json

#### Bước 3: Tạo Database

Mở MySQL client (cmd, terminal, hoặc MySQL Workbench) và chạy:

```sql
CREATE DATABASE ecommerce CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE ecommerce;
```

Hoặc nếu bạn có file migration, hãy chạy:

```bash
npm run typeorm migration:run
```

#### Bước 4: Cấu Hình Biến Môi Trường

Tạo file `.env` trong thư mục `backend/`:

```env
# Server Configuration
APP_PORT=3001
NODE_ENV=development

# Database Configuration
DB_TYPE=mysql
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_password
DB_NAME=ecommerce
DB_SYNCHRONIZE=true
DB_LOGGING=false

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRATION=900
JWT_REFRESH_EXPIRATION=604800

# Momo Payment Configuration
MOMO_MERCHANT_ID=your_momo_merchant_id
MOMO_MERCHANT_NAME=Your Store Name
MOMO_PARTNER_CODE=your_partner_code
MOMO_ACCESS_KEY=your_momo_access_key
MOMO_SECRET_KEY=your_momo_secret_key
MOMO_ENVIRONMENT=sandbox
MOMO_REDIRECT_URL=http://localhost:5173/checkout/payment-status

# Email Configuration
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USER=your_email@gmail.com
MAIL_PASSWORD=your_app_password
MAIL_FROM=noreply@ecommerce.com

# OTP Configuration
OTP_EXPIRY=300
OTP_LENGTH=6

# File Upload
UPLOAD_PATH=./uploads
MAX_FILE_SIZE=5242880

# CORS
CORS_ORIGIN=http://localhost:5173
```

Giải thích các biến:

- `APP_PORT`: Port chạy server (mặc định 3001)
- `DB_*`: Thông tin kết nối MySQL
- `JWT_SECRET`: Chuỗi bí mật để mã hóa JWT
- `JWT_EXPIRATION`: Thời gian sống access token (giây)
- `JWT_REFRESH_EXPIRATION`: Thời gian sống refresh token (giây)
- `MOMO_*`: Thông tin Momo (lấy từ merchant dashboard)
- `MAIL_*`: Thông tin email (Gmail cần tạo App Password)
- `OTP_*`: Cấu hình OTP (thời gian hết hạn, độ dài)

#### Bước 5: Chạy Migration (Nếu Có)

```bash
npm run typeorm migration:run
```

#### Bước 6: Chạy Backend

Development Mode (khuyến nghị):

```bash
npm run start:dev
```

Lệnh này sẽ:
- Compile TypeScript thành JavaScript
- Chạy server
- Tự động reload khi có thay đổi code

Bạn sẽ thấy output:

```
[Nest] 12345 - 01/07/2026, 10:30:00 AM     LOG [NestFactory] Starting Nest application...
[Nest] 12345 - 01/07/2026, 10:30:02 AM     LOG [InstanceLoader] AppModule dependencies initialized
Backend running on http://localhost:3001
```

#### Kiểm Tra Backend Chạy Thành Công

Mở browser hoặc Postman, truy cập:

```
GET http://localhost:3001
```

Nếu backend chạy thành công, bạn sẽ nhận được response.

### 4.3 Hướng Dẫn Cài Đặt Frontend

#### Bước 1: Cài Đặt Dependency

```bash
cd frontend
npm install
```

#### Bước 2: Cấu Hình API Backend URL

Tạo file `.env` trong thư mục `frontend/`:

```env
VITE_API_URL=http://localhost:3001
VITE_APP_NAME=E-Commerce
VITE_APP_VERSION=1.0.0
```

Hoặc cấu hình trong file `vite.config.js` nếu cần.

#### Bước 3: Chạy Frontend

Development Mode:

```bash
npm run dev
```

Bạn sẽ thấy output tương tự:

```
VITE v5.0.0 ready in 234 ms

Local:    http://localhost:5173/
Press q + enter to quit
```

#### Bước 4: Truy Cập Ứng Dụng

Mở browser, truy cập:

```
http://localhost:5173
```

### 4.4 Hướng Dẫn Chạy Lần Sau

Khi đã cài đặt xong, mỗi lần muốn chạy dự án:

#### Terminal 1 - Chạy Backend:

```bash
cd /đường/dẫn/ProjectCuoiKy/backend
npm run start:dev
```

#### Terminal 2 - Chạy Frontend:

```bash
cd /đường/dẫn/ProjectCuoiKy/frontend
npm run dev
```

Hoặc mở 2 terminal window riêng biệt.

### 4.5 Build cho Production

#### Backend:

```bash
cd backend
npm run build
npm run start:prod
```

#### Frontend:

```bash
cd frontend
npm run build
```

File được build sẽ nằm trong thư mục `frontend/dist/`. Deploy thư mục này lên web server (Nginx, Apache, etc.)

---

## V. API ENDPOINTS

### 5.1 Authentication Endpoints

```
POST /auth/register
Request:
{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}
Response:
{
  "success": true,
  "message": "OTP sent to email"
}

POST /auth/verify-otp
Request:
{
  "email": "user@example.com",
  "otp": "123456"
}
Response:
{
  "success": true,
  "message": "Email verified"
}

POST /auth/login
Request:
{
  "email": "user@example.com",
  "password": "password123"
}
Response:
{
  "accessToken": "jwt_token_here",
  "refreshToken": "refresh_token_here",
  "user": { ... }
}

POST /auth/verify-login-otp
Request:
{
  "email": "user@example.com",
  "otp": "123456"
}
Response:
{
  "accessToken": "jwt_token_here",
  "refreshToken": "refresh_token_here",
  "user": { ... }
}

POST /auth/refresh-token
Request:
{
  "refreshToken": "refresh_token_here"
}
Response:
{
  "accessToken": "new_jwt_token"
}

GET /auth/me
Headers: Authorization: Bearer <accessToken>
Response:
{
  "id": "user_id",
  "email": "user@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "role": "USER"
}

POST /auth/logout
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "message": "Logged out successfully"
}
```

### 5.2 Product Endpoints

```
GET /products
Query Parameters: page, limit, category, search, sort, minPrice, maxPrice
Response:
{
  "success": true,
  "data": [
    {
      "id": "product_id",
      "name": "Product Name",
      "description": "...",
      "price": 100000,
      "discount": 10,
      "stock": 50,
      "rating": 4.5,
      "images": [...]
    }
  ],
  "total": 100,
  "page": 1,
  "limit": 10
}

GET /products/:id
Response:
{
  "success": true,
  "data": { ... product details ... }
}

POST /products
Headers: Authorization: Bearer <accessToken>, Content-Type: multipart/form-data
Request: Form data với field: name, description, price, category_id, stock
Response:
{
  "success": true,
  "data": { ... created product ... }
}

PUT /products/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "data": { ... updated product ... }
}

DELETE /products/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "message": "Product deleted successfully"
}

POST /products/:id/images
Headers: Authorization: Bearer <accessToken>, Content-Type: multipart/form-data
Request: FormData { file: <file> }
Response:
{
  "success": true,
  "data": { ... product image ... }
}
```

### 5.3 Order Endpoints

```
POST /orders
Headers: Authorization: Bearer <accessToken>
Request:
{
  "items": [
    { "productId": "id", "quantity": 2 }
  ],
  "shippingAddress": "...",
  "paymentMethod": "MOMO"
}
Response:
{
  "success": true,
  "data": {
    "orderId": "order_id",
    "totalAmount": 500000,
    "status": "PENDING",
    "momoLink": "https://momo.vn/pay/..."
  }
}

GET /orders
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "data": [ ... list of user orders ... ]
}

GET /orders/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "data": { ... order details ... }
}

PUT /orders/:id
Headers: Authorization: Bearer <accessToken>
Request:
{
  "status": "SHIPPED"
}
Response:
{
  "success": true,
  "data": { ... updated order ... }
}

POST /orders/:id/cancel
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "message": "Order cancelled successfully"
}

GET /orders/:id/invoice
Headers: Authorization: Bearer <accessToken>
Response: PDF file download

POST /orders/momo-callback
Request:
{
  "orderId": "order_id",
  "transId": "momo_transaction_id",
  "amount": 500000,
  "resultCode": 0,
  "message": "Success"
}
Response:
{
  "success": true
}
```

### 5.4 Category Endpoints

```
GET /categories
Response:
{
  "success": true,
  "data": [ ... list of categories ... ]
}

GET /categories/:id/products
Query Parameters: page, limit, sort
Response:
{
  "success": true,
  "data": [ ... products in category ... ]
}

POST /categories
Headers: Authorization: Bearer <accessToken>
Request:
{
  "name": "Electronics",
  "description": "...",
  "parentId": null
}
Response:
{
  "success": true,
  "data": { ... created category ... }
}

PUT /categories/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "data": { ... updated category ... }
}

DELETE /categories/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true
}
```

### 5.5 Blog Endpoints

```
GET /blogs
Query Parameters: page, limit, search
Response:
{
  "success": true,
  "data": [ ... list of blogs ... ],
  "total": 50,
  "page": 1
}

GET /blogs/:id
Response:
{
  "success": true,
  "data": { ... blog details ... }
}

POST /blogs
Headers: Authorization: Bearer <accessToken>
Request:
{
  "title": "Blog Title",
  "content": "Blog content...",
  "category": "Technology"
}
Response:
{
  "success": true,
  "data": { ... created blog ... }
}

PUT /blogs/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "data": { ... updated blog ... }
}

DELETE /blogs/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true
}
```

### 5.6 Comment Endpoints

```
POST /comments
Headers: Authorization: Bearer <accessToken>
Request:
{
  "content": "Great product!",
  "rating": 5,
  "productId": "product_id"
}
Response:
{
  "success": true,
  "data": { ... created comment ... }
}

GET /comments?productId=:productId
Response:
{
  "success": true,
  "data": [ ... comments for product ... ]
}

PUT /comments/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true,
  "data": { ... updated comment ... }
}

DELETE /comments/:id
Headers: Authorization: Bearer <accessToken>
Response:
{
  "success": true
}
```

---

## VI. CÔNG NGHỆ SỬ DỤNG

### Backend Technology Stack

| Thành Phần | Công Nghệ | Phiên Bản |
|-----------|-----------|----------|
| Framework | NestJS | 11.0.1 |
| Runtime | Node.js | 16.0.0+ |
| Language | TypeScript | Latest |
| Database | MySQL | 5.7+ |
| ORM | TypeORM | 0.3.27 |
| Authentication | JWT + Passport | 11.0.1, 0.7.0 |
| Password Hash | bcrypt | 6.0.0 |
| HTTP Client | Axios | 1.12.2 |
| Email Service | Nodemailer | 6.9.14 |
| PDF Generation | PDFKit, PDFMake | 0.15.0, 0.2.20 |
| File Upload | Multer | 2.0.2 |
| Validation | Class-Validator | 0.14.2 |
| Data Transform | Class-Transformer | 0.5.1 |
| Linting | ESLint | 9.18.0 |
| Formatting | Prettier | Latest |

### Frontend Technology Stack

| Thành Phần | Công Nghệ | Phiên Bản |
|-----------|-----------|----------|
| Framework | React | 19.1.1 |
| Build Tool | Vite | Latest |
| Language | JavaScript | ES6+ |
| Routing | React Router | 7.9.4 |
| HTTP Client | Axios | 1.12.2 |
| UI Framework | Bootstrap | 5.3.8 |
| Icons | React Icons, FontAwesome | 5.5.0, 7.1.0 |
| Charts | Chart.js | 4.5.1 |
| DOM | React DOM | 19.1.1 |
| Linting | ESLint | 9.36.0 |

---

## VII. CẤU TRÚC THƯ MỤC

### Backend Structure

```
backend/
├── src/
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── jwt.strategy.ts
│   │   ├── jwt.guard.ts
│   │   ├── roles.decorator.ts
│   │   └── dto/
│   ├── product/
│   │   ├── product.entity.ts
│   │   ├── product-image.entity.ts
│   │   ├── product.controller.ts
│   │   ├── product.service.ts
│   │   └── dto/
│   ├── order/
│   │   ├── order.entity.ts
│   │   ├── order-item.entity.ts
│   │   ├── payment-transaction.entity.ts
│   │   ├── order.controller.ts
│   │   ├── order.service.ts
│   │   ├── order.constants.ts
│   │   └── dto/
│   ├── category/
│   ├── blogs/
│   ├── comments/
│   ├── users/
│   ├── roles/
│   ├── flashsale/
│   ├── supplier/
│   ├── verification/
│   ├── statistics/
│   ├── mail/
│   ├── app.module.ts
│   ├── app.controller.ts
│   ├── app.service.ts
│   └── main.ts
├── test/
│   └── app.e2e-spec.ts
├── uploads/
│   ├── products/
│   ├── blogs/
│   ├── comments/
│   └── suppliers/
├── fonts/
│   ├── Roboto-Regular.ttf
│   └── NotoSans-Regular.ttf
├── package.json
├── tsconfig.json
├── nest-cli.json
└── .env
```

### Frontend Structure

```
frontend/
├── src/
│   ├── api/
│   │   ├── client.js
│   │   ├── auth.js
│   │   ├── products.js
│   │   ├── orders.js
│   │   └── ...
│   ├── assets/
│   │   ├── images/
│   │   └── fonts/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   ├── ProductCard.jsx
│   │   ├── CartItem.jsx
│   │   └── ...
│   ├── layouts/
│   │   ├── MainLayout.jsx
│   │   ├── AdminLayout.jsx
│   │   └── ...
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Products.jsx
│   │   ├── ProductDetail.jsx
│   │   ├── Cart.jsx
│   │   ├── Checkout.jsx
│   │   ├── OrderHistory.jsx
│   │   ├── Blog.jsx
│   │   ├── Dashboard.jsx
│   │   └── ...
│   ├── App.jsx
│   ├── main.jsx
│   ├── App.css
│   └── index.css
├── index.html
├── vite.config.js
├── package.json
└── .env
```

---

## VIII. HƯỚNG DẪN SỬ DỤNG CHO END USER

### Đối với Khách Hàng

1. Đăng Ký Tài Khoản:
   - Click "Đăng ký"
   - Nhập email, mật khẩu, thông tin cá nhân
   - Nhận OTP qua email
   - Xác thực OTP
   - Tài khoản được kích hoạt

2. Đăng Nhập:
   - Click "Đăng nhập"
   - Nhập email và mật khẩu
   - Nhận OTP qua email
   - Nhập OTP
   - Được cấp JWT token

3. Mua Sắm:
   - Duyệt sản phẩm
   - Lọc theo danh mục, giá
   - Xem chi tiết sản phẩm
   - Thêm vào giỏ hàng
   - Xem giỏ hàng
   - Thay đổi số lượng
   - Tiến hành thanh toán

4. Thanh Toán:
   - Điền thông tin giao hàng
   - Chọn phương thức thanh toán (Momo)
   - Click "Thanh toán"
   - Được chuyển hướng tới Momo
   - Đăng nhập Momo wallet
   - Xác nhận thanh toán
   - Quay lại ứng dụng
   - Nhận email xác nhận hóa đơn

5. Theo Dõi Đơn Hàng:
   - Vào "Đơn hàng của tôi"
   - Xem danh sách đơn hàng
   - Click vào đơn hàng để xem chi tiết
   - Theo dõi mã tracking
   - Nhận thông báo cập nhật

### Đối với Quản Trị Viên

1. Đăng Nhập Admin:
   - Sử dụng tài khoản Admin (do sysadmin cấp)
   - Đăng nhập với OTP

2. Quản Lý Sản Phẩm:
   - Vào "Sản phẩm"
   - Xem, thêm, sửa, xóa sản phẩm
   - Quản lý hạng danh mục
   - Upload hình ảnh
   - Cập nhật tồn kho

3. Quản Lý Đơn Hàng:
   - Vào "Đơn hàng"
   - Xem tất cả đơn hàng
   - Filter theo trạng thái
   - Cập nhật trạng thái
   - Gửi thông báo cho khách hàng
   - Xử lý hoàn tiền

4. Quản Lý Người Dùng:
   - Vào "Người dùng"
   - Xem danh sách user
   - Xem chi tiết user
   - Suspend/Activate tài khoản
   - Xóa tài khoản

5. Xem Thống Kê:
   - Vào "Dashboard"
   - Xem doanh thu
   - Xem số đơn hàng
   - Xem biểu đồ bán hàng
   - Export báo cáo

---

## IX. TROUBLESHOOTING

### Backend Issues

1. Lỗi: "Cannot find module 'typeorm'"
   Giải pháp: Chạy `npm install` lại

2. Lỗi: "ECONNREFUSED - Database connection failed"
   Giải pháp:
   - Kiểm tra MySQL service đang chạy
   - Kiểm tra thông tin kết nối trong .env
   - Kiểm tra database đã được tạo

3. Lỗi: "Port 3001 is already in use"
   Giải pháp:
   - Thay đổi APP_PORT trong .env
   - Hoặc kill process đang sử dụng port 3001

4. Lỗi: "JWT_SECRET is undefined"
   Giải pháp: Thêm JWT_SECRET vào .env

5. Lỗi: "SMTP Connection Error"
   Giải pháp:
   - Kiểm tra MAIL_* config trong .env
   - Nếu dùng Gmail, tạo App Password
   - Kiểm tra tường lửa

### Frontend Issues

1. Lỗi: "Cannot GET /"
   Giải pháp: Kiểm tra backend có chạy không

2. Lỗi: "404 Not Found" khi gọi API
   Giải pháp: Kiểm tra VITE_API_URL trong .env

3. Lỗi: "Port 5173 is already in use"
   Giải pháp: Chạy `npm run dev -- --port 5174`

4. Lỗi: "Module not found"
   Giải pháp: Chạy `npm install` lại

5. Lỗi: "CORS error"
   Giải pháp: Kiểm tra backend CORS configuration

---

## X. TEST & QUALITY

### Backend Testing

```bash
# Chạy unit tests
npm run test

# Chạy test ở watch mode (tự động rerun khi code thay đổi)
npm run test:watch

# Xem code coverage
npm run test:cov

# Chạy E2E tests
npm run test:e2e

# Debug tests
npm run test:debug
```

### Code Formatting & Linting

```bash
# Format code theo Prettier
npm run format

# Check & fix ESLint errors
npm run lint
```

---

## XI. DEPLOYMENT

### Deploy Backend

1. Build:
   ```bash
   cd backend
   npm run build
   ```

2. Copy file lên server:
   ```bash
   scp -r dist/ user@server:/app/backend/
   scp .env user@server:/app/backend/
   scp package.json user@server:/app/backend/
   ```

3. SSH vào server và chạy:
   ```bash
   cd /app/backend
   npm install --production
   npm run start:prod
   ```

### Deploy Frontend

1. Build:
   ```bash
   cd frontend
   npm run build
   ```

2. Deploy thư mục `dist/` lên:
   - Netlify
   - Vercel
   - GitHub Pages
   - Hoặc web server tùy chỉnh

3. Cấu hình reverse proxy (Nginx):
   ```nginx
   server {
     listen 80;
     server_name yourdomain.com;
     
     location /api {
       proxy_pass http://backend-server:3001;
     }
     
     location / {
       root /var/www/ecommerce;
       try_files $uri /index.html;
     }
   }
   ```

---

## XII. FUTURE IMPROVEMENTS

### Các Tính Năng Được Lên Kế Hoạch

1. Mobile App (React Native)
2. Multi-language support (i18n)
3. Advanced analytics & machine learning
4. Real-time chat support
5. Video product reviews
6. Social media integration
7. Loyalty points program
8. Advanced recommendation engine
9. Subscription model
10. API GraphQL

---

## XIII. LIÊN HỆ VÀ HỖ TRỢ

- Author: NguyenHieuDavitDev
- GitHub: https://github.com/NguyenHieuDavitDev/ecommerce
- Email: your_email@example.com
- Issues: https://github.com/NguyenHieuDavitDev/ecommerce/issues

---

## XIV. LICENSE

UNLICENSED - All rights reserved

---

**Cập nhật cuối cùng: January 7, 2026**

