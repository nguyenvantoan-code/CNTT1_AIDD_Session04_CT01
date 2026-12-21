# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Nguyễn Văn Toàn
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (xin duyệt lệnh terminal và thay đổi tệp)
- Ngày làm: 21/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: chạy thật | `node todo.js undone 1` | `Đã mở lại #1: Đặt phòng họp` |
| Sau khi agent xong: kiểm tra lỗi | `node todo.js undone 2` | `Việc #2 chưa xong.` (mã thoát `1`) |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | `#1 [ ] Đặt phòng họp` -> sau khi `done 1` lại ra `#1 [x] Đặt phòng họp` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát `0`, hai bản giống nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 19 ++++++++++++++++---` (chỉ sửa `todo.js`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` sau khi agent sửa `todo.js` | `8/8 tình huống đạt.` (gồm 1 tình huống lệnh cũ, 3 tình huống `undone` thành công, 4 tình huống lỗi) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `M todo.js` (`16 insertions(+), 3 deletions(-)`), không thêm tệp lạ, không sửa `HOP_DONG.md` hay `kiem_tra.js` |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2`, rồi `node todo.js done 1` và so `../ban_luu.txt` với `../ban_sau.txt` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`, `list` hiện `#1 [ ] Đặt phòng họp`, `undone 2` báo `Việc #2 chưa xong.` (mã thoát 1); sau khi `done 1`, `git diff --no-index` không có khác biệt |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ sửa `todo.js`, thêm `findTask` và `undone` | Giữ | Đúng phạm vi khung yêu cầu, không thêm tệp lạ, không in dòng debug |
| Cập nhật dòng hướng dẫn `Cách dùng:` thêm `undone <số>` | Giữ | Đồng bộ với lệnh mới mà không ảnh hưởng hành vi của `add`, `list`, `done` |
| Không thấy chỗ hỏng trong 8/8 test và đối chiếu bản lưu | Giữ | Cả `kiem_tra.js` (8/8) và `git diff --no-index ../ban_luu.txt ../ban_sau.txt` (trống) đều khớp hợp đồng |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không
