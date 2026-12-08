# Hướng dẫn sử dụng Infinall2Api (`infinall-bridge`)

Bridge chuyển đổi API **Infinall Chat** (`app.infinall.ai`) sang chuẩn **OpenAI-compatible** (`http://127.0.0.1:18612/v1`), kèm giao diện web quản lý tài khoản, proxy và cấu hình.

---

## 1. Khởi chạy

### Cách 1: Chạy file `.exe` (Windows 11)
1. Bấm đúp vào `infinall-bridge.exe`.
2. Trình duyệt sẽ tự mở giao diện quản lý tại `http://127.0.0.1:18612`.

### Cách 2: Chạy từ mã nguồn Python
```powershell
pip install -r requirements.txt
python app.py
```

---

## 2. Lấy `refresh_token` từ Infinall

1. Truy cập `https://app.infinall.ai` và đăng nhập bằng email + OTP.
2. Nhấn `F12` để mở DevTools → chọn tab **Application** (Chrome/Edge) hoặc **Storage** (Firefox).
3. Ở cột trái, mở **Cookies** → chọn `https://app.infinall.ai`.
4. Tìm cookie tên **`refresh_token`** và copy giá trị ở cột **Value**.

> **Lưu ý:** Không test refresh thủ công ngoài bridge và không chạy 2 bản bridge cùng dùng một `refresh_token`, vì token xoay vòng sau mỗi lần làm mới.

---

## 3. Thêm tài khoản vào Account Pool

Mở panel ở `http://127.0.0.1:18612` là dùng được ngay, không cần nhập `bridge_key`: lần chạy đầu app tự tạo `bridge_key` ngẫu nhiên và lưu trong `config.json`, đồng thời tự cấp phiên đăng nhập cho panel khi mở trang. `bridge_key` vẫn là key dùng cho client OpenAI, vì mọi API quản lý `/api/*` đều yêu cầu `Authorization: Bearer <bridge_key>` khi gọi từ ngoài panel.

### Cách A — Đăng nhập bằng email + OTP (mới)
1. Mở `http://127.0.0.1:18612`.
2. Bấm nút **+ Add**, chọn tab **Email + OTP**.
3. Nhập email, bấm **Send code**.
4. Mở hộp thư đó, lấy mã 6 số (hết hạn sau 10 phút), nhập vào ô mã rồi bấm **Verify & add account**.
5. Tài khoản sẽ hiện trong bảng. Nếu email đã có trong pool, token của nó sẽ được thay mới thay vì thêm trùng.
> Lưu ý: gửi mã giới hạn 10 lần/phút/IP; nhập sai 10 lần sẽ bị khóa 30 phút. Nếu bấm gửi lại thì dùng mã mới nhất.

### Cách B — Dán refresh_token
1. Mở `http://127.0.0.1:18612`.
2. Bấm nút **+ Add**, chọn tab **Paste token**.
3. Dán một hoặc nhiều `refresh_token` (mỗi dòng 1 token) vào ô nhập liệu.
4. Bấm **Import**.
5. Có thể bấm nút **↻** ở từng dòng (hoặc **Refresh all**) để kiểm tra và làm mới trạng thái tài khoản.

---

## 4. Proxies & Settings

- **Proxies** (`/proxies.html`): Kiểm tra IP egress hiện tại và thêm/xóa proxy HTTP (`http://host:port` hoặc `http://user:pass@host:port`).
- **Settings** (`/settings.html`): Đổi `bridge_key` (API key dùng cho client OpenAI). Trang chỉ hiện key dạng che (vd `abcd...wxyz`), để trống ô nhập để giữ key hiện tại — không nhập gì thì key không bị xóa.

---

## 5. Kết nối với Client / Router OpenAI-compatible

- **Base URL:** `http://127.0.0.1:18612/v1`
- **API Key:** giá trị `bridge_key` trong `config.json` (trang **Settings** chỉ hiện dạng che, không hiện đủ key)
- **Endpoints:**
  - `GET /v1/models`
  - `POST /v1/chat/completions` (hỗ trợ cả streaming, non-streaming và `tools`)
  - `GET /healthz` / `GET /readyz`
