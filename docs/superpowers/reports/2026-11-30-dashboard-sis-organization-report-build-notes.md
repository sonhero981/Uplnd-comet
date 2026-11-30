# Ghi chú build cho verify: dashboard-sis-organization-report

Change #1 của LMS-F003 (U2, U3). Code: `ops-fe` nhánh `feature/report-dashboard`, các commit của change từ `a3abcd869` tới `74fb7d2e8` (trên 6 commit của anh Sơn `7a9eb0d2c`…`c5ebb729b`). Báo cáo này phục vụ task 9.3 và để `/comet-verify` dùng lại.

## Kiểm đã chạy

| Kiểm | Kết quả |
|---|---|
| `pnpm --dir ../ops-fe typecheck:ops-fe` (một lần ở cuối, @`74fb7d2`) | 1123 lỗi, không có dòng lỗi mới so với staging; lỗi trong file của nhánh chỉ là `libs/core/src/types/dashboard/index.ts:175` và `libs/core/src/types/index.ts:68`, có sẵn trên `origin/staging` |
| `pnpm --dir ../ops-fe build:ops-fe` | Qua |
| `node scripts/lint-changed.mjs origin/staging` | 67 file, 0 cảnh báo |
| `pnpm lint:design-system` | 0 lỗi (cảnh báo cũ của repo) |
| Review từng phân đoạn A, E và review cuối toàn nhánh (24 commit) | Duyệt sau sửa; 5 lỗi Important của review cuối đã sửa, re-review duyệt |
| Kiểm trình duyệt theo danh sách 8 phần (Keycloak, BE WP0–WP4) | Người dùng báo ổn ngày 30/11/2026 |

## AC chờ ngoài change

- Hồ sơ học tập LMS-F004 chưa có: bấm tên học viên đang mở trang học viên có sẵn (BR5.4).
- AC1.5 và trạng thái "chưa có lần cập nhật" (first run): Backend không có trạng thái này (dữ liệu tính lúc gọi, `as_of` là thời điểm request), nên màn không có trạng thái first run.
- Ô tìm theo họ tên ở danh sách người chờ Backend thêm `search` (Q1); FE ẩn sau `REPORT_MEMBER_SEARCH_ENABLED`.
- AC2.4 với tài khoản học viên không có vai Ops: chưa kiểm được trong môi trường hiện có.
- Ảnh chụp từng màn cho PO, Design PIC (task 9.1): người dùng chụp khi gửi PO.

## Câu hỏi gửi Backend

- Q1: `GET /reports/organization/.../members` chưa nhận `search`; PRD dòng 930 bắt buộc "Search by full name".
- Q10: `groups/:id` trả `path` là chuỗi tên, không có id từng cấp; PRD dòng 927 bắt buộc bấm một cấp để mở nhóm đó. Tên nhóm có " / " bị tách sai.
- Q11: dòng đi sâu không có hạn học; PRD dòng 932 bắt buộc cột Hạn học, "No due date" chỉ khi trống. FE đang hiện "No due date" cho mọi dòng.
- Danh sách `groups` và `children` chỉ gồm nhóm có lượt khớp và chi tiết nhóm không có `has_children`: nhóm có nhóm con chưa có lượt thì card nhóm con ẩn; bảng nhóm cần lý do rỗng tính theo nhóm.
- Activity log chỉ ghi `metadata.role_code`, chưa có tên vai; chưa có hàng EXPORT, SCHEDULE_*.

## Câu hỏi gửi PO

- Câu "This item was not found." (đang `TODO(copy)`, dùng chung cho nhóm không tồn tại và id bộ lọc đã xoá).
- Câu cách tính một câu của từng chỉ số (đang `TODO(copy)` chờ PO duyệt).
- Cột Time của Activity log: giờ trình duyệt hay giờ tenant (PRD BR0.19 chỉ quy định ngày ghi danh, hạn học, khoảng lọc).
- Đã rõ, không cần hỏi: tỷ lệ hoàn thành ở bảng khoá dùng `completion_rate` (PRD BR0.26, "tên khác Tỷ lệ lượt hoàn thành").

## Ghi chú thiết kế

- Bảng màu báo cáo là các biến `--up-report-*` trong `libs/styles/src/abstract/_tokens.scss` (có từ nhánh của anh Sơn). Lượt sửa cuối đổi màu cứng của bộ chọn loại biểu đồ sang biến theme gần nhất, có vài màu không trùng tuyệt đối (đường combo `#6fd195` → `#65d397`, bóng hover, skeleton).
- Cờ `skipErrorToast` mới ở `libs/service` (mặc định tắt) bật cho mọi request báo cáo; lỗi tải ô chọn của bộ lọc hiện không báo gì, chuyển sang change #2 (BR8.7).
- Hai lỗi TS2322 có sẵn ở form vai (`AddRole.tsx`, `PermissionGroupList.tsx`) được xử lý tại chỗ gọi bằng ép kiểu và spread có chú thích; gốc ở `libs/hooks`, `libs/ui` không sửa.
