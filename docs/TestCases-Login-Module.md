# Test Cases – Module Đăng nhập (Login)
## Perfex CRM – Anh Tester Demo

| Mục | Nội dung |
|---|---|
| Sản phẩm | Perfex CRM – Anh Tester Automation Testing Demo |
| Module | Admin Authentication / Login |
| URL | https://crm.anhtester.com/admin/authentication |
| Tài liệu nguồn | [SRS-Login-Module.md](SRS-Login-Module.md) v1.0 |
| Phiên bản | 1.0 |
| Ngày tạo | 2026-08-28 |
| Người tạo | hungvuong9968@gmail.com |
| Tài khoản demo | `admin@example.com` / `123456` |

---

## 1. Điều kiện chung (Global Preconditions)

- Truy cập được Internet và mở được `https://crm.anhtester.com/admin/authentication`.
- Trình duyệt được hỗ trợ (Chrome/Firefox/Edge/Safari bản mới), đã xoá cookie/session của site trước khi bắt đầu bộ test.
- Tài khoản `admin@example.com / 123456` đang tồn tại và hoạt động trên hệ thống demo.
- Với các case cần "đã đăng nhập": thực hiện đăng nhập hợp lệ trước.

## 2. Chú thích

| Ký hiệu | Ý nghĩa |
|---|---|
| P1 | Ưu tiên cao – luồng chính / bảo mật |
| P2 | Ưu tiên trung bình |
| P3 | Ưu tiên thấp – phụ trợ / giao diện |
| Type | `Positive`, `Negative`, `UI`, `Security`, `Compat`, `Perf` |

---

## 3. Bộ Test Case

### 3.1 FR-01 – Hiển thị màn hình đăng nhập

---

**TC_LOGIN_001 — Hiển thị đầy đủ các thành phần của form Login**
- **Yêu cầu liên quan:** FR-01.1
- **Ưu tiên / Type:** P1 / UI
- **Điều kiện:** Chưa đăng nhập
- **Các bước:**
  1. Mở `https://crm.anhtester.com/admin/authentication`
- **Kết quả mong đợi:**
  - Hiển thị logo Anh Tester, tiêu đề "Login"
  - Có ô "Email Address", ô "Password", checkbox "Remember me"
  - Có nút "Login" và link "Forgot Password?"

---

**TC_LOGIN_002 — Con trỏ tự động focus vào ô Email Address**
- **Yêu cầu liên quan:** FR-01.2
- **Ưu tiên / Type:** P3 / UI
- **Điều kiện:** Chưa đăng nhập
- **Các bước:**
  1. Mở trang Login
  2. Không click chuột, gõ ngay từ bàn phím
- **Kết quả mong đợi:** Ký tự gõ vào xuất hiện trong ô Email Address (ô này đang được focus, thuộc tính `autofocus`).

---

**TC_LOGIN_003 — Ô Password che ký tự nhập**
- **Yêu cầu liên quan:** FR-01.3
- **Ưu tiên / Type:** P2 / Security
- **Điều kiện:** Chưa đăng nhập
- **Các bước:**
  1. Mở trang Login
  2. Nhập `123456` vào ô Password
- **Kết quả mong đợi:** Ô Password hiển thị dấu chấm/•, không hiện chữ `123456` (input `type=password`).

---

**TC_LOGIN_004 — Checkbox "Remember me" mặc định không được tích**
- **Yêu cầu liên quan:** FR-01.4
- **Ưu tiên / Type:** P3 / UI
- **Các bước:**
  1. Mở trang Login
- **Kết quả mong đợi:** Checkbox "Remember me" ở trạng thái bỏ tích.

---

**TC_LOGIN_005 — Link "Forgot Password?" điều hướng đúng**
- **Yêu cầu liên quan:** FR-01.1, FR-05.1
- **Ưu tiên / Type:** P2 / Positive
- **Các bước:**
  1. Mở trang Login
  2. Click link "Forgot Password?"
- **Kết quả mong đợi:** Chuyển tới `https://crm.anhtester.com/admin/authentication/forgot_password`, hiển thị tiêu đề "Forgot Password", 1 ô "Email Address" và nút "Confirm".

---

**TC_LOGIN_006 — Logo liên kết về trang chủ**
- **Yêu cầu liên quan:** FR-01.1
- **Ưu tiên / Type:** P3 / UI
- **Các bước:**
  1. Mở trang Login
  2. Click vào logo
- **Kết quả mong đợi:** Chuyển tới `https://crm.anhtester.com/`.

---

**TC_LOGIN_007 — Người dùng đã đăng nhập mở lại trang Login**
- **Yêu cầu liên quan:** FR-01.5, A6
- **Ưu tiên / Type:** P2 / Positive
- **Điều kiện:** Đã đăng nhập hợp lệ
- **Các bước:**
  1. Ở tab đang đăng nhập, mở `https://crm.anhtester.com/admin/authentication`
- **Kết quả mong đợi:** Hệ thống chuyển hướng thẳng tới Dashboard (`/admin`), không hiển thị form Login.

---

### 3.2 FR-02 – Xác thực đăng nhập thành công

---

**TC_LOGIN_010 — Đăng nhập hợp lệ, không tích Remember me**
- **Yêu cầu liên quan:** FR-02.1, Luồng chính
- **Ưu tiên / Type:** P1 / Positive
- **Điều kiện:** Chưa đăng nhập
- **Dữ liệu:** Email `admin@example.com`, Password `123456`
- **Các bước:**
  1. Mở trang Login
  2. Nhập Email và Password đúng
  3. Bấm "Login"
- **Kết quả mong đợi:**
  - Đăng nhập thành công, chuyển hướng tới `/admin` (Dashboard)
  - Hiển thị nội dung Dashboard (Invoice overview, Tasks, To Do…)

---

**TC_LOGIN_011 — Đăng nhập hợp lệ có tích Remember me**
- **Yêu cầu liên quan:** FR-02.1, FR-04.1
- **Ưu tiên / Type:** P1 / Positive
- **Dữ liệu:** `admin@example.com` / `123456`
- **Các bước:**
  1. Mở trang Login
  2. Nhập Email + Password đúng
  3. Tích "Remember me"
  4. Bấm "Login"
- **Kết quả mong đợi:** Đăng nhập thành công, chuyển tới Dashboard; cookie ghi nhớ được tạo (kiểm tra ở TC_LOGIN_030).

---

**TC_LOGIN_012 — Truy cập route /admin/* sau khi đăng nhập**
- **Yêu cầu liên quan:** FR-02.2
- **Ưu tiên / Type:** P2 / Positive
- **Điều kiện:** Đã đăng nhập hợp lệ
- **Các bước:**
  1. Mở trực tiếp `https://crm.anhtester.com/admin/clients`
- **Kết quả mong đợi:** Trang Customers hiển thị bình thường, không bị chuyển về Login.

---

**TC_LOGIN_013 — Email không phân biệt hoa/thường**
- **Yêu cầu liên quan:** FR-02.3
- **Ưu tiên / Type:** P2 / Positive
- **Dữ liệu:** Email `ADMIN@EXAMPLE.COM`, Password `123456`
- **Các bước:**
  1. Mở trang Login
  2. Nhập email viết hoa + password đúng
  3. Bấm "Login"
- **Kết quả mong đợi:** Đăng nhập thành công (email so khớp không phân biệt hoa/thường). *Nếu thất bại → ghi nhận, xác nhận với dev (mục 8 SRS).*

---

**TC_LOGIN_014 — Email có khoảng trắng đầu/cuối**
- **Yêu cầu liên quan:** FR-02.3
- **Ưu tiên / Type:** P2 / Negative-boundary
- **Dữ liệu:** Email `"  admin@example.com  "`, Password `123456`
- **Các bước:**
  1. Nhập email kèm khoảng trắng đầu/cuối + password đúng
  2. Bấm "Login"
- **Kết quả mong đợi:** Hệ thống trim khoảng trắng và đăng nhập thành công. *Nếu báo lỗi → ghi nhận để xác nhận với dev.*

---

**TC_LOGIN_015 — Đăng nhập rồi mở tab mới cùng trình duyệt**
- **Yêu cầu liên quan:** FR-02.1, FR-02.2
- **Ưu tiên / Type:** P3 / Positive
- **Điều kiện:** Đã đăng nhập ở tab 1
- **Các bước:**
  1. Mở tab 2, truy cập `https://crm.anhtester.com/admin`
- **Kết quả mong đợi:** Tab 2 vào thẳng Dashboard (phiên dùng chung trong cùng trình duyệt).

---

### 3.3 FR-03 – Xử lý đăng nhập thất bại

---

**TC_LOGIN_020 — Sai mật khẩu**
- **Yêu cầu liên quan:** FR-03.1
- **Ưu tiên / Type:** P1 / Negative
- **Dữ liệu:** Email `admin@example.com`, Password `wrongpass`
- **Các bước:**
  1. Nhập email đúng, password sai
  2. Bấm "Login"
- **Kết quả mong đợi:**
  - Ở lại trang Login
  - Hiển thị alert nền đỏ nhạt: **"Invalid email or password"**
  - Không chuyển tới Dashboard

---

**TC_LOGIN_021 — Email không tồn tại trong hệ thống**
- **Yêu cầu liên quan:** FR-03.1, FR-03.7
- **Ưu tiên / Type:** P1 / Negative-Security
- **Dữ liệu:** Email `nouser@example.com`, Password `123456`
- **Các bước:**
  1. Nhập email không tồn tại + password bất kỳ
  2. Bấm "Login"
- **Kết quả mong đợi:** Hiển thị **"Invalid email or password"** — cùng thông báo với case sai mật khẩu (không tiết lộ email có tồn tại hay không).

---

**TC_LOGIN_022 — Bỏ trống ô Email**
- **Yêu cầu liên quan:** FR-03.2
- **Ưu tiên / Type:** P1 / Negative
- **Dữ liệu:** Email `(trống)`, Password `123456`
- **Các bước:**
  1. Để trống Email, nhập Password
  2. Bấm "Login"
- **Kết quả mong đợi:** Hiển thị **"The Email Address field is required."**, không đăng nhập.

---

**TC_LOGIN_023 — Bỏ trống ô Password**
- **Yêu cầu liên quan:** FR-03.3
- **Ưu tiên / Type:** P1 / Negative
- **Dữ liệu:** Email `admin@example.com`, Password `(trống)`
- **Các bước:**
  1. Nhập Email, để trống Password
  2. Bấm "Login"
- **Kết quả mong đợi:** Hiển thị **"The Password field is required."**, không đăng nhập.

---

**TC_LOGIN_024 — Bỏ trống cả hai ô**
- **Yêu cầu liên quan:** FR-03.2, FR-03.3, FR-03.4
- **Ưu tiên / Type:** P1 / Negative
- **Các bước:**
  1. Để trống cả Email và Password
  2. Bấm "Login"
- **Kết quả mong đợi:** Hiển thị đồng thời 2 thông báo:
  - "The Password field is required."
  - "The Email Address field is required."

---

**TC_LOGIN_025 — Email sai định dạng**
- **Yêu cầu liên quan:** FR-03.5, A3
- **Ưu tiên / Type:** P2 / Negative
- **Dữ liệu:** Email `notanemail`, Password `123456`
- **Các bước:**
  1. Nhập `notanemail` vào Email, `123456` vào Password
  2. Bấm "Login"
- **Kết quả mong đợi:** Trình duyệt chặn submit và hiển thị gợi ý định dạng email (validation HTML5, `type=email`); form không được gửi đi.

---

**TC_LOGIN_026 — Giá trị đã nhập không được giữ lại sau khi có lỗi**
- **Yêu cầu liên quan:** FR-03.6
- **Ưu tiên / Type:** P2 / UI
- **Các bước:**
  1. Nhập email đúng + password sai
  2. Bấm "Login" (nhận lỗi "Invalid email or password")
- **Kết quả mong đợi:** Sau khi trang tải lại, ô Email và ô Password **trống** (giá trị không được điền lại).

---

**TC_LOGIN_027 — Thử đăng nhập sai nhiều lần liên tiếp (rate limit)**
- **Yêu cầu liên quan:** FR-07.3, A5, mục 8 SRS
- **Ưu tiên / Type:** P2 / Security
- **Các bước:**
  1. Nhập email đúng, password sai
  2. Bấm "Login" liên tục 10 lần
- **Kết quả mong đợi:** Sau N lần sai, hệ thống hạn chế (khoá tạm thời / CAPTCHA / delay). *Chưa xác nhận có triển khai — ghi nhận kết quả thực tế để hỏi dev.*

---

**TC_LOGIN_028 — Khoảng trắng ở giữa email**
- **Yêu cầu liên quan:** FR-03.1, FR-03.5
- **Ưu tiên / Type:** P3 / Negative
- **Dữ liệu:** Email `admin @example.com`, Password `123456`
- **Kết quả mong đợi:** Bị chặn do sai định dạng email hoặc trả về "Invalid email or password".

---

### 3.4 FR-04 – Remember me

---

**TC_LOGIN_030 — Remember me = true: giữ đăng nhập sau khi đóng/mở lại trình duyệt**
- **Yêu cầu liên quan:** FR-04.1
- **Ưu tiên / Type:** P2 / Positive
- **Các bước:**
  1. Đăng nhập hợp lệ có tích "Remember me"
  2. Đóng hoàn toàn trình duyệt
  3. Mở lại trình duyệt, truy cập `https://crm.anhtester.com/admin`
- **Kết quả mong đợi:** Vào thẳng Dashboard, không cần đăng nhập lại.

---

**TC_LOGIN_031 — Remember me = false: yêu cầu đăng nhập lại sau khi hết phiên**
- **Yêu cầu liên quan:** FR-04.2
- **Ưu tiên / Type:** P2 / Positive
- **Các bước:**
  1. Đăng nhập hợp lệ **không** tích "Remember me"
  2. Xoá cookie session / đóng trình duyệt (tuỳ cấu hình) rồi mở lại
  3. Truy cập `/admin`
- **Kết quả mong đợi:** Bị chuyển về trang Login, phải đăng nhập lại.

---

**TC_LOGIN_032 — Kiểm tra thuộc tính cookie ghi nhớ**
- **Yêu cầu liên quan:** FR-04.1, NFR-02
- **Ưu tiên / Type:** P3 / Security
- **Các bước:**
  1. Đăng nhập có tích "Remember me"
  2. Mở DevTools → Application → Cookies
- **Kết quả mong đợi:** Cookie phiên/ghi nhớ có `HttpOnly` và `Secure`; cookie ghi nhớ có thời hạn (Expires) trong tương lai.

---

### 3.5 FR-05 – Điều hướng Forgot Password

---

**TC_LOGIN_040 — Mở trang Forgot Password**
- **Yêu cầu liên quan:** FR-05.1, FR-05.2
- **Ưu tiên / Type:** P2 / Positive
- **Các bước:**
  1. Ở trang Login, click "Forgot Password?"
- **Kết quả mong đợi:** URL `/admin/authentication/forgot_password`; hiển thị ô "Email Address" và nút "Confirm".

---

**TC_LOGIN_041 — Submit Forgot Password với email hợp lệ**
- **Yêu cầu liên quan:** FR-05.3 (điểm vào)
- **Ưu tiên / Type:** P3 / Positive
- **Dữ liệu:** `admin@example.com`
- **Các bước:**
  1. Mở trang Forgot Password
  2. Nhập email hợp lệ, bấm "Confirm"
- **Kết quả mong đợi:** Hệ thống hiển thị thông báo đã gửi hướng dẫn đặt lại mật khẩu (chi tiết thuộc SRS module Quên mật khẩu).

---

**TC_LOGIN_042 — Submit Forgot Password bỏ trống email**
- **Yêu cầu liên quan:** FR-05.3
- **Ưu tiên / Type:** P3 / Negative
- **Các bước:**
  1. Mở trang Forgot Password
  2. Để trống email, bấm "Confirm"
- **Kết quả mong đợi:** Hiển thị lỗi bắt buộc nhập email, không gửi request.

---

### 3.6 FR-06 – Đăng xuất & bảo vệ route

---

**TC_LOGIN_050 — Đăng xuất huỷ phiên**
- **Yêu cầu liên quan:** FR-06.1
- **Ưu tiên / Type:** P1 / Positive
- **Điều kiện:** Đã đăng nhập
- **Các bước:**
  1. Mở menu tài khoản → "Logout" (hoặc truy cập `/admin/authentication/logout`)
- **Kết quả mong đợi:** Chuyển về trang Login, phiên bị huỷ.

---

**TC_LOGIN_051 — Nhấn Back sau khi đăng xuất**
- **Yêu cầu liên quan:** FR-06.2
- **Ưu tiên / Type:** P1 / Security
- **Các bước:**
  1. Đăng nhập → mở Dashboard
  2. Đăng xuất
  3. Nhấn nút Back của trình duyệt
- **Kết quả mong đợi:** Không xem được nội dung Dashboard đã cache; bị chuyển về trang Login (hoặc yêu cầu đăng nhập).

---

**TC_LOGIN_052 — Guest truy cập trực tiếp route /admin/***
- **Yêu cầu liên quan:** FR-06.3
- **Ưu tiên / Type:** P1 / Security
- **Điều kiện:** Chưa đăng nhập (đã xoá session)
- **Các bước:**
  1. Mở trực tiếp `https://crm.anhtester.com/admin/invoices`
- **Kết quả mong đợi:** Bị chuyển hướng về `https://crm.anhtester.com/admin/authentication`.

---

**TC_LOGIN_053 — Dùng lại URL có session cũ sau khi logout**
- **Yêu cầu liên quan:** FR-06.2
- **Ưu tiên / Type:** P2 / Security
- **Các bước:**
  1. Đăng nhập, copy URL `/admin`
  2. Đăng xuất
  3. Dán lại URL `/admin` vào thanh địa chỉ
- **Kết quả mong đợi:** Bị chuyển về trang Login.

---

### 3.7 FR-07 – Bảo mật form

---

**TC_LOGIN_060 — Submit form thiếu / sai CSRF token**
- **Yêu cầu liên quan:** FR-07.1, A4
- **Ưu tiên / Type:** P1 / Security
- **Các bước:**
  1. Mở DevTools, chặn/sửa request POST tới `/admin/authentication`: xoá hoặc đổi giá trị `csrf_token_name`
  2. Gửi request
- **Kết quả mong đợi:** Server từ chối (trang lỗi / reload / thông báo phiên hết hạn), không đăng nhập.

---

**TC_LOGIN_061 — Mật khẩu không lộ trên URL**
- **Yêu cầu liên quan:** FR-07.2
- **Ưu tiên / Type:** P1 / Security
- **Các bước:**
  1. Đăng nhập hợp lệ, quan sát thanh địa chỉ và tab Network
- **Kết quả mong đợi:** Request là **POST** tới `/admin/authentication`; email/password nằm trong body, **không** xuất hiện trên URL/query string. Toàn bộ qua HTTPS.

---

**TC_LOGIN_062 — SQL Injection ở ô Email/Password**
- **Yêu cầu liên quan:** FR-07, mục 7 SRS
- **Ưu tiên / Type:** P1 / Security
- **Dữ liệu:** Email `' OR '1'='1`, Password `' OR '1'='1`
- **Các bước:**
  1. Nhập chuỗi injection vào cả 2 ô
  2. Bấm "Login"
- **Kết quả mong đợi:** Không đăng nhập được; hiển thị "Invalid email or password" hoặc lỗi định dạng; không có lỗi SQL lộ ra.

---

**TC_LOGIN_063 — XSS ở ô Email**
- **Yêu cầu liên quan:** FR-07, mục 7 SRS
- **Ưu tiên / Type:** P1 / Security
- **Dữ liệu:** Email `<script>alert(1)</script>`, Password bất kỳ
- **Các bước:**
  1. Nhập payload vào ô Email, bấm "Login"
- **Kết quả mong đợi:** Script **không** được thực thi; giá trị được escape khi hiển thị lại (nếu có); không bật hộp thoại alert.

---

**TC_LOGIN_064 — Truy cập trang Login qua HTTP**
- **Yêu cầu liên quan:** FR-07.2, NFR-02
- **Ưu tiên / Type:** P2 / Security
- **Các bước:**
  1. Mở `http://crm.anhtester.com/admin/authentication`
- **Kết quả mong đợi:** Tự động chuyển sang `https://` (HSTS / redirect).

---

### 3.8 NFR – Phi chức năng

---

**TC_LOGIN_070 — Thời gian tải trang Login**
- **Yêu cầu liên quan:** NFR-01
- **Ưu tiên / Type:** P3 / Perf
- **Các bước:**
  1. Mở DevTools → Network, tải lại trang Login
- **Kết quả mong đợi:** Trang tải xong (DOMContentLoaded) < 3s ở mạng bình thường.

---

**TC_LOGIN_071 — Thời gian phản hồi sau khi submit**
- **Yêu cầu liên quan:** NFR-01
- **Ưu tiên / Type:** P3 / Perf
- **Các bước:**
  1. Đăng nhập hợp lệ, đo thời gian từ lúc bấm "Login" đến khi Dashboard hiển thị
- **Kết quả mong đợi:** < 2s.

---

**TC_LOGIN_072 — Hiển thị responsive trên mobile**
- **Yêu cầu liên quan:** NFR-04
- **Ưu tiên / Type:** P2 / Compat
- **Các bước:**
  1. Mở DevTools → chế độ thiết bị (375×812)
  2. Mở trang Login
- **Kết quả mong đợi:** Form hiển thị gọn trong màn hình, không tràn ngang, các ô/nút bấm được.

---

**TC_LOGIN_073 — Tương thích đa trình duyệt**
- **Yêu cầu liên quan:** NFR-04
- **Ưu tiên / Type:** P2 / Compat
- **Các bước:**
  1. Lặp lại TC_LOGIN_010 và TC_LOGIN_020 trên Chrome, Firefox, Edge, Safari
- **Kết quả mong đợi:** Hành vi và thông báo giống nhau trên tất cả trình duyệt.

---

**TC_LOGIN_074 — Định danh phần tử form ổn định (phục vụ automation)**
- **Yêu cầu liên quan:** NFR-06
- **Ưu tiên / Type:** P3 / UI
- **Các bước:**
  1. Kiểm tra DOM của form Login
- **Kết quả mong đợi:** Ô email có `id="email" name="email"`, ô password có `id="password" name="password"`, checkbox có `id="remember" name="remember"`.

---

## 4. Ma trận truy vết (Requirement ↔ Test Case)

| Yêu cầu | Test case |
|---|---|
| FR-01.1 | TC_LOGIN_001, TC_LOGIN_005, TC_LOGIN_006 |
| FR-01.2 | TC_LOGIN_002 |
| FR-01.3 | TC_LOGIN_003 |
| FR-01.4 | TC_LOGIN_004 |
| FR-01.5 | TC_LOGIN_007 |
| FR-02.1 | TC_LOGIN_010, TC_LOGIN_011, TC_LOGIN_015 |
| FR-02.2 | TC_LOGIN_012, TC_LOGIN_015 |
| FR-02.3 | TC_LOGIN_013, TC_LOGIN_014 |
| FR-03.1 | TC_LOGIN_020, TC_LOGIN_021, TC_LOGIN_028 |
| FR-03.2 | TC_LOGIN_022, TC_LOGIN_024 |
| FR-03.3 | TC_LOGIN_023, TC_LOGIN_024 |
| FR-03.4 | TC_LOGIN_024 |
| FR-03.5 | TC_LOGIN_025, TC_LOGIN_028 |
| FR-03.6 | TC_LOGIN_026 |
| FR-03.7 | TC_LOGIN_021 |
| FR-04.1 | TC_LOGIN_011, TC_LOGIN_030, TC_LOGIN_032 |
| FR-04.2 | TC_LOGIN_031 |
| FR-05.1 | TC_LOGIN_005, TC_LOGIN_040 |
| FR-05.2 | TC_LOGIN_040 |
| FR-05.3 | TC_LOGIN_041, TC_LOGIN_042 |
| FR-06.1 | TC_LOGIN_050 |
| FR-06.2 | TC_LOGIN_051, TC_LOGIN_053 |
| FR-06.3 | TC_LOGIN_052 |
| FR-07.1 | TC_LOGIN_060 |
| FR-07.2 | TC_LOGIN_061, TC_LOGIN_064 |
| FR-07.3 | TC_LOGIN_027 |
| NFR-01 | TC_LOGIN_070, TC_LOGIN_071 |
| NFR-02 | TC_LOGIN_032, TC_LOGIN_064 |
| NFR-04 | TC_LOGIN_072, TC_LOGIN_073 |
| NFR-06 | TC_LOGIN_074 |

---

## 5. Bảng tổng hợp (dùng import test management tool)

| ID | Tiêu đề | Ưu tiên | Type | Yêu cầu | Kết quả mong đợi (tóm tắt) |
|---|---|---|---|---|---|
| TC_LOGIN_001 | Hiển thị đầy đủ thành phần form Login | P1 | UI | FR-01.1 | Đủ logo, 2 ô nhập, checkbox, nút Login, link Forgot |
| TC_LOGIN_002 | Autofocus ô Email | P3 | UI | FR-01.2 | Gõ ngay vào được ô Email |
| TC_LOGIN_003 | Ô Password che ký tự | P2 | Security | FR-01.3 | Hiện dấu • thay vì chữ |
| TC_LOGIN_004 | Remember me mặc định không tích | P3 | UI | FR-01.4 | Checkbox bỏ tích |
| TC_LOGIN_005 | Link Forgot Password điều hướng đúng | P2 | Positive | FR-01.1/05.1 | Tới trang forgot_password |
| TC_LOGIN_006 | Logo về trang chủ | P3 | UI | FR-01.1 | Tới crm.anhtester.com/ |
| TC_LOGIN_007 | Đã đăng nhập mở lại Login | P2 | Positive | FR-01.5 | Redirect Dashboard |
| TC_LOGIN_010 | Đăng nhập hợp lệ (no remember) | P1 | Positive | FR-02.1 | Vào Dashboard |
| TC_LOGIN_011 | Đăng nhập hợp lệ (remember) | P1 | Positive | FR-02.1/04.1 | Vào Dashboard + cookie ghi nhớ |
| TC_LOGIN_012 | Truy cập /admin/* sau đăng nhập | P2 | Positive | FR-02.2 | Trang mở bình thường |
| TC_LOGIN_013 | Email viết hoa | P2 | Positive | FR-02.3 | Đăng nhập thành công |
| TC_LOGIN_014 | Email có khoảng trắng đầu/cuối | P2 | Negative-boundary | FR-02.3 | Trim và đăng nhập thành công |
| TC_LOGIN_015 | Mở tab mới cùng trình duyệt | P3 | Positive | FR-02.1/02.2 | Vào thẳng Dashboard |
| TC_LOGIN_020 | Sai mật khẩu | P1 | Negative | FR-03.1 | "Invalid email or password" |
| TC_LOGIN_021 | Email không tồn tại | P1 | Negative-Security | FR-03.1/03.7 | "Invalid email or password" (giống case sai pass) |
| TC_LOGIN_022 | Bỏ trống Email | P1 | Negative | FR-03.2 | "The Email Address field is required." |
| TC_LOGIN_023 | Bỏ trống Password | P1 | Negative | FR-03.3 | "The Password field is required." |
| TC_LOGIN_024 | Bỏ trống cả hai | P1 | Negative | FR-03.4 | Hiện đồng thời 2 thông báo required |
| TC_LOGIN_025 | Email sai định dạng | P2 | Negative | FR-03.5 | Trình duyệt chặn submit |
| TC_LOGIN_026 | Giá trị không giữ lại sau lỗi | P2 | UI | FR-03.6 | Ô Email/Password trống sau reload |
| TC_LOGIN_027 | Sai nhiều lần liên tiếp | P2 | Security | FR-07.3 | Hệ thống hạn chế sau N lần (cần xác nhận) |
| TC_LOGIN_028 | Khoảng trắng giữa email | P3 | Negative | FR-03.1/03.5 | Bị chặn hoặc "Invalid email or password" |
| TC_LOGIN_030 | Remember me: giữ đăng nhập sau restart trình duyệt | P2 | Positive | FR-04.1 | Vào thẳng Dashboard |
| TC_LOGIN_031 | Không Remember me: yêu cầu đăng nhập lại | P2 | Positive | FR-04.2 | Redirect Login |
| TC_LOGIN_032 | Thuộc tính cookie | P3 | Security | FR-04.1/NFR-02 | HttpOnly + Secure + Expires |
| TC_LOGIN_040 | Mở trang Forgot Password | P2 | Positive | FR-05.1/05.2 | Có ô Email + nút Confirm |
| TC_LOGIN_041 | Forgot Password email hợp lệ | P3 | Positive | FR-05.3 | Thông báo đã gửi hướng dẫn |
| TC_LOGIN_042 | Forgot Password bỏ trống email | P3 | Negative | FR-05.3 | Lỗi bắt buộc nhập email |
| TC_LOGIN_050 | Đăng xuất huỷ phiên | P1 | Positive | FR-06.1 | Về trang Login |
| TC_LOGIN_051 | Back sau logout | P1 | Security | FR-06.2 | Không xem được nội dung cache |
| TC_LOGIN_052 | Guest truy cập /admin/* | P1 | Security | FR-06.3 | Redirect về Login |
| TC_LOGIN_053 | Dán lại URL /admin sau logout | P2 | Security | FR-06.2 | Redirect về Login |
| TC_LOGIN_060 | Thiếu/sai CSRF token | P1 | Security | FR-07.1 | Server từ chối |
| TC_LOGIN_061 | Mật khẩu không lộ trên URL | P1 | Security | FR-07.2 | POST body, HTTPS |
| TC_LOGIN_062 | SQL Injection | P1 | Security | FR-07 | Không đăng nhập, không lỗi SQL |
| TC_LOGIN_063 | XSS ô Email | P1 | Security | FR-07 | Script không chạy |
| TC_LOGIN_064 | Truy cập qua HTTP | P2 | Security | FR-07.2/NFR-02 | Redirect sang HTTPS |
| TC_LOGIN_070 | Thời gian tải trang | P3 | Perf | NFR-01 | < 3s |
| TC_LOGIN_071 | Thời gian phản hồi submit | P3 | Perf | NFR-01 | < 2s |
| TC_LOGIN_072 | Responsive mobile | P2 | Compat | NFR-04 | Không tràn ngang |
| TC_LOGIN_073 | Đa trình duyệt | P2 | Compat | NFR-04 | Hành vi nhất quán |
| TC_LOGIN_074 | Định danh phần tử form | P3 | UI | NFR-06 | id/name đúng |

---

## 6. Ghi chú thực thi

- Các case đánh dấu *"cần xác nhận với dev"* (TC_LOGIN_013, _014, _027) có thể fail trên hệ thống demo — ghi nhận kết quả thực tế vào cột Actual Result, không tính là bug cho tới khi làm rõ với dev (xem mục 8 của SRS).
- Sau mỗi lần chạy nhóm test negative, nên xoá thông báo lỗi bằng cách tải lại trang sạch trước case tiếp theo.
- Bộ smoke tối thiểu trước mỗi lần release: TC_LOGIN_001, _010, _020, _022, _023, _050, _052.
