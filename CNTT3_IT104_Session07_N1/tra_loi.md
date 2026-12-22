| Đo | Trước khi sửa | Sau khi sửa |
| :---: | :---: | :---: |
| Bề rộng `main` | 960 px | 351.35px |
| Bề rộng khung đặt lịch tính đến viền | 1012px | 351px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012( tràn bên phải 622) | 370.5px ( cách mép phải 19.5px) |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30px/30px | 30px/37.5px |

## Giải thích

1. **Vì sao khung đặt lịch rộng `100%` mà vẫn tràn?**
   Do mặc định `box-sizing: content-box`, `width: 100%` chỉ tính phần nội dung, còn `padding` (`24px × 2`) và `border` (`2px × 2`) bị cộng thêm ra ngoài (`960 + 48 + 4 = 1012px`) nên tràn. Thêm `box-sizing: border-box` sẽ gộp cả đệm và viền vào `100%`.

2. **Vì sao đệm, viền giữ `px` vẫn ổn khi chữ lớn?**
   Vì chỉ có chữ cần phóng to theo `rem` để dễ đọc; còn viền (`1px`, `2px`) và đệm giữ `px` để không bị dày/phình theo cỡ chữ làm chật chỗ hoặc gây tràn trên màn hình nhỏ.
