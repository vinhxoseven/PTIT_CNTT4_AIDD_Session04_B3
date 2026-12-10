# Yêu cầu: lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa việc đó trở lại trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, hiện có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi `list` in theo dạng `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong).

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay đổi cấu trúc lưu trữ của `todos.json`. Chỉ đổi trạng thái đúng việc được chỉ định, các việc khác giữ nguyên. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước. Khi không làm được phải in đúng một dòng nêu lý do, thoát với mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Với việc #1 "Đặt phòng họp" đã xong (`done 1`): chạy `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` và thoát mã 0; sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp`.
- Với #1 "A" và #2 "B" đều đã xong: chạy `node todo.js undone 2` rồi `node todo.js list` in `#1 [x] A` và `#2 [ ] B` (việc #1 giữ nguyên).
- Thiếu số hoặc không phải số: chạy `node todo.js undone` và `node todo.js undone abc` đều in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách hoặc việc chưa xong: với #1 đã xong và #2 chưa xong, chạy `node todo.js undone 99` và `node todo.js undone 2` đều in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` in lần lượt `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`.
```
