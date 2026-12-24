# 🎂 Thiệp sinh nhật – ghép khối để mở quà

Link: https://phanquochuyiuh.github.io/hpbd/

Chỉ có 1 file `index.html` (HTML/CSS/JS thuần, không thư viện, nhạc tạo bằng Web Audio) nên tải nhanh, chạy mượt trên điện thoại.
Mỗi lần mở link đều chạy lại từ đầu, không lưu gì.

## Cá nhân hoá bằng link (không cần sửa code)

| Tham số   | Ý nghĩa            |
|-----------|--------------------|
| `ten`     | Tên người nhận     |
| `tu`      | Tên người gửi      |
| `loichuc` | Lời chúc           |
| `ngay`    | Ngày tổ chức       |
| `gio`     | Giờ                |
| `diadiem` | Địa điểm (bấm mở Google Maps) |
| `ghichu`  | Ghi chú thêm       |

Ví dụ:
```
https://phanquochuyiuh.github.io/hpbd/?ten=Lan&tu=Huy&ngay=25/12&gio=19h00&diadiem=Nhà hàng ABC
```
Phần "Mời bạn đến chung vui" chỉ hiện khi có `ngay`, `gio`, `diadiem` hoặc `ghichu`.
Hoặc sửa giá trị mặc định trong `CONFIG` ở đầu thẻ `<script>` của `index.html`.

## Ảnh sau khi thổi nến
Mặc định không có ảnh. Muốn thêm: bỏ ảnh dọc tỉ lệ 4:5 (khoảng 640x800, ~100 KB) vào thư mục `img/`
rồi khai báo trong mục `photos` của `CONFIG`, ví dụ `{ src: 'img/anh1.jpg', cap: 'Chú thích' }`.
Lưu ý: repo đang public, ai cũng xem được ảnh.
