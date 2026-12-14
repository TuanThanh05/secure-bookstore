# Triển khai sau Nginx và IP thật của người dùng

Mô hình triển khai: trình duyệt → Nginx (HTTPS) → Gunicorn (`127.0.0.1:8000`) → Django → MySQL. Nginx là phần mềm mã nguồn mở, miễn phí.

File cấu hình nằm trong `deploy/`:
- `deploy/nginx/secure-bookstore.conf`
- `deploy/gunicorn.conf.py`

## 1. Phát hiện số 12: mọi người chung một IP sau Nginx

Trước bản sửa, Django lấy IP người dùng từ `request.META["REMOTE_ADDR"]`. Các chỗ đọc là: log bảo mật (`core/security_log.py`), django-axes (không cài `django-ipware` thì axes dùng `REMOTE_ADDR`), giới hạn đăng ký theo IP, Turnstile (`remoteip`), thanh toán mô phỏng.

Khi chạy sau Nginx, `REMOTE_ADDR` là địa chỉ của chính Nginx (`127.0.0.1`), nên **mọi người dùng trên Internet có chung một IP**. Hậu quả:

1. **Khóa đăng nhập của bất kỳ ai, kể cả admin.** axes khóa theo cặp `username + ip_address`, để người dùng thật ở IP khác vẫn vào được. Mọi người chung IP thì 5 lần sai (dùng tên đăng nhập của nạn nhân) là chủ tài khoản ở bất kỳ đâu cũng bị khóa 15 phút. Lặp lại mỗi 15 phút thì admin không bao giờ vào được trên web. Trên máy chủ vẫn mở được bằng lệnh `axes_reset`.
2. **Chặn đăng ký của cả hệ thống:** giới hạn 5 lần/10 phút/IP (`accounts.services.allow_signup_step`) bị dùng chung cho mọi người.
3. **Mất dấu vết điều tra:** log và axes ghi toàn `127.0.0.1`. Turnstile và thanh toán mô phỏng cũng nhận sai IP.

Khi chạy `runserver` trên máy dev (không có Nginx) thì không bị, vì `REMOTE_ADDR` đã là IP thật.

**Tái hiện qua Nginx thật trong sandbox** (code `main` `c1cc0c9`, kẻ tấn công từ `127.0.0.66`, admin từ `127.0.0.9`):

| | Code cũ | Code mới |
|---|---|---|
| Admin nhập đúng mật khẩu sau 5 lần sai của kẻ tấn công | **429, bị khóa** | 302, vào được |
| Kẻ tấn công nhập đúng mật khẩu từ IP của mình | 429 | 429 (chỉ IP này bị khóa) |
| Kẻ tấn công gửi header giả `X-Real-IP: 10.1.2.3` | 429 | 429 (header giả bị Nginx ghi đè) |
| IP ghi trong axes và log | `127.0.0.1` | `127.0.0.66`, `127.0.0.9` (đúng) |

## 2. Cách sửa: cả hai phía

**Nginx** ghi đè header bằng IP thật của kết nối:

```nginx
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
```

Phải là **ghi đè**. Không dùng `$proxy_add_x_forwarded_for`, vì biến này nối IP thật vào sau giá trị client tự gửi.

**Django:** `core/client_ip.client_ip(request)` là hàm duy nhất để lấy IP.

- Chỉ tin header `X-Real-IP` khi `REMOTE_ADDR` nằm trong `TRUSTED_PROXY_IPS` (đọc từ `.env`).
- Header phải là một địa chỉ IP hợp lệ, nếu không thì bỏ qua và dùng `REMOTE_ADDR`.
- Không có proxy tin cậy (máy dev) thì luôn dùng `REMOTE_ADDR`. Client gửi `X-Real-IP` giả cũng vô ích.
- Mọi chỗ dùng IP đều đi qua hàm này: log, axes (`AXES_CLIENT_IP_CALLABLE`), giới hạn đăng ký, Turnstile, thanh toán.
- `settings/prod.py` báo lỗi nếu thiếu `TRUSTED_PROXY_IPS`, nên máy chủ thật không thể quên cấu hình này.

**Cái bẫy cần tránh:** nếu Django tin `X-Forwarded-For` từ bất kỳ ai thì kẻ tấn công đổi IP giả sau mỗi lần thử. Như vậy là **vượt luôn axes** (dò mật khẩu không giới hạn) và log ghi IP giả. Đây là lý do có `TRUSTED_PROXY_IPS`.

## 3. Cấu hình Nginx (`deploy/nginx/secure-bookstore.conf`)

| Phần | Làm gì |
|---|---|
| `listen 80` | Chỉ chuyển sang HTTPS (301) |
| `listen 443 ssl`, TLS 1.2/1.3, `ssl_session_tickets off` | HTTPS. HSTS do Django gửi (`SECURE_HSTS_SECONDS`) |
| `server_tokens off` | Không lộ phiên bản Nginx |
| `map $uri $bookstore_loggable` + `access_log … if=$bookstore_loggable` (cả cổng 80 và 443) | Không ghi access log cho link đặt lại mật khẩu (`/account/dat-lai-mat-khau/…`) và link xác nhận đăng ký (`/account/dang-ky/xac-nhan/…`) vì URL chứa mã một lần. Django vẫn ghi các lượt này vào nhật ký bảo mật, đã che mã |
| `client_max_body_size 3m`, timeout 15 giây | Ảnh bìa tối đa 2 MB; chống gửi body chậm |
| `limit_req` (`bs_req`): 10 request/giây mỗi IP, cho dồn 40 | Chống dội request (DoS tầng ứng dụng) trước khi tới Django. Vượt thì trả 429 |
| `limit_req` (`bs_account`) trong `location /account/`: 30 request/phút mỗi IP, cho dồn 20 | Trang đăng nhập, đăng ký, quên mật khẩu, 2 bước chặt hơn. Đây là lớp thêm, không thay khóa đăng nhập của axes và chặn IP trong CSDL |
| `limit_conn` (`bs_conn`): 20 kết nối cùng lúc mỗi IP | Chống một IP giữ quá nhiều kết nối (kiểu Slowloris), kết hợp với timeout 15 giây |
| `/static/` | File sau `collectstatic`, có `nosniff` |
| `/media/covers/` | Chỉ file `.webp`, kèm CSP `default-src 'none'`; mọi thứ khác dưới `/media/` → 404 |
| `location /`, `location /account/` | `proxy_pass` tới Gunicorn; header `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto` đặt ở mức `server` (ghi đè, dùng chung cho cả hai) |

Gunicorn (`deploy/gunicorn.conf.py`):
- Chỉ nghe `127.0.0.1:8000`, nên từ ngoài không vào thẳng được, phải qua Nginx.
- **1 tiến trình, 4 luồng**, để bộ đếm giới hạn tần suất (cache bộ nhớ) dùng chung một chỗ.
- Không ghi access log, vì Nginx đã ghi và đường dẫn có thể chứa mã một lần.

## 4. Chạy demo trên máy (Arch Linux)

Đã chạy thành công trên máy nhóm trưởng ngày 2026-12-14. Các lệnh chạy ở **thư mục gốc repo** (nơi có `compose.yaml`) trừ khi ghi khác, venv đã bật, MySQL trong Docker đang `healthy` (`sudo docker compose ps`).

### 4.1. Cài Nginx và tên miền demo

```zsh
sudo pacman -S nginx
```
```zsh
echo "127.0.0.1 bookstore.local" | sudo tee -a /etc/hosts
```

Gunicorn đã có trong `requirements.txt`.

### 4.2. Chứng chỉ: một CA demo riêng + một chứng chỉ trang web

**Không** dùng một chứng chỉ tự ký duy nhất. Lệnh `openssl req -x509` mặc định đánh dấu chứng chỉ là CA. Nhập nó vào trình duyệt thì Firefox báo `MOZILLA_PKIX_ERROR_CA_CERT_USED_AS_END_ENTITY` (một chứng chỉ vừa là CA vừa là chứng chỉ trang web). Nếu bấm chấp nhận rủi ro thì trình duyệt cũng bỏ qua HSTS.

Cách đúng:
- **CA demo:** chỉ dùng để ký, và bị giới hạn chỉ ký được cho `bookstore.local` (`nameConstraints`). Trình duyệt tin CA này cũng không bị giả mạo trang khác.
- **Chứng chỉ trang web:** `CA:FALSE`, chỉ dùng cho `bookstore.local`, dùng để xác thực máy chủ.
- **Khóa CA bị xóa ngay sau khi ký:** không ai ký thêm được chứng chỉ nào.

```zsh
sudo mkdir -p /etc/nginx/ssl
```
```zsh
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=Bookstore Demo CA" -addext "basicConstraints=critical,CA:TRUE,pathlen:0" -addext "keyUsage=critical,keyCertSign,cRLSign" -addext "nameConstraints=critical,permitted;DNS:bookstore.local" -keyout /etc/nginx/ssl/demo-ca.key -out /etc/nginx/ssl/demo-ca.crt
```
```zsh
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 -CA /etc/nginx/ssl/demo-ca.crt -CAkey /etc/nginx/ssl/demo-ca.key -subj "/CN=bookstore.local" -addext "basicConstraints=critical,CA:FALSE" -addext "subjectAltName=DNS:bookstore.local" -addext "keyUsage=critical,digitalSignature,keyEncipherment" -addext "extendedKeyUsage=serverAuth" -keyout /etc/nginx/ssl/bookstore.key -out /etc/nginx/ssl/bookstore.crt
```
```zsh
sudo rm /etc/nginx/ssl/demo-ca.key
```
```zsh
sudo chmod 600 /etc/nginx/ssl/bookstore.key
```

`bookstore.key` là bí mật: không commit, không gửi cho ai. Chứng chỉ hết hạn sau 365 ngày; muốn làm mới thì chạy lại cả 4 lệnh trên (tạo CA mới) và nhập lại CA mới vào trình duyệt.

### 4.3. File `nginx.conf` chính

File mặc định của Arch có sẵn một khối `server` cổng 80 và không đọc thư mục `conf.d/`. Thay bằng bản rút gọn, có sao lưu bản cũ:

```zsh
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
```
```zsh
sudo mkdir -p /etc/nginx/conf.d
```
```zsh
sudo tee /etc/nginx/nginx.conf > /dev/null <<'EOF'
user http;
worker_processes auto;
events { worker_connections 1024; }
http {
    include mime.types;
    default_type application/octet-stream;
    sendfile on;
    keepalive_timeout 65;
    server_tokens off;
    include /etc/nginx/conf.d/*.conf;
}
EOF
```

### 4.4. Cấu hình site

Lệnh dưới chép `deploy/nginx/secure-bookstore.conf` và tự thay `/srv/secure-bookstore` bằng đường dẫn repo (`$PWD`). Đường dẫn chứng chỉ trong file mẫu đã đúng `/etc/nginx/ssl/`.

```zsh
sed "s#/srv/secure-bookstore#$PWD#g" deploy/nginx/secure-bookstore.conf | sudo tee /etc/nginx/conf.d/secure-bookstore.conf > /dev/null
```

### 4.5. Quyền đọc cho Nginx (chỉ 2 thư mục)

Nginx chạy bằng user `http`, còn thư mục home thường là `700`. **Không** mở quyền đọc cả repo, vì trong repo có `.env`. Dùng ACL: user `http` chỉ được đi qua các thư mục cha (`x`) và chỉ đọc `staticfiles/`, `media/`.

```zsh
mkdir -p staticfiles media/covers
```
```zsh
d=$PWD; while [[ $d != / ]]; do sudo setfacl -m u:http:x "$d"; d=${d:h}; done
```
```zsh
sudo setfacl -R -m u:http:rX staticfiles media
```
```zsh
sudo setfacl -R -d -m u:http:rX media
```

Lệnh cuối đặt quyền mặc định, để ảnh bìa upload sau này Nginx cũng đọc được.

### 4.6. `.env` cho prod (sửa tay)

- `DJANGO_ALLOWED_HOSTS=bookstore.local`
- `DJANGO_CSRF_TRUSTED_ORIGINS=https://bookstore.local`
- `TRUSTED_PROXY_IPS=127.0.0.1`
- `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`: key thật (`prod` từ chối chạy với key thử), và thêm hostname `bookstore.local` vào widget trên Cloudflare.

Khi `TRUSTED_PROXY_IPS=127.0.0.1` thì **không chạy `runserver` song song**: `runserver` cũng nghe ở `127.0.0.1`, nên Django sẽ tin header `X-Real-IP` tự gửi (giả được IP). Quay lại chạy dev thì để trống dòng này.

### 4.7. Kiểm tra cấu hình prod, gom file tĩnh, chạy Gunicorn

```zsh
cd backend
```
```zsh
python manage.py check --deploy --settings=bookstore.settings.prod
```
```zsh
python manage.py collectstatic --noinput --settings=bookstore.settings.prod
```

Mở một terminal riêng, đứng trong `backend/`, bật venv, chạy rồi giữ terminal này mở:

```zsh
gunicorn -c ../deploy/gunicorn.conf.py
```

### 4.8. Bật Nginx

```zsh
sudo nginx -t
```
```zsh
sudo systemctl enable --now nginx
```

Sửa cấu hình sau này thì chạy `sudo nginx -t` rồi `sudo systemctl reload nginx`.

### 4.9. Cho Firefox tin CA demo

```zsh
cp /etc/nginx/ssl/demo-ca.crt ~/Downloads/
```

1. Gõ `about:preferences#privacy`, kéo xuống mục **Certificates**, bấm **View Certificates…**.
2. Tab **Authorities** → **Import…** → chọn `~/Downloads/demo-ca.crt` (**không** phải `bookstore.crt`).
3. Tick **Trust this CA to identify websites** → **OK**.
4. Đóng hẳn tab cũ, mở lại `https://bookstore.local`: có ổ khóa, không cảnh báo.

Chrome/Chromium trên Linux dùng kho chứng chỉ riêng; khi demo dùng Firefox. Demo xong có thể gỡ "Bookstore Demo CA" (tab Authorities → **Delete or Distrust…**).

### 4.10. Lỗi hay gặp

- `check --deploy` báo `(2002, "Can't connect to server on '127.0.0.1' (115)")`: MySQL trong Docker chưa chạy. `sudo docker compose up -d db` rồi đợi `healthy`.
- `docker compose up` báo `Bind for 127.0.0.1:3306 failed: port is already allocated`: cổng 3306 đang bị thứ khác giữ. Xem bằng `sudo docker ps --filter publish=3306` (container của project khác → `docker stop`) và `sudo ss -ltnp 'sport = :3306'` (`mysqld`/`mariadbd` cài thẳng trên máy → `systemctl stop`; `docker-proxy` kẹt → `sudo systemctl restart docker`).
- Firefox báo `MOZILLA_PKIX_ERROR_CA_CERT_USED_AS_END_ENTITY`: đang dùng một chứng chỉ tự ký duy nhất; làm lại theo mục 4.2.
- Bị 403 khi tải CSS/ảnh: thiếu quyền ACL ở mục 4.5.

## 5. Kiểm tra

Kiểm tra tự động: CI chạy `check --deploy` với `TRUSTED_PROXY_IPS=127.0.0.1`.

Thử tay sau khi dựng Nginx (mục 4):
- HTTP tự chuyển sang HTTPS, kết quả phải là `301 https://bookstore.local/`:
  ```zsh
  curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" http://bookstore.local/
  ```
- Header bảo mật: phải có `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options: DENY`, và `Server: nginx` không kèm số phiên bản:
  ```zsh
  curl -skI https://bookstore.local/account/login/
  ```
- HSTS có hiệu lực (sau mục 4.9): mở `https://bookstore.local` một lần, rồi trong DevTools tab Network gõ `http://bookstore.local`. Firefox tự chuyển sang `https` ngay trong trình duyệt, không cần máy chủ trả `301`.
- Giới hạn tần suất: gửi 60 request liền tới trang đăng nhập, khoảng 21 lần đầu được `200`, phần còn lại `429`:
  ```zsh
  for i in {1..60}; do curl -sk -o /dev/null -w "%{http_code}\n" https://bookstore.local/account/login/; done | sort | uniq -c
  ```
  Đợi khoảng 1 phút để hạn mức hồi lại trước khi đăng nhập bình thường.
- Từ ngoài không vào thẳng Gunicorn được (lệnh dưới phải lỗi kết nối):
  ```zsh
  curl -s -m 3 http://$(ip -4 route get 1.1.1.1 | awk '{print $7}'):8000/
  ```
- IP thật: đăng nhập sai rồi vào trang Nhật ký xem cột IP. Mở web **ngay trên máy chủ** thì IP đúng là `127.0.0.1`. Muốn thấy IP khác thì mở từ máy khác trong mạng LAN (trỏ `bookstore.local` về IP LAN của máy chủ trong file hosts của máy đó, và nhập CA demo vào máy đó).

## 6. Giới hạn đã biết

- Chứng chỉ ở mục 4.2 là CA demo tự tạo, chỉ máy đã nhập CA mới tin. Máy chủ công khai thật phải dùng chứng chỉ của CA công khai (ví dụ Let's Encrypt).
- Access log của Nginx không ghi 2 đường dẫn chứa mã (chốt 2026-11-20). `error_log` vẫn có thể chứa dòng request khi Gunicorn lỗi hoặc không phản hồi; giữ quyền đọc log ở mức root. Thêm URL nào chứa mã bí mật thì phải thêm vào khối `map`.
- Giới hạn của Nginx tính theo IP. Nhiều người dùng chung một IP (cùng mạng công ty, ký túc xá) thì chia chung hạn mức; con số đang đặt rộng cho người dùng bình thường. Tấn công từ rất nhiều IP (DDoS thật) thì một máy chủ không tự chống được, cần dịch vụ ở tầng mạng (ví dụ Cloudflare proxy).
- Chỉ 1 tiến trình Gunicorn. Muốn nhiều tiến trình thì phải chuyển cache sang chỗ dùng chung (ví dụ Redis) trước.
- Máy chủ phải đồng bộ giờ (`timedatectl set-ntp true`), nếu không mã xác thực 2 bước sẽ sai (`docs/xac-thuc-2-buoc.md` mục 5).
- Nếu sau này có thêm một tầng proxy nữa (Cloudflare proxy, load balancer) thì phải xem lại `TRUSTED_PROXY_IPS` và cách Nginx lấy IP (module `real_ip`).
