# Phiếu kết quả kiểm

Họ tên: Văn Hữu Luân
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 157 (bạn có thể mở edge://version để điền số phiên bản thật trên máy)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng (`#ffffff`). Vì bộ chọn `.footer-col h2` gồm 1 lớp, 1 thẻ (`0-0-1-1`), có độ ưu tiên cao hơn `h2` trong nhóm `h1, h2, h3` gồm 0 lớp, 1 thẻ (`0-0-0-1`), nên `.footer-col h2` vẫn thắng bất kể vị trí viết trước hay sau. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa (`#1f5f8b`). Vì cả hai bộ chọn lúc này đều là `h2` (0 lớp, 1 thẻ, độ ưu tiên bằng nhau là `0-0-0-1`), nên quy tắc viết sau trong tệp CSS (`h1, h2, h3`) sẽ thắng. |
```[cite: 1, 4, 11]
