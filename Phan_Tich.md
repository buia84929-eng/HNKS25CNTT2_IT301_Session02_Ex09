Phân tích và thiết kế: khung giờ cao điểm

1. Input / Output
- Hàm parse_hour(text) 
 Đầu vào (kiểu dữ liệu) : str
 Trả về khi hợp lệ : số nguyên int từ 0 đến 23 
 Trả về trong các bẫy : chuỗi thừa khoảng trắng 2 đầu được xử lý bình thường, 
                        chuỗi sai định dạng, giờ hoặc phút ngoài phạm vi thì trả về None

- Hàm count_by_hour(times) 
 Đầu vào (kiểu dữ liệu) : list[str]
 Trả về khi hợp lệ : tuple gồm danh sách 24 số nguyên 
 Trả về trong các bẫy : các chuỗi không hợp lệ và tăng biến đếm lỗi, nếu danh sách trống hoặc lỗi thì cả 24 ô đếm đều bằng 0

- Hàm peak_hour_message(times) 
 Đầu vào (kiểu dữ liệu) : list[str]
 Trả về khi hợp lệ : chuỗi thông báo khung giờ cao điểm, số đơn và số dòng lỗi 
 Trả về trong các bẫy : 2 khung giờ có số đơn bằng nhau thì chọn giờ sớm hơn
                        giờ có 1 chữ số được bổ sung số 0 ở đầu, nếu không có đơn hợp lệ thì trả về thông báo chưa có đơn hàng hợp lệ và dòng lỗi

2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử
- 1 ngày có 24h, từ 0 đến 23. Mỗi ô đếm tương ứng với 1 giờ, nếu đơn hàng hợp lệ thuộc giờ h thì tăng counts[h] lên 1 không cần lưu lại từng đơn hàng
- Sau khi duyệt hết chỉ cần tìm ô có giá trị lớn nhất, số ô luôn cố định là 24 không phụ thuộc vào số lượng đơn hàng 
- Giờ : 9, 13, 20, 21
- Số đơn : 1, 2, 3, 2

3. Các bước kiểm tra trong parse_hour
- dùng strip() xóa khoảng trắng ở 2 đầu
- kiểm tra chuỗi có 5 ký tự hay không
- kiểm tra vị trí số 2 đầu có phải ký tự : hay không 
- kiểm tra 2 ký tự giờ và phút có phải là số từ 0 đến 9 không
- dùng int() để chuyển giờ và phút thành số nguyên 
- kiểm tra giờ phải nằm trong 0h đến 23h và phút 0' đến 59'
- tất cả đúng thì trả về giờ, ngược lại trả về None
- kiểm tra độ dài và dấu : trước khi gọi int() để đảm bảo đúng cấu trúc HH:MM, tránh truy cập vị trí không tồn tại hoặc chuyển đổi dữ liệu sai

4. Mã giả của peak_hour_message
- Hàm peak_hour_message(times):
    counts, invalid = count_by_hour(times)

    peak_hour = 0
    max_count = 0

    Duyệt hour từ 0 đến 23:
        Nếu counts[hour] > max_count:
            max_count = counts[hour]
            peak_hour = hour

    Nếu max_count == 0:
        Trả về thông báo chưa có đơn hàng hợp lệ
        và số dòng lỗi

    Định dạng peak_hour thành hai chữ số

    Trả về thông báo giờ cao điểm,
    số đơn và số dòng lỗi

5. Độ phức tạp
- Hàm parse_hour 
 Thời gian : O(1)
 Bộ nhớ phụ : O(1)

- Hàm count_by_hour 
 Thời gian : O(n)
 Bộ nhớ phụ : O(1)

- Hàm peak_hour_message 
 Thời gian : O(n)
 Bộ nhớ phụ : O(1)
		
- So với cách lưu tất cả các giờ rồi sắp xếp:
 cách sử dụng 24 ô đếm tiết kiệm thời gian, bộ nhớ hơn vì không cần lưu lại từng đơn hàng và không cần thực hiện sắp xếp

6. Thêm khung giờ vắng nhất
- cần bổ sung hai biến min_hour và min_count để lưu giờ có ít đơn nhất và số đơn tương ứng
- khi duyệt 24 ô đếm, chỉ xét những ô có số đơn lớn hơn 0. Nếu số đơn nhỏ hơn giá trị nhỏ nhất hiện tại thì cập nhật hai biến. Nếu có nhiều khung giờ cùng số đơn nhỏ nhất thì có thể ưu tiên chọn khung giờ sớm hơn, tương tự cách tìm giờ cao điểm

- Không cần thay đổi hàm parse_hour và count_by_hour, không cần lưu thêm từng đơn hàng

Độ phức tạp không thay đổi:
- Thời gian: O(n)
- Bộ nhớ phụ: O(1)