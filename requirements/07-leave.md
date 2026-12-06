# 7. Nghỉ phép

**Mục đích:** nhân viên xin nghỉ một ca đã được xếp; Quản lý duyệt và tìm người thay.

## Quy tắc (D9)
- Nhân viên chỉ gửi "xin nghỉ" cho một ca của mình (lý do không bắt buộc), **không chọn người thay**.
- Đơn của nhân viên luôn ở trạng thái chờ duyệt (`PENDING`); chỉ Quản lý/Admin duyệt / từ chối.
- Quản lý/Admin tự tìm người thay (xếp lại trên màn tuần).

## Hiện trạng
- ✅ Backend có đơn nghỉ; nhân viên không tự tạo đơn đã duyệt được (B36 phần trạng thái).
- ✅ "Người thay" không còn bắt buộc; chỉ người duyệt đặt (B36, `4780033`, chờ QA).
- ⛔ Màn xin nghỉ cho nhân viên; màn duyệt cho Quản lý.
- ⛔ Quyền nghỉ phép của Quản lý chưa giới hạn theo chi nhánh (B4).
- ⛔ Cảnh báo xếp lịch chưa biết ai đang nghỉ (B25).

## Câu hỏi mở (để làm rõ khi tới giai đoạn này)
- Đơn được duyệt thì phân ca của người nghỉ xử lý thế nào (tự gỡ / đánh dấu vắng / để Quản lý gỡ)?
- Xin nghỉ trước bao lâu? Có xin nghỉ ca chưa chốt được không?
