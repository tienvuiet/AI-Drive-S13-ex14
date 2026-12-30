# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy review toàn bộ dự án này theo đúng phạm vi, checklist, điều không được làm và mẫu báo cáo trong `docs/reviews/review-checklist.md`, chỉ liệt kê các phát hiện có kèm cách tái hiện và để trống cột phân loại. | Báo cáo gồm 6 phát hiện (`F1`–`F6`) kèm file, dòng, cách tái hiện và cột phân loại để trống. | Đọc trực tiếp `server/index.js` và chạy `npm test` (27/27 pass) để đối chiếu từng phát hiện. |
| 2 | (Chạy lại sau khi sửa checklist) Hãy review toàn bộ dự án này theo đúng phạm vi, checklist, điều không được làm và mẫu báo cáo trong `docs/reviews/review-checklist.md`, chỉ liệt kê các phát hiện có kèm cách tái hiện và để trống cột phân loại. | Báo cáo gồm 6 phát hiện, trong đó `F2` đã bắt được lỗi `reschedule` không kiểm tra giờ mới nằm trong quá khứ. | Kiểm tra `server/index.js:235-262` và xác nhận đúng lỗi đã bỏ sót ở lần 1. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở lần chạy 1 trên `starter-booking-app`, agent bắt được lỗi `POST /api/bookings` cho phép đặt lịch trong quá khứ (`F3`), nhưng bỏ sót lỗi tương tự ở `PATCH /api/bookings/:id/reschedule` (chỉ kiểm tra lịch cũ chưa bắt đầu, không kiểm tra giờ mới có nằm trong quá khứ hay không).
- Phát hiện bằng cách nào: Tự đọc và đối chiếu logic kiểm tra thời gian trong `server/index.js` giữa `POST /api/bookings`, `cancel` và `reschedule`.
- Đã xử lý và kiểm lại ra sao: Bổ sung mục kiểm tra riêng cho cả `create` và `reschedule` vào `docs/reviews/review-checklist.md`, chạy lại review ở hội thoại mới và xác nhận agent đã bắt được lỗi này (`F2` ở lần chạy 2).
