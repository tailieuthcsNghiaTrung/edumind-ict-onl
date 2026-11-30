# EduMind ICT Online – Cấu hình Google Gemini API Chuẩn Mới Nhất (Tháng 11/2026)

## Tại sao trước đây bị lỗi 404 khi gọi Gemini?
- Các model cũ như `gemini-1.5-flash`, `gemini-2.0-flash`, `gemini-2.5-flash` và `gemini-2.5-flash-lite` đã bị Google ngừng hỗ trợ (deprecated) cho tài khoản/dự án mới.
- Các model **Google Gemini Miễn Phí (Free Tier) đang hoạt động chính thức** trên Google AI Studio hiện nay là:
  - `gemini-3.8-flash` (Khuyên dùng – nhanh, mạnh, miễn phí)
  - `gemini-3.5-flash-lite` (Siêu nhẹ, hạn mức cao, miễn phí)
  - `gemini-3.6-flash` (Miễn phí)
  - `gemini-4-hydrogen` (Thế hệ Gemini 4 miễn phí)
  - `gemini-3.1-flash-lite` (Dự phòng miễn phí)

## Các bước cập nhật lên Vercel để chạy 100% bằng Gemini
1. Giải nén file `edumind-ict-gemini-2026-v4.zip` và đẩy toàn bộ thư mục `edumind-ict-onl-main` lên GitHub (`tailieuthcsNghiaTrung/edumind-ict-onl`).
2. Vào **Vercel Dashboard → Project → Settings → Environment Variables**:
   - Đảm bảo có biến `GEMINI_API_KEY` (lấy miễn phí tại **https://aistudio.google.com/apikey**, không cần thẻ tín dụng).
   - **Quan trọng:** Nếu trước đây thầy có tạo biến `GEMINI_MODEL` hoặc `GEMINI_FALLBACK_MODEL` mang giá trị cũ (`gemini-2.0-flash` hoặc `gemini-2.5-flash`), hãy **xóa bỏ** 2 biến đó hoặc sửa thành:
     - `GEMINI_MODEL` = `gemini-3.8-flash`
     - `GEMINI_FALLBACK_MODEL` = `gemini-3.5-flash-lite`
3. Vào tab **Deployments** → bấm dấu `...` ở bản deploy mới nhất → **Redeploy** (bỏ chọn *Use existing Build Cache*).
4. Kiểm tra tại `https://edumind-tinhoc.vercel.app/api/health`: nếu thấy `"aiPrimaryModel": "gemini-3.8-flash"` và `"gemini": true` là hoàn tất.
