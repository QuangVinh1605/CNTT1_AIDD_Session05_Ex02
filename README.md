# S05 Bài 02 - Quy ước chung chung làm mất dữ liệu

## 1. Bảng đối chiếu `AGENTS.md` và hiện trạng ban đầu

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (lưu vết dữ liệu) | `AGENTS.md` ghi chung chung `"Dữ liệu phải an toàn, không làm mất thông tin quan trọng."`; khi hủy, `server/index.js` chạy `DELETE FROM bookings WHERE id = ?`, dòng `id = 1` biến mất khỏi bảng `bookings` (bảng chưa có cột `cancelled_at`) | Quy ước ghi rõ bảng `bookings` có cột `cancelled_at TEXT`; hủy lịch không xóa dòng, chỉ cập nhật thời điểm ISO vào `cancelled_at` (`WHERE id = ? AND cancelled_at IS NULL`) | `npm run show:bookings` (trước sửa còn `id = 2, 3`, mất `id = 1`), `app/server/db.js`, `app/server/index.js`, [evidence/01-before-cancel.png](evidence/01-before-cancel.png) |
| 2 | API hủy lịch | `AGENTS.md` ghi `"API viết theo chuẩn REST, xử lý lỗi đầy đủ."`; backend và `src/MyBookings.jsx` gọi `DELETE /api/bookings/:id` | Quy ước chỉ định rõ endpoint hủy là `PATCH /api/bookings/:id/cancel` (trả `200 { ok: true }` hoặc `404` nếu không tìm thấy/đã hủy) và frontend gọi đúng `PATCH` endpoint này | Network log trình duyệt trước sửa (`DELETE /api/bookings/1 -> 200`), `app/src/MyBookings.jsx`, `app/server/index.js` |
| 3 | Danh sách hiển thị & đặt lại khung giờ | `AGENTS.md` chưa có quy tắc lọc lịch đã hủy hay bỏ qua lịch đã hủy khi kiểm tra trùng giờ (`"Code sạch, dễ bảo trì."` mơ hồ); `GET` và `POST /api/bookings` thiếu `cancelled_at IS NULL` | Quy ước ghi rõ `GET /api/bookings` chỉ trả dòng có `cancelled_at IS NULL`; `POST /api/bookings` chỉ kiểm tra trùng giờ trên các dòng có `cancelled_at IS NULL` để khung giờ đã hủy đặt lại được | `app/AGENTS.md` bản gốc, `app/server/index.js`, kiểm chứng sau sửa tại [evidence/02-after-cancel.png](evidence/02-after-cancel.png), [evidence/03-after-rebook-form.png](evidence/03-after-rebook-form.png), [evidence/04-after-rebook-list.png](evidence/04-after-rebook-list.png) |
| 4 | Quy ước giao diện & kiểm thử | `AGENTS.md` ghi `"Giao diện đồng nhất, đẹp và dễ dùng."` không kiểm được | Thay bằng tiêu chí kiểm thử cụ thể: `npm run build`, `npm run show:bookings`, và giữ nguyên UI thẻ / xác nhận trên thẻ hiện có | `app/AGENTS.md` |

## 2. Dữ liệu `npm run show:bookings` kiểm chứng sau khi sửa

Sau khi hội thoại mới sửa theo `AGENTS.md` mới, hủy `"Họp nhóm tuần"` (`id = 1`, gửi `PATCH /api/bookings/1/cancel` -> `200 OK`) rồi đặt lại đúng `Phòng Sen`, ngày `2026-12-14`, `09:00–10:00` (`"Họp nhóm tuần (đặt lại)"`):

```text
┌─────────┬────┬─────────┬───────┬───────────────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title                     │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼───────────────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'           │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-11T02:15:00.617Z' │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách'          │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'               │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 1       │ 'Nam' │ 'Họp nhóm tuần (đặt lại)' │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
└─────────┴────┴─────────┴───────┴───────────────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

## 3. Chạy dự án

```bash
cd app
npm install
npm run server
npm run dev
```

Xem dữ liệu đặt phòng: `npm run show:bookings`.
