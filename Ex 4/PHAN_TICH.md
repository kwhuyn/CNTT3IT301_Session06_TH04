# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | choice (str: '1'..'5') | Hiển thị menu 5 chức năng và điều hướng vào chức năng tương ứng | Nhập ngoài '1'..'5': Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| 1. Xem lộ trình | Không cần nhập thêm | In trên 1 dòng theo dạng: 1. <điểm 1> -> 2. <điểm 2> -> ... | Nếu danh sách rỗng: Lộ trình trống. |
| 2. Chèn điểm dừng | pos (str -> int), name (str) | Đã chèn vào vị trí <i> (dịch <k> điểm). | Vị trí không phải số nguyên: Lỗi: Vị trí phải là số nguyên<br>- Vị trí ngoài [1, len + 1]: Lỗi: Vị trí phải từ 1 đến <len + 1><br> Tên rỗng hoặc > 40 ký tự: Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự |
| 3. Xóa điểm dừng | pos (str -> int) | Đã xóa <tên> (dịch <k> điểm). | Vị trí không phải số nguyên: Lỗi: Vị trí phải là số nguyên<br>- Lộ trình rỗng hoặc vị trí ngoài [1, len]: Lỗi: Vị trí phải từ 1 đến <len> |
| 4. Sắp lại lộ trình | sub_choice (str: '1' hoặc '2'), k (str -> int nếu chọn '2') | Chọn 1: Đã đảo ngược (<k> lần đổi chỗ).<br>- Chọn 2: Đã xoay (<k> lần đổi chỗ). |  Menu phụ khác '1', '2': Lựa chọn không hợp lệ.<br>- k không phải số nguyên: Lỗi: Vị trí phải là số nguyên<br>- k ngoài [1, len]: Lỗi: Vị trí phải từ 1 đến <len> |
| 5. Thoát | Không cần nhập thêm | Chúc tài xế giao hàng thuận lợi! và kết thúc chương trình | Không có |

## 2. Luồng chương trình

1. Khởi tạo: Gọi make_route() để nạp 5 điểm dừng mẫu ban đầu vào biến route.
2. Vòng lặp chính (while True):
  Gọi show_menu() in danh sách 5 lựa chọn.
   Đọc chuỗi choice từ người dùng, loại bỏ khoảng trắng thừa (.strip()) và dùng match choice:
     case "1": Kiểm tra nếu route rỗng thì in Lộ trình trống., ngược lại nối từng phần tử kèm số thứ tự từ 1 bằng dấu " -> " và in ra màn hình.
     case "2": Gọi read_pos() để đọc vị trí chèn, đọc tên điểm dừng, sau đó gọi insert_stop(route, pos, name) trong khối try...except ValueError. Nếu thành công in số điểm phải dịch; nếu lỗi in Lỗi: <thông báo>.
     case "3": Gọi read_pos() để đọc vị trí xóa, gọi remove_stop(route, pos) trong khối try...except ValueError. Nếu thành công in tên điểm đã xóa và số điểm dịch; nếu lỗi in Lỗi: <thông báo>.
     case "4": In menu phụ (1. Đảo ngược lộ trình, 2. Bắt đầu từ điểm thứ k) và rẽ nhánh bằng match sub_choice:
       ase "1": Gọi reverse_route(route) và in tổng số lần đổi chỗ.
       case "2": Đọc k qua read_pos() và gọi rotate_route(route, k) trong khối try...except ValueError; in số lần đổi chỗ hoặc thông báo lỗi.
       case _: In Lựa chọn không hợp lệ.
     case "5": In lời chúc tài xế và break để thoát vòng lặp.
     case _: In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.

## 3. Số điểm phải dịch

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | n | n - pos + 1 | 0 (tại vị trí n + 1) | O(n) |
| Xóa | n - 1 | n - pos | 0 (tại vị trí n) | O(n) |

## 4. Xoay bằng ba lần đảo

Chạy tay rotate_route trên 5 điểm mẫu ["Kho Quận 1", "Chợ Bến Thành", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"] với k = 3 (đoạn đầu là 2 phần tử đầu chỉ số 0..1, đoạn sau là 3 phần tử cuối chỉ số 2..4):

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu (chỉ số 0..1) | ["Chợ Bến Thành", "Kho Quận 1", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"] |
| Đảo đoạn sau (chỉ số 2..4) | ["Chợ Bến Thành", "Kho Quận 1", "Thảo Điền", "Landmark 81", "Nhà thờ Đức Bà"] |
| Đảo cả list (chỉ số 0..4) | ["Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền", "Kho Quận 1", "Chợ Bến Thành"] |

Số lần đổi chỗ, bộ nhớ phụ:
- Vì sao ba lần đảo cho đúng kết quả: Gọi đoạn đầu gồm k - 1 phần tử là A và đoạn sau gồm n - k + 1 phần tử là B. Lộ trình ban đầu có dạng AB. Khi đảo riêng từng đoạn ta được A^R B^R. Tiếp tục đảo ngược toàn bộ danh sách (A^R B^R)^R, thứ tự hai khối bị lật ngược thành (B^R)^R (A^R)^R = BA, đưa đoạn từ điểm thứ k lên đầu và giữ nguyên thứ tự nội bộ của từng đoạn.
- Số lần đổi chỗ theo n: Đảo đoạn đầu tốn floor((k - 1) / 2) lần đổi chỗ; đảo đoạn sau tốn floor((n - k + 1) / 2) lần đổi chỗ; đảo toàn bộ danh sách tốn floor(n / 2) lần đổi chỗ. Tổng cộng số lần đổi chỗ xấp xỉ n (tối đa n lần khi n chẵn và k lẻ, độ phức tạp thời gian O(n)).
- Bộ nhớ phụ so với cách cắt lát: Thuật toán chỉ dùng các biến chỉ số nguyên (left, right) và biến tạm khi hoán đổi nên tốn bộ nhớ phụ O(1). Trong khi đó, cách cắt lát route[k-1:] + route[:k-1] phải cấp phát các danh sách bản sao mới, tiêu tốn bộ nhớ phụ O(n).