Tech design: /Users/hello/Documents/upbase-sources/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và hai delta spec. Change này dựng trên change #3 `dashboard-sis-training-report`:
- `CoursePage` với mảng cấu hình `courseTabs`;
- `ClassPage`, các bảng của màn gộp và màn khoá;
- cấu hình drawer `trainingDrill`;
- `metrics.ts`;
- và cơ chế chung của change #1, #2: `DrillDrawer`, `ExportButton`, `ReportShell`, `useReportFilters`, `ProfileLink`.

Mọi quyết định của các change đó vẫn áp dụng.

FE tech design 0.4 dùng cho change này: D11 (phân bố điểm bằng `recharts`), D14 (tab trên query; hai tab mới cùng Unit U13 nên không cần cờ lúc chạy), D15 (drawer). Hợp đồng theo BE design trong `lms-be` (`openspec/changes/upbase-221101-report-dashboard/design.md` trên `origin/feature/report-dashboard`):

| Endpoint | Dùng cho | Theo BE design |
|---|---|---|
| `GET /reports/courses/:id/tests` | Tab By test | Trang bài: loại, ba nhóm, điểm, tỷ lệ đạt, `score_distribution[10]`, số lần làm; sắp, phân trang |
| `GET /reports/courses/:id/tests/:quiz_id` | Màn chi tiết bài | Dòng của bài và `score_distribution[10]` |
| `GET /reports/courses/:id/tests/:quiz_id/students` | Danh sách ở màn bài và drawer | `group` (`NOT_ATTEMPTED`, `COMPLETED`, `AWAITING_GRADING`) hoặc `score_bucket` (0–9); không có cả hai là mọi học viên |
| `GET /reports/courses/:id/sections` | Tab By section | Các phần theo thứ tự và hai dòng `NOT_STARTED_COURSE`, `ALL_SECTIONS_DONE`; không phân trang |
| `GET /reports/courses/:id/sections/students` | Drawer của phần | `section_id?`, `metric` (`DashboardSectionMetric`) |
| `export-data` | Xuất | `TRAINING_COURSE_DETAIL` (`tab` `TESTS`, `SECTIONS`), `TRAINING_TEST_DETAIL`, `TRAINING_TEST_STUDENTS`, `TRAINING_SECTION_STUDENTS` |

Tỷ lệ đạt đã có trong response của các API WP6 mà change #3 dùng: `training/overview`, `courses`, `courses/:id`, `classes`, `groups`, `classes/:id`. Logic lần được tính và xét đạt (WP2) đã xong. WP7.1 đến WP7.3 chưa làm.

Enum có trên nhánh Backend: `DashboardTestStudentGroup`, `DashboardTestStatus`, `DashboardTestOutcome`, `DashboardSectionMetric`.

## Goals / Non-Goals

**Goals:**
- Hai tab mới cắm vào `courseTabs` của change #3 bằng cấu hình.
- Tỷ lệ đạt thêm vào các bảng và khối của change #3 bằng cách thêm cột và chỉ số, không dựng lại bảng.

**Non-Goals:**
- Không làm bảng theo câu hỏi (change #5).
- Không thêm thư viện biểu đồ mới.

## Decisions

### D1. Tỷ lệ đạt: thêm vào cấu hình, không viết lại

- Thêm chỉ số `test_pass_rate` vào `metrics.ts`, gồm đơn vị phần trăm, không bấm được, và câu tooltip theo PRD US11. Khối chỉ số của màn gộp, màn khoá và màn lớp hiện chỉ số này.
- Thêm cột Test pass rate vào `CourseListTable`, `CourseClassesTable`, `CourseGroupsTable`. Cột sắp ở server; giá trị `sort_by` lấy theo DTO của WP6.
- `formatPercent` của change #1 đã đổi `null` thành "No data", nên không cần xử lý riêng.

### D2. Tab By test

- Thêm `tests` vào `courseTabs` với `exportTab: TESTS`.
- `CourseTestsTable` dựng trên `Table`, sắp và phân trang ở server, mặc định theo thứ tự bài trong khoá (không gửi `sort_by`).
- Ô "N/A" và "No data" theo dữ liệu Backend:
  - Backend trả `null` khi không có dữ liệu, Frontend hiện "No data";
  - với giá trị không áp dụng, Frontend hiện "N/A" theo cờ hoặc loại bài Backend trả. Tên trường chờ DTO của WP7; xem Open Questions.
- Tên bài và nút "View details" (`ButtonIcon` hoặc link) mở route chi tiết bài.

### D3. Màn chi tiết bài: route riêng, giữ bộ lọc và tab khi quay lại

- Route: `/operation-dashboard/training/courses/:courseId/tests/:quizId`, bọc như các route Training của change #3.
- Bấm từ tab By test bằng `navigate`, mang theo query bộ lọc. Back của trình duyệt về lại URL có `?tab=tests`.
- Breadcrumb: Training Report › khoá › bài; cấp khoá của breadcrumb trỏ về `?tab=tests`.
- `TestDetailPage` gồm:
  - khối các con số của bài: `MetricGrid` với cấu hình chỉ số của bài, lấy từ `tests/:quiz_id`;
  - `ScoreDistributionChart`;
  - `TestStudentsTable`: danh sách ở trên màn, không phải drawer (BR18.8). Bộ lọc chọn một trên URL (`students_group`), mặc định All, gọi `tests/:quiz_id/students` với `group` hoặc không có;
  - nút "View by question" trỏ tới route bảng câu hỏi của change #5. Hằng route đặt ở `report/constants/routes.ts`. Trước khi change #5 xong, nút ẩn bằng một hằng, để không trỏ vào trang không tìm thấy.

### D4. Phân bố điểm bằng `recharts` (FE D11)

- `ScoreDistributionChart` là một `BarChart` mười cột từ `score_distribution[10]`, nhãn trục "0–10%" … "90–100%", màu cột lấy từ token `var(--up-color-primary)`.
- Bấm một cột có số lớn hơn 0 thì mở `DrillDrawer` với `score_bucket` là chỉ số cột, không có bộ lọc chọn một.
- FE D11 ghi chưa kiểm `onClick` của cột trong `recharts` v3. Task 4.2 kiểm điều này trước. Nếu `onClick` không ổn thì thay bằng một hàng mười nút số dưới biểu đồ; bấm nút mở drawer.
- Bài không chấm điểm không có phân bố: không vẽ biểu đồ, hiện "N/A".

### D5. Tab By section

- Thêm `sections` vào `courseTabs` với `exportTab: SECTIONS` và điều kiện hiện tab: khoá có phần. Phần này lấy từ response `sections`.
  - Muốn biết khoá có phần mà không gọi thêm API, có hai cách:
    - (a) khối chỉ số khoá (`courses/:id`) trả số phần, nếu Backend có;
    - (b) tab vẫn có trong cấu hình nhưng ẩn sau khi query `sections` trả rỗng.
  - Chọn (b) khi DTO của WP6 không có số phần, vì không cần đổi API. Đổi lại, tab có thể hiện ra rồi ẩn đi trong lúc tải. Để tránh nháy, query `sections` chạy ngay khi vào màn khoá, không đợi mở tab. Bảng này không phân trang và nhỏ.
- `CourseSectionsTable` không sắp. Hai dòng cuối vẽ chỉ cột Stopped here. Có ghi chú dưới bảng.

### D6. Cấu hình drawer

| Chỗ bấm | API | Bộ lọc chọn một | Cột |
|---|---|---|---|
| Not attempted, Done, Pending grading của một bài | `tests/:quiz_id/students` với `group` | All (không `group`), Not attempted, Done, Pending grading | Full name, Group, Class, Test status, Score, Result, Attempts |
| Một khoảng của phân bố điểm | Như trên với `score_bucket` | Không | Như trên |
| Completed, In progress, Not started của một phần | `sections/students` với `section_id`, `metric` | All, Completed, In progress, Not started | Full name, Group, Class, Section status, Course progress |
| Stopped here của một phần; hai dòng cuối | Như trên với `metric` `STOPPED`, `NOT_STARTED_COURSE`, `ALL_SECTIONS_DONE` | Không | Như trên |

Cột Score và Result của học viên dùng lại `AssessmentCell` của change #3, để bốn tình huống hiện giống màn lớp.

### D7. Xuất

| Màn | `screen` |
|---|---|
| Tab By test | `TRAINING_COURSE_DETAIL` (`tab: TESTS`) |
| Tab By section | `TRAINING_COURSE_DETAIL` (`tab: SECTIONS`) |
| Màn chi tiết bài | `TRAINING_TEST_DETAIL` (`quiz_id`), gồm các con số, phân bố và danh sách theo bộ lọc của danh sách |
| Drawer của bài | `TRAINING_TEST_STUDENTS` |
| Drawer của phần | `TRAINING_SECTION_STUDENTS` |

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới, và lý do |
|---|---|---|
| 2 Tỷ lệ đạt | `MetricGrid`, `metrics.ts`, các bảng của change #3 | Không; chỉ thêm cấu hình và cột |
| 3 Tab By test | `Table`, `courseTabs`, `DrillDrawer`, `Tooltip`, `ButtonIcon` | `CourseTestsTable`: cấu hình cột riêng dựng trên `Table` |
| 4 Màn chi tiết bài | `ReportShell`, `MetricGrid`, `Table`, `AssessmentCell` (change #3), `BaseBreadCrumbs`, `HookFormRadioGroup` hoặc `BaseSelect` cho bộ lọc chọn một | `TestDetailPage`, `TestStudentsTable`, `ScoreDistributionChart`: repo không có biểu đồ phân bố bấm được; dùng `recharts` đã có |
| 5 Tab By section | `Table`, `courseTabs`, `DrillDrawer` | `CourseSectionsTable`: hai dòng cuối có cấu trúc riêng |

Không màu cứng; màu biểu đồ lấy từ token của repo (FE D17).

## Risks / Trade-offs

- [WP7.1 đến WP7.3 chưa có, DTO trống] → Kiểu tạm ở `training-analytics.ts`. Task 1.2 đối chiếu khi có DTO. Nhóm 3 đến 5 chờ WP7.
- [Tên trường cho "không áp dụng" của từng cột chưa rõ] → D2 dựa vào cờ hoặc loại bài Backend trả. Hỏi Backend (Open Questions).
- [`recharts` v3 có thể không bắt `onClick` của cột như mong muốn] → Có phương án thay ở D4.
- [Tab By section nháy khi khoá không có phần] → Query `sections` chạy ngay khi vào màn khoá (D5).
- [Lối "View by question" trỏ tới màn của change #5] → Ẩn bằng hằng cho tới khi change #5 xong.
- [PRD câu hỏi mở 10, 11, 13 (ngưỡng đạt theo cấp nào, điểm bài Mixed, số lần làm của Quiz) chưa trả lời] → Là phần tính của Backend; Frontend hiện số Backend trả. Ghi vào báo cáo verify.
- [Codekb `ops-fe` STALE] → Dẫn chiếu đã đọc lại trên `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành cùng hoặc sau change #3, khi WP6, WP7 và WP8 đã lên cùng môi trường. Rollback là revert nhánh `ops-fe` của change.

## Open Questions

- Backend: trong response của `tests` và `tests/:quiz_id`, trường nào cho biết một ô là "không áp dụng" (bài không chấm điểm, bài không có ngưỡng), khác với `null` là "không có dữ liệu"?
- Backend: `courses/:id` có trả số phần của khoá không, để ẩn tab By section mà không cần gọi `sections` trước (D5)?
- Design PIC: dạng hiển thị phân bố điểm (FE D11) và vị trí lối "View by question".
