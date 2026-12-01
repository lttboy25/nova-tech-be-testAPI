# Nova Tech – API Test Collection (Bruno)

Bộ test API cho backend **NOVATECH** (`nhom11.nova`), viết bằng [Bruno](https://www.usebruno.com/). Gồm **167 request** trong **18 folder**, chạy theo đúng luồng nghiệp vụ: đăng nhập → tài khoản → danh mục, thương hiệu, sản phẩm (có thông số kỹ thuật) → giỏ hàng → đặt hàng → giao hàng → thanh toán → xử lý đơn → hủy đơn → đánh giá sản phẩm → thống kê → hành vi người dùng và AI → phân quyền, dọn dữ liệu.

- Base URL: `http://localhost:3636/api`
- Token và các mã (`categoryId`, `brandId`, `productId`, `orderId`, `shippingId`, `paymentId`, `reviewId`...) được lưu tự động sau mỗi request.
- Mỗi request đều có phần `tests` kiểm tra mã trạng thái và dữ liệu trả về, gồm cả các trường hợp lỗi (mong đợi 400, 401, 403, 409).

## 1. Chuẩn bị

- Backend NOVATECH đang chạy ở port `3636`, `server.servlet.context-path=/api`.
- MySQL đã có dữ liệu, Redis đang chạy (dùng cho đăng xuất).
- Hai tài khoản có sẵn: một **MANAGER** và một **CUSTOMER**, email phải là Gmail, mật khẩu đúng quy tắc (có chữ thường, chữ hoa, số, ký tự đặc biệt, 8 đến 64 ký tự).
- Cloudinary đã cấu hình (folder 06 tải ảnh lên Cloudinary).
- MongoDB Atlas và khóa Groq/Gemini (folder 15). Chưa có thì đặt `skipTrackingAi: true`.
- [Bruno](https://www.usebruno.com/downloads) bản mới (từ 1.34 trở lên, cần hàm `bru.runner.skipRequest()`).

Lưu ý: `application.properties` đang để `spring.jpa.hibernate.ddl-auto=create`, mỗi lần khởi động backend sẽ xóa sạch dữ liệu. Nên đổi sang `update` trước khi chạy test, rồi nạp lại script dữ liệu mẫu nếu cần.

## 2. Mở trong Bruno

- Bruno → **Open Collection** → chọn thư mục chứa `bruno.json`.
- Góc trên bên phải chọn environment **Local**.
- Sửa biến môi trường cho đúng tài khoản của máy mình (xem mục 3).

## 3. Biến môi trường (`environments/Local.bru`)

| Biến | Ý nghĩa |
|---|---|
| `baseUrl` | Địa chỉ API, mặc định `http://localhost:3636/api` |
| `managerEmail`, `managerPassword` | Tài khoản MANAGER có sẵn |
| `customerEmail`, `customerPassword` | Tài khoản CUSTOMER có sẵn |
| `newPassword` | Mật khẩu tạm khi test đổi mật khẩu (test sẽ đổi lại mật khẩu cũ ngay sau đó) |
| `skipTrackingAi` | `true` để bỏ qua folder 15 khi chưa có MongoDB và khóa AI |
| `runOtpFlow` | `true` để chạy folder 17 (đăng ký, quên mật khẩu, cần OTP qua email) |
| `registerEmail`, `registerPhone`, `registerPassword`, `registerOtp` | Dùng cho đăng ký ở folder 17 |
| `registerManagerEmail`, `registerManagerPhone` | Dùng cho tạo tài khoản Manager ở folder 17 |
| `forgotEmail`, `forgotOtp` | Dùng cho quên mật khẩu ở folder 17 |

Biến tạo trong lúc chạy (không cần khai báo): `managerToken`, `customerToken`, `customerRefreshToken`, `runTag` (chuỗi chữ ngẫu nhiên để tên danh mục, sản phẩm không trùng), `customerId`, `logId`, `categoryId`, `brandId`, `productId`, `imageId`, `cartItemId`, `orderId`, `orderId2`, `orderId3`, `shippingId`, `paymentId`, `paymentId2`, `reviewId`, `nowLocal`.

## 4. Cách chạy

### 4.1. Chạy cả collection bằng Runner (khuyên dùng)

- Chuột phải tên collection → **Run** → **Run Collection**.
- Các folder chạy theo thứ tự 00 → 17, các request trong folder chạy theo `seq`.
- Folder 17 tự bỏ qua khi `runOtpFlow` khác `true`; folder 15 tự bỏ qua khi `skipTrackingAi = true`.

### 4.2. Bruno CLI

```bash
npm install -g @usebruno/cli
cd nova-tech-be-testAPI
bru run --env Local -r
# xuất báo cáo
bru run --env Local -r --reporter-html ket-qua.html
```

Phải chạy cả collection trong **một lệnh**, vì các mã như `productId`, `orderId` chỉ tồn tại trong phiên chạy đó.

### 4.3. Chạy tay từng request

Chạy theo thứ tự folder từ trên xuống. Folder sau dùng biến do folder trước lưu, ví dụ folder 07 cần `productId` từ folder 05.

### 4.4. Chạy luồng OTP (folder 17)

- Đặt `runOtpFlow: true`, điền `registerEmail` là Gmail thật.
- Chạy `Register Customer`, mở email lấy mã 6 số, điền vào `registerOtp`, chạy `Verify Register OTP` (mã hiệu lực 5 phút, sai tối đa 5 lần).
- Làm tương tự với `Forgot Password` và `Verify OTP`.

## 5. Luồng dữ liệu kiểm thử

- Folder 03, 04, 05 tạo 1 danh mục, 1 thương hiệu, 1 sản phẩm (tồn kho 20, có 4 dòng thông số kỹ thuật) với tên chứa `runTag`.
- Đơn 1 (folder 08 đến 11): thanh toán khi nhận hàng, Manager xác nhận, giao hàng, giao thành công. Thanh toán COD tự chuyển `PAYMENT_SUCCESS` và sinh hóa đơn.
- Đơn 2 (folder 12): thanh toán thẻ qua cổng giả lập. Khách không tự hủy được đơn đã thanh toán, Manager hủy được và vận đơn bị hủy theo.
- Đơn 3 (folder 12): khách tự hủy, tồn kho được cộng lại.
- Folder 13: khách viết đánh giá cho sản phẩm của đơn 1 (đã giao), sửa rồi xóa đánh giá.
- Folder 16: kiểm tra phân quyền, đăng xuất, rồi ngừng bán sản phẩm, ẩn danh mục, vô hiệu hóa thương hiệu kiểm thử. Dữ liệu đã có đơn hàng nên không xóa hẳn được, các bản ghi này vẫn còn trong database sau khi chạy.

## 6. Danh sách request


### 00 Auth

Đăng nhập Manager và Customer, lưu token vào biến. Các request đăng ký và quên mật khẩu cần đọc OTP trong email nên nằm ở folder 17 (chạy tay).

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Login Manager | POST | `/auth/login` |
| 2 | Login Customer | POST | `/auth/login` |
| 3 | Refresh Token (customer) | POST | `/auth/refresh` |
| 4 | Login sai mật khẩu - mong đợi lỗi | POST | `/auth/login` |
| 5 | Login email không phải Gmail - mong đợi 400 | POST | `/auth/login` |

### 01 User

Hồ sơ cá nhân (Customer) và quản lý tài khoản (Manager).

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | My Profile (customer) | GET | `/users/my` |
| 2 | Update Profile | PUT | `/users/update` |
| 3 | Update Profile - họ tên có số, mong đợi 400 | PUT | `/users/update` |
| 4 | Change Password | PUT | `/users/change-password` |
| 5 | Change Password - đổi lại mật khẩu cũ | PUT | `/users/change-password` |
| 6 | Change Password - sai mật khẩu cũ, mong đợi lỗi | PUT | `/users/change-password` |
| 7 | Get List User (manager) | GET | `/users?keyword=&role=CUSTOMER&page=0&size=10` |
| 8 | Get User By Id (manager) | GET | `/users/{{customerId}}` |
| 9 | Inactive User (manager) | PUT | `/users/{{customerId}}/inactive-user` |
| 10 | Active User (manager) | PUT | `/users/{{customerId}}/active-user` |
| 11 | Login Customer lại sau khi mở khóa | POST | `/auth/login` |

### 02 AuditLog

Nhật ký hệ thống, chỉ Manager.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Get Logs | GET | `/audit-logs?page=0&size=10` |
| 2 | Get Logs - lọc LOGIN | GET | `/audit-logs?action=LOGIN&page=0&size=10` |
| 3 | Get Log By Id | GET | `/audit-logs/{{logId}}` |
| 4 | Get Logs By IP | GET | `/audit-logs/ip/{{logIp}}?page=0&size=10` |

### 03 Category

Tạo danh mục kiểm thử (tên chỉ gồm chữ cái nên dùng runTag chữ ngẫu nhiên).

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Create Category | POST | `/categories` |
| 2 | Create Category - tên có số, mong đợi 400 | POST | `/categories` |
| 3 | Get Categories (public) | GET | `/categories?search={{runTag}}&page=0&size=10` |
| 4 | Get Category By Id (public) | GET | `/categories/{{categoryId}}` |
| 5 | Update Category Info | PUT | `/categories/{{categoryId}}` |
| 6 | Inactive Category | PUT | `/categories/{{categoryId}}/inactive` |
| 7 | Active Category | PUT | `/categories/{{categoryId}}/active` |

### 04 Brand

Thương hiệu gửi dạng multipart: phần "brand" là chuỗi JSON, phần "logo" (không bắt buộc) là file ảnh.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Create Brand | POST | `/brands` |
| 2 | Get Brands | GET | `/brands?keyword={{runTag}}&page=0&size=10&sortBy=createdAt&direction=desc` |
| 3 | Update Brand | PUT | `/brands/{{brandId}}` |
| 4 | Deactivate Brand | PATCH | `/brands/{{brandId}}/deactivate` |
| 5 | Activate Brand | PATCH | `/brands/{{brandId}}/activate` |

### 05 Product

Sản phẩm có thêm thông số kỹ thuật (specifications: object tên → giá trị, giữ thứ tự).

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Create Product | POST | `/products` |
| 2 | Create Product - giá âm, mong đợi 400 | POST | `/products` |
| 3 | Get Product Detail | GET | `/products/{{productId}}` |
| 4 | Update Product | PUT | `/products/{{productId}}` |
| 5 | Get Product Detail - sau khi sửa | GET | `/products/{{productId}}` |
| 6 | Get Products (public) | GET | `/products?keyword={{runTag}}&page=0&size=10&sortBy=createdAt&sortDir=desc` |
| 7 | Get Products - lọc theo khoảng giá | GET | `/products?minPrice=10000000&maxPrice=20000000&page=0&size=5` |
| 8 | Get Products - minPrice lớn hơn maxPrice, mong đợi 400 | GET | `/products?minPrice=9000000&maxPrice=1000000` |
| 9 | Get Products By Category (public) | GET | `/categories/{{categoryId}}/products` |
| 10 | Get Products By Brand (public) | GET | `/brands/{{brandId}}/products` |
| 11 | Adjust Stock - IMPORT | PATCH | `/products/{{productId}}/stock` |
| 12 | Adjust Stock - SALE | PATCH | `/products/{{productId}}/stock` |
| 13 | Adjust Stock - SALE vượt tồn kho, mong đợi 400 | PATCH | `/products/{{productId}}/stock` |
| 14 | Get Product Detail - tồn kho 25 | GET | `/products/{{productId}}` |
| 15 | Delete Product (soft) | DELETE | `/products/{{productId}}` |
| 16 | Restore Product | PATCH | `/products/{{productId}}/restore` |
| 17 | Best Sellers (public) | GET | `/products/best-sellers?days=30&limit=8` |

### 06 ProductImage

Ảnh sản phẩm được tải lên Cloudinary nên backend cần cấu hình Cloudinary thật. File ảnh mẫu: assets/sample.png.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Upload Image | POST | `/products/{{productId}}/images` |
| 2 | Get Images By Product | GET | `/products/{{productId}}/images` |
| 3 | Set Primary Image | PATCH | `/products/{{productId}}/images/{{imageId}}/primary` |
| 4 | Upload Image - file không phải ảnh, mong đợi 400 | POST | `/products/{{productId}}/images` |
| 5 | Delete Image | DELETE | `/products/{{productId}}/images/{{imageId}}` |

### 07 Cart

Giỏ hàng của Customer. Bắt đầu bằng xóa sạch giỏ để kết quả ổn định.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Clear Cart | DELETE | `/cart` |
| 2 | Add Product To Cart | PUT | `/cart/product/{{productId}}` |
| 3 | Get Cart | GET | `/cart` |
| 4 | Update Quantity | PATCH | `/cart?cartItem={{cartItemId}}&quantity=2` |
| 5 | Update Quantity - vượt tồn kho, mong đợi 400 | PATCH | `/cart?cartItem={{cartItemId}}&quantity=9999` |
| 6 | Delete Product In Cart | DELETE | `/cart/product/{{productId}}` |
| 7 | Add Product To Cart - thêm lại để đặt hàng | PUT | `/cart/product/{{productId}}` |

### 08 Order

Đặt hàng từ giỏ. Đơn 1 dùng COD và sẽ được giao thành công để khách đánh giá ở folder 13.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Create Order From Cart | POST | `/order/from-cart` |
| 2 | Get Product Detail - tồn kho bị trừ | GET | `/products/{{productId}}` |
| 3 | Get Cart - đã xóa sản phẩm vừa đặt | GET | `/cart` |
| 4 | Create Order - giỏ trống, mong đợi 400 | POST | `/order/from-cart` |
| 5 | Get My Orders | GET | `/order?page=0&size=10` |
| 6 | Get Order Detail | GET | `/order/{{orderId}}` |
| 7 | Get Order Detail - mã sai định dạng, mong đợi 400 | GET | `/order/ABC` |
| 8 | Admin - Get All Orders | GET | `/order/admin?keyword={{orderId}}&page=0&size=10` |
| 9 | Admin - Get Order Detail | GET | `/order/admin/{{orderId}}` |

### 09 Shipping

Phí ship = 15.000đ + 20.000đ nếu giao nhanh + 10.000đ nếu ngoài Hà Nội, TP.HCM, Đà Nẵng.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Preview Shipping Fee - Đà Nẵng tiêu chuẩn | POST | `/shippings/fee` |
| 2 | Preview Shipping Fee - tỉnh khác giao nhanh | POST | `/shippings/fee` |
| 3 | Create Shipping (customer) | POST | `/shippings` |
| 4 | Create Shipping - lần 2, mong đợi lỗi | POST | `/shippings` |
| 5 | Get Shipping By Order | GET | `/shippings/order/{{orderId}}` |
| 6 | Track Shipment | GET | `/shippings/{{shippingId}}/track` |
| 7 | Customer Update Status - mong đợi 403 | PATCH | `/shippings/{{shippingId}}/status` |
| 8 | Update Status SHIPPING - đơn chưa xác nhận, mong đợi 400 | PATCH | `/shippings/{{shippingId}}/status` |
| 9 | Get Shippings (manager) | GET | `/shippings?status=PENDING&page=0&size=10` |

### 10 Payment

Đơn 1 thanh toán khi nhận hàng (CASH). Thanh toán thẻ thử ở folder 12.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Create Payment CASH (customer) | POST | `/payments` |
| 2 | Process Payment - COD, mong đợi 400 | POST | `/payments/{{paymentId}}/process` |
| 3 | Get Payment By Order | GET | `/payments/order/{{orderId}}` |
| 4 | Customer Confirm - mong đợi 403 | POST | `/payments/{{paymentId}}/confirm` |
| 5 | Payment History (manager) | GET | `/payments?method=CASH&page=0&size=10` |

### 11 Order Processing

Manager xử lý đơn 1: xác nhận, giao hàng, giao thành công. COD tự chuyển PAYMENT_SUCCESS và sinh hóa đơn.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Admin - Update Order Status CONFIRMED | PATCH | `/order/admin/{{orderId}}?status=CONFIRMED` |
| 2 | Admin - chuyển ngược về PENDING, mong đợi 400 | PATCH | `/order/admin/{{orderId}}?status=PENDING` |
| 3 | Update Shipping Status SHIPPING | PATCH | `/shippings/{{shippingId}}/status` |
| 4 | Get Order Detail - đơn tự chuyển SHIPPING | GET | `/order/{{orderId}}` |
| 5 | Update Actual Delivery (manager) | PATCH | `/shippings/{{shippingId}}/actual-delivery` |
| 6 | Update Actual Delivery - ngày tương lai, mong đợi 400 | PATCH | `/shippings/{{shippingId}}/actual-delivery` |
| 7 | Update Shipping Status DELIVERED | PATCH | `/shippings/{{shippingId}}/status` |
| 8 | Get Order Detail - đơn DELIVERED | GET | `/order/{{orderId}}` |
| 9 | Get Payment By Order - COD đã thu tiền | GET | `/payments/order/{{orderId}}` |
| 10 | Confirm Payment - đã thu rồi, mong đợi lỗi | POST | `/payments/{{paymentId}}/confirm` |
| 11 | Get Receipt By Payment | GET | `/payments/{{paymentId}}/receipt` |
| 12 | Get Receipt By Order | GET | `/v1/receipts/orders/{{orderId}}` |
| 13 | Print Receipt Data | GET | `/v1/receipts/orders/{{orderId}}/print` |
| 14 | Get All Receipts (manager) | GET | `/v1/receipts?page=0&size=10` |
| 15 | Get Order History (customer) | GET | `/order/history?page=0&size=20` |

### 12 Card Payment & Cancel

Đơn 2 thanh toán thẻ (cổng giả lập), khách không tự hủy được đơn đã thanh toán. Đơn 3 khách tự hủy, tồn kho được hoàn lại.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Add To Cart - đơn 2 | PUT | `/cart/product/{{productId}}` |
| 2 | Create Order 2 | POST | `/order/from-cart` |
| 3 | Create Shipping 2 - giao nhanh | POST | `/shippings` |
| 4 | Create Payment CREDIT_CARD | POST | `/payments` |
| 5 | Process Payment (customer) | POST | `/payments/{{paymentId2}}/process` |
| 6 | Process Payment - lần 2, mong đợi lỗi | POST | `/payments/{{paymentId2}}/process` |
| 7 | Cancel Order 2 - đã thanh toán, mong đợi 400 | PATCH | `/order/{{orderId2}}/cancel` |
| 8 | Admin - Update Status Batch CONFIRMED | PATCH | `/order/admin/status` |
| 9 | Admin - Manager hủy đơn 2 | PATCH | `/order/admin/{{orderId2}}?status=CANCELLED` |
| 10 | Get Shipping 2 - vận đơn bị hủy theo | GET | `/shippings/order/{{orderId2}}` |
| 11 | Add To Cart - đơn 3 | PUT | `/cart/product/{{productId}}` |
| 12 | Create Order 3 | POST | `/order/from-cart` |
| 13 | Cancel Order 3 (customer) | PATCH | `/order/{{orderId3}}/cancel` |
| 14 | Cancel Order 3 - lần 2, mong đợi 400 | PATCH | `/order/{{orderId3}}/cancel` |
| 15 | Get Product Detail - tồn kho được hoàn | GET | `/products/{{productId}}` |

### 13 Review

Đánh giá sản phẩm: chỉ Customer đã nhận hàng (đơn DELIVERED) mới được viết, mỗi khách 1 đánh giá cho 1 sản phẩm.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Get My Review Status - được đánh giá | GET | `/reviews/me/product/{{productId}}` |
| 2 | Get My Review Status - Manager không được | GET | `/reviews/me/product/{{productId}}` |
| 3 | Create Review - 6 sao, mong đợi 400 | POST | `/reviews/product/{{productId}}` |
| 4 | Create Review | POST | `/reviews/product/{{productId}}` |
| 5 | Create Review - lần 2, mong đợi 409 | POST | `/reviews/product/{{productId}}` |
| 6 | Create Review - Manager, mong đợi 403 | POST | `/reviews/product/{{productId}}` |
| 7 | Create Review - không đăng nhập, mong đợi 401 | POST | `/reviews/product/{{productId}}` |
| 8 | Get Reviews By Product (public) | GET | `/reviews/product/{{productId}}?page=0&size=5` |
| 9 | Get Review Summary (public) | GET | `/reviews/product/{{productId}}/summary` |
| 10 | Update Review | PUT | `/reviews/{{reviewId}}` |
| 11 | Get Product Detail - có điểm đánh giá | GET | `/products/{{productId}}` |
| 12 | Search Reviews (manager) | GET | `/reviews?keyword={{runTag}}&page=0&size=20` |
| 13 | Search Reviews - Customer, mong đợi 403 | GET | `/reviews?page=0&size=5` |
| 14 | Delete Review (customer) | DELETE | `/reviews/{{reviewId}}` |
| 15 | Get Review Summary - sau khi xóa | GET | `/reviews/product/{{productId}}/summary` |

### 14 Statistics

Thống kê doanh thu, chỉ Manager. Doanh thu không gồm phí ship và chỉ tính đơn đã giao hoặc đã thanh toán.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Summary | GET | `/statistics/summary` |
| 2 | Revenue - theo tháng | GET | `/statistics/revenue?period=MONTH` |
| 3 | Revenue - theo ngày | GET | `/statistics/revenue?period=DAY` |
| 4 | Customer Revenue | GET | `/statistics/customer-revenue?page=0&size=10` |
| 5 | Category Revenue | GET | `/statistics/category-revenue` |
| 6 | Brand Revenue | GET | `/statistics/brand-revenue` |
| 7 | Orders By Status | GET | `/statistics/orders` |
| 8 | Best Sellers | GET | `/statistics/best-sellers?limit=10` |
| 9 | Inventory | GET | `/statistics/inventory?threshold=10` |
| 10 | Revenue - period sai, mong đợi 400 | GET | `/statistics/revenue?period=WEEKLY` |

### 15 Tracking & AI

Cần MongoDB Atlas (hành vi người dùng, vector) và khóa API Groq/Gemini. Thiếu các dịch vụ này thì folder này sẽ lỗi, các folder khác vẫn chạy bình thường.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Send Tracking Events (public) | POST | `/tracking/events` |
| 2 | Top Products (public) | GET | `/tracking/top-products?days=7&limit=5` |
| 3 | Admin - Overview | GET | `/admin/tracking/overview?days=7` |
| 4 | Admin - Top Products | GET | `/admin/tracking/top-products?days=7` |
| 5 | Admin - Hot Out Of Stock | GET | `/admin/tracking/hot-out-of-stock?days=7` |
| 6 | Admin - Search Keywords | GET | `/admin/tracking/search-keywords?days=7` |
| 7 | Admin - Zero Result Searches | GET | `/admin/tracking/zero-result-searches?days=7` |
| 8 | Admin - Product Views | GET | `/admin/tracking/product-views?ids={{productId}}&days=7` |
| 9 | AI Consult (customer) | POST | `/ai/consult` |
| 10 | AI Consult - không đăng nhập, mong đợi 401 | POST | `/ai/consult` |
| 11 | AI Reindex (manager) | POST | `/ai/admin/reindex` |

### 16 Security & Cleanup

Kiểm tra phân quyền, đăng xuất và dọn dữ liệu kiểm thử (ngừng bán sản phẩm, ẩn danh mục, vô hiệu hóa hãng).

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Không token - mong đợi 401 | GET | `/users/my` |
| 2 | Token sai - mong đợi 401 | GET | `/users/my` |
| 3 | Customer gọi API manager - mong đợi 403 | GET | `/users` |
| 4 | Customer xem thống kê - mong đợi 403 | GET | `/statistics/revenue` |
| 5 | Customer xóa sản phẩm - mong đợi 403 | DELETE | `/products/{{productId}}` |
| 6 | Logout Customer | POST | `/auth/logout` |
| 7 | Dùng token đã đăng xuất - mong đợi 401 | GET | `/users/my` |
| 8 | Refresh bằng token đã thu hồi - mong đợi lỗi | POST | `/auth/refresh` |
| 9 | Cleanup - Delete Product (soft) | DELETE | `/products/{{productId}}` |
| 10 | Cleanup - Inactive Category | PUT | `/categories/{{categoryId}}/inactive` |
| 11 | Cleanup - Deactivate Brand | PATCH | `/brands/{{brandId}}/deactivate` |
| 12 | Remove Category còn sản phẩm - mong đợi lỗi | DELETE | `/categories/{{categoryId}}` |

### 17 Manual - OTP

Mặc định bị bỏ qua khi chạy Runner. Muốn chạy: đặt runOtpFlow = true, chạy từng request, mở email lấy mã OTP rồi điền vào registerOtp / forgotOtp.

| # | Request | Method | Endpoint |
|---|---|---|---|
| 1 | Register Customer | POST | `/auth/register` |
| 2 | Verify Register OTP | POST | `/auth/register/verify` |
| 3 | Register Manager (manager) | POST | `/auth/register-manager` |
| 4 | Forgot Password | POST | `/auth/forgot-password` |
| 5 | Verify OTP (đặt lại mật khẩu) | POST | `/auth/verify-otp` |

## 7. Cấu trúc một file `.bru`

```
meta { name, type: http, seq }          # seq quyết định thứ tự chạy trong folder
post { url: {{baseUrl}}/..., body: json, auth: bearer }
auth:bearer { token: {{customerToken}} }
body:json { ... }                       # hoặc body:multipart-form cho thương hiệu, ảnh
script:pre-request { ... }              # tạo biến trước khi gửi
script:post-response { ... }            # lưu mã vào biến: bru.setVar("orderId", res.getBody().data.orderId)
tests { test("status 200", ...) }       # kiểm tra kết quả bằng chai expect
docs { ... }                            # ghi chú
```

Mọi phản hồi của backend có dạng `{ success, status, message, data, errors, timestamp }`, dữ liệu nằm trong `data`.

## 8. Thêm request mới

- Tạo file `.bru` trong folder phù hợp, đặt `seq` lớn hơn request cuối.
- Dùng `{{baseUrl}}` và token `{{managerToken}}` hoặc `{{customerToken}}`.
- Lưu mã cần dùng lại bằng `bru.setVar(...)` trong `script:post-response`.
- Viết ít nhất 1 test kiểm tra mã trạng thái.

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân, cách xử lý |
|---|---|
| Login trả 400 | Email không phải Gmail hoặc thiếu trường |
| Login trả 401 | Sai mật khẩu, hoặc tài khoản bị khóa |
| Hàng loạt request 401 | Token hết hạn hoặc folder 00 chưa chạy, chạy lại từ folder 00 |
| `{{productId}}` không được thay | Chưa chạy folder 05, hoặc chạy CLI từng folder riêng lẻ |
| Folder 06 lỗi 400 "Invalid JSON response" | Backend chưa cấu hình Cloudinary |
| Folder 15 lỗi 500 | Chưa kết nối MongoDB hoặc thiếu khóa AI, đặt `skipTrackingAi: true` |
| "Dùng token đã đăng xuất" vẫn trả 200 | Redis không chạy nên token không bị thu hồi |
| Lỗi "bru.runner.skipRequest is not a function" | Bruno quá cũ, cập nhật Bruno |
