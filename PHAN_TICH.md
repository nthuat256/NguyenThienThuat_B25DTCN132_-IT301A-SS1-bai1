# PHÂN TÍCH LỖI – IT301 SESSION 01 BÀI 01

## 1. Lỗi điều kiện vòng lặp

Mã cũ dùng:

    while i < len(orders) - 1:

Với danh sách 4 đơn, len(orders) - 1 bằng 3. Điều kiện i < 3 nên i chỉ nhận 0, 1, 2. Đơn vị trí 3 (DH1004) không bao giờ được xét.

Sửa thành while i < len(orders): để i chạy từ 0 đến len(orders) - 1.

## 2. Vòng lặp vô hạn khi gặp đơn đã hủy

Khi tra DH0903 trên danh sách tuần trước, mã cũ chạy:

| Lượt | i | checked | Đơn đang xét | Diễn biến |
|---|---:|---:|---|---|
| 1 | 0 | 1 | DH0901 – Đã giao | Không khớp, i tăng lên 1 |
| 2 | 1 | 1 | DH0902 – Đã hủy | continue quay lại đầu vòng lặp |
| 3 | 1 | 1 | DH0902 – Đã hủy | Lặp lại continue |
| 4 trở đi | 1 | 1 | DH0902 – Đã hủy | i không thay đổi |

Từ lượt 2 trở đi i không thay đổi. Lệnh continue bỏ qua phần còn lại của lượt lặp, bao gồm i += 1. Vì i luôn bằng 1 nên điều kiện vòng lặp luôn đúng và chương trình không dừng.

Cách sửa: không dùng continue để bỏ qua việc tăng i. Trong hàm mới, mỗi lượt đều tăng checked, kiểm tra đơn hợp lệ rồi thực hiện i += 1.

## 3. Đếm đơn đã xét

Quy ước yêu cầu mỗi đơn được đọc đều tính vào checked, kể cả đơn đã hủy.

Trong mã cũ, đơn đã hủy không được cộng checked vì kiểm tra trạng thái và continue đứng trước checked += 1.

Trong hàm sửa, checked += 1 đặt đầu mỗi lượt nên đơn đã hủy cũng được tính.

## 4. Tra đơn đã hủy

Tra DH0902 phải trả về:

    (None, 3)

DH0902 ở vị trí 1 có trạng thái "Đã hủy", vì vậy không được trả về vị trí 1. Hàm vẫn tính đơn này vào số đã xét và duyệt tiếp đến hết danh sách.

## 5. Số đơn đã xét

Với danh sách n đơn:
- Tốt nhất: 1 đơn, khi mã cần tìm ở vị trí đầu và đơn không bị hủy.
- Xấu nhất: n đơn, khi mã nằm cuối danh sách, không tồn tại hoặc mã cần tìm chỉ có đơn đã hủy.

Tìm kiếm tuần tự có số bước tốt nhất 1 và xấu nhất n.

## 6. Ba bộ dữ liệu kiểm thử

### Bộ 1 – Mã có

    orders = [
        {"code": "DH1001", "status": "Đang giao"},
        {"code": "DH1002", "status": "Đã giao"}
    ]
    find_order(orders, "DH1002")

Kết quả mong đợi: (1, 2).

### Bộ 2 – Mã không có

    orders = [
        {"code": "DH1001", "status": "Đang giao"},
        {"code": "DH1002", "status": "Đã giao"}
    ]
    find_order(orders, "DH9999")

Kết quả mong đợi: (None, 2).

### Bộ 3 – Danh sách rỗng

    find_order([], "DH1001")

Kết quả mong đợi: (None, 0).

Ba bộ kiểm thử này kiểm tra tìm thấy, không tìm thấy và danh sách rỗng. Cần kiểm tra thêm đơn cuối và đơn đã hủy vì đây là các lỗi đặc thù của mã cũ.

## 7. Kết quả chạy kịch bản

Sau khi sửa, python tra_cuu.py phải in:

    Tra DH1002: (1, 2)
    Tra DH1004: (3, 4)
    Tra DH9999: (None, 4)
    Danh sách rỗng: (None, 0)
    Tra DH0903: (2, 3)
    Tra DH0902: (None, 3)

Tệp kiem_tra.py được giữ nguyên theo yêu cầu. Hàm mới duyệt từ đầu đến cuối, tăng i ở mọi lượt và trả về None khi không tìm thấy.
