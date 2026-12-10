# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: vinhquang
- Lớp: ...
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi chạy lệnh terminal và thay đổi tệp)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Trước khi giao: kiểm tra ban đầu | `node kiem_tra.js` | `5/8 tình huống đạt.` (hỏng tình huống 2, 3, 4 vì chưa có `undone`) |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` (mã thoát 0) |
| Sau khi agent xong: chạy thật | `node todo.js undone 1` rồi `node todo.js list` | `Đã mở lại #1: Đặt phòng họp`; `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: thử lỗi | `node todo.js undone 99` | `Không có việc #99.` (mã thoát 1, dữ liệu giữ nguyên) |
| Sau khi agent xong: khôi phục & bản sau | `node todo.js done 1` rồi `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp`; lưu `../ban_sau.txt` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 17 +++++++++++++++--` (`1 file changed, 15 insertions(+), 2 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi agent sửa xong `todo.js` | `8/8 tình huống đạt.` (tất cả tình huống thành công, cô lập việc khác, 4 trường hợp lỗi và lệnh cũ `add`/`list`/`done` đều ĐẠT) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có 1 tệp bị sửa là `todo.js` (`+15/-2` dòng: thêm hàm `undone`, đăng ký vào `commands`, cập nhật dòng hướng dẫn cách dùng); không đụng `HOP_DONG.md`, `kiem_tra.js` hay thêm tệp lạ |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 99`, sau đó `node todo.js done 1`, xuất `../ban_sau.txt` và chạy `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | `undone 1` in `Đã mở lại #1: Đặt phòng họp` và `list` đổi `#1` thành `[ ]`; `undone 99` in đúng một dòng `Không có việc #99.` và thoát mã 1; sau khi `done 1` lại thì `ban_sau.txt` khớp hoàn toàn với `ban_luu.txt` |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone(args)` trong `todo.js` kiểm tra thiếu số, không phải số, không tồn tại, việc chưa xong | Giữ | Đáp ứng đủ 4 trường hợp lỗi trong `YEU_CAU.md`, mỗi lỗi in đúng một dòng ra stderr, mã thoát 1 và không ghi `todos.json`; qua 8/8 `kiem_tra.js` |
| Cập nhật thông báo `Cách dùng` thêm `\| undone <số>` và đăng ký `undone` trong `commands` | Giữ | Giữ nguyên cấu trúc dispatch của `todo.js` và giúp thông báo hướng dẫn khớp với các lệnh hiện có |
| Không có tệp nào khác bị tạo mới hay sửa đổi ngoài `todo.js` | Giữ | Đúng ràng buộc "Chỉ sửa `todo.js`", không cần loại bỏ hay hoàn tác tệp nào |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)

## 5. Kết quả `git log --oneline` (trong `todo-btvn`)

```text
6bf03f7 Thêm lệnh undone
b1912c0 Yêu cầu: lệnh undone
4dba880 Điểm xuất phát
```
