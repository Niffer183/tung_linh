# Thiệp cưới online

Mở `index.html` bằng trình duyệt là xem được ngay (nên xem ở chế độ điện thoại).

## 1. Sửa nội dung

Mở `index.html` bằng Notepad / VS Code, tìm khối `const CONFIG = { ... }` ở gần cuối file.
Tên cô dâu chú rể, ngày giờ, bố mẹ hai bên, địa điểm, link Google Maps, timeline, màu dress code,
tài khoản mừng cưới... đều nằm trong đó. Thứ trong tuần, lịch tháng và đồng hồ đếm ngược tự tính từ `weddingDate`.

## 2. Thêm ảnh

Bỏ ảnh vào thư mục `images/` với đúng các tên dưới đây (hoặc đổi tên trong CONFIG):

| File | Vị trí trên thiệp |
|---|---|
| `hero.jpg` | Ảnh lớn đầu trang (ảnh dọc) |
| `anh1.jpg`, `anh2.jpg` | Hai ảnh trong phong bì |
| `savedate.jpg` | Ảnh nền phần "Save the Date" |
| `chure.jpg`, `codau.jpg` | Ảnh chú rể / cô dâu |
| `anh3.jpg`, `anh4.jpg` | Hai ảnh phần "The Album" |
| `anh1.jpg` … `anh6.jpg` | Cuộn phim chạy ngang |
| `anh5.jpg` … `anh10.jpg` | Lưới ảnh (bấm để phóng to) |
| `timeline.jpg` | Ảnh nền phần Timeline |
| `qr-chure.jpg`, `qr-codau.jpg` | Mã QR chuyển khoản |
| `cover.jpg` | Ảnh hiện khi gửi link qua Zalo/Facebook |

Chỗ nào chưa có ảnh sẽ hiện nền hồng nhạt thay thế. Nên nén ảnh còn khoảng 200–400 KB mỗi tấm để thiệp tải nhanh.

## 3. Nhạc nền

Đặt file nhạc tên `music.mp3` cạnh `index.html`. Nhạc bật khi khách chạm mở thiệp, có nút bật/tắt góc phải.

## 4. Sổ lưu bút (tuỳ chọn)

Mặc định lời chúc chỉ lưu trên máy người gửi. Muốn nhận lời chúc của mọi người vào Google Sheet:

1. Tạo Google Sheet mới → **Tiện ích mở rộng → Apps Script**, dán đoạn code sau:

```js
function doGet() {
  const rows = SpreadsheetApp.getActiveSheet().getDataRange().getValues().slice(1);
  const data = rows.map(r => ({ name: r[1], message: r[2] }));
  return ContentService.createTextOutput(JSON.stringify(data)).setMimeType(ContentService.MimeType.JSON);
}
function doPost(e) {
  const d = JSON.parse(e.postData.contents);
  const sh = SpreadsheetApp.getActiveSheet();
  if (sh.getLastRow() === 0) sh.appendRow(["Thời gian", "Tên", "Lời chúc"]);
  sh.appendRow([new Date(), String(d.name).slice(0, 60), String(d.message).slice(0, 500)]);
  return ContentService.createTextOutput("ok");
}
```

2. **Triển khai → Tùy chọn triển khai mới → Ứng dụng web**, "Ai có quyền truy cập": **Bất kỳ ai**.
3. Copy URL nhận được, dán vào `guestbookUrl: "..."` trong CONFIG.

## 5. Đưa thiệp lên mạng

Kéo thả cả thư mục này lên **Netlify Drop** (app.netlify.com/drop), hoặc dùng GitHub Pages / Vercel, để có link gửi khách.
