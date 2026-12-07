# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity: int` (`>= 1`) | Đối tượng `KitchenQueue` rỗng với `_data` cố định `capacity` ô `None` | `capacity <= 0`, số thực, chuỗi hoặc `bool`: báo `ValueError("Sức chứa phải là số nguyên dương")`. |
| `enqueue(code)` | `code: Any` (mã đơn, ví dụ `str`) | `True` (ghi đơn vào ô cuối theo vòng tròn) | Hàng đã đầy (`_size == capacity`): trả về `False`, hàng giữ nguyên. |
| `dequeue()` | Không có tham số | Mã đơn đứng đầu hàng; ô vừa lấy trong `_data` được xóa về `None` | Hàng rỗng (`_size == 0`): trả về `None`. |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có tham số | `peek()`: mã đơn đầu hàng; `size()`: số nguyên `0..capacity`; `is_full()`: `bool`; `to_list()`: `list` đơn từ đầu tới cuối | Khi hàng rỗng: `peek()` trả `None`, `size()` trả `0`, `is_full()` trả `False`, `to_list()` trả `[]`. |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Ngoài `_data = [None] * capacity`, cần lưu thêm 3 thuộc tính số nguyên (`O(1)` bộ nhớ):
- `_capacity`: sức chứa tối đa của hàng.
- `_head`: chỉ số ô hiện đang chứa đơn đứng đầu hàng (khởi tạo `0`).
- `_size`: số đơn hiện có trong hàng (khởi tạo `0`).

Minh họa vùng lưu trữ 3 ô (`capacity = 3`) qua từng bước của bẫy 2 (thêm đủ `A, B, C` -> lấy 2 đơn -> thêm `D, E`):

| Bước | `_data` | Đầu hàng (`_head`) | Số đơn (`_size`) |
|---|---|---|---|
| Khởi tạo `KitchenQueue(3)` | `[None, None, None]` | `0` (trống) | `0` |
| `enqueue("A")`, `enqueue("B")`, `enqueue("C")` | `['A', 'B', 'C']` | `0` (`'A'`) | `3` |
| `dequeue()` lần 1 -> trả `'A'` | `[None, 'B', 'C']` | `1` (`'B'`) | `2` |
| `dequeue()` lần 2 -> trả `'B'` | `[None, None, 'C']` | `2` (`'C'`) | `1` |
| `enqueue("D")` (ghi vào `(2 + 1) % 3 = 0`) | `['D', None, 'C']` | `2` (`'C'`) | `2` |
| `enqueue("E")` (ghi vào `(2 + 2) % 3 = 1`) | `['D', 'E', 'C']` | `2` (`'C'`) | `3` (`to_list() -> ['C', 'D', 'E']`) |

## 3. Công thức ô ghi và ô đầu hàng

- **Ô ghi đơn mới (`enqueue`):** `tail_idx = (_head + _size) % _capacity`, ghi `_data[tail_idx] = code` rồi tăng `_size += 1`.
- **Ô đầu hàng mới sau khi lấy (`dequeue`):** xóa `_data[_head] = None`, cập nhật `_head = (_head + 1) % _capacity` rồi giảm `_size -= 1`.
- **Cách quay về đầu vùng:** Phép chia lấy dư `% _capacity` giúp chỉ số cuộn tròn tự nhiên — khi chạm cuối mảng (`_capacity - 1`) và cộng thêm `1` thành `_capacity`, phép `% _capacity` trả ngay về `0` (tận dụng lại các ô trống ở đầu mảng mà không phải dồn phần tử).

## 4. So với list và pop(0)

- **Số tham chiếu phải dịch:** Với `list` và `pop(0)`, mỗi lần lấy đơn đầu tiên phải dịch toàn bộ các phần tử còn lại lên 1 ô. Nếu hàng 50 chỗ đang đầy khi lấy (còn 49 đơn phải dịch), lấy `200.000` đơn phải dịch **`200.000 × 49 = 9.800.000` tham chiếu** *(trong kịch bản chạy thử giữ 41 đơn rồi lấy 199.960 đơn cũng phải dịch `199.960 × 40 = 7.998.400` tham chiếu)*. Ngược lại, hàng chờ vòng `KitchenQueue` dịch **`0` tham chiếu**.
- **Nếu mở rộng tự động khi đầy (như mảng động) mà `_head != 0`:** Không được chép nguyên xi từng chỉ số cũ `_data[i]` sang vùng mới vì đoạn quay vòng ở đầu mảng sẽ nằm sai chỗ. Phải tạo mảng mới `new_data = [None] * new_capacity`, duyệt `offset` từ `0` đến `_size - 1` để chép "duỗi thẳng" theo đúng thứ tự hàng:
  `new_data[offset] = _data[(_head + offset) % old_capacity]`
  rồi đặt lại **`_head = 0`** và `_capacity = new_capacity`.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1 (Đầy & rỗng):** `q = KitchenQueue(2)`, thêm `A, B, C`, rồi lấy 3 lần | Thêm trả `[True, True, False]`; lấy trả `['A', 'B', None]`, `peek()` trả `None` | `[True, True, False]`, `['A', 'B', None]`, `None` |
| **Bẫy 2 (Cuộn vòng quanh):** `q = KitchenQueue(3)`, thêm `A, B, C`, lấy 2, thêm `D, E` | `_data == ['D', 'E', 'C']`, `to_list() == ['C', 'D', 'E']`, `is_full() == True` | `_data == ['D', 'E', 'C']`, `to_list() == ['C', 'D', 'E']`, `True` |
| **Bẫy 3 (Hàng 1 chỗ):** `q = KitchenQueue(1)`, lặp 5 lần: thêm `k`, thêm `99`, lấy | Mỗi lượt: thêm `k` trả `True`, thêm `99` trả `False`, lấy trả `k` | Khớp 100% cả 5 lượt |
| **Bẫy 4 (Xóa tham chiếu thừa):** `q = KitchenQueue(3)`, thêm `A`, `B` rồi lấy hết 2 lần | Mọi ô trong `q._data` đều là `[None, None, None]` | `[None, None, None]` |
| **Bẫy 5 (Hiệu năng 200.000 đơn):** Hàng 50 chỗ, thêm 200.000 đơn, hễ `size > 40` thì lấy 1 đơn | Xong `< 1s`; đã nấu `199960`, đang chờ `40`, đầu hàng `'GF199960'` | Xong `~0.09s`; đã nấu `199960`, chờ `40`, đầu hàng `'GF199960'` |
| **Bẫy sức chứa sai:** `KitchenQueue(0)`, `KitchenQueue(-3)`, `KitchenQueue(2.5)`, `KitchenQueue("3")` | Đều báo `ValueError("Sức chứa phải là số nguyên dương")` | Đều báo đúng `ValueError` |

## 6. Độ phức tạp

*(Toàn bộ đối tượng `KitchenQueue` cấp sẵn vùng nhớ cố định `O(capacity)` ngay lúc khởi tạo; cột "Bộ nhớ phụ" bên dưới là bộ nhớ phát sinh thêm ở mỗi lần gọi phương thức)*

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `enqueue(code)` | `O(1)` | `O(1)` |
| `dequeue()` | `O(1)` | `O(1)` |
| `peek()` | `O(1)` | `O(1)` |
| `size()` | `O(1)` | `O(1)` |
| `is_full()` | `O(1)` | `O(1)` |
| `to_list()` | `O(size)` (tối đa `O(capacity)`) | `O(size)` (list kết quả trả về, tối đa `O(capacity)`) |
