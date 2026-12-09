# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi trường `owner` thành `assignee` trong mã nguồn và dữ liệu; giữ nguyên nội dung hai báo cáo. | `npm test; node src/app.js 2026-12-11 Nam` | 4/4 test đạt; báo cáo riêng của Nam giống trước khi đổi tên trường. |
| 2 | Thêm Ánh vào danh sách thành viên nhóm. | `npm test; node src/app.js 2026-12-11` | 4/4 test đạt; báo cáo chung có dòng `- Ánh: 0`, các số liệu và báo cáo riêng của Nam không đổi. |
| 3 | Thêm mục `Việc chưa giao:` cuối báo cáo chung, chỉ liệt kê việc chưa xong và chưa có người phụ trách. | `npm test; node src/app.js 2026-12-11` | 4/4 test đạt; báo cáo kết thúc bằng `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; báo cáo riêng của Nam không đổi. |
