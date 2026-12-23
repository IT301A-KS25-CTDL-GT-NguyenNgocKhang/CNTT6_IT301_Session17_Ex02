# Phân tích lỗi: xếp giá vé bằng Merge sort

## 1. Cây chia của mã hiện tại

```text
[290, 250, 310, 250, 275, 330, 265] (len=7, mid=3)
├── trái: [290, 250, 310] (len=3, mid=1)
│   ├── trái: [290] (len=1, trường hợp cơ sở)
│   └── phải: [310] (len=1, trường hợp cơ sở)
│   Phần tử bị bỏ: 250 ở chỉ số 1
└── phải: [275, 330, 265] (len=3, mid=1)
    ├── trái: [275] (len=1, trường hợp cơ sở)
    └── phải: [265] (len=1, trường hợp cơ sở)
    Phần tử bị bỏ: 330 ở chỉ số 1

Ở lần chia đầu, phần tử 250 tại chỉ số 3 của list gốc cũng bị bỏ.
```

## 2. Lỗi làm mất phần tử

Dòng gây mất phần tử là `right = merge_sort(a[mid + 1:])`. Nó bỏ qua phần tử tại chỉ số `mid`, nên trái với bước B3: nửa phải phải bắt đầu từ `mid` để hai nửa chứa đủ mọi phần tử của list ban đầu.

Với list kịch bản, lần chia đầu mất 250 tại chỉ số 3. Khi chia tiếp hai list con có 3 phần tử, lần lượt mất 250 và 330. Vì vậy kết quả chỉ còn `[265, 275, 290, 310]`.

List một phần tử không bị ảnh hưởng bởi lỗi này vì điều kiện cơ sở `len(a) == 1` trả về ngay, không thực hiện phép chia và không gọi nửa phải.

## 3. Lỗi với tuyến chưa mở bán

Với `merge_sort([])`, điều kiện `len(a) == 1` sai, nên hàm tiếp tục gọi đệ quy trên hai list rỗng:

| Lần gọi | len(a) | mid | Nửa trái | Nửa phải |
|---|---:|---:|---|---|
| 1 | 0 | 0 | `a[:0] = []` | `a[1:] = []` |
| 2 | 0 | 0 | `a[:0] = []` | `a[1:] = []` |
| 3 | 0 | 0 | `a[:0] = []` | `a[1:] = []` |

Câu hỏi kiểm tra đệ quy “mỗi lời gọi có tiến gần về trường hợp cơ sở không?” có câu trả lời **không**, vì list rỗng tiếp tục tạo ra list rỗng.

## 4. Đầu vào khác gọi đệ quy mãi

List có hai phần tử cũng gây đệ quy mãi. Với `a = [x, y]`, `mid = 1`, nửa trái là `[x]`, nhưng nửa phải `a[mid + 1:] = a[2:]` là `[]`. Hàm gọi lại chính nó với list rỗng và không dừng.

## 5. Cây chia và các lần trộn sau khi sửa

```text
[290, 250, 310, 250, 275, 330, 265]
├── trái: [290, 250, 310]
│   ├── trái: [290]
│   └── phải: [250, 310]
│       ├── trái: [250]
│       └── phải: [310]
└── phải: [250, 275, 330, 265]
    ├── trái: [250, 275]
    │   ├── trái: [250]
    │   └── phải: [275]
    └── phải: [330, 265]
        ├── trái: [330]
        └── phải: [265]
```

Các lần trộn theo thứ tự thực hiện:

| Lần trộn | Hai list đầu vào | Kết quả | Số phép so sánh |
|---|---|---|---:|
| 1 | `[250]`, `[310]` | `[250, 310]` | 1 |
| 2 | `[290]`, `[250, 310]` | `[250, 290, 310]` | 2 |
| 3 | `[250]`, `[275]` | `[250, 275]` | 1 |
| 4 | `[330]`, `[265]` | `[265, 330]` | 1 |
| 5 | `[250, 275]`, `[265, 330]` | `[250, 265, 275, 330]` | 3 |
| 6 | `[250, 290, 310]`, `[250, 265, 275, 330]` | `[250, 250, 265, 275, 290, 310, 330]` | 6 |

Tổng số phép so sánh là `1 + 2 + 1 + 1 + 3 + 6 = 14`.

## 6. Vì sao trả a[:]

`a[:]` tạo một list mới có cùng phần tử, còn `a` trả về chính đối tượng ban đầu. Nhờ vậy kết quả không dùng chung list với dữ liệu đầu vào, kể cả khi list chỉ có một phần tử.

```python
original = [300]
copy_result = original[:]
same_result = original
copy_result.append(100)
same_result.append(200)
print(original)
print(copy_result)
```

Kết quả:

```text
[300, 200]
[300, 100]
```

`copy_result` không làm đổi `original`; `same_result` là cùng list nên thao tác append làm list ban đầu thay đổi.

## 7. Độ sâu đệ quy

Mỗi lần chia, kích thước list lớn nhất ở nhánh sâu nhất giảm còn khoảng một nửa. Số cạnh từ lời gọi đầu đến trường hợp cơ sở là `ceil(log2(n))`; số lời gọi đang nằm trên ngăn xếp ở nhánh sâu nhất là `ceil(log2(n)) + 1`.

- Với `n = 7`: `ceil(log2(7)) = 3`, độ sâu là 3 cạnh (4 lời gọi).
- Với `n = 4.000`: `ceil(log2(4000)) = 12`, độ sâu là 12 cạnh (13 lời gọi).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `[]` | `[]` |
| `[300]` | `[300]` | `[300]` |
| `[20, 10]` | `[10, 20]` | `[10, 20]` |
| `[4, 2, 2, 3]` | `[2, 2, 3, 4]` | `[2, 2, 3, 4]` |
