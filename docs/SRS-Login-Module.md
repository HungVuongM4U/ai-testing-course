# SRS – Software Requirements Specification
## Module: Đăng nhập (Login) – Perfex CRM (Anh Tester Demo)

| Mục | Nội dung |
|---|---|
| Sản phẩm | Perfex CRM – Anh Tester Automation Testing Demo |
| Module | Admin Authentication / Login |
| URL | https://crm.anhtester.com/admin/authentication |
| Phiên bản tài liệu | 1.0 |
| Ngày tạo | 2026-08-28 |
| Người tạo | hungvuong9968@gmail.com |
| Nguồn | Khảo sát trực tiếp trên hệ thống demo (black-box) |

---

## 1. Giới thiệu

### 1.1 Mục đích
Tài liệu mô tả yêu cầu chức năng và phi chức năng của module **Đăng nhập** khu vực quản trị (Admin) của hệ thống Perfex CRM. Tài liệu dùng làm cơ sở để thiết kế test case, kịch bản kiểm thử thủ công và tự động hoá.

### 1.2 Phạm vi
- Đăng nhập vào khu vực Admin bằng Email + Mật khẩu.
- Tuỳ chọn "Remember me" (ghi nhớ đăng nhập).
- Điều hướng sang chức năng "Forgot Password?".
- Đăng xuất (logout) và bảo vệ route khi chưa đăng nhập.

**Ngoài phạm vi:** đăng ký tài khoản, đăng nhập khu vực Client Portal, xác thực 2 lớp (2FA), đăng nhập qua mạng xã hội, khôi phục mật khẩu chi tiết (chỉ mô tả điểm vào).

### 1.3 Thuật ngữ
| Từ viết tắt | Ý nghĩa |
|---|---|
| SRS | Software Requirements Specification |
| CRM | Customer Relationship Management |
| CSRF | Cross-Site Request Forgery |
| SUT | System Under Test |

### 1.4 Tác nhân (Actors)
- **Staff / Admin user:** người dùng nội bộ có tài khoản trong bảng `staff`, đăng nhập để sử dụng CRM.
- **Khách chưa xác thực (Guest):** người truy cập chưa đăng nhập.

---

## 2. Mô tả tổng quan

### 2.1 Bối cảnh
Module Login là cổng vào duy nhất của khu vực `/admin`. Mọi route `/admin/*` đều yêu cầu phiên đăng nhập hợp lệ; nếu chưa đăng nhập, hệ thống chuyển hướng về trang Login.

### 2.2 Giao diện màn hình Login
| Thành phần | Loại | HTML | Bắt buộc | Ghi chú |
|---|---|---|---|---|
| Logo | Ảnh | `img` | - | Link về trang chủ `https://crm.anhtester.com/` |
| Tiêu đề | Text | "Login" | - | |
| Email Address | Input | `input#email[name=email][type=email]`, `autofocus` | Có | Con trỏ tự focus khi tải trang |
| Password | Input | `input#password[name=password][type=password]` | Có | Che ký tự nhập |
| Remember me | Checkbox | `input#remember[name=remember]` | Không | Mặc định không tích |
| Login | Button | `button[type=submit]` | - | Gửi form |
| Forgot Password? | Link | `a` → `/admin/authentication/forgot_password` | - | |
| CSRF token | Hidden | `input[name=csrf_token_name]` | - | Sinh mới mỗi lần tải trang |

### 2.3 Hành vi kỹ thuật quan sát được
- Form gửi bằng **HTTP POST** tới `https://crm.anhtester.com/admin/authentication`.
- Trường `email` có `type=email` → trình duyệt chặn submit khi sai định dạng (client-side validation).
- Đăng nhập thành công → HTTP redirect tới `/admin` (Dashboard).
- Đăng xuất qua `https://crm.anhtester.com/admin/authentication/logout` → quay về trang Login.

### 2.4 Ràng buộc & giả định
- Tài khoản demo dùng chung: `admin@example.com / 123456`.
- Hệ thống demo có thể bị reset dữ liệu định kỳ.
- Yêu cầu HTTPS.
- Trình duyệt hỗ trợ: các trình duyệt hiện đại (Chrome, Firefox, Edge, Safari) bản mới.

---

## 3. Yêu cầu chức năng

### FR-01 – Hiển thị màn hình đăng nhập
| # | Yêu cầu |
|---|---|
| FR-01.1 | Khi Guest truy cập `/admin/authentication`, hệ thống hiển thị form Login với các trường: Email Address, Password, Remember me, nút Login, link Forgot Password. |
| FR-01.2 | Con trỏ tự động focus vào trường Email Address. |
| FR-01.3 | Trường Password che (mask) ký tự người dùng nhập. |
| FR-01.4 | Checkbox "Remember me" mặc định không được tích. |
| FR-01.5 | Nếu người dùng **đã đăng nhập** truy cập `/admin/authentication`, hệ thống chuyển hướng thẳng tới Dashboard (không hiển thị form). |

### FR-02 – Xác thực đăng nhập thành công
| # | Yêu cầu |
|---|---|
| FR-02.1 | Khi nhập Email và Password hợp lệ, đúng của tài khoản đang hoạt động rồi bấm Login, hệ thống tạo phiên đăng nhập và chuyển hướng tới `/admin` (Dashboard). |
| FR-02.2 | Sau khi đăng nhập, người dùng truy cập được các route `/admin/*` được phân quyền. |
| FR-02.3 | Email không phân biệt hoa/thường (theo chuẩn email); khoảng trắng đầu/cuối email được cắt bỏ (cần xác nhận với dev). |

### FR-03 – Xử lý đăng nhập thất bại
| # | Yêu cầu | Thông báo |
|---|---|---|
| FR-03.1 | Sai email hoặc sai mật khẩu | "Invalid email or password" |
| FR-03.2 | Bỏ trống Email khi submit | "The Email Address field is required." |
| FR-03.3 | Bỏ trống Password khi submit | "The Password field is required." |
| FR-03.4 | Bỏ trống cả hai | Hiển thị đồng thời cả 2 thông báo ở FR-03.2 và FR-03.3 |
| FR-03.5 | Email sai định dạng (vd: `notanemail`) | Trình duyệt chặn submit và hiển thị gợi ý định dạng email (validation phía client) |
| FR-03.6 | Thông báo lỗi hiển thị dạng alert (nền đỏ nhạt) phía trên form; các giá trị đã nhập **không** được giữ lại trong ô nhập sau khi trang tải lại. |
| FR-03.7 | Thông báo khi sai thông tin **không tiết lộ** email có tồn tại hay không (dùng chung một câu "Invalid email or password"). |

### FR-04 – Remember me
| # | Yêu cầu |
|---|---|
| FR-04.1 | Khi tích "Remember me" và đăng nhập thành công, phiên đăng nhập được duy trì lâu dài (cookie ghi nhớ), người dùng không phải đăng nhập lại sau khi đóng/mở lại trình duyệt. |
| FR-04.2 | Khi **không** tích "Remember me", phiên kết thúc theo session mặc định (đóng trình duyệt / hết hạn session yêu cầu đăng nhập lại). |

### FR-05 – Điều hướng Forgot Password
| # | Yêu cầu |
|---|---|
| FR-05.1 | Bấm link "Forgot Password?" chuyển tới `/admin/authentication/forgot_password`. |
| FR-05.2 | Trang Forgot Password hiển thị 1 trường "Email Address" và nút "Confirm". |
| FR-05.3 | (Điểm vào – chi tiết thuộc SRS riêng của module Quên mật khẩu.) |

### FR-06 – Đăng xuất & bảo vệ route
| # | Yêu cầu |
|---|---|
| FR-06.1 | Người dùng đã đăng nhập có thể đăng xuất; sau khi đăng xuất, phiên bị huỷ và hiển thị lại trang Login. |
| FR-06.2 | Sau khi đăng xuất, dùng nút Back của trình duyệt hoặc truy cập trực tiếp URL `/admin/*` phải bị chuyển hướng về trang Login (không xem được nội dung đã cache). |
| FR-06.3 | Guest truy cập bất kỳ route `/admin/*` nào đều bị chuyển hướng về `/admin/authentication`. |

### FR-07 – Bảo mật form
| # | Yêu cầu |
|---|---|
| FR-07.1 | Mỗi lần tải trang Login sinh một `csrf_token_name` mới; submit thiếu/sai token bị từ chối. |
| FR-07.2 | Mật khẩu chỉ được gửi qua HTTPS bằng phương thức POST (không xuất hiện trên URL/query string). |
| FR-07.3 | Hệ thống nên có cơ chế chống dò mật khẩu (rate limiting / khoá tạm thời sau nhiều lần sai) – *cần xác nhận với dev*. |

---

## 4. Yêu cầu phi chức năng

| Mã | Loại | Yêu cầu |
|---|---|---|
| NFR-01 | Hiệu năng | Trang Login tải < 3s; phản hồi sau khi submit < 2s ở điều kiện mạng bình thường. |
| NFR-02 | Bảo mật | HTTPS bắt buộc; cookie phiên đặt `HttpOnly`, `Secure`; mật khẩu lưu dạng hash. |
| NFR-03 | Khả dụng | Thông báo lỗi rõ ràng, hiển thị tiếng Anh, đặt gần form. |
| NFR-04 | Tương thích | Hoạt động đúng trên Chrome/Firefox/Edge/Safari bản mới, độ phân giải desktop và mobile (responsive). |
| NFR-05 | Khả năng bảo trì | Thông báo lỗi lấy từ file ngôn ngữ, không hard-code. |
| NFR-06 | Kiểm thử | Các phần tử form có `id`/`name` ổn định (`email`, `password`, `remember`) phục vụ automation. |

---

## 5. Luồng xử lý

### 5.1 Luồng chính – Đăng nhập thành công
1. Guest mở `/admin/authentication`.
2. Hệ thống hiển thị form Login.
3. Người dùng nhập Email hợp lệ + Password đúng.
4. (Tuỳ chọn) tích "Remember me".
5. Bấm **Login**.
6. Hệ thống xác thực → tạo phiên → chuyển hướng `/admin` (Dashboard).

### 5.2 Luồng phụ / ngoại lệ
| Mã | Tình huống | Kết quả |
|---|---|---|
| A1 | Sai email/mật khẩu | Ở lại trang Login, hiển thị "Invalid email or password" |
| A2 | Thiếu trường bắt buộc | Hiển thị thông báo "The … field is required." |
| A3 | Email sai định dạng | Trình duyệt chặn submit |
| A4 | Token CSRF không hợp lệ | Từ chối request |
| A5 | Tài khoản bị vô hiệu hoá | Không đăng nhập được (thông báo lỗi chung) – *cần xác nhận* |
| A6 | Đã đăng nhập, mở lại trang Login | Chuyển hướng Dashboard |

---

## 6. Ma trận truy vết yêu cầu ↔ test case (khung)

| Yêu cầu | Test case gợi ý |
|---|---|
| FR-01 | TC_LOGIN_001: kiểm tra hiển thị đầy đủ phần tử; TC_LOGIN_002: autofocus Email; TC_LOGIN_003: password bị mask |
| FR-02 | TC_LOGIN_010: đăng nhập hợp lệ → Dashboard; TC_LOGIN_011: email có khoảng trắng đầu/cuối; TC_LOGIN_012: email viết hoa |
| FR-03 | TC_LOGIN_020: sai mật khẩu; TC_LOGIN_021: email không tồn tại; TC_LOGIN_022: bỏ trống email; TC_LOGIN_023: bỏ trống password; TC_LOGIN_024: bỏ trống cả hai; TC_LOGIN_025: email sai định dạng; TC_LOGIN_026: giá trị không được giữ lại sau lỗi |
| FR-04 | TC_LOGIN_030: remember me = true, đóng mở trình duyệt vẫn đăng nhập; TC_LOGIN_031: remember me = false |
| FR-05 | TC_LOGIN_040: link Forgot Password điều hướng đúng |
| FR-06 | TC_LOGIN_050: logout huỷ phiên; TC_LOGIN_051: back sau logout; TC_LOGIN_052: guest truy cập `/admin` bị redirect |
| FR-07 | TC_LOGIN_060: submit thiếu CSRF token; TC_LOGIN_061: mật khẩu không lộ trên URL; TC_LOGIN_062: brute-force / rate limit |
| NFR | TC_LOGIN_070: responsive mobile; TC_LOGIN_071: đo thời gian tải; TC_LOGIN_072: kiểm tra cookie HttpOnly/Secure |

---

## 7. Dữ liệu kiểm thử

| Loại | Email | Password | Kết quả mong đợi |
|---|---|---|---|
| Hợp lệ | `admin@example.com` | `123456` | Đăng nhập thành công |
| Sai mật khẩu | `admin@example.com` | `wrongpass` | "Invalid email or password" |
| Email không tồn tại | `nouser@example.com` | `123456` | "Invalid email or password" |
| Thiếu email | *(trống)* | `123456` | "The Email Address field is required." |
| Thiếu password | `admin@example.com` | *(trống)* | "The Password field is required." |
| Sai định dạng email | `notanemail` | `123456` | Trình duyệt chặn submit |
| SQL injection | `' OR '1'='1` | `' OR '1'='1` | Không đăng nhập, xử lý an toàn |
| XSS | `<script>alert(1)</script>` | bất kỳ | Không thực thi script, hiển thị an toàn |

---

## 8. Vấn đề mở / cần xác nhận với đội phát triển
1. Có rate limiting / khoá tài khoản sau N lần đăng nhập sai không?
2. Thời hạn cụ thể của cookie "Remember me"?
3. Hành vi khi tài khoản bị vô hiệu hoá / chưa kích hoạt?
4. Email có được trim khoảng trắng và chuẩn hoá hoa–thường trước khi so khớp không?
5. Có ghi log các lần đăng nhập (thành công/thất bại) không?
