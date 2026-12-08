# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không nhập | Sơ đồ ghế `A..E`, màn hình và `Còn trống <a>/<n> ghế` | Phòng mẫu ban đầu trống `44/50` ghế; đặt/hủy hàng A không ảnh hưởng hàng khác |
| 2 | Tên ghế (`str`, vd `C5`, `a5`) | Đánh dấu `"X"`, in `Đã đặt ghế <GHẾ>.` | Sai dạng (`5B`, `CC5`, `C-1`, rỗng): `Lỗi: Ghế không hợp lệ`; ngoài phòng (`F1`, `A11`, `A0`): `Lỗi: Ghế ngoài phòng chiếu`; trùng: `Lỗi: Ghế <GHẾ> đã có người đặt` |
| 3 | Tên ghế (`str`, vd `C6`, `c6`) | Đổi về `"."`, in `Đã hủy ghế <GHẾ>.` | Sai dạng: `Lỗi: Ghế không hợp lệ`; ngoài phòng: `Lỗi: Ghế ngoài phòng chiếu`; ghế trống: `Lỗi: Ghế <GHẾ> chưa được đặt` |
| 4 | Số người `k` (`int`, 1–10) | `Gợi ý: <ghế đầu> đến <ghế cuối>` (xét hàng A trước, trái sang phải; gồm cả khối đầu/cuối hàng hoặc cả hàng `B1` đến `B10`) | Hết khối đủ `k` ghế: `Không còn đủ ghế liền nhau.`; chữ/lẻ/rỗng/ngoài 1–10: `Lỗi: Số người phải là số nguyên từ 1 đến 10` |
| Menu | Số chọn 1–5 (`str`) | Chạy mục 1–4 rồi lặp lại; chọn `5` in `Chúc quý khách xem phim vui vẻ!` và thoát | Nhập khác 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Gán `hall = make_sample_hall()`, lặp `while True` hiện menu và đọc `choice`.
2. Chọn `1`: in `render(hall)` và dòng `Còn trống {free}/{total} ghế` từ `free_count(hall)`.
3. Chọn `2` hoặc `3`: nhập tên ghế, gọi `book` / `cancel` trong `try...except ValueError` để in kết quả hoặc `Lỗi: ...`.
4. Chọn `4`: kiểm tra chuỗi nhập là số nguyên `1..10`, đúng thì gọi `find_block(hall, k)` để in gợi ý hoặc báo không còn đủ ghế liền nhau.
5. Chọn `5`: in lời chào tạm biệt và `break`; nhập khác `1..5` báo lựa chọn không hợp lệ.

## 3. Sơ đồ tham chiếu; kiểm chứng bằng is

```
a = [["."] * 3] * 2                  b = [["."] * 3 for _ in range(2)]

a ---> [ a[0] , a[1] ]               b ---> [ b[0] , b[1] ]
           \     /                             |       |
            v   v                              v       v
       [".", ".", "."]                    [".", ".", "."]   [".", ".", "."]
```

- Với `a = [["."] * 3] * 2`: phép `* 2` chỉ nhân bản tham chiếu nên `a[0]` và `a[1]` cùng trỏ một list (`a[0] is a[1]` ra `True`), sửa `a[0][2] = "X"` làm đổi cả `a[1][2]`.
- Với `b = make_hall(2, 3)` dùng `[["."] * cols for _ in range(rows)]`: mỗi vòng lặp tạo một list mới riêng biệt (`b[0] is b[1]` ra `False`), đặt ghế hàng A không làm đổi hàng B.

## 4. Công thức chỉ số và Big-O

Với chuỗi ghế chuẩn hóa `s = text.strip().upper()` (ví dụ `"C5"`):
- Chỉ số hàng: `r = ord(s[0]) - ord("A")` (`ord("C") - ord("A") = 67 - 65 = 2`).
- Chỉ số ghế: `c = int(s[1:]) - 1` (`int("5") - 1 = 4`), truy cập `hall[2][4]`.

| Thao tác | Big-O theo R, C | Lý do |
|---|---|---|
| Đặt ghế (`book`) | `O(1)` | Tính thẳng `(r, c)` bằng phép toán số học rồi gán trực tiếp `hall[r][c] = "X"` |
| Đếm ghế trống (`free_count`) | `O(R * C)` | Duyệt qua cả `R` hàng, mỗi hàng kiểm tra hết `C` ghế |
| Tìm khối ghế (`find_block`) | `O(R * C)` | Duyệt tối đa `R` hàng, mỗi hàng đi một lượt `C` ghế cập nhật biến đếm `run` |
