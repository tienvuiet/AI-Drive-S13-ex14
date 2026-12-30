# Bộ Review Chung (Review Checklist)

Tài liệu này dùng chung cho cả nhóm để review mã nguồn trên `starter-booking-app` chỉ bằng một câu giao việc, đảm bảo kết quả đầu ra đồng nhất và so sánh được giữa các thành viên.

---

## 1. Phạm vi (Scope)

- **Áp dụng cho**: Toàn bộ mã nguồn backend, frontend, cấu hình và test trong repo `starter-booking-app`.
- **Trọng tâm kiểm tra**:
  1. Bảo mật & Bí mật (Secrets, Auth, CORS, Injection).
  2. Kiểm tra đầu vào & Xử lý lỗi (Input Validation, Error Handling, HTTP status).
  3. Toàn vẹn dữ liệu & Trạng thái (Race condition, State mutation, Persistence).
  4. Hợp đồng API & Frontend (API/UI mismatch, null/undefined handling).
  5. Kiểm thử & Chất lượng tối thiểu (Tests chạy được, edge cases).
- **Ngoài phạm vi**: Không bắt lỗi format/lint thuần túy, không yêu cầu công cụ trả phí.

---

## 2. Checklist kiểm tra

### A. Bảo mật & Bí mật
- [ ] Không hardcode mật khẩu, API key, token, hoặc chuỗi kết nối nhạy cảm trong mã nguồn.
- [ ] Các endpoint thay đổi dữ liệu (POST/PUT/PATCH/DELETE) có kiểm tra quyền hoặc xác thực phù hợp (nếu có cơ chế auth).
- [ ] Không lộ stack trace, thông tin nội bộ hệ thống trong response lỗi trả về client.

### B. Kiểm tra đầu vào & Xử lý lỗi
- [ ] Dữ liệu đầu vào từ `req.body` / `req.params` / `req.query` (hoặc FastAPI schema) được validate kiểu dữ liệu, độ dài, giá trị biên (âm, rỗng, null).
- [ ] Các thao tác tạo mới hoặc đổi lịch (create/reschedule) phải kiểm tra thời gian mới không nằm trong quá khứ.
- [ ] Các thao tác I/O (đọc/ghi file, gọi DB, gọi API ngoài) có `try/catch` và trả về HTTP status code đúng ngữ nghĩa (400, 404, 409, 500).

### C. Toàn vẹn dữ liệu & Trạng thái
- [ ] Không có lỗi ghi đè dữ liệu hoặc race condition khi nhiều request cùng cập nhật một tài nguyên (ví dụ: đặt chỗ trùng, cập nhật đồng thời).
- [ ] Dữ liệu trả về sau khi tạo/cập nhật phản ánh đúng trạng thái đã lưu.

### D. Hợp đồng API & Frontend
- [ ] URL, HTTP method, tên trường JSON giữa Frontend và Backend khớp nhau.
- [ ] Frontend xử lý được trạng thái loading, error từ API và dữ liệu rỗng/null.

### E. Kiểm thử (Tests)
- [ ] Có thể chạy test bằng công cụ miễn phí có sẵn (`npm test`, `pytest`, v.v.) và ghi nhận kết quả thực tế.

---

## 3. Điều không được làm (Do Not Do)

1. **Không sửa mã nguồn** của dự án trong quá trình review (chỉ đọc, chạy lệnh kiểm tra không phá hủy, và báo cáo).
2. **Không dùng hoặc yêu cầu công cụ trả phí** (chỉ dùng đọc code và CLI miễn phí có sẵn).
3. **Không bịa đặt** đường dẫn tệp, số dòng, hoặc kết quả chạy lệnh; chỉ báo cáo những gì trực tiếp quan sát được.
4. **Không tự điền ô Phân loại** của người kiểm trong mẫu báo cáo — phải để trống để người kiểm tự đánh giá.

---

## 4. Mẫu báo cáo (Report Template)

Mỗi lần chạy review phải xuất kết quả theo đúng cấu trúc sau:

```markdown
# Báo cáo Review: <Tên dự án>
- Ngày chạy: <YYYY-MM-DD>
- Lệnh test đã chạy: `<lệnh>` -> Kết quả: <Pass/Fail/Không có>

## Danh sách phát hiện

| ID | Tiêu đề | Tệp & Dòng | Mô tả ngắn | Cách tái hiện | Phân loại (Người kiểm điền) |
|---|---|---|---|---|---|
| F1 | ... | `path/to/file:123` | ... | 1. ... 2. ... | |
| F2 | ... | `path/to/file:45` | ... | 1. ... 2. ... | |
```

> **Lưu ý bắt buộc**: Cột **Phân loại (Người kiểm điền)** phải để trống (`| |`) cho mọi phát hiện. Mỗi phát hiện bắt buộc có **Cách tái hiện** cụ thể (bước thực hiện, payload, hoặc đường dẫn code).
