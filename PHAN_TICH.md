# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **Menu chính** | Lựa chọn `1..5` (`str`) | Chuyển sang chức năng tương ứng | Nhập ngoài `1..5` hoặc chữ (Bẫy 5): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| **1. Xem danh sách (Toàn bộ)** | Menu phụ `1` (`str`) | `KH101 -> ... -> None` và `Tổng: <n> khách` | Menu phụ nhập khác `1`, `2` (Bẫy 5): `Lựa chọn không hợp lệ.` |
| **1. Xem danh sách (Một trang 3 khách)** | Menu phụ `2`, vị trí bắt đầu `1..n` (`str`) | Tối đa 3 dòng dạng `<vị_trí>. <mã>` | - Danh sách trống (Bẫy 5): `Lỗi: Danh sách đặt cọc đang trống`<br>- Vị trí không nguyên (Bẫy 4): `Lỗi: Vị trí phải là số nguyên`<br>- Vị trí `0`, `< 0` hoặc `> n` (Bẫy 4): `Lỗi: Vị trí phải từ 1 đến <n>`<br>- Trang cuối bắt đầu ở `n - 1` (Bẫy 3): Chỉ in 2 khách cuối (`n - 1` và `n`) |
| **2. Khách đặt cọc** | Mã khách (`str`, dạng `KHxxx`) | `Đã nhận cọc của <mã>, vị trí <n + 1>.` | - Mã sai dạng (Bẫy 5): `Lỗi: Mã khách phải có dạng KH và 3 chữ số`<br>- Mã trùng (Bẫy 5): `Lỗi: Khách <mã> đã có trong danh sách`<br>- Danh sách rỗng (Bẫy 2): Cập nhật cả `head` và `tail` trỏ vào node mới |
| **3. Chèn khách ưu tiên** | Mã khách (`str`), vị trí chèn `1..n + 1` (`str`) | `Đã chèn <mã> vào vị trí <k>.` | - Mã sai dạng/trùng (Bẫy 5 — kiểm tra mã trước vị trí): `Lỗi: Mã khách phải có dạng KH và 3 chữ số` hoặc `Lỗi: Khách <mã> đã có trong danh sách`<br>- Vị trí không nguyên (Bẫy 4): `Lỗi: Vị trí phải là số nguyên`<br>- Vị trí `< 1` hoặc `> n + 1` (Bẫy 4): `Lỗi: Vị trí phải từ 1 đến <n + 1>`<br>- Chèn vị trí `1` (Bẫy 2): Cập nhật `head` (và `tail` nếu rỗng)<br>- Chèn vị trí `n + 1` (Bẫy 1): Cập nhật `tail` |
| **4. Hủy suất theo vị trí** | Vị trí hủy `1..n` (`str`) | `Đã hủy suất của <mã> (vị trí <k>).` | - Danh sách trống (Bẫy 5): `Lỗi: Danh sách đặt cọc đang trống`<br>- Vị trí không nguyên (Bẫy 4): `Lỗi: Vị trí phải là số nguyên`<br>- Vị trí `< 1` hoặc `> n` (Bẫy 4): `Lỗi: Vị trí phải từ 1 đến <n>`<br>- Hủy vị trí `1` (Bẫy 2): Cập nhật `head` (và `tail = None` nếu còn 1 node)<br>- Hủy vị trí `n` (Bẫy 1): Lùi `tail` về node trước đó |
| **5. Thoát** | Lựa chọn `5` (`str`) | `Đã lưu danh sách đặt cọc. Tạm biệt!` | Kết thúc vòng lặp và thoát chương trình |

---

## 2. Luồng chương trình

```text
1. Khởi tạo customers = make_list() (gồm KH101 -> KH102 -> KH103 -> KH104 -> KH105 -> None).
2. Lặp vô hạn (while True):
   a. Gọi show_menu() in 5 lựa chọn.
   b. Đọc lựa chọn choice từ bàn phím.
   c. Mở khối try ... except ValueError as error:
      - Nếu choice == "1":
          In menu phụ -> đọc cách xem:
          + "1": In customers.to_text() và "Tổng: <count> khách".
          + "2": Nhập vị trí bắt đầu -> gọi page() -> in từng cặp (vị trí, mã).
          + Khác: In "Lựa chọn không hợp lệ."
      - Nếu choice == "2":
          Nhập mã khách -> gọi deposit() -> in thông báo nhận cọc thành công.
      - Nếu choice == "3":
          Nhập mã khách, vị trí chèn -> gọi prioritize() -> in thông báo chèn thành công.
      - Nếu choice == "4":
          Nhập vị trí hủy -> gọi cancel_at() -> in thông báo hủy thành công.
      - Nếu choice == "5":
          In "Đã lưu danh sách đặt cọc. Tạm biệt!" -> break thoát vòng lặp.
      - Khác:
          In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
   d. Nếu bắt được ValueError:
      In "Lỗi: <error>" và quay lại bước 2a (không dừng chương trình).