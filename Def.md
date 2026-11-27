# Mã hóa API
###### Đây là 1 kỹ thuật thay thế các tên hàm dễ đọc bằng các giá trị băm để phần mềm độc hại không lưu trữ các chuỗi nhập khẩu dễ nhận biết
``` Trong quá trình thực thi, mã sẽ giải quyết các hàm hệ thống cần thiết bằng cách đối khớp các giá trị băm với các hàm được xuất khẩu, điều này làm cho việc phân tích ngược và phát hiện tĩnh trở nên khó khăn hơn ```
### Cách thức hoạt động của API hashing
- API là 1 kỹ thuật che giấu mã thường được sử dụng trong phần mềm độc hại để tránh lưu trữ các tên hàm nhập khẩu dễ đọc
- Thay vì nhúng trực tiếp các chuỗi hàm, mã sẽ tính toán mã băm trong quá trình thực thi và so sánh chúng với các kỹ hiệu được xuất khẩu cho đến khi tìm thấy hàm cần thiết
- Thiết kế này làm giảm các dấu hiệu rõ ràng trong phân tích tĩnh và làm cho việc xem xét hàm nhập khẩu trở nên khó khăn hơn
- Kỹ thuật này không làm thay đổi khả năng của chương trình, nhưng nó thay đổi mức độ hiển thị các khả năng đó đối với người bảo mật
- Các nhà phân tích vẫn có thể khôi phục các API đã được giải quyết thông qua mô phỏng, sandbox, kiểm tra bộ nhớ hoặc bằng cách theo dõi logic giải quyết xuất khẩu, nhưng tên dễ đọc sẽ bị ẩn khỏi việc kiểm tra dựa trên chuỗi ký tự đơn giản
### Vì sao phần mềm độc hại sử dụng hàm băm để phân giải API ?
- Kẻ tấn công sử dụng hàm băm để làm cho mã nhị phân khó đọc hơn và làm chậm quá trình phân tích ngược
- Khi bảng nhập khẩu thưa thớt hoặc không có, và tên hàm không được lưu trữ dưới dạng văn bản rõ ràng, những người phòng thủ sẽ mất đi một trong những cách nhanh nhất để hiểu được mẫu phần mềm độc hại dự định truy cập vào những gì
- Điều này hữu ích khi phần mềm độc hại phụ thuộc vào một tập hợp nhỏ các lệnh gọi hệ thống, các thủ tục tải hoặc các chức năng thao tác tiến trình và bộ nhớ
- Hàm băm cũng hỗ trợ tính module. Một quy trình tra cứu băm duy nhất có thể được sử dụng lại trên nhiều mẫu trong khi tên hàm cơ bản vẫn được giữ kín
- Trên thực tế, điều đó có nghĩa là cùng 1 họ hàm có thể thay đổi hành vi giải quyết nhập khẩu mà không cần viết lại phần còn lại của dữ liệu
### Cách các chuyên gia bảo mật phân tích các lệnh gọi API được mã hóa băm
- Lỗ hổng thường chỉ được phát hiện trong quá trình phân tích động, chứ không phải xem xét tĩnh
- Các chuyên gia bảo mật tìm kiếm các mẫu như vòng lặp băm tùy chỉnh, duyệt thư mục xuất, logic so sánh lặp lại và phân giải API ngay trước các hành động nhạy cảm như tấn công chèn mã, duyệt thư mục xuất, logic so sánh lặp lại,...
- Sau khi xác định được thuật toán, các nhà phân tích thường có thể ánh xạ giá trị băm trở lại tên hàm và tái tạo lại tập hợp nhập khẩu
- Vì kỹ thuật này là một lớp né tránh chứ không phải là một lớp bảo vệ, nên các chuyên gia phòng thủ thường kết hợp phân tích bộ nhớ, công cụ đo lường và dữ liệu hành vi để khôi phục các API đã được giải mã và hiểu được ý định
### Các vấn đề bảo mật liên quan đến việc sử dụng hàm băm API
- Việc băm API rất quan trọng vì nó làm suy yếu một trong những lối tắt phát hiện phổ biến nhất: các lệnh nhập có thể đọc được
- Nó không ngăn chặn việc thực thi, nhưng nó có thể trì hoãn việc phân loại, che giấu sự hiện diện của các khả năng đáng ngờ và buộc các nhà bảo vệ phải dựa vào quan sát trong thời gian chạy thay vì chỉ dựa vào việc so khớp chuỗi tĩnh
- Điều đó làm cho nó đặc biệt quan trọng trong các mẫu đã nhằm mục tiêu giảm khả năng hiển thị trong toàn bộ chuỗi tấn công
- Kỹ thuật này cũng nhắc nhở chúng ta rằng việc che giấu mã nguồn và các thủ đoạn độc hại thường đi kèm với nhau
- Khi một chương trình nhị phân chỉ giải quyết các API nhạy cảm trong quá trình thực thi, câu hỏi bảo mật thực sự không phải là liệu các hàm có được đặt tên rõ ràng hay không, mà là các hàm đó được sử dụng để làm gì sau khi chúng được tìm thấy
### Các yếu tố rủi ro và các mối đe dọa
- Việc sử dụng hàm băm API hấp dẫn kẻ tấn công vì nó tăng chi phí phát hiện tĩnh và làm chậm quá trình phân tích hiểu được khả năng của mẫu
- Rủi ro chính không nằm ở bản thân hàm băm, mà là việc che giấu các lệnh nhập khẩu có thể tiết lộ việc chèn tiến trình, can thiệp vào bộ nhớ, duy trì hoạt động hoặc các hành vi rủi ro cao khác

``` Cơ chế lỗi: Hệ thống phòng thủ có thể bỏ sót các khả năng đáng ngờ khi tên nhập khẩu bị ẩn, đặc biệt nếu họ quá phụ thuộc vào các chỉ báo chuỗi hoặc kiểm tra tĩnh hời hợt thay vì phân tích hành vi ```

``` Tác động: Phần mềm độc hại có thể khó phân loại hơn, dễ dàn dựng hơn và có nhiều khả năng xâm nhập vào hệ thống, từ đó làm lộ thông tin đăng nhập hoặc phiên làm việc, dẫn đến hành vi lạm dụng tiếp theo ```

  
