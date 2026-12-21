# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa nó trở lại trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi `list` có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`. Chỉ đổi đúng việc được chỉ định, giữ nguyên các việc khác. Ba lệnh cũ `add`, `list`, `done` giữ nguyên hành vi.

Tiêu chí hoàn thành:
- Có việc #1 đã xong: `node todo.js undone 1` in `Đã mở lại #1: <tên việc>` và `node todo.js list` hiện `#1 [ ] <tên việc>`, các việc khác giữ nguyên.
- Thiếu số: `node todo.js undone` in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Số không hợp lệ: `node todo.js undone abc` in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách: `node todo.js undone 99` in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Việc chưa xong: có việc #2 chưa xong, `node todo.js undone 2` in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: `node todo.js add "A"`, `node todo.js done 1`, `node todo.js list` chạy và in đúng như hợp đồng ban đầu.
```
