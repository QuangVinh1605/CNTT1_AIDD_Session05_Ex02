# Quy ước dự án

## 1. Cơ sở dữ liệu (`server/db.js`)

- Bảng `bookings` phải có cột `cancelled_at TEXT` (mặc định `NULL`). Nếu tệp `server/data.db` đã tồn tại nhưng chưa có cột `cancelled_at`, chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` khi khởi tạo.
- Hủy lịch **không được** xóa dòng dữ liệu (`DELETE FROM bookings`), chỉ ghi thời điểm hủy dạng ISO string (`new Date().toISOString()`) vào cột `cancelled_at`.

## 2. Backend API (`server/index.js`)

- **Hủy lịch:** Dùng endpoint `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`).
  - Thực thi `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`.
  - Nếu `changes > 0`, trả HTTP `200` với `{ ok: true }`.
  - Nếu không tìm thấy hoặc đã hủy (`changes === 0`), trả HTTP `404` với `{ error: 'Không tìm thấy' }`.
- **Lấy danh sách lịch (`GET /api/bookings`):** Chỉ trả các dòng chưa hủy (`WHERE b.cancelled_at IS NULL`, kết hợp `AND b.owner = ?` nếu có tham số `owner`). Lịch đã hủy không hiện trong danh sách.
- **Đặt phòng mới (`POST /api/bookings`):** Kiểm tra trùng giờ (`clash`) **chỉ trên các dòng có `cancelled_at IS NULL`**, để khung giờ của lịch đã hủy đặt lại được.

## 3. Frontend (`src/MyBookings.jsx`)

- Khi người dùng bấm nút xác nhận hủy (`"Chắc chắn hủy"`), gọi `fetch(\`/api/bookings/${id}/cancel\`, { method: 'PATCH' })` (không gọi `DELETE /api/bookings/${id}`).
- Giữ nguyên bố cục thẻ, xác nhận trên thẻ (`"Chắc chắn hủy"` / `"Giữ lại"`), định dạng ngày/giờ và trạng thái rỗng hiện có.

## 4. Kiểm tra sau khi thay đổi

- Chạy `npm run build` trong `ex02/app` không có lỗi (exit code 0).
- Kiểm tra trên trình duyệt (`npm run server` + `npm run dev` tại `http://localhost:5190`) và dữ liệu SQLite (`npm run show:bookings`):
  1. Hủy một lịch từ `"Lịch của tôi"` gửi `PATCH /api/bookings/:id/cancel`, trả `200`; `npm run show:bookings` vẫn còn dòng đó và cột `cancelled_at` có giá trị thời điểm.
  2. Lịch đã hủy không còn xuất hiện trong `"Lịch của tôi"`.
  3. Đặt lại đúng phòng, ngày và khung giờ của lịch vừa hủy qua `"Đặt phòng"` thành công và hiện lại trong `"Lịch của tôi"`.
