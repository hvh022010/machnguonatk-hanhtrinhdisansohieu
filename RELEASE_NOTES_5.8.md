# Mạch nguồn ATK – Hành trình di sản số · 5.8 AR/VR

## Phần bổ sung
- Giữ nguyên các phân hệ và dữ liệu có trong bản 5.7.
- Hoàn thiện luồng tư liệu AR/VR cho 13 mã di tích đã có trong `assets/arvr/manifest.json`.
- Sửa điều kiện vào WebXR để panorama công khai trong manifest cũng có thể mở VR, không chỉ ảnh nạp cục bộ.
- Thêm chức năng tải mô hình GLB và ảnh panorama đã lưu cục bộ.
- Thêm chức năng tải mẫu manifest gồm đủ 13 di tích.
- Thêm lối tắt quản lý AR/VR trong khu vực Quản trị.

## Cách đưa tư liệu lên GitHub Pages
1. Mở mục **AR / VR**, chọn di tích và nạp mô hình `.glb` hoặc ảnh panorama 360° (JPG/PNG/WebP).
2. Dùng nút tải tư liệu trong từng khung để tải tệp từ trình duyệt về máy.
3. Trong repository, tạo thư mục `assets/arvr/<ma-di-tich>/`. Ví dụ `assets/arvr/tin/model.glb` và `assets/arvr/tin/panorama.jpg`.
4. Tải mẫu manifest, điền đường dẫn tương ứng vào `model` và `panorama` của từng di tích, sau đó lưu thành `assets/arvr/manifest.json`. Đường dẫn tính từ thư mục `assets/arvr/`.
5. Commit và push lên nhánh GitHub Pages đang dùng.

## Lưu ý
- IndexedDB chỉ lưu tư liệu trên trình duyệt/thiết bị đã nạp; không đồng bộ nhiều thiết bị và không tự tải lên GitHub.
- WebAR cần HTTPS và thiết bị/trình duyệt tương thích; một số thiết bị Android cần ARCore. WebXR VR cần trình duyệt, HTTPS và thiết bị hỗ trợ.
- Mô hình, ảnh 360° và nội dung lịch sử phải có quyền sử dụng và được kiểm chứng trước khi công khai.
- Bản này không thêm backend, đăng nhập quản trị hoặc đồng bộ máy chủ.
