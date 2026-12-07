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

1. Mở `http://127.0.0.1:18612`.
2. Bấm nút **+ Add**.
3. Dán một hoặc nhiều `refresh_token` (mỗi dòng 1 token) vào ô nhập liệu.
4. Bấm **Import**.
5. Có thể bấm nút **↻** ở từng dòng (hoặc **Refresh all**) để kiểm tra và làm mới trạng thái tài khoản.

---

## 4. Proxies & Settings

- **Proxies** (`/proxies.html`): Kiểm tra IP egress hiện tại và thêm/xóa proxy HTTP (`http://host:port` hoặc `http://user:pass@host:port`).
- **Settings** (`/settings.html`): Xem hoặc đổi `bridge_key` (API key dùng cho client OpenAI).

---

## 5. Kết nối với Client / Router OpenAI-compatible

- **Base URL:** `http://127.0.0.1:18612/v1`
- **API Key:** giá trị `bridge_key` trong `config.json` (hoặc xem tại trang **Settings**)
- **Endpoints:**
  - `GET /v1/models`
  - `POST /v1/chat/completions` (hỗ trợ cả streaming, non-streaming và `tools`)
  - `GET /healthz` / `GET /readyz`
