---
archived-with: 2026-12-02-dashboard-sis-training-test-section
status: final
---
Tech design: /Users/andrewngo/Documents/upbase-resource/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và hai delta spec. Đối chiếu lại ngày 2026-12-02 với `ops-fe` `origin/staging` (`aba907ab3`) và `lms-be` `origin/feature/report-dashboard`; bản mở change viết khi WP7 chưa có và code FE chưa có. Hiện trạng đã khác:

- **Backend WP6 và WP7 đã xong.** Năm route của change này có thật: `lms-be:apps/ops/src/dashboard/training-analytics/dashboard-training-analytics.controller.ts:37,57,81,106,125` (hai route câu hỏi ở dòng 145, 170 thuộc change #5). WP8 (`export-data`) vẫn chưa làm.
- **FE đã dựng sẵn phần lớn giao diện của change này** (cùng cả phần của change #5) từ nhánh UI trước, gọi API thật qua `ops-fe:apps/ops-fe/src/apis/dashboard-report/DashboardReportTrainingAPI.ts:140-211`: tab By test và By section, `TestDetailPage`, biểu đồ phân bố bằng `recharts`, drawer bài và phần, route chi tiết bài, nút xuất, cột và chỉ số Test pass rate.
- **Nhưng FE chưa khớp hợp đồng BE thật.** Năm hàm WP7 trả thẳng response BE vào type tạm `ops-fe:libs/core/src/types/dashboard/training-analytics.ts:5` (ghi "bản tạm"), tên trường lệch BE, không có lớp normalize như WP6 (`dashboardReportTrainingNormalize.ts`).

Vì vậy change này là **nối FE có sẵn vào BE thật**: viết lớp normalize và sửa các chỗ lệch, không dựng màn mới. Hành vi mô tả trong hai delta spec không đổi.

Tên thành phần thật (khác tên ở bản mở change):

| Bản cũ ghi | Thực tế ở `ops-fe` |
|---|---|
| `CoursePage`, `courseTabs` | `CourseDetailPage`, `COURSE_TABS` + `COURSE_TAB_API` (`report/training/course/courseTabs.tsx:36-109`) |
| `ClassPage` | `ClassDetailPage` |
| `CourseListTable`, `CourseClassesTable`, `CourseGroupsTable` | `TrainingCourseTable`, `CourseClassTable`, `CourseGroupTable` (cột ở `courseColumns.tsx`, `trainingCourseColumns.tsx`) |
| `metrics.ts` | `report/constants/trainingMetrics.ts` (có `test_pass_rate`, dòng 21) |
| cấu hình drawer `trainingDrill` | `TrainingDrillHost` + `TestDrillDrawer`, `SectionDrillDrawer` |
| `CourseTestsTable`, `TestStudentsTable`, `ScoreDistributionChart`, `CourseSectionsTable` | `CourseTestTable`, `TestStudentTable`, `ScoreDistribution`, `CourseSectionTable` |
| `libs/core/src/types/dashboard-report/` | `libs/core/src/types/dashboard/` |

## Hợp đồng Backend (đã đọc ở `lms-be`)

Chung: `StaffGuard`; quyền Training; 403 ngoài phạm vi, 404 khoá hoặc bài không thuộc tenant hoặc không thuộc khoá, 422 sai tham số. Mọi response có `meta` gồm `as_of`, `state`, `empty_reason`. Điểm là **phần trăm điểm tối đa** (0–100).

| Endpoint | Query | Response |
|---|---|---|
| `GET reports/courses/:id/tests` | bộ lọc chung, phân trang, `sort_order`, `sort_by?`: `name`, `quiz_type`, `not_attempted_count`, `completed_count`, `awaiting_grading_count`, `average_score_percentage`, `max_score_percentage`, `min_score_percentage`, `pass_rate`, `average_attempts`; không gửi thì theo thứ tự bài | `{ items: DashboardTestRow[], meta }` |
| `GET .../tests/:quiz_id` | bộ lọc chung | `{ as_of, state, empty_reason, ..., test: DashboardTestRow \| null }`; **không có `course_id`** |
| `GET .../tests/:quiz_id/students` | bộ lọc chung, phân trang, `group?` (`NOT_ATTEMPTED`, `COMPLETED`, `AWAITING_GRADING`; không có `ALL`) hoặc `score_bucket?` (0–9); hai tham số loại trừ nhau (cả hai là 422); không sắp | `{ items, meta }`, mỗi người một dòng |
| `GET .../sections` | bộ lọc chung; không phân trang, không sắp | `{ ..., items: DashboardSectionRow[] }` (không có `meta` phân trang) |
| `GET .../sections/students` | bộ lọc chung, phân trang, `metric` (bắt buộc; `ALL`, `COMPLETED`, `IN_PROGRESS`, `NOT_STARTED`, `STOPPED`, `NOT_STARTED_COURSE`, `ALL_SECTIONS_DONE`), `section_id` (bắt buộc trừ hai metric cuối) | `{ items, meta }` |

`DashboardTestRow`: `quiz_id`, `name`, `quiz_type` (`CHAPTER_TEST|MID_TERM_TEST|FINAL_TEST|QUIZ`), `position`, `is_graded`, `has_threshold`, `required_percent_score`, `not_attempted_count`, `completed_count`, `awaiting_grading_count`, `average_score_percentage`, `max_score_percentage`, `min_score_percentage`, `pass_rate`, `average_attempts`, `score_distribution` (`number[10] | null`).

Dòng học viên của bài: `user_id`, `full_name`, `groups[{id,name}]`, `class{id,name,code}`, `status` (`NOT_ATTEMPTED|AWAITING_GRADING|GRADED`), `score_percentage`, `provisional_score_percentage`, `outcome` (`PASSED|FAILED|NOT_APPLICABLE|null`), `attempt_count`. Dòng phần: `row_type` (`SECTION|NOT_STARTED_COURSE|ALL_SECTIONS_DONE`), `section_id`, `name`, `position`, `completed_count`, `in_progress_count`, `not_started_count`, `completion_rate`, `stopped_count`. Dòng học viên của phần: `user_id`, `full_name`, `groups`, `class`, `section_status`, `course_progress`, `is_course_completed`.

Tỷ lệ đạt ở WP6: trường `pass_rate` (kèm `passed_count`, `graded_count`) có ở `training/overview`, `courses`, `courses/:id`, `courses/:id/classes`, `courses/:id/groups`, `classes/:id`; **`training/groups` không có**. `sort_by` là `pass_rate` (không phải `test_pass_rate`) ở `courses`, `classes`, `groups` của khoá. FE đã ánh xạ ở `dashboardReportTrainingNormalize.ts:428`.

## Goals / Non-Goals

**Goals:**
- Mọi màn của hai delta spec chạy đúng với BE thật: không lệch tên trường, không 422, không màn trống do đọc `undefined`.
- Giữ cấu hình đã có (`COURSE_TABS`, `TrainingDrillHost`, `EXPORT_REQUEST`), chỉ sửa chỗ lệch.

**Non-Goals:**
- Không dựng lại màn đã có; không làm bảng theo câu hỏi (change #5, cũng đã có sẵn FE cần nối riêng).
- Không thêm thư viện biểu đồ.

## Decisions

### D1. Lớp normalize cho WP7, đặt cạnh lớp của WP6

- Thêm `normalizeTestRows`, `normalizeTestDetail`, `normalizeTestStudents`, `normalizeSections`, `normalizeSectionStudents` ở `apis/dashboard-report/dashboardReportTrainingNormalize.ts` (hoặc file riêng cùng thư mục) và gọi trong năm hàm của `DashboardReportTrainingAPI.ts`, như WP6.
- Type tạm `training-analytics.ts` đổi thành type theo BE, bỏ ghi chú "tạm". Ánh xạ đổi tên (`scored`→`is_graded`, `pass_mark`→`has_threshold`+`required_percent_score`, `not_attempted`→`not_attempted_count`, `average_score`→`average_score_percentage`, `class_name`→`class.name`, `result`→`outcome`…) nằm ở lớp normalize; component chỉ biết type FE.
- Mỗi hàm normalize có kiểm đơn vị với dữ liệu mẫu theo đúng DTO (hai trường hợp không áp dụng, rỗng, null).

### D2. "N/A" và "No data" theo cờ của BE

- Bài **không chấm điểm** (`is_graded = false`): điểm trung bình, cao, thấp và phân bố hiện "N/A". Bài **không có ngưỡng** (`has_threshold = false`): Pass rate hiện "N/A".
- Giá trị `null` khi cờ cho phép áp dụng: "No data". Phân bố của bài có chấm điểm mà chưa ai có điểm là mảng mười số 0: nhận ra bằng tổng bằng 0, hiện "No data".
- `average_attempts` chỉ có "No data" (null khi chưa ai nộp). Trong danh sách học viên, bài không ngưỡng có `outcome = NOT_APPLICABLE`, hiện "N/A".
- BE không có `question_type`, `manual_grading`, `has_ungraded_essay`, `max_score`: cột Type hiện nhãn từ `quiz_type`; bỏ chỗ FE dùng các trường đó.

### D3. Sắp xếp: ánh xạ sort key FE sang BE

- Bảng By test gửi `sort_by` của BE (danh sách ở bảng hợp đồng); FE hiện gửi thẳng `dataIndex` nên sẽ bị 422. Thêm bảng ánh xạ riêng cho `tests` cạnh `trainingSort`.
- Cột Test pass rate ở bảng khoá, lớp, nhóm gửi `pass_rate`; đã đúng.

### D4. Màn chi tiết bài không dùng `course_id`

- Response chi tiết bài không có `course_id`: `TestDetailPage` bỏ phép so `detail.course_id` (`TestDetailPage.tsx:33`). Bài không thuộc khoá do BE trả 404, màn hiện trạng thái không tìm thấy từ lỗi đó. Khối "không có quyền, không có bài" theo `meta.state` và `test: null`.
- Danh sách học viên dùng `rowKey = user_id` (BE gộp mỗi người một dòng; spec BE nói "mỗi lượt một dòng", lệch code BE, đã ghi ở Open Questions).
- Bộ lọc chọn một: All là không gửi `group` (BE không nhận `ALL`); chọn một nhóm thì gửi `group` đúng enum; bấm khoảng điểm gửi `score_bucket`, không gửi `group`.
- Cột Score và Result của danh sách và drawer dùng `AssessmentCell` của change #3 như đã chọn ở bản đầu; `testStudentColumns.tsx` hiện tự vẽ nên đổi sang dùng nó, ánh xạ `status`/`score_percentage`/`outcome` sang `cell` của `AssessmentCell`.

### D5. Tab By section: ẩn khi khoá không có phần

- BE không trả số phần ở `courses/:id`; chọn (b): query `sections` chạy ngay khi vào màn khoá, tab `sections` ẩn khi `items` rỗng. FE hiện luôn hiện tab với câu "no sections"; đổi sang ẩn để đúng spec (AC19.4). Giữ query chạy sớm để tránh nháy; trong lúc tải, tab ẩn (không hiện rồi biến mất).
- `normalizeSections` tách `items` thành các dòng `SECTION` và hai dòng cuối theo `row_type`; bảng không sắp, không phân trang.
- Drawer của phần: `metric` bắt buộc; hai dòng cuối gửi `metric` `NOT_STARTED_COURSE` hoặc `ALL_SECTIONS_DONE` và không gửi `section_id`; "Stopped here" gửi `STOPPED` kèm `section_id`. Bộ lọc chọn một chỉ cho Completed, In progress, Not started.

### D6. Phân bố điểm

- `ScoreDistribution` (recharts `^3.1.0`, lock 3.10.0) đã có `onClick` cột và hàng mười số bấm được bên dưới (`ScoreDistribution.tsx:42,48-60`): bỏ phương án "kiểm rồi mới quyết" của bản cũ; chỉ kiểm bằng dữ liệu thật rằng bấm cột mở drawer với `score_bucket` đúng chỉ số.
- Khoảng 0–9 ứng với `[0,10)` … `[90,100]`; nhãn trục theo đó. Bài không chấm điểm (`score_distribution = null`): "N/A", không vẽ.

### D7. Xuất (chờ WP8)

`EXPORT_REQUEST` đã có đủ `courseDetail`, `testDetail`, `testStudents`, `sectionStudents`, và `ExportButton` đã gắn qua `ReportShell`. Còn các tham số ghi `TODO(be-contract)` (`score_bucket`, `sort_by`); đối chiếu với `DashboardExportQueryDto` khi WP8 có DTO. Không làm trong change này nếu WP8 chưa xong; ghi vào báo cáo verify.

### Thành phần dùng lại và thành phần mới (ops-fe)

Không có thành phần mới. Dùng lại: `COURSE_TABS`, `CourseTestTable`, `TestDetailPage`, `TestStudentTable`, `ScoreDistribution`, `CourseSectionTable`, `TrainingDrillHost`, `AssessmentCell`, `ReportShell`, `ExportButton`, `Table`, `BaseBadge`, `Tooltip`. Thay đổi là sửa component và thêm lớp normalize. Không màu cứng (FE D17).

## Risks / Trade-offs

- [Chưa chạy các màn này với BE thật, lỗi lệch có thể nhiều hơn danh sách đã suy ra từ mã] → Nhóm 2 của tasks chạy từng màn với tài khoản thật và ghi từng lỗi.
- [Tab By section ẩn đi trong lúc tải làm người dùng không thấy tab] → Chỉ hiện sau khi query trả; chấp nhận, phù hợp spec.
- [Drawer cột "Điểm trắc nghiệm tạm" (`provisional_score_percentage`) có ở BE nhưng chưa có trong spec FE] → Không hiện cột; hỏi Design PIC (Open Questions).
- [Spec BE nói mỗi lượt một dòng, code BE gộp mỗi người một dòng] → FE theo code BE; báo Backend.
- [PRD câu hỏi mở 10, 11, 13 chưa trả lời] → Phần tính của Backend; FE hiện số BE trả. Ghi vào báo cáo verify.
- [Codekb `ops-fe` STALE] → Đã đọc lại trên `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành khi WP6, WP7 đã lên cùng môi trường (đã có trên nhánh BE). Rollback là revert nhánh `ops-fe` của change.

## Open Questions

- Design PIC: có hiện "Điểm trắc nghiệm tạm" trong danh sách học viên của bài không; dạng hiển thị phân bố điểm (FE D11).
- Backend: spec nói danh sách học viên mỗi lượt một dòng, code gộp mỗi người một dòng; bản nào đúng.
- Đã trả lời từ BE: "không áp dụng" khác "không có dữ liệu" bằng hai cờ `is_graded`, `has_threshold` (D2); `courses/:id` không trả số phần (D5 chọn (b)).
