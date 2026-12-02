---
change: dashboard-sis-training-report
design-doc: openspec/changes/dashboard-sis-training-report/design.md
base-ref: bc3a5d9a2f79ad5ba3561378ae067b6b62d274e6
archived-with: 2026-12-02-dashboard-sis-training-report
---

# Training Report: nối giao diện với API thật Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Task completion is tracked in `tasks.md`, not here.

<!-- comet-task-authority: openspec/changes/dashboard-sis-training-report/tasks.md -->

**Goal:** Màn Training Report của `ops-fe` (đã dựng trên mock) chạy đúng với API WP6 thật của `lms-be`, đúng spec và prototype.

**Architecture:** Giữ nguyên kiểu FE và các màn; thêm một mapper BE → FE ở tầng API (`DashboardReportTrainingAPI`), cùng kiểu với `dashboardReportNormalize.ts` của Organization. Các sửa giao diện còn lại là sửa điểm, không dựng lại.

**Tech Stack:** `ops-fe` (Vite, React Router, antd qua wrapper `@ops/ui`, react-query), pnpm monorepo. Repo làm việc: `/Users/andrewngo/Documents/upbase-resource/ops-fe`, nhánh `feature/report-dashboard` (push thường, không force; pull trước mỗi nhóm).

**Spec:** `openspec/changes/dashboard-sis-training-report/design.md` (D1 đến D8), delta spec `specs/uplnd/dashboard-sis/training-report/spec.md`, tasks `tasks.md`.

## Global Constraints

- Đọc trước, theo thứ tự: `ops-fe/.claude/CLAUDE.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`, rồi `docs/codekb/ops-fe/{architecture,code-structure}.md` (đường dẫn tuyệt đối `/Users/andrewngo/Documents/upbase-resource/Uplnd-comet/docs/codekb/ops-fe/`; codekb đang STALE, chỉ là gợi ý).
- Tìm code bằng CodeGraph: `codegraph explore "<symbol>" -p /Users/andrewngo/Documents/upbase-resource/ops-fe`.
- Tìm component có sẵn trước khi viết UI; dùng wrapper `@ops/ui` trước `antd` thô; chỉ tạo component mới khi không có cái nào hợp, và ghi lý do vào ghi chú task; không màu cứng (hook design-system chặn).
- Prototype `/Users/andrewngo/Documents/upbase-resource/Uplnd-comet/docs/prototype/report-dashboard/index-color.html` (`pageTraining`, `pageCourse`, `pageClass`); PRD thắng prototype, màu dùng token ops-fe.
- BE là nguồn sự thật cho tên trường: `git -C /Users/andrewngo/Documents/upbase-resource/lms-be show origin/feature/report-dashboard:libs/interface/src/lib/dto/dashboard/training/dashboard-training-response.dto.ts` và `dashboard-training-query.dto.ts`; enum ở `libs/constants/src/lib/dashboard/dashboard.constants.ts`. Không sửa `lms-be`.
- Không đụng code của change #4, #5 (Pass rate, tab By test, By section, màn Test, Questions); chỉ sửa tên trường chung nếu bắt buộc.
- Văn bản hiển thị bằng tiếng Anh theo PRD (BR0.28); nhãn đặt trong `report/constants/labels*.ts`, không hard-code.
- Kiểm trước khi báo xong: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system. Lệnh đầy đủ `typecheck:ops-fe`, `build:ops-fe` chỉ ở task 2.4 và 6.3.

## Review Focus

- Response BE `metrics: null` (người xem không có nhánh) hoặc danh sách rỗng: màn hiện trạng thái rỗng, không crash (task 1.2).
- Chọn sắp xếp theo mọi cột của bốn bảng: không request nào trả 422 (task 1.3).
- Chỉ có `date_from` hoặc chỉ có `date_to`: không gửi lẻ (task 1.3).
- Học viên có điểm 0, bài chưa làm, bài chờ chấm, bài không chấm điểm, bài không có ngưỡng đạt: mỗi tình huống một ô đúng, điểm 0 vẫn hiện "0" (task 5.2).
- Tài khoản chỉ có quyền Training, không có Organization: không liên kết sang Organization Report, tên nhóm không bấm được (task 4.2, màn gộp).

---

### Task 1 (tasks 1.1 đến 1.4): Mapper BE → FE
<!-- comet-task-ref:e64520c5-550c-40e6-b52e-e975c84765b1 -->
<!-- comet-task-ref:d982da03-d58b-4f54-9e97-988cb92e9441 -->
<!-- comet-task-ref:fa57d1a2-45c5-445e-8528-85b3bb415a14 -->
<!-- comet-task-ref:2f9e83e4-d97f-45d1-ba7f-78baa47e035b -->

**Files:**
- Modify: `libs/core/src/types/dashboard/training.ts` (thêm `DashboardTestStatus`, `DashboardTestOutcome`; bỏ ghi chú "tạm")
- Create: `apps/ops-fe/src/apis/dashboard-report/dashboardReportTrainingNormalize.ts`
- Modify: `apps/ops-fe/src/apis/dashboard-report/DashboardReportTrainingAPI.ts`, `dashboardReportRequest.ts` nếu cần
- Test: cạnh mapper nếu ops-fe có runner; không thì kiểm bằng mock trên trình duyệt và ghi rõ

**Interfaces:**
- Produces: `normalizeTraining<Endpoint>(body: <BE type>): <FE type>` cho tám endpoint (overview, groups, courses, course detail, classes, groups của khoá, class detail, drilldown); `trainingSortBy(feKey: string): string` đổi khoá sắp xếp.
- Consumes: kiểu FE hiện có trong `training.ts`; mẫu `memberSort`, `reportParams` của Organization.

- Đọc `dashboardReportNormalize.ts` (mẫu Org) và `DashboardReportTrainingAPI.ts`; lập bảng tên trường BE → FE từ DTO, lấy bảng trong `design.md` D7 và báo cáo audit làm điểm xuất phát: `*_count`, `student_count` → `learners`, `assigned_count` → `enrollments`, `course_category_name` → `category`, `students` → `page`, `is_behind`, `state`, `groups[{id,name}]`, `class.course_id`, `cells[]` theo hai enum mới.
- Thêm hai enum đúng giá trị `lms-be`; map `cells[]` sang trạng thái ô FE hiện có.
- Viết mapper cho tám endpoint, `metrics` null cho ra giá trị FE rỗng được màn xử lý; gọi mapper trong từng method của `DashboardReportTrainingAPI`.
- Đổi khoá `sort_by` FE sang whitelist BE; dùng `reportParams` thay `compact` để không gửi `date_from`/`date_to` lẻ.
- Bỏ `TODO(be-contract)` và ghi chú "tạm"; `grep -rn "TODO(be-contract)" features/dashboard apps/ops-fe/src/apis/dashboard-report libs/core/src/types/dashboard` rỗng.
- Kiểm: typecheck giới hạn `libs/core` và thư mục API; `lint:changed`. Kiểm với `VITE_REPORT_MOCK=false` ở task 3.3.

### Task 2 (tasks 2.1 đến 2.4): Lối vào, môi trường, mốc
<!-- comet-task-ref:3a6468b5-de7e-4946-b796-4f600e9764d5 -->
<!-- comet-task-ref:45081f8e-800e-4d26-a5a9-746a9f6ffec2 -->
<!-- comet-task-ref:86ad9230-c184-402b-a563-db791381e16e -->
<!-- comet-task-ref:c7a95167-ceb1-4454-9063-6f07f41238ab -->

Phần lớn là kiểm. Cần `pnpm install` ở `ops-fe` trước (chưa có `node_modules`).

- 2.3 trước tiên: `git pull`, `pnpm install`, `lint:changed`, typecheck giới hạn cho `features/dashboard`; ghi lỗi có sẵn làm baseline vào ghi chú task.
- 2.1, 2.2: kiểm trên trình duyệt như `tasks.md` nêu (ba tài khoản; thẻ Training Report mở màn gộp); sửa nếu sai (`features/dashboard/src/routes.tsx`, `libs/hooks/src/permission/useMenuData.tsx`, `components/chart-type-picker/reportOptions.ts`).
- 2.4 làm sau nhóm 3 đến 5: `typecheck:ops-fe` và `build:ops-fe` không có lỗi mới so với baseline.

### Task 3 (tasks 3.1 đến 3.3): Màn gộp
<!-- comet-task-ref:6f9f0b5c-fad5-4b82-9c49-c7f597827a1c -->
<!-- comet-task-ref:7b3bce3c-b79b-4588-af94-9b7f331ef669 -->
<!-- comet-task-ref:a1a769e0-71db-43fb-850c-40146dc56156 -->

**Files:** `features/dashboard/src/report/training/{TrainingOverviewPage,TrainingMetricGrid,TrainingGroupTable,TrainingCourseTable,trainingCourseColumns}.tsx`, `hooks/useTrainingQueries.ts`, `hooks/reportParams.ts`.

- 3.1 Bỏ `onDrill` của khối chỉ số gộp và bảng theo nhóm; chỉ Overdue, Behind schedule của danh sách khoá mở drawer và gửi `course_id` của dòng. Kiểm DevTools: không request `training/drilldown` nào thiếu `course_id`.
- 3.2 `course_search` thành tham số URL (cùng cách các bộ lọc khác trong `useReportFilters`), chỉ vào query danh sách khoá, gửi BE là `search`; không vào dữ liệu xuất. Kiểm: gõ tìm không gửi lại request của khối chỉ số và bảng theo nhóm; lọc Course category tải lại cả ba (AC22.4).
- 3.3 Chạy với `VITE_REPORT_MOCK=false` trên BE thật: số, đơn vị tooltip theo `units`, ghi chú dưới hai bảng; ghi ô BE chưa trả.

### Task 4 (tasks 4.1 đến 4.3): Màn một khoá
<!-- comet-task-ref:15e331cd-bfcb-4935-9214-7657dde41245 -->
<!-- comet-task-ref:70a92ea1-6d0f-4822-8c1f-02e368a556f1 -->
<!-- comet-task-ref:891d9823-eab9-44dc-998d-5dd62813dd56 -->

**Files:** `features/dashboard/src/report/training/course/{CourseDetailPage,courseTabs,CourseClassTable,CourseGroupTable}.tsx`, `training/class/ClassDetailPage.tsx` (breadcrumb), `utils/crossLinks.ts`, `report/shared/` (`CrossLink` của change #2 nằm ở đâu thì dùng đúng chỗ đó).

- 4.1 Đường dẫn quay lại của `ClassDetailPage` mang `tab` đã rời (hiện luôn `classes`); kiểm mở lớp từ By group rồi Back và breadcrumb đều về By group.
- 4.2 Đổi `Link` thành `CrossLink` cho "Groups and people assigned to this course →", vẫn chỉ khi `can_view_organization_report`; thẻ tiêu đề có số lớp từ `class_count`. Kiểm liên kết mở Organization Report với Course là khoá đó (AC8.3).
- 4.3 Kiểm khối chỉ số và hai bảng với response thật; drawer mở sẵn đúng loại, tiêu đề đủ đối tượng và con số, số dòng bằng con số, All gọi lại với `metric=ALL`.

### Task 5 (tasks 5.1 đến 5.3): Màn chi tiết lớp
<!-- comet-task-ref:53416f84-bf81-4f24-aa90-a7660fbb774e -->
<!-- comet-task-ref:037c2f20-152b-41a8-bac3-0d2792aeb156 -->

**Files:** `features/dashboard/src/report/training/class/{ClassDetailPage,classColumns,AssessmentCell}.tsx`, `trainingCells.tsx`, `constants/labels.training.ts`.

- 5.1 `courseId` lấy từ `useParams`, không từ `detail.course.id`; màn không báo "not found" khi response chỉ có `class.course_id`.
- 5.2 `AssessmentCell`: thêm "Not graded" cho bài `is_graded = false`; tooltip ngưỡng đạt cho từng cột bài từ `required_percent_score` (và `has_threshold`); `Table` cuộn ngang với cột Full name cố định. Kiểm bốn tình huống ô, điểm 0 hiện "0" (AC7.1, 7.2, 7.4, 7.5).
- 5.3 Không vẽ ô trống hay số tự tính cho Learners, completion, progress, trạng thái gộp. Ghi vào ghi chú task: hỏi Backend có bổ sung `metrics` cho `classes/:id` không; nếu có trước khi verify thì thêm ô trạng thái gộp và drawer của lớp (`course_id`, `class_id`). Task hoàn thành khi quyết định được ghi và khối hiện có chạy đúng với response thật.

### Task 6 (tasks 6.1 đến 6.3): Xuất và tích hợp
<!-- comet-task-ref:00a7cd7e-592f-403d-be80-3a47887f1b3c -->
<!-- comet-task-ref:47706e35-804a-4006-b75e-87bfc727aa48 -->

**Files:** `features/dashboard/src/report/export/exportRequests.ts`, các trang gắn `ExportButton`.

- 6.1 Xuất màn gộp không gửi `course_search`; màn khoá kèm `tab`; màn lớp; drawer đúng lựa chọn. Chờ WP8 mới nghiệm thu nội dung file; ghi rõ.
- 6.2 Đi hết AC22.1 đến AC22.5, AC6.2 đến AC6.6, AC7.1 đến AC7.6 trên môi trường có WP6, tài khoản Entire company và My branches; chụp màn hình.
- 6.3 `typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; ghi vào báo cáo verify các AC chờ change khác (Pass rate, hai tab: change #4; hồ sơ học tập: LMS-F004; file xuất: WP8; khối chỉ số lớp: Backend).

### Task 7 (tasks 7.1 đến 7.2): Sửa theo review tích hợp cuối
<!-- comet-task-ref:285b6933-bcc8-451b-825c-162988410d9a -->
<!-- comet-task-ref:4e596548-21cb-4a3d-9906-378c7ec13c89 -->

**Files:** `features/dashboard/src/report/training/class/{classColumns,ClassDetailPage}.tsx`, `course/CourseDetailPage.tsx`, `constants/labels.training.ts`.

- 7.1: tooltip cột bài = dòng ngưỡng đạt của bài, rồi câu `TRAINING_LABELS.notes.testPass` của spec (AC7.3).
- 7.2: khôi phục kiểm lớp không thuộc khoá của route; `metrics` null thì tiêu đề trang khoá dùng nhãn mặc định, thẻ tiêu đề không hiện "0 classes".
- Kiểm: ESLint trên file đã sửa; trỏ chuột vào biểu tượng thông tin của cột bài; mở lớp dưới `:courseId` sai thì "not found".

## Self-review

- Coverage: spec Requirements (lối vào, khối chỉ số gộp, bảng nhóm, danh sách khoá, tìm, khối khoá, tab, bảng lớp, bảng nhóm khoá, đi sâu, bộ lọc drawer, danh sách học viên, ô bài, ghi chú ngưỡng, liên kết Org) đều có task kiểm hoặc sửa ở nhóm 1 đến 6.
- Thứ tự: nhóm 1 trước 3 đến 5 (mọi màn cần mapper); 2.3 trước mọi lệnh lint; 2.4 và 6.3 cuối.
- Phụ thuộc ngoài: WP8 (6.1), câu trả lời của Backend (5.3).
