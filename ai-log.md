# Nhật ký giao việc — Bài 02

## Bảng kiểm tra `AGENTS.md` trước khi sửa

| STT | Điều cần kiểm | Đang thấy (trong `AGENTS.md` & code cũ) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch | Dòng biến mất khỏi bảng (`DELETE FROM bookings WHERE id = ?`) do `AGENTS.md` chỉ ghi chung chung "không làm mất thông tin quan trọng" | Còn dòng trong `bookings`, chỉ ghi thời điểm hủy vào cột `cancelled_at` | `show:bookings` trước sửa (mất dòng 1) → sau sửa (còn dòng 1 với `cancelled_at`) |
| 2 | API hủy lịch | Dùng `DELETE /api/bookings/:id` vì `AGENTS.md` chỉ ghi "API viết theo chuẩn REST" | `PATCH /api/bookings/:id/cancel` | `server/index.js` & `src/MyBookings.jsx` |
| 3 | Hiển thị & đặt lại khung giờ đã hủy | Không kiểm tra `cancelled_at IS NULL` ở `GET /api/bookings` và `POST /api/bookings` | Lịch đã hủy không hiện trong danh sách; khung giờ đã hủy đặt lại được | `evidence/01-after-cancel-ui.png` & `evidence/02-after-rebook-slot.png` |
| 4 | Quy ước giao diện & chất lượng code | Ghi mơ hồ "Giao diện đồng nhất, đẹp và dễ dùng", "Code sạch, dễ bảo trì" (không kiểm được) | Quy ước cụ thể kiểm được (thẻ, định dạng ngày/giờ, màu `#b3121b`, bo góc `8px`, nút `Chắc chắn hủy`) | `AGENTS.md` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Viết lại `AGENTS.md` thành các quy ước cụ thể, kiểm được: soft-delete với cột `cancelled_at`, API `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` khi lấy danh sách và kiểm tra trùng giờ, kèm quy ước UI cụ thể. | Đã cập nhật `AGENTS.md` với hai phần rõ ràng: Dữ liệu & Hủy lịch (Soft Delete) và Giao diện. | Đọc lại `AGENTS.md`, đối chiếu đủ 3 quy tắc nghiệp vụ. |
| 2 | Sửa chức năng hủy lịch theo đúng `AGENTS.md` của dự án. | Đã thêm cột `cancelled_at` vào `server/db.js`, thay `DELETE` bằng `PATCH /api/bookings/:id/cancel` và lọc `cancelled_at IS NULL` trong `server/index.js`, cập nhật `MyBookings.jsx` gọi `PATCH /api/bookings/:id/cancel`. | Hủy lịch trên UI, chạy `npm run show:bookings` thấy dòng 1 còn nguyên với `cancelled_at`, không hiện trên UI, và đặt lại đúng khung giờ `09:00–10:00` ngày `14/12` thành công. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch sau khi viết lại `AGENTS.md` rõ ràng và kiểm thử đủ 3 quy tắc.
- Phát hiện bằng cách nào: Kiểm tra trực tiếp bằng `npm run show:bookings`, API `POST /api/bookings` trên khung giờ vừa hủy, và chụp ảnh UI (`evidence/01-after-cancel-ui.png`, `evidence/02-after-rebook-slot.png`).
- Đã xử lý và kiểm lại ra sao: Chạy `npm run build` thành công; dữ liệu `bookings` bảo toàn lịch sử hủy và cho phép đặt lại khung giờ đã hủy.
