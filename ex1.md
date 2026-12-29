# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: ...
Lớp: ...

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | `foldText` không đổi chữ hoa thành chữ thường, không bỏ dấu tiếng Việt, không đổi `Đ` thành `d`, hoặc không trả `""` khi chuỗi rỗng. |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` còn thiếu ở cuối lệnh `assert.equal(...)` dòng 7 | `foldText` không đổi chữ `Đ` hoa hoặc `đ` thường thành `d` (ví dụ chỉ gọi `normalize('NFD')` mà quên xử lý riêng `đ`/`Đ`), hoặc không bỏ dấu/chữ thường. |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa đường dẫn `require('../data/task.json')` thành `require('../data/tasks.json')` | `foldText` không bỏ dấu tiếng Việt, không chuyển chữ thường, hoặc không đổi `Đ`/`đ` thành `d` khi chuẩn hóa tên việc thật trong `data/tasks.json`. |
| d-spaces | Xanh khi chưa có code | `tests 2, pass 2, fail 0` (chạy xanh khi chưa có `src/utils/text.js` vì gọi `cleanTitle` có sẵn) | Đổi sang `require('../src/utils/text')`, gọi `foldText` thay cho `cleanTitle`, và so kết quả với `'dang nhap'` và `''` | `foldText` không bỏ khoảng trắng thừa ở đầu/cuối, không gộp nhiều khoảng trắng ở giữa thành một, hoặc không trả `""` khi chuỗi đầu vào chỉ gồm khoảng trắng. |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log(result)` (không có assert) và `assert.ok(...)` bằng `assert.equal` so với `'sua loi dang nhap'` và `'viet huong dan'` | `foldText` không bỏ dấu tiếng Việt, không đổi `đ` thành `d`, hoặc không chuyển chữ hoa có dấu thành chữ thường không dấu. |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì nó chỉ đỏ do chưa có tệp `src/utils/text.js`, còn bản thân hai test không kiểm tra đúng kết quả (test 1 chỉ `console.log` không có `assert`, test 2 chỉ dùng `assert.ok` nên chỉ cần `foldText` trả về bất kỳ chuỗi khác rỗng nào, kể cả giữ nguyên chữ hoa và dấu, thì test vẫn xanh).

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
