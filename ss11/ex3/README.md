# Bài 3: Bảo mật HTTPS với Let's Encrypt

## 1. Mục tiêu

-   Tích hợp chứng chỉ SSL/TLS miễn phí từ Let's Encrypt bằng Certbot.
-   Cấu hình Nginx sử dụng HTTPS trên cổng 443.
-   Tự động chuyển hướng HTTP (port 80) sang HTTPS.
-   Thiết lập và kiểm tra tự động gia hạn chứng chỉ.

## 2. Chuẩn bị

Trước khi cấp chứng chỉ, cần đảm bảo:

-   VPS sử dụng Ubuntu và đã cài Nginx.
-   Có quyền `sudo` trên VPS.
-   Domain (ví dụ: `api.my-ecommerce.com`) đã trỏ bản ghi DNS A về địa
    chỉ IP public của VPS.
-   Các cổng TCP 80 và 443 được mở trên firewall/VPS.

> Thay `api.my-ecommerce.com` trong các lệnh và cấu hình bên dưới bằng
> domain thực tế.

## 3. Cài đặt Certbot và plugin Nginx

Cập nhật danh sách package:

``` bash
sudo apt update
```

Cài Certbot và plugin hỗ trợ cấu hình Nginx:

``` bash
sudo apt install certbot python3-certbot-nginx -y
```

Kiểm tra cài đặt:

``` bash
certbot --version
```

## 4. Cấp chứng chỉ SSL/TLS

Chạy lệnh:

``` bash
sudo certbot --nginx -d api.my-ecommerce.com
```

Certbot sẽ xác minh domain, xin chứng chỉ từ Let's Encrypt và tích hợp
chứng chỉ vào cấu hình Nginx. Khi được hỏi về chuyển hướng HTTP sang
HTTPS, chọn tùy chọn Redirect.

## 5. Cấu hình Nginx HTTPS

Nếu cấu hình thủ công sau khi đã cấp chứng chỉ, một server block mẫu như
sau:

``` nginx
# Chuyển hướng toàn bộ HTTP sang HTTPS
server {
    listen 80;
    server_name api.my-ecommerce.com;

    return 301 https://$host$request_uri;
}

# Tiếp nhận kết nối HTTPS
server {
    listen 443 ssl;
    server_name api.my-ecommerce.com;

    ssl_certificate /etc/letsencrypt/live/api.my-ecommerce.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.my-ecommerce.com/privkey.pem;

    location / {
        proxy_pass http://localhost:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Giải thích:

-   `listen 80`: Nginx tiếp nhận kết nối HTTP.
-   `return 301 https://$host$request_uri`: Chuyển hướng vĩnh viễn sang
    HTTPS và giữ nguyên đường dẫn, query string.
-   `listen 443 ssl`: Nginx tiếp nhận kết nối HTTPS.
-   `ssl_certificate`: Đường dẫn đến chứng chỉ và chuỗi chứng chỉ trung
    gian.
-   `ssl_certificate_key`: Đường dẫn đến private key tương ứng. Không
    chia sẻ hoặc đưa private key lên GitHub.
-   `proxy_pass`: Chuyển request đến ứng dụng Backend đang chạy tại
    `localhost:8080`.
-   `proxy_set_header`: Chuyển tiếp thông tin Host, IP client và giao
    thức ban đầu đến Backend.

Hai file chứng chỉ thường được Certbot tạo tại:

-   `/etc/letsencrypt/live/api.my-ecommerce.com/fullchain.pem`
-   `/etc/letsencrypt/live/api.my-ecommerce.com/privkey.pem`

**Lưu ý:** Cấu hình trên chỉ hoạt động sau khi chứng chỉ đã được cấp và
các đường dẫn chứng chỉ tồn tại. Nếu dùng `certbot --nginx`, Certbot có
thể tự chỉnh sửa cấu hình Nginx; không cần chép đè cấu hình tự động nếu
chưa kiểm tra nội dung hiện tại.

Kiểm tra cú pháp và tải lại Nginx:

``` bash
sudo nginx -t
sudo systemctl reload nginx
```

## 6. Tự động gia hạn chứng chỉ (Renew)

Chứng chỉ Let's Encrypt có thời hạn 90 ngày. Certbot hỗ trợ tự động gia
hạn chứng chỉ trước khi hết hạn.

Kiểm tra thử quy trình gia hạn:

``` bash
sudo certbot renew --dry-run
```

Trên Ubuntu cài Certbot bằng package APT, systemd timer thường được cài
kèm. Kiểm tra trạng thái:

``` bash
sudo systemctl status certbot.timer
```

Nếu timer chưa được bật, bật bằng lệnh:

``` bash
sudo systemctl enable --now certbot.timer
```

Xem lịch chạy timer:

``` bash
systemctl list-timers | grep certbot
```

Có thể dùng Cron thay cho systemd timer. Không cần bật đồng thời cả hai
cơ chế. Mở crontab của root:

``` bash
sudo crontab -e
```

Thêm dòng sau để kiểm tra gia hạn hai lần mỗi ngày:

``` cron
0 0,12 * * * certbot renew --quiet
```

Certbot chỉ thực hiện gia hạn khi chứng chỉ đủ điều kiện gia hạn. Sau
khi gia hạn thành công, plugin Nginx của Certbot có thể tự xử lý việc
tải lại cấu hình/chứng chỉ; nếu dùng cách cấu hình khác, có thể cần cấu
hình deploy hook phù hợp.

## 7. Kiểm tra kết quả

-   Truy cập `http://api.my-ecommerce.com`; trình duyệt phải được chuyển
    hướng sang HTTPS.
-   Truy cập `https://api.my-ecommerce.com`; kết nối phải sử dụng chứng
    chỉ hợp lệ.
-   Chạy `sudo nginx -t` để kiểm tra cấu hình Nginx.
-   Chạy `sudo certbot renew --dry-run` để kiểm tra quy trình gia hạn.

## 8. Kết luận

Đã trình bày các bước cài Certbot, cấp chứng chỉ Let's Encrypt, cấu hình
Nginx sử dụng HTTPS trên port 443, chuyển hướng HTTP sang HTTPS và thiết
lập tự động gia hạn chứng chỉ bằng systemd timer hoặc Cronjob.
