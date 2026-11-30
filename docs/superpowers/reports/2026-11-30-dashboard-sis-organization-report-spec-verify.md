# Spec verify: dashboard-sis-organization-report

Người verify độc lập, 30/11/2026. Đối chiếu `proposal.md`, `design.md`, `tasks.md` và 4 delta spec với code `ops-fe` nhánh `feature/report-dashboard` @ `74fb7d2e8` (range `8f2f17e72..74fb7d2e8`, 30 commit, 73 file). Hợp đồng Backend tham chiếu: `lms-be` `origin/feature/report-dashboard` @ `025ecc0`. Mọi dẫn chiếu `file:line` dưới đây là của `ops-fe` (đường dẫn tương đối trong repo đó), trừ khi ghi `lms-be:`.

Cách làm: đọc spec và code trước, chỉ đọc ghi chú build (`2026-11-30-dashboard-sis-organization-report-build-notes.md`) sau khi đã có kết luận riêng. Không chạy typecheck, build hay lint (theo yêu cầu; bằng chứng nằm trong ghi chú build). `ops-fe` không có unit test cho vùng này, nên độ phủ scenario dựa trên đọc code, cộng với lần chạy trình duyệt mà người dùng báo là ổn.

## Summary scorecard

| Chiều | Kết quả |
|---|---|
| Completeness | 32/32 task `[x]` (`openspec instructions apply`: total 32, complete 32, remaining 0). 31/31 requirement có bằng chứng code (report-access 8, report-shell 9, organization-report 9, report-audit-log 5) |
| Correctness | 31/31 requirement đã có code. Trong đó 22 khớp đầy đủ, 6 khớp nhưng có lệch đã chấp nhận vì chờ BE hoặc LMS-F004, 3 khớp một phần (WARNING). Scenario: 56/60 phủ đầy đủ, 1 phủ một phần, 2 lệch đã chấp nhận vì chờ BE, 1 chưa kiểm được |
| Coherence | D1 đến D10 đều được theo. Lệch: thẻ, menu và route đọc quyền từ `/me`, không từ `GET /reports/access` như proposal ghi; còn một màu cứng `rgba()` trong SCSS của feature |
| Issues | CRITICAL 0 · WARNING 5 · SUGGESTION 9 |

## Completeness

- Task: 32/32 đã đánh dấu xong. Các task kiểm trên trình duyệt (3.2 đến 3.5, 4.1, 4.2, 5.1 đến 5.6, 7.x, 8.x, 9.1) chỉ có bằng chứng là lời báo của người dùng; người verify không chạy lại được.
- Dữ liệu giả đã bỏ (task 2.1): `git grep "IS_REPORT_MOCK\|services/mock\|devSession"` chỉ còn khớp ở `features/group/.../mock-data`, là phần không liên quan của LMS-F002. `auth.ts` và `UserProvider.tsx` không nằm trong diff.
- Mọi `### Requirement:` trong cả 4 delta spec đều có code tương ứng (bảng theo capability ở dưới). Không có requirement nào thiếu code, nên không có CRITICAL.

## Capability: report-access

| Requirement | Bằng chứng | Kết quả |
|---|---|---|
| Gán quyền xem từng loại báo cáo cho vai | `features/role/src/constants/dashboardPermission.ts:18-29,58-66`; `features/role/src/components/roles/add-role/DashboardPermissionRows.tsx:41-53`; `PermissionGroupList.tsx:35-37,80-86`; nhóm `dashboard_report` khớp `lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts:10` | Khớp |
| Phạm vi dữ liệu bắt buộc khi bật quyền | `DashboardPermissionRows.tsx:27-36,67-92`; `AddRole.tsx:196-209` (nút Save mờ kèm tooltip); `roleFormHelpers.ts:27-31` (`422\|650003`) | Khớp |
| Vai quản trị hệ thống có sẵn cả hai loại | `AddRole.tsx:152,164,232`; `DashboardPermissionRows.tsx:29-31,62,84`; `dashboardPermission.ts:58-60` (không gửi key báo cáo cho superadmin, khớp `lms-be:.../dashboard-access.service.ts` `validatePermissions`) | Khớp |
| Lối vào theo quyền ở màn Dashboard | `features/dashboard/src/hooks/useAllowedTiles.ts:14-23`; `pages/chartOptions.ts:43-67`; `pages/index.tsx:132-139,248-253`; `libs/hooks/src/permission/useMenuData.tsx:28-34,206-227,237-257` | Khớp (AC2.4 chưa kiểm được) |
| Chặn mở báo cáo bằng đường dẫn khi không có quyền | `features/dashboard/src/routes.tsx:14-30`; `libs/ui/src/common/permission-route/PermissionRoute.tsx:18-23` (không render con, nên không có request) | Khớp |
| Thay đổi quyền có hiệu lực ở lần tải màn kế tiếp | `hooks/useReportAccess.ts:14-19` (`staleTime 0`, `refetchOnMount 'always'`); thẻ, menu, route đọc `profileMe` (`libs/state/src/context/UserProvider.tsx:160-168`, chỉ gọi `/me` một lần mỗi lần tải app) | Khớp một phần (W4) |
| Màn báo khi phạm vi nhánh không còn nhánh nào | `hooks/useReportBodyState.ts:45`; `hooks/useGroupBodyState.ts:33`; `components/report/StateGate.tsx:11-16,45`; `constants/reportLabels.ts:29-30` | Khớp |
| Số liệu trên màn theo phạm vi của người xem | FE không lọc hay tính lại; mọi số lấy từ response (`apis/report/index.ts`, `OrgOverviewCard.tsx:52-66`); thẻ "My branches" hay "Company overview" theo `scopeOf` (`OrganizationReportPage.tsx:31,66-67`) | Khớp (phần đúng sai thuộc BE) |

Scenario:

| Scenario | Kết quả |
|---|---|
| Bật quyền một loại cho vai | Phủ: `choose` ghi đúng một key, `reportKeysToSave` giữ các key khác |
| Người không có quyền quản lý phân quyền | Phủ: guard có sẵn của màn phân quyền không đổi (`features/role/src/routes.tsx` không nằm trong diff; nút sửa vẫn gate theo `EDIT_ROLES`, `PermissionDetail.tsx:42`) |
| Bật quyền mà chưa chọn phạm vi | Phủ: `AddRole.tsx:196,204`, tooltip "Select a data scope for this permission." |
| Tắt quyền | Phủ: `DashboardPermissionRows.tsx:46-47,67` |
| Hệ thống từ chối khi lưu | Phủ: `roleFormHelpers.ts:27-30`; modal giữ nguyên vì `handleClose` chỉ chạy khi lưu thành công (`AddRole.tsx:71-79`) |
| Mở form của vai quản trị hệ thống | Phủ |
| Người chỉ có quyền Organization Report | Phủ: `useAllowedTiles.ts:19-22` |
| Quản lý là tài khoản học viên | Chưa kiểm được: code menu đúng (`useMenuData.tsx:237-257`), nhưng không có tài khoản học viên vào được Ops trong môi trường (ghi chú build, task 9.3) |
| Vai quản trị hệ thống (Dashboard) | Phủ: `useHasPermission` cho superadmin mọi key; menu trả nguyên item (`useMenuData.tsx:235`) |
| Mở đường dẫn của loại chưa được gán | Phủ |
| Gỡ quyền khi đang mở báo cáo | Phủ với "tải lại" (lấy lại `/me`); xem W4 cho trường hợp chuyển màn không tải lại |
| Đổi phạm vi khi đang mở báo cáo | Phủ: access và dữ liệu đều lấy lại khi mở màn |
| Quản lý không còn phụ trách nhánh nào | Phủ: `StateGate` ẩn mọi số, bảng và danh sách |
| Phạm vi nhánh không thấy chính mình | Phủ ở FE (hiện nguyên số BE trả); kết quả đúng hay sai do BE quyết |
| Nhiều vai áp phạm vi rộng nhất | Phủ ở FE (như trên) |

## Capability: report-shell

| Requirement | Bằng chứng | Kết quả |
|---|---|---|
| Thời điểm tính số liệu ở đầu màn | `components/report/FreshnessBar.tsx:9-14`; `utils/reportFormat.ts:32-45`; `as_of` là giờ tenant (`lms-be:.../dashboard-query.service.ts:344`, `formatInTimezone`) | Khớp |
| Ô chỉ số có cách tính và đơn vị | `components/report/MetricCard.tsx:47-62`; `constants/metricDefinitions.ts:24-102`; `StatusTile.tsx:75-91,139-143` | Khớp một phần (W1) |
| Cách hiện số và tỷ lệ | `utils/reportFormat.ts:11-16` | Khớp |
| Trạng thái đang tải và lỗi tải | `StateGate.tsx:32-43`; `BlockError.tsx:16-26`; loading và lỗi riêng ở `OrgGroupSection.tsx:55-61`, `OrgMemberTable.tsx:103-110`, `OrgCourseTable.tsx:55`, `DrilldownDrawer.tsx:175-182` | Khớp |
| Rỗng theo lý do | `constants/reportLabels.ts:176-181`; `OrgOverviewCard.tsx:73-77`; `StatusTile.tsx:95-98` | Khớp |
| Ngoài phạm vi xem | `services/reportService.ts:22`; `useGroupBodyState.ts:28`; `StateGate.tsx:13` | Khớp |
| Bộ lọc Date range theo ngày ghi danh | `hooks/useReportFilters.ts:69-129`; `components/report/ReportFilterBar.tsx:60-74` | Khớp một phần (W2, W3) |
| Validate Date range | `useReportFilters.ts:56-66,95,124`; `ReportFilterBar.tsx:51-55,81-85` | Khớp (lưu ý W3 về múi giờ) |
| Ghi chú khi đang lọc ngày | `components/report/RangeNotes.tsx:17-31`; `reportLabels.ts:166-169` | Khớp |

Scenario:

| Scenario | Kết quả |
|---|---|
| Mở màn báo cáo ("Updated at 09:15 on 30/11/2026") | Phủ |
| Trỏ vào biểu tượng thông tin của Assigned enrollments | Phủ: `MetricCard` hiện cách tính và "Unit: enrollments" |
| Tên tỷ lệ theo lượt | Phủ: `metricDefinitions.ts:74` "Enrollment completion rate" |
| Tỷ lệ có giá trị ("33.3%") | Phủ |
| Tỷ lệ mẫu số 0 ("No data") | Phủ |
| Số lớn ("1,250") | Phủ |
| Khối đang tải | Phủ: `StateGate` không render con khi đang tải |
| Khối tải lỗi rồi tải lại | Phủ |
| Bộ lọc loại hết | Phủ (`FILTERED_OUT`) |
| Phạm vi chưa có lượt nào | Phủ (`NO_DATA`) |
| Mở đường dẫn tới nhóm ngoài phạm vi | Phủ |
| Mở màn lần đầu | Phủ: không có `date_from`/`date_to` thì không gửi, response không có `date_range` nên không có ghi chú |
| Chọn một khoảng (bấm Search) | Phủ: `apply` ghi lên URL, query key đổi nên các khối tải lại |
| Ngày tương lai bị làm mờ | Phủ một phần: `disabledDate` so với `todayIso()` theo giờ trình duyệt, không theo giờ tenant (W3) |
| Chỉ điền ô bắt đầu | Phủ (`validateRange`); với RangePicker, trường hợp này chủ yếu đến từ URL |
| Ngày bắt đầu sau ngày kết thúc | Phủ: lỗi bản nháp không áp, URL giữ khoảng cũ |
| Đường dẫn có ngày tương lai | Phủ: `rangeError` hiện câu, `serviceFilters` bỏ khoảng ngày (cùng lưu ý W3) |
| Có lượt không có ngày ghi danh | Phủ |
| Xoá khoảng ngày | Phủ |

## Capability: organization-report

| Requirement | Bằng chứng | Kết quả |
|---|---|---|
| Tổng quan 13 chỉ số | `metricDefinitions.ts:24-102` (13 key); `OrgOverviewCard.tsx:11-25,71-79`; `OrganizationReportPage.tsx:60-74` | Khớp |
| Bảng so sánh nhóm | `components/report/OrgComparisonTable.tsx:10-15,48-128`; `OrgGroupSection.tsx:25-69`; cột sắp có trong `lms-be:.../dashboard-organization-query.dto.ts` `DASHBOARD_ORG_GROUP_SORT_COLUMNS` | Khớp |
| Chi tiết một nhóm | `pages/OrganizationGroupPage.tsx:28-112`; `components/report/GroupPath.tsx:15-37` | Khớp, có lệch đã chấp nhận (Q10: chỉ "All groups" bấm được) |
| Bảng nhóm con | `OrgGroupSection.tsx:29,44-49` | Khớp, có lệch đã chấp nhận (không có `has_children`) |
| Danh sách người của nhóm | `components/report/OrgMemberTable.tsx:14-20,62-82,92-102`; `constants/reportFlags.ts:6`; `reportService.ts:53-55` | Khớp, có lệch đã chấp nhận (Q1: ẩn ô tìm) |
| Danh sách khoá của nhóm | `components/report/OrgCourseTable.tsx:45-53` | Khớp |
| Đi sâu từ một chỉ số đếm | `components/report/DrilldownDrawer.tsx:57-63,105-152,158-165`; `OrgOverviewCard.tsx:56,64`; `StatusTile.tsx:53-54` | Khớp, có lệch đã chấp nhận (Q11: mọi dòng "No due date") |
| Mở hồ sơ học tập của một người | `components/report/LearnerNameLink.tsx:13-35`; `hooks/useLearnerProfile.ts:20-37` | Khớp, có lệch đã chấp nhận (dùng trang học viên có sẵn thay hồ sơ LMS-F004) |
| Hồ sơ không theo khoảng ngày | `LearnerNameLink.tsx:28-34`; `reportLabels.ts:137-138` | Khớp |

Scenario:

| Scenario | Kết quả |
|---|---|
| Mở tổng quan | Phủ: 13 ô, coverage qua `formatPercent` ra "80.0%" |
| Lọc theo khoảng ngày | Phủ |
| Thứ tự mặc định và sắp theo cột | Phủ: mặc định `name ASC`, bấm cột gửi `sort_by` và `ASC`/`DESC` lên server |
| Ghi chú dưới bảng | Phủ (câu luôn hiện, xem S1) |
| Tenant chưa có cây nhóm | Phủ: `noGroups` khi không lọc và `empty_reason` khác `NO_DATA`; khối chỉ số vẫn hiện (S6 nêu một ca biên) |
| Bấm tên nhóm | Phủ: `groupLink` mang `search` của URL |
| Mở một nhóm | Phủ |
| Bấm một cấp của đường dẫn | Lệch đã chấp nhận (Q10): BE trả `path` là chuỗi tên, không có id từng cấp |
| Nhóm có nhóm con | Phủ (số dòng do BE trả) |
| Nhóm không có nhóm con | Phủ: card trả `null` khi `total === 0` |
| Thứ tự mặc định (danh sách người) | Phủ: `overdue_count DESC` |
| Tìm theo họ tên | Lệch đã chấp nhận (Q1): ô tìm ẩn sau `REPORT_MEMBER_SEARCH_ENABLED = false`, không gửi `search` |
| Xem danh sách khoá | Phủ: đủ năm cột |
| Bấm số lượt quá hạn | Phủ: tiêu đề "Overdue enrollments: 4", mỗi lượt một dòng |
| Bấm chỉ số đếm người | Phủ: mỗi người một dòng, người không có lượt thì các ô để trống (`stacked` trả `""`) |
| Ô tỷ lệ không bấm được | Phủ: `drillable` loại các ô tỷ lệ |
| Mở được hồ sơ | Phủ, với trang học viên có sẵn |
| Hồ sơ không mở được | Phủ: 404 báo câu theo spec, người xem vẫn ở danh sách |
| Đang lọc khoảng ngày (tooltip tên người) | Phủ |

## Capability: report-audit-log

| Requirement | Bằng chứng | Kết quả |
|---|---|---|
| Chỉ vai quản trị hệ thống mở được nhật ký thao tác | `components/report/SuperAdminRoute.tsx:11-17`; `routes.tsx:33-37,57-58`; `useMenuData.tsx:252`; `pages/AuditLogPage.tsx:65` (BE trả `403\|650002`, `lms-be:apps/ops/src/dashboard/audit/dashboard-audit.service.ts`) | Khớp |
| Bảng nhật ký thao tác | `AuditLogPage.tsx:16-48,72-88`; BE sắp `created_at DESC` (`dashboard-audit.service.ts:61-62`) | Khớp |
| Nhãn tiếng Anh của Action | `constants/auditLabels.ts:14-25` (đủ 10 nhãn) | Khớp |
| Target theo loại thao tác | `auditLabels.ts:40-68` | Khớp cho GRANT, REVOKE, CHANGE_SCOPE, có lệch đã chấp nhận (hiện mã vai thay tên vai); EXPORT và SCHEDULE_* hiện thô kèm `TODO(api)` theo D10, vì BE chưa ghi các dòng này |
| Trạng thái rỗng và lỗi của nhật ký | `auditLabels.ts:8`; `AuditLogPage.tsx:69-71,87` | Khớp |

Scenario:

| Scenario | Kết quả |
|---|---|
| Người có quyền báo cáo nhưng không phải quản trị hệ thống | Phủ |
| Vai quản trị hệ thống mở màn | Phủ |
| Thứ tự và phân trang | Phủ (phân trang ở server) |
| Dòng do hệ thống làm | Phủ: "System" khi `actor` là null |
| Dòng gán quyền | Phủ: Target là "<mã vai> · Organization Report · Entire company" (mã vai: lệch đã chấp nhận) |
| Dòng đổi phạm vi | Phủ: "<mã vai> · Organization Report · Entire company → My branches" |
| Chưa có dòng nào | Phủ |

## Issues

### CRITICAL

Không có.

### WARNING

1. **W1. Bốn số trạng thái và Behind schedule không có tooltip cách tính kèm đơn vị riêng.** `features/dashboard/src/components/report/StatusTile.tsx:75-91` gom Not started, In progress, Completed, Overdue dưới một tooltip chung ("Each counted enrollment is in exactly one status…"). Câu cách tính riêng của từng số có sẵn trong `metricDefinitions.ts:49-72` nhưng không được hiện. Tooltip của Behind schedule (`StatusTile.tsx:139`) chỉ có câu cách tính, thiếu dòng "Unit: enrollments". Requirement "Ô chỉ số có cách tính và đơn vị" nói mọi chỉ số có tooltip hai dòng. Khuyến nghị: thêm biểu tượng thông tin cho từng mục của legend, dùng `METRIC_DEFINITIONS[key].definition` và `UNIT_TEXT`; với Behind schedule, đổi `title` thành hai dòng như `MetricCard`.
2. **W2. Bộ lọc không có nhãn "Date range".** `ReportFilterBar.tsx:62-72` vẽ `RangePicker` chỉ với placeholder "Start date" và "End date". `REPORT_LABELS.dateFilterTitle` ('Date range', `reportLabels.ts:141`) không được dùng ở đâu. Spec (requirement "Bộ lọc Date range theo ngày ghi danh") và PRD dòng 1741 đều nói nhãn "Date range". Khuyến nghị: truyền `label={REPORT_LABELS.dateFilterTitle}` cho `RangePicker` (wrapper có prop `label`, `libs/ui/src/base/rangeDateTime/RangePicker.tsx:16`), hoặc đặt placeholder là "Date range", nếu Design muốn giữ mẫu thanh lọc không nhãn.
3. **W3. "Hôm nay" lấy theo giờ trình duyệt, không theo giờ tenant.** `hooks/useReportFilters.ts:47-50` (`todayIso`) được dùng cho `disabledDate` (`ReportFilterBar.tsx:69`) và để validate khoảng ngày đến từ URL. Spec nói theo múi giờ tenant. Khi giờ trình duyệt khác giờ tenant, một ngày có thể bị mờ sai hoặc cho chọn sai. BE vẫn chặn bằng `422|650008`, và màn hiện "Dates after today can't be selected." (`StateGate.tsx:15`), nên lỗi không gây hỏng màn. Khuyến nghị: lấy múi giờ tenant (từ tenant context của `/me`, nếu có) để tính hôm nay, hoặc ghi rõ đây là giới hạn đã chấp nhận.
4. **W4. Thẻ, menu và route đọc quyền từ `/me` lúc tải app, không từ `GET /reports/access`.** Proposal ghi "Thẻ hiện theo `GET /reports/access`". Code thì dùng `useHasPermission`, tức `profileMe` (`hooks/useAllowedTiles.ts:14-23`, `libs/hooks/src/permission/useMenuData.tsx:28-34`, `PermissionRoute`), và `/me` chỉ được gọi một lần mỗi lần tải app (`libs/state/src/context/UserProvider.tsx:160-168`). Tải lại trang (đúng như các scenario) thì đúng. Nhưng nếu chuyển màn trong SPA sau khi quyền bị gỡ, thẻ và menu vẫn còn, và route không chặn bằng trang không có quyền; thân màn thì vẫn đúng, hiện "This data is outside the scope you can view." nhờ `useReportAccess`. Requirement nói quyền "được đọc lại mỗi lần người đó mở hoặc tải lại". Khuyến nghị: hoặc lọc thẻ theo `useReportAccess()` như proposal ghi, hoặc sửa proposal và design cho khớp cách dùng `/me`, ghi rõ hiệu lực ở lần tải lại trang.
5. **W5. Màu cứng trong SCSS của feature.** `features/dashboard/src/components/report/ReportMetrics.scss:8` `box-shadow: 0 3px 4px rgba(0, 0, 0, 0.03);`. Dòng này nằm trong range và trùng `COLOR_RE` của `scripts/design-system-hook.mjs:18`; hook chưa báo chỉ vì file đã commit. Comment đầu file còn ghi "none is hard-coded". Khuyến nghị: dùng biến shadow của theme (ví dụ `var(--bs-box-shadow-sm)` hoặc token tương đương trong `libs/styles`), hoặc thêm `// ds-allow: <lý do>` nếu Design chấp nhận.

### SUGGESTION

1. **S1.** `OrgComparisonTable.tsx:127`: câu ghi chú dưới bảng hiện cả khi bảng rỗng, trong khi scenario nói "khi có ít nhất một dòng". BE có `meta.may_differ_from_parent`, nhưng FE không dùng. Nên hiện câu khi `rows.length > 0` (hoặc theo cờ của BE).
2. **S2.** `StatusTile.tsx:129`: tỷ lệ của từng trạng thái do FE tự tính (`100 * value / total`, rồi `toFixed(1)`). Đây không phải chỉ số trong spec, nhưng là một tỷ lệ không đến từ BE và FE tự làm tròn, khác BR0.28. Nên bỏ, hoặc xin PO xác nhận.
3. **S3.** `OrgCourseTable.tsx:49`: comment `TODO(api)` nói "cột ghi learners, BE tính theo lượt", trái với kết luận ở ghi chú build (PRD BR0.26 định nghĩa "Tỷ lệ học viên hoàn thành", tên khác là "Tỷ lệ lượt hoàn thành"). Nên cập nhật comment để không thành việc treo.
4. **S4.** `apps/ops-fe/src/apis/report/index.ts:174-175`: comment ghi người không phải superadmin nhận `403|650001`; BE thật ném `DashboardForbiddenScopeException` (`403|650002`). Hành vi FE vẫn đúng (map sang FORBIDDEN, hiện trang không có quyền), chỉ comment sai.
5. **S5.** `features/dashboard/src/pages/index.tsx:14`: import `DASHBOARD_ROUTES` không được dùng.
6. **S6.** `OrgGroupSection.tsx:37-42`: ở tenant chưa có cây nhóm và cũng chưa có lượt nào, BE trả `NO_DATA`, nên bảng hiện "There are no enrollments in your scope yet." thay cho "There are no groups in the structure yet.". Đây là ca biên phụ thuộc BE (đã có `TODO(api)` hỏi lý do rỗng tính theo nhóm).
7. **S7.** `DashboardPermissionRows.tsx:95`: khi còn hàng chưa chọn phạm vi, form hiện thêm ngay dưới hai hàng câu "Select a data scope for every enabled dashboard permission.". Spec chỉ dùng câu này khi BE từ chối lưu, còn lúc thiếu phạm vi thì chỉ cần tooltip của nút. Thêm câu không sai, nhưng nên để Design/PO chốt.
8. **S8.** `MetricCard.tsx:24` so với chuỗi `'No data'` viết thẳng trong code; nên dùng `REPORT_LABELS.noData` để một chỗ đổi câu là đủ.
9. **S9.** `features/role/src/components/roles/detail/PermissionDetail.tsx`: vai superadmin không lưu key báo cáo (BE từ chối), nên màn chi tiết vai không hiện hai quyền báo cáo của vai này. Có thể hiện cố định "View Organization Report: Entire company" và "View Training Report: Entire company" cho superadmin, cho khớp form.

## Accepted deviations (chờ Backend hoặc change khác)

FE đã xử lý các chỗ dưới đây để màn không hỏng; xếp là lệch đã chấp nhận, không phải CRITICAL:

- **Q1, tìm theo họ tên:** ô tìm ẩn sau `REPORT_MEMBER_SEARCH_ENABLED = false` (`constants/reportFlags.ts:6`, `OrgMemberTable.tsx:92`), và service bỏ `search` (`reportService.ts:53-55`). Không có ô tìm không hoạt động.
- **Q10, đường dẫn nhóm không có id:** chỉ "All groups" bấm được và giữ bộ lọc (`GroupPath.tsx:25`); các cấp giữa là chữ thường. Tên nhóm chứa " / " sẽ bị tách sai (ghi chú build đã nêu).
- **Q11, không có hạn học:** cột Due date luôn "No due date" (`DrilldownDrawer.tsx:146-151`).
- **Không có `has_children`:** card nhóm con phụ thuộc số dòng BE trả (`OrgGroupSection.tsx:47-49`), không nháy bảng đang tải.
- **Không có first-run và AC1.5:** BE tính tại `as_of`; `FreshnessBar` không có cảnh báo số liệu cũ (quyết định 26/11/2026, ghi ở proposal).
- **Hồ sơ LMS-F004 chưa có:** `LearnerNameLink` mở trang học viên `STUDENT_PROFILE/<id>/class` sau khi kiểm `UsersAPI.detail` (404 hay 403 thì báo câu theo spec) (`useLearnerProfile.ts:12-37`).
- **Target của Activity log hiện mã vai:** BE chỉ ghi `metadata.role_code` (`auditLabels.ts:39-43`); các action EXPORT, SCHEDULE_* hiện thô, có `TODO(api)`.
- **Thẻ Training Report:** mở khung trống `TrainingReportPage` (D8), màn đầy đủ thuộc change #3.

## Not verified

- Không chạy lại typecheck, build, `lint:changed`, `lint:design-system` (người gọi yêu cầu; kết quả lấy từ ghi chú build: typecheck không có lỗi mới so với staging, build qua, lint 0 cảnh báo).
- Không chạy trình duyệt; mọi scenario trên giao diện được kiểm bằng đọc code. Lần kiểm trình duyệt theo 8 phần do người dùng báo ổn ngày 30/11/2026, người verify không chứng kiến.
- AC2.4 (quản lý vào Ops bằng tài khoản học viên): môi trường chưa có tài khoản để kiểm.
- Phần đúng sai do BE quyết, gồm số theo phạm vi (BR0.11, BR0.12, BR3.x), số dòng drawer bằng con số đã bấm (BR0.14), danh sách người gồm mọi thành viên khi lọc ngày: FE hiện nguyên giá trị của BE; không kiểm được tính đúng nếu không có dữ liệu thật.
- Đã đọc code `lms-be` @ `025ecc0` để kiểm hợp đồng (DTO query, meta, audit, mã lỗi, `ROLE_WHITE_LIST`), nhưng không chạy API.
- Ảnh chụp từng màn cho PO, Design PIC (task 9.1): chưa có trong repo.

## Final assessment

Không có vấn đề CRITICAL. Có 5 WARNING cần xem lại: tooltip của bốn số trạng thái và Behind schedule, thiếu nhãn "Date range", "hôm nay" theo giờ trình duyệt, thẻ và route đọc quyền từ `/me` thay vì `GET /reports/access`, một màu `rgba()` cứng. Có 9 SUGGESTION. Các lệch chờ Backend và LMS-F004 đã được FE xử lý để màn không hỏng, và đã ghi ở trên.

Chưa thể kết luận change sẵn sàng archive chỉ từ lần verify này: lần này không chạy lại typecheck, build, lint, cũng không chạy trình duyệt; AC2.4 chưa kiểm được. Khi các WARNING đã được sửa, hoặc người dùng chấp nhận chúng, cùng với bằng chứng build/typecheck trong ghi chú build và lần kiểm trình duyệt người dùng đã báo, change có thể chuyển sang archive.
