# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mẫu in | `choice = "1"` (`str`) | Danh sách đánh số `1. ...`, `2. ...`, `3. ...` | Không có lỗi nhập liệu con |
| 2. Thêm mẫu in | `choice = "2"`, `raw_text` (`str`) | `Đã thêm mẫu <n>.` và thêm vào `templates` | Trống hoặc `> 200` ký tự: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`; sai ngoặc/nháy: `Lỗi: <thông báo của check_template>` |
| 3. Kiểm tra một mẫu | `choice = "3"`, `mode` (`"1"` hoặc `"2"`), `raw_text` (`str`) | Chế độ `1`: `Hợp lệ` / `Không hợp lệ`; chế độ `2`: `Hợp lệ` hoặc dòng lỗi đầu tiên | `mode` khác `1`/`2`: `Lựa chọn không hợp lệ.`; `([)]`: `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2`; `"{" "}"`: `Hợp lệ`; nháy chưa đóng: `Vị trí <q>: dấu nháy kép chưa được đóng`; `a)(`: `Vị trí 2: dấu ')' không có dấu mở`; `{[(`: `Vị trí 3: dấu '(' chưa được đóng` |
| 4. Thoát | `choice = "4"` (`str`) | `Đã lưu các mẫu in. Tạm biệt!` và kết thúc vòng lặp | Nhập menu chính khác `1`–`4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách `templates = make_templates()`.
2. Lặp vô hạn: in menu chính bằng `show_menu()`, đọc `choice`.
3. Rẽ nhánh theo `choice`:
   - `"1"`: duyệt `templates` với chỉ số từ `1` và in từng mẫu.
   - `"2"`: đọc mẫu, gọi `add_template(templates, raw_text)` trong `try/except ValueError`; hợp lệ thì in `Đã thêm mẫu <số lượng>.`, lỗi thì in `Lỗi: <thông báo>`.
   - `"3"`: in menu phụ và đọc `mode`; nếu không thuộc `("1", "2")` thì in `Lựa chọn không hợp lệ.` và quay lại menu chính. Đọc mẫu, làm sạch bằng `clean`, rồi in kết quả theo `is_balanced` (chế độ `1`) hoặc `check_template` (chế độ `2`).
   - `"4"`: in `Đã lưu các mẫu in. Tạm biệt!` và `break`.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.
4. Trong `check_template(text)`:
   - Tạo `stack = LinkedStack()`, `quote_pos = None`.
   - Duyệt `(pos, ch)` với `pos` bắt đầu từ `1`:
     - Gặp `"` thì bật/tắt trạng thái trong nháy kép (`quote_pos = pos` nếu đang đóng, ngược lại `None`).
     - Nếu `quote_pos is not None` thì bỏ qua ký tự hiện tại.
     - Gặp `(`, `[`, `{` thì `stack.push((ch, pos))`.
     - Gặp `)`, `]`, `}`: nếu `stack` rỗng thì trả lỗi không có dấu mở; ngược lại `pop()` lấy `(open_ch, open_pos)`, nếu `open_ch != PAIRS[ch]` thì trả lỗi không khớp kèm `pos` và `open_pos`.
   - Sau vòng lặp: nếu `quote_pos is not None` thì trả lỗi nháy kép chưa đóng tại `quote_pos`; nếu `stack` chưa rỗng thì `pop()` phần tử trên đỉnh (ngoặc mở gần cuối nhất) và trả lỗi chưa được đóng; ngược lại trả `None`.

## 3. Chạy tay check_template

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (6) | `[('(', 6)]` | Đẩy ngoặc mở `(` tại vị trí 6 |
| `Giảm (10%]` | `]` (10) | `[]` (đã pop `('(', 6)`) | Dừng ngay: `Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6` |
| `([)]` | `(` (1) | `[('(', 1)]` | Đẩy ngoặc mở `(` tại vị trí 1 |
| `([)]` | `[` (2) | `[('(', 1), ('[', 2)]` | Đẩy ngoặc mở `[` tại vị trí 2 |
| `([)]` | `)` (3) | `[('(', 1)]` (đã pop `('[', 2)`) | Dừng ngay: `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2` |

## 4. Big-O, bộ nhớ

- **Vì sao chỉ đếm số ngoặc là không đủ:** bộ đếm không lưu thứ tự lồng nhau (LIFO), nên các chuỗi có cùng số ngoặc mở và đóng như `([)]` hoặc `)(` vẫn bị nhận nhầm là hợp lệ và không truy được vị trí ngoặc mở tương ứng.
- **Độ phức tạp thời gian:** `push`, `pop`, `peek`, `is_empty`, `size` trên `LinkedStack` đều là $O(1)$. Hàm `check_template` duyệt chuỗi dài $n$ đúng một lần nên thời gian là $O(n)$.
- **Bộ nhớ ngăn xếp:** $O(n)$ trong trường hợp xấu nhất, xảy ra khi toàn bộ $n$ ký tự của mẫu (nằm ngoài nháy kép) đều là ngoặc mở liên tiếp như `((((...` hoặc `{[({[...`.