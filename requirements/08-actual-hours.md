# 8. Giờ làm thực tế

**Mục đích:** thay tab `Giờ làm` của sheet — giờ vào/ra thật của từng người, là đầu vào tính lương.

## Quy tắc đã chốt
- **Không** có check-in/out của nhân viên lúc này; Quản lý sửa giờ khi thực tế khác lịch (D3, QĐ-17, QĐ-30).
- Lúc **chốt lịch**, mỗi phân ca sinh sẵn một dòng giờ làm = giờ dự kiến (QĐ-30).
- Quản lý sửa Vào/Ra (làm thêm, về sớm, vào trễ — QĐ-04), đánh dấu **vắng**, thêm người **làm ngoài lịch**;
  dòng lệch so với lịch tô đỏ (QĐ-03, QĐ-10). Mọi thay đổi có lịch sử.
- OT tính cùng đơn giá, hệ số 1 (QĐ-07, D4).

## Hiện trạng
- ✅ Backend có `TimeLog` và lịch sử chấm công; nhân viên không tự tạo giờ được trả lương (B31).
- ⛔ Toàn bộ luồng trên (P4) — chưa làm rõ chi tiết, chưa có brief.

## Câu hỏi mở (để làm rõ khi tới giai đoạn này)
- Sinh dòng giờ làm lúc chốt, và khi sửa lịch sau chốt thì đồng bộ thế nào?
- Màn Giờ làm: theo ngày hay theo tuần? Lọc theo khoảng ngày như sheet (QĐ-31)?
