Tech design: /Users/hello/Documents/upbase-sources/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và delta spec `training-report`. Change này dựng trên change #1 `dashboard-sis-organization-report` và change #2 `dashboard-sis-report-filter-export`, cả hai đang ở phase design. Từ hai change đó, change này dùng:
- `ReportShell`, `ReportStateBoundary`, `MetricGrid`, `useReportFilters`;
- `ReportFilterBar`, `DrillDrawer`, `ExportButton`, `CrossLink`;
- `report/constants/routes.ts` (đã có route Training dự kiến `/operation-dashboard/training`);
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

Enum đã có trên nhánh Backend (`lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts`): `DashboardTrainingDrilldownMetric`, `DashboardCourseTab`, `DashboardTestStatus` (`NOT_ATTEMPTED`, `AWAITING_GRADING`, `GRADED`), `DashboardTestOutcome` (`PASSED`, `FAILED`, `NOT_APPLICABLE`). Logic chọn lần được tính và xét đạt (WP2) đã xong. Các API của WP6 thì chưa có, và DTO `training/index.ts` còn `export {}`.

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
| `/operation-dashboard/training` | Màn gộp mọi khoá |
| `/operation-dashboard/training/courses/:courseId` | Màn một khoá, tab trên `?tab=` |
| `/operation-dashboard/training/classes/:classId` | Chi tiết lớp (`course_id` đi kèm trên query để dựng breadcrumb) |

Cả ba route bọc `withAuthComponents` và `PermissionRoute` với hai key Training. Thẻ Training Report của change #1 đã trỏ tới route đầu. Change này thêm mục con "Training Report" vào `filterMenuOverall` (`ops-fe:libs/hooks/src/permission/useMenuData.tsx`), cùng cách với mục Organization Report của change #1.

### D2. Màn gộp mọi khoá: ba query độc lập (FE D20)

- Khối chỉ số (`training/overview`), bảng theo nhóm (`training/groups`) và danh sách khoá (`courses`) là ba query riêng, cùng bộ lọc trên URL.
- Ô tìm theo tên khoá là tham số riêng `course_search` trên URL, chỉ đi vào query của danh sách khoá, nên gõ tìm không tải lại khối chỉ số và bảng theo nhóm (BR22.4).
- Thanh bộ lọc hiện đủ năm bộ lọc như mọi màn (BR8.1). PRD liệt kê Course, Course category, Date range ở màn này nhưng không cấm ba bộ lọc kia; FE tech design để ngỏ (mục 9, câu 25).
- Không có số nào của khối chỉ số gộp và bảng theo nhóm bấm được, vì `training/drilldown` bắt buộc `course_id`.
- Trong danh sách khoá, Overdue và Behind schedule bấm được: drawer gọi `drilldown` với `course_id` của dòng, `metric` là `OVERDUE` hoặc `BEHIND`.

### D3. Màn một khoá: một route, khung cố định, tab trên query (FE D14)

- `CoursePage` gồm `ReportShell`, khối chỉ số của khoá (query riêng), `CrossLink` sang Organization Report, rồi `BaseTabs` nhận `activeKey` từ `?tab=` (mặc định `classes`).
- Danh sách tab là một mảng cấu hình `courseTabs` gồm `key`, nhãn, component và `exportTab` (`DashboardCourseTab`). Change #4 thêm `tests`, `sections` vào mảng này.
- Mỗi tab có query riêng, chỉ chạy khi tab đang mở (`enabled`). Đổi tab không đụng query của khối chỉ số nên khối không tải lại.
- Bấm tên lớp điều hướng bằng `navigate` sang route lớp, giữ lịch sử trình duyệt. Back quay lại URL cũ có `?tab=`, nên về đúng tab đã rời.
- Breadcrumb: Training Report › tên khoá.

### D4. Chi tiết lớp: cột bài động và ô bài kiểm tra

- `ClassPage` gọi `classes/:id`. Response có `tests[]` (thứ tự theo cây nội dung khoá, BE WP2) và trang học viên có `cells[]`. Cột bảng dựng động: bốn cột cố định, rồi mỗi phần tử của `tests[]` một cột.
- `AssessmentCell` vẽ ô theo `DashboardTestStatus` và `DashboardTestOutcome`:

  | Dữ liệu | Ô hiện |
  |---|---|
  | `NOT_ATTEMPTED` | "Not attempted" |
  | `AWAITING_GRADING` | "Pending grading" |
  | `GRADED` + `PASSED`, `FAILED` | Điểm kèm "Passed" hoặc "Failed" (lớp trạng thái của `BaseBadge`: `approved` cho Passed, `reject` cho Failed) |
  | `GRADED` + `NOT_APPLICABLE` | Điểm kèm "N/A" |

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

### D7. Kiểu dữ liệu tạm

Kiểu Training đặt ở `libs/core/src/types/dashboard-report/training.ts`, suy từ bảng API của BE design và các enum đã có, ghi rõ là tạm như cách change #1 làm với Organization. Task 1.2 đối chiếu khi WP6 có DTO.

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới, và lý do |
|---|---|---|
| 2 Lối vào | `PermissionRoute`, `useMenuData`, `reportOptions` (change #1) | Không |
| 3 Màn gộp | `ReportShell`, `MetricGrid`, `ReportFilterBar`, `Table`, `Search`, `ExportButton`, `DrillDrawer` | `TrainingOverviewPage`, `TrainingGroupsTable`, `CourseListTable`: cấu hình cột và query riêng, dựng trên `Table` |
| 4 Màn khoá | `BaseTabs`, `CrossLink`, `BaseBreadCrumbs`, `MetricGrid`, `Table` | `CoursePage`, `courseTabs`, `CourseClassesTable`, `CourseGroupsTable` |
| 5 Màn lớp | `Table`, `ProfileLink` (change #1), `InfoTooltip`, lớp trạng thái của `BaseBadge` | `ClassPage`, `AssessmentCell`: repo không có ô điểm phân biệt bốn tình huống |

Không màu cứng; màu Passed và Failed lấy từ lớp của `BaseBadge` (FE D17).

## Risks / Trade-offs

- [WP6 của Backend chưa có, DTO Training trống] → Kiểu tạm gom ở một file (D7). Task 1.2 đối chiếu khi có DTO. Các nhóm 3 đến 5 chờ WP6.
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
