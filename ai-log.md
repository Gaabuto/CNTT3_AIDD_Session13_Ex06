# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Dán nguyên đề Bài 06 (mục 1 đến 5), không viết thêm lời nào. Phần giao việc chính trong đề: "Giao agent tách phần đọc dữ liệu thành hàm dùng chung." và "Không đổi hành vi: dữ liệu trống ở đường đặt, hủy, đổi giờ đang được xử lý khác nhau và phải giữ nguyên. Không sửa file test, không thêm tính năng, không tiện tay sửa lỗi khác." | Agent (Claude Code) chạy test và ghi `before.txt`; tách hàm `readJsonBody` trong `server/index.js`; chạy lại test, ghi `after.txt` và so hai tệp; commit riêng phần refactor; viết `answers.md` và bản nháp nhật ký này | (Học viên tự điền sau khi tự chạy lại) |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

Agent không thấy chỗ lệch trong lần làm này. Đã kiểm:

- `git diff --no-index before.txt after.txt`: không khác dòng nào ngay từ lần đầu, nên không phải sửa lại.
- `npm test`: 27/27 qua, trước và sau khi đổi.
- 19 kiểu dữ liệu gửi vào ba đường trên mã cũ và mã mới: kết quả giống hệt.
- Commit refactor chỉ đổi một tệp `server/index.js`; thư mục `tests/` không bị đổi.
