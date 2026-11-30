---
change: dashboard-sis-report-ui
design-doc: openspec/changes/dashboard-sis-report-ui/design.md
base-ref: 630fb0783b8616dc1daf509a4202bb308059267c
code-repo: ops-fe
code-base-ref: c3ca17fe7
---

# Dashboard SIS: Training Report, xuất Excel, lịch gửi, quyền vai, nhật ký, Points (UI + dữ liệu giả): kế hoạch thực hiện

> **Dành cho agent thực thi:** BẮT BUỘC dùng superpowers:subagent-driven-development, giao theo **phân đoạn** ở mục "Phân đoạn thực thi" (mỗi phân đoạn một lần giao implementer và một lần review). Không có checkbox ở đây: tiến độ chỉ tick trong `tasks.md` của change. Nhóm 1 đến 7 đã xong ở `c3ca17fe7`; kế hoạch này chỉ phủ nhóm 8 đến 28.

<!-- comet-task-authority: openspec/changes/dashboard-sis-report-ui/tasks.md -->

**Mục tiêu:** dựng phần còn lại của PRD LMS-F003 trong `ops-fe`, chạy trên dữ liệu giả cùng hình dạng hợp đồng Backend: Training Report (màn gộp, khoá, lớp, bài, phần, câu hỏi, mọi drawer), liên kết chéo hai chiều với Organization Report, xuất Excel ở mọi màn và drawer, lịch gửi, khối quyền báo cáo trên form vai, màn nhật ký thao tác, khối Points và Activity; dọn M5 đến M11 của phần Org.

**Kiến trúc:**
- Giữ khung đã có (design mục 0): một `IDashboardReportAPI`, hai implementation (`DashboardReportAPI` thật, `DashboardReportMockAPI` giả) chọn bằng `VITE_REPORT_MOCK`, inject qua `FeatureContext`. Mock lớn lên bằng cách **uỷ quyền** sang các file theo phần (`DashboardReport{Training,TrainingAnalytics,Question,Export,Schedule,Activity}Mock.ts`); hàm tổng hợp ở `features/dashboard/src/report/mock/{training,training/questions,export,schedule,activity,audit}/`.
- Phần dùng chung được **tổng quát hoá có giá trị mặc định giữ hành vi Org** (design mục 7): `MetricDef` generic, `MetricGrid` generic, `useReportFilters` nhận danh sách ô lọc và giá trị drill hợp lệ, `ReportFilterBar.fields`, `DrillDrawer.filter`, `ReportShell.exportRequest/scheduleType`.
- U13, U14 cắm vào điểm mở rộng của U4 bằng cách thêm phần tử mảng (`COURSE_TABS`, cấu hình `TrainingDrillHost`), không sửa lại trang.
- Mọi trạng thái đi sâu nằm trên URL theo một họ tham số `drill_*` (design mục 4).

**Tech stack:** React 18, React Router 6, react-query v3, antd và `@ops/ui`, react-hook-form + zod, `recharts ^3.1.0`, `exceljs ^4.4.0` (nạp động), dayjs, Vite, TypeScript, pnpm monorepo.

**Spec:**
- `openspec/changes/dashboard-sis-report-ui/design.md` (quyết định; có hiệu lực cao nhất khi chọn cách làm);
- `openspec/changes/dashboard-sis-report-ui/specs/uplnd/dashboard-sis/*/spec.md` (10 capability: `report-shell`, `organization-report`, `organization-activity`, `training-report`, `training-test-report`, `training-question-report`, `report-export`, `report-schedule`, `report-access`, `report-audit-log`);
- `tasks.md` (danh sách việc và cách kiểm từng việc; có hiệu lực cao nhất về phạm vi task).

Người thực thi đọc design, `tasks.md` và spec của capability mà task chạm trước khi code.

## Global Constraints

- **Repo và nhánh:** chỉ `/Users/hello/Documents/upbase-sources/ops-fe`, nhánh `feat/ui-report-dashboard` (nền `c3ca17fe7`). Không sửa `lms-be`, `lms-fe`, `lms-package`. Không merge vào `staging`.
- **Đọc trước khi code** (mọi prompt implementer, reviewer, fix phải ghi rõ), theo thứ tự:
  1. `ops-fe/.claude/CLAUDE.md`, `.claude/rules/01-code-placement.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`;
  2. `Uplnd-comet/docs/codekb/ops-fe/architecture.md`, `code-structure.md`, `areas/dashboard.md` (codekb mô tả `origin/staging`, **không có** `report/`: đọc thẳng mã trên nhánh);
  3. với task chạm `features/role`: thêm `areas/` khớp nếu có và đọc `AddRole.tsx` hiện tại.
- **Tra code:** CodeGraph `codegraph explore "<symbols>" -p /Users/hello/Documents/upbase-sources/ops-fe` hoặc `codegraph_search` trước `grep`.
- **Component:** dùng lại trước khi viết mới; import `@ops/ui` từ barrel; wrapper trước antd thô (ESLint chặn `Button, Input, Select, Checkbox, Radio, DatePicker, TimePicker, Modal, Drawer, Table, Tabs, Pagination, Badge, Tag, Breadcrumb, Tooltip` của antd). Ngoại lệ đã chốt ở design mục 16: antd `Progress`, `Skeleton`, `Empty`, `Switch` trên dòng lịch gửi, `Collapse` như form vai có sẵn. Component mới chỉ những cái design mục 16 liệt kê; cái khác phải ghi lý do vào ghi chú task.
- **Màu:** không hex, `rgb()`, `hsl()` trong `.ts`/`.tsx`/`.scss`; dùng `var(--bs-*)`, `var(--up-color-*)`, lớp `badge-*`/`base-bage` của `StatusBadge`. `recharts` nhận `fill="var(--bs-primary)"`. Hook `design-system-guard` chặn; không tắt hook. Ngoại lệ có lý do: `// ds-allow: <lý do>`.
- **Kích thước:** mọi file mới hoặc sửa dưới 300 dòng (`.claude/rules/01-code-placement.md:39-43`). Đang sát: `pages/index.tsx` 278, `DashboardReportMockAPI.ts` 243, `mock/aggregate.ts` 271, `AddRole.tsx` 317 (phải xuống dưới 300 ở 13.1).
- **Hợp đồng Backend** (`lms-be` `origin/feature/report-dashboard` @ `1b9e5f6`, bảng API BEd:457-489, enum `dashboard.constants.ts:121-232`):
  - bộ lọc `date_from`, `date_to` (`YYYY-MM-DD`), `group_ids`, `user_ids`, `course_ids`, `course_category_ids`, `class_ids`; trang `page_index`, `page_size`, `sort_by`, `sort_order` (`ASC`|`DESC`);
  - `DashboardReportState` chỉ `READY`, `NO_MANAGED_BRANCH`; không stale, không `NOT_READY`;
  - mã lỗi `403|650001` ngoài phạm vi, `403|650002` thiếu quyền, `404|650007` không tìm thấy; mock ném lỗi dạng axios qua `mockHttpError(status, code)` có sẵn.
- **Kiểu tạm:** mọi trường response, tham số chưa có trong DTO Backend đánh `// TODO(be-contract)` trỏ design mục 19 (số câu). Enum viết dạng `const` object + `type` cùng tên như `report.ts`, để mock chỉ cần `import type`.
- **Request thật:** mọi method của `DashboardReportAPI` gửi kèm hằng `REQ` (`skipErrorToast`) có sẵn ở đầu file; mảng gửi như cấu hình hiện tại (giống `LearnerGroupAPI`). `getExportData` gửi thêm `signal`.
- **Query:** khoá dưới gốc `reportKeys.all = ['report-dashboard']`; mỗi khối một query; `retry: reportRetry` (4xx không thử lại); `keepPreviousData` chỉ cho query có trang/sort/tìm; `Table` luôn `isSetSearchParams={false}` và phân trang bằng `useTablePaging`.
- **URL:** bộ lọc và mọi trạng thái điều hướng (drill, tab, `test_status`, `act_view`, `act_only`) chỉ ghi qua `useReportFilters` (replace) hoặc `navigate` với chuỗi dựng từ `carrySearch`; tham số `__mock_*` và `chart` luôn được giữ.
- **Chữ:** tiếng Anh, lấy từ file nhãn: `report/constants/labels.ts` (chung, Org), `labels.training.ts`, `labels.schedule.ts`, `labels.activity.ts`, `labels.audit.ts` cùng thư mục; nhãn form vai ở `features/role/src/constants/dashboardReportLabels.ts`. Câu chính xác lấy nguyên từ spec; chưa có chuỗi chính thức đánh `TODO(copy)`. Không có chuỗi hiển thị viết thẳng trong `.tsx` (M9 kiểm bằng grep ở 27.3). Định dạng: số `en-US`, tỷ lệ một chữ số + `%`, `null` → `No data`, ngày `dd/MM/yyyy`, giờ `HH:mm`, `as_of` không đổi múi giờ (`report/utils/format.ts`).
- **Dữ liệu giả:** seed có hạt cố định, không random lúc chạy. Trong `report/mock/**` chỉ `import type` từ `@ops/core` và không import `@ops/ui`, React, `.tsx` (để bundle bằng esbuild chạy được trong node). Mọi export mock mới đi qua entry `report/mock/index.ts` (tạo ở 9.3, xem 27.4).
- **Script kiểm mock** (thay test, `ops-fe` không có test runner): đặt ở `ops-fe/.superpowers/sdd/2026-11-27-dashboard-sis-report-ui/checks/<tên>.check.ts` (thư mục đã gitignore), chạy:
  ```
  cd /Users/hello/Documents/upbase-sources/ops-fe
  apps/ops-fe/node_modules/.bin/esbuild .superpowers/sdd/2026-11-27-dashboard-sis-report-ui/checks/<tên>.check.ts --bundle --platform=node --format=esm --outfile=.superpowers/sdd/2026-11-27-dashboard-sis-report-ui/checks/<tên>.out.mjs && node .superpowers/sdd/2026-11-27-dashboard-sis-report-ui/checks/<tên>.out.mjs
  ```
  Script ném `Error` khi sai, in `OK <tên>` khi đúng; dán output vào báo cáo task.
- **Kiểm sau mỗi task:**
  - typecheck: `pnpm --dir /Users/hello/Documents/upbase-sources/ops-fe typecheck:ops-fe`. Nền `staging` có **1119 lỗi**; tiêu chí là **0 lỗi mới trong file đã chạm** và tổng không vượt 1119 (lọc output theo đường dẫn của task);
  - lint: `node /Users/hello/Documents/upbase-sources/ops-fe/scripts/lint-changed.mjs origin/staging` exit 0;
  - task có UI: xem trên trình duyệt với `VITE_REPORT_MOCK=true pnpm --dir /Users/hello/Documents/upbase-sources/ops-fe dev:ops-fe`, ghi URL đã mở và kết quả từng scenario vào báo cáo task.
- **Build:** `pnpm --dir /Users/hello/Documents/upbase-sources/ops-fe build:ops-fe` chạy ở 27.4 và 28.1 (qua `comet check run`).
- **Jira:** không tạo, sửa, chuyển issue; không ghi khoá `UPLND-*` vào commit (change chưa chạy lại `/comet-jira`).
- **Commit:** mỗi plan task một commit trong `ops-fe`, message `feat(dashboard): <việc>` (`feat(role): ...` cho nhóm 13, `chore(dashboard): ...` cho nhóm 27), kết thúc bằng dòng `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus

1. **Hồi quy Organization Report sau tổng quát hoá** (nhóm 11, 18.2, 23.4, 26.2, 27.x): 13 ô, tooltip, drill Org mở lại sau tải trang, 5 ô lọc, `onSingleGroupSelected`, câu rỗng theo khối. Kiểm thêm ở **11.1, 11.2, 11.3**: chạy script `org-baseline.check.ts` (9.1 tạo) và đi lại tổng quan, chi tiết nhóm Sales với `?drill=OVERDUE` rồi tải lại; reviewer so diff `MetricGrid`/`OrgMetricGrid` với bản cũ dòng-đối-dòng.
2. **Vòng đi-về của tham số URL** (đi sâu, tab, liên kết chéo, nút quay lại của trình duyệt): drawer đóng thì mọi `drill*` biến mất; vào khoá bỏ `course_ids`, `course_category_ids`; vào lớp bỏ thêm `class_ids`; breadcrumb về khoá giữ `tab`; liên kết chéo bỏ `drill*`, `tab`, `act_*`, `test_status`. Kiểm thêm ở **11.2**: script `url-params.check.ts` gọi `sanitizeFilters`, `carrySearch` với các chuỗi mẫu (giá trị drill sai loại, `drill_bucket=12`, `tab=xyz`, `drill_type` vắng → `status`); ở **18.1**: bảng 6 cặp URL nguồn → đích trong báo cáo task, mở từng URL rồi bấm Back thấy màn nguồn đúng bộ lọc.
3. **Đua huỷ xuất** (23.3): dữ liệu về sau khi Cancel, unmount khi đang chờ, bấm Export hai lần, lỗi khi `import('exceljs')`. Kiểm thêm ở **23.3**: với `__mock_export=slow` bấm Cancel trong lúc chờ rồi đợi 5 giây không có file; đóng drawer trong lúc chờ; bấm nhanh hai lần chỉ một request (tab Network).
4. **Mock rò vào bundle production** (27.4) và mock gọi nhầm interceptor: build không cờ không chứa seed; `DashboardReportLazyMockAPI` đủ mọi method (kiểm bằng `satisfies IDashboardReportAPI`); method đồng bộ không còn trong interface. Kiểm thêm ở **27.4**: `grep -rl "<tên người riêng của seed>" apps/ops-fe/dist` 0 kết quả; với cờ bật, đi lại một màn mỗi phần (Org, Training, lịch, nhật ký, form vai).
5. **Tổ hợp quyền** (12.x, 18.x, 24.2, 25.2, 13.4): chỉ Org, chỉ Training, chỉ `_branch`, Org `_all` + Training `_branch`, `superadmin`, không quyền nào. Kiểm thêm ở **12.3** và **25.2**: bảng tổ hợp × (thẻ picker, menu Dashboard, mục Activity log, route Org, route Training, `/schedules`, `/audit-log`, liên kết chéo, nút Schedule report) điền trong báo cáo task, đổi quyền bằng cách sửa permission của tài khoản thử hoặc stub `profileMe` cục bộ (không commit stub).

## Phân đoạn thực thi

Thứ tự build theo design mục 1. Phụ thuộc chặt, làm tuần tự. Mỗi phân đoạn: một implementer làm các plan task theo thứ tự (mỗi task một commit), rồi một reviewer (review standard) đọc diff của phân đoạn với Review Focus liên quan.

| Phân đoạn | Plan task | Nội dung | Rủi ro |
|---|---|---|---|
| S1 | 8.1, 8.2, 8.3, 9.1, 9.2, 9.3 | Kiểu, hợp đồng, hook Training; seed và mock U4 | trung bình (seed đổi, invariant Org) |
| S2 | 10.1, 10.2, 10.3 | Mock bài, phần, câu hỏi | trung bình (tái hiện AC) |
| S3 | 11.1, 11.2, 11.3, 11.4 | Tổng quát hoá phần dùng chung, giao diện theo prototype bản màu | **cao** (hồi quy Org, RF1, RF2) |
| S4 | 12.1, 12.2, 12.3 | Thẻ picker, route, menu Training | **cao** (quyền, RF5) |
| S5 | 13.1, 13.2, 13.3, 13.4 | Form vai | **cao** (form dùng cho mọi quyền) |
| S6 | 14.1, 14.2, 15.1, 15.2, 15.3 | Drawer Training, màn gộp | trung bình |
| S7 | 16.1–16.3, 17.1, 17.2, 18.1, 18.2 | Chi tiết khoá, lớp, liên kết chéo | trung bình (RF2) |
| S8 | 19.1, 19.2, 19.3, 20.1 | U13: By test, chi tiết bài, By section | trung bình |
| S9 | 21.1, 21.2, 21.3, 22.1, 22.2 | U14: theo câu hỏi | trung bình |
| S10 | 23.1, 23.2, 23.3, 23.4 | Xuất Excel | **cao** (RF3, chạm mọi màn) |
| S11 | 24.1–24.4, 25.1–25.3 | Lịch gửi, nhật ký thao tác | **cao** (route, guard `superadmin`, RF5) |
| S12 | 26.1–26.4, 27.6, 27.1–27.4, 27.5 | Points, dọn M5–M11 | **cao** (M11 đổi nạp mock, RF4) |
| — | 28.1, 28.2 | Kiểm tích hợp | phiên chính chạy, không giao subagent |

S1 có hai lần review (sau 8.x và sau 9.x) vì 9.1 đổi seed của Org. Có thể dừng an toàn sau S9 (Training xong, design Risks).

## Sơ đồ file

Tạo mới (từ gốc `ops-fe`):

```
libs/core/src/types/dashboard/
  training.ts  training-analytics.ts (nếu training.ts vượt 300)  export.ts  schedule.ts  audit.ts  activity.ts
apps/ops-fe/src/apis/dashboard-report/
  DashboardReportTrainingMock.ts  DashboardReportTrainingAnalyticsMock.ts  DashboardReportQuestionMock.ts
  DashboardReportExportMock.ts  DashboardReportScheduleMock.ts  DashboardReportActivityMock.ts
  DashboardReportLazyMockAPI.ts
features/dashboard/src/report/
  mock/index.ts
  mock/training/{seedTraining.ts, attempts.ts, aggregateTraining.ts, drill.ts, invariants.ts, tests.ts, sections.ts}
  mock/training/questions/{seedQuestions.ts, aggregateQuestions.ts}
  mock/export/{exportData.ts, labelsVi.ts}   mock/schedule/store.ts   mock/audit/{store.ts, seedAudit.ts}
  mock/activity/{ledger.ts, aggregateActivity.ts}   mock/viewer.ts
  constants/{labels.training.ts, labels.schedule.ts, labels.activity.ts, labels.audit.ts, trainingMetrics.ts, filterSets.ts}
  hooks/{useTrainingQueries.ts, useTrainingAnalyticsQueries.ts, useTrainingQuestionQueries.ts,
         useScheduleQueries.ts, useAuditLogQueries.ts, useActivityQueries.ts}
  utils/{carrySearch.ts, crossLinks.ts}
  shared/ProfileLink.tsx (chuyển từ organization/)
  metrics/StatusBlock.tsx   organization/OrgMetricGrid.tsx
  training/{TrainingOverviewPage.tsx, TrainingGroupTable.tsx, TrainingCourseTable.tsx, trainingCourseColumns.tsx,
            TrainingDrillDrawer.tsx, TestDrillDrawer.tsx, SectionDrillDrawer.tsx, QuestionDrillDrawer.tsx, TrainingDrillHost.tsx}
  training/course/{CourseDetailPage.tsx, courseTabs.tsx, CourseClassTable.tsx, CourseGroupTable.tsx, courseColumns.tsx,
                   CourseTestTable.tsx, CourseSectionTable.tsx}
  training/class/{ClassDetailPage.tsx, AssessmentCell.tsx, classColumns.tsx}
  training/test/{TestDetailPage.tsx, TestHeader.tsx, ScoreDistribution.tsx, TestStudentTable.tsx, testBlocks.tsx}
  training/questions/{TestQuestionsPage.tsx, QuestionReportBlock.tsx, QuestionTable.tsx, questionCells.tsx,
                      AnswerDistribution.tsx, TopicTable.tsx}
  export/{workbook.ts, ExportButton.tsx, ExportWaitModal.tsx, exportScreenLabels.ts, useExport.ts}
  schedule/{ScheduleListPage.tsx, ScheduleFormModal.tsx, scheduleSchema.ts, scheduleColumns.tsx, ScheduleShellActions.tsx}
  audit-log/{AuditLogPage.tsx, SuperAdminRoute.tsx, formatAuditTarget.ts}
  activity/{ActivityBlock.tsx, ActivityCompare.tsx, ActivityGroupTable.tsx, ActivityPeopleTable.tsx}
features/role/src/
  components/roles/add-role/{RolePermissionGroups.tsx, useRolePermissionCatalog.ts, DashboardReportPermissionSection.tsx}
  utils/dashboardReportPermissions.ts   constants/dashboardReportLabels.ts
```

Sửa: `libs/core/src/types/dashboard/{index.ts, report.ts}`, `libs/core/src/constants/permission.ts`, `libs/core/src/types/api-service.interface.ts`, `apps/ops-fe/src/apis/dashboard-report/{DashboardReportAPI.ts, DashboardReportMockAPI.ts}`, `apps/ops-fe/src/index.tsx`, `apps/ops-fe/src/constants/sidebar.ts`, `libs/hooks/src/permission/useMenuData.tsx`, `features/dashboard/src/{index.ts, routes.tsx, pages/index.tsx}`, `components/chart-type-picker/{reportOptions.ts, index.tsx}`, các file `report/**` đã có (metrics, filters, drill, shell, block, hooks, organization, mock), `features/role/src/components/roles/add-role/AddRole.tsx`.

## Kiểu và giao diện dùng chung

Đây là hợp đồng giữa các task. Tên và chữ ký dưới đây là bắt buộc; thân hàm do implementer viết. Mọi method API trả `Promise<IResponse<X>>` trừ khi ghi khác. `F = IReportFilterQuery`, `P = IReportPageQuery` (đã có ở `report.ts`).

### `libs/core/src/types/dashboard/training.ts` (8.1)

```ts
// enum dạng const + type cùng tên; giá trị chép từ lms-be dashboard.constants.ts:121-164
DashboardTrainingDrilldownMetric { ALL, NOT_STARTED, IN_PROGRESS, COMPLETED, OVERDUE, BEHIND }
DashboardCourseTab { CLASSES, GROUPS, TESTS, SECTIONS }
DashboardTestStudentGroup { NOT_ATTEMPTED, COMPLETED, AWAITING_GRADING }
DashboardSectionMetric { ALL, COMPLETED, IN_PROGRESS, NOT_STARTED, STOPPED, NOT_STARTED_COURSE, ALL_SECTIONS_DONE }
DashboardQuestionResult { CORRECT, WRONG, BLANK, GRADED, AWAITING_GRADING, NOT_GRADED }
// Frontend, TODO(be-contract) mục 19 câu 7, 10:
TestKind { SECTION_TEST, MIDTERM_TEST, FINAL_TEST, QUIZ_ACTIVITY }   // Quiz trong Video, Case Study không có dòng
QuestionKind { TRUE_FALSE, SINGLE_CHOICE, MULTIPLE_CHOICE, MATCHING, SELECT_WORD, FILL_WORD, DRAG_DROP, ESSAY }
TestResult { PASSED, FAILED, NA }

interface ITrainingMetrics { courses; classes; learners; assigned_enrollments; not_started; in_progress; completed; overdue; behind: number
  completion_rate; average_progress; test_pass_rate: number | null }
interface ICourseMetrics { classes; groups; assigned_learners; not_started; in_progress; completed; overdue; behind: number
  completion_rate; average_progress; test_pass_rate: number | null }      // trạng thái đếm theo học viên
type ITrainingOverview = IReportMeta & { metrics: ITrainingMetrics }
interface ITrainingGroupRow { group_id; name: string; enrollments; not_started; in_progress; completed; overdue; behind: number;
  completion_rate; average_progress: number | null }
interface ITrainingCourseRow { course_id; name: string; category: string | null; classes; learners; overdue; behind: number;
  completion_rate; average_progress; test_pass_rate: number | null }
type ICourseDetail = IReportMeta & { course: { id; name: string; category: string | null }; metrics: ICourseMetrics;
  can_view_organization_report: boolean }
interface ICourseClassRow { class_id; name: string; learners; not_started; in_progress; completed; overdue; behind: number;
  completion_rate; average_progress; test_pass_rate: number | null }
type ICourseGroupRow = Omit<ICourseClassRow, 'class_id'> & { group_id: string }
interface IAssessmentCell { quiz_id: string; state: 'SCORED' | 'NOT_ATTEMPTED' | 'PENDING_GRADING'; score: number | null; result: TestResult | null }
interface IClassTestCol { quiz_id; name: string; kind: TestKind; pass_mark: number | null }
interface IClassLearnerRow { user_id; full_name: string; status: DashboardLineState; progress: number; behind: boolean; cells: IAssessmentCell[] }
type IClassDetail = IReportMeta & { class: { id; name: string }; course: { id; name: string; category: string | null }  // mục 19 câu 5
  test_pass_rate: number | null; tests: IClassTestCol[]; page: IReportPage<IClassLearnerRow> }
interface ITrainingDrillRow { key; user_id; full_name: string; groups: string[]; course_id: string | null; course_name: string | null
  class_name: string | null; status: DashboardLineState; behind: boolean; progress: number; due_date: string | null }
// U13 (training-analytics.ts nếu tách)
interface ITrainingTestRow { quiz_id; name: string; kind: TestKind; question_type: string; manual_grading; scored: boolean
  max_score: number | null; pass_mark: number | null; has_ungraded_essay: boolean
  not_attempted; done; pending_grading: number; average_score; highest_score; lowest_score; pass_rate; average_attempts: number | null
  score_distribution: number[] }                                       // đúng 10 phần tử, 0-10% … 90-100%
type ITrainingTestDetail = IReportMeta & { course_id: string; test: ITrainingTestRow }
interface ITrainingTestStudentRow { key; user_id; full_name: string; groups: string[]; class_name: string | null
  test_status: DashboardTestStudentGroup; score: number | null; result: TestResult | null; attempts: number }
interface ITrainingSectionRow { section_id; name: string; completed; in_progress; not_started: number; completion_rate: number | null; stopped_here: number }
type ITrainingSectionsResponse = IReportMeta & { learners: number; sections: ITrainingSectionRow[]; not_started_course: number; all_sections_done: number }
interface ITrainingSectionStudentRow { key; user_id; full_name: string; groups: string[]; class_name: string | null
  section_status: 'COMPLETED' | 'IN_PROGRESS' | 'NOT_STARTED' | null; course_progress: number }
// U14
interface IQuestionTopic { id: string; name: string }
interface IAnswerShare { answer_id: string; label: string; is_correct: boolean; count: number }
interface IQuestionReportRow { question_id; code; content: string; kind: QuestionKind; topics: IQuestionTopic[]; is_edited: boolean
  learners; blank: number; correct; incorrect: number | null                // null với tự luận
  correct_rate: number | null; average_score: number | null; max_score: number | null; pending_grading: number | null
  graded: boolean                                                           // false: tự luận không bật chấm tay → "Not graded"
  answer_distribution?: IAnswerShare[] }                                    // chỉ TRUE_FALSE, SINGLE_CHOICE, MULTIPLE_CHOICE
interface ITopicRow { topic_id: string | null; name: string; questions: number; correct_rate: number | null }  // null id = "No topic"
type IQuestionReportPage = IReportPaged<IQuestionReportRow> & { topics: ITopicRow[] }
interface IQuestionStudentRow { key; user_id; full_name: string; groups: string[]; class_name: string | null
  selected_answer: { kind: QuestionKind; values: string[] } | null; result: DashboardQuestionResult }
```

### `IDashboardReportAPI` thêm (8.2, 13.3, 23.1, 24.1, 25.1, 26.1)

```ts
getFilterOptions(q: {...; course_id?: string} & P)                                   // thêm course_id? (mục 19 câu 2)
// U4
getTrainingOverview(q: F): ITrainingOverview                                          // GET reports/training/overview
getTrainingGroups(q: F & P): IReportPaged<ITrainingGroupRow>                          // GET reports/training/groups
getTrainingCourses(q: F & P & { search?: string }): IReportPaged<ITrainingCourseRow>  // GET reports/courses
getCourseDetail(courseId: string, q: F): ICourseDetail                                // GET reports/courses/:id
getCourseClasses(courseId: string, q: F & P): IReportPaged<ICourseClassRow>           // GET reports/courses/:id/classes
getCourseGroups(courseId: string, q: F & P): IReportPaged<ICourseGroupRow>            // GET reports/courses/:id/groups
getClassDetail(classId: string, q: F & P): IClassDetail                               // GET reports/classes/:id
getTrainingDrilldown(q: F & P & { metric: DashboardTrainingDrilldownMetric; course_id?: string; class_id?: string; group_id?: string })
  : IReportPaged<ITrainingDrillRow>                                                   // GET reports/training/drilldown; course_id tuỳ chọn TODO(be-contract) câu 4
// U13
getCourseTests(courseId: string, q: F & P): IReportPaged<ITrainingTestRow>
getTestDetail(courseId: string, quizId: string, q: F): ITrainingTestDetail
getTestStudents(courseId: string, quizId: string, q: F & P & { group?: DashboardTestStudentGroup; score_bucket?: number })
  : IReportPaged<ITrainingTestStudentRow>                                             // ALL: không gửi group
getCourseSections(courseId: string, q: F): ITrainingSectionsResponse
getSectionStudents(courseId: string, q: F & P & { section_id?: string; metric: DashboardSectionMetric }): IReportPaged<ITrainingSectionStudentRow>
// U14
getTestQuestions(courseId: string, quizId: string, q: F & P): IQuestionReportPage
getQuestionStudents(courseId: string, quizId: string, questionId: string,
  q: F & P & { result?: DashboardQuestionResult; answer_id?: string; blank_only?: boolean }): IReportPaged<IQuestionStudentRow>
  // gửi đúng một trong ba; ALL bỏ cả ba
// Form vai (13.3): KHÔNG có method đồng bộ (để DashboardReportLazyMockAPI của 27.4 uỷ quyền được)
getRoleReportPermissions(role: { code: string; permissions?: Array<string | { key: string }> }): Promise<string[]>
roleReportPayloadKeys(keys: string[]): Promise<string[]>
saveRoleReportPermissions(roleCode: string, roleName: string, before: string[], after: string[]): Promise<void>
// Xuất (23.1)
getExportData(q: IExportQuery, signal?: AbortSignal): IExportData                     // GET reports/export-data
// Lịch (24.1)
getSchedules(q: P): IReportPage<IReportSchedule>                                      // GET reports/schedules
createSchedule(body: IReportScheduleBody): IReportSchedule                            // POST reports/schedules
updateSchedule(id: string, body: Partial<IReportScheduleBody>): IReportSchedule       // PATCH reports/schedules/:id
deleteSchedule(id: string): null                                                      // DELETE reports/schedules/:id
// Nhật ký (25.1)
getAuditLogs(q: P): IReportPage<IAuditLogRow>                                         // GET reports/audit-logs
// Activity (26.1)
getOrgActivity(q: IActivityQuery): IOrgActivity                                       // GET reports/organization/activity
getOrgActivityGroups(q: IActivityQuery & P): IReportPaged<IOrgActivityGroupRow>
getOrgActivityMembers(q: IActivityQuery & P & { only_active?: boolean }): IReportPaged<IOrgActivityMemberRow>
```

### Phần dùng chung sau nhóm 11 (11.1–11.3 tạo, mọi màn sau dùng)

```ts
// report/constants/metrics.ts
type MetricUnit = 'people' | 'enrollments' | 'courses' | 'classes' | 'groups' | 'learners' | 'test-results'
  | 'points' | 'activities' | 'points-per-person' | 'activities-per-person'
type MetricFormat = 'count' | 'percent' | 'decimal'                 // decimal: toFixed(1), không %
interface MetricDef<K extends string = string, D extends string = string> {
  key: K; label: string; formula: string; unit: MetricUnit; format: MetricFormat; drill?: D; drillTitle?: string }
const UNIT_LINE: Record<MetricUnit, string>
const ORG_METRICS: MetricDef<keyof IOrgMetrics, DashboardOrgDrilldownMetric>[]   // khai thêm format, còn lại y như cũ
function metricText(def: MetricDef, v: number | null): string                    // thay RATE_KEYS
// report/metrics/MetricGrid.tsx (generic)
<MetricGrid<V>> { defs: MetricDef<Extract<keyof V, string>>[]; values: V; onDrill?: (def: MetricDef) => void
  notes?: Partial<Record<keyof V, ReactNode>>; below?: Partial<Record<keyof V, ReactNode>>; className?: string }
// report/metrics/StatusBlock.tsx (tách từ MetricGrid cũ: thanh + chú giải 4 trạng thái + Behind)
<StatusBlock> { title: string; counts: Record<DashboardLineState, number>; total: number; behind?: number
  labels: Record<DashboardLineState | 'BEHIND', string>; onDrill?: (s: DashboardLineState | 'BEHIND') => void; ariaLabel?: string }
// report/organization/OrgMetricGrid.tsx = MetricGrid cũ (props giữ nguyên: metrics, emptyReason, hasCourseFilter, onDrill)
// StatusStackBar thêm ariaLabel?: string (mặc định 'Enrollments by status'); ReportBlock thêm notFoundText?: string
// report/shared/ProfileLink.tsx: props giữ nguyên { userId; name; dateFiltered }

// report/hooks/useReportFilters.ts
type FilterKey = 'date' | 'group_ids' | 'user_ids' | 'course_ids' | 'course_category_ids' | 'class_ids'
type DrillType = 'status' | 'test' | 'section' | 'question'
interface DrillParams { type: DrillType; drill: string | null; course?: string; class?: string; group?: string; quiz?: string
  bucket?: number; section?: string; question?: string; answer?: string; n?: number }
interface UseReportFiltersOptions { allowed?: readonly FilterKey[]                 // mặc định: cả 6
  drillValues?: Partial<Record<DrillType, readonly string[]>> }                    // mặc định: { status: Org metrics }
const DRILL_PARAM_KEYS = ['drill','drill_type','drill_course','drill_class','drill_group','drill_quiz','drill_bucket',
  'drill_section','drill_question','drill_answer','drill_n'] as const
function sanitizeFilters(params: URLSearchParams, allowed?: readonly FilterKey[]): ReportFilters
function sanitizeDrill(params: URLSearchParams, drillValues): DrillParams | null    // drill_type vắng = 'status'; giá trị sai → null
function useReportFilters<D extends string = DashboardOrgDrilldownMetric>(opts?: UseReportFiltersOptions): {
  filters; setFilters; clear; hasCourseFilter                                       // như cũ; clear() xoá thêm mọi DRILL_PARAM_KEYS, giữ tab
  drill: D | null; setDrill(m: D | null): void                                     // giữ cho Org
  drillParams: DrillParams | null; openDrill(p: DrillParams): void; closeDrill(): void
  tab: string | null; setTab(t: string): void
  testStatus: string | null; setTestStatus(v: string | null): void                 // tham số test_status
  params: URLSearchParams }                                                         // đọc act_view, act_only…
// report/constants/filterSets.ts
const FILTER_SETS = { full: [...6], course: ['date','group_ids','user_ids','class_ids'], class: ['date','group_ids','user_ids'] }
const FIELDS_OF: Record<keyof typeof FILTER_SETS, ReportFilterField[]>
// report/utils/carrySearch.ts
function carrySearch(search: string, opts?: { drop?: readonly string[]; set?: Record<string, string> }): string  // trả chuỗi không có '?'
const DROP_ON_ENTER = { course: ['course_ids','course_category_ids'], class: ['course_ids','course_category_ids','class_ids'] }
const NAV_ONLY_KEYS = [...DRILL_PARAM_KEYS, 'tab', 'test_status', 'act_view', 'act_only']
// report/filters/ReportFilterBar.tsx thêm: fields?: ReportFilterField[] (mặc định 5 ô); courseId?: string (ô Class gửi course_id)
// report/drill/DrillDrawer.tsx thêm:
//   filter?: { options: { value: string; label: string }[]; value: string; onChange(v: string): void }
//   context?: string                       // dòng "<context> · N rows" ở đầu thân drawer
//   exportRequest?: ExportRequest           // 23.4
```

### Route (12.2, 24.2, 25.2)

```ts
// report/constants/routes.ts
TRAINING_REPORT_ROUTES = { OVERVIEW: '/operation-dashboard/training-report', COURSE: '…/training-report/courses/:courseId',
  CLASS: '…/courses/:courseId/classes/:classId', TEST: '…/courses/:courseId/tests/:quizId', QUESTIONS: '…/tests/:quizId/questions' }
SCHEDULE_ROUTES = { LIST: '/operation-dashboard/schedules' }
AUDIT_LOG_ROUTES = { LIST: '/operation-dashboard/audit-log' }
trainingCoursePath(courseId, search?, tab?: CourseTabKey); trainingClassPath(courseId, classId, search?)
trainingTestPath(courseId, quizId, search?); trainingQuestionsPath(courseId, quizId, search?)   // cùng quy tắc search như orgGroupPath
type CourseTabKey = 'classes' | 'groups' | 'tests' | 'sections'      // URL chữ thường; COURSE_TAB_API: Record<CourseTabKey, DashboardCourseTab>
```

### Xuất (23.1, 23.3)

```ts
// libs/core/src/types/dashboard/export.ts
DashboardExportScreen { ORG_OVERVIEW, ORG_GROUP_DETAIL, ORG_MEMBERS, ORG_DRILLDOWN, ORG_ACTIVITY_MEMBERS, TRAINING_OVERVIEW,
  TRAINING_COURSE_DETAIL, TRAINING_DRILLDOWN, TRAINING_CLASS_DETAIL, TRAINING_TEST_DETAIL, TRAINING_TEST_STUDENTS,
  TRAINING_SECTION_STUDENTS, TRAINING_QUESTIONS, TRAINING_QUESTION_STUDENTS }
type IExportQuery = F & { screen: DashboardExportScreen; id?: string; tab?: DashboardCourseTab; quiz_id?; question_id?; section_id?: string
  metric?: string; group?: DashboardTestStudentGroup; result?: DashboardQuestionResult
  search?; class_id?; group_id?; course_id?: string; score_bucket?: number; answer_id?: string; blank_only?: boolean }   // dòng 2: TODO(be-contract) câu 11
interface IExportData { header: { as_of: string; dashboard_type: DashboardType; lines: [string, string][] }  // TODO(be-contract) câu 14
  sections: { title: string; columns: string[]; rows: (string | number | null)[][] }[] }
// features/dashboard/src/report/export/
type ExportRequest = { screen: DashboardExportScreen; params: Omit<IExportQuery, 'screen'> }
function buildWorkbook(data: IExportData): Promise<Blob>                          // import('exceljs') bên trong
function exportFileName(type: DashboardType, asOf: string): string                // "Training Report 2026-11-26 1405.xlsx"
function useExport(): { start(req: ExportRequest): void; cancel(): void; running: boolean }
<ExportButton> { request?: ExportRequest; disabled: boolean; size?: 'small' }
<ExportWaitModal> { open: boolean; onCancel(): void }
const EXPORT_SCREEN_LABEL: Record<DashboardExportScreen, string>                  // tên màn tiếng Anh, dùng cả ở nhật ký (25.3)
function isExportable(q: { isLoading; isError: boolean }, emptyReason?: DashboardEmptyReason | null, meta?: IReportMeta): boolean
// ReportShell thêm: exportRequest?: ExportRequest; exportDisabled?: boolean; scheduleType?: DashboardType (24.2)
```

### Lịch, nhật ký, activity (24.1, 25.1, 26.1)

```ts
// schedule.ts
DashboardScheduleFrequency { WEEKLY, MONTHLY }; DashboardScheduleStatus { ACTIVE, INACTIVE }
interface IReportSchedule { id; dashboard_type: DashboardType; groups: { id; name; path: string; is_archived: boolean }[]
  frequency: DashboardScheduleFrequency; send_day: number      // WEEKLY 1=Monday…7=Sunday; MONTHLY 1–31
  status: DashboardScheduleStatus; created_by: { id; full_name: string; is_locked: boolean }; created_at: string }   // TODO(be-contract) câu 16
interface IReportScheduleBody { dashboard_type: DashboardType; group_ids: string[]; frequency: DashboardScheduleFrequency; send_day: number; status?: DashboardScheduleStatus }
// audit.ts
DashboardLogAction { GRANT, REVOKE, CHANGE_SCOPE, EXPORT, SCHEDULE_CREATE, SCHEDULE_UPDATE, SCHEDULE_DISABLE, SCHEDULE_ENABLE, SCHEDULE_DELETE, SCHEDULE_SEND }
type IAuditTarget =
  | { kind: 'ROLE'; role_name: string; before_scope: DashboardScopeType | null; after_scope: DashboardScopeType | null }
  | { kind: 'EXPORT'; screen: DashboardExportScreen; tab?: string; object_name?: string; filters: { label: string; values: string[] }[] }
  | { kind: 'SCHEDULE'; group_names: string[]; frequency: DashboardScheduleFrequency; send_day: number }
  | { kind: 'SEND'; group_names: string[]; recipients: string[] }
interface IAuditLogRow { id; created_at: string; actor: { id; full_name: string } | null; action: DashboardLogAction
  dashboard_type: DashboardType | null; target: IAuditTarget }                    // TODO(be-contract) câu 18
// activity.ts
type IActivityQuery = Pick<F, 'date_from' | 'date_to' | 'group_ids' | 'user_ids'> & { group_id?: string }
interface IActivityMetrics { total_points; total_activities; active_people: number; active_rate: number | null
  points_per_person: number | null; activities_per_person: number | null }
type IOrgActivity = IReportMeta & { current: IActivityMetrics; previous?: IActivityMetrics; change_percent?: Partial<Record<keyof IActivityMetrics, number | null>>
  range?: { from; to: string }; previous_range?: { from; to: string }
  gamification_disabled; points_disabled; not_enabled_in_range; previous_not_enabled_in_range; includes_today: boolean; first_enabled_on: string | null }
interface IOrgActivityGroupRow { group_id; name: string; points; activities; active_people: number }
interface IOrgActivityMemberRow { user_id; full_name: string; groups: string[]; points; activities: number }
```

### Entry mock (9.3 tạo, 27.4 tách khỏi barrel)

`features/dashboard/src/report/mock/index.ts` re-export mọi thứ mock (seed, aggregate, invariants, state, training/*, questions/*, export/*, schedule/*, audit/*, activity/*). Từ 9.3 đến trước 27.4, barrel `features/dashboard/src/index.ts` thay 4 dòng `export * from "./report/mock/..."` bằng một dòng `export * from "./report/mock"`, nên các class mock vẫn import `@ops/feature-dashboard`. 27.4 bỏ dòng đó và đổi import của class mock sang entry riêng.

---

## Task 8.1: Kiểu Training

<!-- comet-task-ref:1c533dcb-7466-46f0-8fc3-ac0bbc2babcf -->

**Files:** tạo `libs/core/src/types/dashboard/training.ts` (và `training-analytics.ts` cho phần U13, U14 nếu vượt 300 dòng); sửa `libs/core/src/types/dashboard/index.ts` (export).

**Produces:** toàn bộ khối "`training.ts`" ở mục Kiểu dùng chung.

- `IAssessmentCell.state` + `result` biểu diễn đủ 4 tình huống BR7.4: có điểm + `PASSED|FAILED`; có điểm + `NA` (bài không ngưỡng); `NOT_ATTEMPTED`; `PENDING_GRADING` (`score: null`).
- `IQuestionReportRow.topics` là mảng; `IQuestionReportPage.topics` là mảng mức phản hồi.
- Mỗi interface response có comment `TODO(be-contract)` trỏ câu ở design mục 19.

**Kiểm:** typecheck (0 lỗi mới); `wc -l` các file mới < 300.

**Commit:** `feat(dashboard): training report types`.

## Task 8.2: Hợp đồng API Training

<!-- comet-task-ref:40da192b-409a-43a4-99ec-f3d4951a3884 -->

**Files:** `libs/core/src/types/api-service.interface.ts`, `apps/ops-fe/src/apis/dashboard-report/DashboardReportAPI.ts`; tạm thêm stub vào `DashboardReportMockAPI.ts` để typecheck qua (mỗi method `throw mockHttpError(501, 'mock-not-ready')`, 9.3/10.3 thay).

**Consumes:** kiểu 8.1. **Produces:** 15 method U4, U13, U14 và `course_id?` của `getFilterOptions` theo khối "`IDashboardReportAPI` thêm".

- Đường dẫn đúng BEd:469-483 (bảng ở trên). Tên query khớp BEd: `metric`, `group`, `score_bucket`, `section_id`, `result`, `answer_id`, `blank_only`, `search`.
- Đánh `TODO(be-contract)` trỏ design mục 19 ở: drilldown không `course_id` (câu 4), `filter-options` có `course_id` (câu 2), `ALL` của bài không gửi `group` (câu 8), câu hỏi gửi đúng một trong `result`, `answer_id`, `blank_only` (câu 10).
- Class thật bỏ tham số `undefined` trước khi gửi (như các method Org).

**Kiểm:** typecheck; đọc diff thấy path và tên query khớp BEd, liệt kê 15 path trong báo cáo task.

**Commit:** `feat(dashboard): training report API contract`.

## Task 8.3: Query keys và hook Training

<!-- comet-task-ref:a00a4178-9276-4acc-935d-2cf4f137cf12 -->

**Files:** `report/hooks/reportKeys.ts`, tạo `useTrainingQueries.ts`, `useTrainingAnalyticsQueries.ts`, `useTrainingQuestionQueries.ts`.

**Produces:**
```ts
// reportKeys thêm (cùng gốc ['report-dashboard']):
trainingOverview(f); trainingGroups(f, p); trainingCourses(f, p, search); course(id, f); courseClasses(id, f, p); courseGroups(id, f, p)
classDetail(classId, f, p); tableTrainingDrill(d: DrillParams, f); courseTests(id, f, p); testDetail(courseId, quizId, f)
testStudents(courseId, quizId, f, p, group?); courseSections(id, f); tableTestDrill(d, courseId, f); tableSectionDrill(d, courseId, f)
testQuestions(courseId, quizId, f, p); tableQuestionDrill(d, courseId, quizId, f)
options(field, search?, parent?, courseId?)         // thêm tham số cuối tuỳ chọn; Org không đổi giá trị khoá
// useTrainingQueries.ts
useTrainingOverview(f); useTrainingGroups(f, p); useTrainingCourses(f, p, search?); useCourseDetail(courseId, f)
useCourseClasses(courseId, f, p, enabled?); useCourseGroups(courseId, f, p, enabled?); useClassDetail(classId, f, p)
// useTrainingAnalyticsQueries.ts
useCourseTests(courseId, f, p, enabled?); useTestDetail(courseId, quizId, f); useTestStudents(courseId, quizId, f, p, group?)
useCourseSections(courseId, f, enabled?)
// useTrainingQuestionQueries.ts
useTestQuestions(courseId, quizId, f, p)
```
- Mọi hook `retry: reportRetry`; `keepPreviousData: true` chỉ ở hook có `p` hoặc `search`. `enabled` để tab chỉ tải khi mở (16.2).

**Kiểm:** typecheck; `git diff --stat` cho thấy `useReportQueries.ts` không đổi.

**Commit:** `feat(dashboard): training report query hooks`.

## Task 9.1: Seed Training (U4)

<!-- comet-task-ref:0b41bd78-68e6-48e5-b42d-b8ddc32b3a03 -->

**Files:** `report/mock/seed.ts` (chỉ thêm `class_id` cho lượt chưa có lớp nếu cần), tạo `report/mock/training/seedTraining.ts`, `report/mock/training/attempts.ts`.

**Bước:**
1. **Trước khi sửa seed**, viết `checks/org-baseline.check.ts`: gọi `filterLines` + `aggregateOrgMetrics` cho ma trận phạm vi `all|branch` × nhóm (không, Sales, Hà Nội) × bộ lọc (không, ngày 01/09–25/11/2026, một khoá, lớp + ngày, `group_ids`), ghi `org-baseline.json` cạnh script. Chạy lần đầu với cờ `--write`.
2. Mở rộng seed theo design mục 8 U4: mọi lượt có đúng một lớp (BR0.6); mọi khoá có danh mục; 2–3 lớp mỗi khoá; bài theo BR0.27 (`kind: TestKind`, `pass_mark` % hoặc `null`, `scored`, `manual_grading`), một khoá chỉ có Quiz, một bài chấm tay, một bài không ngưỡng, thêm Quiz trong Video và Case Study (không vào báo cáo); mỗi lượt × bài là danh sách lần nộp `{ score: number | null; submitted_at: string }`.

**Produces:**
```ts
interface MockClass { id; course_id; name: string }
interface MockTest { id; course_id; name: string; kind: TestKind | 'QUIZ_VIDEO' | 'CASE_STUDY'; order: number
  pass_mark: number | null; scored: boolean; manual_grading: boolean; max_score: number | null; section_id: string | null }
interface MockAttempt { line_key: string; test_id: string; score: number | null; submitted_at: string }
const CLASSES: MockClass[]; const TESTS: MockTest[]; const ATTEMPTS: MockAttempt[]
function classOfLine(lineKey: string): MockClass
```

**Kiểm:** `org-baseline.check.ts` (không `--write`) in `OK`: 13 chỉ số Org không đổi ở mọi ô của ma trận; typecheck.

**Commit:** `feat(dashboard): training mock seed (classes, tests, attempts)`.

## Task 9.2: Hàm tổng hợp Training (U4)

<!-- comet-task-ref:0b055268-9097-410a-b56d-8373723b5374 -->

**Files:** tạo `report/mock/training/aggregateTraining.ts`, `drill.ts`, `invariants.ts`. Dùng lại `filterLines`, `sortAndPage`, `isGroupInScope` của `aggregate.ts`.

**Produces:**
```ts
function countedAttempt(attempts: MockAttempt[], test: MockTest): MockAttempt | null   // cao nhất; bằng điểm lấy lần sau cùng;
                                                                                        // không có điểm cuối hoặc không chấm điểm → lần sau cùng
function testPassRate(lines: MockLine[]): { passed: number; valid: number; rate: number | null }   // BR11.1, 11.2
function trainingOverview(f, scope): ITrainingMetrics
function trainingGroupRows(f, scope): ITrainingGroupRow[]
function trainingCourseRows(f, scope, search?): ITrainingCourseRow[]
function courseDetail(courseId, f, scope): { course; metrics: ICourseMetrics } | null
function courseClassRows(courseId, f, scope): ICourseClassRow[]; function courseGroupRows(courseId, f, scope): ICourseGroupRow[]
function classDetail(classId, f, scope): Omit<IClassDetail, keyof IReportMeta | 'page'> & { rows: IClassLearnerRow[] } | null
function trainingDrillRows(q: { metric; course_id?; class_id?; group_id? }, f, scope): ITrainingDrillRow[]
function trainingFilterOptions(field: ReportFilterField, f, scope, courseId?): IFilterOption[]   // danh mục chỉ khi có lượt; class theo courseId
function assertTrainingInvariants(m: ITrainingMetrics | ICourseMetrics, extra?: { rowsSum?: Partial<ICourseMetrics>; drill?: { rows: number; value: number } }): void
```
- Pass rate: chỉ bài có `pass_mark`, lần cao nhất; chờ chấm, chưa làm, đang làm dở không vào mẫu; cộng tử và mẫu; mẫu 0 là `null`.
- Trạng thái ở chi tiết khoá đếm theo học viên của khoá (một lượt mỗi người mỗi khoá).

**Kiểm:** `checks/training-u4.check.ts`: bốn trạng thái cộng bằng tổng ở màn gộp, mọi khoá, mọi lớp; cột đếm By class cộng bằng số của khoá; số dòng drill bằng con số cho mỗi metric ở cả ba mức (gộp, khoá, lớp); chờ chấm và chưa làm không vào mẫu; mẫu 0 là `null`; một khoá mẫu ra 75.0% (AC22.1) và các số AC11.x ghi trong ghi chú task; `org-baseline` vẫn OK.

**Commit:** `feat(dashboard): training mock aggregation`.

## Task 9.3: Class mock Training

<!-- comet-task-ref:a60a4e88-4ce4-4310-8162-ed3009bb1627 -->

**Files:** tạo `apps/ops-fe/src/apis/dashboard-report/DashboardReportTrainingMock.ts`, `features/dashboard/src/report/mock/index.ts`; sửa `DashboardReportMockAPI.ts` (thay stub U4 bằng uỷ quyền), `report/mock/state.ts`, `features/dashboard/src/index.ts` (một dòng `export * from "./report/mock"`).

**Produces:**
```ts
// state.ts
readMockState(): { state?: MockState; scope: MockScope; cross: boolean }      // __mock_cross=off → cross false
export const TrainingMock: Pick<IDashboardReportAPI, 'getTrainingOverview' | … 8 method U4>   // object, DashboardReportMockAPI gán lại
```
- Mỗi method: `mockDelay()`, áp `__mock_state` như Org (`no_branch`, `filtered_out`, `no_data`, `error`, `out_of_scope`, `not_found`), `__mock_scope`; `not_found` và id không tồn tại trả `404|650007`; lớp có `course_id` khác `:courseId` cũng `404|650007` (màn so).
- `getCourseDetail.can_view_organization_report = cross`; `getAccess` thêm phần tử `TRAINING` (scope theo `__mock_scope`, `can_manage_schedules: scope === 'all'`).
- `getFilterOptions` với `dashboard_type=TRAINING` gọi `trainingFilterOptions`.
- Khi `import.meta.env.DEV` gọi `assertTrainingInvariants`.

**Kiểm:** typecheck; `wc -l DashboardReportMockAPI.ts` < 300; mở tổng quan Org với cờ mock bật vẫn chạy (console không có `mock invariant`).

**Commit:** `feat(dashboard): training mock API`.

## Task 10.1: Seed và hàm tổng hợp theo bài, theo phần (U13)

<!-- comet-task-ref:93c36f8c-14d8-4232-b545-60f04b731b9a -->

**Files:** sửa `mock/training/seedTraining.ts`, `attempts.ts`; tạo `mock/training/tests.ts`, `sections.ts`.

- Seed thêm: `question_type`, `max_score`, `grading: 'AUTO' | 'APPROVED' | 'PENDING'` mỗi lần nộp; phần `PART` theo khoá (một khoá không có phần; một khoá có Final Test ngoài phần; một phần thêm sau khi đã có người hoàn thành khoá); trạng thái lượt × phần nhất quán với trạng thái lượt. Giả định Q10, Q11, Q13 gói trong hàm riêng có `TODO(Qn)`.

**Produces:**
```ts
function testRows(courseId, f, scope): ITrainingTestRow[]                       // giữ mọi bài khi lọc ngày (số về 0)
function testDetail(courseId, quizId, f, scope): ITrainingTestRow | null        // bài không thuộc khoá → null (404|650007)
function testStudentRows(courseId, quizId, q: { group?; score_bucket? }, f, scope): ITrainingTestStudentRow[]
function sectionsOf(courseId, f, scope): Omit<ITrainingSectionsResponse, keyof IReportMeta>
function sectionStudentRows(courseId, q: { section_id?; metric }, f, scope): ITrainingSectionStudentRow[]
function scoreBucket(score: number, max: number): number                         // 0..9, 100% vào 9
```

**Kiểm:** `checks/training-u13.check.ts`: ba nhóm cộng bằng số học viên khớp; tổng `score_distribution` bằng số người có điểm cuối; ba số mỗi phần cộng bằng số học viên khớp; Stopped here + hai dòng cuối bằng số chưa hoàn thành khoá; số dòng học viên bằng con số (mỗi nhóm, mỗi bucket, mỗi metric phần); khoá mẫu tái hiện AC18.1–AC18.3, AC19.1 (P1 6/2/2 60.0%, P2 3/3/4, P3 3/0/7, Stopped 2/3/0/2/1), AC19.2; `org-baseline` và `training-u4` vẫn OK.

**Commit:** `feat(dashboard): test and section mock data`.

## Task 10.2: Seed và hàm tổng hợp câu hỏi (U14)

<!-- comet-task-ref:a6f32aad-5e5d-47cf-a909-579164f99e78 -->

**Files:** tạo `mock/training/questions/seedQuestions.ts`, `aggregateQuestions.ts`.

- Câu mỗi bài 4–8, đủ `QuestionKind`, chủ đề 0/1/2, một câu `is_edited`; câu trả lời cho mọi câu của mỗi lần nộp.
- Bài AC20 trong khoá và nhóm riêng: An, Bình, Chi, Dũng, Em, Phương, Giang; C1–C7; Chi, Dũng thuộc nhóm A; An, Bình ghi danh tháng 10/2026; C2 hai chủ đề; C5 tự luận chấm tay; C6 tự luận bài không chấm tay.

**Produces:**
```ts
function questionRows(courseId, quizId, f, scope): IQuestionReportRow[]          // thứ tự trong bài; dùng countedAttempt
function topicRows(courseId, quizId, f, scope): ITopicRow[]                     // chỉ câu trắc nghiệm; câu nhiều chủ đề vào mỗi chủ đề; "No topic" cuối; tăng dần correct_rate
function sortQuestions(rows, sort_order): IQuestionReportRow[]                  // sort correct_rate; tự luận cuối cả hai chiều
function questionStudentRows(courseId, quizId, questionId, q: { result?; answer_id?; blank_only? }, f, scope): IQuestionStudentRow[]  // sắp theo họ tên
function isResultValidFor(kind: QuestionKind, result: DashboardQuestionResult): boolean
```

**Kiểm:** `checks/training-u14.check.ts`: AC20.1 C1 5/3/1/1/60.0%; phân bố C1 B3 A1 C0 D0 Blank1; chủ đề Bán hàng 50.0%, Sản phẩm 40.0%; C5 Avg 8.0/10 Pending 1; nhóm A C1 2 người 0.0%; tháng 10 C1 2 người 100.0%; invariant của spec "Dữ liệu giả của bảng theo câu hỏi nhất quán" (Correct+Incorrect+Blank = Learners; số dòng drawer = con số). Chạy lại `org-baseline`; nếu đổi (người AC20 mới), ghi số mới vào ghi chú task và cập nhật `org-baseline.json` bằng `--write` **kèm lý do**.

**Commit:** `feat(dashboard): question report mock data`.

## Task 10.3: Class mock U13, U14

<!-- comet-task-ref:1707de3e-6547-4990-8b03-4e76de91aaf9 -->

**Files:** tạo `DashboardReportTrainingAnalyticsMock.ts`, `DashboardReportQuestionMock.ts`; sửa `DashboardReportMockAPI.ts` (thay stub còn lại).

- Như 9.3: `mockDelay`, `__mock_state`, `__mock_scope`; bài không thuộc khoá `404|650007`; `getQuestionStudents` với `result` không hợp loại câu (`isResultValidFor` false) ném `mockHttpError(422, '422|650005')` (`TODO(be-contract)` mã).
- `getTestQuestions` trả `topics` tính trên cả bài, không phụ thuộc trang.

**Kiểm:** typecheck; `wc -l` mọi file trong `apis/dashboard-report/` và `report/mock/**` < 300.

**Commit:** `feat(dashboard): test and question mock API`.

## Task 11.1: `MetricDef`, `MetricTile`, `MetricGrid`, `StatusBlock`, `ProfileLink`

<!-- comet-task-ref:89a625a2-73ef-47b0-8f8e-c9abef85dac1 -->

**Files:** `report/constants/metrics.ts`, `metrics/MetricTile.tsx`, `metrics/MetricGrid.tsx` (viết lại generic), tạo `metrics/StatusBlock.tsx`, tạo `organization/OrgMetricGrid.tsx` (nội dung MetricGrid cũ dùng `MetricGrid` + `StatusBlock`), `metrics/StatusStackBar.tsx`, `block/ReportBlock.tsx`, chuyển `organization/ProfileLink.tsx` → `shared/ProfileLink.tsx` (sửa import), `OrgOverviewPage.tsx`, `OrgGroupPage.tsx` (dùng `OrgMetricGrid`), `labels.ts` (`UNIT_LINE` mới).

**Produces:** khối "Phần dùng chung sau nhóm 11" phần metrics, `StatusBlock`, `OrgMetricGrid`, `ariaLabel`, `notFoundText`, `report/shared/ProfileLink`.

- `MetricTile` hiển thị theo `metricText(def, value)` (`count` → `formatNumber`, `percent` → `formatPercent`, `decimal` → `v.toFixed(1)`); bỏ `RATE_KEYS`. Khai `format: 'percent'` cho 4 ô tỷ lệ Org.
- `OrgMetricGrid` giữ nguyên bố cục, câu rỗng theo khối (hai ô `total_staff`, `training_coverage` vẫn hiện), ghi chú lọc khoá.

**Kiểm:** typecheck, lint; RF1: `org-baseline` OK, tổng quan và chi tiết nhóm Org hiện y như trước (13 ô, tooltip có dòng đơn vị, drill mở được, `__mock_state=filtered_out` còn hai ô); scenario "Tooltip chỉ số" của `report-shell`; ảnh chụp trước/sau trong báo cáo task.

**Commit:** `refactor(dashboard): generic metric grid and shared report parts`.

## Task 11.2: `ReportFilterBar.fields`, `useReportFilters` tổng quát, `carrySearch`

<!-- comet-task-ref:8eab29dc-399a-4565-a087-5f7571ff62ad -->

**Files:** `hooks/useReportFilters.ts`, `filters/ReportFilterBar.tsx`, `filters/OptionFilter.tsx` (nhận `courseId`), tạo `constants/filterSets.ts`, `utils/carrySearch.ts`.

**Produces:** `FilterKey`, `DrillType`, `DrillParams`, `UseReportFiltersOptions`, `DRILL_PARAM_KEYS`, `sanitizeFilters(params, allowed?)`, `sanitizeDrill`, `useReportFilters` mới, `FILTER_SETS`, `FIELDS_OF`, `carrySearch`, `DROP_ON_ENTER`, `NAV_ONLY_KEYS`; `ReportFilterBar` props `fields?`, `courseId?`.

- Tham số của ô không được phép (`allowed`) không vào `filters` dù còn trên URL, nên không gửi API (design mục 3).
- `drill_type` vắng = `status`; `drill` phải thuộc `drillValues[type]`; `drill_bucket` nguyên 0–9; `drill_n` nguyên ≥ 0; sai thì `drillParams = null` (không crash).
- `openDrill` ghi đúng các khoá của loại, xoá khoá `drill_*` thừa; không ghi `drill_type` khi `status` (URL Org cũ vẫn đúng); `closeDrill` xoá mọi `DRILL_PARAM_KEYS`.
- Org gọi `useReportFilters()` không tham số: hành vi y như cũ.

**Kiểm:** typecheck, lint; `checks/url-params.check.ts` (RF2: các chuỗi mẫu ở Review Focus 2 cho đúng kết quả, `carrySearch` giữ `__mock_*`, `chart`); Org đủ 5 ô; `?drill=OVERDUE` mở lại drawer Org sau tải trang.

**Commit:** `refactor(dashboard): configurable report filters and drill params`.

## Task 11.3: `DrillDrawer.filter` và dòng ngữ cảnh

<!-- comet-task-ref:b974d68f-96a1-435f-8627-72369c6aebca -->

**Files:** `drill/DrillDrawer.tsx`.

**Produces:** props `filter?`, `context?` (khối dùng chung). Dòng đầu thân drawer: `BaseSelect` (khi có `filter`) và chữ `${context} · ${formatNumber(total)} rows` (nhãn `REPORT_LABELS.drill.rowsLine`). `filter` đổi thì về trang 1 (đã có nhờ `queryKey`).

**Kiểm:** drawer Org không đổi (Org không truyền hai prop); typecheck, lint.

**Commit:** `feat(dashboard): drill drawer filter slot`.

## Task 11.4: Giao diện theo prototype bản màu

<!-- comet-task-ref:9b21af93-3380-47c9-8109-8c4eec7d4158 -->

Nguồn hình: `/Users/hello/Documents/source-code/upbase-aidlc/aidlc/spaces/uplnd/intents/261126-report-dashboard-prototy/prototype/index-color.html` (CSS P:1-380, `filterCard` P:783-816, `KICON`/`kpi` P:818-841, `statusTile` P:844-853, `drawer` P:863-871, `orgKpis` P:932-949, `pageOrg` P:1003-1016, `pageGroup` P:1017-1065). Mở bằng trình duyệt (hash `#/org`, `#/org/group/sales`) để chụp ảnh so sánh. Đặc tả từng phần tử và bảng màu ở **design mục 22**; task này làm đúng bảng đó, không thêm hex (hook chặn; `color-mix()` chỉ trộn token).

**Files:**
- tạo `shell/ReportFilterCard.tsx`, `block/ReportCard.tsx`, `filters/usePendingFilters.ts`;
- sửa `shell/ReportShell.tsx`, `shell/ReportNotes.tsx`, `shell/report.scss` (tách `block/reportCard.scss`, `metrics/metrics.scss` nếu vượt 300 dòng), `block/ReportBlock.tsx`, `filters/ReportFilterBar.tsx`, `filters/DateRangeFilter.tsx`, `hooks/useReportFilters.ts`, `hooks/useReportQueries.ts` (`useReportAccess`), `constants/metrics.ts`, `constants/labels.ts`, `metrics/MetricTile.tsx`, `metrics/StatusBlock.tsx`, `metrics/StatusStackBar.tsx`, `metrics/RateBar.tsx`, `drill/DrillDrawer.tsx`, `organization/{OrgOverviewPage,OrgGroupPage,OrgMetricGrid,GroupCompareTable,MembersTable,GroupCoursesTable,GroupPath}.tsx`.

**Interfaces — Consumes:** `MetricDef`, `MetricGrid`, `StatusBlock`, `OrgMetricGrid` (11.1); `useReportFilters` mới, `ReportFilterBar.fields/courseId`, `DRILL_PARAM_KEYS` (11.2); `DrillDrawer.filter/context` (11.3); `ButtonPrimary`, `ButtonSecondary`, `ButtonIconPrimary`, `ButtonIconSecondary`, `Tooltip`, `InfoTooltip`, `BaseBadge`, `BaseDrawer` (`footer`) từ `@ops/ui`; `KTIcon` từ `@ops/_metronic` (font `ki-outline` đã nạp, như `features/schedule`); antd `Progress`, `Empty`, `Skeleton`.

**Interfaces — Produces:**

```ts
// constants/metrics.ts
type KpiTone = 'blue' | 'green' | 'red' | 'amber' | 'violet' | 'gray'
type KpiIconKey = 'people' | 'assigned' | 'rate' | 'enr' | 'overdue' | 'cov' | 'part' | 'prog' | 'pass' | 'course'
  | 'cls' | 'group' | 'points' | 'act' | 'test' | 'pend' | 'none'
const KPI_ICON: Record<KpiIconKey, { tone: KpiTone; icon: string }>   // icon = tên Keenicon, chép PC KICON:
  // people blue people · assigned violet profile-user · rate green check-circle · enr blue book · overdue red time
  // cov blue chart-pie-simple · part violet pulse · prog blue chart-line-up · pass violet medal-star · course amber book-open
  // cls gray teacher · group gray abstract-26 · points amber star · act green pulse · test violet questionnaire-tablet
  // pend amber time · none gray minus-circle
interface MetricDef<K, D> { /* như 11.1 */ icon?: KpiIconKey /* mặc định 'none' */; meter?: KpiTone /* chỉ ô percent */ }
// ORG_METRICS: total_staff people · assigned_staff assigned · training_coverage cov (meter blue) · assigned_enrollments enr
//   overdue_staff overdue · completion_rate rate (meter green) · participation_rate part (meter violet) · average_progress prog (meter blue)
const RATE_TONE: { completion: 'green'; participation: 'violet'; progress: 'blue'; pass: 'violet' }   // màu thanh trong ô bảng

// block/ReportCard.tsx
<ReportCard> { title?: ReactNode; subtitle?: ReactNode; extra?: ReactNode; className?: string; bodyClassName?: string; children }
  // card report-card > (card-header khi có title|extra: report-card__title, report-card__sub, extra bên phải) > card-body
// block/ReportBlock.tsx thêm: subtitle?: ReactNode; extra?: ReactNode; bare?: boolean   // bare: không bọc card (khối nằm trong card khác)

// shell/ReportShell.tsx
interface ReportShellProps { title; breadcrumbs; meta?; filterBar: ReactNode; children
  header?: ReactNode          // card đầu đối tượng (chi tiết nhóm, khoá, lớp, bài), vẽ trên card lọc
  actions?: ReactNode         // cụm phải của card lọc; vắng = <ReportExportPlaceholder/> (Export mờ + tooltip exportSoon)
  /* 23.x thêm exportRequest, exportDisabled; 24.2 thêm scheduleType — đều render vào `actions` */ }
// shell/ReportFilterCard.tsx
<ReportFilterCard> { meta?: IReportMeta; actions: ReactNode; children /* = filterBar */ }
  // card > card-body lưới vùng: "fields fields" / "left right" / "meta meta" / "notes notes"; ReportNotes ở vùng notes
export const ReportExportPlaceholder: () => JSX.Element   // ButtonIconPrimary size small iconName 'file-down', chữ d-none d-md-inline, disabled, Tooltip

// hooks/useReportFilters.ts thêm
function writeFilterParams(p: URLSearchParams, next: ReportFilters, allowed?: readonly FilterKey[]): void
  // ghi khoá có giá trị, xoá khoá thuộc `allowed` mà next không có; không đụng khoá khác
useReportFilters(): { ...như 11.2; applyFilters(next: ReportFilters): void }   // một lần replace: writeFilterParams + xoá DRILL_PARAM_KEYS
  // setFilters giữ lại cho chỗ khác (drill, tab); ReportFilterBar không gọi setFilters nữa
// filters/usePendingFilters.ts
interface DateDraft { from: string | null; to: string | null }                  // YYYY-MM-DD
function usePendingFilters(applied: ReportFilters): {
  pending: ReportFilters; setField(key: Exclude<keyof ReportFilters, 'date_from' | 'date_to'>, ids: string[]): void
  dateDraft: DateDraft; setDateDraft(d: DateDraft): void; dateError: string | null
  validate(): ReportFilters | null   // ngày thiếu một đầu → dateBothRequired; from > to → dateOrder; sai thì đặt dateError, trả null
  reset(): void }                     // về trống
  // `applied` đổi (so bằng JSON khoá lọc) thì pending, dateDraft về đúng `applied`, dateError = null
// filters/ReportFilterBar.tsx: props thêm searching?: boolean; onSingleGroupSelected?: (id: string, next: ReportFilters) => void
// filters/DateRangeFilter.tsx: props đổi thành { value: DateDraft; onChange(d: DateDraft): void; error: string | null }
// hooks/useReportQueries.ts
function useReportAccess(): UseQueryResult<IReportAccess>   // khoá reportKeys.access(), staleTime dài; 24.2 dùng lại
// metrics/RateBar.tsx
function renderRateBar(v: number | null, tone?: KpiTone): ReactNode   // mặc định 'blue'
// metrics/StatusStackBar.tsx: STATUS_ORDER = [COMPLETED, IN_PROGRESS, NOT_STARTED, OVERDUE]; STATUS_BADGE_CLASS.NOT_STARTED = 'cancel'
// labels.ts thêm: filters.search 'Search', filters.toggle 'Filter', actions.scheduleReport 'Schedule report',
//   blocks.companyOverview, blocks.myBranches, blocks.everyone, blocks.managedGroups, blocks.groupOverview, blocks.groupSub(name),
//   pages.groupDetail 'Group Detail', drill.close 'Close'   // các câu tiêu đề khối: TODO(copy)
```

**Bước:**
1. `metrics.ts`, `report.scss`: `KPI_ICON`, `RATE_TONE`, khai `icon`/`meter` cho `ORG_METRICS`; lớp `report-tone--*`, `report-meter`, `report-meter__fill--*` theo bảng màu design mục 22 (kiểm trong DevTools `--bs-alert-primary-light`, `--bs-active-light`, `--bs-info-active` có trên `:root`, thiếu thì dùng dự phòng của mục 22 và ghi chú).
2. `ReportCard`; `ReportBlock` bọc `ReportCard` (trừ `bare`), Reload thành `ButtonPrimary size='small'`, trạng thái rỗng dùng antd `Empty` ảnh đơn giản + câu cũ.
3. `MetricTile`: hàng trên là ô biểu tượng 40×40 (`report-tile__icon report-tone--<tone>`, `KTIcon iconType='outline' sizeIcon='fs-2'`), giá trị 28px/600, nhãn + `InfoTooltip`, `report-meter` cho ô %, dòng đơn vị; nền trắng, viền `--bs-gray-200`, bo `--bs-card-border-radius`, padding 18px 20px. `StatusBlock`: tiêu đề + tổng bên phải, thanh 8px khe 4px, chú giải 4 cột (2 cột < 768px), dòng Behind schedule dưới viền đứt với `BaseBadge` `report-tone--amber`; thứ tự và lớp mới của `STATUS_ORDER`, `STATUS_BADGE_CLASS`. `renderRateBar` dùng `Progress size={[72, 6]}` với `strokeColor`/`trailColor` là chuỗi `var(--…)`.
4. `usePendingFilters`, `writeFilterParams`, `applyFilters`; `DateRangeFilter` thành ô có kiểm soát (không tự ghi URL); `ReportFilterBar` dùng giá trị chờ cho mọi ô, cụm trái Clear filters (`clear()` + `reset()`), Search (`validate()` → nếu `onSingleGroupSelected` và `applied.group_ids` trống và `next.group_ids` đúng một phần tử thì gọi nó, không thì `applyFilters(next)`; `loading={searching}`), Filter (`ButtonIconSecondary iconName='filter'`, `d-md-none`, bật lớp `is-open` của lưới); lưới ẩn dưới 768px khi chưa mở.
5. `ReportFilterCard`, `ReportExportPlaceholder`; `ReportShell` thôi vẽ `report-shell__head` (Updated at, Export chuyển vào card lọc), thêm `header`, `actions`; `NO_MANAGED_BRANCH` hiện trong `ReportCard`. `ReportNotes`: câu khoảng ngày là `report-callout` có `KTIcon information-5`, hai câu còn lại là `report-note`; ghi chú lọc khoá (`courseFilterScope`) chuyển từ dưới ô sang `report-note` của card lọc khi `hasCourseFilter` (prop `courseFilterNote?: boolean` của `ReportShell`), ô vẫn giữ dấu nhắc ngắn nếu spec cần.
6. Org: `OrgOverviewPage` `ReportBlock title={scope ALL ? companyOverview : myBranches} subtitle=…`, truyền `searching={overview.isFetching}`, `openGroup(id, next)` dựng chuỗi từ `search` hiện tại + `writeFilterParams(p, next)` rồi bỏ `group_ids`, `drill*`; `OrgGroupPage` tiêu đề trang `pages.groupDetail`, `header` là `ReportCard` có tên nhóm (`report-entity__title`) và `GroupPath` (bỏ khỏi `ReportBlock`), khối số liệu "Group overview" + "<tên> and all its sub-groups"; `GroupCompareTable`, `MembersTable`, `GroupCoursesTable` đổi `section.report-block` + `h3` sang `ReportCard title`, ô tìm và chú thích vào `card-body`, `renderRateBar` truyền `RATE_TONE` theo cột.
7. `DrillDrawer`: `BaseDrawer` bật chân bằng `footer` → `ButtonSecondary` "Close" (`drill.close`); 23.4 thêm `ExportButton` cạnh nó.
8. Chụp ảnh: prototype và màn thật ở 1440px và 375px cho tổng quan Org (`__mock_scope=all` và `branch`), chi tiết nhóm Sales, một drawer, trạng thái `__mock_state=filtered_out`, `error`, `no_branch`; đặt cặp ảnh vào báo cáo task, ghi chỗ còn lệch và lý do (bảng "Không mang sang" của design mục 22).

**Quy tắc cho các nhóm sau:** màn Training (nhóm 15-22), xuất (23), lịch (24), nhật ký (25), Points (26) chỉ dùng `ReportShell` (`header`, `actions`), `ReportFilterCard` qua `ReportShell`, `ReportCard`/`ReportBlock title`, `MetricTile` với `icon`/`meter` lấy từ `KPI_ICON`, `StatusBlock`, `renderRateBar(v, tone)`; không dựng card, đầu card, ô chỉ số, thanh trạng thái riêng. Nút Export (23.3 `ExportButton`) và Schedule report (24.2) là `ButtonIconPrimary` (`file-down`, `sms`) đặt vào `actions`. Màu so sánh tăng/giảm của Points (26) dùng lớp `approved`/`reject` hoặc `--up-color-success`/`--bs-danger`.

**Kiểm:**
- so ảnh hai bên (bước 8): card trắng bọc từng khối, nút phụ nhìn ra nút, Export là nút chính có biểu tượng, ô chỉ số có ô biểu tượng tô màu và thanh %, khối trạng thái 4 cột đúng thứ tự;
- chọn ô lọc không đổi URL, không gọi API (tab Network) cho tới khi bấm Search; bấm Search ghi URL đúng một lần (replace, không thêm mục lịch sử);
- chỉ một ngày, hoặc from > to, rồi Search: câu PRD dưới ô, URL và số không đổi; ngày sau hôm nay mờ;
- ô Group trống, chọn Sales, Search → chi tiết Sales mang theo các bộ lọc chờ áp khác; chọn Sales + Finance → ở lại tổng quan;
- Clear filters: ô về trống, URL không còn tham số lọc và `drill*`, còn `__mock_*`, `chart`; ở chi tiết nhóm không rời nhóm;
- tải lại, dán URL, Back: ô lọc hiện đúng giá trị trên URL;
- dưới 768px: lưới ẩn, Filter mở/đóng, Export chỉ còn biểu tượng, lưới chỉ số 2 cột;
- RF1: `org-baseline` OK; 13 ô, tooltip có dòng đơn vị, `?drill=OVERDUE` mở lại drawer sau tải trang, `filtered_out` còn hai ô;
- typecheck không thêm lỗi trong file đã chạm; lint qua; `grep -rEn --include='*.tsx' --include='*.scss' "#[0-9a-fA-F]{3,8}\b|rgba?\(|hsla?\(" features/dashboard/src/report` 0 kết quả; mọi file dưới 300 dòng.

**Commit:** `feat(dashboard): match prototype layout and look`.

## Task 12.1: Thẻ Training Report ở lưới chọn

<!-- comet-task-ref:689ac547-8d1f-4a7d-b0a6-318c6f1447f0 -->

**Files:** `components/chart-type-picker/reportOptions.ts`, `components/chart-type-picker/index.tsx` (kiểu), `pages/index.tsx`.

**Produces:**
```ts
TRAINING_REPORT_OPTION_VALUE = 'training-report'
type ReportOptionValue = typeof ORG_REPORT_OPTION_VALUE | typeof TRAINING_REPORT_OPTION_VALUE
type PickerValue = ChartType | ReportOptionValue
REPORT_OPTION_ROUTE: Record<ReportOptionValue, string>
function useReportOptions(): IPickerOption[]       // Org nếu VIEW_ORG_*; Training ngay sau nếu VIEW_TRAINING_*; superadmin qua sẵn
isReportOption(v): v is ReportOptionValue
```
- `pages/index.tsx` thay khối `permissionReport` bằng `useReportOptions()` và `navigate(REPORT_OPTION_ROUTE[value])`.

**Kiểm:** `wc -l pages/index.tsx` < 300; scenario "Chỉ có quyền Training Report", "Có cả hai quyền" (phần lưới); "Thẻ SIS không đổi".

**Commit:** `feat(dashboard): training report picker card`.

## Task 12.2: Route Training

<!-- comet-task-ref:14b8852b-2fbb-4950-a957-60e078800d4b -->

**Files:** `report/constants/routes.ts`, `features/dashboard/src/routes.tsx`, `features/dashboard/src/index.ts` (`pageLink`: `TRAINING_REPORT_OVERVIEW`, `_COURSE`, `_CLASS`, `_TEST`, `_QUESTIONS`).

**Produces:** `TRAINING_REPORT_ROUTES`, `CourseTabKey`, bốn helper đường dẫn (khối Route).

- Năm route bọc `withAuthComponents` + `PermissionRoute permissions={[VIEW_TRAINING_ALL, VIEW_TRAINING_BRANCH]}` như route Org. Trang tạm: một component `TrainingPlaceholderPage` nhỏ trong `routes.tsx` cho các route chưa có trang (15, 16, 17, 19, 21 thay dần).

**Kiểm:** tài khoản không có quyền Training mở thẳng năm URL thấy `PageAccessDenied`, tab Network không có `/reports/*`.

**Commit:** `feat(dashboard): training report routes`.

## Task 12.3: Menu Dashboard cho quyền Training

<!-- comet-task-ref:4342413c-70c2-4caa-bdc1-928a3f3f7111 -->

**Files:** `apps/ops-fe/src/constants/sidebar.ts`, `libs/hooks/src/permission/useMenuData.tsx`.

- Thêm `allowRenderViewTrainingReportAll/Branch` và hai điều kiện vào `case ID_SIDE_BAR.DASHBOARD`. `active` của mục con giữ `startsWith(PageLink.DASHBOARD)` (sáng ở mọi route Training và `/schedules`; 25.2 loại `/audit-log`).

**Kiểm:** tài khoản chỉ có `gr_view_training_report_branch` thấy menu Dashboard, mục sáng ở năm route Training; RF5: điền bảng tổ hợp quyền cho cột picker, menu, route Org, route Training.

**Commit:** `feat(dashboard): sidebar entry for training report permission`.

## Task 13.1: Tách `AddRole`

<!-- comet-task-ref:8718b014-b3c4-47f4-882d-f105b71adc83 -->

**Files:** `features/role/src/components/roles/add-role/AddRole.tsx`, tạo `RolePermissionGroups.tsx`, `useRolePermissionCatalog.ts`.

**Produces:**
```ts
function useRolePermissionCatalog(args: { open: boolean; roleData?: Role; setValue: UseFormSetValue<FormData> }):
  { permissionData: [string, Permission[]][]; reload(): Promise<void>; reportKeysOfRole: string[] }
  // lọc 4 key của TITLE_DASHBOARD_REPORT_GR TRƯỚC khi đánh index nhóm; bỏ nhóm rỗng sau lọc;
  // reportKeysOfRole = key báo cáo đang có trên role (13.4 dùng)
<RolePermissionGroups> { groups: [string, Permission[]][]; startIndex: number; control; formGroups: string[][] | undefined; setValue }
```
- Không đổi hành vi: thứ tự nhóm, chọn cả nhóm, `defaultActiveKey`, payload `permissions: string[]`, `notifySaveError`.

**Kiểm:** `wc -l AddRole.tsx` < 300; tạo và sửa một vai không có quyền báo cáo, payload ở tab Network giống hệt trước khi tách (dán hai payload vào báo cáo); typecheck.

**Commit:** `refactor(role): split AddRole permission catalog and groups`.

## Task 13.2: Cặp quyền và hàm chuyển đổi

<!-- comet-task-ref:f123b4cf-de7f-418d-8bda-b433ae571a99 -->

**Files:** `libs/core/src/constants/permission.ts`, tạo `features/role/src/utils/dashboardReportPermissions.ts`, `features/role/src/constants/dashboardReportLabels.ts`.

**Produces:**
```ts
DASHBOARD_REPORT_PERMISSION_PAIRS: Record<'ORGANIZATION' | 'TRAINING', { all: string; branch: string }>
type ReportScope = 'ALL' | 'BRANCH'
interface ReportRow { enabled: boolean; scope?: ReportScope }
type ReportRows = Record<'ORGANIZATION' | 'TRAINING', ReportRow>
function toReportRows(keys: string[]): ReportRows        // có cả _all và _branch → ALL (BR3.4)
function toReportKeys(rows: ReportRows): string[]        // mỗi hàng bật đúng một key; hàng tắt không key
DASHBOARD_REPORT_LABELS = { section, orgRow, trainingRow, dataScope, entireCompany, myBranches, scopeTooltip, saveBlocked, scopeRequired }
```

**Kiểm:** `checks/role-report.check.ts` (bundle `dashboardReportPermissions.ts`): `_all`+`_branch` → ALL và lưu lại chỉ `_all`; hàng tắt không key; mỗi hàng bật đúng một key; vòng `toReportKeys(toReportRows(x))` ổn định.

**Commit:** `feat(role): dashboard report permission mapping`.

## Task 13.3: Nguồn quyền báo cáo của vai

<!-- comet-task-ref:e7398dfc-fd4e-4a03-bed9-9b1a398c3bc6 -->

**Files:** `api-service.interface.ts`, `DashboardReportAPI.ts`, `DashboardReportMockAPI.ts`, tạo `report/mock/audit/store.ts`, export qua `report/mock/index.ts`.

**Produces:** ba method form vai (khối API, đều trả `Promise`).
```ts
// report/mock/audit/store.ts — 25.1 đổi kiểu sang IAuditLogRow
type MockAuditEntry = { id; created_at: string; actor: { id; full_name: string } | null; action: string; dashboard_type: string | null; target: unknown }
function appendAuditEntry(e: Omit<MockAuditEntry, 'id' | 'created_at'>): void
function listAuditEntries(): MockAuditEntry[]          // mới nhất trước
// mock quyền vai: Map<roleCode, string[]> trong biến module của DashboardReportMockAPI (hoặc mock/roleReport.ts)
```
- Thật: `getRoleReportPermissions` lọc 4 key từ `role.permissions` (string hoặc `{key}`); `roleReportPayloadKeys` trả nguyên; `saveRoleReportPermissions` không làm gì.
- Giả: đọc/ghi theo mã vai; `roleReportPayloadKeys` trả `[]`; lưu ghi `GRANT`/`REVOKE`/`CHANGE_SCOPE` theo chênh lệch từng loại (actor là người xem giả, target `{kind:'ROLE', role_name, before_scope, after_scope}`).

**Kiểm:** typecheck; scenario "Lưu rồi mở lại form" kiểm sau 13.4.

**Commit:** `feat(dashboard): role report permission source`.

## Task 13.4: Khối Dashboard trên form vai

<!-- comet-task-ref:01c569d8-8f46-482f-ba03-c31e29db32cd -->

**Files:** tạo `DashboardReportPermissionSection.tsx`; sửa `AddRole.tsx`.

**Consumes:** 13.1–13.3. **Produces:**
```ts
<DashboardReportPermissionSection> { control: Control<FormData>; locked: boolean }    // locked = superadmin
// FormData thêm: report: ReportRows
// zod: report.superRefine → message DASHBOARD_REPORT_LABELS.scopeRequired khi hàng bật thiếu scope
```
- Khối `Collapse` đầu cột trái; mỗi hàng `HookFormSwitch` + (khi bật) `HookFormRadioGroup` Entire company / My branches không chọn sẵn + `InfoTooltip`; tắt thì ẩn radio và xoá `scope`.
- Nút Save mờ (`disabled` của `CreateEditLayout`) khi còn hàng bật thiếu scope, bọc tooltip "Select a data scope for this permission." qua `customPrimaryButton` (`Tooltip` + `ButtonPrimary`).
- Vai `superadmin` (`roleData.code === CODE_ADMIN.SUPER_ADMIN`): hai hàng bật, Entire company, khoá; không gửi key.
- `onSubmit`: `permissions = [...mappedArray, ...(locked ? [] : await DashboardReportAPI.roleReportPayloadKeys(toReportKeys(report)))]`; lưu thành công gọi `saveRoleReportPermissions(code, name, before, after)` rồi mới đóng; lỗi giữ form (`notifySaveError`).
- Mở form: `report = toReportRows(await getRoleReportPermissions(roleData))`.

**Kiểm:** cờ mock bật: scenario hiển thị, khoá `superadmin`, Save mờ + tooltip, "Lưu rồi mở lại form"; cờ tắt: "Gán một loại kèm phạm vi" và "Đổi phạm vi và gỡ quyền" bằng payload tab Network (đúng key `_all`/`_branch`, các permission khác không đổi); "Backend từ chối hai phạm vi" ghi "kiểm khi nối API"; `wc -l AddRole.tsx` < 300.

**Commit:** `feat(role): dashboard report permissions on role form`.

## Task 14.1: `TrainingDrillDrawer` (trạng thái)

<!-- comet-task-ref:8295d289-7da7-4053-8ced-ebddf451f84d -->

**Files:** tạo `training/TrainingDrillDrawer.tsx`, `constants/labels.training.ts` (phần drawer), `constants/trainingMetrics.ts` (khai `TRAINING_STATUS_FILTER_OPTIONS`).

**Produces:**
```ts
<TrainingDrillDrawer> { params: DrillParams; filters: ReportFilters; showCourse: boolean; contextName: string; onChange(p: DrillParams): void; onClose(): void }
// fetch: getTrainingDrilldown({ ...filters, ...page, metric: params.drill, course_id: params.course, class_id: params.class, group_id: params.group })
// queryKey: reportKeys.tableTrainingDrill(params, filters)
```
- Bộ lọc chọn một All + bốn trạng thái mở sẵn ở loại đã bấm; không có khi `BEHIND`. Đổi lọc gọi `onChange({...params, drill})` (giữ trên URL).
- Cột Full name (`ProfileLink`), Group, Course (khi `showCourse`), Class, Status (`StatusBadge` + badge Behind schedule khi `behind`), Progress (`renderRateBar`), Due date ("No due date").
- Tiêu đề `"<contextName> · <Metric>: <drill_n>"`; `context` cho dòng rows = `contextName`.

**Kiểm:** typecheck, lint; scenario "Bộ lọc chọn một trong drawer", "Tải lại khi đang mở drawer" kiểm ở 15.1/16.3.

**Commit:** `feat(dashboard): training status drill drawer`.

## Task 14.2: `TestDrillDrawer`, `SectionDrillDrawer`, `TrainingDrillHost`

<!-- comet-task-ref:15189c97-a4e2-46df-ab62-6cfd3516edc9 -->

**Files:** tạo `training/TestDrillDrawer.tsx`, `SectionDrillDrawer.tsx`, `TrainingDrillHost.tsx`.

**Produces:**
```ts
<TrainingDrillHost> { courseId?: string; quizId?: string; filters: ReportFilters; showCourse?: boolean; names: DrillNameResolver }
type DrillNameResolver = { course?(id): string; class?(id): string; group?(id): string; test?(id): string; section?(id): string; question?(id): string }
// đọc drillParams từ useReportFilters(TRAINING drillValues); type → drawer; 22.2 thêm 'question'
TRAINING_DRILL_VALUES: Record<DrillType, readonly string[]>   // status: DashboardTrainingDrilldownMetric; test: ['ALL', ...TestStudentGroup];
                                                              // section: DashboardSectionMetric; question: ['ALL', ...DashboardQuestionResult]
```
- Test: bộ lọc All/Not attempted/Done/Pending grading; không bộ lọc khi có `bucket`; `ALL` không gửi `group`; cột Full name, Group, Class, Test status, Score, Result, Attempts.
- Section: bộ lọc theo `DashboardSectionMetric` (All, Completed, In progress, Not started); không bộ lọc với `STOPPED`, `NOT_STARTED_COURSE`, `ALL_SECTIONS_DONE`; `ALL` gửi `metric=ALL`.

**Kiểm:** typecheck; scenario "Đi sâu theo bài kiểm tra", "Đi sâu theo phần" kiểm ở 19.1, 20.1.

**Commit:** `feat(dashboard): test and section drill drawers`.

## Task 15.1: Màn gộp mọi khoá: khối chỉ số

<!-- comet-task-ref:b4a16f80-8881-4a32-a952-c02778fc40d5 -->

**Files:** tạo `training/TrainingOverviewPage.tsx`; `trainingMetrics.ts` (`TRAINING_METRICS: MetricDef<keyof ITrainingMetrics, DashboardTrainingDrilldownMetric>[]`, `COURSE_METRICS`); `routes.tsx` (thay placeholder OVERVIEW).

- `ReportShell` breadcrumb Dashboard / Training Report; `ReportFilterBar dashboardType=TRAINING` đủ 5 ô (`FILTER_SETS.full`); `useReportFilters({ drillValues: TRAINING_DRILL_VALUES })`.
- Khối: `MetricGrid` (Courses, Classes, Learners, Assigned enrollments, Enrollment completion rate, Average progress, Test pass rate có tooltip BR11.1) + `StatusBlock`; bấm trạng thái, Behind mở `TrainingDrillHost` với `showCourse` (không `drill_course`; `drill_n` = con số).
- Trạng thái theo `ReportBlock` (rỗng, lỗi, `NO_MANAGED_BRANCH` qua shell).

**Kiểm:** scenario "Khối chỉ số của màn gộp mọi khoá", "Đi sâu từ màn gộp", "Gộp tỷ lệ của nhiều khoá", "Tải lại khi đang mở drawer", "Bộ lọc chọn một trong drawer"; `__mock_scope=branch`; `__mock_state=no_branch|filtered_out|no_data|error`.

**Commit:** `feat(dashboard): training overview metrics`.

## Task 15.2: Bảng theo nhóm của màn gộp

<!-- comet-task-ref:8f9fbc03-891e-4344-8886-f424eee49dfc -->

**Files:** tạo `training/TrainingGroupTable.tsx`.

**Produces:** `<TrainingGroupTable> { filters; onDrill(p: DrillParams): void; renderGroupName?: (row) => ReactNode }` (18.1 truyền link chéo).
- Cột theo spec, sort server mặc định `name ASC`, `useTablePaging`, ghi chú đếm theo lượt; số trạng thái > 0 mở drawer với `drill_group`.

**Kiểm:** scenario "Đếm theo lượt", "Phạm vi nhánh chỉ có nhóm quản lý".

**Commit:** `feat(dashboard): training overview group table`.

## Task 15.3: Danh sách khoá của màn gộp

<!-- comet-task-ref:29aa14c6-e760-442a-8ce1-44e25e4608fb -->

**Files:** tạo `training/TrainingCourseTable.tsx`, `training/trainingCourseColumns.tsx`.

**Produces:** `getTrainingCourseColumns(ctx: { onOpenCourse(id): void; onDrill(p): void; sortOrder(k): SortOrder }): ColumnsType<ITrainingCourseRow>`.
- 9 cột; Test pass rate sắp được, `null` → "No data"; `BaseTextField` "Search by course name" debounce 300ms về trang 1 (chỉ danh sách); Overdue, Behind > 0 mở drawer với `drill_course`.
- Bấm tên khoá: `navigate(trainingCoursePath(id, carrySearch(search, { drop: [...DROP_ON_ENTER.course, ...NAV_ONLY_KEYS] })))`.

**Kiểm:** scenario "Danh sách khoá của màn gộp", "Bộ lọc và ô tìm ở màn gộp", "Sắp theo tỷ lệ đạt", "Mở một khoá từ màn gộp đang lọc khoá".

**Commit:** `feat(dashboard): training course list`.

## Task 16.1: Chi tiết khoá: đầu màn và khối chỉ số

<!-- comet-task-ref:00f84717-2e9b-4a86-8a7f-cfe76376d09a -->

**Files:** tạo `training/course/CourseDetailPage.tsx`; `routes.tsx`; `labels.training.ts` (câu 404 theo đối tượng).

- `useReportFilters({ allowed: FILTER_SETS.course, drillValues: TRAINING_DRILL_VALUES })`; `ReportFilterBar fields={FIELDS_OF.course} courseId={courseId}`.
- Đầu màn tên khoá, danh mục; `MetricGrid` + `COURSE_METRICS` + `StatusBlock` (đếm theo học viên); trạng thái mở drawer `drill_course=courseId`.
- `ReportBlock notFoundText="This course doesn't exist or has been removed."` (TODO(copy)); 403 dùng câu shell.

**Kiểm:** scenario "Khối chỉ số của chi tiết một khoá", "Ô Class ở chi tiết khoá"; `__mock_state=out_of_scope|not_found`; `/courses/khong-ton-tai`.

**Commit:** `feat(dashboard): course detail metrics`.

## Task 16.2: `COURSE_TABS`

<!-- comet-task-ref:24f6154e-21d9-4e29-9f47-4a2ae16990d8 -->

**Files:** tạo `training/course/courseTabs.tsx`; sửa `CourseDetailPage.tsx`.

**Produces:**
```ts
interface CourseTabContext { courseId: string; filters: ReportFilters; search: string; openDrill(p: DrillParams): void; canViewOrg: boolean }
interface CourseTabDef { key: CourseTabKey; label: string; render(ctx: CourseTabContext): ReactNode }
const COURSE_TABS: CourseTabDef[]                                  // 16: classes, groups; 19.1 thêm tests; 20.1 thêm sections
const COURSE_TAB_API: Record<CourseTabKey, DashboardCourseTab>
function resolveCourseTab(raw: string | null): CourseTabKey        // sai → 'classes'
```
- `BaseTabs` (không antd `Tabs`), `setTab` trên URL; chỉ render tab đang mở (query của tab khác không chạy); khối chỉ số không tải lại khi đổi tab (khoá query không chứa `tab`).

**Kiểm:** scenario "Đổi tab", "Giá trị tab không hợp lệ" (tab Network khi đổi tab: chỉ một request của bảng).

**Commit:** `feat(dashboard): course detail tabs`.

## Task 16.3: Bảng By class và By group

<!-- comet-task-ref:182247b5-63da-4e36-8ac2-0c05b220fd33 -->

**Files:** tạo `training/course/CourseClassTable.tsx`, `CourseGroupTable.tsx`, `courseColumns.tsx`.

**Produces:** `getCourseClassColumns(ctx)`, `getCourseGroupColumns(ctx)` (dùng chung phần cột đếm và tỷ lệ); `<CourseGroupTable renderGroupName?>` cho 18.1.
- By class: mặc định `name ASC`; đếm > 0 mở drawer `drill_class`; tên lớp → `trainingClassPath(courseId, classId, carrySearch(search, { drop: [...DROP_ON_ENTER.class, ...NAV_ONLY_KEYS] }))`.
- By group: ghi chú PRD; đếm mở drawer `drill_group`.

**Kiểm:** scenario "Bảng theo lớp của khoá", "Bảng theo nhóm của khoá", "Đi sâu từ một lớp", "Đóng drawer giữ tab".

**Commit:** `feat(dashboard): course class and group tables`.

## Task 17.1: `AssessmentCell`

<!-- comet-task-ref:6f85e926-60ac-4e10-a0ff-390eb4521f28 -->

**Files:** tạo `training/class/AssessmentCell.tsx`.

**Produces:** `<AssessmentCell cell={IAssessmentCell} />`: `SCORED` → điểm + `StatusBadge` Passed/Failed/N/A; `NOT_ATTEMPTED` → "Not attempted"; `PENDING_GRADING` → "Pending grading"; điểm 0 hiện "0". Không bao giờ hiện 0 thay chưa làm.

**Kiểm:** scenario "Biên của ngưỡng", "Chưa làm, chờ chấm và điểm 0" trên lớp mock có đủ tình huống (ghi URL lớp trong báo cáo).

**Commit:** `feat(dashboard): assessment cell`.

## Task 17.2: Chi tiết lớp

<!-- comet-task-ref:dd92bf7b-81b9-457e-b727-98ee4462453f -->

**Files:** tạo `training/class/ClassDetailPage.tsx`, `classColumns.tsx`; `routes.tsx`.

**Produces:** `getClassColumns(tests: IClassTestCol[], dateFiltered: boolean): ColumnsType<IClassLearnerRow>`.
- Breadcrumb Dashboard / Training Report / <Course> (→ `trainingCoursePath(courseId, carry, 'classes')`, về đúng tab) / <Class>.
- `ReportFilterBar fields={FIELDS_OF.class}`; khối chỉ có Test pass rate; danh sách mặc định theo họ tên, phân trang, `ProfileLink`, mỗi bài một cột (chỉ `TestKind`, không Quiz trong Video/Case Study) có `InfoTooltip` ngưỡng ở tiêu đề.
- `classDetail.course.id !== :courseId` hoặc 404 → "This class doesn't exist or has been removed.".

**Kiểm:** scenario "Chi tiết một lớp", "Tỷ lệ của lớp", "Lớp không tồn tại", ba scenario "Tỷ lệ đạt chỉ tính kết quả hợp lệ" (66.7%, 69.2%, 50.0%) trên màn; "Quiz trong Activity", "Tooltip ngưỡng đạt".

**Commit:** `feat(dashboard): class detail`.

## Task 18.1: Liên kết chéo từ Training

<!-- comet-task-ref:87b9fd62-7da3-4517-8e9c-eef0b493d63d -->

**Files:** tạo `report/utils/crossLinks.ts`; sửa `CourseDetailPage.tsx`, `TrainingOverviewPage.tsx` (truyền `renderGroupName`), `CourseGroupTable.tsx`.

**Produces:**
```ts
function orgOverviewFromCourse(search: string, courseId: string): string        // ORG_REPORT_ROUTES.OVERVIEW + carrySearch(drop NAV_ONLY_KEYS, set course_ids)
function orgGroupFromTraining(search: string, groupId: string): string          // orgGroupPath(id, carrySearch(drop NAV_ONLY_KEYS + group_ids))
function trainingCourseFromOrg(search: string, courseId: string, groupId?: string): string   // trainingCoursePath(id, carry drop NAV_ONLY_KEYS + course filters, set group_ids)
function useCanViewReport(type: DashboardType): boolean                         // useHasPermission của loại đích, superadmin qua
```
- Hiện khi cờ phản hồi (`can_view_organization_report` ở chi tiết khoá) **và** quyền profile loại đích; màn gộp chỉ dùng quyền profile. Không đủ thì tên nhóm là chữ thường.

**Kiểm:** scenario "Từ khoá sang Organization Report", "Thiếu quyền loại đích"; `__mock_cross=off` không có liên kết; RF2: bảng 6 cặp URL nguồn → đích và nút Back.

**Commit:** `feat(dashboard): links from training report to organization report`.

## Task 18.2: Liên kết chéo từ Organization Report

<!-- comet-task-ref:fee95dad-1562-41f6-a0b8-fcd73d1a92d0 -->

**Files:** `organization/OrgGroupPage.tsx`, `organization/GroupCoursesTable.tsx`.

- Chi tiết nhóm: liên kết "Courses and classes in Training Report" (TODO(copy)) tới màn gộp Training với `group_ids=<nhóm>` khi `detail.can_view_training_report` và quyền Training; tên khoá ở `GroupCoursesTable` → `trainingCourseFromOrg(search, courseId, groupId)`. Bỏ comment "chưa có link sang Training Report".

**Kiểm:** scenario "Liên kết sang Training Report" của `organization-report`; người chỉ có quyền Org không thấy liên kết; RF1: chi tiết nhóm vẫn đủ khối.

**Commit:** `feat(dashboard): links from organization report to training report`.

## Task 19.1: Tab By test

<!-- comet-task-ref:2a5c4e79-cbd8-4fc9-a18d-e2bd93f70bb5 -->

**Files:** tạo `training/course/CourseTestTable.tsx`; sửa `courseTabs.tsx` (thêm phần tử `tests`), `TrainingDrillHost` dùng ở `CourseDetailPage` đã có.

- Cột Test, Type ("Manual grading", "Not graded" khi có tự luận không chấm), Not attempted, Done, Pending grading, Average/Highest/Lowest score ("N/A" khi không chấm điểm, "No data" khi chưa có), Pass rate, Average attempts (`decimal`), View details; ghi chú Quiz trong Video và Case Study; sort server, phân trang.
- Ba số > 0 mở drawer `drill_type=test`, `drill_quiz`, `drill`=nhóm; tên bài và View details → `trainingTestPath(courseId, quizId, carrySearch(search, { drop: NAV_ONLY_KEYS }))`.
- Cột hành động có chỗ cho liên kết "View by question" (21.1 thêm).

**Kiểm:** scenario "Bảng theo bài kiểm tra", "Ba nhóm học viên của một bài", "Điểm, tỷ lệ đạt và số lần làm của một bài", "Lọc ngày ghi danh giữ mọi bài và mọi phần" (By test).

**Commit:** `feat(dashboard): course tests tab`.

## Task 19.2: `ScoreDistribution`

<!-- comet-task-ref:b7946d53-f369-4061-9e4f-41e3daa64903 -->

**Files:** tạo `training/test/ScoreDistribution.tsx`.

**Produces:** `<ScoreDistribution> { test: ITrainingTestRow; onBucket(bucket: number, n: number): void }`.
- `BarChart` `recharts`, 10 cột `0-10%`…`90-100%`, `fill="var(--bs-primary)"`, `onClick` cột; dưới là hàng 10 số dùng `drillProps` (số 0 không bấm); "N/A" khi `!scored`, "No data" khi tổng 0.

**Kiểm:** scenario "Phân bố điểm của một bài"; hook design-system không báo; Tab tới một số rồi Enter mở drawer.

**Commit:** `feat(dashboard): score distribution chart`.

## Task 19.3: Màn chi tiết bài

<!-- comet-task-ref:f12a8e31-b869-481d-a9ae-c11f2336d34f -->

**Files:** tạo `training/test/TestDetailPage.tsx`, `TestHeader.tsx`, `TestStudentTable.tsx`, `testBlocks.tsx`; `routes.tsx`.

**Produces:**
```ts
<TestHeader> { test: ITrainingTestRow }                         // tên, loại, loại câu, Manual grading, Max score N / Not scored, Pass mark N% / No pass mark; 21.1 dùng lại
const TEST_RESULT_METRICS: MetricDef<keyof ITrainingTestRow>[]
interface TestBlockCtx { courseId; quizId: string; filters; test: ITrainingTestRow; openDrill(p: DrillParams): void; search: string }
const TEST_DETAIL_BLOCKS: { key: string; render(ctx: TestBlockCtx): ReactNode }[]   // result, distribution, students
```
- Breadcrumb tới khoá về `tab=tests`; `ReportFilterBar fields={FIELDS_OF.course} courseId`; `TestStudentTable` có bộ lọc `test_status` (`setTestStatus`) All/Not attempted/Done/Pending grading; Result trống khi chưa có điểm cuối.
- `detail.course_id !== :courseId` hoặc 404 → "This test doesn't exist or has been removed.".

**Kiểm:** scenario "Màn chi tiết một bài", "Danh sách học viên của một bài", "Bài không mở được", "Quay lại từ chi tiết bài"; `__mock_state=not_found|out_of_scope|error`; `__mock_scope=branch`.

**Commit:** `feat(dashboard): test detail page`.

## Task 20.1: Tab By section

<!-- comet-task-ref:e886436c-b68f-4c51-a874-c2bd820e82b9 -->

**Files:** tạo `training/course/CourseSectionTable.tsx`; `courseTabs.tsx` thêm `sections`.

- Không sort, không trang; hai dòng cuối "Course not started", "All sections done" chỉ có Stopped here; ghi chú PRD; đếm và Stopped here > 0 mở drawer `drill_type=section` (`drill_section`, `drill`); "This course has no sections." (TODO(copy)) khi rỗng; tab luôn hiện (lệch D14 có chủ ý).

**Kiểm:** scenario "Bảng theo phần của khoá", "Điểm dừng và hai dòng cuối của bảng theo phần", "Khoá không có phần", "Lọc ngày ở By section", "Đi sâu theo phần"; "Thứ tự tab" (bốn tab).

**Commit:** `feat(dashboard): course sections tab`.

## Task 21.1: Màn theo câu hỏi: khung và lối vào

<!-- comet-task-ref:9e5b7b3f-9f9b-4d61-81fe-b7ac61d4d952 -->

**Files:** tạo `training/questions/TestQuestionsPage.tsx`, `QuestionReportBlock.tsx` (khung; 22.1 ghép bảng chủ đề); `routes.tsx`; `CourseTestTable.tsx` và `testBlocks.tsx` (liên kết "View by question" → `trainingQuestionsPath(courseId, quizId, carrySearch(search, { drop: NAV_ONLY_KEYS }))`).

- Breadcrumb `… / <Course> / <Test> / View by question`; `TestHeader` (dữ liệu từ `useTestDetail`); `ReportFilterBar fields={FIELDS_OF.course} courseId`; `ReportBlock` với câu không tìm thấy bài.

**Kiểm:** scenario "Lối vào bảng theo câu hỏi", "Quyền và bộ lọc của màn theo câu hỏi", "Bài không mở được ở bảng theo câu hỏi"; `__mock_state=out_of_scope|no_branch|error`.

**Commit:** `feat(dashboard): view by question page`.

## Task 21.2: `QuestionTable`

<!-- comet-task-ref:70695aba-c926-4aaa-bcf6-49d3fb0c0821 -->

**Files:** tạo `training/questions/QuestionTable.tsx`, `questionCells.tsx`.

**Produces:**
```ts
renderQuestionCell(row, onOpen?: () => void): ReactNode          // rút gọn + Tooltip; ghi chú câu đã sửa (is_edited)
renderCorrectRateCell(row): ReactNode                            // RateBar; tự luận "Avg x / max" + "Pending grading n"; "Not graded"
<QuestionTable> { courseId; quizId; filters; onDrill(p: DrillParams): void; expandable?: TableProps['expandable'] }
```
- `Table` `isSetSearchParams={false}` + `useTablePaging` (mặc định không sort = thứ tự bài); chỉ Correct rate sắp được; Topic nối tên hoặc "No topic"; Correct/Incorrect "N/A" với tự luận; `InfoTooltip` cột theo spec (TODO(copy)).

**Kiểm:** scenario "Bảng theo câu hỏi", "Sắp xếp và cách hiện của bảng theo câu hỏi", "Lần được tính và tỷ lệ đúng", "Câu tự luận ở bảng theo câu hỏi", "Câu đã sửa và lọc ngày ở bảng theo câu hỏi" trên bài AC20.

**Commit:** `feat(dashboard): question table`.

## Task 21.3: `AnswerDistribution`

<!-- comet-task-ref:b4726471-4aed-4df9-8a47-85d4603850ce -->

**Files:** tạo `training/questions/AnswerDistribution.tsx`; sửa `QuestionReportBlock.tsx` (truyền `expandable`).

**Produces:** `<AnswerDistribution> { row: IQuestionReportRow; onDrillAnswer(answerId: string | 'blank', n: number): void }`.
- `expandable.rowExpandable` chỉ `TRUE_FALSE|SINGLE_CHOICE|MULTIPLE_CHOICE`; `expandedRowKeys` cục bộ; mỗi đáp án một dòng: nhãn, `StatusBadge` đúng, antd `Progress` (không hex), số là nút `drillProps` kể cả 0; dòng Blank; chú thích Nhiều lựa chọn.

**Kiểm:** scenario "Phân bố của C1", "Câu không có phân bố"; bấm được bằng phím.

**Commit:** `feat(dashboard): answer distribution`.

## Task 22.1: `TopicTable`

<!-- comet-task-ref:49ea57c0-91a5-4a29-b2fb-6e7a050cce4f -->

**Files:** tạo `training/questions/TopicTable.tsx`; sửa `QuestionReportBlock.tsx`.

- Dữ liệu từ `topics[]` của phản hồi (giữ bản của trang đầu qua `useMemo` theo bộ lọc, không theo trang); không phân trang; "No topic" cuối; ghi chú.

**Kiểm:** scenario "Câu thuộc hai chủ đề", "Câu tự luận không vào bảng chủ đề", "Thứ tự chủ đề"; đổi trang bảng câu thì bảng chủ đề không đổi.

**Commit:** `feat(dashboard): topic table`.

## Task 22.2: Drawer câu hỏi

<!-- comet-task-ref:4d1b2264-0f5f-4701-8214-06265684e070 -->

**Files:** tạo `training/QuestionDrillDrawer.tsx`; sửa `TrainingDrillHost.tsx`, `QuestionTable.tsx`, `AnswerDistribution` (nối `onDrill`).

- `drill_type=question`, `drill_question`, `drill` (`ALL` hoặc kết quả hợp loại câu), `drill_answer` (`<answer_id>`|`blank`), `drill_n`. Bộ lọc Result theo loại câu (trắc nghiệm: All/Correct/Incorrect/Blank; tự luận: All/Graded/Pending grading/Blank hoặc Not graded); không bộ lọc khi `drill_answer`.
- Gửi: `ALL` bỏ cả ba; `drill_answer=blank` → `blank_only=true`; khác → `answer_id`.
- Tiêu đề theo câu và lựa chọn; cột Full name, Group, Class, Selected answer (`renderSelectedAnswer`), Result (`StatusBadge`).
- Nối từ nội dung câu, Learners with this question, Correct, Incorrect, Blank, Pending grading (số 0 không bấm) và từ `AnswerDistribution` (0 vẫn bấm, drawer hiện câu rỗng `FILTERED_OUT`).

**Kiểm:** scenario "Đi sâu từ một câu", "Đi sâu từ một đáp án", "Drawer học viên của câu hỏi", "Đáp án đã chọn trong drawer", "Kết quả trong drawer", "Quản lý phạm vi nhánh".

**Commit:** `feat(dashboard): question drill drawer`.

## Task 23.1: Kiểu và method xuất

<!-- comet-task-ref:d85c1cc5-9ce8-471e-a9ba-f133e28978f2 -->

**Files:** tạo `libs/core/src/types/dashboard/export.ts`; `index.ts`, `api-service.interface.ts`, `DashboardReportAPI.ts` (`fetcher('reports/export-data', { params, signal, ...REQ })`), stub mock.

**Produces:** `DashboardExportScreen`, `IExportQuery`, `IExportData`, `getExportData(q, signal?)` (khối Xuất). Tham số ngoài DTO đánh `TODO(be-contract)` câu 11.

**Kiểm:** typecheck.

**Commit:** `feat(dashboard): export data contract`.

## Task 23.2: Mock `export-data`

<!-- comet-task-ref:93e51f74-7752-4923-a505-12bd3f012a9a -->

**Files:** tạo `report/mock/export/exportData.ts`, `labelsVi.ts`, `apps/ops-fe/src/apis/dashboard-report/DashboardReportExportMock.ts`; `state.ts` (`__mock_export=error|too_large|slow`).

**Produces:** `function buildMockExport(q: IExportQuery, scope, viewerName: string): IExportData` — mỗi `screen` gọi lại đúng hàm tổng hợp của màn với `page_size` không giới hạn rồi đổi sang tên cột, giá trị tiếng Việt bằng `labelsVi.ts` ("Chưa làm", "Chờ chấm", "Không có dữ liệu", số nguyên giữ nguyên).
- Header: thời điểm cập nhật, đối tượng, bộ lọc đã áp (tên, không id), người xuất; khi lọc ngày thêm khoảng, câu ghi chú, số lượt bị loại.
- Giới hạn giả 50.000 dòng (`TODO(Q3)`): vượt → `mockHttpError(422, '422|6500xx')` (`TODO(be-contract)` câu 12); `slow` trễ 8 giây và tôn trọng `signal` (reject `AbortError`).

**Kiểm:** `checks/export.check.ts`: mỗi `sections[]` có số dòng bằng `total` của hàm màn tương ứng với cùng bộ lọc (ít nhất ORG_OVERVIEW, ORG_GROUP_DETAIL, TRAINING_COURSE_DETAIL tab classes, TRAINING_CLASS_DETAIL, TRAINING_QUESTION_STUDENTS); ô đặc biệt ra đúng chữ tiếng Việt.

**Commit:** `feat(dashboard): export data mock`.

## Task 23.3: Dựng file, màn chờ, nút

<!-- comet-task-ref:422a8a3e-2b2f-40bd-b583-6e8c676b37bf -->

**Files:** tạo `report/export/workbook.ts`, `useExport.ts`, `ExportWaitModal.tsx`, `ExportButton.tsx`, `exportScreenLabels.ts`; nhãn trong `labels.ts`.

**Produces:** `buildWorkbook`, `exportFileName`, `useExport`, `ExportButton`, `ExportWaitModal`, `EXPORT_SCREEN_LABEL`, `isExportable` (khối Xuất).

Luồng `useExport.start` (không suy được từ chữ ký):
```
if running return
ctrl = new AbortController(); cancelled = false; running = true (mở modal)
try { data = await getExportData({screen, ...params}, ctrl.signal)
      if cancelled return
      blob = await buildWorkbook(data); if cancelled return
      tải bằng URL.createObjectURL + <a download=exportFileName(type, data.header.as_of)> rồi revokeObjectURL }
catch (e) { if cancelled hoặc AbortError return
            mã 422 vượt giới hạn → toast câu vượt giới hạn; khác → toast "Couldn't export the file. Please try again." }
finally { running = false }
cancel() và cleanup khi unmount: cancelled = true; ctrl.abort(); running = false
```
- `ExportWaitModal`: `BaseModal` `showFooter={false}`, không nút đóng, câu "Preparing data for export. Please wait.", spinner của repo, `ButtonSecondary` Cancel; z-index phủ drawer.
- `ExportButton`: `ButtonSecondary` "Export Excel" trong `Tooltip` câu spec; mờ khi `disabled` hoặc không có `request` hoặc đang chạy.
- `exportFileName` giữ giờ trong chuỗi `as_of` (không đổi múi giờ).

**Kiểm:** scenario "Màn chờ xuất huỷ được", "Tên file xuất", "Lỗi xuất và vượt giới hạn dòng" với `__mock_export`; RF3 (Cancel khi `slow`, đóng drawer khi chờ, bấm hai lần); mở file bằng Excel hoặc LibreOffice thấy phần đầu rồi các bảng; `exceljs` ở chunk riêng (xem `dist` ở 27.4).

**Commit:** `feat(dashboard): excel export button and workbook`.

## Task 23.4: Gắn xuất vào mọi màn, tab và drawer

<!-- comet-task-ref:4e624801-6e0a-4df3-ab30-eb41708d346e -->

**Files:** `shell/ReportShell.tsx` (thay nút disabled bằng `ExportButton`, props `exportRequest`, `exportDisabled`), `drill/DrillDrawer.tsx` (prop `exportRequest`, nút ở dòng `context`), mọi trang Org và Training, mọi drawer.

- Ánh xạ theo design mục 12: tổng quan Org `ORG_OVERVIEW`; chi tiết nhóm `ORG_GROUP_DETAIL` (`id`); drawer Org `ORG_DRILLDOWN` (+`metric`, `group_id`); màn gộp `TRAINING_OVERVIEW` (+`search`); chi tiết khoá `TRAINING_COURSE_DETAIL` (`id`, `tab: COURSE_TAB_API[tab]`); drawer trạng thái `TRAINING_DRILLDOWN` (+`metric`, `course_id?`, `class_id?`, `group_id?`); chi tiết lớp `TRAINING_CLASS_DETAIL`; chi tiết bài `TRAINING_TEST_DETAIL` (+`group` từ `test_status`); drawer bài `TRAINING_TEST_STUDENTS` (+`group` hoặc `score_bucket`); drawer phần `TRAINING_SECTION_STUDENTS` (+`section_id`, `metric`); theo câu hỏi `TRAINING_QUESTIONS`; drawer câu `TRAINING_QUESTION_STUDENTS` (+`result` hoặc `answer_id`, `blank_only`).
- `exportDisabled = !isExportable(query chính, empty_reason, meta)`; drawer tính theo query của drawer.

**Kiểm:** scenario "Nút Export Excel ở mọi màn, tab và drawer", "Xuất ngay theo đúng phần đang xem", "Nội dung file xuất", "Dữ liệu xuất giả nhất quán với màn"; đi lần lượt mọi màn, tab, drawer của Org và Training, mỗi chỗ xuất được một file (bảng kiểm trong báo cáo task); RF1 cho Org.

**Commit:** `feat(dashboard): export on every report screen and drawer`.

## Task 24.1: Kiểu, API, mock, hook lịch gửi

<!-- comet-task-ref:55cbd56f-6e78-4e3e-b041-98c361a4da16 -->

**Files:** tạo `libs/core/src/types/dashboard/schedule.ts`, `report/mock/schedule/store.ts`, `DashboardReportScheduleMock.ts`, `hooks/useScheduleQueries.ts`; sửa interface, class thật, `DashboardReportMockAPI.ts`, `reportKeys.ts` (`schedules(p)`), `state.ts` (`__mock_schedule=save_error`).

**Produces:** kiểu và 4 method (khối Lịch);
```ts
useSchedules(p); useCreateSchedule(); useUpdateSchedule(); useDeleteSchedule()   // mutation → invalidateQueries(reportKeys.schedules base); không lạc quan
```
- Store: 4 lịch mẫu (On, Off, có nhóm lưu trữ, người đặt bị khoá) trong biến module; mock lọc lịch theo các loại có scope `ALL` (theo `__mock_scope`).

**Kiểm:** typecheck; scenario "Lịch vừa lưu còn sau khi chuyển màn" (sau 24.3).

**Commit:** `feat(dashboard): report schedule data layer`.

## Task 24.2: Route và nút đặt lịch

<!-- comet-task-ref:9722c745-ebaf-4d63-a2eb-2a8304b9690c -->

**Files:** `routes.ts` (`SCHEDULE_ROUTES`), `routes.tsx` (`PermissionRoute permissions={[VIEW_ORG_ALL, VIEW_TRAINING_ALL]}`), `index.ts` (`pageLink` `REPORT_SCHEDULES`), tạo `schedule/ScheduleShellActions.tsx`; `ReportShell.tsx` (prop `scheduleType`); `OrgOverviewPage.tsx`, `TrainingOverviewPage.tsx`.

**Produces:** `<ScheduleShellActions type={DashboardType} />`: nút "Schedule report" (mở `ScheduleFormModal` với type điền sẵn, 24.3) và liên kết "Scheduled reports", chỉ khi `getAccess` có `can_manage_schedules` của loại đó.

**Kiểm:** scenario "Quyền đặt và quản lý lịch gửi", "Nút đặt lịch trên màn báo cáo" với `__mock_scope=branch` và tài khoản chỉ `_branch`; RF5 cột `/schedules`, nút Schedule report.

**Commit:** `feat(dashboard): schedule route and entry buttons`.

## Task 24.3: `ScheduleFormModal`

<!-- comet-task-ref:f35b1326-6f13-431d-af86-5309a9b186b2 -->

**Files:** tạo `schedule/ScheduleFormModal.tsx`, `scheduleSchema.ts`, `constants/labels.schedule.ts`.

**Produces:**
```ts
<ScheduleFormModal> { open: boolean; schedule?: IReportSchedule; defaultType?: DashboardType; onClose(): void }
scheduleSchema: z.ZodType<IReportScheduleBody>; weekDayOptions; monthDayOptions
```
- `BaseModal`; `HookFormSelectAntd` Dashboard type (chỉ loại có `can_manage_schedules`), Groups (`mode="multiple"`, nhãn `path` từ `getFilterOptions(field=group)`, không nhóm lưu trữ, tooltip PRD), `HookFormRadioGroup` Frequency (mặc định Weekly), `HookFormSelectAntd` Send day, `HookFormSwitch` Status chỉ khi sửa, hộp Recipients chỉ đọc. Đổi Frequency đặt Send day về mặc định (Monday / 1); ngày 29–31 hiện ghi chú.
- Save mờ + tooltip "Select at least one group." khi chưa có nhóm; lưu lỗi giữ form và toast câu spec; tạo xong `navigate(SCHEDULE_ROUTES.LIST)`.

**Kiểm:** scenario "Form đặt và sửa lịch gửi", "Ngày gửi theo nhịp", "Lưu lịch gửi" (`__mock_schedule=save_error`), "Lịch vừa lưu còn sau khi chuyển màn".

**Commit:** `feat(dashboard): schedule form`.

## Task 24.4: `ScheduleListPage`

<!-- comet-task-ref:726d0838-ed0d-4c41-bdea-fdba7e1e7ba4 -->

**Files:** tạo `schedule/ScheduleListPage.tsx`, `scheduleColumns.tsx`; `routes.tsx`.

- `PageLayouts`, `Table` + `useTablePaging`; cột Dashboard type, Groups (nhóm lưu trữ kèm câu), Frequency, Send day, Created by (người bị khoá vẫn hiện), Status (antd `Switch` `loading` khi đang lưu, đổi sau khi lưu xong, lỗi giữ trạng thái + toast), `BaseActionCellV2` Edit (mở form) / Delete (`ConfirmModal` câu spec); rỗng `TODO(copy)`.

**Kiểm:** scenario "Danh sách lịch gửi", "Bật, tắt và xoá lịch gửi", "Phạm vi toàn công ty ở một loại".

**Commit:** `feat(dashboard): schedule list`.

## Task 25.1: Kiểu, API, mock nhật ký

<!-- comet-task-ref:87617d13-0172-4af4-8c9a-2094e504672e -->

**Files:** tạo `libs/core/src/types/dashboard/audit.ts`, `report/mock/audit/seedAudit.ts`, `hooks/useAuditLogQueries.ts`; sửa `mock/audit/store.ts` (kiểu `IAuditLogRow`), interface, class thật, mock (`getAuditLogs`), `DashboardReportExportMock.ts` (ghi `EXPORT` khi trả dữ liệu, như BEd:431), `DashboardReportScheduleMock.ts` (ghi `SCHEDULE_CREATE|UPDATE|DISABLE|ENABLE|DELETE`), `reportKeys.ts` (`auditLogs(p)`).

**Produces:** `DashboardLogAction`, `IAuditTarget`, `IAuditLogRow`, `getAuditLogs(q: P)`, `useAuditLogs(p)`.
- Seed khoảng 40 dòng trong 12 tháng gần nhất, đủ mười việc, có dòng System (`actor: null`, `SCHEDULE_SEND`), dòng xuất có bộ lọc dài; `__mock_state=no_data|error`.

**Kiểm:** typecheck; `checks/audit.check.ts`: mới nhất trước; đủ mười giá trị Action.

**Commit:** `feat(dashboard): audit log data layer`.

## Task 25.2: Route và menu nhật ký

<!-- comet-task-ref:e719391d-3de2-496f-a491-e7811f749b5e -->

**Files:** `routes.ts` (`AUDIT_LOG_ROUTES`), `routes.tsx`, `index.ts` (`pageLink` `REPORT_AUDIT_LOG`), tạo `audit-log/SuperAdminRoute.tsx`; `useMenuData.tsx`.

**Produces:** `<SuperAdminRoute>{children}</SuperAdminRoute>`: `adminPermission` của `usePermissions`; không phải thì `PageAccessDenied` và không render children (không có request). Bọc thêm `withAuthComponents`.
- Menu: mục con "Activity log" dưới Dashboard, `showMenu: allowRenderOptimized.adminPermission`; `active` của "SIS Operational" = `startsWith(DASHBOARD) && !startsWith(AUDIT_LOG_ROUTES.LIST)`.

**Kiểm:** scenario "Quyền xem nhật ký thao tác" với `superadmin` và tài khoản chỉ có quyền báo cáo; tab Network không có `/reports/audit-logs` khi bị chặn; RF5 cột `/audit-log`, mục Activity log.

**Commit:** `feat(dashboard): audit log route and menu`.

## Task 25.3: `AuditLogPage`

<!-- comet-task-ref:59c033cd-8b44-4944-92b6-aaf5a63ce94a -->

**Files:** tạo `audit-log/AuditLogPage.tsx`, `formatAuditTarget.ts`, `constants/labels.audit.ts`.

**Produces:** `formatAuditTarget(row: IAuditLogRow): { short: string; full: string }` (tiếng Anh, theo `target.kind`; màn xuất qua `EXPORT_SCREEN_LABEL`); `AUDIT_ACTION_LABEL: Record<DashboardLogAction, string>`.
- `PageLayouts` breadcrumb Dashboard / Activity log; `Table` `isSetSearchParams={false}` + `useTablePaging`; cột Time (`format.ts`), User ("System" khi `actor` null), Action, Target (`short` + `Tooltip` `full`); không sort, lọc, tìm; `ReportBlock` lỗi kèm Reload, rỗng "No activity has been logged yet.".

**Kiểm:** các scenario còn lại của `report-audit-log`; lưu quyền vai, xuất một file, xoá một lịch rồi mở nhật ký thấy ba dòng mới ở đầu.

**Commit:** `feat(dashboard): audit log page`.

## Task 26.1: Dữ liệu Points và Activity

<!-- comet-task-ref:c10f5bb0-d9d1-4fc0-8888-5ae0950130bf -->

**Files:** tạo `libs/core/src/types/dashboard/activity.ts`, `report/mock/activity/ledger.ts`, `aggregateActivity.ts`, `report/mock/viewer.ts`, `DashboardReportActivityMock.ts`, `hooks/useActivityQueries.ts`; interface, class thật (BEd:466-468), mock, `reportKeys.ts`, `state.ts` (`__mock_gami=off|points_off|never`).

**Produces:**
```ts
// mock/viewer.ts — 27.6 dùng lại cho Org
function excludeViewer<T extends { id: string }>(people: T[], scope: MockScope): T[]   // branch: bỏ MOCK_VIEWER
// useActivityQueries.ts
function activityFilters(f: ReportFilters, groupId?: string): IActivityQuery          // bỏ course_ids, course_category_ids, class_ids
useOrgActivity(q); useOrgActivityGroups(q, p); useOrgActivityMembers(q, p, onlyActive)
// reportKeys: activity(q), activityGroups(q, p), activityMembers(q, p, onlyActive) — khoá chỉ chứa IActivityQuery
```
- Sổ điểm `{ user_id, occurred_at, points, source: 'CHECK_IN' | 'ACTIVITY_COMPLETED' }`, có dòng 0 điểm; dựng đúng AC21.1–AC21.6; ngày bật lần đầu 01/09/2026; khoảng liền trước cùng số ngày; `change_percent` tính trong mock (Frontend không tính); `TODO(Q14)`.

**Kiểm:** `checks/activity.check.ts`: AC21.1 (100/6/3/30.0%/10.0/0.6), AC21.3, AC21.5 (Minh nhánh: 80, 2, 50.0%), AC21.6; tổng Points danh sách người bằng Total Points; mẫu 0 là `null`.

**Commit:** `feat(dashboard): points and activities data layer`.

## Task 26.2: `ActivityBlock`

<!-- comet-task-ref:8bd4607b-fab6-4c5c-8330-720896734761 -->

**Files:** tạo `activity/ActivityBlock.tsx`, `ActivityCompare.tsx`, `constants/labels.activity.ts`; `constants/metrics.ts` (`ACTIVITY_METRICS`); `OrgOverviewPage.tsx`, `OrgGroupPage.tsx` (gắn cuối).

**Produces:** `<ActivityBlock> { filters: ReportFilters; groupId?: string }`; `<ActivityCompare> { previous: number | null; change: number | null; range: { from; to } }` ("Previous (<từ> to <đến>): <số> · Change: <±x.x%>", 0 → "No data").
- Tiêu đề kèm khoảng hoặc "All time"; năm ô qua `MetricGrid` + `below`; ghi chú theo cờ (`gamification_disabled`, `points_disabled`, `not_enabled_in_range`, cắt ngang ngày bật, `includes_today`), ghi chú bộ lọc luôn hiện; `ReportBlock` riêng nên lỗi khối không làm hỏng khối khác.

**Kiểm:** scenario "Khối Points và Activity", "So với khoảng liền trước", "Bộ lọc áp vào khối Points và Activity", hai requirement ghi chú, "Tenant chưa có dữ liệu Gamification", "Khối Points và Activity tải độc lập"; đổi Course không gọi lại `/organization/activity` (tab Network); RF1.

**Commit:** `feat(dashboard): points and activities block`.

## Task 26.3: Hai danh sách của khối

<!-- comet-task-ref:b267aa3e-7950-452f-8929-008fae4aa977 -->

**Files:** tạo `activity/ActivityGroupTable.tsx`, `ActivityPeopleTable.tsx`; sửa `ActivityBlock.tsx`.

- `BaseTabs` By group / People; `act_view=groups|people`, `act_only=1` trên URL (qua `params` + `setFilters` không được: dùng hàm ghi URL của `useReportFilters`; thêm `setParam(key, value | null)` nếu cần, giữ replace); By group: nhóm con trực tiếp, sort, trang, "This group has no sub-groups."; People: gồm người 0, `ProfileLink`, sort mặc định họ tên; bấm People with Points or Activities đặt `act_view=people&act_only=1`, ghi chú đang lọc + "Show everyone".

**Kiểm:** scenario "Bảng theo nhóm của khối", "Danh sách người của khối", "Lọc người có Points hoặc Activity"; tải lại giữ tab và lọc.

**Commit:** `feat(dashboard): points and activities lists`.

## Task 26.4: Points trong file xuất

<!-- comet-task-ref:2adc36a9-c615-43c2-b717-a70a4b1db2cb -->

**Files:** `report/mock/export/exportData.ts`, `labelsVi.ts`.

- `ORG_OVERVIEW`, `ORG_GROUP_DETAIL` thêm phần Points: khoảng hoặc "Mọi thời gian", năm số, và khi có khoảng thêm số và phần trăm của khoảng liền trước (lấy từ `aggregateActivity`).

**Kiểm:** xuất tổng quan có và không có Date range; file có khối Points đúng AC9.1, AC9.7; `export.check.ts` thêm hai trường hợp này.

**Commit:** `feat(dashboard): points in organization export`.

## Task 27.6: Loại người xem khỏi số liệu Org phạm vi nhánh

<!-- comet-task-ref:e046e990-dd28-4810-b8d1-0f2c47ad1984 -->

**Files:** `report/mock/aggregate.ts` (dùng `excludeViewer` của 26.1); `checks/org-baseline.check.ts`.

- Phạm vi `branch`: `MOCK_VIEWER` không vào `total_staff` và mọi chỉ số, bảng, drill; phạm vi `all` vẫn tính.

**Kiểm:** `__mock_scope=branch`: Total employees in scope và mọi chỉ số không đếm người xem; scenario "Quản lý phạm vi nhánh" của `organization-activity`; cập nhật `org-baseline.json` cho các ô `branch` bằng `--write` và ghi số trước/sau vào ghi chú task; ô `all` không đổi.

**Commit:** `fix(dashboard): exclude viewer from branch-scope organization figures`.

## Task 27.1: M5, M6

<!-- comet-task-ref:13ab5ce1-ff94-4b33-ad63-1e3da6b76a50 -->

**Files:** `DashboardReportAPI.ts` (comment đầu: "đường dẫn theo bảng API trong design Backend; controller chưa có trên nhánh"), `useReportQueries.ts`, `reportKeys.ts`.

- Xoá `useOrgGroups`, `useOrgGroupChildren`, `useOrgDrill` và khoá `orgGroups`, `orgChildren`, `orgDrill`.

**Kiểm:** `grep -rn "useOrgGroups\b\|useOrgGroupChildren\|useOrgDrill\|orgGroups:\|orgChildren\|orgDrill" features apps libs` không còn; typecheck.

**Commit:** `chore(dashboard): drop unused org hooks and keys`.

## Task 27.2: M7, M8

<!-- comet-task-ref:39d6c5c4-95f0-4d82-b67e-d76786911fec -->

**Files:** `OrgGroupPage.tsx` (breadcrumb "Organization Report" dùng `carrySearch`), `ReportFilterBar.tsx` hoặc `OrgOverviewPage.tsx`.

- Ô Group ở tổng quan chỉ gọi `onSingleGroupSelected` khi giá trị trước đó trống và chọn đúng một; bỏ một trong hai nhóm thì chỉ ghi URL.

**Kiểm:** scenario "Breadcrumb giữ bộ lọc", "Bỏ một trong hai nhóm" của `organization-report`.

**Commit:** `fix(dashboard): keep filters on org breadcrumb and group deselect`.

## Task 27.3: M9

<!-- comet-task-ref:ff1d466b-52b8-4fb4-90c2-4d22813d8f6b -->

**Files:** mọi `.tsx` trong `report/` còn chữ hiển thị viết thẳng; các file nhãn.

**Kiểm:** `grep -rnE "(title|label|placeholder)=['\"][A-Z]|>[A-Z][a-z]+ " features/dashboard/src/report --include=*.tsx` chỉ còn khoá nhãn (dán output); màn Org hiện y như trước (RF1); mọi file nhãn < 300 dòng.

**Commit:** `chore(dashboard): move report strings to label files`.

## Task 27.4: M11 mock ngoài bundle production

<!-- comet-task-ref:485de107-ebb4-4268-b7e8-b12bc68d8ce2 -->

**Files:** `features/dashboard/src/index.ts` (bỏ `export * from "./report/mock"`), `features/dashboard/package.json` hoặc alias Vite/tsconfig (subpath `@ops/feature-dashboard/mock` trỏ `src/report/mock/index.ts`, theo cách repo cho phép; ghi cách chọn vào ghi chú task), mọi `DashboardReport*Mock.ts` (import entry mới), tạo `DashboardReportLazyMockAPI.ts`, sửa `apps/ops-fe/src/index.tsx`.

**Produces:**
```ts
// DashboardReportLazyMockAPI.ts
const load = () => import('./DashboardReportMockAPI').then((m) => m.DashboardReportMockAPI)
export const DashboardReportLazyMockAPI = { getAccess: (...a) => load().then((M) => M.getAccess(...a)), /* mọi method */ } satisfies IDashboardReportAPI
// index.tsx
DashboardReportAPI: import.meta.env.VITE_REPORT_MOCK === 'true' ? DashboardReportLazyMockAPI : DashboardReportAPI
```

**Kiểm:** RF4: `pnpm build:ops-fe` không cờ, rồi `grep -rl "<tên người riêng của seed, vd 'Phương'>" apps/ops-fe/dist` 0 kết quả (dán lệnh và output); build với `VITE_REPORT_MOCK=true` rồi `preview`, mọi phần chạy (một màn mỗi phần); typecheck, lint.

**Commit:** `chore(dashboard): load report mock lazily outside production bundle`.

## Task 27.5: M10 (không sửa mã)

<!-- comet-task-ref:892c9330-7613-485e-b7f1-d45e5f8d08ac -->

- Không sửa `ops-fe`. Ghi vào ghi chú task (để `/comet-verify` chép vào báo cáo verify) câu hỏi cho PO/Design: nhãn mục con sidebar "SIS Operational" khi người xem chỉ có quyền báo cáo, hoặc đổi chung cho mọi người; kèm vị trí mục Activity log.

**Kiểm:** báo cáo verify có mục này (kiểm ở Verify).

## Task 28.1 + 28.2: Kiểm tích hợp

<!-- comet-task-ref:60f34911-1535-46bd-8663-aa9ea76db57c -->
<!-- comet-task-ref:18565b57-366e-4a14-b96e-311569d544bf -->

Phiên chính chạy, không giao subagent.

**28.1:**
- `comet check run dashboard-sis-report-ui build --local -- pnpm --dir ../ops-fe build:ops-fe` rồi `comet guard dashboard-sis-report-ui build --apply`.
- `pnpm --dir ../ops-fe typecheck:ops-fe` (tổng ≤ 1119, 0 lỗi trong file của change) và `node ../ops-fe/scripts/lint-changed.mjs origin/staging` exit 0.
- `git -C ../ops-fe diff --name-only c3ca17fe7... | xargs wc -l`: không file nào từ 300 dòng; hook design-system không báo.
- Chạy lại mọi `checks/*.check.ts`: tất cả `OK`.

**28.2:**
- `VITE_REPORT_MOCK=true`: picker với từng tổ hợp quyền (bảng RF5), toàn bộ Org kể cả Points, màn gộp, khoá bốn tab, lớp, bài, câu hỏi, mọi loại drawer, liên kết chéo hai chiều, xuất ở mọi màn và drawer, lịch gửi, form vai, nhật ký với `superadmin` và không; các `__mock_state`, `__mock_scope=branch`, `__mock_cross=off`, `__mock_export`, `__mock_gami`, `__mock_schedule`.
- Đối chiếu prototype `index-color.html`; ghi khác biệt, GAP, giả định Q3, Q9–Q14 và câu M10 vào báo cáo verify. Console không có `mock invariant`.

## Ghi chú cho người điều phối

- **Thứ tự:** S1 → S12 như bảng phân đoạn; trong phân đoạn làm theo số task, riêng S12: 26.1 → 26.2 → 26.3 → 26.4 → 27.6 → 27.1 → 27.2 → 27.3 → 27.4 → 27.5 (27.6 dùng `excludeViewer` của 26.1; 27.4 cuối cùng để build kiểm M11 trên mã đã đủ).
- **Mỗi prompt giao việc** (implementer, reviewer, fix) phải: ghi đường dẫn `ops-fe`; yêu cầu đọc các file ở Global Constraints trước tiên, kể cả `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`; tìm component có sẵn bằng `grep` hoặc `codegraph_search -p /Users/hello/Documents/upbase-sources/ops-fe` trước khi viết UI; dùng wrapper trước antd; không viết màu cứng; chỉ tạo component mới khi không có cái phù hợp và ghi lý do; dán khối "Kiểu và giao diện dùng chung" phần liên quan vào brief.
- **Reviewer** của S3, S4, S5, S10, S11, S12 đọc thêm Review Focus tương ứng và chạy lại kiểm của RF đó, không chỉ đọc diff.
- **Báo cáo task** ghi: lệnh kiểm và output, URL đã mở, scenario đã quan sát, mọi lệch khỏi chữ ký ở plan (lệch phải có lý do và được reviewer chấp nhận).

## Tự rà soát (writing-plans)

- **Phủ spec:** mỗi requirement của 10 spec có task kiểm: `report-shell` (11.x, 12.x, 15.1, 16.1), `organization-report` (11.x, 18.2, 27.2), `organization-activity` (26.x, 27.6), `training-report` (14.1, 15.x–18.1), `training-test-report` (14.2, 19.x, 20.1, 10.1), `training-question-report` (10.2, 21.x, 22.x), `report-export` (23.x, 26.4), `report-schedule` (24.x), `report-access` (13.x), `report-audit-log` (25.x, 13.3). "Backend từ chối hai phạm vi" và "không bật toast" chỉ kiểm khi nối API (ghi rõ).
- **Quét bước:** mọi task có Files, kết quả kiểm được và commit; 62 id của nhóm 8–28 mỗi id được tham chiếu đúng một lần.
- **Nhất quán kiểu:** tên method API, `DrillParams`, `CourseTabKey`, `ExportRequest`, `IAuditLogRow`, `IActivityQuery` dùng cùng một tên ở mọi task; method form vai đều async để lazy mock uỷ quyền được.
- **Review Focus:** 5 điểm, mỗi điểm gắn task và kiểm bổ sung.
- **Cân đối:** chữ ký thay cho thân hàm; chỉ luồng `useExport` có giả mã vì không suy được từ chữ ký.

### Các chỗ lệch giữa design, tasks và spec đã chốt

1. **`roleReportPayloadKeys` đồng bộ (design mục 20) vs lazy mock (mục 15):** cả ba method form vai trả `Promise` để `DashboardReportLazyMockAPI` uỷ quyền được.
2. **Phân trang nhật ký:** design mục 19 câu 18 ghi `page`, tasks 25.1 ghi `getAuditLogs({page, page_size})`; chốt dùng `IReportPageQuery` (`page_index`, `page_size`) như mọi endpoint `/reports/*`, đánh `TODO(be-contract)`.
3. **Kiểu dòng nhật ký trước nhóm 25:** 13.3 ghi `GRANT/REVOKE/CHANGE_SCOPE` vào kho trước khi 25.1 tạo `IAuditLogRow`; chốt 13.3 dùng kiểu cục bộ `MockAuditEntry`, 25.1 đổi sang `IAuditLogRow` và cũng là nơi nối ghi dòng của mock xuất và mock lịch (đúng chữ 25.1).
4. **Giá trị tab:** Backend `DashboardCourseTab` viết hoa, URL design mục 2 viết thường; URL giữ chữ thường (`CourseTabKey`), map sang enum khi gửi `tab` của xuất.
5. **Người xem phạm vi nhánh:** spec `organization-activity` cần loại người xem (AC21.5) ở 26.1 trong khi 27.6 làm sau; 26.1 tạo `excludeViewer` và dùng ngay, 27.6 dùng lại cho Org.
6. **Mục menu sáng:** design mục 9 "sáng ở mọi route dưới `/operation-dashboard`, kể cả `/schedules`" vs mục 21 "không sáng ở `/audit-log`"; chốt sáng mọi nơi trừ `/audit-log`.
7. **Entry mock:** design M11 tạo entry riêng ở nhóm 27; plan tạo `report/mock/index.ts` ngay ở 9.3 (barrel tạm re-export) để 27.4 chỉ đổi đường import.
8. **Số Org thay đổi do seed:** 9.1 giữ 13 chỉ số Org; 10.2 (người AC20) và 27.6 (phạm vi nhánh) được phép đổi `org-baseline.json` có ghi lý do.
