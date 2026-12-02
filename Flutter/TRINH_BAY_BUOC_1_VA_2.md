# TRÌNH BÀY CHI TIẾT: BƯỚC 1 & BƯỚC 2 (CHECKLIST ĐỀ CƯƠNG ĐATN)

> **Đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
> **Giáo viên hướng dẫn:** TS. Đỗ Oanh Cương — Khoa Công nghệ Thông tin, Trường Đại học Thủy Lợi  
> **Hình thức bài tập:** Thực hành nhóm (3–4 sinh viên) sử dụng AI IDE Antigravity  
> **Tài liệu đầy đủ (gồm cả Bước 3 MoSCoW & v1.0):** [CHECKLIST_PHAM_VI_DATN.md](./CHECKLIST_PHAM_VI_DATN.md)

---

## Mục lục

- [Mở đầu khi trình bày](#mở-đầu-khi-trình-bày)
- [BƯỚC 1: Đọc Đề Cương Với Antigravity](#bước-1-đọc-đề-cương-với-antigravity)
- [BƯỚC 2: Lập Checklist 3 Trụ Cột (73 hạng mục)](#bước-2-lập-checklist-3-trụ-cột-73-hạng-mục)
  - [Trụ cột 1: Technology (28 hạng mục)](#trụ-cột-1-technology-công-nghệ--28-hạng-mục-tech-01--tech-28)
  - [Trụ cột 2: API Integration (27 hạng mục)](#trụ-cột-2-api-integration-hạ-tầng-api--27-hạng-mục-api-00--api-26)
  - [Trụ cột 3: UI (18 hạng mục)](#trụ-cột-3-ui-giao-diện-người-dùng--18-hạng-mục-ui-01--ui-18)

---

## Mở đầu khi trình bày

> *"Chào thầy/cô và các bạn. Nhóm em trình bày phần phân tích đề cương ĐATN **'Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter'** sử dụng AI IDE Antigravity, tập trung chi tiết vào **Bước 1: Đọc & bóc tách đề cương** và **Bước 2: Lập Checklist 3 trụ cột (Công nghệ – Hạ tầng API – Giao diện UI)**."*

---

## BƯỚC 1: ĐỌC ĐỀ CƯƠNG VỚI ANTIGRAVITY

### 1.1. Thông tin chung & Bối cảnh đề tài

| Hạng mục | Nội dung từ đề cương (`TomTatDeCuongDATN.docx`) |
| :--- | :--- |
| **Đơn vị** | Trường Đại học Thủy Lợi — Khoa Công nghệ Thông tin |
| **Tên đề tài** | Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter |
| **Giáo viên hướng dẫn** | TS. Đỗ Oanh Cương |
| **Lĩnh vực hàng hóa** | Sản phẩm công nghệ: điện thoại thông minh, máy tính, thiết bị gia dụng thông minh và phụ kiện đi kèm |
| **Sản phẩm dự kiến** | Trang thương mại điện tử hoàn chỉnh cho phép trưng bày, tìm kiếm, xem thông số kỹ thuật và mua bán sản phẩm công nghệ |
| **Kết quả đầu ra** | Website hoạt động đã triển khai và truy cập được; giao diện trực quan, tương thích nhiều thiết bị và trình duyệt; đầy đủ tính năng mua sắm và quản lý |

### 1.2. Bốn mục tiêu cốt lõi trích xuất từ đề cương

1. **Phát triển giao diện chuyên nghiệp và hấp dẫn:** Trực quan, thân thiện người dùng, dễ sử dụng và dễ tìm kiếm thông tin.
2. **Xây dựng hệ thống quản lý sản phẩm hiệu quả:** Quản lý đầy đủ thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho và đơn hàng.
3. **Tăng cường trải nghiệm mua sắm trực tuyến:** Cung cấp luồng mua sắm thuận tiện và an toàn cho khách hàng.
4. **Xây dựng kênh tương tác và hỗ trợ khách hàng:** Hỗ trợ qua chat trực tuyến, email hoặc điện thoại.

### 1.3. Đối tượng sử dụng hệ thống

| Đối tượng | Vai trò & Chức năng chính | Nguồn gốc |
| :--- | :--- | :--- |
| **1. Khách vãng lai (Guest)** | Xem trang chủ, duyệt danh mục/sản phẩm, tìm kiếm, xem chi tiết thông số kỹ thuật và đánh giá; đăng ký/đăng nhập để mua hàng. | `Suy luận cần thiết` |
| **2. Khách hàng đã đăng nhập (Customer)** | Toàn bộ quyền xem + Quản lý giỏ hàng, đặt hàng, thanh toán, theo dõi lịch sử đơn hàng, đánh giá sản phẩm, quản lý thông tin cá nhân và gửi hỗ trợ. | `Trực tiếp` |
| **3. Quản trị viên / Doanh nghiệp (Admin)** | Quản lý sản phẩm, danh mục, giá cả, số lượng tồn kho, xử lý đơn hàng và tiếp nhận hỗ trợ khách hàng. | `Suy luận cần thiết` *(từ mục tiêu quản lý của doanh nghiệp)* |

### 1.4. Công nghệ & Các điểm cần làm rõ khi đọc đề cương

- **Công nghệ nêu trực tiếp:**
  - **Frontend:** Ngôn ngữ **Dart** + framework **Flutter**.
  - **Backend:** Ngôn ngữ **PHP**.
  - **Cơ sở dữ liệu:** Đề cương ghi *"cơ sở dữ liệu phpMyAdmin"*.
- **4 điểm bóc tách quan trọng (bám sát đề cương, không tự suy diễn thành yêu cầu chính thức):**
  1. **Web hay Mobile?** Tiêu đề ghi *"nền tảng Flutter"*, nhưng phần nội dung, kết quả dự kiến và 2/5 tài liệu tham khảo lại nói về **trang web / Flutter Web** → xác định **Flutter Web** là trọng tâm chính.
  2. **CSDL thực tế:** `phpMyAdmin` là công cụ quản trị web, nên hệ quản trị CSDL thực tế bên dưới là **MySQL hoặc MariaDB**.
  3. **Thanh toán & Chat:** Đề cương chỉ nhắc *"thanh toán"* và *"chat trực tuyến"* nhưng **chưa chỉ định** cổng thanh toán cụ thể (VNPay/MoMo hay COD) và cơ chế chat cụ thể (realtime hay form/email).
  4. **Phân tách 3 mức nguồn gốc yêu cầu:**
     - **`Trực tiếp`:** Nêu rõ trong văn bản đề cương (Dart, Flutter, PHP, phpMyAdmin, tìm kiếm, giỏ hàng, đăng ký/đăng nhập, đặt hàng, thanh toán, đánh giá, quản lý sản phẩm/danh mục/giá/tồn kho/đơn hàng, hỗ trợ khách hàng).
     - **`Suy luận cần thiết`:** Bắt buộc phải có về mặt kỹ thuật để hệ thống chạy được (MySQL/MariaDB, RESTful API JSON, CORS, `password_hash`, Token/Session, đăng xuất, phân quyền Customer/Admin, màn hình quản trị, Database Transaction trừ tồn kho).
     - **`Đề xuất bổ sung`:** Chưa có trong đề cương, không biến thành yêu cầu bắt buộc (cổng thanh toán bên thứ ba, quên mật khẩu OTP, app Mobile Android/iOS độc lập, CI/CD).

---

## BƯỚC 2: LẬP CHECKLIST 3 TRỤ CỘT (73 HẠNG MỤC)

Tổng hợp đầy đủ **73 hạng mục** kiểm soát phạm vi gồm: **28 Technology + 27 API Integration + 18 UI**.

---

### Trụ cột 1: TECHNOLOGY (Công nghệ) — **28 hạng mục (`TECH-01` → `TECH-28`)**

#### 1. Ngôn ngữ & Framework Frontend (`TECH-01` → `TECH-08`)
- [ ] **TECH-01:** Thống nhất phiên bản **Dart SDK** & **Flutter SDK** (stable) cho cả nhóm. *(Trực tiếp)*
- [ ] **TECH-02:** Khởi tạo dự án **Flutter** với mục tiêu chính là **Flutter Web**. *(Trực tiếp)*
- [ ] **TECH-03:** Tổ chức cấu trúc thư mục theo module (`models`, `services/api`, `providers`, `screens`, `widgets`, `utils`). *(Suy luận cần thiết)*
- [ ] **TECH-04:** Tích hợp **State Management** (`Provider` hoặc `Riverpod`) cho giỏ hàng, phiên đăng nhập và tải dữ liệu. *(Suy luận cần thiết)*
- [ ] **TECH-05:** Tích hợp HTTP client (`http` hoặc `dio`) và cấu hình `API_BASE_URL`. *(Suy luận cần thiết)*
- [ ] **TECH-06:** Tích hợp định tuyến URL (`go_router` / `Navigator 2.0`) hỗ trợ back/forward trình duyệt và Route Guard. *(Suy luận cần thiết)*
- [ ] **TECH-07:** Tích hợp lưu trữ cục bộ (`shared_preferences` / `flutter_secure_storage`) để lưu token đăng nhập. *(Suy luận cần thiết)*
- [ ] **TECH-08:** Đóng gói thử nghiệm ứng dụng Mobile (**Android/iOS**) ngoài bản Web nếu được yêu cầu thêm. *(Đề xuất bổ sung)*

#### 2. Ngôn ngữ & Công nghệ Backend (`TECH-09` → `TECH-13`)
- [ ] **TECH-09:** Thống nhất phiên bản **PHP** (khuyến nghị PHP 8.1+ / 8.2+). *(Trực tiếp)*
- [ ] **TECH-10:** Xây dựng kiến trúc **PHP REST API** (Router – Controller – Model/Service). *(Suy luận cần thiết)*
- [ ] **TECH-11:** Sử dụng **PDO + Prepared Statements** cho mọi truy vấn SQL để chống SQL Injection. *(Suy luận cần thiết)*
- [ ] **TECH-12:** Cấu hình **CORS** (`Access-Control-Allow-*` và xử lý `OPTIONS` preflight) cho Flutter Web gọi API PHP. *(Suy luận cần thiết)*
- [ ] **TECH-13:** Xây dựng cơ chế upload và lưu trữ hình ảnh sản phẩm an toàn phía PHP (giới hạn định dạng & dung lượng). *(Suy luận cần thiết)*

#### 3. Cơ sở dữ liệu & Quản trị CSDL (`TECH-14` → `TECH-17`)
- [ ] **TECH-14:** Thiết lập hệ quản trị CSDL **MySQL** hoặc **MariaDB** bên dưới phpMyAdmin. *(Suy luận cần thiết)*
- [ ] **TECH-15:** Cài đặt và sử dụng **phpMyAdmin** để tạo, quản trị bảng và kiểm tra dữ liệu. *(Trực tiếp)*
- [ ] **TECH-16:** Thiết kế lược đồ CSDL chuẩn hóa: `users`, `categories`, `products`, `cart_items`, `orders`, `order_items`, `reviews`, `support_tickets`. *(Suy luận cần thiết)*
- [ ] **TECH-17:** Tạo `database/schema.sql` và `database/seed.sql` (dữ liệu mẫu sản phẩm công nghệ & tài khoản test). *(Suy luận cần thiết)*

#### 4. Môi trường phát triển, Kiểm thử & Triển khai (`TECH-18` → `TECH-24`)
- [ ] **TECH-18:** Chuẩn bị bộ công cụ đồng bộ: AI IDE Antigravity / VS Code, XAMPP / Laragon / Docker, Chrome / Edge DevTools. *(Suy luận cần thiết)*
- [ ] **TECH-19:** Thiết lập collection kiểm thử API bằng **Postman** / **Thunder Client**. *(Suy luận cần thiết)*
- [ ] **TECH-20:** Viết kiểm thử tự động phía Flutter (`flutter test`) và chạy kiểm tra tĩnh (`flutter analyze`). *(Suy luận cần thiết)*
- [ ] **TECH-21:** Kiểm thử tương thích đa trình duyệt và đa kích thước màn hình trên DevTools. *(Trực tiếp)*
- [ ] **TECH-22:** Thiết lập **Git & GitHub** (`.gitignore`, quy ước nhánh `main`/`dev`/`feature/*`, `.env.example`). *(Suy luận cần thiết)*
- [ ] **TECH-23:** Build `flutter build web` và triển khai (**Deploy**) cùng PHP + MySQL lên server demo để truy cập được qua web. *(Trực tiếp)*
- [ ] **TECH-24:** Thiết lập pipeline **CI/CD tự động** trên GitHub Actions. *(Đề xuất bổ sung)*

#### 5. Yêu cầu kỹ thuật & Bảo mật cốt lõi (`TECH-25` → `TECH-28`)
- [ ] **TECH-25:** Mã hóa mật khẩu bằng `password_hash()` và xác thực bằng `password_verify()`. *(Suy luận cần thiết)*
- [ ] **TECH-26:** Triển khai xác thực Token/JWT và middleware phân quyền `customer` vs `admin`. *(Suy luận cần thiết)*
- [ ] **TECH-27:** Kiểm tra hợp lệ dữ liệu đầu vào (Validation) và chống XSS ở cả PHP lẫn Flutter. *(Suy luận cần thiết)*
- [ ] **TECH-28:** Sử dụng **Database Transaction** khi tạo đơn hàng và trừ tồn kho để tránh bán âm số lượng. *(Suy luận cần thiết)*

---

### Trụ cột 2: API INTEGRATION (Hạ tầng API) — **27 hạng mục (`API-00` → `API-26`)**

#### Cơ chế giao tiếp Flutter Frontend ↔ PHP Backend
- [ ] **API-00:** Thống nhất chuẩn **RESTful API over HTTP/HTTPS**, định dạng **JSON** (`multipart/form-data` cho upload ảnh), cấu trúc response thống nhất (`success`, `message`, `data`, `meta`), mã HTTP chuẩn (`200`, `201`, `400`, `401`, `403`, `404`, `422`, `500`) và lớp `ApiClient` xử lý lỗi tập trung phía Flutter. *(Suy luận cần thiết)*

#### Chi tiết 8 nhóm API *(Lưu ý: các endpoint dưới đây là thiết kế dự kiến, chưa có sẵn trong đề cương)*

| Nhóm API | Mã & Tên API | Phương thức & Endpoint dự kiến | Dữ liệu Đầu vào → Đầu ra chính | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| **1. Xác thực & Tài khoản** | **API-01:** Đăng ký<br>**API-02:** Đăng nhập<br>**API-03:** Đăng xuất<br>**API-04:** Đổi mật khẩu<br>**API-05:** Quên mật khẩu OTP | `POST /api/v1/auth/register`<br>`POST /api/v1/auth/login`<br>`POST /api/v1/auth/logout`<br>`PUT /api/v1/auth/change-password`<br>`POST /api/v1/auth/forgot-password` | `email`, `password`, `full_name`, `phone` → `access_token`, thông tin user (ẩn mật khẩu); trả `401`/`409`/`422` khi lỗi. | `API-01,02`: Trực tiếp<br>`API-03,04`: Suy luận<br>`API-05`: Đề xuất |
| **2. Sản phẩm & Danh mục** | **API-06:** Danh sách SP<br>**API-07:** Chi tiết SP<br>**API-08:** Tìm kiếm & Lọc<br>**API-09:** Danh mục (Public)<br>**API-10:** CRUD Danh mục (Admin) | `GET /api/v1/products`<br>`GET /api/v1/products/{id}`<br>`GET /api/v1/products?keyword=...`<br>`GET /api/v1/categories`<br>`POST/PUT/DELETE /api/v1/admin/categories` | `page`, `limit`, `keyword`, `category_id`, `min/max_price`, `sort` → Thông tin SP, giá, tồn kho, mô tả, thông số kỹ thuật, `meta` phân trang. | `API-06,07,09,10`: Trực tiếp<br>`API-08`: Trực tiếp (tìm kiếm) + Suy luận (lọc giá) |
| **3. Giỏ hàng** | **API-11:** Xem giỏ hàng<br>**API-12:** Thêm vào giỏ<br>**API-13:** Sửa SL / Xóa item | `GET /api/v1/cart`<br>`POST /api/v1/cart/items`<br>`PUT/DELETE /api/v1/cart/items/{item_id}` | `product_id`, `quantity` (kiểm tra `<= stock_quantity`) → Danh sách item, đơn giá, thành tiền và `total_amount`. | Trực tiếp |
| **4. Đặt hàng, Đơn hàng & Thanh toán** | **API-14:** Tạo đơn hàng<br>**API-15:** Lịch sử & Chi tiết đơn<br>**API-16:** Hủy đơn chờ<br>**API-17:** Quản lý đơn (Admin)<br>**API-18:** Thanh toán cơ bản<br>**API-19:** Cổng thanh toán online | `POST /api/v1/orders`<br>`GET /api/v1/orders` & `/{id}`<br>`PUT /api/v1/orders/{id}/cancel`<br>`GET/PUT /api/v1/admin/orders/...`<br>Gắn trong `POST /orders` & Admin<br>`POST /api/v1/payments/create-url` | Thông tin người nhận, `payment_method` (`cod`/`bank_transfer`) → `order_code`, trừ tồn kho atomic, xóa giỏ hàng; cập nhật trạng thái đơn. | `API-14,15,17,18`: Trực tiếp<br>`API-16`: Suy luận<br>`API-19`: Đề xuất |
| **5. Đánh giá** | **API-20:** Xem & Gửi đánh giá | `GET/POST /api/v1/products/{id}/reviews` | `rating` (1–5), `comment` → Danh sách đánh giá + điểm trung bình sao mới của sản phẩm. | Trực tiếp |
| **6. Người dùng** | **API-21:** Hồ sơ cá nhân<br>**API-22:** Quản lý user (Admin) | `GET/PUT /api/v1/users/profile`<br>`GET/PATCH /api/v1/admin/users` | `full_name`, `phone`, `address` → Thông tin hồ sơ cá nhân cập nhật. | `API-21`: Trực tiếp<br>`API-22`: Đề xuất |
| **7. Quản trị SP & Tồn kho** | **API-23:** CRUD Sản phẩm + Upload ảnh<br>**API-24:** Cập nhật tồn kho | `GET/POST/PUT/DELETE /api/v1/admin/products`<br>`POST /api/v1/admin/upload`<br>`PATCH /api/v1/admin/products/{id}/stock` | Thông tin SP, thông số kỹ thuật, file ảnh, `stock_quantity >= 0` → Dữ liệu SP/tồn kho sau cập nhật. | Trực tiếp |
| **8. Hỗ trợ KH** | **API-25:** Gửi Ticket/Liên hệ<br>**API-26:** Chat realtime | `POST /api/v1/support/tickets` (+ Admin)<br>`GET/POST /api/v1/chats/messages` | `name`, `email`, `phone`, `subject`, `message` → Mã yêu cầu hỗ trợ / tin nhắn trao đổi. | Từ mục tiêu đề cương *(chờ chốt cơ chế kỹ thuật)* |

---

### Trụ cột 3: UI (Giao diện người dùng) — **18 hạng mục (`UI-01` → `UI-18`)**

Mỗi giao diện đều kiểm soát đủ: **Mục đích — Thành phần chính — Thao tác người dùng — Trạng thái (`Loading`, `Empty`, `Error`, `Out-of-stock`, `Success`) — Tiêu chí nghiệm thu**.

#### 1. Phân hệ Khách hàng (13 giao diện — `UI-01` → `UI-13`)
- [ ] **UI-01: Trang chủ (`Home`)** — Header (tìm kiếm, danh mục, badge giỏ hàng, tài khoản), banner, danh mục nổi bật, lưới sản phẩm mới, footer liên hệ. *(Trực tiếp)*
- [ ] **UI-02: Trang danh sách sản phẩm (`Product List`)** — Bộ lọc danh mục/giá, sắp xếp (mới nhất, giá tăng/giảm), lưới sản phẩm, phân trang, nhãn *"Hết hàng"*. *(Trực tiếp)*
- [ ] **UI-03: Trang danh mục sản phẩm (`Categories`)** — Lưới danh mục công nghệ (điện thoại, máy tính, gia dụng thông minh, phụ kiện), nhấn để lọc sản phẩm tương ứng. *(Trực tiếp)*
- [ ] **UI-04: Trang chi tiết sản phẩm (`Product Detail`)** — Ảnh sản phẩm, giá, tồn kho, bộ chọn số lượng (không vượt tồn kho), nút *"Thêm vào giỏ hàng"* (khóa khi hết hàng), mô tả, bảng **thông số kỹ thuật**, khu vực đánh giá. *(Trực tiếp)*
- [ ] **UI-05: Trang tìm kiếm sản phẩm (`Search`)** — Ô từ khóa, bộ lọc kết hợp, tổng kết quả, trạng thái không tìm thấy rõ ràng. *(Trực tiếp)*
- [ ] **UI-06: Trang giỏ hàng (`Cart`)** — Danh sách sản phẩm đã chọn, nút `-`/`+` chỉnh số lượng, nút xóa, thành tiền & tổng tiền, chặn đặt hàng khi giỏ trống. *(Trực tiếp)*
- [ ] **UI-07: Trang đặt hàng & thanh toán (`Checkout & Payment`)** — Form người nhận (tự điền từ hồ sơ), tóm tắt đơn, chọn phương thức thanh toán, khóa nút khi đang gửi đơn, màn hình xác nhận mã đơn. *(Trực tiếp)*
- [ ] **UI-08: Trang đăng ký (`Register`)** — Form Họ tên, Email, SĐT, Mật khẩu, Nhập lại mật khẩu, validation trước khi gọi API. *(Trực tiếp)*
- [ ] **UI-09: Trang đăng nhập (`Login`)** — Form Email, Mật khẩu, ẩn/hiện mật khẩu, thông báo lỗi rõ ràng, giữ phiên đăng nhập sau khi F5. *(Trực tiếp)*
- [ ] **UI-10: Trang thông tin cá nhân (`Profile`)** — Xem/sửa họ tên, SĐT, địa chỉ, đổi mật khẩu, nút đăng xuất, lối tắt sang lịch sử đơn. *(Trực tiếp)*
- [ ] **UI-11: Trang lịch sử đơn hàng (`Order History & Order Detail`)** — Danh sách đơn của chính tài khoản đăng nhập, lọc trạng thái, xem chi tiết sản phẩm trong đơn, hủy đơn chờ xác nhận. *(Trực tiếp)*
- [ ] **UI-12: Giao diện đánh giá sản phẩm (`Product Reviews`)** — Điểm trung bình sao + form gửi 1–5 sao & bình luận cho tài khoản đã đăng nhập. *(Trực tiếp)*
- [ ] **UI-13: Giao diện hỗ trợ khách hàng (`Customer Support`)** — Thẻ Hotline (`tel:`), Email (`mailto:`), giờ làm việc + biểu mẫu gửi yêu cầu hỗ trợ *(và nút chat nếu triển khai mở rộng)*. *(Trực tiếp)*

#### 2. Phân hệ Quản trị viên (4 giao diện — `UI-14` → `UI-17`)
*(Bắt buộc kiểm tra quyền `admin` ở cả Route Guard phía Flutter và Middleware phía PHP)*
- [ ] **UI-14: Giao diện quản trị sản phẩm (`Admin Products`)** — Tìm kiếm nhanh, danh sách sản phẩm, form Thêm/Sửa (tên, danh mục, giá, tồn kho, mô tả, thông số, upload ảnh), xóa có hộp thoại xác nhận. *(Trực tiếp)*
- [ ] **UI-15: Giao diện quản lý danh mục (`Admin Categories`)** — Danh sách danh mục + Thêm/Sửa/Xóa (cảnh báo nếu danh mục đang chứa sản phẩm). *(Trực tiếp)*
- [ ] **UI-16: Giao diện quản lý đơn hàng (`Admin Orders`)** — Lọc theo trạng thái (`pending`, `confirmed`, `shipping`, `completed`, `cancelled`), xem chi tiết đơn, cập nhật trạng thái đơn & trạng thái thanh toán. *(Trực tiếp)*
- [ ] **UI-17: Giao diện quản lý tồn kho (`Admin Inventory`)** — Bảng kiểm kê tồn kho, cảnh báo sắp hết hàng / hết hàng, cập nhật nhanh số lượng `>= 0`. *(Trực tiếp)*

#### 3. Yêu cầu giao diện chung (`UI-18`)
- [ ] **UI-18: Hệ thống bố cục Responsive & Điều hướng đa thiết bị** — Breakpoint chuẩn cho Desktop (`>= 1024px`), Tablet (`600–1023px`) và Mobile browser (`< 600px`); menu ngang thu gọn thành Drawer/BottomNav; không lỗi `RenderFlex overflow` ở `375px`, `768px`, `1280px`. *(Trực tiếp)*
