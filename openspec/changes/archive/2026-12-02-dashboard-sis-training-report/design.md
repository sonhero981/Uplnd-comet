---
comet_change: dashboard-sis-training-report
role: technical-design
canonical_spec: openspec
archived-with: 2026-12-02-dashboard-sis-training-report
status: final
---

Tech design: /Users/andrewngo/Documents/upbase-resource/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

Prototype: /Users/andrewngo/Documents/upbase-resource/Uplnd-comet/docs/prototype/report-dashboard/index-color.html (`pageTraining`, `pageCourse`, `pageClass`). PRD thắng prototype; Pass rate và hai tab By test, By section trong prototype thuộc change #4.

# Design

## Context

Xem proposal.md (Why) và delta spec `training-report`. Change này dựng trên change #1 `dashboard-sis-organization-report` và change #2 `dashboard-sis-report-filter-export`, cả hai đang ở phase design. Từ hai change đó, change này dùng:
- `ReportShell`, `ReportStateBoundary`, `MetricGrid`, `useReportFilters`;
- `ReportFilterBar`, `DrillDrawer`, `ExportButton`, `CrossLink`;
- `report/constants/routes.ts` (đã có `TRAINING_REPORT_ROUTES`);
- `DashboardReportAPI` và `reportKeys`.

Mọi quyết định của hai change đó vẫn áp dụng. Ở đây chỉ ghi phần riêng của Training Report.

FE tech design 0.4 dùng cho change này: D14 (màn khoá một route, tab trên query), D15 (drawer), D20 (màn đầu là màn gộp). Hợp đồng theo BE design trong `lms-be` (`openspec/changes/upbase-221101-report-dashboard/design.md` trên `origin/feature/report-dashboard`, bảng API mới):

| Endpoint | Dùng cho | Ghi chú của BE design |
|---|---|---|
| `GET /reports/training/overview` | Khối chỉ số gộp | Kèm tỷ lệ đạt, phần đó change #4 dùng |
| `GET /reports/training/groups` | Bảng theo nhóm của màn gộp | `counts_by_enrollment`, `may_exceed_total`, sắp, phân trang |
| `GET /reports/courses` | Danh sách khoá | 9 cột, có `search?`, sắp, phân trang |
| `GET /reports/training/drilldown` | Drawer | Bắt buộc `course_id`; nhận `class_id?`, `group_id?`, `metric` (`ALL`, `NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`, `OVERDUE`, `BEHIND`) |
| `GET /reports/courses/:id` | Khối chỉ số khoá | 10 chỉ số, tỷ lệ đạt, `can_view_organization_report` |
| `GET /reports/courses/:id/classes`, `/groups` | Tab By class, By group | Sắp, phân trang; `groups` có `may_exceed_total` |
| `GET /reports/classes/:id` | Chi tiết lớp | `tests[]` và trang học viên có `cells[]` (`provisional_score_percentage`), tỷ lệ đạt |
| `GET /reports/export-data` | Xuất | `TRAINING_OVERVIEW`, `TRAINING_COURSE_DETAIL` (`tab`), `TRAINING_DRILLDOWN`, `TRAINING_CLASS_DETAIL` |

Enum đã có trên nhánh Backend (`lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts`): `DashboardTrainingDrilldownMetric`, `DashboardCourseTab`, `DashboardTestStatus` (`NOT_ATTEMPTED`, `AWAITING_GRADING`, `GRADED`), `DashboardTestOutcome` (`PASSED`, `FAILED`, `NOT_APPLICABLE`). Logic chọn lần được tính và xét đạt (WP2) đã xong. Các API của WP6 đã có trên `origin/feature/report-dashboard` (controller `apps/ops/src/dashboard/training/dashboard-training.controller.ts`, DTO ở `libs/interface/src/lib/dto/dashboard/training/`). Response có `metrics` kèm `units`, `meta` (`counts_by_enrollment`, `may_exceed_total`), `course`, `can_view_organization_report`, danh sách lớp trong `tests[]` (`quiz_id`, `name`, `is_graded`, `required_percent_score`, `has_threshold`) và `students.items[].cells[]`. WP8 (export) chưa có.

## Goals / Non-Goals

**Goals:**
- Ba màn Training Report gọi API thật, dùng lại toàn bộ cơ chế chung của change #1 và #2.
- Màn khoá có bộ khung tab mà change #4 thêm được By test, By section bằng cấu hình, không phải dựng lại.

**Non-Goals:**
- Không có Pass rate (change #4).
- Không cho đi sâu từ màn gộp ngoài danh sách khoá.
- Không đổi dashboard SIS.

## Decisions

### D1. Route và lối vào

| Route | Màn |
|---|---|
| `/operation-dashboard/training-report` | Màn gộp mọi khoá |
| `/operation-dashboard/training-report/courses/:courseId` | Màn một khoá, tab trên `?tab=` |
| `/operation-dashboard/training-report/courses/:courseId/classes/:classId` | Chi tiết lớp, lồng trong khoá nên `courseId` lấy từ route |

Cả ba route bọc `withAuthComponents` và `PermissionRoute` với hai key Training. Thẻ Training Report của change #1 đã trỏ tới route đầu. Change này thêm mục con "Training Report" vào `filterMenuOverall` (`ops-fe:libs/hooks/src/permission/useMenuData.tsx`), cùng cách với mục Organization Report của change #1.

### D2. Màn gộp mọi khoá: ba query độc lập (FE D20)

- Khối chỉ số (`training/overview`), bảng theo nhóm (`training/groups`) và danh sách khoá (`courses`) là ba query riêng, cùng bộ lọc trên URL.
- Ô tìm theo tên khoá là tham số riêng `course_search` trên URL, chỉ đi vào query của danh sách khoá, nên gõ tìm không tải lại khối chỉ số và bảng theo nhóm (BR22.4).
- Bộ lọc theo từng màn, theo prototype (và PRD, BR8.1):

  | Màn | Bộ lọc |
  |---|---|
  | Màn gộp | Course, Course category, Class, Group, People, Date range (6 bộ lọc như code, `FILTER_SETS.full`) |
  | Màn một khoá | Group, People, Class, Date range (Course cố định theo khoá) |
  | Màn lớp | Group, People, Date range (Course và Class cố định) |

  `ReportFilterBar` của change #2 nhận danh sách bộ lọc cần hiện từ props; nếu nó đang cố định năm bộ lọc thì task 3.1 thêm prop đó mà không đổi hành vi của Organization Report.
- Không có số nào của khối chỉ số gộp và bảng theo nhóm bấm được, vì `training/drilldown` bắt buộc `course_id`.
- Trong danh sách khoá, Overdue và Behind schedule bấm được: drawer gọi `drilldown` với `course_id` của dòng, `metric` là `OVERDUE` hoặc `BEHIND`.

### D3. Màn một khoá: một route, khung cố định, tab trên query (FE D14)

- `CoursePage` gồm `ReportShell`, thẻ tiêu đề (tên khoá, danh mục, số lớp, và `CrossLink` "Groups and people assigned to this course →" chỉ khi `can_view_organization_report`), thanh bộ lọc, khối chỉ số của khoá (query riêng, bốn trạng thái và Behind schedule nằm trong một ô trạng thái gộp, mỗi số bấm được), rồi `BaseTabs` nhận `activeKey` từ `?tab=` (mặc định `classes`).
- Danh sách tab là một mảng cấu hình `courseTabs` gồm `key`, nhãn, component và `exportTab` (`DashboardCourseTab`). Change #4 thêm `tests`, `sections` vào mảng này.
- Mỗi tab có query riêng, chỉ chạy khi tab đang mở (`enabled`). Đổi tab không đụng query của khối chỉ số nên khối không tải lại.
- Bấm tên lớp điều hướng bằng `navigate` sang route lớp, giữ lịch sử trình duyệt. Back quay lại URL cũ có `?tab=`, nên về đúng tab đã rời.
- Breadcrumb: Training Report › tên khoá.

### D4. Chi tiết lớp: cột bài động và ô bài kiểm tra

- `ClassPage` gọi `classes/:id`. Có thẻ tiêu đề (tên lớp, khoá có liên kết, danh mục), thanh bộ lọc, khối chỉ số lớp (Learners, Learner completion rate, Average progress và ô trạng thái gộp có drawer) rồi bảng học viên. Response có `tests[]` (thứ tự theo cây nội dung khoá, BE WP2) và trang học viên có `cells[]`. Cột bảng dựng động: bốn cột cố định (Full name, Status, Progress hiện `%`, Behind schedule hiện Yes/No), rồi mỗi phần tử của `tests[]` một cột.
- `AssessmentCell` vẽ ô theo `DashboardTestStatus` và `DashboardTestOutcome`:

  | Dữ liệu | Ô hiện |
  |---|---|
  | `NOT_ATTEMPTED` | "Not attempted" |
  | `AWAITING_GRADING` | "Pending grading" |
  | `GRADED` + `PASSED`, `FAILED` | Điểm kèm "Passed" hoặc "Failed" (lớp trạng thái của `BaseBadge`: `approved` cho Passed, `reject` cho Failed) |
  | `GRADED` + `NOT_APPLICABLE` | Điểm kèm "N/A" (bài không có ngưỡng đạt, `has_threshold = false`) |
  | Bài không chấm điểm (`is_graded = false`) | "Not graded" |

  Điểm 0 là `GRADED` nên hiện "0", không bao giờ suy ra từ một giá trị rỗng.
- BE design có trường `provisional_score_percentage` trong ô. Ý nghĩa của trường này với bài chấm tay đang chấm dở thì chưa rõ, nên change này không hiện nó; xem Open Questions.
- Lớp có nhiều bài thì bảng cuộn ngang (`scroll.x` của `Table`), cột Full name cố định bên trái.
- Hồ sơ học tập dùng `ProfileLink` của change #1.
- Breadcrumb: Training Report › tên khoá › tên lớp.

### D5. Cấu hình drawer của Training Report

Change này khai báo một cấu hình `trainingDrill` cho `DrillDrawer` của change #2:
- `filterOptions`: All, Not started, In progress, Completed, Overdue, ứng với `metric` `ALL` và bốn trạng thái;
- `BEHIND` không có `filterOptions`;
- `query` gọi `training/drilldown` với `course_id` và, tuỳ chỗ bấm, `class_id` (dòng của bảng theo lớp) hoặc `group_id` (dòng của bảng theo nhóm);
- `exportRequest` là `TRAINING_DRILLDOWN` với cùng tham số và `metric` đang chọn;
- tiêu đề ghi đối tượng (tên khoá, hoặc tên khoá và tên lớp hay nhóm) kèm nhãn số và con số, ví dụ "Overdue learners in Sales 101: 3".

### D6. Xuất

| Màn | `screen` |
|---|---|
| Màn gộp | `TRAINING_OVERVIEW` |
| Màn khoá | `TRAINING_COURSE_DETAIL` kèm `id` và `tab` theo tab đang mở |
| Màn lớp | `TRAINING_CLASS_DETAIL` |
| Drawer | `TRAINING_DRILLDOWN` |

Ô tìm theo tên khoá không đi vào dữ liệu xuất của màn gộp. PRD BR9.1 nói file theo "bộ lọc"; ô tìm không phải bộ lọc theo BR22.4. Xem Open Questions.

### D7. Chuyển đổi dữ liệu BE sang kiểu FE (thay kiểu tạm)

Giao diện Training đã dựng trên kiểu theo màn hình (`libs/core/src/types/dashboard/training.ts`) và mock. API thật trả tên trường khác (`student_count`, `*_count`, `course_category_name`, `students`, `state`), nên thêm `dashboardReportTrainingNormalize.ts` cạnh `dashboardReportNormalize.ts` của Organization, gọi từ `DashboardReportTrainingAPI`; kiểu FE và các màn giữ nguyên. Cùng chỗ đó:
- đổi khoá `sort_by` FE sang khoá whitelist của BE (kiểu `memberSort` của Org);
- dùng `reportParams` để không gửi `date_from` hay `date_to` đứng lẻ (BE trả 422);
- thêm hai enum `DashboardTestStatus`, `DashboardTestOutcome` và map `cells[]` theo chúng.

### D8. Chỗ BE không đủ dữ liệu

- `training/drilldown` bắt buộc `course_id`: chỉ drill ở danh sách khoá và màn khoá, màn lớp (đã có `course_id`); bỏ drill ở khối chỉ số gộp và bảng theo nhóm của màn gộp (task 3.1).
- `classes/:id` chỉ trả `pass_rate`, `passed_count`, `graded_count`, không trả số trạng thái, tiến độ, hoàn thành: khối chỉ số lớp theo prototype chưa điền được. Giữ khối hiện có, không tự tính ở FE; hỏi Backend bổ sung `metrics` cho lớp (task 5.3).
- Màn lớp lấy `courseId` từ route vì response chỉ có `class.course_id`.

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới hoặc sửa, và lý do |
|---|---|---|
| 2 Lối vào | `PermissionRoute`, `useMenuData`, `reportOptions` (change #1) | Không |
| 3 Màn gộp | `ReportShell`, `MetricGrid`, `ReportFilterBar`, `Table`, `Search`, `ExportButton`, `DrillDrawer` | `TrainingOverviewPage`, `TrainingGroupsTable`, `CourseListTable`: cấu hình cột và query riêng, dựng trên `Table` |
| 4 Màn khoá | `BaseTabs`, `CrossLink`, `BaseBreadCrumbs`, `MetricGrid`, `Table` | `CoursePage`, `courseTabs`, `CourseClassesTable`, `CourseGroupsTable` |
| 5 Màn lớp | `Table`, `ProfileLink` (change #1), `InfoTooltip`, lớp trạng thái của `BaseBadge` | `ClassPage`, `AssessmentCell`: repo không có ô điểm phân biệt bốn tình huống |

Không màu cứng; màu Passed và Failed lấy từ lớp của `BaseBadge` (FE D17).

## Risks / Trade-offs

- [Kiểu FE lệch DTO của WP6, màn dựng trên mock] → Một mapper duy nhất (D7), kiểm bằng fixture từ DTO và trên trình duyệt với `VITE_REPORT_MOCK=false`.
- [BE không trả số trạng thái cho lớp] → D8, hỏi Backend; không tự tính ở FE.
- [WP8 (export) chưa có] → Nút xuất (nhóm 6.1) chỉ nghiệm thu được khi WP8 lên.
- [Prototype có Pass rate và hai tab By test, By section] → Không làm ở change này (change #4), `courseTabs` để mở cho change đó thêm.
- [PRD chưa nói số nào của màn gộp bấm được; API đi sâu cần một khoá] → Chỉ danh sách khoá đi sâu được (D2). Nếu PO muốn đi sâu từ khối gộp thì cần Backend nhận `drilldown` không có `course_id`. Đây là điều đã ghi ở lệch của change cũ.
- [Ô tìm theo tên khoá có đi vào file xuất không] → Hiện không (D6). Đổi được dễ nếu PO muốn.
- [`provisional_score_percentage` chưa rõ nghĩa] → Không hiện. Hỏi Backend (Open Questions).
- [Lớp nhiều bài làm bảng rất rộng] → Cuộn ngang, cột họ tên cố định.
- [LMS-F004 chưa có route] → `ProfileLink` hiện tên không bấm được như change #1. AC liên quan để nghiệm thu sau.
- [Codekb `ops-fe` STALE] → Đã đọc lại các dẫn chiếu trên `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành sau change #1 và #2, khi WP6 và WP8 đã lên cùng môi trường. Rollback là revert nhánh `ops-fe` của change.

## Open Questions

- Backend: `provisional_score_percentage` trong ô bài là gì, và màn có cần hiện không?
- PO: ô tìm theo tên khoá có áp vào file xuất của màn gộp không (mặc định: không)?
- Design PIC: bố cục khối chỉ số khoá, vị trí liên kết chéo và tab.
