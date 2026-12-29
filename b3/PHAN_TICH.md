# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không có | Từng dòng `<stt>. <mã> \| <tên> \| <giá>` và `Có <n> sản phẩm` | Danh mục rỗng in `Có 0 sản phẩm` |
| 2. Lọc trong khoảng | `low`, `high` (`str` -> `int` 0..200000000) | Danh sách `low <= giá <= high` gồm cả 2 đầu và `Có <n> sản phẩm` | `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; khoảng rỗng in `Có 0 sản phẩm` |
| 2. Lọc dưới mức giá | `price` (`str` -> `int`) | Danh sách `giá < price` và `Có <n> sản phẩm` | `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| 2. Lọc từ mức giá trở lên | `price` (`str` -> `int`) | Danh sách `giá >= price` và `Có <n> sản phẩm` | `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| 2. Menu phụ sai | `choice` (`str`) | Quay lại nếu `4` | `Lỗi: Lựa chọn lọc phải từ 1 đến 4` |
| 3. Gợi ý theo ngân sách | `budget` (`str` -> `int`) | `Vừa túi tiền nhất: ...` và `Rẻ nhất vượt ngân sách: ...` | Nhỏ hơn/lớn hơn mọi giá: 1 dòng `không có`; danh mục rỗng: cả 2 dòng `không có` |
| 4. Thêm sản phẩm | `price_text`, `code`, `name` (`str`) | `Đã thêm <mã> ở vị trí <i>` (từ 1) | `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`; `Lỗi: Mã sản phẩm đã có: <mã>`; `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` |
| 5. Thoát | `choice = "5"` | Kết thúc vòng lặp chương trình | Không có |

## 2. Luồng chương trình và menu phụ
1. Khởi tạo `catalog = make_catalog()` và tập mã `codes` để kiểm tra trùng trong `O(1)`.
2. Lặp vô hạn: in menu chính (`1`–`5`), đọc lựa chọn `choice`.
3. Nếu `choice == "1"`: gọi `show_rows(catalog)`.
4. Nếu `choice == "2"`: gọi `filter_menu(catalog)` in menu phụ (`1`–`4`), xử lý 3 kiểu lọc bằng `in_range`, `below`, `at_least` hoặc quay lại nếu `4`.
5. Nếu `choice == "3"`: kiểm tra `budget` bằng `check_price`, gọi `suggest(catalog, budget)` và in 2 dòng gợi ý.
6. Nếu `choice == "4"`: nhập giá, mã, tên; gọi `add_product(...)` chèn đúng vị trí `(giá, mã)` và in vị trí từ 1.
7. Nếu `choice == "5"`: thoát vòng lặp.
8. Mọi `ValueError` được bắt ở khối `try...except` và in `Lỗi: <thông báo>`, chương trình không dừng.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu
- **Vì sao `(giá,)` đứng trước mọi sản phẩm cùng giá:** Python so tuple từ trái sang phải; khi phần tử đầu bằng nhau, tuple ngắn hơn `(giá,)` luôn nhỏ hơn tuple dài hơn `(giá, mã, tên)`.
- **Mốc tìm của từng hàm:**
  - `in_range(catalog, low, high)`: `start = bisect_left(catalog, (low,))`, `end = bisect_left(catalog, (high + 1,))`.
  - `below(catalog, price)`: `end = bisect_left(catalog, (price,))`.
  - `at_least(catalog, price)`: `start = bisect_left(catalog, (price,))`.
  - `suggest(catalog, budget)`: `pos = bisect_left(catalog, (budget + 1,))` -> lấy `catalog[pos - 1]` và `catalog[pos]`.

Bảng vị trí trên 8 sản phẩm mẫu:

| Mốc giá | Tuple tìm | Kết quả `bisect_left` | Ý nghĩa |
|---|---|---|---|
| `3.990.000` | `(3990000,)` | `1` | Đứng ngay trước `NK1002` (3.990.000đ) |
| `4.000.000` | `(4000000,)` | `3` | Đứng ngay sau `NK1005` (3.990.000đ), trước `NK1001` (6.490.000đ) |
| `8.990.000` | `(8990000,)` | `4` | Đứng ngay trước `NK1004` (8.990.000đ) |
| `9.000.000` | `(9000000,)` | `6` | Đứng ngay sau `NK1008` (8.990.000đ), trước `NK1003` (12.990.000đ) |

## 4. Mốc "giá đến + 1"
- Dùng `bisect_left(catalog, (high + 1,))` tìm phần tử đầu tiên có giá lớn hơn hẳn `high`, nên lát cắt `catalog[start:end]` bao gồm trọn vẹn mọi sản phẩm có giá đúng bằng `high`.
- **`bisect_right(catalog, (high,))` bị sai ở đâu:** Tuple 1 phần tử `(high,)` luôn **nhỏ hơn** mọi tuple 3 phần tử `(high, mã, tên)` cùng giá. Do đó `bisect_right(catalog, (high,))` trả về vị trí **ngay trước** nhóm sản phẩm có giá `high`, làm loại bỏ hết các sản phẩm đúng bằng `high`.

## 5. Big-O
- `in_range`, `below`, `at_least`: tìm biên bằng `bisect_left` là $O(\log n)$, cắt lát danh sách kết quả dài $k$ là $O(k)$ → tổng **$O(\log n + k)$**.
- `suggest`: 1 lần `bisect_left` và truy cập chỉ số → **$O(\log n)$**, bộ nhớ phụ **$O(1)$**.
- `add_product`: kiểm tra trùng trong `set` là $O(1)$, tìm vị trí bằng `bisect_left` là $O(\log n)$, nhưng `catalog.insert(pos, item)` phải dịch chuyển phần tử phía sau → **$O(n)$**.
```[cite: 5, 7, 8]

Sau khi lưu 3 tệp trên vào thư mục bài tập, bạn chạy `python kiem_tra.py` để kiểm tra đủ cả 4 mục của đề nhé[cite: 8].