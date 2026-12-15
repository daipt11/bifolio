# Bifolio

Web-app quản lý danh mục đầu tư cá nhân, chạy ngay trên máy của bạn. Dữ liệu nằm trên máy bạn, không gửi đi đâu.

Repo này chỉ chứa bộ cài. Các bản phát hành nằm ở mục [Releases](https://github.com/daipt11/bifolio/releases).

## Cài đặt

**macOS, Linux** (mở Terminal):

```sh
curl -fsSL https://github.com/daipt11/bifolio/releases/latest/download/install.sh | sh
```

**Windows** (mở PowerShell):

```powershell
irm https://github.com/daipt11/bifolio/releases/latest/download/install.ps1 | iex
```

Lệnh cài tải đúng bản cho máy, kiểm tra mã SHA-256, rồi để Bifolio chạy nền và tự bật mỗi khi bạn đăng nhập máy.

## Dùng như một app

1. Mở http://localhost:4310 trong Google Chrome hoặc Microsoft Edge.
2. Lần đầu mở: tạo tài khoản (tên đăng nhập và mật khẩu, chỉ dùng trên máy này).
3. Cài thành app:
   - Chrome: menu ⋮ → **Truyền, lưu và chia sẻ** → **Cài đặt trang dưới dạng ứng dụng**.
   - Edge: menu … → **Ứng dụng** → **Cài đặt trang web này dưới dạng ứng dụng**.

Bifolio sẽ có biểu tượng riêng, mở trong cửa sổ riêng từ Launchpad, Start Menu hay menu ứng dụng.

## Sau khi cài

- **Giá coin**: vào Cài đặt → Giá, dán key miễn phí của CoinMarketCap (tạo ở coinmarketcap.com/api). Không có key thì app dùng API công khai, rất nhanh hết hạn mức.
- **Telegram, AI**: cấu hình trong Cài đặt. Mỗi người dùng bot Telegram của riêng mình.

## Đồng bộ giữa hai máy

Muốn dùng trên một máy chính (ví dụ Mac) mà bot Telegram và điện thoại vẫn chạy khi máy đó tắt: cài Bifolio trên một máy luôn bật, mở Cài đặt → Đồng bộ ở đó và chọn "Máy này là máy chủ"; trên máy chính chọn "Nối tới máy chủ", nhập địa chỉ và mã. Máy chính giữ bản đầy đủ, dùng được cả khi máy chủ tắt; bot và nhắc việc chạy trên máy chủ. Máy chủ phải mở được từ máy chính bằng `https://` (ví dụ qua `tailscale serve`); hai máy phải cùng phiên bản.

## Cập nhật

Chạy lại đúng lệnh cài. Dữ liệu được giữ nguyên.

## Gỡ cài đặt

macOS, Linux:

```sh
curl -fsSL https://github.com/daipt11/bifolio/releases/latest/download/install.sh | sh -s -- --uninstall
```

Windows:

```powershell
$env:BIFOLIO_UNINSTALL=1; irm https://github.com/daipt11/bifolio/releases/latest/download/install.ps1 | iex
```

Lệnh gỡ giữ lại dữ liệu. Muốn xoá hẳn thì xoá thêm thư mục dữ liệu bên dưới. App trong Chrome/Edge gỡ bằng menu của chính app.

## Dữ liệu nằm ở đâu

| Hệ điều hành | Thư mục |
|---|---|
| macOS, Linux | `~/.bifolio/data` |
| Windows | `%LOCALAPPDATA%\Bifolio\data` |

Sao lưu: chép cả thư mục này khi Bifolio đã tắt.

## Gặp sự cố

- **Cổng 4310 đã bị dùng** (macOS, Linux): cài lại với cổng khác, ví dụ `curl -fsSL .../install.sh | BIFOLIO_PORT=4311 sh`, rồi mở http://localhost:4311.
- **Windows Defender hoặc phần mềm diệt virus chặn `bifolio.exe`**: file chưa được ký số. Mã SHA-256 của từng file có trong `SHA256SUMS` ở trang Releases.
- **Nhật ký**: macOS `~/.bifolio/bifolio.log`; Linux `journalctl --user -u bifolio`.
- **Quên mật khẩu** (macOS, Linux): `~/.bifolio/bin/bifolio set-password`.
