# Quy ước dự án

## 1. Dữ liệu & Hủy lịch (Soft Delete)
- Bảng `bookings` phải có cột `cancelled_at TEXT` (mặc định `NULL`).
- Hủy lịch **không xóa dòng dữ liệu** (`DELETE FROM bookings`), chỉ ghi thời điểm hủy dạng ISO 8601 vào cột `cancelled_at`.
- API hủy lịch là `PATCH /api/bookings/:id/cancel`: cập nhật `cancelled_at` cho bản ghi chưa hủy (`WHERE id = ? AND cancelled_at IS NULL`), trả về `200 {ok: true}` hoặc `404` nếu không tìm thấy/đã hủy.
- `GET /api/bookings` chỉ trả về các lịch chưa hủy (`cancelled_at IS NULL`).
- `POST /api/bookings` khi kiểm tra trùng giờ chỉ xét các lịch chưa hủy (`cancelled_at IS NULL`), để khung giờ đã hủy có thể đặt lại được.

## 2. Giao diện
- Ngày hiển thị dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
- Danh sách hiển thị bằng thẻ (`.booking-card`), không dùng bảng.
- Màu chính `#b3121b`, nút bo góc `8px`.
- Hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()`.
- Không có lịch nào thì hiện lời nhắn và nút `"Đặt phòng"`.
