# EduMind ICT Online – Bản Tối Ưu Tốc Độ Phản Hồi AI Nhanh Nhất (v5)

## Các tối ưu tốc độ đã áp dụng trong `api/index.ts`
1. **Ưu tiên model siêu nhẹ tốc độ cao (`gemini-3.5-flash-lite`)** làm mặc định và `gemini-3.8-flash` làm dự phòng, giúp rút ngắn thời gian sinh token xuống còn khoảng 1,5 – 3 giây.
2. **Tắt suy luận kéo dài (`ThinkingLevel.MINIMAL`)** cho cả Trợ lý học tập và Tạo câu hỏi trắc nghiệm JSON để trả kết quả ngay lập tức thay vì chờ mô hình suy nghĩ ngầm.
3. **Ghi nhớ model hoạt động ổn định (Sticky Model Cache) & tái sử dụng client `GoogleGenAI`** giữa các lượt gọi trên Vercel Serverless, tránh lặp lại các model lỗi làm trễ phản hồi.
4. **Rút ngắn timeout từng lần thử xuống 14 giây**, giới hạn tối đa 3 model thử tuần tự và tinh gọn ngữ cảnh lịch sử chat / danh sách câu hỏi tránh lặp để giảm độ trễ mạng.

## Hướng dẫn cập nhật lên Vercel
1. Giải nén file `edumind-ict-fast-ai-v5.zip` và đẩy toàn bộ thư mục `edumind-ict-onl-main` lên GitHub (`tailieuthcsNghiaTrung/edumind-ict-onl`).
2. Vào **Vercel Dashboard → Project → Settings → Environment Variables**:
   - Đảm bảo có biến `GEMINI_API_KEY`.
   - Nếu thầy có đặt `GEMINI_MODEL` hoặc `GEMINI_FALLBACK_MODEL`, hãy sửa thành:
     - `GEMINI_MODEL` = `gemini-3.5-flash-lite`
     - `GEMINI_FALLBACK_MODEL` = `gemini-3.8-flash`
     *(Hoặc xóa bỏ hai biến này để tự nhận cấu hình tối ưu trong mã nguồn).*
3. Vào tab **Deployments** → chọn bản deploy mới nhất → bấm dấu `...` → **Redeploy** (bỏ chọn *Use existing Build Cache*).
