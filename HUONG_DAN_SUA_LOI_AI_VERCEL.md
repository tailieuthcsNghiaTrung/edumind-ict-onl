# EduMind ICT Online – Hướng dẫn kết nối máy chủ ChatGPT (OpenAI) trên Vercel

## 1. Các thay đổi đã thực hiện trong mã nguồn
- Chuyển toàn bộ các endpoint AI (`/api/assistant` và `/api/generate-questions`) trong `api/index.ts` và `backend/server.ts` sang gọi trực tiếp OpenAI Chat Completions API (`/v1/chat/completions`).
- Giữ nguyên toàn bộ dữ liệu học sinh, thống kê tham gia, Firebase và Upstash Redis (không làm mất dữ liệu hiện có).
- Hỗ trợ cấu hình linh hoạt qua biến môi trường trên Vercel (`OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_FALLBACK_MODEL`, `OPENAI_BASE_URL`).

## 2. Các bước cập nhật lên GitHub và Vercel
1. Giải nén và đưa toàn bộ nội dung thư mục `edumind-ict-onl-main` lên repository GitHub (`tailieuthcsNghiaTrung/edumind-ict-onl`, nhánh `main`) đang kết nối với Vercel.
2. Vào **Vercel Dashboard** → chọn dự án `edumind-ict-online` → **Settings** → **Environment Variables**.
3. Thêm các biến sau cho môi trường **Production**:
   - `OPENAI_API_KEY`: Dán mã API key từ OpenAI (`sk-...`).
   - `OPENAI_MODEL`: `gpt-4o-mini` (khuyên dùng vì tốc độ nhanh, chi phí thấp và ổn định; có thể đổi sang `gpt-4o` nếu muốn).
4. Vào tab **Deployments** → chọn bản deploy mới nhất → bấm dấu ba chấm (`...`) → **Redeploy** (bỏ chọn *Use existing Build Cache* nếu có).
5. Đợi trạng thái chuyển sang **Ready**, mở `edumind-tinhoc.vercel.app`, nhấn `Ctrl + F5` và thử lại chức năng **Tạo câu hỏi trắc nghiệm mới bằng AI** hoặc **Trợ lý học tập**.

## 3. Lưu ý xử lý sự cố nhanh
- Nếu báo lỗi **403 / Khóa OPENAI_API_KEY chưa hợp lệ**: Kiểm tra lại xem biến `OPENAI_API_KEY` đã gán đúng cho **Production** và không có khoảng trắng thừa.
- Nếu báo lỗi **429 / insufficient_quota**: Tài khoản OpenAI Platform chưa nạp credit (Billing) hoặc đã dùng hết số dư API.
- Không đưa `OPENAI_API_KEY` vào file `.env` rồi đẩy lên GitHub công khai.
