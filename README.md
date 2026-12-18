# secure-bookstore

Đồ án môn **An toàn ứng dụng Web và Cơ sở dữ liệu** (PTIT TP.HCM): xây dựng trang web bán sách **đảm bảo an toàn bảo mật**.
Trọng tâm là bảo mật; bán sách chỉ là bối cảnh.

## Công nghệ

| Phần | Lựa chọn |
| --- | --- |
| Ngôn ngữ, framework | Python 3.12 trở lên (nhóm chạy 3.14), Django 6.1 |
| Giao diện | Template Django (HTML/CSS/JS), không SPA, không JS inline (CSP) |
| CSDL | MySQL 8.4 LTS chạy bằng Docker Compose, tài khoản MySQL riêng theo vai trò |
| Triển khai | Nginx (HTTPS) → Gunicorn → Django |

## Cấu trúc

```
backend/         Django: bookstore (settings), core, accounts, catalog, orders, payments, dashboard
frontend/        templates/ và static/ (xem frontend/README.md)
database/        bảng, trigger, thủ tục, Event, phân quyền, cấu hình MySQL (xem database/README.md)
deploy/          Nginx, Gunicorn (xem deploy/README.md)
compose.yaml     MySQL 8.4 trong Docker
```

## Chạy trên Linux

Các lệnh dưới chạy ở **thư mục gốc của source** (nơi có `compose.yaml`), trừ khi ghi khác.

### 1. Cài phần mềm cần có

- Python 3.12 trở lên, có `venv`.
- Docker Engine và plugin `docker compose`.
- Thư viện để cài `mysqlclient`:

  ```bash
  # Ubuntu / Debian
  sudo apt install python3-venv python3-dev default-libmysqlclient-dev build-essential pkg-config
  # Fedora
  sudo dnf install python3-devel mysql-devel gcc pkgconf-pkg-config
  # Arch
  sudo pacman -S --needed mariadb-libs pkgconf base-devel
  ```

- Điện thoại có ứng dụng TOTP (Google Authenticator, Microsoft Authenticator...) để quét mã khi tạo tài khoản quản trị. Đồng hồ máy tính phải đúng giờ (`timedatectl set-ntp true`).

### 2. Môi trường Python

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Tạo file bí mật `.env` và `database/.env.db`

Hai file này không có trong source. Lệnh dưới chép từ file mẫu rồi tự sinh mật khẩu và khóa ngẫu nhiên vào các ô còn trống:

```bash
cp .env.example .env
cp database/.env.db.example database/.env.db
chmod 600 .env database/.env.db
python3 - <<'PY'
import base64, re, secrets
from pathlib import Path

password = lambda: secrets.token_urlsafe(24) + "-Aa9"   # ≥ 12 ký tự, đủ hoa, thường, số, ký tự đặc biệt
aes_key = lambda: base64.b64encode(secrets.token_bytes(32)).decode()
fill = {
    ".env": {
        "DJANGO_SECRET_KEY": lambda: secrets.token_urlsafe(50),
        "DB_CUSTOMER_PASSWORD": password, "DB_STAFF_PASSWORD": password,
        "DB_SESSION_PASSWORD": password, "DB_AUTH_PASSWORD": password,
        "FIELD_ENCRYPTION_KEY": aes_key,
    },
    "database/.env.db": {
        "MYSQL_ROOT_PASSWORD": password, "DB_MIGRATE_PASSWORD": password,
        "DB_BACKUP_PASSWORD": password, "BACKUP_ENCRYPTION_KEY": aes_key,
    },
}
for name, keys in fill.items():
    path = Path(name)
    text = path.read_text(encoding="utf-8")
    for key, make in keys.items():
        text = re.sub(rf"^{key}=(change-me.*)?$", lambda m: f"{key}={make()}", text, flags=re.M)
    path.write_text(text, encoding="utf-8")
print("Đã điền .env và database/.env.db")
PY
```

Không gửi hai file này cho người khác. Mất `FIELD_ENCRYPTION_KEY` thì mất dữ liệu đã mã hóa (số điện thoại, địa chỉ, bí mật 2 bước); mất `BACKUP_ENCRYPTION_KEY` thì mất mọi bản sao lưu.

### 4. Bật MySQL 8.4

```bash
sudo systemctl start docker        # nếu dịch vụ Docker đang tắt
sudo docker compose up -d
sudo docker compose ps             # đợi cột STATUS ghi (healthy), lần đầu khoảng 30 giây
```

(User đã thuộc nhóm `docker` thì bỏ `sudo`.) Cổng 3306 chỉ mở trên `127.0.0.1`.

### 5. Tạo tài khoản MySQL, bảng, thủ tục, quyền

```bash
cd backend
python manage.py db_setup                                         # CSDL, 4 role, các tài khoản MySQL
python manage.py migrate --settings=bookstore.settings.migrate    # tạo bảng
python manage.py db_apply                                         # trigger, thủ tục, Event, cấp quyền
python manage.py db_check_grants                                  # tự kiểm tra phân quyền: phải báo toàn bộ đúng
```

### 6. Tạo tài khoản quản trị (bắt buộc xác thực 2 bước)

```bash
python manage.py tao_admin <tên đăng nhập> <email> --settings=bookstore.settings.migrate
```

Lệnh hỏi mật khẩu (12–64 ký tự, không phổ biến, không toàn số), rồi in mã QR ngay trong terminal: quét bằng ứng dụng TOTP và nhập mã 6 số để xác nhận. Hệ thống chỉ có **một** quản trị viên. Mất điện thoại thì chạy `python manage.py dat_lai_2fa_admin <tên đăng nhập> --settings=bookstore.settings.migrate`; quên mật khẩu quản trị thì chạy `doi_mat_khau_admin` cùng cách.

### 7. Chạy web

```bash
python manage.py runserver
```

Mở `http://127.0.0.1:8000`:

- **Quản trị viên:** đăng nhập bằng tài khoản ở bước 6 (mật khẩu + mã 6 số), vào trang quản trị để thêm thể loại, thêm sách, nhập kho.
- **Khách hàng:** bấm Đăng ký, nhập email. Khi `.env` chưa có cấu hình Gmail, **thư được in ra terminal đang chạy `runserver`**: chép link trong thư ra trình duyệt để hoàn tất đăng ký.
- **Thanh toán mô phỏng:** mặc định tắt. Muốn bật nút "Thanh toán (mô phỏng)" thì đặt `PAYMENT_SIMULATION=True` trong `.env`, chạy lại `python manage.py db_apply` rồi khởi động lại `runserver`.

Lần sau chỉ cần: bật venv, `sudo docker compose up -d`, rồi `cd backend && python manage.py runserver`. Tắt MySQL: `sudo docker compose down` (dữ liệu vẫn còn; `down -v` mới xóa).

## Tùy chọn

### Gửi thư thật bằng Gmail

Điền `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` (App Password 16 ký tự của Gmail, không phải mật khẩu Gmail) và `DEFAULT_FROM_EMAIL` trong `.env`.

### CAPTCHA ở trang đăng ký (Cloudflare Turnstile)

Để trống hai key thì trang đăng ký không có CAPTCHA (`manage.py check` cảnh báo `core.W001`). Thử trên máy với key thử công khai của Cloudflare (luôn qua, chỉ chạy được ở chế độ dev):

```
TURNSTILE_SITE_KEY=1x00000000000000000000AA
TURNSTILE_SECRET_KEY=1x0000000000000000000000000000000AA
```

Chạy thật thì tạo widget Turnstile trên Cloudflare (hostname `127.0.0.1`, `localhost`, `bookstore.local`) và điền key thật. Bản chạy sau Nginx (`bookstore.settings.prod`) không chấp nhận key thử.

### Chạy sau Nginx với HTTPS

Xem [`deploy/README.md`](deploy/README.md).

### Sao lưu và khôi phục CSDL

Chỉ chạy bằng lệnh trên máy chủ, không có nút trên web. Với MySQL trong Docker, đặt `BACKUP_DUMP_PREFIX="sudo docker compose exec -T db"` trong `.env`. Các lệnh chạy trong `backend/`:

| Lệnh | Việc |
| --- | --- |
| `python manage.py db_backup` | Tạo bản sao lưu mã hóa AES-256-GCM kèm mã băm SHA-256 trong `backups/` (CSDL, ảnh bìa, nhật ký bảo mật); xóa bản cũ hơn 1 năm |
| `python manage.py db_backup_verify --settings=bookstore.settings.migrate` | Giải mã bản mới nhất, khôi phục thử vào CSDL tạm, so số dòng từng bảng, rồi xóa CSDL tạm |
| `python manage.py db_restore <file> --settings=bookstore.settings.migrate` | Khôi phục đè (bắt gõ lại tên CSDL, tự sao lưu bản hiện tại trước, cấp lại quyền) |

## Lỗi hay gặp

Xem bảng cuối [`database/README.md`](database/README.md). Hay gặp nhất:

- `Access denied for user 'app_customer'`: chưa chạy `db_setup`, hoặc vừa đổi mật khẩu trong `.env` mà chưa chạy lại.
- `command denied` khi đăng nhập web: chưa chạy `db_apply` sau `migrate`.
- `Bind for 127.0.0.1:3306 failed: port is already allocated`: máy đang có MySQL/MariaDB khác giữ cổng 3306. Tắt nó (`sudo systemctl stop mysql` hoặc `mariadb`), hoặc đặt `DB_PORT=3307` trong `.env` (Docker Compose và Django cùng đọc dòng này) rồi chạy lại `sudo docker compose up -d`.
- Mã 6 số luôn sai: đồng hồ máy tính hoặc điện thoại lệch giờ.

## Quy tắc khi sửa code

- Không commit `.env`, `database/.env.db`, mật khẩu, khóa bí mật, bản sao lưu.
- Không `raw()`/`cursor.execute` nối chuỗi; không `|safe`/`mark_safe` với dữ liệu người dùng; không `@csrf_exempt`; không đổi dữ liệu bằng GET.
- Làm trên nhánh tính năng, mở Pull Request vào `main`; không push thẳng lên `main`; chờ CI xanh rồi Squash and merge.
- Có migration mới thì `migrate --settings=bookstore.settings.migrate`; `database/02_trigger_thu_tuc.sql` hoặc `03_phan_quyen.sql` đổi thì `db_apply`; `requirements.txt` đổi thì `pip install -r requirements.txt`.
- Trong code chỉ dùng chú thích một dòng.
