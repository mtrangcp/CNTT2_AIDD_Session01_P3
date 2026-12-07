# P3. Nhật ký phản biện báo cáo tuần

Bản agent giao được lưu ở commit `0cda05a`. Các đường dẫn `src/` và `test/` trong bảng tính từ thư mục `todo-app`. Các lệnh kiểm tra bên dưới chạy trong thư mục đó.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/report.js:5` | Giữ | Dùng `todayLocal(now)` để lấy ngày theo giờ máy. Việc đến hạn đúng hôm nay được xét cho mục gần nhất. | `node thu_bao_cao.js` tại 09:00 ngày 07/12 chọn T2, việc đến hạn đúng ngày, với tên `Họp nhóm`. |
| `src/report.js:6–8,13` (sau sửa) | Giữ | Đếm tổng số việc, số đã xong, số quá hạn và số chưa có hạn từ danh sách đầy đủ. Báo cáo dùng chung bộ lọc quá hạn với tiêu đề. | `node thu_bao_cao.js` in `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1`. |
| `src/report.js:9–11` (sau sửa) | Sửa | Chỉ sắp xếp các việc chưa xong, có hạn từ hôm nay trở đi. Lọc trước khi gọi `localeCompare` để loại giá trị `null` và lấy việc có hạn sớm nhất. | Trước sửa, `node thu_bao_cao.js` báo `TypeError` tại dòng 9 khi gặp `null`. Sau sửa, báo cáo chọn `Họp nhóm`. Kiểm tra riêng với hai hạn 08/12 và 09/12 chọn hạn 08/12. |
| `src/report.js:9` (bản đầu) | Loại bỏ | Bỏ `tasks.sort(...)` vì lệnh này đổi thứ tự danh sách mà màn hình lịch sử sử dụng. Sắp xếp mảng mới do `filter` trả về. | Với nhóm việc có hạn, phép thử bên dưới cho kết quả trước sửa từ `T1,T2,T3` thành `T1,T3,T2`. Sau sửa cả hai lần in đều là `T1,T2,T3`. Với danh sách đầy đủ, `node thu_bao_cao.js` in `T1,T2,T3,T4` cả trước và sau khi gọi báo cáo. |
| `src/filters.js:9` | Loại bỏ | Bỏ quy tắc `t.due <= today` do agent đưa vào vì việc đến hạn hôm nay chưa quá hạn. Khôi phục `t.due < today` và chỉ xét việc có hạn, chưa xong. | `npm.cmd test` trước sửa báo 2/4 qua. Test bộ lọc nhận `T1,T2` thay vì `T1` và test tiêu đề nhận `2 quá hạn` thay vì `1 quá hạn`. Sau sửa cả 4/4 test đều qua. |
| `src/report.js:12` (sau sửa) | Giữ | Hiển thị `không có` khi danh sách việc sắp đến hạn rỗng. | Kiểm tra với một việc đã xong và một việc chưa có hạn cho kết quả `Gần nhất: không có`. |
| `src/app.js:5–6` | Giữ | In báo cáo tuần sau tiêu đề hiện có khi chạy ứng dụng. | `node src/app.js` in cả tiêu đề và báo cáo. |

## Lệnh kiểm chứng

Trên PowerShell, dùng `npm.cmd test` để gọi script `test` trong `package.json`.

```powershell
npm.cmd test
node thu_bao_cao.js
node src/app.js
git diff 0cda05a -- src test
```

Phép thử tách lỗi đổi thứ tự khỏi lỗi hạn `null`. Lọc dữ liệu đầu vào trong lệnh để báo cáo của bản đầu chạy đến cuối.

```powershell
node -e "const {tasks}=require('./src/tasks'); const {weeklyReport}=require('./src/report'); const list=tasks.filter(t=>t.due); console.log(list.map(t=>t.id).join(',')); console.log(weeklyReport(list,new Date(2026,11,7,9,0))); console.log(list.map(t=>t.id).join(','));"
```
