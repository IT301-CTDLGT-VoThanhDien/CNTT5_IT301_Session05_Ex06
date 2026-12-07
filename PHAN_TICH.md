# Phân tích lỗi chèn điểm dừng vào lộ trình

## 1. Chạy tay lần chèn “Chợ Lớn” với mã ban đầu

Trước khi gọi `insert(1, "Chợ Lớn")`, `_size = 3`, `_capacity = 4` và `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`.

| Vòng (`j`) | Lệnh gán | `_data` sau vòng |
|---:|---|---|
| 1 | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", None]` |
| 2 | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"]` |

Vòng `j = 1` ghi đè “Sân bay” ở ô 2 trước khi điểm này được dịch. Vòng `j = 2` đọc “Bến Thành” từ chính ô vừa bị ghi đè. Sau khi ghi “Chợ Lớn” vào ô 1, lộ trình thành `["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"]`.

## 2. Vòng dịch đúng chiều và kết quả chạy tay

Sau khi chuẩn hóa `index` và mở rộng mảng nếu đầy, dịch từ cuối về vị trí chèn.

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

| Vòng (`j`) | Lệnh gán | `_data` sau vòng |
|---:|---|---|
| 3 | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Sân bay", "Sân bay"]` |
| 2 | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"]` |

Sau đó ghi “Chợ Lớn” vào ô 1 và tăng `_size` lên 4. Lộ trình thu được là `["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]`. Hai vòng lặp dịch đúng hai tham chiếu, nên `moves = 2`.

## 3. Nguyên nhân của `IndexError` ở lần chèn thứ hai

Sau lần chèn đầu, `_size = _capacity = 4`. Mảng đã đầy và các chỉ số hợp lệ trên vùng lưu trữ là từ 0 đến 3. Mã ban đầu thiếu bước mở rộng mảng. Khi vòng dịch của `insert(-1, "Quận 3")` đến `j = 3`, lệnh `_data[4] = _data[3]` gây `IndexError`. Cần tăng sức chứa từ 4 lên 8 trước khi dịch.

## 4. Cách xử lý chỉ số âm

Mã ban đầu giữ nguyên `index = -1`. Vòng dịch bắt đầu ở `j = -1`, nên lệnh đầu tiên chép `_data[-1]` (ô vật lý cuối cùng) vào `_data[0]`. Với `index = -99`, vòng lặp cũng bắt đầu từ chính chỉ số đó và việc đọc `_data[-99]` gây `IndexError` trên vùng lưu trữ có 4 ô.

Theo đặc tả, cộng chỉ số âm với `_size` rồi chặn dưới tại 0. Khi có 4 điểm, `-1` thành `4 - 1 = 3`, tức chèn trước điểm cuối. `-99` cho `4 - 99 = -95`, nên chèn ở chỉ số 0.

## 5. Số tham chiếu dịch và độ phức tạp

Với `n` điểm dừng và chỉ số chèn đã chuẩn hóa là `i`, vòng dịch thực hiện `n - i` lần gán.

| Chỉ số chèn khi có 6 điểm | Số tham chiếu dịch |
|---|---:|
| 0 | 6 |
| 2 | 4 |
| `len(route)` (6) | 0 |

- **Trường hợp xấu nhất mất `O(n)` thời gian.** Chèn đầu dịch cả `n` tham chiếu. Nếu mảng đầy, mở rộng còn chép thêm `n` tham chiếu vào vùng lưu trữ mới.
- **Trường hợp tốt nhất mất `O(1)` thời gian.** Chèn cuối khi còn ô trống thực hiện một lần ghi và cập nhật kích thước. Chèn cuối khi mảng đầy vẫn tốn `O(n)` do mở rộng, dù số tham chiếu dịch là 0.

## 6. Bộ dữ liệu thử

Mỗi dòng bắt đầu bằng một lộ trình mới. Các điểm ban đầu được thêm bằng `append`.

| Trường hợp | Dữ liệu và thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| Lộ trình rỗng | `[]`, gọi `insert(0, "A")` | `["A"]`, dịch 0 tham chiếu | Khớp |
| Mảng đầy | `["A", "B"]`, gọi `insert(0, "X")` | `["X", "A", "B"]`, sức chứa tăng từ 2 lên 4, dịch 2 tham chiếu | Khớp |
| Chỉ số âm | `["A", "B", "C"]`, gọi `insert(-1, "X")` | `["A", "B", "X", "C"]`, dịch 1 tham chiếu | Khớp |
| Chỉ số vượt biên | `["A", "B", "C"]`, lần lượt gọi `insert(-99, "X")` và `insert(99, "Y")` | `["X", "A", "B", "C"]` sau lần đầu, `["X", "A", "B", "C", "Y"]` sau lần hai. Hai lần lần lượt dịch 3 và 0 tham chiếu. | Khớp |
