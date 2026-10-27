# Nova Tech – API Test Collection (Bruno)

Bộ test API cho backend **Nova Tech** (nhom11.nova), viết bằng [Bruno](https://www.usebruno.com/). Gồm **84 request** chia thành 13 folder, chạy theo đúng luồng nghiệp vụ: đăng ký → đăng nhập → tạo danh mục/hãng/sản phẩm → giỏ hàng → đơn hàng → thanh toán → vận chuyển → thống kê → dọn dẹp.

- Base URL: `http://localhost:3636/api`
- Token và các ID (`categoryId`, `brandId`, `productId`, `orderId`...) được **lưu tự động** bằng script sau mỗi request, nên không cần copy tay.
- Có thể dùng trong **Bruno**, **Bruno CLI**, hoặc chuyển sang **Postman** (xem Phần 4).

---

## Mục lục

1. [Chuẩn bị](#1-chuẩn-bị)
2. [Cài đặt và mở trong Bruno](#2-cài-đặt-và-mở-trong-bruno)
3. [Biến môi trường](#3-biến-môi-trường)
4. [Dùng với Postman](#4-dùng-với-postman)
5. [Cách chạy test](#5-cách-chạy-test)
6. [Cấu trúc thư mục](#6-cấu-trúc-thư-mục)
7. [Cấu trúc một file request (.bru)](#7-cấu-trúc-một-file-request-bru)
8. [Luồng biến tự động](#8-luồng-biến-tự-động)
9. [Định dạng Response của API](#9-định-dạng-response-của-api)
10. [Danh sách request theo folder](#10-danh-sách-request-theo-folder)
11. [Cách thêm request mới](#11-cách-thêm-request-mới)
12. [Vấn đề cần lưu ý](#12-vấn-đề-cần-lưu-ý)
13. [Xử lý lỗi thường gặp](#13-xử-lý-lỗi-thường-gặp)

---

## 1. Chuẩn bị

| Yêu cầu | Ghi chú |
|---|---|
| Backend Nova Tech đang chạy | Port `3636`, `server.servlet.context-path=/api` |
| Database đã kết nối | Backend khởi động thành công |
| Tài khoản **MANAGER** | Phải có sẵn, hoặc tạo bằng request `Register Manager` (xem Phần 5) |
| Cấu hình gửi email của backend | Để test đăng ký và quên mật khẩu (OTP gửi qua email) |
| [Bruno](https://www.usebruno.com/downloads) | Bản Desktop (hoặc Bruno CLI nếu chạy bằng dòng lệnh) |

Kiểm tra backend đã chạy: mở `http://localhost:3636/api/categories` trên trình duyệt, nếu trả về JSON là ổn.

---

## 2. Cài đặt và mở trong Bruno

### 2.1. Lấy source

```bash
git clone https://github.com/lttboy25/nova-tech-be-testAPI.git
```

Hoặc giải nén file `Nova_tech_Bruno.zip`.

### 2.2. Mở collection

1. Mở Bruno.
2. Chọn **Open Collection** (hoặc `Collection` → `Open Collection`).
3. Chọn thư mục `Nova_tech_Bruno` (thư mục chứa file `bruno.json`, **không** chọn thư mục cha hay thư mục con).
4. Collection `Nova_tech` xuất hiện ở thanh bên trái, gồm các folder `00 Auth` … `12 Security & Cleanup`.

### 2.3. Chọn môi trường

Góc trên bên phải, bấm ô **No Environment** → chọn **Local**.

> Nếu quên chọn, các biến như `{{managerEmail}}` sẽ không được thay thế. Riêng `{{baseUrl}}` vẫn hoạt động vì còn được khai báo trong `collection.bru`.

---

## 3. Biến môi trường

### 3.1. Thêm / sửa biến trong Bruno

1. Góc trên bên phải → bấm ô môi trường → **Configure**.
2. Chọn môi trường **Local** (hoặc bấm **Create** để tạo môi trường mới, ví dụ `Staging`).
3. Thêm hoặc sửa các biến → **Save**.
4. Chọn lại môi trường vừa lưu ở ô dropdown.

Biến môi trường lưu ở file `environments/Local.bru`:

```
vars {
  baseUrl: http://localhost:3636/api
  managerEmail: tung@gmail.com
  managerPassword: 123456
  customerEmail: customer01@nova.test
  customerPassword: 123456
  newPassword: 654321
  forgotEmail: doi-thanh-email-that-cua-ban@gmail.com
  forgotPassword: 123456
  forgotOtp: 000000
  forgotNewPassword: dan-mat-khau-moi-tu-email
}
```

### 3.2. Ý nghĩa các biến

**Biến cấu hình (bạn tự điền, nằm trong `environments/Local.bru`):**

| Biến | Ý nghĩa |
|---|---|
| `baseUrl` | Đường dẫn gốc của API. Đổi khi chạy server khác (staging, máy bạn cùng nhóm...) |
| `managerEmail`, `managerPassword` | Tài khoản MANAGER |
| `customerEmail`, `customerPassword` | Tài khoản CUSTOMER |
| `newPassword` | Mật khẩu mới dùng khi test đổi mật khẩu |
| `forgotEmail` | **Email thật** để nhận OTP khi test quên mật khẩu |
| `forgotOtp` | Dán mã OTP 6 số nhận qua email |
| `forgotNewPassword` | Dán mật khẩu mới được gửi về email sau khi verify OTP |

**Biến runtime (script tự điền, không cần nhập):**

| Biến | Được lưu ở request | Dùng ở |
|---|---|---|
| `managerToken`, `managerRefreshToken` | `Login Manager` | Mọi request của manager |
| `customerToken`, `customerRefreshToken` | `Login Customer`, `Refresh Token` | Mọi request của customer, `Logout` |
| `customerId` | `My Profile (customer)` | Get User By Id, Active/Inactive User |
| `logId` | `Get Logs` | `Get Log By Id` |
| `categoryId` | `Create Category` | Brand, Product, Category, Cleanup |
| `brandId` | `Create Brand` | Product, Brand, Cleanup |
| `productId` | `Create Product` | Image, Cart, Stock, Cleanup |
| `imageId` | `Upload Image` | Set Primary, Delete Image |
| `cartItemId` | `Get Cart` / `Re-get Cart` | Update Quantity, Create Order |
| `orderId` | `Create Order From Cart` | Payment, Shipping, Cancel |
| `paymentId` | `Create Payment (customer)` | Process, Confirm, Receipt |
| `shippingId` | `Create Shipping (customer)` | Track, Update Status |

> Biến runtime chỉ sống trong phiên làm việc, **đóng Bruno là mất**. Khi mở lại, chạy lại từ folder `00 Auth` để lấy token mới.

### 3.3. Thứ tự ưu tiên khi trùng tên biến

Bruno áp dụng từ cao xuống thấp: **biến khai báo trong request (`vars:pre-request`)** → biến runtime (`bru.setVar`) → biến môi trường → biến collection. Vì vậy nếu một request tự khai báo cứng một biến (ví dụ token) thì nó sẽ **ghi đè** giá trị script đã lưu. Xem Phần 12.

---

## 4. Dùng với Postman

Postman không đọc trực tiếp file `.bru`, nên cần đi qua bước xuất/nhập:

### 4.1. Xuất collection từ Bruno

1. Trong Bruno, bấm chuột phải vào collection `Nova_tech` (hoặc dấu `…` cạnh tên).
2. Chọn **Export Collection** (hoặc `Collection Settings` → `Export`).
3. Chọn định dạng **Postman Collection** → lưu ra file `Nova_tech.postman_collection.json`.

### 4.2. Nhập vào Postman

1. Mở Postman → **Import** (góc trên bên trái).
2. Kéo thả file `Nova_tech.postman_collection.json` vào → **Import**.

### 4.3. Tạo Environment trong Postman

1. Vào **Environments** → **Create Environment**, đặt tên `Nova Local`.
2. Thêm các biến (cột *Initial value* và *Current value* điền giống nhau):

| Variable | Value |
|---|---|
| `baseUrl` | `http://localhost:3636/api` |
| `managerEmail` | email manager của bạn |
| `managerPassword` | `123456` |
| `customerEmail` | email customer của bạn |
| `customerPassword` | `123456` |
| `newPassword` | `654321` |

3. Chọn environment `Nova Local` ở góc trên bên phải.

### 4.4. Chuyển script sang cú pháp Postman

Script trong Bruno dùng API của Bruno. Sau khi nhập vào Postman, **kiểm tra lại tab Scripts/Tests** của từng request, vì cú pháp khác nhau:

| Bruno | Postman |
|---|---|
| `res.getBody()` | `pm.response.json()` |
| `res.getStatus()` | `pm.response.code` |
| `bru.setVar("x", v)` | `pm.environment.set("x", v)` (hoặc `pm.collectionVariables.set`) |
| `bru.getVar("x")` | `pm.environment.get("x")` |
| `expect(...).to.be.oneOf([200])` | `pm.expect(...).to.be.oneOf([200])` trong `pm.test(...)` |
| `{{$timestamp}}` | `{{$timestamp}}` (dùng được y nguyên) |

Ví dụ script lưu token sau khi đăng nhập, bản Postman:

```javascript
const r = pm.response.json().result;
if (r) {
  pm.environment.set("managerToken", r.accessToken);
  pm.environment.set("managerRefreshToken", r.refreshToken);
}
```

Ví dụ test:

```javascript
pm.test("status 200", function () {
  pm.expect(pm.response.code).to.be.oneOf([200]);
});
```

Với request upload file (`Create Brand`, `Upload Image`), vào tab **Body → form-data** và chọn lại file ảnh thật.

> Nếu chỉ cần chạy test tự động thì dùng Bruno hoặc Bruno CLI sẽ ít việc hơn, vì không phải chuyển đổi script.

---

## 5. Cách chạy test

### 5.1. Chạy một request

Bấm vào request ở thanh trái → bấm **Send** (hoặc `Ctrl + Enter`). Xem kết quả ở panel bên phải: tab **Response**, **Timeline** và **Tests** (tick xanh là pass).

### 5.2. Chạy cả folder hoặc cả collection (Runner)

1. Chuột phải vào folder (hoặc collection) → **Run**.
2. Bấm **Run Collection**.
3. Runner chạy tuần tự theo thứ tự folder (`00` → `12`) và trong mỗi folder theo `seq` của request.

### 5.3. Lần chạy đầu tiên (checklist)

1. Backend đang chạy, môi trường **Local** đã chọn.
2. Đảm bảo **tài khoản manager tồn tại**: chạy tay `00 Auth / Register Manager` một lần (hoặc tạo sẵn trong DB). Request này nằm cuối folder Auth nên Runner sẽ chạy `Login Manager` trước khi tài khoản được tạo.
3. Với `Create Brand` và `Upload Image` cần chọn file ảnh thật (xem Phần 13). Repo không kèm sẵn `logo.png` và `product.jpg`.
4. Chạy folder `00 Auth` → `12 Security & Cleanup` bằng Runner.

### 5.4. Các request không nên chạy tự động

- `Forgot Password` và `Verify OTP` (trong `00 Auth`): OTP được gửi về email thật nên phải **chạy tay**: gọi `Forgot Password` → lấy OTP trong email → điền vào body của `Verify OTP` → gửi. Nếu chạy Runner, `Verify OTP` sẽ trả 400 vì OTP trong file là giá trị cũ. Hãy bỏ chọn hai request này trong cấu hình Runner (nếu bản Bruno của bạn hỗ trợ) hoặc chấp nhận 2 request fail.
- Tài liệu trong `collection.bru` có nhắc "folder 13 Forgot Password", nhưng folder này **chưa tồn tại** trong repo.

### 5.5. Chạy bằng Bruno CLI

```bash
npm install -g @usebruno/cli

# chạy tại thư mục Nova_tech_Bruno
cd Nova_tech_Bruno

# chạy toàn bộ collection với môi trường Local
bru run --env Local

# chạy riêng 1 folder
bru run "03 Category" --env Local

# xuất báo cáo HTML (tùy phiên bản CLI)
bru run --env Local --reporter-html report.html
```

Phù hợp để chạy trong CI hoặc kiểm tra nhanh trước khi merge.

---

## 6. Cấu trúc thư mục

```
Nova_tech_Bruno/
├── bruno.json              # Khai báo collection (tên, phiên bản, thư mục bỏ qua)
├── collection.bru          # Biến baseUrl + mô tả (docs) của collection
├── environments/
│   └── Local.bru           # Biến môi trường (Phần 3)
├── 00 Auth/                # Đăng ký, đăng nhập, refresh, quên mật khẩu
├── 01 User/                # Hồ sơ, đổi mật khẩu, khóa/mở khóa user
├── 02 AuditLog/            # Nhật ký hệ thống
├── 03 Category/            # Danh mục
├── 04 Brand/               # Thương hiệu
├── 05 Product/             # Sản phẩm, điều chỉnh tồn kho
├── 06 ProductImage/        # Ảnh sản phẩm
├── 07 Cart/                # Giỏ hàng
├── 08 Order/               # Đơn hàng
├── 09 Payment/             # Thanh toán
├── 10 Shipping/            # Vận chuyển
├── 11 Statistics/          # Thống kê
└── 12 Security & Cleanup/  # Test phân quyền + dọn dữ liệu + logout
```

Mỗi folder có:
- `folder.bru`: tên folder và `seq` (thứ tự chạy của folder).
- Các file `*.bru`: mỗi file là một request.

Tên folder đánh số `00`–`12` để Runner chạy đúng thứ tự phụ thuộc dữ liệu (cần có `productId` trước khi thêm vào giỏ, cần `orderId` trước khi thanh toán...).

---

## 7. Cấu trúc một file request (.bru)

Mỗi file `.bru` là text thuần, gồm các khối. Ví dụ `Create Product.bru`:

```
meta {                                  # (1) Thông tin chung
  name: Create Product
  type: http
  seq: 1                                # thứ tự chạy trong folder
}

post {                                  # (2) Method + URL + kiểu body + kiểu auth
  url: {{baseUrl}}/products
  body: json
  auth: bearer
}

auth:bearer {                           # (3) Token xác thực
  token: {{managerToken}}
}

body:json {                             # (4) Dữ liệu gửi đi
  {
    "name": "iPhone 15 {{$timestamp}}",
    "price": 20000000,
    "stock": 100,
    "brandId": "{{brandId}}",
    "categoryId": "{{categoryId}}"
  }
}

script:post-response {                  # (5) Chạy sau khi nhận response: lưu biến
  const r = res.getBody().result || res.getBody();
  if (r.productId) bru.setVar("productId", r.productId);
}

tests {                                 # (6) Kiểm tra kết quả
  test("status 201", function () {
    expect(res.getStatus()).to.be.oneOf([201]);
  });
}

docs {                                  # (7) Ghi chú cho người dùng
  ...
}
```

| Khối | Bắt buộc | Công dụng |
|---|---|---|
| `meta` | Có | Tên và thứ tự chạy `seq` |
| `get/post/put/patch/delete` | Có | Method, `url`, `body` (`none`/`json`/`multipartForm`), `auth` (`none`/`bearer`) |
| `auth:bearer` | Khi `auth: bearer` | Dùng `{{managerToken}}` hoặc `{{customerToken}}` |
| `params:query` | Không | Query string dạng bảng |
| `body:json`, `body:multipart-form` | Khi có body | Nội dung gửi đi |
| `vars:pre-request` | Không | Khai báo biến chỉ cho request này (ghi đè biến khác cùng tên) |
| `script:post-response` | Không | Lưu token/ID vào biến runtime |
| `tests` | Nên có | Assert status code |
| `docs` | Không | Giải thích, giá trị enum hợp lệ |

### Quy ước viết test

- **Request nghiệp vụ**: kiểm tra mã thành công, ví dụ `oneOf([200])`, `oneOf([201])`, `oneOf([204])`.
- **Request kiểm tra phân quyền**: tên có chữ "mong doi 403" hoặc "mong doi 401", test mong đợi lỗi đúng mã.
- **Request dọn dẹp**: chấp nhận cả mã lỗi nghiệp vụ (`204, 400, 409`) để không làm đỏ cả luồng khi dữ liệu đang được dùng.
- Dùng `{{$timestamp}}` trong tên để tránh trùng dữ liệu khi chạy nhiều lần.
- Script đọc dữ liệu qua `res.getBody().result || res.getBody()` vì API bọc dữ liệu trong `result` (xem Phần 9).

---

## 8. Luồng biến tự động

```
Login Manager ──► managerToken
Login Customer ─► customerToken, customerRefreshToken
My Profile ─────► customerId

Create Category ► categoryId ─┐
Create Brand ───► brandId ────┼─► Create Product ─► productId ─► Upload Image ─► imageId
                              │                          │
                              │                          ▼
                              │                  Add Product To Cart
                              │                          │
                              │                  Get Cart ─► cartItemId
                              │                          │
                              │            Create Order From Cart ─► orderId
                              │                          │
                              │          ┌───────────────┴───────────────┐
                              │   Create Payment ─► paymentId     Create Shipping ─► shippingId
                              │
Cleanup: Cancel Order → Delete Product → Delete Brand → Delete Category
```

---

## 9. Định dạng Response của API

Backend dùng `Response<T>` và global exception, nên mọi API trả JSON cùng một khung.

**Thành công** (dữ liệu nằm trong `result`):

```json
{
  "status": 200,
  "message": "Đăng nhập thành công",
  "result": {
    "accessToken": "...",
    "refreshToken": "..."
  }
}
```

**Lỗi** (`status` là mã trong `ErrorCode`, HTTP status cũng theo `ErrorCode`):

```json
{
  "status": 1005,
  "message": "Email or password is incorrect"
}
```

Một số mã hay gặp khi test:

| `status` | Tên | HTTP | Khi nào gặp |
|---|---|---|---|
| 1001 | `UNAUTHENTICATED` | 401 | Không gửi token / token sai (request `Khong token - mong doi 401`) |
| 1002 | `UNAUTHORIZED` | 403 | Customer gọi API của manager (các request `mong doi 403`) |
| 1003 | `INVALID_TOKEN` | 401 | Token hoặc refresh token hết hạn |
| 1005 | `INVALID_CREDENTIALS` | 401 | Sai email hoặc mật khẩu |
| 1101 | `USER_EXISTED` | 409 | Đăng ký trùng email |
| 1201 / 1202 | `OTP_INVALID` / `OTP_INCORRECT` | 400 | OTP hết hạn / sai |
| 9999 | `UNCATEGORIZED_EXCEPTION` | 500 | Lỗi chưa được xử lý |

Danh sách đầy đủ xem file `ErrorCode.java` của backend.

---

## 10. Danh sách request theo folder

Vai trò: **Public** = không cần token · **Customer** = `customerToken` · **Manager** = `managerToken`.

### 00 Auth (7)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Register Customer | POST | `/auth/register` | Public |
| Login Manager | POST | `/auth/login` | Public |
| Forgot Password | POST | `/auth/forgot-password` | Public |
| Login Customer | POST | `/auth/login` | Public |
| Verify OTP | POST | `/auth/verify-otp` | Public |
| Refresh Token | POST | `/auth/refresh` | Public |
| Register Manager | POST | `/auth/register-manager` | Public |

### 01 User (7)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| My Profile | GET | `/users/my` | Customer |
| Update Profile | PUT | `/users/update` | Customer |
| Change Password | PUT | `/users/change-password` | Customer |
| Get List User | GET | `/users?keyword=&role=&page=&size=` | Manager |
| Get User By Id | GET | `/users/{{customerId}}` | Manager |
| Inactive User | PUT | `/users/inactive-user` | Manager |
| Active User | PUT | `/users/active-user` | Manager |

### 02 AuditLog (3)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Get Logs | GET | `/audit-logs` | Manager |
| Get Log By Id | GET | `/audit-logs/{{logId}}` | Manager |
| Get Logs By IP | GET | `/audit-logs/ip/{ip}` | Manager |

### 03 Category (7)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Create Category | POST | `/categories` | Manager |
| Get Categories | GET | `/categories` | Public |
| Get Category By Id | GET | `/categories/{{categoryId}}` | Public |
| Get Products By Category | GET | `/categories/{{categoryId}}/products` | Public |
| Update Category Info | PUT | `/categories/info` | Manager |
| Inactive Category | PUT | `/categories/inactive` | Manager |
| Active Category | PUT | `/categories/active` | Manager |

### 04 Brand (6)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Create Brand | POST | `/brands` (multipart: `brand` JSON + `logo`) | Manager |
| Get Brands | GET | `/brands` | Manager |
| Update Brand | PUT | `/brands/{{brandId}}` | Manager |
| Deactivate Brand | PATCH | `/brands/{{brandId}}/deactivate` | Manager |
| Activate Brand | PATCH | `/brands/{{brandId}}/activate` | Manager |
| Get Products By Brand | GET | `/brands/{{brandId}}/products` | Manager |

### 05 Product (8)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Create Product | POST | `/products` | Manager |
| Get Products | GET | `/products` | Manager |
| Get Product Detail | GET | `/products/{{productId}}` | Manager |
| Update Product | PUT | `/products/{{productId}}` | Manager |
| Adjust Stock - IMPORT | PATCH | `/products/{{productId}}/stock` | Manager |
| Adjust Stock - SALE | PATCH | `/products/{{productId}}/stock` | Manager |
| Delete Product (soft) | DELETE | `/products/{{productId}}` | Manager |
| Restore Product | PATCH | `/products/{{productId}}/restore` | Manager |

### 06 ProductImage (4)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Upload Image | POST | `/products/{{productId}}/images` (multipart: `file`) | Manager |
| Get Images By Product | GET | `/products/{{productId}}/images` | Manager |
| Set Primary Image | PATCH | `/products/{{productId}}/images/{{imageId}}/primary` | Manager |
| Delete Image | DELETE | `/products/{{productId}}/images/{{imageId}}` | Manager |

### 07 Cart (4)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Add Product To Cart | PUT | `/v1/cart/product/{{productId}}` | Customer |
| Get Cart | GET | `/v1/cart` | Customer |
| Update Quantity | PATCH | `/v1/cart?cartItem=&quantity=` | Customer |
| Delete Product In Cart | DELETE | `/v1/cart/product/{{productId}}` | Customer |

### 08 Order (9)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Re-add To Cart | PUT | `/v1/cart/product/{{productId}}` | Customer |
| Re-get Cart | GET | `/v1/cart` | Customer |
| Create Order From Cart | POST | `/v1/order/from-cart` | Customer |
| Get Order Detail | GET | `/v1/order/{{orderId}}` | Customer |
| Get My Orders | GET | `/v1/order` | Customer |
| Get Order History | GET | `/v1/order/history` | Customer |
| Admin - Get All Orders | GET | `/v1/order/admin` | Manager |
| Admin - Update Order Status | PATCH | `/v1/order/admin/{{orderId}}?status=` | Manager |
| Admin - Update Status Batch | PATCH | `/v1/order/admin/status` | Manager |

Luồng trạng thái đơn: `PENDING → CONFIRMED → SHIPPING → DELIVERED`.

### 09 Payment (7)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Create Payment | POST | `/payments` (`CASH` / `CREDIT_CARD`) | Customer |
| Process Payment | POST | `/payments/{{paymentId}}/process` | Customer |
| Confirm Payment | POST | `/payments/{{paymentId}}/confirm` | Manager |
| Get Payment By Order | GET | `/payments/order/{{orderId}}` | Customer |
| Get Receipt | GET | `/payments/{{paymentId}}/receipt` | Customer |
| Payment History | GET | `/payments` | Manager |
| Customer Confirm - mong doi 403 | POST | `/payments/{{paymentId}}/confirm` | Customer, mong đợi **403** |

### 10 Shipping (8)
| Request | Method | Endpoint | Vai trò |
|---|---|---|---|
| Preview Shipping Fee | POST | `/shippings/fee` | Customer |
| Create Shipping | POST | `/shippings` (`STANDARD` / `EXPRESS`) | Customer |
| Get Shipping By Order | GET | `/shippings/order/{{orderId}}` | Customer |
| Track Shipment | GET | `/shippings/{{shippingId}}/track` | Customer |
| Get Shippings | GET | `/shippings` | Manager |
| Update Status | PATCH | `/shippings/{{shippingId}}/status` | Manager |
| Update Actual Delivery | PATCH | `/shippings/{{shippingId}}/actual-delivery` | Manager |
| Customer Update Status - mong doi 403 | PATCH | `/shippings/{{shippingId}}/status` | Customer, mong đợi **403** |

### 11 Statistics (6) – Manager
| Request | Endpoint |
|---|---|
| Revenue | `/statistics/revenue?period=DAY\|MONTH\|YEAR` |
| Orders By Status | `/statistics/orders` |
| Inventory | `/statistics/inventory?threshold=10` |
| Best Sellers | `/statistics/best-sellers?limit=10` |
| Category Revenue | `/statistics/category-revenue` |
| Brand Revenue | `/statistics/brand-revenue` |

### 12 Security & Cleanup (8)
| Request | Mục đích | Mong đợi |
|---|---|---|
| Cancel Order | Hủy đơn để giải phóng dữ liệu | 204 / 400 / 409 |
| Khong token - mong doi 401 | Gọi `/users/my` không token | **401** |
| Customer goi API manager - mong doi 403 | Customer gọi `/users` | **403** |
| Customer xem thong ke - mong doi 403 | Customer gọi `/statistics/revenue` | **403** |
| Logout Customer | Thu hồi refresh token | 200 |
| Cleanup - Delete Product | Xóa sản phẩm test | 204 |
| Cleanup - Delete Brand | Xóa hãng test | 204 / 400 / 409 |
| Cleanup - Remove Category | Xóa danh mục test | 200 / 204 / 400 / 409 |

> Lưu ý prefix: nhóm Cart và Order dùng `/v1/...`, các nhóm còn lại không có `/v1`.

---

## 11. Cách thêm request mới

1. Chuột phải vào folder phù hợp → **New Request**.
2. Chọn method, nhập URL bắt đầu bằng `{{baseUrl}}/...`.
3. Tab **Auth** → chọn **Bearer Token** → nhập `{{managerToken}}` hoặc `{{customerToken}}`.
4. Tab **Body** (nếu cần) → nhập JSON. Dùng `{{$timestamp}}` để tránh trùng tên.
5. Tab **Script → Post Response**: nếu request tạo ra ID cần dùng về sau, lưu lại:
   ```javascript
   const r = res.getBody().result || res.getBody();
   if (r.xxxId) bru.setVar("xxxId", r.xxxId);
   ```
6. Tab **Tests**: thêm assert status code:
   ```javascript
   test("status 200", function () {
     expect(res.getStatus()).to.be.oneOf([200]);
   });
   ```
7. Đặt `seq` sao cho request nằm đúng chỗ trong luồng (kéo thả trong sidebar để đổi thứ tự).
8. Nếu thêm folder mới: đặt tên đánh số tiếp theo (`13 ...`) và chỉnh `seq` trong `folder.bru`.
9. Với test lỗi (401/403/404...): đặt tên có ghi rõ mã mong đợi và `oneOf([403])` tương ứng.

---

## 12. Vấn đề cần lưu ý

Một số điểm trong collection hiện tại nên được xử lý để chạy ổn định và an toàn:

1. **Token cứng trong file request.** `01 User/My Profile (customer).bru` và `01 User/Change Password.bru` đang khai báo `customerToken` cứng trong `vars:pre-request`. Giá trị này ghi đè token mà `Login Customer` vừa lưu, và token đó đã hết hạn (đồng thời là token của tài khoản MANAGER). Hậu quả: hai request này trả 401 hoặc lấy nhầm tài khoản. **Cách sửa:** xóa dòng `customerToken: ...` trong khối `vars:pre-request` của hai file. Token cứng còn bị lộ khi push lên Git.
2. **Email, mật khẩu cứng trong request.** Các request `Register`, `Login`, `Forgot Password`, `Verify OTP` đang ghi thẳng email/mật khẩu vào body, trong khi `environments/Local.bru` đã có sẵn `managerEmail`, `customerEmail`... nhưng chưa được dùng. Nên đổi body sang `{{managerEmail}}`, `{{managerPassword}}`, `{{customerEmail}}`, `{{customerPassword}}` để mỗi người dùng email riêng mà không sửa file.
3. **`vars:pre-request` đặt nhầm.** `Register Customer` và `Register Manager` đang khai báo `customerEmail` / `customerPassword` mà body không dùng, và giá trị bị đảo giữa hai request. Nên xóa các khối này.
4. **Không commit dữ liệu nhạy cảm.** Nếu public repo, không để email thật, mật khẩu hoặc token trong `environments/*.bru`. Có thể tạo `environments/Local.example.bru` làm mẫu và thêm file thật vào `.gitignore`.
5. **File ảnh chưa có trong repo.** `Create Brand` (`logo.png`, đang tắt bằng dấu `~`) và `Upload Image` (`product.jpg`) tham chiếu file không có trong repo.
6. **Docs nhắc folder 13** (`Forgot Password`) nhưng folder này chưa tồn tại. Nên cập nhật `collection.bru` hoặc tạo folder.
7. **File `.gitignore` đang rỗng.** Nên thêm các dòng cần thiết (ví dụ `node_modules`, báo cáo `report.html`, file môi trường chứa thông tin thật).

---

## 13. Xử lý lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| `ECONNREFUSED` / không gọi được API | Backend chưa chạy hoặc sai port | Chạy backend, kiểm tra port `3636` |
| 404 ở mọi request | Thiếu hoặc thừa `/api` trong `baseUrl` | `baseUrl` phải là `http://localhost:3636/api` |
| URL còn nguyên `{{baseUrl}}` hoặc `{{productId}}` | Chưa chọn environment, hoặc chưa chạy request tạo ID | Chọn môi trường **Local**; chạy request tạo dữ liệu trước |
| 401 ở mọi request có token | Token hết hạn hoặc chưa đăng nhập | Chạy lại `Login Manager` / `Login Customer` (hoặc `Refresh Token`) |
| 401 ở `My Profile` / `Change Password` dù vừa đăng nhập | Token cứng trong `vars:pre-request` | Xem Phần 12, mục 1 |
| `Login Manager` lỗi 401 lần đầu chạy | Chưa có tài khoản manager | Chạy tay `Register Manager` trước |
| 403 ở request của manager | Đang dùng nhầm `customerToken` hoặc tài khoản không phải MANAGER | Kiểm tra `auth:bearer` dùng `{{managerToken}}` |
| 409 khi đăng ký | Email đã tồn tại | Bình thường khi chạy lại; các test Register chấp nhận 409 |
| `Verify OTP` trả 400 | OTP sai/hết hạn (5 phút) hoặc nhập quá 5 lần | Gọi lại `Forgot Password` (cách nhau ít nhất 60 giây) rồi dùng OTP mới |
| Không nhận được email | Cấu hình mail backend sai, hoặc dùng email giả | Dùng email thật cho `forgotEmail`, kiểm tra cấu hình SMTP và thư mục Spam |
| Upload ảnh lỗi 400 / 415 | Chưa chọn file, hoặc sai định dạng | Chọn file JPEG, PNG hoặc WEBP, dưới 5MB |
| `Create Order From Cart` lỗi | `cartItemId` trống (giỏ hàng rỗng) | Chạy `Add Product To Cart` và `Get Cart` trước |
| Mở lại Bruno bị mất token / ID | Biến runtime không lưu qua phiên | Chạy lại từ folder `00 Auth` |
| Dữ liệu test trùng tên | Chạy nhiều lần | Request tạo dữ liệu đã dùng `{{$timestamp}}`; chạy folder `12` để dọn |

---

## Liên hệ và đóng góp

- Repo: <https://github.com/lttboy25/nova-tech-be-testAPI>
- Khi thêm hoặc sửa request, giữ nguyên quy ước đặt tên folder `NN Tên`, `seq` của request, và luôn có block `tests`.
- Commit theo chuẩn Conventional Commits, ví dụ: `test(order): thêm request hủy đơn hàng`.
