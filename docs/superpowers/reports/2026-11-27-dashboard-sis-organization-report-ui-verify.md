---
change: dashboard-sis-organization-report-ui
phase: verify
attempt: 2
code-repo: ops-fe
branch: feat/ui-report-dashboard
range: 7874dd341..c3ca17fe7
date: 2026-11-27
result: passed
---

# Báo cáo verify: dashboard-sis-organization-report-ui

PRD: LMS-F003. Phạm vi gồm khung chung và Organization Report, chỉ chạy với dữ liệu giả (`VITE_REPORT_MOCK=true`) và chỉ sửa `ops-fe`. Đợt này không merge vào `staging`.

## Tóm tắt

| Mảng | Kết quả |
|---|---|
| Completeness | 22/22 task đã tick. `openspec validate --strict`: hợp lệ. Có 2 capability (`report-shell`: 12 requirement, `organization-report`: 10 requirement). |
| Correctness | 22/22 requirement có code tương ứng. Các scenario đã kiểm trên trình duyệt với mock (danh sách bên dưới). Repo không có test runner, nên không có test tự động (tdd direct, đã duyệt ở cấu hình build). |
| Coherence | Code theo Decisions 1–9 của design.md. Có 1 điểm lệch đã ghi bên dưới (menu). |

## Lịch sử verify

- **Lần 1:** review tích hợp cuối kết luận "With fixes": 0 Critical, 5 Important (I1–I5), 11 Minor. Change đã chạy `verify-fail` để quay về Build.
- **Đợt sửa:** commit `c3ca17fe7` xử lý I1–I5 và M1–M4. Review lại theo phạm vi đợt sửa cho kết quả **Clean**: cả 9 mục đều ADDRESSED, không có Critical hay Important mới. Hồ sơ nằm trong `ops-fe/.superpowers/sdd/2026-11-26-dashboard-sis-organization-report-ui/` (`final-review.md`, `fix-wave-report.md`, `fix-wave-review.md`).

## Kiểm tra đã chạy (ở `c3ca17fe7`)

| Kiểm tra | Lệnh | Kết quả |
|---|---|---|
| Build | `pnpm build:ops-fe` | exit 0, built 24.85s |
| Typecheck | `pnpm typecheck:ops-fe` | 1119 lỗi, bằng đúng nền `staging`, **0 lỗi trong code báo cáo** |
| Lint | `node scripts/lint-changed.mjs origin/staging` | exit 0 |
| Spec | `openspec validate dashboard-sis-organization-report-ui --strict` | valid |
| Lockfile | `pnpm install --frozen-lockfile` (ở S6) | khớp |

## Kiểm trên trình duyệt (mock, superadmin)

- **Thẻ picker:** có thẻ Organization Report.
- **Tổng quan:** đủ 13 chỉ số, có thanh trạng thái, bảng so sánh nhóm và câu ghi chú.
- **Drawer:** mở bằng `?drill=…` và có phân trang 20 dòng.
  - Tiêu đề theo từng chỉ số (I1), ví dụ "Total employees in scope: 72" và "Overdue enrollments: 33".
- **Lọc theo khoảng ngày:** hiện câu cách đếm và câu "3 enrollments have no enrollment date…". Nhóm không có dữ liệu bị ẩn.
- **Trang nhóm:**
  - nhóm có con hiện các khối Sub-groups, People và Courses;
  - nhóm lá `g-team-a` ẩn khối Sub-groups (I3).
- **Phạm vi:** với `__mock_scope=branch`, chỉ còn nhóm Sales.
- **Các trạng thái:**
  - `filtered_out` và `no_branch` hiện đúng;
  - `no_data` hiện coverage 0.0% cùng câu báo không có dữ liệu (M4);
  - `error` hiện nút Reload sau khoảng 2s, nhóm không tồn tại hiện not-found sau khoảng 0.6s, ngoài phạm vi hiện thông báo sau khoảng 1.0s;
  - lỗi 4xx không retry.
- **ProfileLink:** hiện toast, drawer vẫn mở.
- **Console:** chỉ có cảnh báo antd đã lỗi thời và cảnh báo thuộc tính SVG, đều có sẵn trước change này.

## Điểm lệch được chấp nhận

1. **PRD AC1.5 (cảnh báo số liệu cũ) và `NOT_READY` bị bỏ** theo hợp đồng BE `feature/report-dashboard`. Điều này đã ghi trong `proposal.md`.
2. **Menu Dashboard hiện cả với người chỉ có quyền Organization Report.** design.md §6 ghi "không thêm case quyền", nhưng spec scenario "Người có quyền thấy thẻ" cần menu hiện, nên phần build đã thêm 2 khoá quyền org vào case DASHBOARD. Quyết định này ghi ở ledger S4. Spec là nguồn ưu tiên.
3. **Typecheck đánh giá theo nền:** 1119 lỗi đã có sẵn trên `staging`. Tiêu chí là 0 lỗi mới trong code của change.
4. **Không có test tự động** (tdd direct, repo không có runner). Bằng chứng thay thế là typecheck, lint và kiểm trên trình duyệt.
5. **403|650002 chỉ được kiểm qua review code** (`ReportBlock.tsx`, `OrgGroupPage.tsx`), vì mock không tạo được mã này.
6. **Hoãn sang change sau (M5–M11):**
   - comment cũ trong `DashboardReportAPI.ts`;
   - hook và key không còn dùng;
   - breadcrumb mất bộ lọc;
   - bỏ 1 trong 2 nhóm thì bị chuyển trang;
   - một số chữ hiển thị chưa nằm trong `labels.ts`;
   - nhãn sidebar "SIS Operational";
   - mock nằm trong bundle production. Phải gỡ trước khi merge `staging`, ở change nối API.

## Cần BE bổ sung (chuyển Tech PIC BE)

- `GET reports/organization/members`: thêm `search` (họ tên) và `sort_by`/`sort_order`.
- `GET reports/organization/courses`: thêm `sort_by`/`sort_order`.
- `GET reports/filter-options`: thêm tra theo id (`ids[]`), hoặc trả nhãn của các giá trị đã chọn trong `meta`.
- `GET reports/organization/groups/:id`: không cần thêm `has_children`, vì FE tự ẩn khối khi danh sách nhóm con rỗng.

Trong code, các chỗ trên được đánh dấu `TODO(be-contract)`.

## Kết luận

Không có lỗi Critical. Không còn Important nào mở. Change sẵn sàng archive. Archive chỉ ghi spec vào `openspec/specs`, không merge code `ops-fe` vào `staging`.
