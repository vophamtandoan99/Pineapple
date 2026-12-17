# Hướng dẫn kết nối Rocket.Chat và Lark Base

Tài liệu này hướng dẫn từng bước để dùng 2 nút ở trang **Report**:

- **Gửi Rocket.Chat**: gửi phần Chat của report vào một phòng/DM Rocket.Chat.
- **Cập nhật Lark**: thêm/cập nhật các dòng trong bảng Lark Base bằng chính tài khoản của bạn.

Mọi cấu hình nhập ở **Cài đặt** (icon bánh răng trên topbar) và lưu trong `backend/config.json`.
File này chứa token/secret nên **không commit** (đã nằm trong `.gitignore` và `.dockerignore`).

---

## 1. Rocket.Chat

### Bước 1. Tạo Personal Access Token

1. Đăng nhập Rocket.Chat trên web.
2. Bấm avatar → **Profile** → **Personal Access Tokens**.
3. Nhập tên token (ví dụ `pineapple`) → **Add**.
4. Copy ngay **Token** và **User Id** hiển thị trong hộp thoại (token chỉ hiện một lần).
   - Nếu chưa bật được mục này: nhờ admin cấp quyền `create-personal-access-tokens`.

### Bước 2. Lấy Room ID

- Mở phòng/DM muốn nhận report, copy phần cuối của URL:
  - DM: `https://<server>/direct/<ROOM_ID>`
  - Channel: `https://<server>/channel/<tên>` (dùng được `roomId` từ API, hoặc dùng DM của chính bạn cho đơn giản)
- Ví dụ `https://rc.example.com/direct/abc123...` → Room ID là `abc123...`.

### Bước 3. Nhập vào Pineapple

Cài đặt → mục **Rocket.Chat**:

| Ô | Giá trị |
| --- | --- |
| Server | `https://rc.example.com` (không có dấu `/` cuối) |
| User ID | User Id ở bước 1 |
| Token | Personal Access Token ở bước 1 |
| Room ID | Room ID ở bước 2 |

Bấm **Lưu**. Token đã lưu sẽ không hiển thị lại; để trống ô token nghĩa là giữ token cũ.

### Bước 4. Dùng

1. Ở trang Report chọn item (Cũ = công việc, Mới = công việc ngày tiếp theo).
2. Bấm **Gửi Rocket.Chat**.
   - Chưa chọn item nào: nút bị disabled.
   - Chỉ có "Công việc" hoặc chỉ có "Công việc ngày tiếp theo": hiện hộp xác nhận cảnh báo.
   - Nút chỉ gửi phần **Chat** (kể cả khi bạn đang ở tab Lark/Full và kể cả bản đã sửa tay), không gửi bảng Lark.

---

## 2. Lark Base

Cách làm: tạo một **custom app** trên Lark Open Platform, đăng nhập OAuth một lần để app thao tác bằng
quyền của chính bạn (`user_access_token`). Không cần thêm bot, không cần chia sẻ Base cho app.

### Bước 1. Tạo custom app

1. Mở https://open.larksuite.com/app (đăng nhập bằng tài khoản Lark của bạn).
2. **Create Custom App** → đặt tên (ví dụ `Pineapple Report`) → Create.
3. Vào **Credentials & Basic Info**, copy **App ID** (`cli_...`) và **App Secret**.

### Bước 2. Thêm Redirect URL

Menu **Security Settings** → **Redirect URLs** → Add:

- Chạy local (`./dev.sh`): `http://localhost:8765/api/lark/callback`
- Chạy bằng Docker (cổng 7878): `http://localhost:7878/api/lark/callback`
  (và đặt `lark_redirect_uri` tương ứng trong `config.json`, xem mục *Docker* bên dưới)

URL phải **trùng từng ký tự** với URL backend dùng khi đăng nhập.

### Bước 3. Thêm scope loại User token

Menu **Permissions & Scopes** → **Add permission scopes to app** → tab **User token scopes**, bật 3 scope:

- `bitable:app`
- `wiki:wiki:readonly` (cần nếu link Base dạng `/wiki/...`)
- `offline_access` (để lấy refresh token, đăng nhập một lần dùng lâu dài)

Bấm **Add Scopes**.

### Bước 4. Publish và nhờ admin duyệt

Cả 3 scope có cột **Approval required = Yes** nên cần admin workspace duyệt.

1. Menu **Version Management & Release** → **Create Version** (ví dụ `1.0.0`) → Save.
2. **Submit for release**.
3. Nhờ admin vào **Lark Admin Console → Workplace → App Review** duyệt app
   (Lark cũng gửi thông báo cho admin kèm nút mở trang duyệt).
4. Khi **Permissions & Scopes** hiện 3 scope ở trạng thái **Enabled** là xong.

Nếu đăng nhập báo lỗi `20027 Permissions required` nghĩa là scope chưa được publish/duyệt, quay lại bước này.

### Bước 5. Nhập vào Pineapple

Cài đặt → mục **Lark Base**:

| Ô | Giá trị |
| --- | --- |
| App ID | `cli_...` ở bước 1 |
| App Secret | App Secret ở bước 1 |
| Link bảng | URL của bảng Base, phải có `?table=tbl...`, ví dụ `https://<tenant>.larksuite.com/wiki/<node>?table=tblXXXX&view=vewXXXX` |

Bấm **Lưu**, rồi bấm **Đăng nhập Lark**:

1. Tab Lark mở ra → bấm **Authorize/Allow**.
2. Thấy "Đã kết nối Lark" → đóng tab. Trong Cài đặt nút đổi thành "Đăng nhập lại Lark" kèm chữ "Đã kết nối".

`refresh_token` được lưu trong `config.json`, backend tự làm mới `access_token` (hết hạn mỗi 2 giờ).
Nếu không dùng quá khoảng 30 ngày thì cần đăng nhập Lark lại.

### Bước 6. Yêu cầu về cấu trúc bảng

Backend đọc cấu trúc bảng mỗi lần cập nhật và khớp cột theo **tên** (đúng như bảng ở tab Lark):

`Task` (URL), `Status` (Single select), `Start date`, `End date` (Date), `OT` (Checkbox), `Note` (Text),
`Type` (Single select), `Task ID`, `Task Name` (Text), `Task Link` (URL).

- Giá trị select (`Status`, `Type`) phải là option **đã có** trong Base. Nếu thiếu (ví dụ state lạ từ TFS)
  thì chỉ cảnh báo và bỏ qua cột đó, không tự tạo option mới.
- Cột `OT` và `Note` của dòng đã có không bị ghi đè.

### Bước 7. Dùng

1. Chọn item ở trang Report, kiểm tra/sửa bảng ở tab **Lark** nếu cần.
2. Bấm **Cập nhật Lark** → hộp xác nhận hiện `Thêm X dòng, cập nhật Y dòng, giữ nguyên Z dòng`
   (kèm cảnh báo nếu có). Bấm **Cập nhật** để ghi thật, **Hủy** để không ghi gì.
3. Quy tắc khớp dòng: cùng `Task ID` + `Start date` thì cập nhật; chưa có thì thêm dòng mới;
   nếu task đã có dòng đang mở (chưa có `End date`) với `Start date` khác thì cập nhật dòng đó.
4. Bấm lần nữa khi không có gì đổi sẽ báo "Lark đã khớp, không có gì để cập nhật".

---

## 3. Chạy bằng Docker

`docker-compose.yml` bind mount `backend/config.json` vào container nên cấu hình và token giữ nguyên
sau khi rebuild. Cần có file này trước khi `docker compose up` (có thể là `{}`).

Với Lark OAuth khi chạy ở cổng 7878, thêm vào `backend/config.json`:

```json
{ "lark_redirect_uri": "http://localhost:7878/api/lark/callback" }
```

và thêm đúng URL đó vào **Redirect URLs** của app Lark (bước 2 ở trên).

---

## 4. Xử lý sự cố

| Triệu chứng | Nguyên nhân / cách xử lý |
| --- | --- |
| `Chưa cấu hình Rocket.Chat (Cài đặt)` | Thiếu một trong Server / User ID / Token / Room ID. |
| `Rocket.Chat trả 401` | Token hoặc User ID sai/đã bị thu hồi. Tạo token mới. |
| `Rocket.Chat trả 4xx` khác | Room ID sai hoặc tài khoản không có quyền gửi vào phòng đó. |
| Lark `20027 Permissions required` | 3 scope user token chưa publish/duyệt (bước 4). |
| Lark báo redirect_uri không hợp lệ | URL ở Security Settings không trùng với URL backend dùng. |
| `Chưa đăng nhập Lark` | Chưa bấm Đăng nhập Lark, hoặc refresh token hết hạn (> 30 ngày): đăng nhập lại. |
| `Lark Base URL thiếu ?table=...` | Link bảng thiếu tham số `table`. Mở bảng cần ghi rồi copy lại URL. |
| `Address already in use` khi chạy `./dev.sh` | Backend cũ còn giữ cổng 8765: `pkill -f server.py` rồi chạy lại. |

## 5. Bảo mật

- App ID/Secret, token Rocket.Chat, `refresh_token` Lark đều nằm trong `backend/config.json`.
  Không commit, không gửi qua chat. Nếu lỡ lộ, thu hồi và tạo lại (Rocket.Chat: xóa token;
  Lark: **Reset** App Secret ở Credentials & Basic Info).
- API không trả secret/token về trình duyệt, chỉ trả cờ "đã lưu".
