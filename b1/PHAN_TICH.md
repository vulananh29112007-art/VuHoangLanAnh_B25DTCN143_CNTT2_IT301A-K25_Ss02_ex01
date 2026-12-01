# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với danh sách 4 đơn hôm nay, biểu thức len(orders) - 1 bằng 3. Điều kiện i < 3 chỉ cho biến i chạy qua các giá trị 0, 1, 2.
- Đơn đứng ở vị trí cuối cùng không bao giờ được xét, vì khi i tăng lên 3, điều kiện 3 < 3 sai và vòng lặp kết thúc ngay.

## 2. Bảng chạy tay lần tra DH0903

Danh sách week có 3 đơn (len(orders) = 3, điều kiện lặp hiện tại là i < 2). Trước khi vào vòng lặp: i = 0`, `checked = 0`.

| Lượt | i (sau lượt) | checked (sau lượt) | Đơn đang xét                  | Ghi chú                                                                             |
| ---- | ------------ | ------------------ | ----------------------------- | ----------------------------------------------------------------------------------- |
| 1    | 1            | 1                  | orders[0]: DH0901 ("Đã giao") | Không phải "Đã hủy", tăng checked lên 1, mã khác DH0903, tăng i lên 1.              |
| 2    | 1            | 1                  | orders[1]: DH0902 ("Đã hủy")  | Gặp trạng thái "Đã hủy" nên lệnh continue chạy ngay, bỏ qua checked += 1 và i += 1. |
| 3    | 1            | 1                  | orders[1]: DH0902 ("Đã hủy")  | Vẫn xét orders[1], gặp "Đã hủy" và chạy continue; các lượt 4, 5, ... lặp lại y hệt. |

- Từ lượt thứ 2 trở đi, giá trị của i luôn giữ nguyên bằng 1, không còn thay đổi.
- Vì sao vòng lặp không dừng: Khi i = 1, orders[1] có trạng thái "Đã hủy", câu lệnh continue nhảy thẳng về đầu vòng lặp để kiểm tra lại điều kiện mà không thực hiện i += 1 ở cuối thân vòng lặp. Vì i mãi bằng 1 nên điều kiện i < 2 luôn đúng ở mọi lượt tiếp theo, dẫn đến vòng lặp vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua i += 1 là câu lệnh continue nằm trong nhánh if orders[i]["status"] == "Đã hủy":.
- Viết lại thân vòng lặp để mọi đơn được đọc đều tăng checked, bỏ qua đơn "Đã hủy" bằng điều kiện kết hợp thay vì continue, và ở mọi lượt chưa trả về kết quả thì i đều tăng thêm 1:

## 4. Đơn đã hủy có được cộng vào checked không

- Trong mã hiện tại, đơn đã hủy không được cộng vào checked.
- Lý do: khối kiểm tra if orders[i]["status"] == "Đã hủy": continue đặt trước dòng checked += 1, nên khi gặp đơn đã hủy chương trình nhảy sang lượt kế tiếp trước khi kịp tăng checked.

## 5. Tra mã DH0902 phải trả về gì

- Tra mã DH0902 trên danh sách week (gồm 3 đơn) phải trả về (None, 3).
- Theo quy tắc nghiệp vụ, đơn có trạng thái "Đã hủy" coi như không tồn tại. Dù DH0902 nằm ở vị trí 1, hàm phải bỏ qua đơn này, tiếp tục xét nốt đơn cuối (DH0903, tổng cộng đã xét 3 đơn) rồi kết thúc vòng lặp và trả về None cho vị trí.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi khách có n đơn:

- Trường hợp tốt nhất: xét 1 đơn — xảy ra khi đơn cần tìm nằm ngay ở vị trí đầu tiên (i = 0) và không có trạng thái "Đã hủy".
- Trường hợp xấu nhất: xét n đơn — xảy ra khi hàm phải duyệt hết toàn bộ danh sách, cụ thể trong các tình huống:
  1. Đơn hợp lệ cần tìm nằm ở vị trí cuối cùng (i = n - 1) của danh sách (và không có đơn hợp lệ nào trùng mã ở phía trước).
  2. Mã cần tìm không có trong danh sách.
  3. Mã cần tìm có xuất hiện trong danh sách nhưng chỉ thuộc về đơn có trạng thái "Đã hủy" (coi như không có, hàm vẫn phải duyệt hết n đơn mới trả về None).

## 7. Ba bộ dữ liệu thử

Sử dụng hai danh sách today (4 đơn hoạt động: DH1001..DH1004), week (3 đơn, trong đó DH0902 ở vị trí 1 có trạng thái "Đã hủy", sau đó là DH0903) và danh sách rỗng []:

| Bộ             | Dữ liệu                                                                                   | Kết quả mong đợi       | Kết quả sau khi sửa    |
| -------------- | ----------------------------------------------------------------------------------------- | ---------------------- | ---------------------- |
| Mã có          | find_order(today, "DH1004") (đơn cuối) và find_order(week, "DH0903") (đơn sau đơn đã hủy) | (3, 4) và (2, 3)       | (3, 4) và (2, 3)       |
| Mã không có    | find_order(today, "DH9999") (mã lạ) và find_order(week, "DH0902") (mã của đơn đã hủy)     | (None, 4) và (None, 3) | (None, 4) và (None, 3) |
| Danh sách rỗng | find_order([], "DH1001")                                                                  | (None, 0)              | (None, 0)              |
