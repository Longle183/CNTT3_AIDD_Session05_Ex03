# Bàn giao: đổi giờ lịch đặt phòng

## Đã xong (đã kiểm chứng)
- Đã có giao diện nút **Đổi giờ** và form chọn giờ `Từ` / `Đến` ở màn "Lịch của tôi" (`src/MyBookings.jsx`), kèm kiểm tra rỗng và `endTime <= startTime` phía client.

## Chưa xong / Lỗi phát hiện khi kiểm lại
> Lưu ý: Bản bàn giao trước ghi "đổi giờ đã xong" là **chưa đúng sự thật**. Chưa làm ô tìm kiếm cho đến khi sửa xong các lỗi dưới đây.

1. **Đổi giờ không lưu vào cơ sở dữ liệu**
   - `saveTimeChange` trong `src/MyBookings.jsx` chỉ cập nhật React state cục bộ (`setBookings`), không gọi API.
   - Khi tải lại trang, giờ quay về giờ cũ; đồng nghiệp vẫn thấy giờ cũ; `npm run show:bookings` không thay đổi.
2. **Chưa có cơ chế hủy dòng cũ (`cancelled_at`) và tạo dòng mới**
   - `server/index.js` chưa có endpoint đổi giờ (hiện chỉ có `GET /api/rooms`, `GET /api/bookings`, `POST /api/bookings`, `PATCH /api/bookings/:id/cancel`).
   - Dòng cũ trong bảng `bookings` không được gán `cancelled_at` và không có dòng mới nào được tạo.
3. **Chưa báo lỗi khi đổi sang giờ trùng cùng phòng, cùng ngày**
   - Vì không kiểm tra phía server, đổi sang khung giờ trùng với lịch khác cùng phòng, cùng ngày không báo lỗi mà vẫn đổi tạm trên UI.

## Quyết định đã chốt (quy tắc nghiệp vụ bắt buộc)
- Đổi giờ phải được lưu vào cơ sở dữ liệu (`server/data.db`).
- Không sửa dòng cũ: đánh dấu hủy lịch cũ (`cancelled_at`) và tạo lịch mới (chỉ hủy dòng cũ khi đã xác nhận không trùng giờ, tránh mất lịch cũ nếu lỗi).
- Giờ trùng cùng phòng, cùng ngày với lịch chưa hủy khác (trừ chính lịch đang đổi giờ) thì trả lỗi và hiển thị thông báo trên giao diện.

## Việc tiếp theo (theo thứ tự)
1. **Hoàn thiện chức năng đổi giờ ở màn "Lịch của tôi"** (làm trước):
   - Thêm endpoint đổi giờ trong `server/index.js` đáp ứng đủ 3 quy tắc nghiệp vụ.
   - Nối `saveTimeChange` trong `src/MyBookings.jsx` với API mới, dùng `savingId` khi đang lưu, cập nhật danh sách với bản ghi mới (đúng `id` mới), và hiển thị `editError` khi có lỗi (như trùng giờ).
   - Kiểm chứng lại đủ 3 quy tắc bằng thao tác trực tiếp trên giao diện và `npm run show:bookings`.
2. **Chưa làm ngay — để sau khi bước 1 xong**: Thêm ô tìm kiếm cho danh sách ở màn "Lịch của tôi".
