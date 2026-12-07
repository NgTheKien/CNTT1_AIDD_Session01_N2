# N2. "Không có test nào lỗi"

## Kết quả npm test

| Lúc | npm test |
|---|---|
| Trước khi sửa | `tests 0`, `pass 0`, `fail 0` |
| Sau lần sửa 1 (`package.json`) | `tests 4`, `pass 3`, `fail 1`; hỏng test "tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12": `TypeError: Cannot read properties of undefined (reading 'getFullYear')` |
| Sau lần sửa 2 (`src/render.js`) | `tests 4`, `pass 4`, `fail 0` |

## Các lần sửa

1. `package.json`: lệnh test là `node --test test/*.spec.js` nhưng ba tệp test tên `*.test.js`, nên không tệp nào được chạy (`tests 0`). Đổi thành `node --test` như ứng dụng cuối Lesson 03 để Node tự tìm các tệp `*.test.js` trong `test/`. Không sửa, không đổi tên tệp test.
2. `src/render.js` dòng 3: `overdue(tasks)` thiếu tham số `now`, nên `todayLocal(undefined)` lỗi ở `now.getFullYear()`. Sửa thành `overdue(tasks, now)`; tiêu đề lúc 09:00 ngày 07/12 ra đúng "Việc của nhóm · 1 quá hạn".

## Vì sao câu của agent đúng mà vẫn không đủ để nhận

Câu "không có test nào lỗi" đúng theo nghĩa đen: `fail 0`. Nhưng đó là vì không có test nào được chạy (`tests 0`), chứ không phải vì mã đúng. Không có test nào chạy thì cũng không có gì được kiểm, nên "0 lỗi" không chứng minh được gì. Dự án có 3 tệp với 4 test, nên phải thấy `tests 4` thì kết quả mới có nghĩa. Thực tế, khi cho test chạy được thì lộ ngay lỗi ở chính phần agent vừa làm (`renderTitle` không truyền `now`). Vì vậy phải đọc cả dòng `tests`, không chỉ dòng `fail`, và tự chạy lại trước khi nhận.
