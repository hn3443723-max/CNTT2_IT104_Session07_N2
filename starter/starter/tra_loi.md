| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
|---|---|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 27 px, 27 px |
| Chiều cao tính đến viền | 174 px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

- Nếu bỏ quy tắc `box-sizing` (về `content-box`), thẻ rộng:
Thẻ sẽ rộng **367 px** tính đến viền. Ở chế độ `content-box`, `width: 20rem` (320 px) chỉ là bề rộng vùng nội dung, nên trình duyệt cộng thêm `padding` trái/phải (`20 px + 20 px`) và `border` trái/phải (`6 px + 1 px`), dẫn đến rộng hơn bản vẽ và làm lệch kích thước.

- Ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px vì: `width` đặt cố định bằng `20rem` (ăn theo cỡ chữ gốc của trình duyệt) và đề không dùng `max-width`. Khi chuyển Chrome sang Cỡ chữ Lớn (mặc định `20 px` thay vì `16 px`), `20rem` thành `400 px`, vượt quá `390 px` của khung điện thoại.