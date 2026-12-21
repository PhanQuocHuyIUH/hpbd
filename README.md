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
Ảnh nằm trong thư mục `img/` (đã cắt khung 4:5, nén ~100 KB, xoá thông tin vị trí/EXIF).
Đổi ảnh hoặc chú thích ở mục `photos` trong `CONFIG`.
