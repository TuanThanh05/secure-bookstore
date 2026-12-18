# Chạy sau Nginx với HTTPS (Linux)

Làm sau khi đã chạy được bằng `runserver` theo `README.md` ở thư mục gốc. Mô hình: trình duyệt → **Nginx** (HTTPS, cổng 443) → **Gunicorn** (`127.0.0.1:8000`) → Django → MySQL (`127.0.0.1:3306`). Chỉ Nginx nhận kết nối từ ngoài.

Các lệnh chạy ở **thư mục gốc của source**, venv đã bật, MySQL trong Docker đang `healthy`.

## 1. Cài Nginx và tên miền demo

```bash
sudo apt install nginx acl        # Ubuntu / Debian
sudo pacman -S nginx              # Arch (acl có sẵn)
echo "127.0.0.1 bookstore.local" | sudo tee -a /etc/hosts
```

User chạy Nginx: Ubuntu/Debian là `www-data`, Arch là `http`. Đặt vào biến để dùng ở các bước sau:

```bash
NGINX_USER=www-data      # Arch: NGINX_USER=http
```

## 2. Chứng chỉ: một CA demo + một chứng chỉ cho trang web

Không dùng một chứng chỉ tự ký duy nhất (Firefox báo `MOZILLA_PKIX_ERROR_CA_CERT_USED_AS_END_ENTITY`). CA demo chỉ ký được cho `bookstore.local`, và khóa CA bị xóa ngay sau khi ký.

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=Bookstore Demo CA" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:0" -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -addext "nameConstraints=critical,permitted;DNS:bookstore.local" \
  -keyout /etc/nginx/ssl/demo-ca.key -out /etc/nginx/ssl/demo-ca.crt
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 -CA /etc/nginx/ssl/demo-ca.crt -CAkey /etc/nginx/ssl/demo-ca.key \
  -subj "/CN=bookstore.local" -addext "basicConstraints=critical,CA:FALSE" -addext "subjectAltName=DNS:bookstore.local" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment" -addext "extendedKeyUsage=serverAuth" \
  -keyout /etc/nginx/ssl/bookstore.key -out /etc/nginx/ssl/bookstore.crt
sudo rm /etc/nginx/ssl/demo-ca.key
sudo chmod 600 /etc/nginx/ssl/bookstore.key
```

## 3. Cấu hình Nginx

Ubuntu/Debian đã đọc sẵn `/etc/nginx/conf.d/*.conf`. Trên Arch, file `nginx.conf` mặc định không đọc thư mục này: thêm dòng `include /etc/nginx/conf.d/*.conf;` vào trong khối `http { }` và `server_tokens off;` nếu chưa có, rồi `sudo mkdir -p /etc/nginx/conf.d`.

Chép cấu hình site, tự thay `/srv/secure-bookstore` bằng đường dẫn source hiện tại:

```bash
sed "s#/srv/secure-bookstore#$PWD#g" deploy/nginx/secure-bookstore.conf | sudo tee /etc/nginx/conf.d/secure-bookstore.conf > /dev/null
```

Cho Nginx đọc **chỉ** `staticfiles/` và `media/` (không mở quyền đọc cả thư mục, vì trong đó có `.env`):

```bash
mkdir -p staticfiles media/covers
d=$PWD; while [ "$d" != / ]; do sudo setfacl -m u:$NGINX_USER:x "$d"; d=$(dirname "$d"); done
sudo setfacl -R -m u:$NGINX_USER:rX staticfiles media
sudo setfacl -R -d -m u:$NGINX_USER:rX media
```

## 4. Sửa `.env` cho bản chạy thật

```
DJANGO_ALLOWED_HOSTS=bookstore.local
DJANGO_CSRF_TRUSTED_ORIGINS=https://bookstore.local
TRUSTED_PROXY_IPS=127.0.0.1
```

`TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` phải là key thật (bản chạy thật từ chối key thử) và widget trên Cloudflare phải có hostname `bookstore.local`.

Khi `TRUSTED_PROXY_IPS=127.0.0.1` thì **không chạy `runserver` song song** (Django sẽ tin header IP do chính `runserver` nhận). Quay lại chạy `runserver` thì để trống dòng này.

## 5. Kiểm tra cấu hình, gom file tĩnh, chạy Gunicorn

```bash
cd backend
python manage.py check --deploy --settings=bookstore.settings.prod
python manage.py collectstatic --noinput --settings=bookstore.settings.prod
gunicorn -c ../deploy/gunicorn.conf.py        # giữ terminal này mở
```

## 6. Bật Nginx

Ở một terminal khác:

```bash
sudo nginx -t
sudo systemctl enable --now nginx        # đã chạy sẵn thì: sudo systemctl reload nginx
```

## 7. Cho Firefox tin CA demo

1. `cp /etc/nginx/ssl/demo-ca.crt ~/Downloads/`
2. Firefox: `about:preferences#privacy` → **Certificates** → **View Certificates…** → tab **Authorities** → **Import…** → chọn `demo-ca.crt` (không phải `bookstore.crt`) → tick **Trust this CA to identify websites**.
3. Mở `https://bookstore.local`: có ổ khóa, không cảnh báo.

## 8. Kiểm tra nhanh

```bash
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" http://bookstore.local/     # 301 https://bookstore.local/
curl -skI https://bookstore.local/account/login/                                     # có Strict-Transport-Security, Content-Security-Policy, X-Frame-Options: DENY
for i in $(seq 60); do curl -sk -o /dev/null -w "%{http_code}\n" https://bookstore.local/account/login/; done | sort | uniq -c   # một phần 200, phần còn lại 429
```

Sau lệnh cuối, đợi khoảng 1 phút để hạn mức hồi lại rồi mới đăng nhập.

## Giới hạn

- CA demo tự tạo: chỉ máy đã nhập CA mới tin. Máy chủ công khai phải dùng chứng chỉ của CA công khai (ví dụ Let's Encrypt).
- Gunicorn chạy 1 tiến trình (4 luồng) để bộ đếm giới hạn tần suất dùng chung một bộ nhớ.
- Giới hạn của Nginx tính theo IP, không chống được tấn công từ rất nhiều IP cùng lúc.
