# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Cách xem `1`/`2` (str) | In theo thứ tự bảng hoặc xếp hạng doanh số giảm dần (bằng nhau giữ thứ tự bảng) | Bảng rỗng: `Chưa có nhân viên nào.`; menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2 (2 thao tác) | Thao tác `1`/`2` (str), `mã` (str); nếu `1` thêm `doanh số` (str -> int > 0) | `Đã cập nhật: <thông tin>` hoặc `Đã xóa <MÃ> - <Tên>. Còn <n> nhân viên.` | `Lỗi: Không có nhân viên <MÃ>`, `Lỗi: Doanh số phải là số nguyên dương`, bảng giữ nguyên |
| 3 | Không cần nhập | `Cao nhất: ...` và `Thấp nhất: ...` (bằng nhau lấy người đứng trước) | Bảng rỗng: `Chưa có nhân viên nào.` |
| 4 (2 thống kê) | Thống kê `1`/`2` (str); nếu `1` nhập `ngưỡng KPI` (str -> int > 0) | `Đạt KPI <x> triệu: <k>/<n> nhân viên.` hoặc `Doanh số trung bình: <x,y> triệu.` | `Lỗi: Ngưỡng KPI phải là số nguyên dương`; bảng rỗng: `Chưa có nhân viên nào.` (không chia cho 0) |
| Menu chính, menu phụ | Lựa chọn menu (str) | Chạy mục tương ứng; chọn `5` in `Đã chốt bảng doanh số. Tạm biệt!` | Menu phụ: `Lựa chọn không hợp lệ.`; menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `staff = make_staff()`.
2. Lặp vô hạn:
   - In menu chính, đọc `choice`.
   - Chọn `"1"`: nếu bảng rỗng báo `Chưa có nhân viên nào.`, ngược lại chọn in bảng gốc hoặc bản xếp hạng.
   - Chọn `"2"`: chọn cộng doanh số hoặc xóa nhân viên; gọi hàm nghiệp vụ và bắt `ValueError` để in `Lỗi: ...`.
   - Chọn `"3"`: gọi `best_and_worst` duyệt một lượt; nếu rỗng báo trống, ngược lại in cao nhất và thấp nhất.
   - Chọn `"4"`: nếu bảng rỗng báo trống, ngược lại chọn đếm KPI hoặc tính trung bình (định dạng dấu phẩy).
   - Chọn `"5"`: in lời chào và `break`.
   - Khác `"1"`..`"5"`: báo lựa chọn không hợp lệ và lặp lại.

## 3. Xếp hạng: sort() hay sorted()

- `list.sort()` sắp xếp **tại chỗ**, làm thay đổi trực tiếp thứ tự của `staff` (vi phạm yêu cầu giữ bảng chấm công ban đầu), bộ nhớ phụ O(1).
- `sorted()` tạo ra một **list mới** (tốn thêm bộ nhớ phụ **O(n)**) để sắp xếp, giữ nguyên `staff` ban đầu và vẫn giữ nguyên thứ tự gốc cho các nhân viên bằng doanh số nhau.
- Em chọn **`sorted()`** vì bắt buộc không được làm xáo trộn bảng nhân viên gốc.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) nếu dùng `sorted()` |

Duyệt một lượt chỉ cần hai biến `best` và `worst` cập nhật trong một vòng `for`, nhanh hơn rõ rệt khi danh sách lên hàng trăm nghìn nhân viên và không tốn thêm bộ nhớ phụ.
