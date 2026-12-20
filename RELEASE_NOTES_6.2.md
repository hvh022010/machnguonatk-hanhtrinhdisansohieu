# Mạch nguồn ATK – v6.2 Quản trị trực tuyến

- Bổ sung đăng nhập quản trị Supabase Auth.
- Bổ sung đồng bộ dữ liệu CMS dùng chung cho di tích, nông sản, tour, game, AI và mô tả AR/VR.
- Website công khai tải nội dung CMS đã xuất bản.
- Chỉ user có app_metadata.role=admin được ghi dữ liệu thông qua Row Level Security.
- Bổ sung cấu hình mẫu `assets/atk-cloud-config.js`, SQL và hướng dẫn thiết lập.
- Giữ chế độ localStorage làm phương án chạy thử khi chưa cấu hình backend.

Lưu ý: cần người vận hành tạo dự án Supabase, chạy SQL, cấp role admin và điền URL/anon key trước khi đồng bộ trực tuyến hoạt động. Không chứa thông tin đăng nhập hoặc secret trong gói này.
