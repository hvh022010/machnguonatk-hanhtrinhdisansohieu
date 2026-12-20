# Mạch nguồn ATK – Hành trình di sản số 6.0

## Quản trị nội dung đa mảng
- Bổ sung trình biên tập ATK CMS trong mục Quản trị.
- Quản lý nội dung 13 di tích: sửa tên, mô tả và nguồn; giữ nguyên cấu trúc danh mục lõi 13 điểm.
- Quản lý nông sản: sửa thông tin sản phẩm; thêm và xóa bản ghi tùy chỉnh.
- Quản lý tour: sửa 3 tuyến hiện có; thêm và xóa tuyến tùy chỉnh dạng giới thiệu.
- Quản lý ngân hàng câu hỏi: sửa câu hỏi, 4 lựa chọn, đáp án, giải thích; thêm và xóa câu hỏi tùy chỉnh.
- Quản lý kho kiến thức AI: thêm, sửa, xóa nội dung bổ sung; kết quả được đưa vào tìm kiếm tư liệu nội bộ.
- Quản lý nội dung AR/VR: sửa tên và mô tả từng di tích; chức năng nạp GLB/panorama hiện có vẫn được giữ.
- Xuất/nhập bản sao lưu JSON cho dữ liệu CMS.

## Lưu ý triển khai
- Dữ liệu CMS hiện lưu trong localStorage của trình duyệt quản trị, không đồng bộ sang thiết bị khác và không tự cập nhật repository GitHub Pages.
- Muốn quản trị trực tuyến nhiều thiết bị, đăng nhập an toàn, phân quyền và lưu dữ liệu dùng chung cần triển khai backend/cơ sở dữ liệu; không dùng mật khẩu JavaScript tĩnh làm bảo mật.
- Tư liệu lịch sử, giá tour, nguồn gốc sản phẩm và mô hình AR/VR cần được kiểm chứng trước khi công khai.
- Các chức năng cũ được giữ trong gói: AI History Guide, bản đồ, hành trình, AR/VR, game, QR, nông sản, tour và khu vực vận hành.
