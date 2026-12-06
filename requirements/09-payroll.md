# 9. Lương

**Mục đích:** thay tab `Lương tháng` của sheet — số giờ × đơn giá theo tháng, mỗi chi nhánh riêng.

## Quy tắc đã chốt
- Lương = giờ làm thực tế × đơn giá hiệu lực tại ngày làm; OT hệ số 1 (QĐ-07, QĐ-10).
- Tân Tạo có ngoại lệ trên từng dòng giờ làm: ☑ 30k/h (đơn giá riêng) và ☑ PC 20k (phụ cấp một lần) — TT-06;
  NVL không có (TT-03).
- Mỗi chi nhánh tính lương riêng (QĐ-32).
- Thưởng tuỳ ý (`bonus`) đã có; OT duyệt, hệ số khác 1, thưởng theo doanh thu — để sau (D4).
- Nhân viên xem tiền của mình ở **Thu nhập**.

## Hiện trạng
- ✅ Backend: kỳ lương, dòng lương từ giờ làm đã xác nhận, thưởng; màn Thu nhập của nhân viên.
- ⛔ Tổng hợp lương tháng cho Quản lý, ngoại lệ Tân Tạo, tính lại khi sửa giờ sau khi đã tạo lương (P5).
- ⛔ Giao diện nhập đơn giá (xem module Nhân viên).
- ✅ Test e2e `payroll-crud` đã sửa (B26).

## Câu hỏi mở (để làm rõ khi tới giai đoạn này)
- Màn lương tháng của Quản lý trông thế nào; "Chốt lương tháng" làm gì?
