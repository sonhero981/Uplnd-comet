# Báo cáo verify: dashboard-sis-organization-report

Change #1 của LMS-F003 (U2, U3): quyền xem báo cáo có phạm vi, lối vào Dashboard, Activity log, khung báo cáo, Date range, Organization Report. Code: `ops-fe` nhánh `feature/report-dashboard` @ `b274011a3` (đã push), trên `origin/staging` @ `8f2f17e72`. Hợp đồng BE: `lms-be` `origin/feature/report-dashboard` @ `025ecc0`.

Tài liệu đi kèm:
- Đối chiếu spec độc lập: `2026-11-30-dashboard-sis-organization-report-spec-verify.md`.
- Ghi chú build (kiểm đã chạy, AC chờ ngoài change, câu hỏi BE/PO): `2026-11-30-dashboard-sis-organization-report-build-notes.md`.
- Sửa sau verify lần 1: `2026-11-30-dashboard-sis-organization-report-verify-fix.md`.

## Kết quả

| Hạng mục | Kết quả |
|---|---|
| Task | 32/32 |
| Requirement (4 capability) | 31/31 có code: 22 khớp, 6 khớp với lệch đã chấp nhận (chờ BE hoặc LMS-F004), 3 khớp một phần (W1, W2, W4; W1 và W2 đã sửa) |
| Scenario | 56/60 phủ; 1 phủ một phần (W4), 2 chờ BE (Q1, Q10), 1 chưa kiểm được (AC2.4) |
| Design D1–D10 | Theo đúng |
| Issues | CRITICAL 0 · WARNING 5 (W1, W2, W5 đã sửa; W3, W4 chấp nhận) · SUGGESTION 9 (chuyển sau) |

## Kiểm đã chạy

| Kiểm | Lệnh / cách | Kết quả |
|---|---|---|
| Typecheck đầy đủ | `pnpm --dir ../ops-fe typecheck:ops-fe` @ `74fb7d2` | Không có dòng lỗi mới so với staging (1123 lỗi có sẵn của repo). Sửa sau verify chỉ đổi JSX/SCSS, không chạy lại theo quyết định của người dùng |
| Build | `pnpm --dir ../ops-fe build:ops-fe` @ `b274011` | Qua (25.9s), chạy lại sau khi sửa verify |
| Lint file đã đổi | `node scripts/lint-changed.mjs origin/staging` @ `b274011` | 67 file, 0 cảnh báo |
| Design system | `lint:design-system` (0 lỗi), hook design-system trên file đã đổi | Sạch |
| Review | Review phân đoạn A, E; review cuối toàn nhánh (5 Important đã sửa, re-review duyệt); diff sửa sau verify do phiên chính đọc | Duyệt |
| Đối chiếu spec độc lập | Người verify độc lập (chỉ đọc code) | 0 CRITICAL |
| Kiểm trình duyệt | Danh sách 8 phần (Keycloak + BE WP0–WP4), người dùng chạy | Ổn (30/11/2026) |

## Sửa sau verify lần 1 (đã xong, `98d4693`..`b274011`)

- W1: mỗi số Not started, In progress, Completed, Overdue, Behind schedule có tooltip riêng gồm câu cách tính và dòng đơn vị (`MetricInfo.tsx` dùng chung với `MetricCard`).
- W2: bộ lọc ngày có nhãn "Date range".
- W5: `ReportMetrics.scss` dùng `var(--up-shadow-card)` thay màu cứng.

## Lệch đã chấp nhận

- W3: "hôm nay" của ô ngày và validate khoảng ngày từ URL tính theo giờ trình duyệt, chưa theo giờ tenant; BE vẫn chặn bằng `422|650008` và màn hiện câu lỗi. Chuyển sang change #2 (bộ lọc chung).
- W4: thẻ, menu, chặn route đọc quyền từ `/me` gọi một lần mỗi lần tải app; gỡ quyền giữa phiên thì cần tải lại trang mới mất thẻ, menu (thân màn vẫn chặn đúng). Chuyển sang change #2.
- Chờ BE: Q1 (ô tìm họ tên, ẩn sau `REPORT_MEMBER_SEARCH_ENABLED`), Q10 (đường dẫn nhóm chỉ bấm được "All groups"), Q11 ("No due date" cho mọi dòng đi sâu), không có `has_children` (card nhóm con theo số dòng), không có trạng thái first run, Activity log chỉ có mã vai.
- Chờ LMS-F004: bấm tên học viên mở trang học viên có sẵn.

## Chưa kiểm

- AC2.4 với tài khoản học viên không có vai Ops: môi trường hiện có không có tài khoản phù hợp.
- Giao diện sau sửa W1, W2 (tooltip từng ô, nhãn "Date range" thẳng hàng với các bộ lọc khác): kiểm bằng mắt ở lần mở màn kế tiếp.

## Suggestion chuyển sau (không chặn)

S1 câu ghi chú bảng so sánh hiện cả khi rỗng; S2 tỷ lệ từng trạng thái do FE tự tính (cần PO xác nhận); S3, S4 comment cũ; S5 import thừa; S6 ca biên tenant không có cây nhóm và không có lượt; S7 câu thiếu phạm vi hiện ngay dưới form vai (Design/PO chốt); S8 chuỗi "No data" viết thẳng; S9 màn chi tiết vai của superadmin không hiện hai quyền báo cáo. Chi tiết và file:line ở báo cáo đối chiếu spec.

## Kết luận

Không còn CRITICAL hay WARNING mở. Các lệch còn lại phụ thuộc BE, LMS-F004 hoặc thuộc change #2, đã ghi ở trên. Change đủ điều kiện sang archive.
