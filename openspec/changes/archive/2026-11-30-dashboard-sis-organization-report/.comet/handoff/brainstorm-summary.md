# Brainstorm summary: dashboard-sis-organization-report

## Đã xác nhận
- Người dùng (2026-11-30): rà nhánh `ops-fe` `origin/uplnd-org-report-overview-groups` (anh Sơn, 6 commit 25–30/11); commit nào dùng lại được thì dùng, commit nào lệch thì tự sửa, vẫn đi đúng luồng Comet.
- Backend WP4 (API Organization Report) đã có trên `lms-be` `origin/feature/report-dashboard` @ `025ecc0`.
- Nhánh của anh Sơn phủ gần hết nhóm 2–5, 7, 8 của tasks.md và một phần thanh bộ lọc của change #2; thiếu màn nhật ký thao tác và `PermissionDetail`.
- Tám chỗ lệch hợp đồng Backend (tham số ngày, mảng id, field `user`, `sort_order`, `search`, tên trường chỉ số, meta danh sách, mã lỗi).

## Đề xuất (chờ duyệt qua Design Wait)
- Nền build: tách nhánh mới từ nhánh của anh Sơn, rebase lên `origin/staging`, giữ nguyên các commit của anh Sơn, sửa bằng commit mới.
- Bỏ phiên giả lập dev (`VITE_REPORT_MOCK`, `dev/`, `services/mock/`, sửa `auth.ts`, `UserProvider.tsx`) vì lệch design D1 đã duyệt ở Open (không có nguồn dữ liệu giả, không đụng luồng đăng nhập).
- Chấp nhận các quyết định khác trên nhánh và cập nhật design theo: thanh bộ lọc có nút Search/Reset; drawer đi sâu giữ trạng thái trong component (URL là việc của change #2); tên người mở trang học viên có sẵn cho tới khi LMS-F004 có route; cấu trúc thư mục `components/report`, `hooks`, `pages`, `services`.
- Spec Patch nhỏ cho `report-shell`: Date range áp khi bấm Search.
- Ô tìm họ tên: giữ, chờ Backend thêm `search` (Q1).

## Còn mở (không đổi cách làm)
- Thẻ Training Report: nhánh đã có khung trống `TrainingReportPage`; giữ như vậy tới change #3.
- Phân công Jira khác thực tế (anh Sơn đã làm nhóm 3, 7, 8 giao cho Dũng).
- Bảng màu `--up-report-*` thêm vào `libs/styles/src/abstract/_tokens.scss`.
