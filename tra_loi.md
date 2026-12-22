

- Khi .overlay chưa được đặt z-index, nó có thứ tự lớp mặc định auto trong khi đó header có z-index: 10 nên phần đầu trang được vẽ phía trên lớp phủ vì vậy tên phòng khám vẫn nhận được thao tác nhấn khi kiểm tra phần tử được chọn là p class= site-name Nha khoa Răng Xinh 

- Nếu bỏ position của .dialog thì nút "đóng" sẽ không có nữa .dialog  làm điểm tựa vì liên kết đang có position: absolute nút sẽ tìm phần tử định vị gần nhất ở trong trang này điểm tựa sẽ là .overlay tại vì nó có  có position: fixed. Nếu không có phần tử định vị nào gần hơn  nút sẽ tham chiếu đến block chứa ban đầu của khung nhìn 
