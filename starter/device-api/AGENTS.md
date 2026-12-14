## Lệnh

- `npm start`: chạy API ở cổng 3000 (xem thiết bị tại http://localhost:3000/devices).
- `npm test`: chạy toàn bộ bộ test tự động.
- `npm run check`: chạy test và kiểm tên theo quy ước của nhóm (cần đạt trước khi báo xong).
- `node scripts/check_names.js`: kiểm riêng quy ước tên tệp, đường dẫn route và tên hàm xử lý.

## Cấu trúc thư mục

- `src/server.js`: máy chủ HTTP và bảng khai báo `routes`.
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi tệp dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm xử lý mã và tên dùng chung (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả phản hồi JSON và đọc thân yêu cầu (`reply`, `replyError`, `readBody`).
- `scripts/check_names.js`: script kiểm tự động tên tệp, đường dẫn route và tên hàm xử lý.
- `data/devices.json`: dữ liệu sổ mượn thiết bị thật của nhóm.
- `test/`: các tệp test (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`).

## Quy ước code

- Tên tệp mã nguồn và tệp test viết chữ thường, nối bằng dấu gạch dưới `_` (ví dụ: `device_store.js`, `devices.test.js`; không viết `deviceStore.js` hay `device-store.js`).
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang `-`, không viết hoa giữa chừng (ví dụ: `/devices/:code/borrow`).
- Hàm xử lý route đặt tên bắt đầu bằng `on` kèm hành động (ví dụ: `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Khi chuẩn hóa mã, xếp mã hoặc so tên người phải gọi hàm có sẵn trong `src/lib/text.js` (`normalizeCode`, `compareCode`, `sameName`), không viết lại hàm mới.
- Trả kết quả thành công bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm

- Không sửa tay hoặc để code chạy thử ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm (test đã tự chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js` cho qua kiểm tra: đây là luật chung của nhóm, sai tên phải sửa lại tên trong mã nguồn.
- Không cài thêm gói npm ngoài (không chạy `npm install`): dự án chỉ dùng Node thuần (`node:http`).
- Không tự `git commit`: Nam cần đọc diff kiểm tra trước khi commit.
