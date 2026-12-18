### Họ và tên: Nguyễn Ngọc Duy Anh
### Lớp: HCM-KS26-CNTT1

### 1. Bảng dự đoán
|Phần chữ| Dự đoán màu | Quy tắc thắng, điểm (nội tuyến, id, lớp, thẻ) | Đo được | Đúng/Sai |
|---|---|---|---|---|
|1. Liên kết "Lịch tuần này" | `#1d4e89` | `nav a`, (0, 0, 0, 2) | `rgb(29, 78, 137)` | Đúng |
|2. Bảng tin tuần 50 | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
|3. Lịch tuần này | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
|4. Thứ Ba: lớp dưỡng sinh lúc 6 giờ | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |
|5. Thứ Năm: họp tổ dân phố lúc 19 giờ 30 | `#a1341b` | `.note`, (0, 0, 1, 0) | `rgb(161, 52, 27)` | Đúng |
|6. Chủ nhật cắt điện từ 8 giờ đến 11 giờ | `#6a1b9a` | `#cat-dien`, (0, 1, 0, 0) | `rgb(106, 27, 154)` | Đúng |
|7. Chữ "sơ đồ lối vào" | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
|8. Liên hệ trực ban: phòng 1, tầng trệt | `#4a4a4a` | `element.style`, (1, 0, 0, 0) | `rgb(74, 74, 74)` | Đúng |
|9. Tin gấp | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |

### 2. Những chỗ hay dự đoán sai
**(Không có chỗ nào dự đoán sai)**

### 3. Khai báo trong tệp bị trình duyệt bỏ qua
- Dòng: `style.css` dòng 33, `color: #1f4e7;`
- Lý do: Mã HEX chỉ hợp lệ với 3, 4, 6, hoặc 8 chữ số, còn `1f4e7` chỉ có 5 chữ số. Nên trình duyệt bỏ qua khai báo này ngay khi đọc tệp, nên nó không tham gia việc so điểm.
- Ngăn Style: Chọn `h1` sẽ thấy quy tắc `h1 { color: #1f4e7; }` bị gạch ngang kèm biểu tượng cảnh báo (trỏ chuột vào sẽ hiện `Invalid property value`). Quy tắc `h1 h2 a` bên dưới không bị gạch và giữ màu chứ `#7a3b00`.
- Cách sửa: Thêm một chữ số bất kì cho đủ 6, ví dụ: `#1f4e7a`

### 4. Cách sửa ít dòng nhất
1. Trong `style.css` dòng 18, đổi color `#6a1b9a` thành `#a1341b`.
2. Trong `bang-tin.html` dòng 33, xoá  thuộc tính `style="color: #4a4a4a;"` ra khỏi thẻ `<p class="note">`.

**Vì sao đổi thứ tự các quy tắc không đủ:** Thứ tự chỉ là bước phân xử cuối cùng, khi 2 quy tắc bằng điểm nhau. Ở đây điểm đã khác nhau từ ở cột đầu:
- `#cat-dien` (cột id = 1) luôn thắng `.note` (cột id = 0), dù `.note` viết sau.
- `style=""` (cột inline = 1) thắng mọi quy tắc trong tệp CSS, dù đặt ở bất cứ đâu.