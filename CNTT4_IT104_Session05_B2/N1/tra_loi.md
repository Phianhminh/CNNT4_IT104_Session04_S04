# N1 – Dọn CSS cho trang nhóm yoga Sen Sớm

## Bảng chuyển đổi màu

| Phần tử | Kiểu tính toán bản cũ | Mã HEX đã viết | Kiểu tính toán bản mới |
|---|---|---|---|
| `body` – chữ | `color: rgb(51, 51, 51)` | `#333333` | `color: rgb(51, 51, 51)` |
| `body` – nền | `background-color: rgb(250, 248, 240)` | `#faf8f0` | `background-color: rgb(250, 248, 240)` |
| `h1` | `color: rgb(27, 94, 32)` | `#1b5e20` | `color: rgb(27, 94, 32)` |
| `h2` | `color: rgb(39, 104, 71)` (từ `hsl(150, 45%, 28%)`) | `#276847` | `color: rgb(39, 104, 71)` |
| `strong` | `color: rgb(139, 0, 0)` (từ `darkred`) | `#8b0000` | `color: rgb(139, 0, 0)` |
| `blockquote` – nền | `rgba(27, 94, 32, 0.08)` | Giữ `rgba(27, 94, 32, 0.08)` | `rgba(27, 94, 32, 0.08)` |
| `footer` | `color: rgb(128, 128, 128)` (từ `gray`) | `#666666` | `color: rgb(102, 102, 102)` |

## Màu chân trang

Chọn màu `#666666`. Tỷ lệ tương phản với nền trang `#faf8f0` là **5.40 : 1**, đạt yêu cầu tối thiểu **4,5 : 1**.

## Các thay đổi cấu trúc

- Chuyển toàn bộ CSS sang `css/style.css`.
- Liên kết tệp CSS ngoài bằng thẻ `<link rel="stylesheet" href="css/style.css">`.
- Xóa thẻ `<style>` và thuộc tính CSS nội tuyến khỏi HTML.
- Giữ nguyên nội dung, bố cục và các màu cũ; chỉ đổi màu chữ chân trang để dễ đọc hơn.
- Các màu được viết bằng HEX chữ thường, ngoại trừ nền câu trích vẫn giữ `rgba()` theo yêu cầu.
