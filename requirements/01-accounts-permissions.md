# 1. Tài khoản & phân quyền

**Mục đích:** mỗi người đăng nhập và chỉ thấy / làm đúng phần của mình.

## Vai trò
- **Admin (chủ):** toàn quyền, mọi chi nhánh, quản trị người dùng, vai trò, quyền.
- **Quản lý:** vận hành **các chi nhánh mình quản lý** (xếp lịch, nhân viên, cấu hình, giờ làm, lương).
- **Nhân viên:** chỉ dữ liệu của chính mình (đăng ký ca, lịch, giờ làm, thu nhập, hồ sơ).

## Quy tắc
- Đăng nhập bằng số điện thoại + mật khẩu là chính; Zalo chỉ là cách đăng nhập phụ (không có Zalo Mini App).
- Quyền ở backend (CASL) là ranh giới bảo mật; frontend chỉ ẩn/hiện cho đẹp.
- Quản lý chỉ đọc/ghi trong chi nhánh mình quản lý (`$managedBranches`) — B14.
- Nhân viên: chỉ đọc hồ sơ của chính mình (B30); không tự tạo giờ làm được trả lương hay bản ghi
  "quản lý chỉnh giờ" (B31); chỉ đánh dấu nhiệm vụ cho chính mình (B32); đơn nghỉ luôn `PENDING` (B36).
- Thông báo cho người dùng bằng tiếng Việt, giọng thân thiện (B21).

## Hiện trạng
- ✅ Đăng nhập mật khẩu, đổi mật khẩu, quên mật khẩu; quản trị người dùng / vai trò / quyền (màn Admin).
- ✅ Quản lý bị giới hạn theo chi nhánh khi đọc và ghi (B14); làm chặt quyền nhân viên (B30–B32, `d684e30`).
- 🟡 Nhân viên vẫn đọc được cấu trúc ca / nhiệm vụ / cấu hình của **mọi** chi nhánh (B17).
- 🟡 Quyền nghỉ phép của Quản lý chưa giới hạn theo chi nhánh (B4); `time-logs` / `attendance-history`
  của Quản lý chưa giới hạn (làm trong P4).
- ✅ Thông báo 403 giới hạn chi nhánh bằng tiếng Việt (#71). 🟡 Thông báo đăng nhập sai vẫn tiếng Anh (#71, còn lại).
- ⛔ Đăng nhập Zalo trên giao diện.

## Câu hỏi mở
- (chưa có)
