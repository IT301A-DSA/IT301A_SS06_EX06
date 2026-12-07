# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Mã cũ: `_size = 3`, `index = 0`, `value = "A"`.

| j | phép gán | _data | moves |
|---|---|---|---|
| 0 | `_data[0] = _data[1]` | [B, B, C] | 1 |
| 1 | `_data[1] = _data[2]` | [B, C, C] | 2 |

Vòng lặp kết thúc, hàm trả về "A" với `_data = [B, C, C]` và `_size = 3`.

Các bước còn thiếu:
1. Gán `_data[_size - 1] = None` để bỏ tham chiếu thừa ở ô cuối (ô này vẫn giữ "C").
2. Giảm `_size -= 1` (nếu không, `items()` vẫn trả `[B, C, C]`, `len()` vẫn bằng 3).

## 2. Vì sao "Chè" vẫn trong giỏ

Trong phần demo, `pop()` lấy món cuối (index 4) thì `range(4, 4)` rỗng, nên không có gì chạy. `pop` không giảm `_size` và không xóa ô, nên "Chè" vẫn nằm ở `_data[4]` và vẫn nằm trong `[0, _size)` với `_size = 5`.

Lệnh `pop(0)` tiếp theo còn dồn thêm một bản sao "Chè" lên, thành `[Trà đá, Bánh mì, Trà đá, Chè, Chè]`. Vì vậy giỏ ra 5 món dù đã lấy 2 món. Lỗi gốc là `_size` không bao giờ giảm.

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

Trạng thái đầu (sau hai lần pop lỗi): `_data = [Trà đá, Bánh mì, Trà đá, Chè, Chè]`, `_size = 5`.

| j | _size | _data sau vòng |
|---|---|---|
| 0 | 5 | [Bánh mì, Trà đá, Chè, Chè, Chè] (khớp → pop(0)) |
| 1 | 5 | [Bánh mì, Chè, Chè, Chè, Chè] (khớp lần nữa → pop(1)) |
| 2 | 5 | không đổi |
| 3 | 5 | không đổi |
| 4 | 5 | không đổi |

Có hai lỗi: (a) sau khi khớp, `remove` không dừng, nên xóa cả "Trà đá" thứ hai, trong khi đề chỉ yêu cầu xóa lần đầu; (b) nếu không có món thì không ném `ValueError`. Dòng `checks` cũng đếm thừa (5 thay vì 1).

## 4. Hai món trùng liền nhau

Với `["Trà", "Trà"]` và `pop` đã sửa nhưng `remove` vẫn không dừng: `j = 0` khớp, `pop(0)` dồn "Trà" thứ hai về ô 0, nên giỏ còn `["Trà"]`. Vòng lặp tăng sang `j = 1` và bỏ qua ô 0, tức là bỏ lỡ chính món trùng vừa dồn lên. Đây là lỗi kinh điển khi xóa trong lúc duyệt: phần tử dịch trái nhưng chỉ số vẫn tiến.

Cách sửa: `return` ngay sau `pop(j)`. Khi đó chỉ xóa đúng lần đầu, không cần duyệt tiếp, và `checks = 1` (test yêu cầu `checks == 2` cho `["Phở", "Trà", "Trà", "Chè"]`, khớp với việc dừng ở lần khớp đầu).

## 5. checks, moves; Big-O

Với `n = 4` sau khi sửa (`["a","b","c","d"]`), đã chạy thực tế:

| Món ở | checks | moves |
|---|---|---|
| đầu | 1 | n − 1 = 3 |
| cuối | n = 4 | 0 |
| không có | n = 4 | 0 (ném ValueError) |

Tổng quát: `checks + moves` luôn xấp xỉ n, nên `remove` là **O(n)** ở trường hợp xấu nhất và trung bình. `pop()` món cuối là O(1); `pop(i)` là O(n − i) vì phải dồn các phần tử sau i.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `["A","B","C"]`, `pop()` | trả "C", giỏ `[A,B]`, len 2 | Đạt |
| `["A","B","C"]`, `pop(0)` | trả "A", giỏ `[B,C]`, `_data[2] is None` | Đạt |
| `pop()` trên giỏ rỗng | `IndexError` | Đạt |
| `["Phở","Trà","Trà","Chè"]`, `remove("Trà")` | `[Phở,Trà,Chè]`, `checks == 2` | Đạt |
| `["Trà","Trà"]`, `remove("Trà")` | `["Trà"]`, `checks == 1` | Đạt |
| `["Phở"]`, `remove("Cơm")` | `ValueError("không tìm thấy món")`, giỏ không đổi | Đạt |
| `[]`, `remove("x")` | `ValueError` | Đạt |
| `["x"]`, `remove("x")` | `[]`, `_data == [None]` | Đạt |