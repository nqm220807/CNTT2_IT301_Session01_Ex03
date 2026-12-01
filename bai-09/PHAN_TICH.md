# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| parse_hour(text) | chuỗi text (str) | số nguyên int từ 0 đến 23 | thừa khoảng trắng vẫn trả về giờ đúng; sai định dạng hoặc ngoài khoảng (24:10, 07:60, 9:05, ab:cd, chuỗi rỗng) trả về None |
| count_by_hour(times) | danh sách chuỗi thời điểm times (list của str) | bộ gồm list 24 số nguyên và số dòng lỗi (int) | dòng lỗi cộng vào số dòng lỗi; danh sách rỗng hoặc toàn dòng lỗi trả về list 24 số 0 và số dòng lỗi tương ứng |
| peak_hour_message(times) | danh sách chuỗi thời điểm times (list của str) | chuỗi thông báo khung giờ cao điểm, số đơn và số dòng lỗi | bằng nhau chọn giờ sớm hơn; giờ 1 chữ số hiển thị đủ 2 chữ số (00, 08); không có đơn hợp lệ trả về Chưa có đơn hàng hợp lệ. Bỏ qua X dòng lỗi. |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử
Một ngày chỉ có đúng 24 khung giờ từ 0 đến 23 và bài toán chỉ cần biết tổng số đơn ở từng khung giờ để tìm giờ đông nhất chứ không cần giữ lại thông tin từng đơn. Do đó chỉ cần tạo một list 24 ô đếm tương ứng 24 giờ, gặp đơn nào hợp lệ thì cộng 1 vào ô của giờ đó là đủ.

Các ô khác 0 sau khi chạy danh sách trong kịch bản chạy thử (có 3 dòng lỗi là 24:10, 07:60 và 9:05):

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour
Thứ tự kiểm tra một chuỗi trong parse_hour: xóa khoảng trắng ở hai đầu bằng strip; kiểm tra độ dài chuỗi phải đúng bằng 5 và ký tự ở vị trí 2 phải là dấu hai chấm; kiểm tra 2 ký tự giờ và 2 ký tự phút đều là chữ số; chuyển sang số nguyên bằng int rồi kiểm tra giờ nằm trong khoảng 0 đến 23 và phút trong khoảng 0 đến 59.

Phải kiểm tra độ dài, dấu hai chấm và chữ số trước khi gọi int() vì nếu gặp chuỗi rỗng, thiếu ký tự hoặc chứa chữ cái như ab:cd thì hàm int() sẽ ném ra lỗi ValueError làm chương trình dừng đột ngột. Ngoài ra kiểm tra độ dài trước giúp loại các chuỗi sai định dạng như 9:05.

## 4. Mã giả của peak_hour_message
Gọi counts, invalid = count_by_hour(times)
Đặt best_hour = -1, max_orders = 0
Lặp hour từ 0 đến 23:
    Nếu counts[hour] > max_orders:
        max_orders = counts[hour]
        best_hour = hour
Nếu max_orders == 0:
    Trả về "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid} dòng lỗi."
Ngược lại:
    Định dạng best_hour thành 2 chữ số (thêm 0 phía trước nếu nhỏ hơn 10)
    Trả về "Giờ cao điểm: {hh}:00 - {hh}:59 ({max_orders} đơn). Bỏ qua {invalid} dòng lỗi."

Chỗ bảo đảm chọn khung giờ sớm hơn khi bằng nhau là vòng lặp duyệt hour tăng dần từ 0 đến 23 và chỉ cập nhật best_hour khi counts[hour] > max_orders (lớn hơn hẳn, không dùng >=), nên nếu giờ sau có số đơn bằng giờ trước thì vẫn giữ nguyên giờ sớm hơn.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| parse_hour | O(1) | O(1) |
| count_by_hour | O(n) | O(1) |
| peak_hour_message | O(n) | O(1) |

So với cách lưu tất cả các giờ rồi sắp xếp: cách lưu vào list rồi sắp xếp tốn thời gian O(n log n) và bộ nhớ phụ O(n) vì phải lưu lại toàn bộ n phần tử. Cách dùng 24 ô đếm chạy nhanh hơn với thời gian O(n) và bộ nhớ phụ chỉ O(1), không tăng lên khi số đơn n lớn.

## 6. Thêm khung giờ vắng nhất
Để tìm thêm khung giờ vắng nhất trong các giờ có ít nhất 1 đơn, chỉ cần thêm biến lưu giờ ít đơn nhất và số đơn nhỏ nhất trong lúc duyệt 24 ô đếm của counts (chỉ xét các ô có counts[hour] > 0 và cập nhật khi nhỏ hơn giá trị nhỏ nhất hiện tại). Độ phức tạp thời gian vẫn là O(n) và bộ nhớ phụ vẫn là O(1), không thay đổi vì chỉ thêm vài biến đơn và vẫn duyệt cố định 24 ô.
