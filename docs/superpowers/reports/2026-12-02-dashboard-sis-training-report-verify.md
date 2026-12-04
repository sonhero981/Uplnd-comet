# Báo cáo verify: dashboard-sis-training-report

Change: `dashboard-sis-training-report` (LMS-F003, change #3). Ngày: 2026-12-02. Repo code: `ops-fe`, nhánh `feature/report-dashboard`, thay đổi chưa commit (commit sau khi verify). Backend thử: `lms-be` nhánh `feature/report-dashboard-schedule-wp9-10` chạy local (Node 20), `VITE_REPORT_MOCK=false`, đăng nhập Keycloak staging.

## Kết luận

Phần FE của change đạt các yêu cầu trong delta spec, kiểm trên BE thật. Hai việc phụ thuộc bên khác được đưa ra khỏi phạm vi build (xem "Chờ bên khác"). Không có lỗi chặn.

## Kiểm tra đã chạy

| Kiểm tra | Kết quả |
|---|---|
| `typecheck:ops-fe` | 1126 lỗi TS, baseline trước khi sửa 1127. Không lỗi mới (một lỗi TS2590 không liên quan ở `FormRequest.tsx` biến mất). Một lỗi TS5076 do change gây ra ở `TrainingDrillHost.tsx` đã được sửa trước khi đo |
| `lint:design-system` | exit 0 |
| `vite build` | exit 0 (bản đầu fail vì TS5076, đã sửa) |
| ESLint trên các file đã sửa | 0 lỗi, 0 cảnh báo |
| Review độc lập (task 1, nhóm 3 đến 5) | Tuân thủ spec, chất lượng đạt; một finding Important (mang `is_graded`, `has_threshold`, `required_percent_score` vào kiểu cột bài) đã sửa |
| Test tay với BE thật | Mọi request `/reports/*` trả 200, không có 422 |

## Đối chiếu yêu cầu và AC

| Yêu cầu (nguồn) | Kết quả | Bằng chứng |
|---|---|---|
| Lối vào Training Report (BR2.3, US22) | Đạt | Tài khoản chỉ Organization: "You do not have access to this page", chỉ có `/me`, không có `/reports/*`, menu chỉ "Organization Report". Chỉ Training: menu chỉ "Training Report". Superadmin: thấy cả hai |
| Khối chỉ số gộp (AC22.1) | Đạt | Màn gộp: 22 khoá, 23 lớp, 20 học viên, 47 lượt, bốn trạng thái 6+10+29+2=47; đơn vị `Unit: …` hiện trên từng ô. Ảnh `01-overview.png` |
| Bảng theo nhóm của màn gộp (AC22.2) | Đạt | 9 cột đúng thứ tự, ghi chú "A learner taking several courses is counted once per enrollment…" |
| Danh sách khoá (AC22.3) | Đạt | Các cột Course, Course category, Classes, Learners, Overdue, Behind schedule, Learner completion rate, Average progress, kèm ô tìm và ghi chú; sắp theo cột gửi `sort_by=student_count`, 200 |
| Ô tìm chỉ thu hẹp danh sách (AC22.4) | Đạt | Gõ "Grading": URL `?course_search=Grading`, chỉ gọi lại `/reports/courses?search=`; khối chỉ số và bảng nhóm không tải lại; không vào dữ liệu xuất |
| Khối chỉ số của một khoá (AC6.2) | Đạt | Classes, Groups with assigned learners, Assigned learners, Learners by status (bốn số + Behind schedule), Learner completion rate, Average progress. Ảnh `02-course-by-class.png` |
| Các tab của khoá (AC6.1) | Đạt (hai tab By class, By group) | `?tab=groups` trên URL; đổi tab chỉ gọi `/groups`, không tải lại khối chỉ số; quay lại từ lớp giữ `tab` (đã sửa task 4.1, kiểm ở mức code và URL) |
| Bảng theo lớp (AC6.3) | Đạt | 9 cột đúng; bấm tên lớp mở màn lớp |
| Bảng theo nhóm của khoá (AC6.4) | Đạt | 9 cột đúng; ghi chú "A learner in several groups is counted in each group, so row totals may exceed the course figures." Ảnh `03-course-by-group.png` |
| Đi sâu (BR6.5, BR8.6) | Đạt | Drawer từ khối chỉ số (`course_id`), bảng By class (`+class_id`), bảng By group (`+group_id`), danh sách khoá (Overdue, Behind); tất cả 200. Không còn request drilldown thiếu `course_id` |
| Bộ lọc của drawer (AC8.8) | Đạt | Mở sẵn đúng loại ("In progress"), tiêu đề ghi đối tượng và con số, "1 rows" khớp con số, đổi sang All gửi `metric=ALL`. Ảnh `05-course-drawer.png` |
| Danh sách học viên của lớp (AC7.1, AC7.6) | Đạt | Cột Full name, Status, Progress (%), Behind schedule (Yes/No), mỗi bài một cột theo thứ tự response; cuộn ngang, cột Full name cố định; khoảng ngày không khớp thì bảng rỗng "No data". Ảnh `04-class-detail.png` |
| Ô bài kiểm tra (AC7.2, AC7.4, AC7.5) | Đạt | Thấy đủ: Not attempted, Pending grading, Not graded, "16 Failed", "80 Passed", "0 Failed" (điểm 0 kèm kết quả), "100 N/A" (bài không có ngưỡng). Trường hợp điểm 0, N/A kiểm bằng dữ liệu thử nghiệm đã khôi phục |
| Ghi chú ngưỡng đạt (BR0.18, AC7.3) | Đạt (sau khi sửa ở vòng 2) | Review cuối phát hiện tooltip chỉ có "Pass mark N%" mà thiếu câu của spec; đã sửa (task 7.1). Tooltip cạnh tiêu đề cột bài hiện hai dòng: "Pass mark 80%" rồi "Passed and Failed are based on the pass mark currently set on the test, using the highest-scoring attempt. The pass mark doesn't affect course completion; a finished test counts toward progress." Ảnh `06-class-tooltip.png` |
| Liên kết sang Organization Report (BR8.2) | Đạt | Mở `organization-report?course_ids=…&date_from=…&date_to=…`; ẩn khi chỉ có quyền Training |

Phạm vi quyền: Training toàn công ty thấy 22 khoá, 47 lượt; Training "My branches" (quản lý nhóm LMS) thấy 17 khoá, 24 lượt, và hiện empty state "You don't manage any branch in the group structure yet" khi chưa quản lý nhóm nào.

## Review tích hợp cuối (vòng 1) và sửa

Reviewer độc lập (model mạnh nhất) cho PASS WITH NOTES, không có lỗi Critical. Một lỗi Important (AC7.3, xem bảng) và ba điểm nhỏ đã sửa ở nhóm task 7: tooltip cột bài (7.1); khôi phục kiểm lớp không thuộc khoá của route, kiểm: mở lớp dưới khoá sai hiện "This class doesn't exist or has been removed." (7.2a); tiêu đề khoá không để trống và không hiện "0 classes" khi `empty_reason` có giá trị (7.2b). Còn lại ghi nhận, không sửa ở FE:

- **Danh mục khoá luôn rỗng:** BE `GET /reports/courses/:id` không trả danh mục, nên thẻ tiêu đề khoá và lớp không hiện được. Chờ Backend.
- **Cột "Due date" trong drawer luôn rỗng:** BE `DashboardLineRow` không có hạn học. Chờ Backend.
- **Khoá sắp xếp khi xuất file:** `exportRequests.ts` vẫn truyền khoá của FE (`learners`, `category`, `test_pass_rate`); cần đối chiếu với danh sách giá trị cho phép của BE khi WP8 có.
- `toPaged` bỏ `may_exceed_total` và `counts_by_enrollment`; ghi chú dưới bảng là chữ tĩnh nên chưa ảnh hưởng.
- Ẩn "0 classes" dựa vào `empty_reason`, nên cũng ẩn khi bộ lọc không khớp gì (trang chưa có tín hiệu riêng cho người xem không có nhánh).

## Trạng thái change (quyết định 2026-12-02)

**Chưa archive.** Change giữ ở phase archive, mở, cho đến khi Backend xong hai việc dưới đây; lúc đó làm nốt 5.3 và 6.1 rồi mới archive và merge spec. FE, verify và báo cáo này đã xong. Người làm: Ngô Quang Dũng (5.3), Nguyễn Hùng Sơn phối hợp cho 6.1 (change `dashboard-sis-report-export`).

## Chờ bên khác (đưa ra khỏi phạm vi build, quyết định 2026-12-02)

- **Khối chỉ số của lớp theo prototype (trước là task 5.3):** `GET /reports/classes/:id` chỉ trả `pass_rate`, `passed_count`, `graded_count`, không trả số trạng thái, tiến độ, hoàn thành. Màn lớp hiện chỉ có thẻ tiêu đề, ô Test pass rate và bảng học viên. Việc cần: Backend bổ sung `metrics` cho lớp.
- **Nội dung file xuất (trước là task 6.1):** WP8 (export) chưa có. Phần FE đúng: màn gộp không gửi `course_search`, màn khoá kèm `tab`. AC7.5 phần file xuất (ô "Chưa làm", "Chờ chấm", "0") chưa nghiệm thu được.
- **Hồ sơ học tập (LMS-F004):** tên học viên chưa bấm được như thiết kế.

## Chỗ khác với design (đã ghi trong `.comet/rulings.md`)

- Dùng `Link` thường thay `CrossLink` vì ops-fe không có component `CrossLink`.
- Header màn lớp lấy tên khoá bằng một request course-detail thêm (response lớp chỉ có `class.course_id`).
- Bảng lớp không còn sắp xếp theo cột (BE không hỗ trợ), nên đã bỏ icon sắp xếp.
- Ô tìm khoá chỉ nạp giá trị từ URL một lần: nút Back của trình duyệt không cập nhật ô đang mở; quay về qua breadcrumb thì mất chữ đã gõ. Spec không yêu cầu giữ.

## Phát hiện ngoài phạm vi (không do change này gây ra)

- Code Pass rate, tab By test, By section, màn Test và Questions đã có trong `ops-fe` từ trước (thuộc change #4, #5); mapper của chúng chưa làm, làm ở các change đó.
- BE chỉ trả học viên thuộc phạm vi nhóm: lớp "Brand Communication Strategy" có 9 học viên, báo cáo chỉ hiện 4. Là hành vi của BE; nên xác nhận với Backend đó có phải ý muốn.
- Còn các cảnh báo antd `deprecated` và thuộc tính SVG (`fill-rule`, `clip-rule`) trong console, có sẵn từ trước.

## Rủi ro còn lại

- Chưa test với My branches ở màn khoá và lớp (chỉ màn gộp).
- Chưa kiểm hồi quy `typecheck` theo từng file (chỉ so tổng số lỗi và danh sách lỗi theo file với baseline).

Ảnh chụp: `docs/superpowers/reports/dashboard-sis-training-report-evidence/`.
