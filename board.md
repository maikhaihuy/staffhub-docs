# Bảng ticket

**Nơi duy nhất ghi trạng thái.** Một ticket = một PR của Ben (backend) hoặc Pippo (frontend), hoặc một việc
nhỏ (archive, QA). Blaise cập nhật bảng; ai thấy lệch thì báo Blaise.

**Trạng thái:** Nháp (chưa chốt yêu cầu) → Sẵn sàng (đã chốt, dev được làm) → Đang làm (đang thiết kế / code) →
Chờ review (PR mở) → QA (Quin test) → UAT (Huy test) → Xong (Huy nghiệm thu, change đã archive).
Bug: GitHub issue trong repo sửa, gắn vào ticket liên quan.

Cập nhật: 2026-12-06 20:45.

## GĐ1 — Quản lý xếp lịch tuần thay sheet

| Ticket | Việc | Ai | Trạng thái | Tài liệu / ghi chú |
|---|---|---|---|---|
| B23 | Nhãn "Nháp" cho ca chưa chốt; khoá sửa đăng ký đã được xếp; đổi về cả khung bằng `PATCH null` | Pippo | **Chờ review** (`feature/staff-draft-label`) | [brief](briefs/B23-FE-staff-draft-label.md) · module 4, 6 |
| P3-FE | Bảng cảnh báo + đánh dấu trên lưới + "Còn N cảnh báo đỏ" | Pippo | Sẵn sàng — ưu tiên 2 | [brief](briefs/P3-FE-schedule-warnings.md) · module 5 |
| B34 | Giới hạn các trường số (D10) — backend | Ben | Sẵn sàng | backlog B34 · module 3 |
| B33 + B34-FE | Form mẫu khung `noValidate`; giới hạn số trong các form (D10) | Pippo | Nháp → Sẵn sàng sau B34 | backlog B33, B34 |
| ARCH-FE | Archive 6 change frontend đã merge (#52–#56, P2b-FE) | Pippo | Xong (`0168853`) | |
| ARCH-BE | Archive `harden-employee-permissions` | Ben | Xong | `openspec/changes/archive/2026-12-06-harden-employee-permissions` |
| #71 | Thông báo lỗi tiếng Việt: 403 giới hạn chi nhánh ✅ (`73f3cfb`); **đăng nhập sai vẫn tiếng Anh** ("Username or password are not match.") | Ben | Đang làm (còn phần đăng nhập) | backend issue #71 |
| #57 | Nút phân trang bấm được bằng bàn phím, có tên | Pippo | Sẵn sàng | frontend issue #57 (nhỏ) |
| HARDEN | Làm chặt quyền nhân viên (B30, B31, B32, B36 trạng thái) | Ben | **QA** (re-seed) | `d684e30`, đã archive · module 1 |
| P3 | API cảnh báo quy tắc + cấu hình QĐ-39 trong seed | Ben | QA | [brief](archive/briefs/P3-schedule-rule-validation.md) · module 5 |
| B20+B22, #76 | Nhân viên thấy ca nháp, khoá đăng ký đã xếp, bỏ "giờ tùy chỉnh", `publishedAt` trên phân ca | Ben | QA (B22 lock đã thử ✅ 06/12) | module 4 |
| B21 | Toast và thông báo form tiếng Việt | Pippo | QA | `a4bbd80` |
| #39 | Nút icon có tên, tooltip, nút xoá màu đỏ | Pippo | QA | `8206f7b` |
| P2a / P2b | Mở tuần, chốt, đóng ngày/khung; hạn đăng ký, khung đóng, sai chi nhánh, giờ dự kiến | Ben | UAT | [P2 brief](archive/briefs/P2-weekly-schedule-lifecycle.md) · QA [04/12](qa/2026-12-04-p2-weekly-scheduling.md), [05/12](qa/2026-12-05-partial-availability-windows.md) |
| P2-FE / P2b-FE / #46 | Màn tuần của Quản lý; đăng ký một phần; lưới đăng ký đúng hàng | Pippo | UAT | QA [6.4](qa/2026-12-05-p2-fe-6.4.md), [#46](qa/2026-12-05-issue-46-retest.md), [P2b-FE](qa/2026-12-05-partial-availability-windows.md) |
| #36 / #37 / #38 | Thanh trên + menu trên điện thoại; thông báo số khung; chuỗi tiếng Anh còn sót | Pippo | UAT | QA [06/12](qa/2026-12-06-prs-52-53-54-and-p2b.md) |

Đã xong trước khi có bảng này: P0, P0b, P1, P1-FE, B14, B15, spec-02 (xem `git log` và `openspec/changes/archive/`).

## GĐ2 — Giờ làm thực tế & lương

| Ticket | Việc | Ai | Trạng thái | Tài liệu / ghi chú |
|---|---|---|---|---|
| B26 | Sửa e2e `payroll-crud` đang fail | Ben | Xong (`702fbf5`) | backlog B26 |
| B27 | Spec `employee-earnings-summary` qua được `openspec validate --strict` | Ben | Xong (`f8ee6dd`) | backlog B27 |
| P4 | Giờ làm thực tế (sinh lúc chốt, sửa, vắng, làm ngoài lịch) | Ben → Pippo | Nháp — cần làm rõ | module 8 |
| P5 | Lương tháng, ngoại lệ Tân Tạo, tính lại | Ben → Pippo | Nháp — cần làm rõ | module 9 |
| RATE | Giao diện nhập đơn giá theo ngày hiệu lực | Pippo | Nháp — cần làm rõ | module 2 |

## GĐ3 — Triển khai, chuyển dữ liệu, chạy song song

| Ticket | Việc | Ai | Trạng thái | Tài liệu / ghi chú |
|---|---|---|---|---|
| OPS-1 | Staging (Cloud Run + Neon), deploy khi merge `develop` — để Huy UAT trên điện thoại | Dom | Nháp — chờ kế hoạch `ops/plans/` | [ops](ops/README.md) · module 10 |
| P6 | Script nhập dữ liệu từ sheet | Ben | Nháp — cần làm rõ | module 10 |

## GĐ4 — App nhân viên hoàn chỉnh

| Ticket | Việc | Ai | Trạng thái | Tài liệu / ghi chú |
|---|---|---|---|---|
| B29 | Thanh tab dưới 4 mục, Lịch ca 3 tab con, Nhiệm vụ = danh sách hôm nay | Pippo | Sẵn sàng (sau B23, P3-FE) | [brief](briefs/B29-FE-staff-bottom-tabs.md) · module 6 |
| B17 + B35 + B24 | Lịch cả nhóm: giới hạn chi nhánh khi nhân viên đọc lịch; API tên đồng nghiệp; màn lịch nhóm | Ben → Pippo | Nháp — cần làm rõ | module 6 |
| B36 | Đơn nghỉ: người thay không bắt buộc, chỉ người duyệt đặt (D9) | Ben | QA (`4780033`, change `optional-leave-replacement` chưa archive) | module 7 |
| B4 + B25 + LEAVE-FE | Nghỉ phép: giới hạn chi nhánh, màn xin nghỉ / duyệt, cảnh báo biết người nghỉ | Ben → Pippo | Nháp — cần làm rõ | module 7 |
