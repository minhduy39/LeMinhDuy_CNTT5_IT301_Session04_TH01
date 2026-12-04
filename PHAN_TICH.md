# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng| Dữ liệu nhập (kiểu)| Kết quả in ra khi hợp lệ         | Thông báo trong các bẫy                              |
|----------|--------------------|----------------------------------|------------------------------------------------------|
|1         |Không nhập          |Mỗi hóa đơn một dòng có số thứ tự |Lịch sử rỗng: Chưa có hóa đơn nào                     |
|2         |Số tiền(str)        |Đã thêm hóa đơn                   |Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000 |
|3         |Ngưỡng(str)         |Có k hóa đơn từ (ngưỡng) trở lên  |Lỗi: Ngưỡng phải là số nguyên dương                   |
|4         |Không nhập          |Hóa đơn lớn nhất: (tiền)          |Lịch sử rỗng: Chưa có hóa đơn nào                     | 
|Menu      |Lựa chọn            |Chạy chức năng từ 1-5             |Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5    |

## 2. Luồng chương trình
bills = bản sao lịch sử mẫu
lặp mãi:
    in menu, đọc lựa chọn (bỏ khoảng trắng hai đầu)
    "1": rỗng -> báo rỗng; không thì in từng hóa đơn + điểm + hạng
    "2": đọc số tiền; add_bill; ValueError thì in "Lỗi: ..."; không thì in điểm mới
    "3": đọc ngưỡng, kiểm tra; count_big; in kết quả
    "4": rỗng -> báo rỗng; không thì in largest
    "5": in lời chào, thoát vòng lặp
    ngược lại: in "Lựa chọn không hợp lệ..." rồi lặp lại

## 3. Ba hàm đệ quy

| Hàm          | Trường hợp cơ sở | Bước đệ quy                                    | Vì sao dừng                                       |
|--------------|------------------|------------------------------------------------|---------------------------------------------------|
| total_points |List rỗng trả 0   |bills[0] // 10000 + total_points(bills[1:])     |Mỗi lần gọi list ngắn đi 1 phần tử, cuối cùng rỗng |
| count_big    |List rỗng trả 0   |Gọi bills[1:], cộng 1 nếu bills[0] >= threshold |Mỗi lần gọi list ngắn đi 1 phần tử, cuối cùng rỗng |
| largest      |Rỗng trả None     |Gọi bills[1:], lưu vào rest, trả số lớn hơn     |Mỗi lần gọi list ngắn đi 1 phần tử, cuối cùng rỗng |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):
total_points([45000, 120000, 59000]) = 4 + total_points([120000, 59000]) = 12 + total_points([59000])= 5 + total_points([]) = 0
quay lên: 0 -> 5 -> 17 -> 21
## 4. Hội viên có 5.000 hóa đơn
Mỗi phần tử tốn một tầng gọi, nên 5.000 hóa đơn cần khoảng 5.000 tầng. Python mặc định giới hạn độ sâu đệ quy khoảng 1.000, nên chương trình báo RecursionError và các chức năng 1 (điểm), 2, 3, 4 sẽ lỗi. Ngoài ra mỗi lát cắt bills[1:] sao chép list, tổng O(n²) phần tử. Với vài trăm hóa đơn (như test 500) thì ổn; với nhiều hơn thì nên dùng vòng lặp.