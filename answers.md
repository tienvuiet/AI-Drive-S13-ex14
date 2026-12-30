# Báo cáo Bài tập 14 - Session 13: Lời giao review dùng lại được cho cả nhóm

## 1. Lời giao một câu dùng lại được

> Hãy review toàn bộ dự án này theo đúng phạm vi, checklist, điều không được làm và mẫu báo cáo trong `docs/reviews/review-checklist.md`, chỉ liệt kê các phát hiện có kèm cách tái hiện và để trống cột phân loại.

---

## 2. Kết quả chạy ở hội thoại mới trên `starter-booking-app`

- **Lệnh test**: `npm test` (`node --test`) -> **Pass 27/27 tests** (xem `evidence/test-results.txt`).
- **Số phát hiện (Lần 1)**: 6 phát hiện (`F1`–`F6`), mỗi phát hiện đều có cách tái hiện và để trống cột phân loại.

---

## 3. Bảng kiểm phát hiện & Tính tỉ lệ đúng

Kiểm tra 6 phát hiện từ `starter-booking-app` (Lần 1):

| ID | Phát hiện | Phân loại | Ghi chú kiểm chứng |
|---|---|---|---|
| F1 | Thiếu xác thực & kiểm tra quyền trên API thay đổi dữ liệu (`server/index.js:107-285`) | **Đúng** | Đúng thực tế: không có auth/owner check. |
| F2 | Nguy cơ race condition khi đặt đơn lẻ / đổi giờ (`server/index.js:135-141, 274-281`) | **Đúng** | Đúng thực tế: `clashStmt.get` và `INSERT`/`UPDATE` không nằm trong `BEGIN IMMEDIATE`. |
| F3 | Cho phép tạo lịch đặt trong quá khứ (`server/index.js:124-138`) | **Đúng** | Đúng thực tế: chỉ kiểm tra format ngày và giờ, không kiểm tra quá khứ. |
| F4 | Lỗi không được bắt trong async request handler (`server/index.js:76, 184-187`) | **Đúng** | Đúng thực tế: `throw error` trong `createServer(async ...)` không có `try/catch` tổng. |
| F5 | Frontend không xử lý lỗi khi tải danh sách phòng (`src/BookingForm.jsx:20-24`) | **Đúng** | Đúng thực tế: `fetch('/api/rooms')` thiếu kiểm tra `response.ok` và `.catch()`. |
| F6 | Đọc request body không giới hạn kích thước (`server/index.js:108-109, 200-201, 249-250`) | **Đúng** | Đúng thực tế: `for await (const chunk of request) raw += chunk;` không giới hạn byte. |

- **Tỉ lệ đúng**: **6 / 6 = 100%**.

---

## 4. Lỗi bỏ sót, cập nhật checklist và kết quả chạy lại

- **Lỗi bỏ sót tìm được khi tự kiểm tra**:
  Trong `PATCH /api/bookings/:id/reschedule` (`server/index.js:269-271`), server chỉ kiểm tra lịch *cũ* chưa bắt đầu (`isBookingNotStarted(existing, ...)`), nhưng **không kiểm tra `startTime` mới** có nằm trong quá khứ hay không. Nếu hôm nay là `15:00` và có lịch lúc `16:00-17:00`, người dùng vẫn có thể đổi giờ về `09:00-10:00` cùng ngày (đã qua).
- **Cập nhật `docs/reviews/review-checklist.md`**:
  Đã thêm mục kiểm tra vào phần **B. Kiểm tra đầu vào & Xử lý lỗi**:
  `- [ ] Các thao tác tạo mới hoặc đổi lịch (create/reschedule) phải kiểm tra thời gian mới không nằm trong quá khứ.`
- **Khác biệt sau khi chạy lại (Lần 2)**:
  Ở lần chạy lại trên `starter-booking-app` với cùng lời giao một câu trong hội thoại mới, agent đã phát hiện chính xác lỗi bỏ sót này tại **F2**: *"Đổi giờ lịch (`reschedule`) không kiểm tra giờ mới nằm trong quá khứ (`server/index.js:235-262`)"* kèm cách tái hiện cụ thể.
