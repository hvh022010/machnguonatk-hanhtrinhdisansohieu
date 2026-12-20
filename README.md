# Mạch nguồn ATK – Hành trình di sản số 5.6

Bản nâng cấp giao diện và PWA trên nền ATK SMART HERITAGE AI 5.4. Giữ các phân hệ hiện có; xem `RELEASE_NOTES_5.6.md` để biết thay đổi.

## Cập nhật lên GitHub Pages
1. Sao lưu repository hiện tại.
2. Giải nén gói và sao chép **toàn bộ nội dung bên trong thư mục `atk-smart-heritage-arvr/`** vào thư mục gốc repository.
3. Ghi đè các file trùng tên và giữ nguyên toàn bộ thư mục `assets/` (bao gồm `assets/arvr/`).
4. Commit/push lên nhánh đang dùng cho GitHub Pages.
5. Chờ deploy hoàn tất; mở website bằng HTTPS và tải lại cứng (Ctrl+F5). Nếu vẫn thấy bản cũ, đóng tab và mở lại để Service Worker cập nhật.

## Lưu ý
- Không xóa thư mục `assets/arvr/` hoặc các tệp dữ liệu hiện có.
- Dữ liệu lưu bằng localStorage/IndexedDB vẫn phụ thuộc trình duyệt và thiết bị.
- GitHub Pages không tự cung cấp backend, đăng nhập quản trị, đồng bộ dữ liệu hay thanh toán.

## AR/VR và dữ liệu
- Tư liệu công khai được cấu hình trong `assets/arvr/manifest.json`.
- Mô hình GLB và panorama phải được thẩm định, có quyền sử dụng và ghi rõ nguồn.
- Không coi mô hình minh họa là phục dựng lịch sử chính xác nếu chưa có hồ sơ xác minh.

## Kiểm tra sau khi cập nhật
- Mở lần lượt: Tổng quan, AI History Guide, Bản đồ, Hành trình di sản, AR/VR, Game lịch sử, QR di tích, ATK LOCAL, ATK JOURNEY và Quản trị.
- Kiểm tra giỏ hàng/giỏ vé và bảng giá công khai.
- Kiểm tra trên cả máy tính và điện thoại.
- Xem `RELEASE_NOTES_5.6.md` để biết các giới hạn vận hành.


## Bản 5.7 – AI & Smart QR
Xem `RELEASE_NOTES_5.7.md` và `backend/README.md` để cấu hình trợ lý AI trực tuyến. QR đã hỗ trợ đủ 13 di tích và danh mục nông sản.

## Phiên bản 6.0 – Quản trị nội dung
Mở mục **Quản trị → Trình biên tập các mảng website** để chỉnh sửa di tích, nông sản, tour, ngân hàng câu hỏi, kho kiến thức AI và mô tả AR/VR. Dùng nút **Xuất toàn bộ dữ liệu** để sao lưu trước khi chỉnh sửa lớn. Bản hiện tại lưu cục bộ trên trình duyệt; để nhiều thiết bị cùng thấy nội dung đã sửa cần tích hợp backend/cơ sở dữ liệu và xác thực quản trị.


## Quản trị trực tuyến v6.2
Xem `backend/README_ONLINE_ADMIN.md` để cấu hình Supabase Auth, cơ sở dữ liệu và quyền quản trị. Nếu chưa cấu hình, CMS tiếp tục chạy ở chế độ cục bộ.
