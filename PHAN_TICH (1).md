# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với 3 đơn mỗi trang, `7 // 3` bằng **2**, nhưng còn 1 đơn nên cần trang thứ 3.

| Số đơn | `n_orders // size` | Số trang đúng |
|---:|---:|---:|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên chỉ dùng phép tính số nguyên (với `size > 0`):

```python
(n_orders + size - 1) // size
```

Kiểm tra: `(6 + 3 - 1) // 3 = 2`, `(7 + 3 - 1) // 3 = 3`, `(0 + 3 - 1) // 3 = 0`.

## 2. `start` của trang 1 và công thức đúng

Trong mã hiện tại, `start = page * size`, nên trang 1 tính `start = 1 * 3 = 3`. Trong `newest_first`, đơn mới nhất ở vị trí **0**, vì vậy lát cắt bắt đầu ở vị trí 3 đã bỏ qua ba đơn mới nhất. Nếu dùng danh sách đảo, công thức start đúng là `(page - 1) * size`.

Trong `orders` gốc (xếp từ cũ đến mới), chỉ số của đơn mới nhất trên trang `page` là:

```python
len(orders) - 1 - (page - 1) * size
```

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Với trang 0, `start = 0`, nên lát cắt lấy ba đơn đầu tiên của `newest_first` — tức ba đơn mới nhất. Cần kiểm tra trang hợp lệ trước khi lấy đơn: nếu `page < 1` hoặc `page > total_pages(len(orders), size)` thì trả về list rỗng.

## 4. Bộ nhớ phụ của `orders[::-1]`

`orders[::-1]` tạo một list mới gồm **50.000 phần tử** nếu khách có 50.000 đơn. Lát cắt kết quả tạo thêm tối đa `min(n, size)` phần tử. Do đó thời gian và bộ nhớ phụ của mã cũ là **O(n + min(n, size))**, rút gọn thành **O(n)**.

## 5. Vị trí đơn mới nhất của trang `page`; chạy tay trang 2

Đơn mới nhất của trang `page` có chỉ số `len(orders) - 1 - (page - 1) * size` trong `orders`. Với 7 đơn và 3 đơn mỗi trang, trang 2 bắt đầu tại chỉ số `7 - 1 - (2 - 1) * 3 = 3`. Đọc lùi từ chỉ số đó:

| Lượt | `i` | Đơn thêm vào kết quả |
|---:|---:|---|
| 1 | 3 | `DH8004` |
| 2 | 2 | `DH8003` |
| 3 | 1 | `DH8002` |

Kết quả là `['DH8004', 'DH8003', 'DH8002']`. Cách làm này chỉ tạo list kết quả, không sao chép hay sửa `orders`.

## 6. Bảng độ phức tạp

Gọi `n` là tổng số đơn và `size` là số đơn tối đa trên một trang.

| `get_page` | Thời gian | Bộ nhớ phụ |
|---|---:|---:|
| Trước khi sửa | O(n + min(n, size)) = O(n) | O(n + min(n, size)) = O(n) |
| Sau khi sửa | O(min(n, size)) | O(min(n, size)) |
