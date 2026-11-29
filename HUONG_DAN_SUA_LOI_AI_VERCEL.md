# EduMind ICT Online – Bản vá sửa triệt để lỗi kết nối AI trên Vercel

## Nguyên nhân lỗi lặp lại
1. Trong `api/index.ts`, tên model mặc định đang đặt là `gemini-4-hydrogen` và `gemini-3.5-flash-lite` (không tồn tại trên Google Gemini API), đồng thời nhánh dự phòng chỉ thử lại khi gặp lỗi `404`.
2. Trên Vercel, nếu chưa đặt biến `GEMINI_MODEL` (hoặc đặt nhầm model chưa hỗ trợ), mọi yêu cầu tạo câu hỏi AI và Trợ lý học tập đều thất bại.

## Các thay đổi đã sửa trong bản nén này
- Đổi model mặc định sang **`gemini-2.5-flash`** (model chính) và **`gemini-2.5-flash-lite`** / **`gemini-2.0-flash`** (model dự phòng tự động chuyển đổi khi có sự cố).
- Tự động làm sạch khoảng trắng / dấu ngoặc kép thừa trong `GEMINI_API_KEY` khi đọc từ Vercel Environment Variables, tăng timeout lên 45 giây.
- Bổ sung kiểm tra cấu hình AI trực tiếp tại đường dẫn `/api/health` (`aiConfigured: true/false`, `aiPrimaryModel`).

## Các bước cập nhật lên Vercel (Bắt buộc)
1. Giải nén file này và đẩy toàn bộ nội dung thư mục `edumind-ict-onl-main` lên repository GitHub đang liên kết với Vercel (`tailieuthcsNghiaTrung/edumind-ict-online`).
2. Vào **Vercel Dashboard → Project → Settings → Environment Variables**:
   - Kiểm tra biến `GEMINI_API_KEY`: đảm bảo đang bật cho **Production** (và Preview).
   - **Quan trọng:** Nếu trước đây thầy có thêm biến `GEMINI_MODEL` hoặc `GEMINI_FALLBACK_MODEL` với giá trị cũ, hãy **xóa bỏ** chúng (hoặc sửa thành `gemini-2.5-flash` và `gemini-2.5-flash-lite`).
3. Vào tab **Deployments**, chọn bản deploy mới nhất → bấm dấu `...` → **Redeploy** (bỏ chọn *Use existing Build Cache* nếu cần).
4. Sau khi deploy xong, mở trình duyệt vào: `https://edumind-tinhoc.vercel.app/api/health`
   - Nếu thấy `"status": "connected"` và `"aiConfigured": true` là hệ thống đã sẵn sàng.
