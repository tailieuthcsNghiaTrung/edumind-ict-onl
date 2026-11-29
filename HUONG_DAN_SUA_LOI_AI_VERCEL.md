# EduMind ICT Online – bản vá AI cho Vercel

## Thay đổi trong bản vá
- Cấu hình thời gian chạy tối đa 60 giây cho Vercel Function `api/index.ts`.
- Giữ nguyên mã giao diện, ngân hàng câu hỏi, Firebase và các chức năng hiện có.
- Không nhúng API key vào mã nguồn.

## Cài đặt trên Vercel
1. Giải nén và đưa nội dung thư mục `edumind-ict-onl-main` lên đúng repository GitHub đang kết nối với Vercel (hoặc cập nhật các tệp đã sửa).
2. Trong Vercel: Project → Settings → Environment Variables.
3. Kiểm tra biến `GEMINI_API_KEY` có tồn tại, đúng giá trị API key của Google AI Studio và được bật cho Production. Không gửi API key cho người khác.
4. Nếu sửa/thêm biến môi trường, cần tạo deployment mới (Redeploy) để biến có hiệu lực.
5. Deploy xong, mở `https://TEN-MIEN-CUA-THAY/api/health`. Kết quả đúng phải là JSON có `status: "connected"`.
6. Thử lại chức năng Tạo câu hỏi AI. Nếu vẫn lỗi, vào Vercel → Project → Deployments → chọn deployment mới nhất → Functions/Logs, xem lỗi của `api/index.ts`.

## Lưu ý chẩn đoán
- Nếu `/api/health` không trả JSON `status: connected`, lỗi nằm ở định tuyến hoặc khởi chạy Vercel Function; cần xem Runtime Logs.
- Nếu `/api/health` hoạt động nhưng tạo câu hỏi báo thiếu `GEMINI_API_KEY`, cần cấu hình biến môi trường.
- Nếu API trả lỗi 401/403, kiểm tra API key và quyền truy cập.
- Nếu API trả lỗi 429, đã chạm giới hạn/quota của Google Gemini.
- Không đưa `GEMINI_API_KEY` vào file `.env` rồi commit lên GitHub.

Bản vá cấu hình thời gian hàm không thể tự tạo hoặc khôi phục API key, và không thể xác nhận deployment Vercel từ mã nguồn offline.
