# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | sub_choice (str) | Danh sách đánh số thứ tự theo thứ tự bảng (1) hoặc xếp hạng giảm dần (2) | Bảng rỗng: Chưa có nhân viên nào. |
| 2 (2 thao tác) | sub_choice (str), code (str), amount_text (str nếu chọn 1) | 1: Đã cập nhật: <MÃ> \| <Tên> \| <DS> triệu<br>2: Đã xóa <MÃ> - <Tên>. Còn <n> nhân viên. | Lỗi: Không có nhân viên <MÃ><br>Lỗi: Doanh số phải là số nguyên dương |
| 3. Cao/thấp nhất | Không có | Cao nhất: <Thông tin NV><br>Thấp nhất: <Thông tin NV> | Bảng rỗng: Chưa có nhân viên nào. |
| 4 (2 thống kê) | sub_choice (str), threshold_text (str nếu chọn 1) | 1: Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên.<br>2: Doanh số trung bình: <xx,x> triệu. | Bảng rỗng: Chưa có nhân viên nào.<br>Ngưỡng sai: Lỗi: Ngưỡng KPI phải là số nguyên dương |
| Menu chính, menu phụ | choice (str), sub_choice (str) | Thực thi chức năng tương ứng (1-4) hoặc in Đã chốt bảng doanh số. Tạm biệt! (5) | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.<br>Menu phụ sai: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình

1. Khởi tạo danh sách staff bằng make_staff().
2. Vòng lặp while True hiển thị show_menu() và đọc choice:
   - choice == "1": gọi view_menu(staff) đọc sub_choice; kiểm tra bảng rỗng, gọi ranking() nếu chọn 2 và in qua print_rows().
   - choice == "2": gọi update_menu(staff) đọc sub_choice; gọi add_sales() để cộng doanh số hoặc remove_staff() để xóa nhân viên.
   - choice == "3": kiểm tra bảng rỗng; gọi best_and_worst(staff) và in nhân viên cao nhất, thấp nhất.
   - choice == "4": gọi stats_menu(staff) đọc sub_choice; kiểm tra bảng rỗng, gọi count_kpi() hoặc average_sales() và in kết quả.
   - choice == "5": in thông báo chốt bảng và break kết thúc chương trình.
   - Trường hợp khác: in thông báo lựa chọn không hợp lệ và quay lại bước 2.

## 3. Xếp hạng: sort() hay sorted()

- **staff.sort():** Sắp xếp trực tiếp tại chỗ (in-place) làm thay đổi vĩnh viễn thứ tự các phần tử trong danh sách gốc staff (bộ nhớ phụ Timsort khoảng $O(n)$).
- **sorted(staff, ...):** Tạo ra một danh sách mới đã sắp xếp, **giữ nguyên hoàn toàn thứ tự của danh sách gốc** staff và có tính ổn định (stable) nên các nhân viên bằng doanh số vẫn giữ đúng thứ tự trước sau ban đầu (bộ nhớ phụ $O(n)$).
- **Lựa chọn:** Chọn sorted(staff, key=lambda emp: emp[2], reverse=True) vì đề bài bắt buộc bảng gốc dùng để chấm công không được đổi thứ tự sau khi xem xếp hạng, đồng thời giữ nguyên thứ tự gốc khi doanh số bằng nhau.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | $O(n)$ | $O(1)$ |
| Sắp xếp rồi lấy đầu, cuối | $O(n \log n)$ | $O(n)$ |

- **Nhận xét:** Với quy mô hàng trăm nghìn nhân viên ($n = 200.000$), cách duyệt một lượt chỉ đi qua danh sách đúng 1 lần ($O(n)$) và lưu 2 biến tham chiếu best, worst ($O(1)$ bộ nhớ), nhanh hơn nhiều so với sắp xếp toàn bộ danh sách ($O(n \log n)$) và không tốn thêm vùng nhớ phụ $O(n)$ để tạo bản sao sắp xếp.