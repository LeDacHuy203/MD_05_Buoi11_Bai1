# BÀI 1 — CẤU HÌNH NGINX REVERSE PROXY CƠ BẢN

**Môi trường thực hành:** Ubuntu (WSL2), Nginx 1.28.3, Node.js 22.20.0, React (Vite) chạy tại `127.0.0.1:3000`.

---

## 1. Khái niệm Reverse Proxy

Reverse Proxy là server đứng **trước** ứng dụng backend: nhận request từ client, **thay mặt client** chuyển tiếp vào ứng dụng nội bộ rồi trả response về. Client chỉ giao tiếp với Nginx ở port 80 và không biết ứng dụng thật chạy ở port nào.

```
Người dùng ──(http://domain.com :80)──► Nginx ──(proxy_pass)──► React app 127.0.0.1:3000
           ◄────────── response ───────────    ◄──────── response ─────────
```

Lợi ích: người dùng không phải gõ `:3000`; port nội bộ được giấu kín; sau này có thể bổ sung HTTPS, cache, nén, load balancing, rate limit tại một điểm duy nhất.

---

## 2. File cấu hình Nginx

**Đường dẫn:** `/etc/nginx/sites-available/default` (đã bật bằng symlink sang `/etc/nginx/sites-enabled/default`)

```nginx
server {
    listen 80 default_server;                 # Nhận request ở port 80 (IPv4)
    listen [::]:80 default_server;            # Nhận request ở port 80 (IPv6)
    server_name localhost domain.com;

    access_log /var/log/nginx/ecommerce_access.log;
    error_log  /var/log/nginx/ecommerce_error.log;

    location / {
        # Chuyển mọi request tới ứng dụng React nội bộ ở port 3000
        proxy_pass http://127.0.0.1:3000;

        # HTTP/1.1 + Upgrade: hỗ trợ WebSocket và keep-alive
        proxy_http_version 1.1;
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        "upgrade";

        # Truyền thông tin gốc của client cho ứng dụng
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Không để client chờ vô hạn khi backend gặp sự cố
        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
    }
}
```

**Áp dụng cấu hình:**
```bash
sudo ln -sf /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
sudo nginx -t                 # kiểm tra cú pháp
sudo service nginx reload     # áp dụng, không ngắt kết nối đang có
```

---

## 3. Ý nghĩa chỉ thị `proxy_pass`

- `proxy_pass` (module `ngx_http_proxy_module`) chỉ định **địa chỉ backend** mà Nginx chuyển tiếp các request khớp với `location`.
- Với `location / { proxy_pass http://127.0.0.1:3000; }`: **mọi** request đến port 80 được Nginx mở một kết nối **mới** tới `127.0.0.1:3000`, nhận response từ ứng dụng rồi trả lại cho client.
- Vì client không kết nối trực tiếp tới ứng dụng, cần các dòng `proxy_set_header` để ứng dụng biết Host, IP thật và giao thức gốc của client.
- Lưu ý về dấu `/` cuối: `proxy_pass http://127.0.0.1:3000;` giữ nguyên URI gốc, còn `proxy_pass http://127.0.0.1:3000/;` thay phần URI khớp `location` bằng `/`. Với `location /` thì hai cách cho kết quả như nhau.
- Dùng `127.0.0.1` thay vì `localhost` để tránh Nginx phân giải `localhost` sang IPv6 `::1`, gây lỗi 502 chập chờn khi ứng dụng chỉ lắng nghe IPv4.

---

## 4. Bẫy: Ứng dụng React ở port 3000 bị sập thì Nginx trả về mã nào?

### Trả lời: **`502 Bad Gateway`**

Nginx vẫn hoạt động và nhận request, nhưng khi kết nối tới `127.0.0.1:3000` thì không có process nào lắng nghe. Hệ điều hành từ chối kết nối (`Connection refused`). Nginx, đóng vai *gateway*, không nhận được response hợp lệ từ upstream nên trả về **502**.

| Mã | Tình huống |
|---|---|
| **502 Bad Gateway** | Ứng dụng **sập / không lắng nghe port** (connection refused) hoặc đóng kết nối bất thường |
| 504 Gateway Timeout | Ứng dụng **còn sống nhưng treo/chậm**, không phản hồi trong `proxy_read_timeout` |
| 503 Service Unavailable | Thường do Nginx chủ động trả: vượt rate limit (`limit_req`), chế độ bảo trì |
| 500 Internal Server Error | Lỗi bên trong ứng dụng, Nginx chỉ chuyển tiếp nguyên mã |

---

## 5. Minh chứng thực hành

### 5.1 Khi ứng dụng ở port 3000 chưa chạy → 502

```text
$ sudo nginx -T 2>/dev/null | grep -n "proxy_pass"
200:        proxy_pass http://127.0.0.1:3000;

$ curl -I http://localhost
HTTP/1.1 502 Bad Gateway
Server: nginx/1.28.3 (Ubuntu)
Date: Sat, 26 Dec 2026 12:45:03 GMT
Content-Type: text/html
Content-Length: 166
Connection: keep-alive

$ sudo tail -n 2 /var/log/nginx/ecommerce_error.log
2026/12/26 19:45:03 [error] 1359#1359: *7 connect() failed (111: Connection refused) while connecting
to upstream, client: ::1, server: localhost, request: "HEAD / HTTP/1.1",
upstream: "http://127.0.0.1:3000/", host: "localhost"
```

### 5.2 Khi ứng dụng React chạy ở port 3000 → 200

```text
$ ss -ltn | grep 3000
LISTEN 0      511         127.0.0.1:3000      0.0.0.0:*

$ curl -I http://127.0.0.1:3000          # truy cập trực tiếp ứng dụng
HTTP/1.1 200 OK
Content-Type: text/html
Etag: W/"271-6WD41COm5x4f25dcmbOG3ni3UMY"

$ curl -I http://localhost               # truy cập qua Nginx port 80
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: text/html
Etag: W/"271-6WD41COm5x4f25dcmbOG3ni3UMY"

$ sudo tail -n 2 /var/log/nginx/ecommerce_access.log
::1 - - [26/Dec/2026:19:48:00 +0700] "GET /favicon.ico HTTP/1.1" 502 568 ...
::1 - - [26/Dec/2026:19:49:48 +0700] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
```

**Nhận xét:**
- Truy cập `http://localhost` (port 80) trả về **cùng ETag** với truy cập trực tiếp port 3000, chứng tỏ Nginx đã chuyển tiếp đúng response của ứng dụng React.
- Access log ghi nhận **502** khi ứng dụng chưa chạy và **200** khi ứng dụng đã chạy, khớp với lý thuyết ở Mục 4.
- Ứng dụng chỉ lắng nghe `127.0.0.1:3000` nên không truy cập được từ bên ngoài; Nginx là cửa vào duy nhất.

---

## 6. Ghi chú mở rộng (production)

- React dev server (`npm run dev`) chỉ dùng cho phát triển. Trên production nên chạy `npm run build` và để Nginx phục vụ trực tiếp file tĩnh (`root /var/www/ecommerce; try_files $uri $uri/ /index.html;`). Mô hình `proxy_pass` phù hợp khi frontend có server Node.js (Next.js, Nuxt SSR…).
- Chạy ứng dụng bằng process manager (PM2 / systemd `Restart=always`) để tự khởi động lại khi crash, rút ngắn thời gian người dùng gặp lỗi 502.
