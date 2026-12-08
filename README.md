# Hệ thống Luyện Đề Tiếng Anh Trực Tuyến — Trường THPT Hàm Rồng

Website luyện đề Tiếng Anh 10 (mặc định **Mã đề 1008**) thiết kế đơn giản với 2 màu chủ đạo **Xanh - Trắng**, tối ưu chống gian lận và hỗ trợ lưu điểm về **Google Sheet**.

## Tính năng chính
- **Đăng nhập học sinh**: Họ tên, Số điện thoại, Lớp, chọn Mã đề.
- **Chống gian lận**:
  - Chỉ hiển thị **1 câu hỏi mỗi lần** trong 1 module (hạn chế chụp ảnh gửi AI).
  - Hoàn thành **lần lượt** từng phần (Phần 1 → Phần 5).
  - **Đảo phương án trả lời (A, B, C, D)** ngẫu nhiên mỗi lần đăng nhập.
  - Bắt buộc **Full Screen**, cảnh báo & đếm số lần thoát toàn màn hình / chuyển tab, chặn chuột phải & sao chép trong lúc thi.
- **Chống mất dữ liệu khi rớt mạng**: Tự động lưu toàn bộ tiến độ, đáp án và thời gian còn lại vào `localStorage` để khôi phục ngay khi mở lại.
- **Quy trình học 6 bước**: Làm bài → Kết quả & Tải file PDF → Xem phần chữa đề chi tiết → Học 50 từ vựng tích hợp âm thanh (Web Speech API) → Làm bài tập từ vựng bổ sung → Kết thúc & Gửi điểm về Google Sheet.

## Cấu trúc nâng cấp "Mỗi lần nâng cấp là 1 đề"
1. Tạo file đề mới trong `exams/<ma_de>.js` (theo mẫu `exams/1008.js`).
2. Khai báo mã đề mới trong `exams/exam-registry.js` và nhúng `<script src="exams/<ma_de>.js"></script>` trong `index.html`.
3. Đẩy lên GitHub để Netlify tự động deploy phiên bản mới.

## Kết nối Google Sheet
1. Mở Google Sheet kết quả: `https://docs.google.com/spreadsheets/d/1WG8kpVO8rexirO8d2sI7N8VNAGouR5cfAImRMTzReXo/edit`
2. Vào **Extensions → Apps Script**, dán nội dung file `google-apps-script/Code.gs`.
3. Chọn **Deploy → New deployment → Web app** (Execute as: *Me*, Who has access: *Anyone*).
4. Copy URL Web App dán vào `googleSheetsWebhookUrl` trong `js/config.js`.
