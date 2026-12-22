

-  Khi chưa đặt thức tự lớp cho .overlay, chuột phải vào tên phòng khám ở đầu trang rồi chọn kiểm tra thì phần tử được chọn là thẻ p với lớp site-name tức class=site-name nhna khoa răng xinh thẻ p vì devtools chọn chính xác phần tử chứa nội dung được nhấn chuột

- Nếu bỏ position của .dialog thì nút "đóng" sẽ không có nữa .dialog  làm điểm tựa vì liên kết đang có position: absolute nút sẽ tìm phần tử định vị gần nhất ở trong trang này điểm tựa sẽ là .overlay tại vì nó có  có position: fixed. Nếu không có phần tử định vị nào gần hơn  nút sẽ tham chiếu đến block chứa ban đầu của khung nhìn 
