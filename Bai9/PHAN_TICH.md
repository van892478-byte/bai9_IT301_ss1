# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | text: str (chuỗi giờ dạng HH:MM) | số nguyên int từ 0 đến 23 (ví dụ "20:15" -> 20) | Bẫy 1 (thừa khoảng trắng như " 09:05 "): vẫn trả về 9. Bẫy 2 (sai định dạng/ngoài khoảng như "24:10", "07:60", "9:05", "ab:cd", ""): trả về None |
| `count_by_hour(times)` | times: list các chuỗi str | tuple (counts, invalid): list đúng 24 số int và số dòng lỗi (int) | Bẫy 1: vẫn cộng vào ô giờ tương ứng. Bẫy 2: bỏ qua không cộng vào counts, tăng invalid thêm 1. Bẫy 5 (rỗng hoặc toàn lỗi): trả về list 24 số 0 và số dòng lỗi tương ứng |
| `peak_hour_message(times)` | times: list các chuỗi str | str dạng "Giờ cao điểm: HH:00 - HH:59 (k đơn). Bỏ qua m dòng lỗi." | Bẫy 1, 2: đếm đúng giờ hợp lệ và hiện số dòng lỗi. Bẫy 3 (bằng nhau): chọn khung giờ sớm hơn. Bẫy 4 (giờ 1 chữ số): hiển thị đủ 2 chữ số như 00:00 - 00:59, 08:00 - 08:59. Bẫy 5 (không có đơn hợp lệ): "Chưa có đơn hàng hợp lệ. Bỏ qua m dòng lỗi." |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày chỉ có cố định 24 khung giờ từ 0 đến 23, và đề chỉ cần biết tổng số đơn trong mỗi khung giờ để tìm giờ có nhiều đơn nhất chứ không cần giữ lại thông tin từng đơn hay số phút. Vì vậy chỉ cần một list 24 ô đếm, đọc đến đơn nào hợp lệ thì tăng ô ứng với giờ đó lên 1 là đủ.

Các ô khác 0 sau khi xử lý danh sách trong kịch bản chạy thử (các ô còn lại đều bằng 0, số dòng lỗi là 3 gồm "24:10", "07:60", "9:05"):

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

Thứ tự kiểm tra một chuỗi:
1. Kiểm tra đầu vào có phải str không, sau đó xóa khoảng trắng hai đầu bằng strip().
2. Kiểm tra độ dài chuỗi có đúng bằng 5 và ký tự ở vị trí 2 có phải dấu ":" không.
3. Lấy 2 ký tự đầu (giờ) và 2 ký tự cuối (phút), kiểm tra cả hai phần đều là chữ số 0-9.
4. Ép kiểu hai phần sang số nguyên bằng int().
5. Kiểm tra 0 <= hour <= 23 và 0 <= minute <= 59. Đúng hết thì trả về hour, sai bước nào thì trả về None.

Vì sao phải kiểm tra độ dài và dấu ":" trước khi gọi int():
- Nếu chuỗi rỗng "", quá ngắn hoặc không có dấu ":" ở vị trí 2 (như "12-30", "123:4") mà cắt chuỗi rồi gọi int() ngay sẽ dễ cắt sai hoặc gây lỗi ValueError làm chương trình bị dừng.
- Ngoài ra kiểm tra độ dài bằng 5 trước giúp loại ngay các chuỗi thiếu số 0 ở đầu như "9:05" (nếu không kiểm tra độ dài mà tách theo ":" rồi gọi int() thì sẽ nhận nhầm "9:05" là hợp lệ).

## 4. Mã giả của peak_hour_message

```text
Hàm peak_hour_message(times):
    counts, invalid = count_by_hour(times)
    best_hour = None
    max_orders = 0

    Với hour chạy từ 0 đến 23:
        Nếu counts[hour] > max_orders:
            max_orders = counts[hour]
            best_hour = hour

    Nếu best_hour là None:
        Trả về "Chưa có đơn hàng hợp lệ. Bỏ qua " + invalid + " dòng lỗi."
    Ngược lại:
        Định dạng best_hour thành 2 chữ số (thêm số 0 ở đầu nếu nhỏ hơn 10)
        Trả về "Giờ cao điểm: HH:00 - HH:59 (max_orders đơn). Bỏ qua invalid dòng lỗi."
```

Chỗ bảo đảm chọn khung giờ sớm hơn khi bằng nhau: vòng lặp duyệt hour từ 0 tăng dần tới 23 và so sánh lớn hơn hẳn (counts[hour] > max_orders, không dùng >=). Nếu gặp khung giờ sau có số đơn bằng max_orders thì điều kiện sai, best_hour không bị ghi đè nên vẫn giữ khung giờ sớm hơn.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

So với cách lưu tất cả các giờ rồi sắp xếp:
- Cách lưu hết vào list rồi sắp xếp tốn thời gian O(n log n) (do bước sắp xếp) và bộ nhớ phụ O(n) (vì phải lưu tối đa n phần tử).
- Cách dùng 24 ô đếm chỉ duyệt danh sách 1 lần nên thời gian là O(n), còn bộ nhớ phụ chỉ tốn cố định 24 ô nên là O(1). Khi có hàng trăm nghìn đơn thì cách 24 ô đếm nhanh hơn và tiết kiệm bộ nhớ hơn rất nhiều.

## 6. Thêm khung giờ vắng nhất

Cần thêm gì vào thiết kế:
Không cần đổi parse_hour hay count_by_hour, vẫn dùng lại mảng 24 ô đếm counts. Trong hàm tạo thông báo chỉ cần thêm 2 biến quiet_hour = None và min_orders = None. Khi duyệt hour từ 0 đến 23, kiểm tra thêm: nếu counts[hour] > 0 và (min_orders là None hoặc counts[hour] < min_orders) thì cập nhật min_orders = counts[hour] và quiet_hour = hour (dùng dấu < để bằng nhau cũng lấy giờ sớm hơn). Cuối cùng nối thêm khung giờ vắng nhất vào chuỗi thông báo.

Độ phức tạp có thay đổi không:
Không thay đổi. Thời gian vẫn là O(n) vì chỉ thêm vài phép so sánh trong vòng lặp cố định 24 lần (O(1)), và bộ nhớ phụ vẫn là O(1) vì chỉ thêm 2 biến đơn.
