# Bài N3 – Lịch thi đấu ngày hội thể thao khu phố

## Các quy tắc CSS

| Bộ chọn | Số phần tử khớp trên trang | Vì sao không dùng bộ chọn rộng hơn? |
|---|---:|---|
| `h1, h2` | 4 (1 `h1` và 3 `h2`) | Không dùng bộ chọn rộng hơn như `*` hoặc `body`, vì sẽ áp dụng phông chữ và màu tiêu đề cho cả những phần tử không phải tiêu đề. |
| `.schedule > li` | 4 | Không dùng `li` hoặc `ul li`, vì sẽ làm thay đổi cả các mục trong danh sách giải thưởng và lưu ý; dấu `>` giới hạn đúng các mốc giờ cấp 1 của lịch. |
| `.schedule > li > ul > li` | 4 | Không dùng `li li` hoặc `ul li`, vì có thể tác động đến các danh sách lồng nhau khác; bộ chọn này chỉ nhắm đến các trận cấp 2 trong danh sách `.schedule`. |

## Kiểm tra kiểu chữ

- `7 giờ 30: Kéo co`: `font-weight: 700`, `color: rgb(27, 79, 114)`.
- `Tổ 1 gặp Tổ 2`: `font-weight: 400`, `color: rgb(61, 61, 61)`.
- `Đội nhất kéo co: một thùng nước ngọt.`: giữ mặc định `font-weight: 400`, `color: rgb(0, 0, 0)`.

Không sửa HTML và không sử dụng bộ chọn `id`. Hai danh sách Giải thưởng và Lưu ý được giữ nguyên.
