# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | `orders`: `list[tuple[str, str]]` (danh sách các bộ `(mã, trạng thái)`) | `int`: số đơn đã hủy bị xóa; `orders` bị sửa tại chỗ chỉ còn đơn chưa hủy theo đúng thứ tự cũ. | - Đơn hủy liền nhau: xóa hết, không bỏ sót.<br>- Không có đơn hủy hoặc list rỗng `[]`: trả `0`, list giữ nguyên.<br>- Toàn bộ đều hủy: trả `len(orders)`, list thành `[]`.<br>- Tham chiếu list gốc giữ nguyên (`same is orders` là `True`).<br>- 200.000 đơn: chạy xong < 1 giây. |
| `keep_last` | `orders`: `list[Any]`, `k`: `int` | `int`: số đơn cũ bị bỏ (`len(orders) - k`); `orders` bị sửa tại chỗ chỉ giữ `k` đơn cuối theo đúng thứ tự. | - `k >= len(orders)`: trả `0`, list giữ nguyên.<br>- `k <= 0` (bằng 0 hoặc âm): trả `len(orders)`, list thành `[]`.<br>- List rỗng `[]`: trả `0`, list giữ nguyên `[]`.<br>- Tham chiếu list gốc giữ nguyên (`same is orders` là `True`). |
| `cleanup_message` | `orders`: `list[tuple[str, str]]`, `k`: `int` | `str`: `"Đã xóa {x} đơn hủy, bỏ {y} đơn cũ, còn {z} đơn."` với `x`, `y`, `z` tương ứng là số đơn hủy đã xóa, số đơn cũ đã bỏ và số đơn còn lại; `orders` bị sửa tại chỗ. | Phối hợp đúng mọi bẫy của `remove_cancelled` và `keep_last`, ví dụ với 200.000 đơn (`k = 1000`): `"Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn."`. |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

Xét bản cũ duyệt trực tiếp trên list và gọi `orders.remove(order)`:

```python
for order in orders:
    if is_cancelled(order[1]):
        orders.remove(order)
```

Chạy tay trên ví dụ 7 đơn:
`[GF1(DONE), GF2(CANCELLED), GF3( cancelled ), GF4(DONE), GF5(PENDING), GF6(Cancelled), GF7(DONE)]`

- **Bước 1** (con trỏ duyệt `i = 0`): đọc `GF1` (`DONE`) → bỏ qua.
- **Bước 2** (`i = 1`): đọc `GF2` (`CANCELLED`) → gọi `orders.remove(GF2)`. `remove` xóa phần tử ở vị trí 1 và **dịch 5 tham chiếu** (`GF3, GF4, GF5, GF6, GF7`) sang trái 1 ô. List lúc này dài 6: `[GF1, GF3, GF4, GF5, GF6, GF7]`.
- **Bước 3** (`i = 2`): vòng `for` tăng chỉ số nội bộ lên 2, đọc `orders[2]` là `GF4` (`DONE`). **Đơn `GF3` (vừa bị dồn về vị trí 1) bị nhảy cóc và bỏ sót hoàn toàn!**
- **Bước 4** (`i = 3`): đọc `GF5` (`PENDING`) → bỏ qua.
- **Bước 5** (`i = 4`): đọc `GF6` (`Cancelled`) → gọi `orders.remove(GF6)`. `remove` xóa vị trí 4 và **dịch 1 tham chiếu** (`GF7`) sang trái 1 ô. List còn `[GF1, GF3, GF4, GF5, GF7]`.
- **Bước 6** (`i = 5`): vượt độ dài list (5) → kết thúc.

**Kết luận về bản cũ:**
- **Bỏ sót đơn hủy liền nhau:** khi xóa phần tử ở vị trí `i`, phần tử kế tiếp ở `i + 1` dồn về `i`, nhưng vòng `for` lại tiến sang `i + 1` ở lượt kế tiếp nên bỏ qua phần tử vừa dồn về.
- **Số tham chiếu phải dịch:** riêng ví dụ nhỏ 7 đơn đã phải dịch `5 + 1 = 6` tham chiếu (chưa kể mỗi lần `remove` còn phải quét tuyến tính từ đầu list để tìm giá trị). Tổng quát với $n$ đơn có $m$ đơn hủy phân bố đều, mỗi lần `remove` dịch trung bình $O(n)$ phần tử → tổng số thao tác dịch là $O(m \cdot n) = O(n^2)$. Với 200.000 đơn (~66.667 đơn hủy), số lần dịch lên tới hàng tỷ thao tác, không thể chạy xong trong 1 giây.

## 3. Cách dọn một lượt; chạy tay ví dụ

**Ý tưởng (hai chỉ số đọc / ghi tại chỗ):**
- Dùng `read_idx` (chỉ số đọc, chạy từ `0` đến `n - 1`) để duyệt mỗi đơn đúng một lần.
- Dùng `write_idx` (chỉ số ghi, khởi tạo bằng `0`) để đánh dấu vị trí kế tiếp sẽ ghi đơn hợp lệ.
- Với mỗi `read_idx`:
  - Nếu `orders[read_idx]` **không** bị hủy: gán `orders[write_idx] = orders[read_idx]` rồi tăng `write_idx += 1`.
  - Nếu đã hủy: bỏ qua, không tăng `write_idx`.
- Kết thúc vòng lặp: mọi đơn hợp lệ đã nằm gọn theo đúng thứ tự trong `orders[0:write_idx]`. Số đơn đã xóa là `len(orders) - write_idx`.
- Xử lý phần thừa ở đuôi: gọi `del orders[write_idx:]` để cắt bỏ các phần tử thừa tại chỗ.

**Chạy tay trên ví dụ** `[GF1(D), GF2(C), GF3(C), GF4(D), GF5(P), GF6(C), GF7(D)]` *(D=DONE, C=CANCELLED, P=PENDING)*:

| Bước | Chỉ số đọc (`read_idx`) | Chỉ số ghi (`write_idx` sau bước) | List (trạng thái mảng) |
|---|---|---|---|
| Khởi tạo | - | 0 | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 1 | 0 (`GF1`, giữ) | 1 | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 2 | 1 (`GF2`, hủy) | 1 | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 3 | 2 (`GF3`, hủy) | 1 | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 4 | 3 (`GF4`, giữ) | 2 | `[GF1, GF4, GF3, GF4, GF5, GF6, GF7]` |
| 5 | 4 (`GF5`, giữ) | 3 | `[GF1, GF4, GF5, GF4, GF5, GF6, GF7]` |
| 6 | 5 (`GF6`, hủy) | 3 | `[GF1, GF4, GF5, GF4, GF5, GF6, GF7]` |
| 7 | 6 (`GF7`, giữ) | 4 | `[GF1, GF4, GF5, GF7, GF5, GF6, GF7]` |
| Cắt đuôi | `del orders[4:]` | 4 | `[GF1, GF4, GF5, GF7]` (trả về `7 - 4 = 3`) |

**Phản biện đề xuất `orders = [o for o in orders if not is_cancelled(o[1])]`:**
- Cách này **không** đáp ứng yêu cầu sửa tại chỗ.
- Trong Python, phép gán `orders = [...]` chỉ tạo ra một **list mới** trong bộ nhớ rồi gắn lại biến cục bộ `orders` bên trong hàm vào list mới đó. Biến giữ list ban đầu ở bên ngoài (màn hình và bộ đếm doanh thu) vẫn trỏ tới list cũ chưa hề thay đổi.
- Kiểm chứng bằng `is`:

```python
def bad_remove(orders):
    new_list = [o for o in orders if not is_cancelled(o[1])]
    same_object = (orders is new_list)  # False — đã tạo list mới
    orders = new_list                   # Chỉ đổi biến cục bộ, list ngoài không đổi

ds = [("GF1", "DONE"), ("GF2", "CANCELLED")]
same = ds
bad_remove(ds)
print(same is ds, ds)  # True [('GF1', 'DONE'), ('GF2', 'CANCELLED')] -> list gốc không bị dọn!
```

*(Lưu ý: ngay cả khi viết `orders[:] = [...]` để sửa tại chỗ thì vẫn phải cấp phát một list tạm kích thước $O(n)$, tốn bộ nhớ phụ $O(n)$ thay vì $O(1)$ như cách hai con trỏ.)*

**Chi phí của lệnh cắt đuôi `del orders[write_idx:]`:**
- Vì cắt đoạn ở **cuối** list nên không có phần tử nào đứng sau cần dịch chuyển. Python chỉ giảm bộ đếm tham chiếu (refcount) của $m = n - \text{write\_idx}$ phần tử ở đuôi và cập nhật lại kích thước list, tốn $O(m)$ thao tác (với $m \le n$).
- Vòng lặp duyệt trước đó tốn $O(n)$, nên tổng thời gian là $O(n + m) = O(n)$ — **không làm thay đổi Big-O** của cả hàm.

## 4. `keep_last` có ghi đè không

Trong `keep_last(orders, k)`, khi $0 < k < n$, ta tính `start = n - k` (do $k < n$ nên luôn có `start >= 1 > 0`) rồi duyệt `i` **tăng dần** từ `0` đến `k - 1`:

```python
for i in range(k):
    orders[i] = orders[start + i]
del orders[k:]
```

**Kết luận: Không bao giờ bị ghi đè đơn chưa kịp dời.**

**Giải thích:**
- Tại mọi bước `i`, vị trí ghi là `i` và vị trí đọc là `start + i`. Vì `start > 0`, luôn có `i < start + i` — tức là luôn ghi về **bên trái** vị trí đang đọc.
- Khi $k \le n / 2$, vùng đích `[0, k - 1]` và vùng nguồn `[start, n - 1]` hoàn toàn rời nhau, hiển nhiên không ghi đè.
- Khi $k > n / 2$, hai vùng giao nhau trên đoạn `[start, k - 1]`. Tuy nhiên khi vòng lặp tiến đến một chỉ số `i` nằm trong vùng giao (`i >= start`), phần tử gốc tại `orders[i]` đã được đọc và sao chép sang `orders[i - start]` ở bước trước đó (vì `i - start < i`). Do vậy việc ghi đè lên `orders[i]` là hoàn toàn an toàn.

## 5. Bộ dữ liệu thử

| STT | Dữ liệu (và bẫy kiểm tra) | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|
| 1 | `ORDERS` 7 đơn có `GF2`, `GF3` hủy liền nhau, `GF6` hủy → `remove_cancelled(o)` (Bẫy 1) | Trả `3`, còn `[('GF1','DONE'), ('GF4','DONE'), ('GF5','PENDING'), ('GF7','DONE')]` | Đúng: `3`, còn `['GF1', 'GF4', 'GF5', 'GF7']` |
| 2 | `[("A", "DONE")]`, `[("A", "CANCELLED"), ("B", "cancelled")]`, `[]` → `remove_cancelled(o)` (Bẫy 2) | Lần lượt trả `0` (`[('A','DONE')]`), `2` (`[]`), `0` (`[]`) | Đúng cả 3 trường hợp |
| 3 | `[1, 2, 3]` với `k = 5, 3, 1, 0`; `[1, 2]` với `k = -4` → `keep_last(o, k)` (Bẫy 3) | Lần lượt trả `0` (`[1,2,3]`), `0` (`[1,2,3]`), `2` (`[3]`), `1` (`[]`), `2` (`[]`) | Đúng cả 5 trường hợp |
| 4 | `same = o`; gọi `remove_cancelled(o)` rồi `keep_last(o, 2)` trên `ORDERS` (Bẫy 4) | `same is o` là `True`, `o` còn `['GF5', 'GF7']` | Đúng: `same is o` là `True`, `['GF5', 'GF7']` |
| 5 | `cleanup_message(list(ORDERS), 3)` (Kiểm tra ghép 2 bước & định dạng) | `"Đã xóa 3 đơn hủy, bỏ 1 đơn cũ, còn 3 đơn."` | Đúng: `"Đã xóa 3 đơn hủy, bỏ 1 đơn cũ, còn 3 đơn."` |
| 6 | 200.000 đơn (`k % 3 == 0` là `CANCELLED`), `cleanup_message(big, 1000)` (Bẫy 5) | `"Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn."`, đầu `GF198500`, cuối `GF199999`, chạy < 1s | Đúng (chạy < 0.1s, pass `test_200000_don`) |

## 6. Độ phức tạp

Gọi $n$ là số đơn ban đầu trong `orders`, $k$ là số đơn cần giữ lại (với $0 \le k \le n$):

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ (duyệt + `remove`) | $O(n^2)$ trong trường hợp xấu nhất (mỗi lần `remove` tìm và dịch $O(n)$ phần tử, lặp tối đa $O(n)$ lần) | $O(1)$ |
| `remove_cancelled` | $O(n)$ (duyệt một lượt $n$ phần tử + cắt đuôi tối đa $n$ phần tử) | $O(1)$ |
| `keep_last` | $O(n)$ trong trường hợp xấu nhất (dời $k$ phần tử + cắt đuôi $n - k$ phần tử; nếu $k \ge n$ là $O(1)$) | $O(1)$ |
