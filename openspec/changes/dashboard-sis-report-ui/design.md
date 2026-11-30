---
comet_change: dashboard-sis-report-ui
role: technical-design
canonical_spec: openspec
status: approved
---

Tech design: ../uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md @ 6edf8ed

# Design

## Context

Lý do và phạm vi: xem `proposal.md`. Yêu cầu: các delta spec dưới `specs/uplnd/dashboard-sis/`. Kiến trúc Frontend chung nằm ở `fe-technical-design.md` 0.4 (gọi tắt `FE`; D1 đến D21, route FE:158-171, drawer D15, xuất Excel D8, lịch gửi D12, Points D19) và không chép lại ở đây; file này chỉ ghi quyết định riêng của đợt UI với dữ liệu giả và chỗ sửa lại bản 0.4 cho khớp Backend.

Change này gộp: (a) change Organization Report cũ `dashboard-sis-organization-report-ui`, đã bỏ archive (revert `630fb07`), mã đã có trên `ops-fe` `feat/ui-report-dashboard` @ `c3ca17fe7`, kế hoạch build ở `docs/superpowers/plans/2026-11-26-dashboard-sis-organization-report-ui.md`, báo cáo verify ở `docs/superpowers/reports/2026-11-27-dashboard-sis-organization-report-ui-verify.md`; quyết định của nó nằm ở mục 0 và giữ nguyên; (b) ba bản nháp đã duyệt nội dung U4, U13, U14 (mục 1 đến 11, chỉ đổi tham chiếu chéo); (c) phần mới U5 còn lại, U6, U15 và dọn M5 đến M11 (mục 12 đến 15); (d) hai màn US2 của U2 thêm sau theo quyết định của người dùng: form vai có quyền xem báo cáo và phạm vi (mục 20), màn nhật ký thao tác (mục 21). Mục 20, 21 đặt sau danh sách Backend (mục 19) để không đổi số các mục đã được `tasks.md` dẫn.

**Nguồn và độ tin cậy:**
- **Code `ops-fe`.** Codekb `docs/codekb/ops-fe/` CURRENT tại `origin/staging` `7874dd341` (`node scripts/codekb-status.mjs ops-fe`), đặc biệt `areas/dashboard.md`. Nhưng change này xây trên nhánh `feat/ui-report-dashboard` @ `c3ca17fe7` **chưa merge vào `staging`**, nên toàn bộ `features/dashboard/src/report/` chỉ có trên nhánh này và codekb chưa mô tả nó. Mọi dẫn chứng `ops-fe:` dưới đây đọc trên nhánh đó.
- **Hợp đồng Backend.** `lms-be` `origin/feature/report-dashboard` @ `1b9e5f6`, `openspec/changes/upbase-221101-report-dashboard/design.md` (gọi tắt `BEd`): bảng API ở BEd:457-488 (Training BEd:469-483, activity BEd:466-468, export BEd:484, schedules BEd:485-488), nguồn dữ liệu Points BEd:180-191, export G1 BEd:337 và BEd:428-431. Enum ở `libs/constants/src/lib/dashboard/dashboard.constants.ts` (Training :121-164, `DashboardExportScreen` :167-182, `DashboardScheduleFrequency` :203-206, `DashboardScheduleStatus` :209-212). **Chưa có controller hay DTO response nào** cho Training, export, schedule, activity (`libs/interface/src/lib/dto/dashboard/{training,training-analytics,export,schedule,activity}/index.ts` đều là `export {}`).
- **US2.** FE D18 (FE:70), màn FE:156 và FE:170, form vai FE:224, câu hỏi FE:374 (câu 10) và FE:383 (câu 19). Backend: bốn permission và hằng `DASHBOARD_*_SECURITY` (nhóm `dashboard_report`, `display_name` tạm) ở `dashboard.constants.ts:1-40`, `DashboardLogAction` và `DASHBOARD_LOG_OBJECT_TYPE` ở `:214-232`; bảng quyền BEd:124-145; luồng gán quyền L1 BEd:228-256 (422 `DashboardScopeConflictException`, 400 `DashboardAdminScopeImmutableException`); `GET /reports/audit-logs` BEd:437, BEd:489, đọc `field_change_logs`. `DashboardAuditModule` rỗng, **không có thư mục DTO `audit`** trong `libs/interface/src/lib/dto/dashboard/`.
- **Bố cục.** Prototype `index-color.html` (gọi tắt `P`): Training P:1080-1293, Points P:965-1000, lịch gửi P:1297-1350, màn chờ xuất P:737-746. Chưa duyệt; các chỗ đánh GAP (ô chỉ số, phân bố điểm, phân bố đáp án, dòng so sánh Points) do Design PIC chốt.

**Ràng buộc từ code hiện có:**
- `ops-fe:features/dashboard/src/pages/index.tsx` 278 dòng, giới hạn 300 (`ops-fe:.claude/rules/01-code-placement.md:39-43`). `pickerOptions` nối mọi `REPORT_OPTIONS` khi có bất kỳ quyền báo cáo nào và `handlePickerChange` luôn đi Org.
- Phần dùng chung đang gắn với Org: `MetricDef.key: keyof IOrgMetrics`, `unit: 'people' | 'enrollments'` (`report/constants/metrics.ts:4-12`); `RATE_KEYS` cứng trong `MetricTile.tsx:8-13`; `useReportFilters` chỉ nhận `drill` thuộc `DashboardOrgDrilldownMetric` (`report/hooks/useReportFilters.ts:9-11,58-61`); `ReportFilterBar` luôn vẽ đủ 5 ô; `DrillDrawer` chưa có slot bộ lọc; `StatusStackBar` cứng `aria-label`; `ProfileLink` nằm trong `organization/`.
- `ReportShell` vẽ nút Export disabled cứng (`report/shell/ReportShell.tsx:28-33`).
- Seed có 1 lượt không có lớp (`report/mock/seed.ts`, khối `LINES`); chưa có bài, lần nộp, phần, câu, sổ điểm. `DashboardReportMockAPI.ts` đã 243 dòng.
- Menu Dashboard chỉ nhận hai khoá Org (`ops-fe:libs/hooks/src/permission/useMenuData.tsx:205-213`, `ops-fe:apps/ops-fe/src/constants/sidebar.ts:188-190`).
- `exceljs ^4.4.0` có ở `ops-fe:apps/ops-fe/package.json:49` và là peerDependency của `features/dashboard` (`package.json:15`), chưa có import nào trong `features/dashboard`; repo đã dựng workbook ở `ops-fe:libs/utils/src/excel-helper.ts`. `recharts ^3.1.0` đã có (`features/dashboard/package.json:31`).
- `fetcher(url, config: AxiosRequestConfig)` (`ops-fe:libs/service/src/request.ts:67`) nhận `signal`, nên huỷ request bằng `AbortController` được.
- Mock nằm trong bundle production: barrel `features/dashboard/src/index.ts:19-22` export seed, `apps/ops-fe/src/index.tsx:51` import tĩnh `DashboardReportMockAPI` (M11).
- Form vai: `ops-fe:features/role/src/components/roles/add-role/AddRole.tsx` 317 dòng (đã vượt 300); danh mục quyền lấy từ `RolesAPI.permissionsDetail()` (:55), mỗi nhóm là một `HookFormCheckBoxGroup` đánh theo index nhóm (:68-75, :245-252), payload `permissions: string[]` (:178-188), lỗi 422/413 báo qua `notifySaveError` (:33-45). `CreateEditLayout` có `disabled` và `customPrimaryButton` (`ops-fe:libs/ui/src/layout/fullscreen/CreateEditLayout.tsx:19,26`).
- `PermissionRoute` cho qua khi có một trong các permission, `superadmin` luôn qua (`ops-fe:libs/ui/src/common/permission-route/PermissionRoute.tsx:13-24`), nên không diễn đạt được "chỉ `superadmin`"; `adminPermission` (vai `superadmin`) có ở `ops-fe:libs/hooks/src/permission/usePermissions.ts:22-25`; `PageAccessDenied` được export cùng thư mục. Chưa có màn nhật ký hay audit nào trong `ops-fe` để dùng lại.
- `ProcessingModal` (`ops-fe:libs/ui/src/base/modal/ProcessingModal.tsx:9-29`) không có nút Cancel (tiêu đề mặc định là prop `title`, đổi được), nên không dùng cho màn chờ xuất; `@ops/ui` có `BaseModal`, `ConfirmModal`, `HookFormSwitch`, `HookFormRadioGroup`, `HookFormSelectAntd`, `BaseActionCellV2` (`ops-fe:.claude/inventory/01-ui.md:18-36`), không có Switch ngoài form.

## Goals / Non-Goals

**Goals:**
- Mọi màn còn lại của PRD chạy trên dữ liệu giả; nối Backend chỉ phải đổi implementation API và các kiểu `TODO(be-contract)`.
- Tổng quát hoá phần dùng chung **không đổi hành vi Organization Report** ngoài phần spec sửa.
- Thứ tự build theo nhóm task, mỗi nhóm giao một phần xem được; U13, U14 cắm vào điểm mở rộng của U4 bằng cách thêm phần tử mảng, không sửa lại trang.
- Bản build production không chứa dữ liệu giả (M11).

**Non-Goals:**
- API thật; tạo file và gửi email theo lịch; ghi nhật ký và giữ 12 tháng (đều là Backend).
- Gán vai cho tài khoản học viên (câu hỏi mở 2 của PRD) và trang chủ mặc định của tài khoản quản lý (`HomeRedirect`, US3): không thuộc hai màn US2 đã chọn.
- Thẻ chi tiết vai (`PermissionDetail`) không đổi: vẫn liệt kê permission theo nhóm như Backend trả.
- Không sửa `lms-be`, `lms-fe`, `lms-package`; không merge vào `staging`.

## Decisions

### 0. Khung dùng chung và Organization Report (đã làm ở `c3ca17fe7`)

Các quyết định này đã build và verify; phần còn lại xây trên chúng.

**0.1 Theo hợp đồng Backend, sửa bản FE 0.4 ở ba điểm.** `enrolled_from/to` → `date_from`, `date_to` (`DashboardFilterQueryDto`); bỏ `is_stale`, `NOT_READY` vì `DashboardReportState` chỉ có `READY`, `NO_MANAGED_BRANCH` và `as_of` là thời điểm request (lệch AC1.5 có chủ ý); `enrolled_range` → `date_range: {from, to}`, `excluded_no_enrolled_date` (`DashboardReportMetaDto`). Đã cân nhắc giữ trạng thái stale chờ Backend: mã chết, QA kiểm một trạng thái không xảy ra.

**0.2 Kiểu ở `libs/core`.** Enum chép theo Backend ở `ops-fe:libs/core/src/types/dashboard/report.ts`; 4 hằng `gr_view_*` ở `libs/core/src/constants/permission.ts`. Response Org đặt tạm snake_case theo Backend và bảng chỉ số PRD US4 (`total_staff`, `assigned_staff`, `training_coverage`, `assigned_enrollments`, bốn trạng thái, `completion_rate`, `participation_rate`, `average_progress`, `overdue_staff`, `behind`), đánh `TODO(be-contract)`; camelCase rồi map là lớp thừa.

**0.3 Một interface, hai implementation, chọn bằng cờ env.** `IDashboardReportAPI` ở `libs/core/src/types/api-service.interface.ts` (9 method Org: `getAccess`, `getFilterOptions`, `getOrgOverview`, `getOrgGroups`, `getOrgGroupDetail`, `getOrgGroupChildren`, `getOrgMembers`, `getOrgCourses`, `getOrgDrilldown`); `DashboardReportAPI` gọi `/reports/*`, `DashboardReportMockAPI` trả dữ liệu giả có `delay()`; chọn trong `apps/ops-fe/src/index.tsx` bằng `VITE_REPORT_MOCK` và inject qua `FeatureContextProps`. Đã cân nhắc `msw` (phụ thuộc mới, không tiền lệ) và mock trong hook như Group (phải sửa từng hook khi nối).

**0.4 Dữ liệu giả được tính, không viết cứng.** Seed khoảng 3 nhóm cấp 1, 2 cấp sâu, khoảng 70 người, 6 khoá, khoảng 170 lượt ở `features/dashboard/src/report/mock/`; hàm tổng hợp tính mọi số theo bộ lọc. Nhóm cấp so sánh theo Backend (`ALL`: nhóm ngay dưới gốc; `BRANCH`: nhóm người xem quản lý trực tiếp). Tham số chỉ dùng khi mock: `__mock_scope=all|branch`, `__mock_state=no_branch|filtered_out|no_data|error|out_of_scope|not_found`. Lỗi mock có dạng lỗi axios (`response.status`, `response.data.error.code`).

**0.5 Route, URL state, nơi đặt mã.** Route `/operation-dashboard/organization-report` và `.../groups/:groupId` bọc `withAuthComponents` và `PermissionRoute [ORG_ALL, ORG_BRANCH]`. Mã dưới `features/dashboard/src/report/`. `useReportFilters` đọc, ghi `useSearchParams` (mảng nối `,`, ngày `YYYY-MM-DD`, `drill`); không dùng `useTableFilters` vì nó đổi `Date` sang ISO. Phân trang, sắp xếp ở state của bảng (`useTablePaging`), `Table` luôn `isSetSearchParams={false}` vì bản mặc định ghi đè query string (`ops-fe:libs/ui/src/common/table/Table.tsx:70-80`). Mở một nhóm thì nhóm nằm trên path và `group_ids` cũ bị bỏ; ở chi tiết nhóm, ô Group chỉ liệt kê nhóm con; "Clear filters" không rời nhóm. `reportKeys` gốc `['report-dashboard']`, mỗi khối một query, `keepPreviousData` chỉ cho đổi trang (D13).

**0.6 Lối vào và menu.** Thẻ báo cáo ở `components/chart-type-picker/reportOptions.ts` để `pages/index.tsx` không vượt 300 dòng; thẻ hiện theo permission trong profile (`useHasPermission`, `superadmin` luôn qua), cùng nguồn với `PermissionRoute`; `getAccess()` chỉ để biết phạm vi. **Sửa lúc build:** design ban đầu chỉ sửa `active` của mục Dashboard trong `useMenuData` và không thêm case quyền; build đã thêm 2 khoá Org vào case `ID_SIDE_BAR.DASHBOARD` (`ops-fe:libs/hooks/src/permission/useMenuData.tsx:205-213`, `apps/ops-fe/src/constants/sidebar.ts:188-190`) vì spec cần menu hiện với người chỉ có quyền Org (ledger S4; spec ưu tiên). Mục 9 làm tương tự cho Training.

**0.7 Lỗi 403, 404 của dữ liệu.** `403|650001` (ngoài phạm vi), `403|650002` (thiếu phạm vi), `404|650007` (không tìm thấy) thêm vào `toastExceptions` (`ops-fe:libs/service/src/request.ts:172-189`) để màn tự hiện câu, không bị toast đè. `PermissionRoute` không đủ vì người có quyền vẫn có thể mở nhóm ngoài nhánh. Mock không đi qua interceptor nên "không bật toast" chỉ kiểm bằng đọc code tới khi nối API.

**0.7a Rỗng theo khối và `as_of`.** Mỗi khối đọc `empty_reason` của chính nó; ở khối 13 chỉ số, Total employees in scope và Training coverage vẫn hiện số khi phần theo lượt rỗng (BR8.3). `as_of` hiện nguyên ngày giờ trong chuỗi, không đổi sang giờ trình duyệt (`TODO(be-contract)`).

**0.8 Component.** Dùng lại `PageLayouts`, `BaseDrawer` (rộng 50%, không footer), `Table`, `StatusBadge` (`pending`, `active`, `approved`, `reject` cho bốn trạng thái), `InfoTooltip`, antd `Progress`, `RangeDateTimePicker` với `disabledDate`, select nhiều giá trị hiện đường dẫn như `useGroupPathSelect`, antd `Empty`, `Skeleton`. Mới trong `report/`: `MetricTile`, `StatusStackBar` (kit chưa có, là GAP của prototype), `ReportBlock`, `ReportShell`, `ReportFilterBar`, `DrillDrawer`. Màu chỉ từ token.

**0.9 Nhãn.** Mọi chữ ở `report/constants/labels.ts` theo bảng nhãn PRD; tooltip chưa có chuỗi đánh `TODO(copy)`; số `en-US`, ngày `dd/MM/yyyy`, giờ `HH:mm`.

**0.10 Review cuối.** I1 đến I5 và M1 đến M4 đã sửa ở `c3ca17fe7` (`ops-fe/.superpowers/sdd/2026-11-26-dashboard-sis-organization-report-ui/final-review.md`, `fix-wave-report.md`); M5 đến M11 xử lý ở mục 15.

### 1. Một change, xây chồng trên nhánh chưa merge

Nhóm 1 đến 7 của `tasks.md` là phần đã làm (mục 0), đánh dấu xong. Thứ tự các nhóm còn lại: kiểu → dữ liệu giả → tổng quát hoá → lối vào, route, menu → form vai (nhóm 13) → drawer → ba màn U4 → liên kết chéo → U13 → U14 → xuất Excel → lịch gửi → nhật ký thao tác (nhóm 25) → Points → dọn M5–M11 → kiểm tích hợp. Form vai đứng ngay sau lối vào vì cùng là phần quyền và không phụ thuộc màn nào; nhật ký đứng sau xuất Excel và lịch gửi vì nó hiện các dòng do hai phần đó ghi vào kho giả. Xuất Excel đặt sau mọi màn vì nút phải gắn vào từng màn và drawer; Points đặt sau xuất vì file của tổng quan và chi tiết nhóm phải có khối Points. Mỗi nhóm chạm phần dùng chung đi lại màn Organization Report.

Đã cân nhắc giữ Org và ba phần Training thành các change riêng: không chọn, người dùng gộp để một lần review, một lần verify và một lần archive trên cùng nhánh chưa merge.

### 2. Route

| Màn | Route FE | API (BEd) |
|---|---|---|
| Màn gộp mọi khoá | `/operation-dashboard/training-report` | `/reports/training/overview`, `/training/groups`, `/reports/courses` |
| Chi tiết khoá | `.../training-report/courses/:courseId?tab=classes\|groups\|tests\|sections` | `/reports/courses/:id`, `/:id/classes`, `/:id/groups`, `/:id/tests`, `/:id/sections` |
| Chi tiết lớp | `.../courses/:courseId/classes/:classId` | `GET /reports/classes/:id` |
| Chi tiết bài | `.../courses/:courseId/tests/:quizId` | `/reports/courses/:id/tests/:quiz_id`, `.../students` |
| Theo câu hỏi | `.../courses/:courseId/tests/:quizId/questions` | `.../questions`, `.../questions/:question_id/students` |
| Danh sách lịch gửi | `/operation-dashboard/schedules` | `/reports/schedules` |
| Nhật ký thao tác | `/operation-dashboard/audit-log` (FE:170) | `/reports/audit-logs` |

Hằng `TRAINING_REPORT_ROUTES`, `SCHEDULE_ROUTES` và helper `trainingCoursePath`, `trainingClassPath`, `trainingTestPath`, `trainingQuestionsPath` cạnh `ORG_REPORT_ROUTES` (`report/constants/routes.ts`). Route Training bọc `withAuthComponents` và `PermissionRoute permissions=[VIEW_TRAINING_ALL, VIEW_TRAINING_BRANCH]`; route lịch gửi bọc `PermissionRoute permissions=[VIEW_ORG_ALL, VIEW_TRAINING_ALL]` (chỉ `_all`, nên người chỉ có `_branch` gặp trang không có quyền, AC10.2). Thêm `pageLink` như hai route Org.

Lý do lồng dưới khoá: breadcrumb `Dashboard / Training Report / <Course> / <Class|Test> / View by question` có sẵn `courseId`, nút quay lại về đúng khoá và tab, và khớp FE:164-166, path Backend của bài. Đã cân nhắc route phẳng như prototype (`#/training/class/:kid`, P:1482-1489): màn lớp phải tự tìm khoá và không chặn được lớp lạc khoá. Màn lớp và màn bài so `course_id` của phản hồi với `:courseId`; lệch thì hiện câu không tìm thấy.

### 3. Bộ ô lọc theo màn

| Màn | Ô lọc |
|---|---|
| Màn gộp | Date range, Group, Person, Course, Course category, Class (BR8.1 bắt buộc ở cả hai loại; ô Group cần cho liên kết chéo theo nhóm, AC8.3) |
| Chi tiết khoá, chi tiết bài, theo câu hỏi | Date range, Group, Person, Class (chỉ lớp của khoá) |
| Chi tiết lớp | Date range, Group, Person |

`ReportFilterBar` thêm prop `fields?: ReportFilterField[]` (mặc định đủ 5, nên Org không đổi) và `courseId?` cho ô Class. Đi vào khoá thì bỏ `course_ids`, `course_category_ids` khỏi query; vào lớp thì bỏ thêm `class_ids`. Tham số của ô bị ẩn không gửi lên API dù còn trên URL (`sanitizeFilters` nhận danh sách khoá được phép). Đã cân nhắc theo prototype (màn gộp chỉ Course, Category): trái BR8.1.

### 4. Đi sâu: một họ tham số URL, ba loại drawer

| Loại | `drill_type` | `drill` (bộ lọc chọn một) | Khoá dòng | Không có bộ lọc khi |
|---|---|---|---|---|
| Trạng thái | vắng hoặc `status` | `DashboardTrainingDrilldownMetric` | `drill_course`, `drill_class`, `drill_group` | `BEHIND` |
| Bài | `test` | `ALL` \| `DashboardTestStudentGroup` | `drill_quiz`, `drill_bucket` (0-9) | có `drill_bucket` |
| Phần | `section` | `DashboardSectionMetric` | `drill_section` | `STOPPED`, hai dòng cuối |
| Câu | `question` | `ALL` \| `DashboardQuestionResult` theo loại câu | `drill_question`, `drill_answer` (`<answer_id>` \| `blank`) | có `drill_answer` |

`drill_n` giữ con số đã bấm cho tiêu đề. `drill_type` vắng nghĩa là `status`, nên URL cũ vẫn mở đúng; Org giữ `drill` của mình. `useReportFilters` nhận danh sách giá trị hợp lệ theo báo cáo và `drill_type` (generic, không còn khoá vào `DashboardOrgDrilldownMetric`), vì các enum Training trùng giá trị (`ALL`, `COMPLETED`...).

- `DrillDrawer` thêm prop tuỳ chọn `filter?: {options, value, onChange}` (`BaseSelect`), dòng "<ctx> · N rows" và nút Export Excel (mục 12); Org không truyền `filter`.
- `TrainingDrillDrawer` (trạng thái, cột Full name, Group, Course chỉ ở màn gộp, Class, Status + badge Behind schedule, Progress, Due date), `TestDrillDrawer`, `SectionDrillDrawer`, và cấu hình câu hỏi của U14 (cột Selected answer, Result) nằm dưới một `TrainingDrillHost` đọc `drill_type`. Đã cân nhắc một drawer nhận cấu hình cột: không chọn vì nguồn query, kiểu dòng và tiêu đề khác nhau; mỗi file dưới 300 dòng.
- Gửi API: `ALL` của bài không gửi `group`; `ALL` của phần gửi `metric=ALL`; `ALL` của câu bỏ `result`; drawer đáp án gửi `answer_id`, dòng Blank gửi `blank_only=true`.
- **Lệch hợp đồng:** `GET /reports/training/drilldown` bắt buộc `course_id` (BEd:472) nhưng PRD BR8.6 và prototype (P:1067, P:1090) cho bấm ở khối và bảng theo nhóm của màn gộp. Mock nhận `course_id` tuỳ chọn; `DashboardReportAPI` gửi không có `course_id` kèm `TODO(be-contract)`. Nếu Backend không nhận, bỏ `onDrill` ở hai chỗ đó, không đổi cấu trúc.

### 5. Tỷ lệ đạt bài kiểm tra

Hiện ở màn gộp (ô và cột thứ chín), khoá, bảng lớp, bảng nhóm, lớp. Mock tính theo BR11.1: lần cao nhất, chỉ bài có ngưỡng, chờ chấm và chưa làm không vào mẫu số, gộp bằng cộng tử và mẫu (BR11.2), mẫu 0 là `null`. Khối chỉ số của lớp chỉ có Test pass rate (PRD BR7.1 và Backend `GET /reports/classes/:id` chỉ trả `tests[]`, trang học viên, pass rate, BEd:483), không chép khối đầy đủ của prototype (P:1068).

### 6. Kiểu dữ liệu, nguồn dữ liệu và hook

- Enum chép từ Backend vào `ops-fe:libs/core/src/types/dashboard/`: file `training.ts` mới (`DashboardTrainingDrilldownMetric`, `DashboardCourseTab`, `DashboardTestStudentGroup`, `DashboardSectionMetric`, `DashboardQuestionResult`, hằng `QuestionKind` của Frontend), `export.ts` (`DashboardExportScreen`), `schedule.ts` (`DashboardScheduleFrequency`, `DashboardScheduleStatus`), `activity.ts`. Mỗi file dưới 300 dòng; tách `training-analytics.ts` nếu `training.ts` vượt.
- Kiểu response snake_case theo design Backend, mỗi kiểu `TODO(be-contract)`: Training (`ITrainingOverview`, `ITrainingGroupRow`, `ITrainingCourseRow`, `ICourseDetail` có `can_view_organization_report`, `ICourseClassRow`, `ICourseGroupRow`, `IClassDetail` có `tests[]`, `cells[]`, `pass_rate`, `ITrainingDrillRow`), U13 (`ITrainingTestRow` có `score_distribution: number[10]`, `ITrainingTestStudentRow`, `ITrainingSectionsResponse`, `ITrainingSectionStudentRow`), U14 (`IQuestionReportRow` có `topics: {id, name}[]`, `answer_distribution?`, `is_edited`, `IQuestionReportPage` có `topics[]` mức phản hồi, `IQuestionStudentRow` có `selected_answer: {kind, values}`), xuất (`IExportData {header, sections[]}`), lịch (`IReportSchedule`, `IReportScheduleBody`), activity (`IOrgActivity` có `current`, `previous?`, `change_percent?`, cờ `gamification_disabled`, `points_disabled`, `not_enabled_in_range`, `previous_not_enabled_in_range`, `includes_today`, `first_enabled_on`; `IOrgActivityGroupRow`, `IOrgActivityMemberRow`).
- `IDashboardReportAPI` thêm: 8 method U4 (`getTrainingOverview`, `getTrainingGroups`, `getTrainingCourses`, `getCourseDetail`, `getCourseClasses`, `getCourseGroups`, `getClassDetail`, `getTrainingDrilldown`), 5 method U13 (`getCourseTests`, `getTestDetail`, `getTestStudents`, `getCourseSections`, `getSectionStudents`), 2 method U14 (`getTestQuestions`, `getQuestionStudents`), `getExportData(query, signal)`, 4 method lịch (`getSchedules`, `createSchedule`, `updateSchedule`, `deleteSchedule`), 3 method activity (`getOrgActivity`, `getOrgActivityGroups`, `getOrgActivityMembers`); `getFilterOptions` thêm `course_id?`. `getAccess` đã trả `can_manage_schedules` (`ops-fe:libs/core/src/types/dashboard/report.ts:148-152`); mock thêm phần tử `TRAINING`.
- Mock: `DashboardReportMockAPI` giữ dưới 300 dòng bằng cách uỷ quyền sang các file theo phần (`DashboardReportTrainingMock.ts`, `...TrainingAnalyticsMock.ts`, `...QuestionMock.ts`, `...ExportMock.ts`, `...ScheduleMock.ts`, `...ActivityMock.ts`); hàm tổng hợp ở `report/mock/{training,questions,export,schedule,activity}/`.
- Hook: `useTrainingQueries.ts`, `useTrainingAnalyticsQueries.ts`, `useTrainingQuestionQueries.ts`, `useScheduleQueries.ts`, `useActivityQueries.ts` riêng (không nhồi vào `useReportQueries.ts` của Org); `reportKeys` thêm nhánh cùng gốc `['report-dashboard']`. Lịch gửi dùng mutation rồi `invalidateQueries`, không cập nhật lạc quan (D12).

### 7. Tổng quát hoá phần dùng chung, chừa chỗ cho U13, U14

| Mảnh | Đổi | Org |
|---|---|---|
| `MetricDef` | generic theo key; `format: 'count' \| 'percent' \| 'decimal'` thay `RATE_KEYS`; `unit` thêm `courses`, `classes`, `groups`, `learners`, `test-results`, `points`, `activities`, `points-per-person`, `activities-per-person` | khai thêm `format`, hiển thị không đổi |
| `MetricGrid` | tách `MetricGrid` generic (`defs`, `values`, `onDrill`) và phần riêng Org (`total_staff`, coverage) về `organization/` | không đổi |
| `StatusStackBar`, `ReportBlock` | prop `ariaLabel`, `notFoundText` | mặc định như cũ |
| `ProfileLink` | chuyển sang `report/shared/` | đổi import |
| `ReportFilterBar`, `useReportFilters`, `DrillDrawer` | mục 3, 4 | mặc định như cũ |
| `ReportShell` | nhận `exportRequest` và `scheduleType` (mục 12, 13) thay nút disabled cứng | Org truyền request của màn |
| Tab của khoá | `COURSE_TABS: {key, label, render}[]` ở `training/course/courseTabs.tsx`; `tab` sai về `classes` | — |
| Cột danh sách khoá, bảng lớp, nhóm, bài | mảng định nghĩa cột tách khỏi component | — |
| Khối của màn bài | `TEST_DETAIL_BLOCKS` | — |

U13 chỉ thêm hai phần tử vào `COURSE_TABS` (By test, By section), không sửa `CourseDetailPage`; ô và cột Test pass rate làm ngay ở nhóm của chi tiết khoá theo mục 5. Kiểm không hồi quy Org bằng script invariant của Org và đi lại màn Org ở mỗi nhóm chạm phần dùng chung.

### 8. Seed mở rộng và giả định cho câu hỏi mở

Sinh bằng hàm có hạt cố định, không random lúc chạy, để QA thấy cùng số mỗi lần.
- **U4:** gán lớp cho lượt chưa có lớp (BR0.6; Org không tính theo lớp nên 13 chỉ số không đổi; đã cân nhắc loại lượt đó khỏi Training, không chọn vì AC6.3 so khớp giữa các màn); danh mục cho mọi khoá; 2 đến 3 lớp mỗi khoá; bài theo BR0.27 (`kind`, `pass_mark` % hoặc `null`, `scored`, `manual_grading`), có một khoá chỉ có Quiz; kết quả mỗi lượt × bài là danh sách lần nộp `{score | null, submitted_at}` để U13 tính số lần làm và phân bố mà không đổi seed. Thêm `__mock_cross=off` cho cờ `can_view_*`.
- **U13:** `question_type`, `max_score`, `grading: AUTO | APPROVED | PENDING` mỗi lần nộp; phần `PART` theo khoá (một khoá không có phần, một khoá có Final Test ngoài phần, một phần thêm sau khi đã có người hoàn thành khoá); trạng thái lượt × phần nhất quán với trạng thái lượt.
- **U14:** câu của mỗi bài (4 đến 8 câu, đủ loại, chủ đề 0/1/2, một câu `is_edited`), câu trả lời cho mọi câu của mỗi lần nộp; một bài dựng đúng AC20.1 đến AC20.6 (An, Bình, Chi, Dũng, Em, Phương, Giang; C1 đến C7) trong khoá và nhóm riêng để số Org đổi ít nhất; hàm `countedAttempt` dùng chung cho U13, U14 (BR0.17).
- **U15:** sổ điểm mỗi người `{occurred_at, points, source}` với `source` gồm `CHECK_IN`, `ACTIVITY_COMPLETED`, có dòng 0 điểm; dựng đúng dữ liệu AC21.1 đến AC21.6 trên người và nhóm của seed; tham số `__mock_gami=off|points_off|never` và ngày bật lần đầu cố định 01/09/2026.
- **Lịch gửi:** 4 lịch mẫu (On, Off, có nhóm lưu trữ, người đặt bị khoá), `__mock_schedule=save_error` để thử lưu lỗi; lưu trong biến module nên còn qua các lần chuyển màn, mất khi tải lại trang, để QA luôn bắt đầu từ cùng dữ liệu. Đã cân nhắc `localStorage`: không chọn vì dữ liệu giả lệch dần giữa các máy kiểm thử.

| Câu hỏi mở PRD | Giả định của mock | Ghi ở |
|---|---|---|
| Q3 giới hạn dòng file xuất | 50.000 dòng mỗi file; `__mock_export=too_large` để thử | `TODO(Q3)` |
| Q9 biết câu đã sửa | Phản hồi có `is_edited` | `TODO(Q9)` |
| Q10 ngưỡng đạt theo cấp nào | Ngưỡng của bài, % điểm tối đa (BEd:166) | `TODO(Q10)` |
| Q11 điểm bài Mixed không chấm tay | Điểm hệ thống ghi, xếp Done; phần tự luận "Not graded" | `TODO(Q11)` |
| Q12 câu ngẫu nhiên | Câu cố định; Learners with this question vẫn tính theo câu nên công thức không đổi nếu ngẫu nhiên | `TODO(Q12)` |
| Q13 số lần làm Quiz | Lần nộp gắn với lượt; Quiz làm nhiều lần như bài khác | `TODO(Q13)` |
| Q14 dữ liệu Gamification theo khoảng bất kỳ | Có, sổ điểm theo `occurred_at` (BEd:184-191) | `TODO(Q14)` |

Mỗi giả định gói trong một hàm của mock; trả lời khác chỉ đổi số, không đổi giao diện.

### 9. Lối vào, menu, liên kết chéo

- `reportOptions.ts` thêm `TRAINING_REPORT_OPTION_VALUE` và hàm chọn thẻ theo quyền từng loại (`useHasPermission`, `superadmin` luôn qua); `pages/index.tsx` chỉ gọi hàm đó và `navigate` theo giá trị thẻ, giữ dưới 300 dòng. Thẻ Training đặt ngay sau thẻ Organization Report.
- Menu: thêm `allowRenderViewTrainingReportAll/Branch` vào `sidebar.ts` và điều kiện `case ID_SIDE_BAR.DASHBOARD` trong `useMenuData.tsx`, vì người chỉ có quyền Training sẽ không có lối vào nếu thiếu. Mục menu sáng ở mọi route dưới `/operation-dashboard`, kể cả `/schedules`.
- Liên kết chéo hiện khi **cả hai** đúng: cờ trong phản hồi (`can_view_training_report` ở chi tiết nhóm Org, `can_view_organization_report` ở chi tiết khoá) và quyền profile của loại đích (cùng nguồn với `PermissionRoute`). Màn gộp không có cờ trong design Backend: dùng quyền profile.
- Giữ bộ lọc: chép query hiện tại, bỏ tham số không áp ở màn đích (`drill*`, `tab`, ô bị ẩn, `act_*`), rồi đặt `group_ids=<nhóm>` hoặc `course_ids=<khoá>`; sang chi tiết nhóm Org thì nhóm nằm trên path (mục 0.5), không đặt `group_ids`. Giữ đủ bộ lọc còn áp được ở màn đích theo PRD BR8.2, gồm ngày ghi danh, ở cả hai chiều.

### 10. U13: tab By section luôn hiện, phân bố điểm bằng `recharts`

- **Lệch D14 có chủ ý:** D14 ẩn tab By section khi khoá không có phần, nhưng `GET /reports/courses/:id` không trả số phần (BEd:473); muốn ẩn phải gọi thêm API phần và URL `tab=sections` sẽ rơi về By class. Chọn: tab luôn có, nội dung "This course has no sections." (`TODO(copy)`) khi `sections` rỗng, đáp ứng AC19.4. Có `section_count` từ Backend thì ẩn bằng một điều kiện ở phần tử mảng.
- Phân bố điểm: `BarChart` của `recharts` (D11 đề xuất b), 10 cột `0-10%` ... `90-100%`, `fill="var(--bs-primary)"`, `onClick` cột mở drawer `drill_bucket`. Dưới biểu đồ một hàng 10 số bấm được bằng `drillProps`, vì D11 ghi chưa kiểm `onClick` của `recharts` v3 và để trình đọc màn hình dùng được. Bài không chấm điểm: "N/A"; chưa ai có điểm cuối: "No data". Đã cân nhắc thanh `div` như prototype (GAP P:1243): Design PIC chưa chốt, đổi dạng chỉ chạm `ScoreDistribution.tsx`.
- Màn bài: đầu màn (tên, loại, loại câu, "Manual grading", "Max score N"/"Not scored", "Pass mark N%"/"No pass mark"), khối kết quả `MetricGrid` + `TEST_RESULT_METRICS`, phân bố, danh sách học viên có bộ lọc `test_status` trên URL, liên kết "View by question" (mục 11).

### 11. U14: màn theo câu hỏi, phân bố đáp án, chủ đề nhiều-nhiều

- Route con `questions` dưới route bài; trang `TestQuestionsPage` dùng lại đầu màn bài của U13 (tách thành component dùng chung nếu U13 chưa tách) và thay thân bằng `QuestionReportBlock` (bảng câu trên, bảng chủ đề dưới). Liên kết "View by question" ở cột hành động của tab By test và ở card kết quả của màn bài; giữ query, bỏ `drill*`, `tab`. Đã cân nhắc đặt bảng câu ngay dưới danh sách học viên của màn bài: không chọn vì màn bài đã có ba khối, hai họ `drill*` sẽ lẫn và PRD coi "View by question" là một lối đi.
- Phân bố đáp án: dòng mở rộng của `Table` `@ops/ui` (`expandable`, `rowExpandable` chỉ Đúng/Sai, Một lựa chọn, Nhiều lựa chọn; mẫu có sẵn `ops-fe:features/class-and-course/src/components/courses/test/TestQuestionTableV2.tsx:312`); `expandedRowKeys` cục bộ. Đã cân nhắc popover của FE D11: kit không có wrapper Popover, và bấm số trong popover làm popover đóng và mất tiêu điểm bàn phím. `AnswerDistribution` không phụ thuộc vùng chứa nên đổi sang popover chỉ đổi chỗ gắn.
- **Chủ đề, lệch Backend có chủ ý:** PRD BR20.5, AC20.4 có câu thuộc hai chủ đề và tính vào mỗi chủ đề; Backend lấy chủ đề là chương, "mỗi câu tối đa một chủ đề" (BEd:177). Kiểu dòng câu có `topics[]`, mock theo PRD; bảng By topic đọc `topics[]` mức phản hồi (không tự cộng từ trang đang xem). Backend giữ một chủ đề thì mảng có tối đa một phần tử, giao diện không đổi.
- Số 0 trong bảng câu là chữ thường; hàng đáp án 0 vẫn là nút (AC20.4) và drawer hiện câu rỗng `FILTERED_OUT`. Mock ném 422 khi `result` không hợp loại câu, như spec Backend.

### 12. Xuất Excel

- **Luồng:** `ExportButton` (trong `ReportShell` và ở dòng "<ctx> · N rows" của `DrillDrawer`, vì drawer dùng `BaseDrawer showFooter={false}`) nhận `exportRequest: {screen, params}` của màn; bấm thì mở `ExportWaitModal`, gọi `getExportData(query, signal)` với `AbortController`, dựng workbook bằng `exceljs` qua `import()` động (không vào bundle đầu), rồi tải file bằng `Blob` + liên kết tạm. Cancel, đóng modal hoặc unmount gọi `abort()` và bỏ kết quả; một cờ `cancelled` chặn việc tải file nếu dữ liệu về sau khi đã huỷ. Nút mờ khi `ReportBlock` chính của phần đang xem không có dữ liệu (đang tải, rỗng, lỗi, ngoài phạm vi, không tìm thấy, `NO_MANAGED_BRANCH`).
- **Dựng file:** hàm thuần `buildWorkbook(data)` ở `report/export/workbook.ts`: các dòng `header` trước, mỗi phần tử `sections[]` thành một bảng có tiêu đề và hàng tên cột in đậm, cách nhau một dòng trống; một sheet. Giá trị và tên cột tiếng Việt lấy nguyên từ dữ liệu, không dịch, không làm tròn lại (D8, D16). Tên file `"<Dashboard type> yyyy-mm-dd HHmm.xlsx"` từ `as_of` của `header` (BR9.4). Đã cân nhắc dùng lại `libs/utils/src/excel-helper.ts`: nó phục vụ ô có công thức và tô màu cứng hex, không hợp với bảng tiếng Việt thuần, nên chỉ dùng mẫu gọi `exceljs`.
- **Màn chờ:** `BaseModal` (`showFooter=false`, không nút đóng) với câu "Preparing data for export. Please wait.", spinner của repo và `ButtonSecondary` "Cancel"; phủ cả drawer nhờ z-index của modal. Không dùng `ProcessingModal` vì nó không có nút và có chữ tiếng Việt cứng; sửa nó sẽ đụng mọi nơi đang dùng.
- **Ánh xạ màn → `screen`** (BEd:337): tổng quan Org `ORG_OVERVIEW`; chi tiết nhóm `ORG_GROUP_DETAIL`; drawer Org `ORG_DRILLDOWN` (+`metric`); màn gộp `TRAINING_OVERVIEW` (+`search`); chi tiết khoá `TRAINING_COURSE_DETAIL` (+`tab`); drawer trạng thái `TRAINING_DRILLDOWN` (+`metric`, `course_id?`, `class_id?`, `group_id?`); chi tiết lớp `TRAINING_CLASS_DETAIL`; chi tiết bài `TRAINING_TEST_DETAIL` (+`group` của bộ lọc danh sách); drawer bài `TRAINING_TEST_STUDENTS` (+`group` hoặc `score_bucket`); drawer phần `TRAINING_SECTION_STUDENTS` (+`section_id`, `metric`); theo câu hỏi `TRAINING_QUESTIONS`; drawer câu `TRAINING_QUESTION_STUDENTS` (+`result` hoặc `answer_id`, `blank_only`). `ORG_MEMBERS`, `ORG_ACTIVITY_MEMBERS` không có màn tương ứng (danh sách nằm trong file của màn).
- **Lỗi:** lỗi mạng hoặc dựng file → toast "Couldn't export the file. Please try again."; vượt giới hạn → câu của PRD. Mock trả mã `422|6500xx` tạm cho vượt giới hạn (`TODO(be-contract)`), `__mock_export=error|too_large|slow`.
- **Mock `export-data`:** gọi lại đúng hàm tổng hợp của màn với `page_size` không giới hạn, rồi đổi sang tên cột và giá trị tiếng Việt bằng bảng nhãn riêng của mock (`report/mock/export/labelsVi.ts`, không dùng `labels.ts` của màn), nên số trong file bằng số trên màn.

### 13. Lịch gửi

- **Lối vào:** `ReportShell` nhận `scheduleType?: DashboardType`; tổng quan Org và màn gộp Training truyền loại của mình, nút "Schedule report" và liên kết "Scheduled reports" chỉ hiện khi `getAccess` có `can_manage_schedules` của loại đó. Đã cân nhắc nút ở mọi màn như prototype (P:810): không chọn vì lịch gắn với nhóm, không với màn đang xem, và FE:158 chỉ đặt ở tổng quan.
- **Form:** `ScheduleFormModal` trên `BaseModal` với react-hook-form + zod (quy ước form của repo): `HookFormSelectAntd` cho Dashboard type (chỉ loại có `can_manage_schedules`) và Groups (`mode="multiple"`, nhãn là đường dẫn từ gốc lấy từ `getFilterOptions(field=group)` như `OptionFilter`, nhóm lưu trữ không có trong danh sách), `HookFormRadioGroup` cho Frequency, `HookFormSelectAntd` cho Send day, `HookFormSwitch` cho Status (chỉ khi sửa), hộp Recipients chỉ đọc. Đổi Frequency đặt lại Send day. Đã cân nhắc drawer như prototype (P:1308): theo D12 dùng modal; Segmented cho Frequency không có trong `@ops/ui` (`PrimarySegmented` là của Group, FE câu 18), nên dùng radio.
- **Danh sách:** trang `ScheduleListPage` trên `PageLayouts`, `Table` không phân trang server nếu Backend trả hết (BEd:485 có phân trang: dùng `useTablePaging`), cột theo spec; Status là antd `Switch` (không có wrapper ngoài form; `HookFormSwitch` cần form control) gọi `updateSchedule({status})`, đang lưu thì `loading`, lỗi thì không đổi và toast; Edit, Delete qua `BaseActionCellV2`; Delete qua `ConfirmModal`. Không cập nhật lạc quan (D12).
- Sau khi tạo lịch, chuyển tới `/operation-dashboard/schedules` (AC10.1 "hiện trong danh sách lịch gửi"; prototype P:1324).

### 14. Points và Activity là capability riêng

Tạo `uplnd/dashboard-sis/organization-activity` thay vì sửa `organization-report`: khối có nguồn dữ liệu, bộ lọc (áp vào `occurred_at`, bỏ qua bộ lọc khoá) và trạng thái (Gamification) riêng, phụ thuộc LMS-F001 và phát hành độc lập (bảng Unit của PRD); Backend cũng tách module `organization-activity`. Gộp vào `organization-report` sẽ làm spec đó lẫn hai cách tính khác nhau.

- `ActivityBlock` đặt cuối `OrgOverviewPage` và `OrgGroupPage`, query riêng (D19) với khoá không chứa `course_ids`, `course_category_ids`, `class_ids`, nên đổi các bộ lọc đó không tải lại khối. Năm ô dùng `MetricGrid` generic với dòng so sánh bên dưới (`ActivityCompare`, GAP P:983). Hai danh sách dưới `BaseTabs` By group / People; tab và lọc người có hoạt động trên URL (`act_view=groups|people`, `act_only=1`), bấm People with Points or Activities đặt cả hai.
- Frontend chỉ định dạng số Backend trả (khoảng liền trước, phần trăm), không tự tính (D19 giả định).
- **Tenant chưa có Gamification (LMS-F001 chưa chạy):** Backend trả 0 kèm `not_enabled_in_range` (BEd:190); khối vẫn hiện với ghi chú chưa bật. Mock có `__mock_gami=never`.
- Points vào file xuất của tổng quan và chi tiết nhóm (BR9.1, AC9.1): mock `export-data` của `ORG_OVERVIEW`, `ORG_GROUP_DETAIL` thêm các phần Points.

### 15. Dọn các Minor M5 đến M11

Nguồn: `docs/superpowers/reports/2026-11-27-dashboard-sis-organization-report-ui-verify.md:65-72`, chi tiết `ops-fe/.superpowers/sdd/2026-11-26-dashboard-sis-organization-report-ui/final-review.md:108-127`.

| Mục | Quyết định |
|---|---|
| M5 comment cũ ở `DashboardReportAPI.ts:2-3` | Viết lại: "đường dẫn theo bảng API trong design Backend; controller chưa có trên nhánh" |
| M6 `useOrgGroups`, `useOrgGroupChildren`, `useOrgDrill`, khoá `orgGroups`, `orgChildren`, `orgDrill` không dùng | Xoá |
| M7 breadcrumb "Organization Report" ở chi tiết nhóm bỏ mất bộ lọc | Dựng từ `carrySearch()`; spec sửa "Chi tiết một nhóm" |
| M8 bỏ một trong hai nhóm thì chuyển trang | Chỉ mở nhóm khi ô Group đang trống và chọn đúng một; spec sửa "Chọn nhóm ở bộ lọc Group" |
| M9 chữ ngoài `labels.ts` | Chuyển vào `labels.ts` (và file nhãn Training, Schedule, Activity) |
| M10 nhãn sidebar "SIS Operational" | Không sửa mã: nhãn này cũng là nhãn của người dùng SIS hiện có. Chuyển câu hỏi cho PO/Design (Open Questions) |
| M11 mock trong bundle production | Xem dưới |

**M11:** giữ mock sau cờ `VITE_REPORT_MOCK` nhưng không để nó vào bản build không bật cờ:
- barrel `features/dashboard/src/index.ts` thôi export mock; mock có entry riêng `features/dashboard/src/report/mock/index.ts`, `DashboardReportMockAPI` import entry đó (subpath hoặc alias mà repo cho phép, ghi vào ghi chú task);
- `apps/ops-fe/src/index.tsx` thôi import tĩnh `DashboardReportMockAPI`; thay bằng `DashboardReportLazyMockAPI` mỏng, mỗi method `await import('./DashboardReportMockAPI')` rồi gọi tiếp. Lựa chọn `import.meta.env.VITE_REPORT_MOCK === 'true' ? Lazy : Real` được Vite thay hằng lúc build nên nhánh mock bị loại cùng chunk của nó; khi bật cờ thì chunk chỉ tải ở lần gọi đầu.
- Kiểm: build không bật cờ rồi tìm một tên người riêng của seed trong `dist/`: 0 kết quả; build bật cờ thì màn chạy như trước.

Đã cân nhắc bỏ hẳn mock khỏi nhánh (change nối API làm): không chọn vì PO, QA còn cần xem trên preview tới khi nối API; và cách trên làm được ngay mà không đổi màn.

### 16. Dùng lại component của `@ops/ui` theo nhóm task

Danh mục: `ops-fe:.claude/inventory/01-ui.md`, `ops-fe:.claude/rules/05-ui-and-styling.md`. Màu chỉ từ token (`var(--bs-primary)`, `var(--up-color-primary)`) và lớp `StatusBadge`; không hex (hook `design-system-guard` chặn).

| Nhóm task | Dùng lại | Mới và lý do |
|---|---|---|
| 1-7 (đã làm) | xem mục 0.8 | xem mục 0.8 |
| 11 tổng quát hoá | `MetricTile`, `MetricGrid`, `ReportFilterBar`, `DrillDrawer` (trên `BaseDrawer`), `BaseSelect` | không |
| 12 lối vào | `ChartTypePicker` có sẵn, `PermissionRoute`, `withAuthComponents` | không |
| 13 form vai | `CreateEditLayout` (`disabled`, `customPrimaryButton`), `Collapse` như các nhóm quyền có sẵn, `HookFormSwitch`, `HookFormRadioGroup`, `InfoTooltip`, `Tooltip`, `ButtonPrimary` | `DashboardReportPermissionSection`: `HookFormCheckBoxGroup` chỉ nhận danh sách key, không đặt được radio cạnh một quyền (FE:224); `RolePermissionGroups`, `useRolePermissionCatalog` chỉ là phần tách ra từ `AddRole` |
| 14 drawer | `DrillDrawer`, `BaseSelect`, `Table`, `StatusBadge`, `RateBar`, `ProfileLink` | `TrainingDrillDrawer`, `TestDrillDrawer`, `SectionDrillDrawer`, `TrainingDrillHost`: nối `DrillDrawer` với tham số `drill_*` và cột riêng |
| 15-17 ba màn U4 | `ReportShell`, `ReportBlock`, `BaseTabs` (không dùng antd `Tabs`), `Table` + `useTablePaging`, `BaseTextField` có debounce, `StatusStackBar`, `InfoTooltip`, `RateBar`, `OptionFilter`, `DateRangeFilter` | `AssessmentCell`: kit không có ô ghép điểm và nhãn kết quả, ghép từ chữ và `StatusBadge`; các bảng là cấu hình cột trên `Table` |
| 18 liên kết chéo | `Link` của React Router với lớp liên kết đang dùng ở bảng Org | không |
| 19-20 U13 | `MetricGrid`, `Table`, `StatusBadge`, `ButtonSecondary`, `Tooltip`, `RateBar` | `ScoreDistribution`: kit không có biểu đồ cột; các biểu đồ ở `features/dashboard/src/components/charts/` gắn kiểu dữ liệu lịch học (`bar-chart/index.tsx:20-38`) |
| 21-22 U14 | `Table` (`expandable`), antd `Progress` như `RateBar`, `StatusBadge`, `Tooltip`, `InfoTooltip`, `drillProps` | `AnswerDistribution`: kit không có thanh ngang kèm nhãn và nút; `QuestionCell`, `CorrectRateCell`, `SelectedAnswerCell` là hàm render cột |
| 23 xuất Excel | `ButtonSecondary`, `Tooltip`, `BaseModal`, `toast` của repo | `ExportButton`, `ExportWaitModal`: `ProcessingModal` không có nút Cancel (mục 12) |
| 24 lịch gửi | `PageLayouts`, `BaseModal`, `HookFormSelectAntd`, `HookFormRadioGroup`, `HookFormSwitch`, `Table`, `BaseActionCellV2`, `ConfirmModal`, `ButtonPrimary` | antd `Switch` trên dòng: không có wrapper ngoài form; `ScheduleFormModal`, `ScheduleListPage` là ghép wrapper |
| 25 nhật ký | `PageLayouts`, `Table` + `useTablePaging`, `Tooltip`, `ReportBlock`, `PageAccessDenied` | `SuperAdminRoute`: `PermissionRoute` không chặn được người có permission khác; `AuditLogPage` là ghép wrapper; `formatAuditTarget` là hàm thuần |
| 26 Points | `MetricGrid`, `BaseTabs`, `Table`, `ReportBlock`, `ProfileLink`, `InfoTooltip` | `ActivityCompare`: dòng "Previous ... · Change ..." dưới ô, kit không có |
| 27 dọn | không | không |

### 17. Nhãn và lỗi

- Nhãn màn ở `report/constants/labels.ts` và các file nhãn theo phần (`labels.training.ts`, `labels.schedule.ts`, `labels.activity.ts`) khi vượt 300 dòng, lấy từ bảng nhãn PRD:232-298 và câu của từng story; chỗ chưa có chuỗi đánh `TODO(copy)`.
- `404|650007` theo đối tượng: "This course doesn't exist or has been removed.", "This class doesn't exist or has been removed.", "This test doesn't exist or has been removed." (`TODO(copy)`).

### 18. Lệch có chủ ý so với PRD v1.4, tech design và Backend

1. Không có cảnh báo số liệu cũ (AC1.5) và màn "đang tính lần đầu" (mục 0.1, theo hợp đồng Backend).
2. Đi sâu ở màn gộp không có `course_id` (theo PRD, lệch Backend; mục 4).
3. Chủ đề nhiều-nhiều (theo PRD, lệch Backend; mục 11).
4. Tab By section luôn hiện (lệch D14; mục 10).
5. Phân bố đáp án là dòng mở rộng (lệch đề xuất popover của D11; mục 11).
6. Menu Dashboard hiện với người chỉ có quyền báo cáo, khác design ban đầu của phần Org (mục 0.6).
7. Nhật ký xuất: PRD cấm ghi khi huỷ hoặc dựng file lỗi, Backend ghi ngay khi lấy dữ liệu xong (BEd:431). Frontend không sửa được; ghi vào mục 19.
8. AC2.1 "hệ thống kiểm khi lưu, kể cả không qua giao diện" quyền bật chưa có phạm vi: không có dạng dữ liệu đó (phạm vi là chọn key `_all` hay `_branch`), nên chỉ Frontend chặn (FE D18; mục 20).

### 19. Cần BE bổ sung (một danh sách cho cả change)

Ghi ở chỗ gọi bằng `TODO(be-contract)` và gửi Tech PIC Backend:

**Chung**
1. DTO response của mọi endpoint Organization, Training, export, schedule, activity (tên trường); kiểu Frontend hiện là bản tạm `TODO(be-contract)`, kể cả định dạng `as_of`.
2. `GET /reports/filter-options`: tham số `course_id` để giới hạn `field=class` theo khoá; tra theo id (`ids[]`) hoặc trả nhãn của giá trị đã chọn, để ô lọc hiện tên thay id sau khi tải lại trang (I4 của review cuối).
3. Organization Report: `organization/members` thêm `search`, `sort_by`/`sort_order`; `organization/courses` thêm `sort_by`/`sort_order`; `organization/groups/:id` không cần `has_children` (Frontend ẩn bảng nhóm con khi rỗng).

**Training**
4. `GET /reports/training/drilldown`: `course_id` tuỳ chọn, thêm `group_id`, `class_id` tuỳ chọn; mỗi dòng có `course_id`, `course_name` khi không lọc theo khoá.
5. `GET /reports/classes/:id`: thêm `class_name`, `course_id`, `course_name`, `course_category`.
6. Cờ `can_view_organization_report` ở `training/overview` hoặc `training/groups`.
7. `courses/:id/tests` và `tests/:quiz_id`: `name`, `kind`, `question_type`, `manual_grading`, `scored`, `max_score`, `pass_mark`, cờ phần tự luận không chấm; danh sách `sort_by` hợp lệ.
8. `tests/:quiz_id/students`: `result` (`PASSED|FAILED|NA|null`), `test_status`, tham số `score_bucket` (0-9); `404|650007` khi bài không thuộc khoá.
9. `GET /reports/courses/:id`: `section_count` nếu muốn ẩn tab By section.
10. Câu hỏi: `topics[]` nhiều-nhiều (hoặc PO sửa PRD về một chủ đề); `topics[]` mức phản hồi tính trên cả bài; sort `correct_rate` đặt câu tự luận cuối cả hai chiều; bảng giá trị `qType`, hình dạng `selected_answer`.

**Xuất Excel**
11. `DashboardExportQueryDto` nhận đủ tham số của bộ lọc drawer và danh sách: `search` (màn gộp), `class_id`, `group_id` (drawer trạng thái), `score_bucket`, `answer_id`, `blank_only`.
12. Báo vượt giới hạn dòng bằng một mã lỗi riêng (422 kèm mã `6500xx`) trước khi trả dữ liệu, và chốt giới hạn (câu hỏi mở 3).
13. Không ghi nhật ký `EXPORT` khi người dùng huỷ sau khi dữ liệu đã về hoặc khi Frontend dựng file lỗi: ví dụ tách thành `POST /reports/export-logs` Frontend gọi sau khi tải file xong, hoặc PO chấp nhận lệch.
14. Xác nhận tên cột và giá trị tiếng Việt trong `sections[]`, và `header` có `as_of` để Frontend đặt tên file.
15. Xác nhận `ORG_MEMBERS`, `ORG_ACTIVITY_MEMBERS` có cần không (Frontend không có màn riêng cho chúng).

**Lịch gửi và Points**
16. `GET /reports/schedules`: mỗi lịch có nhóm kèm `path`, `is_archived`; người đặt kèm `is_locked`; mã lỗi khi danh sách nhóm rỗng hoặc có nhóm lưu trữ.
17. `organization/activity*`: xác nhận Backend trả `previous`, `change_percent` và khoảng liền trước (Frontend không tự tính); `first_enabled_on` khi chưa từng bật là `null` kèm `not_enabled_in_range`.

**Phân quyền và nhật ký (US2)**
18. `GET /reports/audit-logs`: chưa có DTO (không có thư mục `dto/dashboard/audit`). Frontend cần mỗi dòng `id`, `created_at` (kèm múi giờ tenant), người làm `{id, full_name}` hoặc `null` khi là hệ thống, `action` (`DashboardLogAction`), `dashboard_type`, và `target` có cấu trúc theo việc: vai kèm phạm vi trước, sau; `screen` (`DashboardExportScreen`), tab, tên đối tượng đang mở và bộ lọc đã áp dạng nhãn đã phân giải (tên nhóm, người, khoá thay id); các nhóm, nhịp, ngày gửi của lịch; nhóm và người nhận của lần gửi. Phân trang `page`, `page_size`, `total`. Nếu Backend chọn trả sẵn một chuỗi Target thì phải là tiếng Anh (BR0.28), Frontend bỏ `formatAuditTarget`.
19. Cách Frontend biết người xem là `superadmin` (FE câu 19): tạm dùng `role.code === 'superadmin'` trong `profileMe` như `usePermissions`; nếu Backend thêm cờ ở `GET /reports/access` thì đổi một chỗ ở `SuperAdminRoute`.
20. `permissionsDetail`: xác nhận nhóm `dashboard_report` và bốn key nằm trong danh mục (Frontend ẩn chúng khỏi ô chọn thô và tự vẽ hai hàng); mã lỗi (`error.code`) của `DashboardScopeConflictException` (422) và `DashboardAdminScopeImmutableException` (400) để form hiện đúng câu.
21. Xoá một vai đang có quyền báo cáo (`removeRole`) ghi dòng Revoke access hay không, và Target ghi tên vai lúc xoá.

### 20. Form vai: hai hàng quyền báo cáo ghi ra bốn permission

Hai capability riêng `report-access` (form vai) và `report-audit-log` (nhật ký) thay vì một: khác người dùng (người quản lý phân quyền và `superadmin`), khác feature của `ops-fe` (`features/role` và `features/dashboard`), khác nguồn dữ liệu (API vai có sẵn và `GET /reports/audit-logs`), và nhật ký còn nhận dòng từ xuất Excel, lịch gửi; gộp sẽ buộc hai phần phải nghiệm thu cùng nhau.

Theo FE D18: khối Dashboard có hai hàng (Organization Report, Training Report), mỗi hàng `HookFormSwitch` và, khi bật, `HookFormRadioGroup` Data scope (Entire company, My branches) không chọn sẵn, kèm `InfoTooltip` chữ của PRD. Giá trị form `report: {ORGANIZATION, TRAINING}: {enabled, scope?}`; `toReportKeys` ra đúng một key mỗi hàng bật, `toReportRows` dựng lại từ permission của vai (có cả `_all` và `_branch` thì lấy Entire company, theo BR3.4, và lần lưu sau chỉ gửi `_all`, gỡ xung đột cũ).

- **Tách `AddRole` trước (FE câu 10).** `renderCollapseItems` sang `RolePermissionGroups.tsx`, phần nạp danh mục sang `useRolePermissionCatalog.ts`. Bốn key bị lọc khỏi danh mục **trước** khi đánh index nhóm, vì `groups.${index}` gắn với vị trí nhóm (AddRole:68-75); nhóm `dashboard_report` rỗng sau lọc thì bỏ. Đã cân nhắc chỉ ẩn bằng CSS: index lệch khi Backend thêm nhóm và payload vẫn mang key thô.
- **Chặn lưu.** zod `superRefine` báo "Select a data scope for every enabled dashboard permission."; nút Save mờ qua `disabled` của `CreateEditLayout`, tooltip "Select a data scope for this permission." qua `customPrimaryButton` (`Tooltip` bọc `ButtonPrimary`). Backend không kiểm điều này (lệch 8, mục 18).
- **Vai `superadmin`.** Nhận theo `roleData.code === CODE_ADMIN.SUPER_ADMIN`: hai hàng khoá ở bật, Entire company, không gửi key (Backend trả 400 nếu gửi).
- **Nguồn giả không chạm API vai thật.** `IDashboardReportAPI` thêm `getRoleReportPermissions(role)`, `roleReportPayloadKeys(keys)`, `saveRoleReportPermissions(roleCode, roleName, before, after)`. Bản thật: đọc key từ `role.permissions`, trả nguyên key để đi trong payload vai, lưu không làm gì. Bản giả: lưu theo mã vai trong biến module, trả `[]` để payload vai không mang key mà `staging` chưa biết, và ghi `GRANT`/`REVOKE`/`CHANGE_SCOPE` theo chênh lệch vào kho nhật ký giả. Mã vai thay id vì vai mới chưa có id trước khi lưu. Đã cân nhắc gửi thẳng key lên API vai khi chạy giả: Backend `staging` chưa có bốn permission nên có thể từ chối hoặc ghi rác vào `casbin_rule`; đã cân nhắc chèn nhóm giả vào `permissionsDetail`: phải sửa `RolesAPI` dùng chung.
- Lỗi lưu: giữ form, báo theo `notifySaveError` có sẵn (422) và interceptor (400); mã lỗi riêng chờ mục 19 câu 20.

### 21. Nhật ký thao tác: màn chỉ đọc của `superadmin`

- **Nơi đặt và route.** `features/dashboard/src/report/audit-log/`, route `/operation-dashboard/audit-log` (FE:170), hằng `AUDIT_LOG_ROUTES`. Guard `SuperAdminRoute` mới dùng `adminPermission`, fallback `PageAccessDenied`; không dùng `PermissionRoute` vì người có permission báo cáo sẽ lọt (BEd:139 cho cả bốn permission vào endpoint rồi mới kiểm `superadmin` trong service).
- **Menu.** Mục con "Activity log" dưới Dashboard trong `useMenuData`, `showMenu` theo `adminPermission`; mục "SIS Operational" đổi `active` để không sáng ở route này. Vị trí chờ Design PIC.
- **Bảng.** `Table` `isSetSearchParams={false}` + `useTablePaging`, mới nhất trước, không sort, lọc, tìm (PRD: ngoài phạm vi US2). Time theo `format.ts` chung; User là họ tên hoặc "System"; Action theo bảng nhãn PRD (10 giá trị `DashboardLogAction`); Target dựng bằng hàm thuần `formatAuditTarget(row)` theo loại việc, tiếng Anh, rút gọn một dòng kèm `Tooltip` đủ nội dung. Nhãn màn xuất lấy từ một bảng `DashboardExportScreen` → tên màn tiếng Anh dùng chung với mục 12. Rỗng và lỗi qua `ReportBlock` ("No activity has been logged yet.").
- **Kiểu tạm.** `IAuditLogRow` với `target` là union theo việc (mục 19 câu 18), `TODO(be-contract)`. Đã cân nhắc chờ Backend trả chuỗi sẵn: không làm được màn giả, và chuỗi phải tiếng Anh trong khi file và email tiếng Việt.
- **Dữ liệu giả.** Kho `report/mock/audit/store.ts` (biến module, như lịch gửi, mục 8) có khoảng 40 dòng mẫu trong 12 tháng gần nhất đủ mười việc; form vai (mục 20), mock `export-data` (khi trả dữ liệu, như Backend BEd:431) và mock lịch gửi (đặt, sửa, tắt, bật, xoá) ghi thêm dòng. Giữ 12 tháng là việc của Backend; màn hiện mọi dòng Backend trả.

### 22. Giao diện theo prototype bản màu

**Quyết định (chỉ thị của người dùng, 2026-11-27):** "UI khớp prototype nhất, logic thì follow theo PRD". Bố cục và vẻ ngoài của mọi màn báo cáo bám sát prototype bản màu (`upbase-aidlc/aidlc/spaces/uplnd/intents/261126-report-dashboard-prototy/prototype/index-color.html`, gọi tắt PC); hành vi theo PRD và spec. Chỗ PRD im lặng thì theo PC. Lý do: màn Org đã làm (`c3ca17fe7`) đặt mọi khối thẳng trên nền xám của `PageLayouts`, không có card trắng, nên `ButtonSecondary` (nền `--bs-gray-100`) trông như chữ thường; Export là nút phụ mờ trong khi PC là nút chính có biểu tượng Excel; không có nút Search, nút Filter; ô chỉ số không có biểu tượng tô màu. Task 11.4 dựng phần dùng chung theo mục này và **sửa lại giao diện các màn Org đã làm** (tổng quan, chi tiết nhóm, drawer); nhóm 14 đến 26 dùng đúng các component dưới đây, không tự dựng card, đầu card, ô chỉ số riêng.

**Đổi hành vi bộ lọc (PRD không nói, theo PC `applyFilters` P:720-733):** chọn ở ô lọc chỉ đổi giá trị **chờ áp** giữ cục bộ trong `ReportFilterBar`; bấm **Search** mới kiểm và ghi URL một lần (replace), bấm **Clear filters** xoá mọi tham số lọc và `drill*` trên URL và đặt giá trị chờ về trống. URL đổi từ ngoài (tải lại, dán đường dẫn, Back, liên kết chéo) thì giá trị chờ đồng bộ lại theo URL. Quy tắc PRD giữ nguyên: khoảng ngày chỉ áp khi đủ hai ngày hợp lệ và from ≤ to (sai thì không ghi gì, giữ bộ lọc đang áp, hiện câu PRD dưới ô); ngày sau hôm nay vẫn bị mờ. Chọn đúng một nhóm khi ô Group đang áp trống rồi bấm Search thì mở chi tiết nhóm đó, mang theo các bộ lọc chờ áp khác (mục 15 M8). Các scenario spec viết "chọn ..." được hiểu là "chọn rồi bấm Search"; không câu SHALL nào đổi nên không sửa spec (`report-shell` "Bộ lọc chung giữ trên URL", "Kiểm khoảng ngày"; `organization-report` "Chọn nhóm ở bộ lọc Group").

**Đặc tả theo phần tử** (số dòng PC là dòng của `index-color.html`):

| Phần tử | PC | Cách làm trong `ops-fe` |
|---|---|---|
| Đầu màn | `.ph` breadcrumb + h1 (P:27-31, 854) | `PageLayouts` như cũ. Chi tiết nhóm: tiêu đề trang "Group Detail" (`TODO(copy)`), thêm **card đầu đối tượng** trên card lọc: `card` > `card-body` với tên nhóm (`report-entity__title`, 19.5px/600, `--bs-gray-900`) và `GroupPath` (13.975px/500, `--bs-gray-400`, cấp cuối `--bs-gray-900`/600, liên kết `--bs-gray-600` hover `--up-color-primary`) (P:1023-1024). Màn khoá, lớp, bài của Training dùng cùng card này |
| Card lọc | `.card > .card-b` (P:783-816) | `ReportFilterCard` mới trong `shell/`: `card` > `card-body`, lưới bốn cột (`report-filter-bar`, 2 cột < 1200px, 1 cột < 768px và **ẩn** tới khi bấm Filter); hàng nút cách lưới 16px, hai cụm hai đầu, `flex-wrap`, khe 12px |
| Cụm trái | Clear filters `btn-s`, Search `btn-p` (spinner khi đang tải), Filter `btn-s` + `ki-filter` chỉ < 768px | `ButtonSecondary size='small'` "Clear filters"; `ButtonPrimary size='small'` "Search", `loading` khi query chính đang `isFetching`; `ButtonIconSecondary size='small' iconName='filter'` "Filter" với lớp `d-md-none` |
| Cụm phải | Export Excel `btn-p` + `ki-file-down`; Schedule report `btn-p` + `ki-sms` khi được phép; chữ ẩn < 768px (`.lbl-x`) | `ButtonIconPrimary size='small' iconName='file-down'`, chữ bọc `<span className='d-none d-md-inline'>`. Tới nhóm 23 vẫn `disabled` kèm `Tooltip` `states.exportSoon` như hiện tại (bọc `span` để tooltip chạy trên nút mờ). `ExportButton` của 23.3 dùng đúng nút này (thay `ButtonSecondary` ở mục 12, 16). Schedule report: `ButtonIconPrimary iconName='sms'`, chỉ nhóm 24 gắn vào, theo điều kiện mục 13 |
| Dòng "Updated at" | `.meta` + `ki-time` 16px, 13.975px/500 `--meta`, cách 16px (P:813) | `KTIcon iconName='time'` + nhãn `updatedAt` cũ; lớp `report-filter-card__meta`, màu `--bs-gray-400` |
| Ghi chú | `.callout.info` viền đứt `--inb` + `ki-information-5` (khoảng ngày); `.note` 13px `--sec` + biểu tượng (P:795-800) | `ReportNotes` vào trong card lọc dưới dòng Updated at: câu khoảng ngày là `report-callout` (viền 1px đứt `--bs-gray-300`, bo `--bs-border-radius`, padding 12px 16px, chữ `--bs-gray-900` 13.975px); câu loại lượt không có ngày và ghi chú lọc khoá là `report-note` (13px, `--bs-gray-600`, `KTIcon information-5`). Biến thể cảnh báo `report-callout--warning` viền `--bs-warning` để sẵn (không có trạng thái stale, mục 0.1) |
| Card khối | `.card` trắng, viền `--border`, bo 12px, bóng nhẹ; `.card-h` 70px tiêu đề 17.55px/600 + phụ đề 13.975px `--meta`; `.card-b` padding 24px 29.25px (P:44-50, 269) | `ReportCard` mới trong `block/`: `card report-card mb-6` > `card-header` (`report-card__title` + `report-card__sub` tuỳ chọn, `extra` bên phải) > `card-body`. Bóng và viền lấy từ lớp `card` của Metronic (`$card-box-shadow` đã bằng PC). `ReportBlock` nhận `title`, `subtitle`, `extra` và tự bọc `ReportCard`; trạng thái tải, lỗi, rỗng nằm trong `card-body` |
| Ô chỉ số | `.kpi`: nền trắng, viền `--border`, bo 12px, padding 18px 20px; ô biểu tượng 40×40 bo 10px tô theo loại (`KICON` P:818-836); giá trị 28px/600 `--c-ink`; nhãn 14px `#4B5675` + `ii`; thanh `meter` 6px cho ô %; dòng đơn vị 12px `--mut` (P:270-281) | `MetricTile` vẽ `report-tile__icon report-tone--<tone>` với `KTIcon iconName=<icon> sizeIcon='fs-2'` theo `KPI_ICON[def.icon]`, rồi giá trị, nhãn + `InfoTooltip`, `report-meter` (chỉ khi `format='percent'`, có `def.meter`, giá trị khác `null`), dòng đơn vị. Lưới `report-grid` giữ 5/3/2 cột |
| Khối trạng thái | `statusTile` rộng 2 hoặc 3 ô: tiêu đề + tổng bên phải; thanh xếp chồng 8px khe 4px bo 4px; chú giải 4 cột (chấm 8px vuông bo 2px, tên 12.5px, số 18px/700 bấm được, %); dòng "Behind schedule" chip `t-amber` dưới viền đứt (P:844-853) | `StatusBlock` (11.1) theo đúng hình này. Thứ tự **Completed, In progress, Not started, Overdue** (PC `SORD`: xanh lá và đỏ không đứng cạnh). Màu đoạn vẫn qua `StatusBadge`: Completed `approved`, In progress `active`, **Not started đổi `pending` → `cancel`** (xám như PC), Overdue `reject`; đổi cả badge trong drawer cho thống nhất. Chip Behind schedule: `BaseBadge` lớp `report-tone--amber` |
| Bảng | antd `Table` kit; ô tỷ lệ có thanh 72×6 trong ô, số bên phải (`.cm` P:299-302, `RATECOL` P:1461) | `Table` của `@ops/ui` không đổi. `renderRateBar(v, tone)`: antd `Progress` `size={[72, 6]}` `strokeColor` và `trailColor` là chuỗi token theo cột (completion → green, participation và pass/correct rate → violet, progress → blue) |
| Tab trong card | `.seg` gạch chân đặt ở `card-header` (P:1040-1041) | `BaseTabs` đặt ở `extra`/đầu card (nhóm 15-26) |
| Drawer | rộng 50%, đầu 70px tiêu đề 18px/600, thân padding 24px 29.25px, chân Close `btn-s` + Export `btn-p` + `ki-file-down` (P:863-870) | `BaseDrawer` như cũ nhưng bật chân: `footer` render `ButtonSecondary` "Close" (+ `ExportButton` từ 23.4, thay vị trí "ở dòng context" của mục 12) |
| Rỗng, lỗi | `.empty` giữa card: hình hộp rỗng, chữ `rgba(0,0,0,.45)`, Reload `btn-p` (P:773-781) | `report-state` trong `card-body` với antd `Empty` (`Empty.PRESENTED_IMAGE_SIMPLE`, đã là ngoại lệ ở mục 0.8), chữ `--bs-gray-500`; Reload đổi sang `ButtonPrimary size='small'`. `NO_MANAGED_BRANCH` và lỗi cả trang cũng nằm trong một `ReportCard` |
| Bộ khung số liệu đầu màn | tiêu đề "Company overview" / "My branches" + phụ đề (P:1013); chi tiết nhóm "Group overview" + "<tên> and all its sub-groups" | `ReportBlock title subtitle`; chọn theo `scope` của `useReportAccess()` (query `reportKeys.access()`, nhóm 24 dùng lại). Chuỗi `TODO(copy)` trong `labels.ts` |

**Bảng màu PC → token** (không hex; hook `design-system-guard` chặn hex, `rgb()`, `hsl()`; `color-mix()` chỉ trộn token nên qua hook):

| Biến PC | Giá trị PC | Token `ops-fe` | Giá trị token | Ghi chú |
|---|---|---|---|---|
| `--brand`, `--brand-hv` | `#EF5941`, `#D94A33` | `--up-color-primary`, `--up-color-primary-active` (qua `ButtonPrimary`) | như PC | khớp |
| `--canvas` | `#F9F9F9` | nền của `PageLayouts` (`--bs-gray-100`) | như PC | khớp |
| `.card` nền, viền `--border` | `#fff`, `#F1F1F4` | lớp `card` (`--bs-card-bg`, `--bs-gray-200`) | như PC | khớp; viền ô chỉ số `--bs-gray-200` |
| `--t`, `--c-ink` | `#181C32`, `#071437` | `--bs-gray-900` | `#181c32` | `--c-ink` lấy gần nhất |
| `--th` | `#252F4A` | `--bs-gray-800` | `#252f4a` | khớp |
| `#4B5675` (nhãn ô, chữ tone xám) | | `--bs-gray-700` | `#5e6278` | gần nhất |
| `--sec` | `#78829D` | `--bs-gray-600` | như PC | khớp |
| `--mut`, `--mut2` | `#99A1B7`, `#A1A5B7` | `--bs-gray-500` | `#a1a5b7` | gần nhất |
| `--meta`, `--c-gray` | `#B5B5C3`, `#C4CADA` | `--bs-gray-400` | `#b5b5c3` | khớp / gần nhất |
| `--inb`, `--selb` | `#DBDFE9`, `#E1E3EA` | `--bs-gray-300` | `#e1e3ea` | viền callout info |
| `--c-gray-l` (nền thanh, tone xám) | `#F1F1F4` | `--bs-gray-200` | như PC | khớp |
| `--c-blue` / `--c-blue-l` | `#1B84FF` / `#EFF6FF` | `--bs-info` / `--bs-alert-primary-light` | `#176cdd` / `#eef6ff` | chữ lấy `--bs-info` để trùng màu đoạn In progress (`active`) |
| `--c-green` / `--c-green-l` | `#12A150` / `#EAFFF1` | `--up-color-success` / `--bs-active-light` | `#50cd89` / `#e8fff3` | **không dùng `--bs-success`: theme này đặt nó là xanh dương `#2c9aff`** |
| `--c-red` / `--c-red-l` | `#E8174F` / `#FFEEF3` | `--bs-danger` / `--bs-danger-light` | `#f14c41` / `#fff2f1` | gần nhất |
| `--c-amber` / `--c-amber-d` / `--c-amber-l` | `#F6B100` / `#B87F00` / `#FFF8DD` | `--bs-warning` / `color-mix(in srgb, var(--bs-warning) 70%, var(--bs-gray-900))` / `--bs-warning-light` | `#ffa800` / trộn / `#fff4de` | không có token vàng đậm; trộn để chữ đủ tương phản |
| `--c-violet` / `--c-violet-l` | `#7239EA` / `#F8F5FF` | `--bs-info-active` / `color-mix(in srgb, var(--bs-info-active) 8%, var(--bs-body-bg))` | `#5014d0` / trộn | không có tím trong theme; `--bs-info-active` là màu hover tím của PC. Không lấy màu thương hiệu vì gần đỏ của Overdue |
| callout cảnh báo | `#FFA800` | `--bs-warning` | như PC | khớp |
| đoạn trạng thái (`SCOL`) | green, blue, gray, red | lớp `StatusBadge` `approved`, `active`, `cancel`, `reject` | `#07af17`, `#176cdd`, `#99a1b7`, `#f01919` | màu do lớp có sẵn đặt, không viết trong `report/` |

Lớp tone ở `report.scss`: `report-tone--{blue,green,red,amber,violet,gray}` đặt cả `background-color` và `color` theo bảng trên; `report-meter__fill--{tone}` chỉ đặt màu nền. Trước khi dùng `--bs-alert-primary-light`, `--bs-active-light`, `--bs-info-active` kiểm trong DevTools rằng biến có trên `:root` (Metronic sinh từ `$theme-light-colors`, `$theme-active-colors`); thiếu thì dùng `--bs-info-light`, `--up-color-primary-soft` và ghi vào ghi chú task.

**Không mang sang:** dải "at a glance" (`hero`, P:1002) là GAP PC tự ghi "remove if Design prefers", ngoài PRD; ô chọn loại dashboard ở góc phải (P:855) vì lối vào là lưới chọn (mục 0.6); cột "Enrollment status" thanh nhỏ ở bảng so sánh nhóm (P:959) vì spec `organization-report` cố định cột và Backend không trả số theo trạng thái cho mỗi nhóm; `.dist` cột tím của phân bố điểm nhóm 19 dùng `--bs-info-active` theo bảng trên.

## Risks / Trade-offs

- [Nhánh `feat/ui-report-dashboard` chưa merge; phần Org đã làm còn có thể sửa khi PO, Design duyệt] → Change này chỉ thêm và tổng quát hoá có giá trị mặc định giữ hành vi Org; mỗi nhóm kiểm lại màn Org; nhánh rebase thì rebase theo.
- [Change lớn, 21 nhóm còn lại] → Mỗi nhóm là một phần xem được và kiểm riêng; U13, U14 chỉ thêm phần tử mảng; build có thể dừng sau nhóm 22 (Training xong) mà không hỏng màn.
- [Tách `AddRole` chạm form vai đang dùng cho mọi quyền] → 13.1 tách trước, không đổi hành vi, kiểm tạo, sửa vai không có quyền báo cáo cho payload y như trước; nhánh chưa merge nên không ảnh hưởng `staging`.
- [Trên dữ liệu giả, quyền báo cáo của vai không đổi quyền thật của người xem] → Quyền xem vẫn đến từ `profileMe` và `__mock_scope`; ghi rõ trong báo cáo verify để QA không kỳ vọng thẻ báo cáo đổi theo form.
- [Backend chưa có code; design còn mục "Chờ chốt" (BEd:190-201)] → Kiểu tạm `TODO(be-contract)`; nhờ DI, sửa nằm ở kiểu và mock.
- [Đi sâu ở màn gộp, chủ đề nhiều-nhiều lệch Backend] → Ghi ở mục 18, 19; tắt hoặc thu về một phần tử không đổi cấu trúc.
- [Dữ liệu xuất lớn đi qua một JSON và dựng trên trình duyệt (D8)] → `exceljs` nạp động; giới hạn dòng giả 50.000; số thật chờ câu hỏi mở 3.
- [Nhật ký xuất bị ghi khi huỷ] → Không sửa được ở Frontend; mục 19 câu 13.
- [Giả định Q3, Q9 đến Q14 sai] → Mỗi giả định gói trong một hàm mock có `TODO(Qn)`; chỉ số đổi, giao diện không đổi.
- [Points phụ thuộc Gamification LMS-F001 chưa chạy] → Khối có trạng thái tenant chưa bật; mock dựng dữ liệu theo AC21.
- [`onClick` của cột `recharts` v3 chưa kiểm] → Hàng số bấm được là đường đi sâu chính.
- [M11 đổi cách nạp mock] → Kiểm bằng build có và không bật cờ (tìm tên người của seed trong `dist/`).
- [Prototype chưa duyệt, nhiều chỗ GAP] → Dùng lại `MetricTile`/`StatusStackBar`, đổi bố cục không chạm logic; ghi khác biệt vào báo cáo verify.
- [Codekb `ops-fe` không mô tả `report/` vì nhánh chưa merge] → Dẫn chứng đọc thẳng trên nhánh; sau archive chạy `/comet-codekb refresh`.
- [`ops-fe` không có test tự động] → `typecheck:ops-fe`, `lint:changed`, `build:ops-fe`, script invariant mock và đi màn với `VITE_REPORT_MOCK=true`.

## Migration Plan

Không có dữ liệu hay API thay đổi. **Người dùng chốt:** nhánh `feat/ui-report-dashboard` không merge vào `staging`; PO, Design và QA xem trên local hoặc preview với `VITE_REPORT_MOCK=true`. Merge cùng change nối API thật. Không sửa cấu hình deploy, không cần cờ ẩn thẻ, route hay menu. Gỡ bỏ bằng cách bỏ các commit trên nhánh.

## Open Questions

- M10: nhãn mục con sidebar "SIS Operational" khi người xem chỉ có quyền báo cáo, hoặc đổi chung cho mọi người (PO/Design). Không đổi task.
- Chữ chính thức của các câu đánh `TODO(copy)`: liên kết chéo, câu không tìm thấy theo đối tượng, "This course has no sections.", tooltip cột By test và Correct rate, câu rỗng của danh sách lịch gửi (PO duyệt cùng bản thiết kế).
- Dạng hiển thị phân bố điểm, phân bố đáp án và dòng so sánh của Points (Design PIC); chỉ đổi component hiển thị.
- Trả lời câu hỏi mở 3, 9 đến 14 của PRD (Tech PIC, PO): chỉ đổi số của mock.
- Vị trí mục Activity log (PRD: Design PIC đặt): tạm là mục con dưới Dashboard, chỉ `superadmin`.
- Thứ tự và vị trí khối Dashboard trong form vai (PRD: Design PIC đặt): tạm là khối `Collapse` đầu tiên của cột trái.
- Chữ tooltip, câu lỗi của form vai lấy nguyên PRD; câu lỗi tải nhật ký chưa có (`TODO(copy)`).
