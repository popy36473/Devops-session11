# Bài 4: Tối ưu hóa và Reload cấu hình Nginx không gián đoạn

## 1. Mục tiêu

-   Tăng giới hạn dung lượng file upload lên 10MB để xử lý lỗi
    `413 Request Entity Too Large`.
-   Bật Gzip để nén các nội dung văn bản như HTML, CSS, JavaScript và
    JSON trước khi gửi về client.
-   Kiểm tra cú pháp cấu hình và reload Nginx an toàn trên môi trường
    production.
-   Phân biệt `systemctl reload nginx` và `systemctl restart nginx`.

## 2. Cấu hình Nginx

Có thể bổ sung các cấu hình sau vào file `/etc/nginx/nginx.conf`.

### 2.1. Cấu hình trong khối `http`

Đặt các chỉ thị Gzip bên trong khối `http { ... }`:

``` nginx
http {
    # Bật Gzip
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_comp_level 5;

    # Các loại nội dung dạng văn bản cần nén
    gzip_types
        text/plain
        text/css
        text/xml
        application/javascript
        application/json
        application/xml
        application/rss+xml
        image/svg+xml;

    # Các cấu hình server khác đặt bên trong http
}
```

Nếu file `nginx.conf` đã có sẵn khối `http`, chỉ thêm các chỉ thị `gzip`
vào bên trong khối đó; không tạo thêm một khối `http` lồng nhau.

### 2.2. Tăng giới hạn upload lên 10MB

Thêm chỉ thị sau vào khối `server` phục vụ website:

``` nginx
server {
    listen 80;
    server_name example.com;

    client_max_body_size 10M;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Thay `example.com` bằng domain thực tế và điều chỉnh `proxy_pass` theo
ứng dụng đang chạy. Nếu website đã có cấu hình `server`, chỉ cần thêm
`client_max_body_size 10M;` vào đúng khối `server` đó.

`client_max_body_size 10M;` cho phép request body có dung lượng tối đa
10MB. Nếu vượt quá giới hạn, Nginx trả về HTTP
`413 Request Entity Too Large`.

## 3. Giải thích cấu hình Gzip

  -----------------------------------------------------------------------
  Chỉ thị                             Ý nghĩa
  ----------------------------------- -----------------------------------
  `gzip on`                           Bật chức năng nén Gzip

  `gzip_vary on`                      Thêm header `Vary: Accept-Encoding`

  `gzip_min_length 1024`              Chỉ nén nội dung có độ dài tối
                                      thiểu 1024 byte

  `gzip_proxied any`                  Cho phép nén cả response từ các
                                      request được proxy

  `gzip_comp_level 5`                 Mức nén từ 1 đến 9; mức 5 cân bằng
                                      giữa CPU và dung lượng

  `gzip_types`                        Khai báo các MIME type được nén
  -----------------------------------------------------------------------

Gzip giúp giảm dung lượng dữ liệu văn bản truyền qua mạng, từ đó có thể
cải thiện thời gian tải trang. Gzip không làm giảm kích thước file gốc
trên máy chủ. Các định dạng ảnh/video đã nén sẵn thường không cần nén
Gzip thêm.

## 4. Kiểm tra và áp dụng cấu hình an toàn

Sau khi chỉnh sửa file cấu hình, luôn kiểm tra cú pháp trước:

``` bash
sudo nginx -t
```

Nếu kết quả báo cấu hình hợp lệ, áp dụng bằng:

``` bash
sudo systemctl reload nginx
```

Có thể kiểm tra trạng thái dịch vụ:

``` bash
sudo systemctl status nginx
```

## 5. Phân biệt reload và restart

### `systemctl reload nginx`

-   Nginx đọc lại cấu hình.
-   Nếu cấu hình hợp lệ, Nginx áp dụng cấu hình mới theo cơ chế graceful
    reload.
-   Các worker cũ hoàn tất những request đang xử lý rồi mới thoát;
    worker mới nhận request theo cấu hình mới.
-   Thường tránh được gián đoạn dịch vụ đối với người dùng đang truy
    cập.

### `systemctl restart nginx`

-   Dừng dịch vụ Nginx rồi khởi động lại.
-   Có thể tạo khoảng thời gian gián đoạn kết nối trong lúc dịch vụ dừng
    và khởi động.
-   Không nên dùng tùy tiện khi website đang hoạt động trên production
    nếu chỉ cần áp dụng thay đổi cấu hình.

### Quy trình nên dùng trên production

``` bash
sudo nginx -t
sudo systemctl reload nginx
```

**Kết luận:** Nên chạy `nginx -t` đầu tiên để kiểm tra cú pháp file cấu
hình. Chỉ khi kiểm tra thành công mới chạy `systemctl reload nginx` để
áp dụng cấu hình an toàn. Không nên restart chỉ để áp dụng thay đổi cấu
hình thông thường.

## 6. Kết quả mong muốn

-   Request upload file có dung lượng không vượt quá 10MB không bị Nginx
    từ chối vì giới hạn mặc định.
-   Nội dung văn bản thuộc các MIME type đã khai báo có thể được nén
    Gzip khi client hỗ trợ.
-   Cấu hình được kiểm tra bằng `nginx -t` trước khi áp dụng.
-   Nginx được reload theo cơ chế graceful để hạn chế gián đoạn dịch vụ.
