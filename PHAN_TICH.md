# Phân tích và thiết kế: lịch khám Tâm Anh

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem toàn bộ lịch | Không có | Từng dòng `<i>. <mã BS> | <giờ> | <mã BN>` theo thứ tự hiện có | Lịch rỗng -> `Lịch khám đang trống.` |
| 2. Tìm lịch của một bác sĩ | Mã bác sĩ (`str`, không phân biệt hoa thường, cắt khoảng trắng) | Nếu có lượt: in từng lượt kèm chỉ số gốc `start..end-1`, cuối cùng `<BS>: <k> lượt khám, từ vị trí <start> đến <end-1>`. Nếu chưa có: `<BS>: chưa có lượt khám (vị trí chèn <start>)` | Mã sai định dạng -> `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số` |
| 3. Thêm lượt khám | Mã bác sĩ (`str`), giờ khám `HH:MM` (`str`), mã bệnh nhân (`str`) | `Đã thêm <BS> lúc <HH:MM> ở vị trí <pos>` | Sai mã BS/BN, sai giờ (`07:00`–`17:59` theo quy định `check_time`), hoặc trùng giờ của bác sĩ -> `Lỗi: Bác sĩ <BS> đã có lịch lúc <HH:MM>` |
| 4. Thoát | Chọn `"4"` | `Lịch có <n> lượt khám. Tạm biệt!` và thoát | Chọn ngoài `1..4` -> `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

- Khởi tạo `visits = make_visits()` (list các tuple `(doctor, time_text, patient)` đã sắp xếp tăng dần theo `(doctor, time_text)`).
- Vòng lặp `while True`: gọi `show_menu()`, đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
- Rẽ nhánh theo `choice`:
  - `"1"`: nếu `visits` rỗng in `Lịch khám đang trống.`, ngược lại gọi `show_rows(visits, 0)`.
  - `"2"`: bọc `try...except ValueError`, chuẩn hóa `d = check_doctor(...)`, gọi `start, rows = visits_of(visits, d)`, in danh sách hoặc thông báo chưa có lượt khám kèm vị trí chèn `start`.
  - `"3"`: bọc `try...except ValueError`, gọi `add_visit(visits, ...)`, in `Đã thêm <BS> lúc <HH:MM> ở vị trí <pos>`.
  - `"4"`: in `Lịch có {len(visits)} lượt khám. Tạm biệt!` và `break`.
  - Khác: in thông báo lựa chọn không hợp lệ.
- Mọi `ValueError as e` đều được bắt và in `Lỗi: {e}` trước khi quay lại menu.

## 3. `first_position` và `after_last`: giải thuật, chạy tay

Cả hai hàm tự cài tìm kiếm nhị phân trên nửa khoảng `[lo, hi)` với `lo = 0`, `hi = len(visits)`:
- `first_position(visits, doctor)`: tìm chỉ số `i` nhỏ nhất sao cho `visits[i][0] >= doctor` (hoặc `len(visits)` nếu mọi phần tử đều nhỏ hơn).
  - Mỗi bước lấy `mid = (lo + hi) // 2`. Nếu `visits[mid][0] < doctor`, dời `lo = mid + 1`; ngược lại `hi = mid`. Dừng khi `lo == hi`, trả về `lo`.
- `after_last(visits, doctor)`: tìm chỉ số `i` nhỏ nhất sao cho `visits[i][0] > doctor` (ngay sau lượt cuối cùng của bác sĩ).
  - Mỗi bước lấy `mid = (lo + hi) // 2`. Nếu `visits[mid][0] <= doctor`, dời `lo = mid + 1`; ngược lại `hi = mid`. Dừng khi `lo == hi`, trả về `lo`.

Ví dụ chạy tay trên `make_visits()` gồm 9 phần tử (chỉ số `0..8`):
`0: BS101`, `1: BS101`, `2: BS101`, `3: BS104`, `4: BS104`, `5: BS108`, `6: BS108`, `7: BS108`, `8: BS112`.

- **Với `doctor = "BS104"` (có trong lịch tại vị trí 3, 4)**:
  - `first_position(visits, "BS104")`:
    - `lo=0, hi=9` -> `mid=4` (`"BS104" < "BS104"` False) -> `hi=4`
    - `lo=0, hi=4` -> `mid=2` (`"BS101" < "BS104"` True) -> `lo=3`
    - `lo=3, hi=4` -> `mid=3` (`"BS104" < "BS104"` False) -> `hi=3`
    - Dừng `lo == hi == 3` -> trả về `3`.
  - `after_last(visits, "BS104")`:
    - `lo=0, hi=9` -> `mid=4` (`"BS104" <= "BS104"` True) -> `lo=5`
    - `lo=5, hi=9` -> `mid=7` (`"BS108" <= "BS104"` False) -> `hi=7`
    - `lo=5, hi=7` -> `mid=6` (`"BS108" <= "BS104"` False) -> `hi=6`
    - `lo=5, hi=6` -> `mid=5` (`"BS108" <= "BS104"` False) -> `hi=5`
    - Dừng `lo == hi == 5` -> trả về `5`.
  - Đoạn của `BS104` là `visits[3:5]` (2 lượt ở vị trí `3` và `4`).

- **Với `doctor = "BS105"` (chưa có trong lịch)**:
  - `first_position(visits, "BS105")`:
    - `lo=0, hi=9` -> `mid=4` (`"BS104" < "BS105"` True) -> `lo=5`
    - `lo=5, hi=9` -> `mid=7` (`"BS108" < "BS105"` False) -> `hi=7`
    - `lo=5, hi=7` -> `mid=6` (`"BS108" < "BS105"` False) -> `hi=6`
    - `lo=5, hi=6` -> `mid=5` (`"BS108" < "BS105"` False) -> `hi=5`
    - Dừng `lo == hi == 5` -> trả về `5` (chính là vị trí chèn `BS105` giữa `BS104` và `BS108`).
  - `after_last(visits, "BS105")` cũng thu hẹp về `5`, nên `visits[5:5]` là `[]`.

## 4. So với cách "gặp là dừng rồi đi hai phía"

Nếu tìm thấy một vị trí `mid` có `visits[mid][0] == doctor` rồi quét tuyến tính sang trái và sang phải để tìm biên:
- Khi một bác sĩ có $k$ lượt khám (trường hợp xấu nhất $k \approx n$, gần như toàn bộ lịch thuộc một bác sĩ), bước lan sang hai phía tốn $O(k) = O(n)$ phép so sánh. Với 200.000 lượt khám và hàng chục nghìn truy vấn, tổng thời gian suy giảm thành $O(q \cdot n)$.
- Trong khi đó, dùng hai lần tìm kiếm nhị phân (`first_position` và `after_last`) luôn chỉ tốn $2 \cdot \lceil \log_2(n+1) \rceil$ bước cho mọi phân bố dữ liệu, không phụ thuộc số lượt của bác sĩ đó.

## 5. Thêm lượt khám và Big-O

Với $n$ là tổng số lượt khám trong `visits` và $k$ là số lượt của bác sĩ đang xét ($k \le n$):
- `first_position`, `after_last`: thời gian $O(\log n)$, không gian $O(1)$.
- `visits_of(visits, doctor)`: thời gian $O(\log n + k)$ (tìm 2 biên $O(\log n)$, cắt lát `visits[start:end]` sao chép $k$ phần tử), không gian $O(k)$.
- `add_visit(visits, doctor, time_text, patient)`:
  - Tìm đoạn `[start, end)` của bác sĩ: $O(\log n)$.
  - Tìm vị trí chèn theo giờ trong `[start, end)` bằng tìm kiếm nhị phân và kiểm tra trùng giờ: $O(\log k)$.
  - `visits.insert(lo, (d, t, p))`: dịch chuyển các phần tử từ `lo` về cuối list nên tốn $O(n)$ trong trường hợp xấu nhất; không gian phụ $O(1)$.
