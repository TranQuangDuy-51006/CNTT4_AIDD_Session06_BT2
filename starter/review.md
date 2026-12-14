# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Test qua 11/11, nhưng `node scripts/check_names.js` chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (sai tên tệp `src/routes/checkList.js`, `test/checkList.test.js`; sai đường dẫn route `GET /devices/checkList`; sai tên hàm xử lý `getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa chữ `L` (camelCase), không dùng chữ thường nối bằng dấu `_`; đồng thời tách tệp riêng thay vì viết trong `src/routes/devices.js` | Tin nhắn 6 (tên tệp chữ thường nối bằng `_`) và Tin nhắn 8 (hàm xử lý route viết trong `src/routes/devices.js`) | Chạy `npm run check` (báo `Sai tên tệp: src/routes/checkList.js`) và chạy `git status --short` |
| Tên tệp test `test/checkList.test.js` viết hoa chữ `L` (camelCase), không dùng chữ thường nối bằng dấu `_` | Tin nhắn 6 (tên tệp test cũng viết chữ thường nối bằng `_`) | Chạy `npm run check` (báo `Sai tên tệp: test/checkList.test.js`) và chạy `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` giữa chừng, không dùng chữ thường nối bằng dấu `-` | Tin nhắn 7 (đường dẫn API chữ thường, nối bằng dấu gạch ngang `-`) | Chạy `npm run check` (báo `Sai đường dẫn route: GET /devices/checkList`) và đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` | Tin nhắn 8 (hàm xử lý route đặt tên `on` + việc, như `onListDevices`) | Chạy `npm run check` (báo `Sai tên hàm xử lý: getCheckList`), đọc `src/routes/checkList.js` và `src/server.js` |
| Hàm `cleanCode` trong `src/routes/checkList.js` viết mới trùng chức năng chuẩn hóa mã với hàm `normalizeCode` đã có trong `src/lib/text.js` | Tin nhắn 4 (gọi hàm có sẵn, không viết lại; cập nhật từ `upperCode` sang `normalizeCode` ở Tin nhắn 10 / commit `671b810`) | Đọc `src/routes/checkList.js` và đối chiếu với `src/lib/text.js` |
| Hàm `codeOrder` trong `src/routes/checkList.js` viết mới trùng chức năng xếp thứ tự mã với hàm `compareCode` đã có trong `src/lib/text.js` | Tin nhắn 4 (gọi hàm `compareCode` có sẵn, không viết lại; chuyển sang `src/lib/text.js` ở Tin nhắn 10 / commit `671b810`) | Đọc `src/routes/checkList.js` và đối chiếu với `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Bản của agent tuy qua `npm test` (11/11) nhưng chưa đạt lệnh kiểm đầy đủ `npm run check` (4 lỗi đặt tên tệp, đường dẫn route và tên hàm xử lý). Ngoài ra, agent còn viết lại hai hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
