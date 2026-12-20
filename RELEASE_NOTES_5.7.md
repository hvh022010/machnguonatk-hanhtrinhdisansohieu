# Mạch nguồn ATK 5.7

## AI History Guide 3.0
- Nâng cấp truy xuất kho tri thức theo điểm di tích, nông sản và ngân hàng câu hỏi.
- Xếp hạng tư liệu theo mức liên quan, trả lời theo căn cứ và báo thiếu dữ liệu khi không đủ bằng chứng.
- Hỗ trợ máy chủ AI riêng qua endpoint `/api/ask`; có mẫu Cloudflare Worker dùng OpenAI Responses API.
- Không lưu khóa API trong trình duyệt; chế độ nội bộ vẫn chạy khi chưa cấu hình máy chủ.

## Smart QR 2.0
- Tạo QR riêng cho toàn bộ 13 di tích và từng sản phẩm trong danh mục ATK LOCAL.
- QR mở đúng nội dung qua deep-link `#qr-site-<id>` hoặc `#qr-product-<id>`.
- Có nút tải ảnh QR và nút tạo QR ngay trên thẻ di tích/sản phẩm.
- Ghi rõ QR sản phẩm chỉ là liên kết thông tin, không phải tem chống giả hoặc chứng nhận nguồn gốc.

## Cấu hình
- `assets/atk-ai-config.js`: URL máy chủ AI, để trống mặc định.
- `backend/worker.js`: mẫu máy chủ AI; cần tự triển khai và cấu hình secret trước khi AI trực tuyến hoạt động.
