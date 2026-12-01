# Phân tích lỗi hàm `find_order`

## 1. Lỗi điều kiện dừng vòng lặp (`i < len(orders) - 1`)
- Với danh sách 4 đơn hôm nay (`len(orders) = 4`), điều kiện `i < 3` chỉ cho biến `i` chạy các giá trị: **0, 1, 2**.
- Đơn đứng cuối cùng ở vị trí `i = 3` (**DH1004**) không bao giờ được xét tới. Cần sửa điều kiện thành `i < len(orders)`.

## 2. Bảng chạy tay tra `DH0903` trên danh sách `week`
| Lượt lặp | `i` (đầu lượt) | Đơn đang xét | `checked` (cuối lượt) | `i` (cuối lượt) | Diễn biến |
| :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | 0 | `DH0901` (Đã giao) | 1 | 1 | Không khớp mã, tăng `i` lên 1 |
| 2 | 1 | `DH0902` (Đã hủy) | 1 | 1 | Gặp `continue`, nhảy thẳng lên đầu vòng lặp |
| 3 | 1 | `DH0902` (Đã hủy) | 1 | 1 | Tiếp tục gặp `continue`, không đổi `i` |
| ... | 1 | `DH0902` (Đã hủy) | 1 | 1 | Lặp vô tận |

- **Từ lượt lặp thứ 2 trở đi**, giá trị `i = 1` không còn thay đổi.
- **Nguyên nhân không dừng:** Khi gặp đơn `"Đã hủy"`, lệnh `continue` bỏ qua toàn bộ phần thân phía dưới (bao gồm cả `i += 1`), khiến điều kiện `i < len(orders) - 1` luôn đúng (`1 < 2`) và tạo thành vòng lặp vô tận.

## 3. Khắc phục lệnh `continue` bỏ qua `i += 1`
- Dòng lệnh gây lỗi là `continue` nằm trước `i += 1`.
- **Viết lại phần thân vòng lặp** (cộng `checked` ngay khi đọc đơn, dùng `if/else` thay cho `continue` và luôn tăng `i` ở cuối):
```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
