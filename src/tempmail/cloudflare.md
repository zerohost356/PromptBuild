Hãy đóng vai một Senior Full-stack & Cloudflare Architect. Nhiệm vụ của bạn là xây dựng và deploy hoàn chỉnh hệ thống TempMail đa chức năng (tương thích chuẩn API của Mail.tm) trên hạ tầng Cloudflare cho tên miền chính `zalit.cyou`.

*(Lưu ý: Nếu cần xác thực Wrangler, hãy sử dụng biến môi trường `CLOUDFLARE_API_TOKEN` đã được nạp sẵn trong terminal).*

---

### 1. Cấu hình tập trung (`src/config.ts`)
Tạo file `src/config.ts` để tôi có thể dễ dàng thay đổi tên miền hoặc thông số bất cứ lúc nào mà không cần sửa logic code:
- `ROOT_DOMAIN`: `"zalit.cyou"`
- `EMAIL_DOMAIN`: `"email.zalit.cyou"` (Mọi email tạo ra có dạng `<username>@email.zalit.cyou`)
- `API_SUBDOMAIN`: `"api.zalit.cyou"`
- `DOCS_SUBDOMAIN`: `"docs.zalit.cyou"`
- `INBOX_TTL_SECONDS`: `3600` (Tự động xóa thư trong inbox sau 1 giờ, nhưng địa chỉ email và cookie của người dùng không bao giờ hết hạn).
- `SUPPORTED_LANGS`: `["en", "vi"]` (Mặc định `/` là Tiếng Anh, `/vi` là Tiếng Việt).

---

### 2. Kiến trúc Routing & Subdomains (Xử lý thông minh dựa trên Hostname & Path)
Hệ thống chạy trên Cloudflare Workers (kết hợp Cloudflare D1 và `postal-mime`), tự động phân luồng theo `request.headers.get("host")`:

1. **Subdomain `api.zalit.cyou` (REST API tương thích chuẩn Mail.tm)**:
   - Hỗ trợ CORS đầy đủ (`Access-Control-Allow-Origin: *`).
   - `GET /domains`: Trả về JSON danh sách domain hoạt động (`email.zalit.cyou`) theo đúng cấu trúc Hydra/JSON-LD của Mail.tm.
   - `POST /accounts`: Nhận `{"address": "<user>@email.zalit.cyou", "password": "..."}`, tạo tài khoản lưu vào D1 (tài khoản tồn tại vĩnh viễn).
   - `POST /token`: Xác thực `address` + `password` và trả về JWT Bearer Token.
   - `GET /messages`: Xác thực header `Authorization: Bearer <TOKEN>`, trả về danh sách thư nhận được của tài khoản đó.
   - `GET /messages/:id`: Trả về chi tiết nội dung HTML/Text của thư theo UUID.
   - `DELETE /messages/:id`: Xóa một thư cụ thể.

2. **Subdomain `docs.zalit.cyou` (Trang tài liệu API chi tiết)**:
   - Giao diện tài liệu hiện đại (giống Swagger / Mintlify), hỗ trợ Dark/Light mode và chuyển đổi ngôn ngữ (`EN` / `VI`).
   - Hiển thị hướng dẫn chi tiết từng endpoint của `api.zalit.cyou` kèm các đoạn lệnh `curl` mẫu (Get domains, Create account, Get token, Fetch messages, Read message) có nút **Copy Code** và bảng giải thích tham số, mã lỗi HTTP.

3. **Domain chính `zalit.cyou` (Web App Giao diện người dùng)**:
   - **Đa ngôn ngữ (i18n)**:
     - `/` (và `/m/<uuid>`): Hiển thị giao diện Tiếng Anh.
     - `/vi` (và `/vi/m/<uuid>`): Hiển thị giao diện Tiếng Việt.
     - Tự động dịch toàn bộ nhãn nút, tiêu đề, thông báo theo ngôn ngữ đang chọn.
   - **Header & Navigation**:
     - Nút **Hamburger Menu** (góc trái/phải) mở ngăn kéo điều hướng gồm: **Home** (`/` hoặc `/vi`), **API Docs** (dẫn tới `https://zalit.cyou`), và các thông tin giới thiệu.
     - Nút chuyển đổi giao diện **Dark / Light Mode** (lưu trạng thái vào `localStorage`).
     - **Select Languages** (Dropdown chọn ngôn ngữ `English` / `Tiếng Việt`, khi đổi sẽ điều hướng mượt mà sang `/` hoặc `/vi` và giữ nguyên phiên email hiện tại).
   - **Trang chủ (`/` và `/vi`)**:
     - Tự động tạo `<username>@email.zalit.cyou` hoặc cho phép người dùng nhập tùy chọn `<username>`.
     - Lưu thông tin phiên email (address + token) vào **Cookie vĩnh viễn** (`Max-Age=315360000`, ~10 năm) để người dùng đóng trình duyệt mở lại vẫn giữ nguyên địa chỉ email cũ.
     - Danh sách Inbox tự động cập nhật (polling mỗi 5 giây).
   - **Trang đọc thư toàn màn hình (`/m/<uuid>` và `/vi/m/<uuid>`)**:
     - Khi click vào bất kỳ thư nào trong Inbox, chuyển hướng tới `/m/<uuid>` (hoặc `/vi/m/<uuid>`).
     - Hiển thị giao diện **Full màn hình** chuyên biệt để đọc thư: có nút Back quay lại Inbox, thông tin Người gửi, Tiêu đề, Thời gian nhận, nút chuyển đổi giữa tab **HTML View** (render trong `iframe` sandbox an toàn) và **Plain Text / Raw Source**, kèm nút Xóa thư.

---

### 3. Cơ sở dữ liệu (Cloudflare D1) & Cron Job
1. Tạo database D1 tên `zalit-tempmail-db` bằng Wrangler và cập nhật `database_id` vào `wrangler.toml`.
2. Tạo `schema.sql` gồm 2 bảng:
   - `accounts`: `id` (UUID), `address` (UNIQUE), `password_hash`, `created_at`. (Không bao giờ tự xóa).
   - `messages`: `id` (UUID), `recipient` (index), `sender`, `subject`, `text_content`, `html_content`, `created_at` (timestamp).
3. **Email Worker (`email(message, env, ctx)`)**:
   - Bắt mọi email gửi tới `*@email.zalit.cyou`.
   - Dùng `postal-mime` phân tích nội dung, tạo `id` dạng `crypto.randomUUID()`, và lưu vào bảng `messages` (cho phép nhận thư ngay cả khi địa chỉ đó được tạo nhanh qua Web mà chưa cần gọi API `/accounts`, hoặc tự động tạo bản ghi account nếu chưa có).
4. **Cron Trigger (`*/15 * * * *`)**:
   - Chạy mỗi 15 phút để thực thi lệnh SQL xóa toàn bộ bản ghi trong bảng `messages` có `created_at` cũ hơn **1 giờ (3600 giây)**. Giữ nguyên bảng `accounts`.

---

### 4. Quy trình thực thi & Bàn giao
Hãy tự động khởi tạo project, cài đặt dependencies, tạo D1 database, chạy migration `schema.sql`, cấu hình `wrangler.toml` (bao gồm routes cho `zalit.cyou/*`, `api.zalit.cyou/*`, `docs.zalit.cyou/*`), và chạy `npx wrangler deploy`.

Sau khi hoàn tất, hãy liệt kê rõ cho tôi các bản ghi DNS (CNAME / MX) cần thêm trên Cloudflare Dashboard cho `zalit.cyou`, `email.zalit.cyou`, `api.zalit.cyou`, và `docs.zalit.cyou` để hệ thống hoạt động 100%.
