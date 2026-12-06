# 5. Xếp lịch tuần (Quản lý)

**Mục đích:** thay tab `Lịch kế hoạch` / `Lưu đăng ký` của sheet: mở tuần, xếp người, đóng ngày/khung, chốt lịch.

## Nhịp mỗi tuần (QĐ-19, QĐ-37)
1. Quản lý **mở đăng ký tuần** → hệ thống tạo 7 ngày từ mẫu ca (trạng thái **Nháp**).
2. Nhân viên đăng ký tới hết thứ Bảy.
3. Chủ nhật Quản lý xếp lịch, sửa khác biệt cuối tuần (Tân Tạo), **chốt lịch** ngay trong ngày.

## Ai làm gì
- **Quản lý/Admin** (màn **Lịch làm việc** `/rosters`):
  - tab **Đăng ký**: mọi nhân viên đang làm của chi nhánh A→Z, ô `x` / `10-12` / trống;
  - tab **Lịch**: ngày × khung; bấm ô → chọn người (đã đăng ký lên trước, kèm giờ; người chưa đăng ký ghi
    "Chưa đăng ký"; ẩn người đã nghỉ việc); đặt **giờ dự kiến** (vd `An 10-12`); gỡ người;
  - **Đóng cửa** cả ngày / **Nghỉ** một khung (QĐ-08, QĐ-34);
  - **Chốt lịch** có hộp xác nhận; sửa sau khi chốt vẫn được, có cảnh báo "Lịch đã chốt" (D5);
  - dòng tổng giờ dự kiến mỗi người trong tuần;
  - **cảnh báo quy tắc** (P3-FE).

## Quy tắc
- Không chốt được tuần nếu chưa mở; chốt là một chiều (không quay lại Nháp) — D5.
- Đóng một ngày/khung đang có người → báo lỗi, gỡ người trước (D5).
- Cảnh báo **không chặn** chốt lịch, Quản lý được chốt khi thiếu người (D7). Các cảnh báo (đều màu đỏ):
  chưa đăng ký; ngoài giờ đã đăng ký; đã nghỉ việc; quá số khung/ngày; người thử việc không có nhân viên chính
  thức đi kèm ("quản lý đứng kèm?", TT-13); thiếu định mức; thiếu người theo khung giờ đông khách; vượt tối đa.
- Tính theo từng phút; ngày Đóng cửa / khung Nghỉ không cảnh báo (D7). Không có quy tắc mềm (ưu tiên người,
  xoay tua tối…) — để sau.

## Hiện trạng
- ✅ Backend: mở tuần, xem tuần, chốt, đóng ngày/khung (P2a); giờ dự kiến (P2b); API cảnh báo (P3).
- ✅ Màn tuần cho Quản lý: 2 tab, xếp/gỡ, đóng, chốt, tổng giờ (P2-FE); giờ dự kiến `An 10-12` (P2b-FE).
- 🟡 Bảng cảnh báo + đánh dấu trên lưới + "Còn N cảnh báo đỏ" khi chốt (P3-FE, chưa bắt đầu).
- 🟡 Cảnh báo chưa tính nghỉ phép / vắng (B25).
- ⛔ Gợi ý xếp lịch tự động (M5, để sau).

## Câu hỏi mở
- (chưa có)
