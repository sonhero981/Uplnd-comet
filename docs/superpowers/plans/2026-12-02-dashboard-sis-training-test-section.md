---
change: dashboard-sis-training-test-section
design-doc: openspec/changes/dashboard-sis-training-test-section/design.md
base-ref: bc3a5d9a2f79ad5ba3561378ae067b6b62d274e6
archived-with: 2026-12-02-dashboard-sis-training-test-section
---

# Training Report theo bài, theo phần và tỷ lệ đạt: nối giao diện với API WP6/WP7 thật Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Task completion is tracked in `tasks.md`, not here.

<!-- comet-task-authority: openspec/changes/dashboard-sis-training-test-section/tasks.md -->

**Goal:** Các màn By test, chi tiết bài, By section, drawer và tỷ lệ đạt của `ops-fe` (đã dựng sẵn) chạy đúng với API WP6/WP7 thật của `lms-be`, đúng hai delta spec.

**Architecture:** Giữ nguyên các màn. Đổi kiểu FE theo DTO BE, thêm lớp normalize cho năm hàm WP7 cạnh lớp của WP6, sửa component đọc trường theo type mới, ánh xạ `sort_by`, ẩn tab By section khi rỗng.

**Tech Stack:** `ops-fe` (Vite, React Router, antd qua `@ops/ui`, react-query, recharts ^3.1.0). Repo: `/Users/andrewngo/Documents/upbase-resource/ops-fe`, nhánh `feature/report-dashboard` (đang trùng `origin/staging` `aba907ab3`).

**Spec:** `openspec/changes/dashboard-sis-training-test-section/design.md` (D1–D7), delta spec `specs/uplnd/dashboard-sis/training-test-report/spec.md` và `training-pass-rate/spec.md`, `tasks.md`. Bảng hợp đồng BE chi tiết và bảng lệch tên trường: `/private/tmp/claude-501/-Users-andrewngo-Documents-upbase-resource-Uplnd-comet/3e53bd55-a872-4e00-be70-d75b1d85cfe3/scratchpad/wp7-fe-recon.md` mục 1 và 3 (nếu mất file, đọc DTO BE ở `lms-be`).

## Global Constraints

- Đọc trước, theo thứ tự: `ops-fe/.claude/CLAUDE.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`, rồi `docs/codekb/ops-fe/{architecture,code-structure}.md` (đường dẫn tuyệt đối dưới `/Users/andrewngo/Documents/upbase-resource/Uplnd-comet/`).
- Tìm code bằng CodeGraph: `codegraph explore "<symbol>" -p /Users/andrewngo/Documents/upbase-resource/ops-fe`. Tìm component có sẵn trước khi viết UI; dùng wrapper `@ops/ui` trước `antd` thô; không tạo component mới (design: không có thành phần mới); không màu cứng (hook design-system chặn).
- BE là nguồn sự thật cho tên trường, đọc bằng `git -C /Users/andrewngo/Documents/upbase-resource/lms-be show "origin/feature/report-dashboard:<path>"`: `libs/modules/src/lib/dashboard/training-analytics/dashboard-training-analytics.types.ts`, `libs/interface/src/lib/dto/dashboard/training-analytics/dashboard-training-analytics-query.dto.ts`, `libs/constants/src/lib/dashboard/dashboard.constants.ts`.
- Điểm BE là phần trăm điểm tối đa (0–100). Bài `!is_graded`: điểm và phân bố "N/A". Bài `!has_threshold`: Pass rate "N/A". `null` khi áp dụng: "No data". `score_distribution` là `number[10]|null`.
- `sort_by` của bảng By test: `name`, `quiz_type`, `not_attempted_count`, `completed_count`, `awaiting_grading_count`, `average_score_percentage`, `max_score_percentage`, `min_score_percentage`, `pass_rate`, `average_attempts`. Sai là 422. `sort_by` của tỷ lệ đạt ở khoá, lớp, nhóm là `pass_rate`.
- `students` của bài: `group` (`NOT_ATTEMPTED|COMPLETED|AWAITING_GRADING`, không có `ALL`) loại trừ `score_bucket` (0–9). `sections`: `{items}` không phân trang, `row_type` `SECTION|NOT_STARTED_COURSE|ALL_SECTIONS_DONE`. `sections/students`: `metric` bắt buộc, `section_id` bắt buộc trừ hai metric cuối.
- Chi tiết bài không có `course_id`. `training/groups` không có `pass_rate`.
- Kiểm mỗi task: `eslint --max-warnings=0` trên file đã sửa, typecheck giới hạn (tsconfig tạm kế thừa `apps/ops-fe/tsconfig.checker.json` với `"include": []` và `"files"`; không chạy `typecheck:ops-fe` đầy đủ, mất hơn 30 phút), kiểm đơn vị với dữ liệu mẫu đúng DTO khi có logic. Commit mỗi task, hook husky phải qua (không bỏ qua). Không push.

## Review Focus

- Bài không chấm điểm, bài không ngưỡng và bài chưa ai làm hiện đúng "N/A" hoặc "No data", không hiện "0" hay "NaN".
- Khoá không có phần: không thấy tab By section, kể cả lúc đang tải.
- Gửi `group=ALL` hay `group` cùng `score_bucket` là 422: bộ lọc All không gửi gì.
- Sắp cột nào ở bảng By test cũng không 422.
- Màn chi tiết bài mở được khi response không có `course_id`.

## Task 1: Kiểu và lớp normalize WP7

<!-- comet-task-ref:1c52854f-dc35-4341-9aa4-440a654e95a5 -->
<!-- comet-task-ref:94be0a32-7ae5-4795-9570-48c7f6bd5ddd -->
<!-- comet-task-ref:98a9c4ee-d465-4ca7-848a-1ed76a453cd2 -->

**Files:** `libs/core/src/types/dashboard/training-analytics.ts`; `apps/ops-fe/src/apis/dashboard-report/{DashboardReportTrainingAPI.ts, dashboardReportTrainingNormalize.ts}`; `features/dashboard/src/report/training/course/courseTestColumns.tsx`; test đơn vị cạnh file normalize.

**Interfaces:**
- Produces: type FE cho dòng bài, chi tiết bài, học viên của bài, dòng phần (cùng hai dòng cuối), học viên của phần; `normalizeTestRows`, `normalizeTestDetail`, `normalizeTestStudents`, `normalizeSections`, `normalizeSectionStudents`; bảng ánh xạ sort key By test → `sort_by` BE.
- Task 2 và 3 dùng đúng các type này.

- [ ] Đổi type theo DTO thật, bỏ ghi chú "tạm" (so từng trường với DTO BE).
- [ ] Viết năm hàm normalize và gọi chúng trong năm hàm của `DashboardReportTrainingAPI.ts`, như WP6.
- [ ] Viết kiểm đơn vị: bài không chấm điểm, bài không ngưỡng, phân bố toàn số 0, phần rỗng, `sections` có hai dòng cuối.
- [ ] Thêm ánh xạ sort key cho bảng By test và dùng trong `courseTestColumns.tsx`.
- [ ] Chạy kiểm đơn vị, eslint, typecheck giới hạn; commit.

## Task 2: Tab By test, màn chi tiết bài, drawer của bài

<!-- comet-task-ref:3d95b1fe-bb87-4611-8475-229b899e0ff5 -->
<!-- comet-task-ref:053b4778-870e-4b33-8146-cbd4e67ed296 -->
<!-- comet-task-ref:5432ea6d-52d2-4b36-b6dc-1514d40bbba0 -->
<!-- comet-task-ref:428a839b-3549-4546-a939-d4fa79cfd925 -->
<!-- comet-task-ref:c863f051-2dfa-41cf-8237-5d06ed78494f -->

**Files:** `features/dashboard/src/report/training/course/{CourseTestTable.tsx, courseTestColumns.tsx}`, `.../test/{TestDetailPage.tsx, TestStudentTable.tsx, testStudentColumns.tsx, ScoreDistribution.tsx}`, `.../drill/TestDrillDrawer.tsx` (đường dẫn thật tìm bằng CodeGraph).

**Interfaces:**
- Consumes: type và normalize của Task 1.

- [ ] `CourseTestTable`/`courseTestColumns`: ô "N/A" và "No data" theo cờ, cột Type từ `quiz_type`, đọc `{items, meta}`.
- [ ] `TestDetailPage`: bỏ so `course_id`, trạng thái không tìm thấy từ 404 và `test: null`, Back về `?tab=tests` giữ bộ lọc.
- [ ] `TestStudentTable`/`testStudentColumns`: `rowKey = user_id`, Group từ `groups[].name`, Class từ `class.name`, Score và Result qua `AssessmentCell`; bộ lọc All không gửi `group`.
- [ ] `ScoreDistribution` và drawer khoảng điểm: `null` → "N/A", tổng 0 → "No data", `score_bucket` 0–9 không kèm `group`.
- [ ] `TestDrillDrawer`: ba nhóm với bộ lọc All, Not attempted, Done, Pending grading.
- [ ] Kiểm đơn vị cho ánh xạ ô và bộ lọc; eslint, typecheck giới hạn; commit từng task con khi hợp lý.

## Task 3: Tab By section

<!-- comet-task-ref:919f07c6-2fda-497d-817c-43258981ece7 -->
<!-- comet-task-ref:dbdd1386-c8d3-414e-af4a-590021384e09 -->
<!-- comet-task-ref:f09b0adb-1d94-424c-80d3-efd14cd6e8e9 -->

**Files:** `features/dashboard/src/report/training/course/{CourseSectionTable.tsx, courseTabs.tsx, CourseDetailPage.tsx}`, `.../drill/SectionDrillDrawer.tsx`.

**Interfaces:**
- Consumes: `normalizeSections`, `normalizeSectionStudents`, `useCourseSections`.

- [ ] `CourseSectionTable` theo `row_type`: sáu cột, không sắp, hai dòng cuối chỉ có Stopped here, ghi chú dưới bảng.
- [ ] Ẩn tab `sections` khi `items` rỗng; query chạy ngay khi vào màn khoá; không hiện rồi biến mất.
- [ ] `SectionDrillDrawer`: `metric` bắt buộc, `section_id` chỉ cho metric của một phần, hai dòng cuối gửi `NOT_STARTED_COURSE`/`ALL_SECTIONS_DONE` không `section_id`; bộ lọc chọn một chỉ cho ba trạng thái.
- [ ] Kiểm đơn vị cho tham số drawer và điều kiện ẩn tab; eslint, typecheck giới hạn; commit.

## Task 4: Đối chiếu tỷ lệ đạt

<!-- comet-task-ref:a5cea3ff-0e9e-41ba-914e-c74e8c3979ec -->

**Files:** `features/dashboard/src/report/constants/trainingMetrics.ts`, `.../training/{courseColumns.tsx, trainingCourseColumns.tsx, TrainingMetricGrid.tsx}`, `apis/dashboard-report/dashboardReportTrainingNormalize.ts`.

- [ ] Đối chiếu `test_pass_rate` và cột Test pass rate với response WP6: giá trị khớp, `null` → "No data", sắp gửi `pass_rate`, bảng nhóm màn gộp không có cột này. Sửa nếu lệch; thêm tooltip PRD US11 nếu còn `TODO(copy)`.
- [ ] Kiểm đơn vị phần ánh xạ nếu sửa; eslint, typecheck giới hạn; commit (không commit nếu không có thay đổi, ghi kết quả đối chiếu vào báo cáo).

## Task 5: Kiểm tích hợp

<!-- comet-task-ref:7758d8a2-67e4-4df5-aea2-9a7318295ab3 -->
<!-- comet-task-ref:b95a9f72-ae25-4548-9cdc-1e07fc591818 -->
<!-- comet-task-ref:865ffb48-1fb3-4c4a-8015-a6583e44a765 -->

Do người điều phối làm (cần BE thật và trình duyệt), không giao subagent code: đi hết AC11.1–11.5, AC18.1–18.6, AC19.1–19.6; đối chiếu `EXPORT_REQUEST` (`TODO(be-contract)`) với DTO xuất; chạy `typecheck:ops-fe` đầy đủ, `lint:design-system`, `build:ops-fe`; ghi báo cáo verify.
