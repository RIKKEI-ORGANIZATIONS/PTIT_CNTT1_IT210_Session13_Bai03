1. Tại sao thiếu CascadeType.ALL lại gây ra lỗi TransientObjectException?

Trạng thái Transient (Tạm thời): Khi bạn dùng từ khóa new để tạo ra các đối tượng PrescriptionDetail (Chi tiết đơn thuốc) trong code Java, chúng mới chỉ tồn tại trên RAM máy tính, chưa hề có ID và chưa được lưu xuống Database. Đây gọi là trạng thái Transient.

Nguyên nhân gây lỗi: Khi bạn bảo Hibernate lưu đối tượng cha (session.save(prescription)), Hibernate phát hiện ra đối tượng cha này đang "ôm" (tham chiếu) một danh sách các đối tượng con (details) ở trạng thái Transient. Để bảo toàn tính toàn vẹn dữ liệu, Hibernate không cho phép một bản ghi trong DB trỏ tới một bản ghi không tồn tại. Nếu không có lệnh chỉ định tự động lưu các đối tượng con, Hibernate sẽ "từ chối hiểu" và ném ra lỗi TransientObjectException.

Giải pháp: Thêm CascadeType.ALL (hoặc CascadeType.PERSIST/MERGE). Từ khóa này đóng vai trò như một "hiệu ứng dây chuyền", báo cho Hibernate biết: "Hãy lấy hành động của thằng Cha (Lưu, Xóa, Cập nhật) áp dụng y hệt cho toàn bộ thằng Con".

2. Tại sao nên dùng FetchType.LAZY cho danh sách chi tiết thuốc?

FetchType.LAZY (Tải chậm/Tải lười) là cơ chế tối ưu hiệu năng quan trọng.

Một đơn thuốc có thể có hàng chục chi tiết. Nếu bạn dùng FetchType.EAGER (Tải ngay lập tức), mỗi khi bạn truy vấn lấy thông tin cơ bản của một Đơn thuốc (ví dụ chỉ để hiển thị danh sách tên bệnh nhân trên màn hình tổng quan), Hibernate sẽ tự động join bảng và kéo toàn bộ hàng chục chi tiết thuốc đó lên RAM. Việc này gây lãng phí bộ nhớ và làm chậm hệ thống không cần thiết.

Với LAZY, dữ liệu chi tiết chỉ được query từ Database lên khi và chỉ khi bạn thực sự gọi hàm prescription.getDetails().