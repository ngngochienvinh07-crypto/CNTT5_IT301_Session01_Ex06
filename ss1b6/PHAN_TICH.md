# Phân tích lỗi - Bài 6

## 1. Kiểu dữ liệu của phép chia và công thức chia đôi làm tròn lên
- Phép `batch / 2` trong Python trả về kiểu số thực (`float`), làm số đơn bị lẻ (ví dụ `312.5`) nên không thể in phiếu đóng gói.
- Biểu thức chia đôi làm tròn lên chỉ dùng số nguyên để lô lẻ không mất đơn: `(batch + 1) // 2`.
- Kiểm tra với 625 đơn: `(625 + 1) // 2 = 626 // 2 = 313` (nửa lớn hơn nhận 313 đơn, nửa còn lại nhận 312 đơn, tổng đủ 625 đơn).

## 2. Chạy tay với 1.000 đơn, sức chứa 500
Bảng chạy tay điều kiện `batch >= capacity` qua từng lượt:

| Lượt | `batch` đầu lượt | Điều kiện `batch >= 500` | `batch` sau khi chia | `splits` |
| --- | --- | --- | --- | --- |
| 1 | 1000 | Đúng (1000 >= 500) | 500 | 1 |
| 2 | 500 | Đúng (500 >= 500) | 250 | 2 |
| 3 | 250 | Sai (250 >= 500) | Dừng vòng lặp | 2 |

- **Lý do bị chia thêm một lần:** Ở lượt 2, `batch` đã giảm xuống bằng 500 (đạt yêu cầu tối đa `capacity` đơn), nhưng điều kiện `batch >= capacity` dùng dấu `>=` nên vẫn cho phép chia tiếp một lần nữa.
- **Cách sửa điều kiện:** Đổi thành `while batch > capacity:`.

## 3. Trường hợp `capacity = 0`
Bảng vài lượt đầu của `batch` với `n_orders = 100` và `capacity = 0`:

| Lượt | `batch` (dùng phép `/`) | `batch` (dùng phép `//`) | Điều kiện `batch >= 0` |
| --- | --- | --- | --- |
| 0 | 100 | 100 | Đúng |
| 1 | 50.0 | 50 | Đúng |
| 2 | 25.0 | 25 | Đúng |
| 3 | 12.5 | 12 | Đúng |
| 4 | 6.25 | 6 | Đúng |
| 5 | 3.125 | 3 | Đúng |
| 6 | 1.5625 | 1 | Đúng |
| 7 | 0.78125 | 0 | Đúng |
| 8 | 0.390625 | 0 | Đúng |

- **Lý do vòng lặp không bao giờ dừng:**
  - Nếu dùng phép `/`: `batch` giảm dần về gần 0 nhưng luôn lớn hơn 0, nên `batch >= 0` luôn đúng.
  - Nếu dùng phép `//`: `batch` giảm về 0 và giữ nguyên ở mức 0, điều kiện `0 >= 0` vẫn luôn đúng.
- **Cần kiểm tra trước vòng lặp:** Kiểm tra `if capacity <= 0:` thì trả về `None` ngay đầu hàm trước khi vào vòng lặp.

## 4. Bảng số lần chia đôi theo `n` (sức chứa 500)

| Số đơn (`n`) | Số lần chia đôi (`splits`) |
| --- | --- |
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

- Khi `n` tăng lên 10 lần, số lần chia đôi tăng thêm khoảng **3 đến 4 lần** (do 2^3 = 8 và 2^4 = 16).

## 5. Giải thích độ phức tạp `O(log n)`
- Big-O của hàm là `O(log n)` chứ không phải `O(n)` vì sau mỗi vòng lặp, số đơn `batch` giảm đi một nửa chứ không giảm đi 1 đơn vị. Số lần lặp tỉ lệ với số mũ cơ số 2 của `n`.
- Tài liệu không cần ghi cơ số của `log` vì các hàm logarit khác cơ số chỉ khác nhau một hằng số nhân (theo công thức đổi cơ số `log_a(n) = log_b(n) / log_b(a)`), mà trong Big-O ta bỏ qua mọi hằng số nhân nên đều viết chung là `O(log n)`.

## 6. Ước lượng và kiểm chứng với 8.000.000 đơn
- **Ước lượng:** `8.000.000 = 1.000.000 * 8 = 1.000.000 * 2^3`. Với 1.000.000 đơn mất 11 lần chia, nhân thêm 2^3 nghĩa là cần chia đôi thêm 3 lần nữa, ước lượng mất **14 lần** chia.
- **Kiểm chứng:** Chạy `split_batches(8000000, 500)` thu được kết quả `(14, 489)`, đúng 14 lần chia như ước lượng.