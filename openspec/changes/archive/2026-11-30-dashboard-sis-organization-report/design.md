---
comet_change: dashboard-sis-organization-report
role: technical-design
canonical_spec: openspec
archived-with: 2026-11-30-dashboard-sis-organization-report
status: final
---

Tech design: /Users/hello/Documents/upbase-sources/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và các delta spec. Ở repo PO, `tech-design.md` vẫn chỉ là template, chưa có nội dung, nên change này dựa vào `fe-technical-design.md` 0.4 (gọi tắt FE D1 đến D21) cho phần Frontend. Hợp đồng API lấy theo code và thiết kế Backend mới nhất trong `lms-be`, nhánh `origin/feature/report-dashboard` (change `upbase-221101-report-dashboard`, gọi tắt "BE"). Ngày 26/11/2026 người dùng đã quyết: chỗ nào FE tech design hay prototype lệch Backend thì theo Backend.

**Backend @ `025ecc0` (30/11/2026):** WP0 đến WP4 đã xong.
- **Bộ lọc** (`DashboardFilterQueryDto`): `group_ids[]`, `user_ids[]`, `course_ids[]`, `course_category_ids[]`, `class_ids[]` là mảng uuid, mỗi giá trị kiểm `IsUUID` riêng; `date_from`, `date_to` dạng `YYYY-MM-DD`.
- **Sắp xếp:** `sort_order` nhận `ASC` hoặc `DESC`. Mỗi API tự khai danh sách `sort_by` (`lms-be:libs/interface/src/lib/dto/dashboard/organization/dashboard-organization-query.dto.ts`).
- **Danh sách người** (`DashboardOrgMemberQueryDto`): chỉ nhận `group_id`, phân trang và sắp xếp; **không có `search`**.
- **Phần chung của response:** `as_of` là thời điểm request, `state` là `READY` hoặc `NO_MANAGED_BRANCH`, `empty_reason`; khi lọc ngày thì thêm `date_range` và `excluded_no_enrolled_date`. Không có `is_stale`, `NOT_READY`, `enrolled_range`.
- **Chỉ số tổng quan:** `total_staff`, `covered_staff`, `coverage_rate`, `assigned_staff`, `assigned_count`, `not_started_count`, `in_progress_count`, `completed_count`, `overdue_count`, `behind_count`, `overdue_staff`, `active_staff`, `completion_rate`, `participation_rate`, `average_progress` (`lms-be:docs/dashboard/organization-overview-metrics.md`).
- **Danh sách:** trả `SAPPResponse.PaginationSuccess(items, meta)`, trong đó meta gồm `total_records` và phần chung ở trên. Bảng nhóm có thêm `may_differ_from_parent`.
- **Mã lỗi** (`lms-be:libs/constants/src/lib/exceptions/exceptions.code.ts:661-668`):
  - `403|650001` ngoài phạm vi;
  - `403|650002` phạm vi bị cấm;
  - `422|650003` có cả hai phạm vi của một loại;
  - `400|650004` vai `superadmin` có quyền báo cáo;
  - `404|650007` không tìm thấy đối tượng;
  - `422|650008` khoảng ngày không hợp lệ.

### Nền có sẵn trên `ops-fe`: nhánh `uplnd-org-report-overview-groups`

Anh Sơn đã làm nhánh `origin/uplnd-org-report-overview-groups`: 6 commit từ 25 đến 30/11/2026, 80 file. Nhánh đang chậm `origin/staging` 7 commit. Nhánh phủ gần hết change này. Đánh giá từng commit:

| Commit | Nội dung | Dùng lại | Cần sửa |
|---|---|---|---|
| `9cb78e778` | Kiểu `libs/core/src/types/report.ts`, hằng `TITLE_DASHBOARD_REPORT_GR`, `reportLabels.ts`, `metricDefinitions.ts`, `reportFormat.ts` | Có | Kiểu dữ liệu theo hợp đồng giả định cũ: đổi theo Backend (D4) |
| `559aaf734` | Dịch vụ dữ liệu giả `services/mock/*`, `reportError.ts` | `reportError.ts` | Bỏ `services/mock/*` (D2) |
| `4d5c8956f` | Form vai (`DashboardPermissionRows`, tách `AddRole.tsx`), thẻ và route, `ReportShell`, `StateGate`, `ReportFilterBar`, `useReportAccess`, `useReportFilters`, `reportService.ts`, phiên giả lập dev (`dev/*`, `auth.ts`, `index.tsx`) | Gần hết | Bỏ phiên giả lập dev (D2); `filter-options` dùng `field=user` (D4) |
| `2101e6701` | Sửa sau review: thanh bộ lọc, menu, form vai | Có | Không |
| `489a1c11d` | `ReportAPI` (9 endpoint), các màn tổng quan, chi tiết nhóm, drawer, `useOrgReport`, `LearnerNameLink` | Giao diện và luồng | Tham số query, đọc response và mã lỗi theo Backend (D4); bỏ `FreshnessBar` số liệu cũ (D6) |
| `78d72b3c1` | Chỉnh giao diện theo prototype: `HeroStrip`, `OrgOverviewCard`, `GroupTabs`, `StatusTile`, `ReportMetrics.scss`, bảng màu `--up-report-*` trong `libs/styles/src/abstract/_tokens.scss` | Có | Không (xem Risks về bảng màu) |

**Chưa có trên nhánh:** màn nhật ký thao tác (nhóm 6), phần quyền báo cáo ở màn chi tiết vai (`PermissionDetail`, task 5.5), cờ tắt toast (task 2.2; thay bằng cách nêu ở D6), và chặn route nhật ký cho `superadmin`.

## Goals / Non-Goals

**Goals:**
- Dùng lại code của anh Sơn và giữ nguyên lịch sử commit của anh ấy. Sửa cho khớp hợp đồng Backend thật và bổ sung phần thiếu.
- Organization Report gọi API thật; không có nguồn dữ liệu giả trong mã của app.

**Non-Goals:**
- Không sửa logic SIS.
- Không làm phần còn lại của thanh bộ lọc theo change #2: BR8.7, ghi chú BR8.4, trạng thái drawer trên URL, xuất, liên kết chéo.
- Không viết mã Backend.

## Decisions

### D1. Nền build là nhánh của anh Sơn, không làm lại từ `origin/staging`

- Nhánh của change tách từ `origin/uplnd-org-report-overview-groups`, rebase lên `origin/staging` mới nhất. Mọi sửa chữa là commit mới đặt sau 6 commit của anh Sơn; không sửa hay gộp lịch sử của anh ấy.
- Prototype dữ liệu giả cũ (`feat/ui-report-dashboard`) vẫn không dùng.
- *Phương án đã xét:* làm lại từ `origin/staging` như bản design trước. Bị loại vì nhánh này đã phủ gần hết change và chạy trên khung, wrapper đúng của repo; làm lại sẽ trùng hoàn toàn.

### D2. Bỏ phiên giả lập dev và dữ liệu giả

- Bỏ `features/dashboard/src/services/mock/*`, `features/dashboard/src/dev/*`, `libs/core/src/dev/devSession.ts`, `IS_REPORT_MOCK`.
- Bỏ phần sửa ở `apps/ops-fe/src/services/auth.ts`, `libs/state/src/context/UserProvider.tsx` và các nhánh mock trong `apps/ops-fe/src/index.tsx`, `routes.tsx`, `reportService.ts`, `useLearnerProfile.ts`.
- Lý do:
  - design đã duyệt ở Open nói không có nguồn dữ liệu giả trong mã của app;
  - phiên giả lập đụng tới luồng đăng nhập Keycloak và `GET /me`;
  - dữ liệu giả theo hợp đồng cũ, giữ lại thì phải sửa cả hai phía mỗi khi Backend đổi;
  - Backend WP4 đã chạy thật.
- `reportService.ts` giữ vai trò một chỗ đổi lỗi HTTP sang `ReportError`, chỉ gọi `ReportAPI` thật.
- Nếu anh Sơn cần chạy local không có Keycloak, việc đó nên là một change riêng, ngoài báo cáo.

### D3. Vị trí mã và route theo nhánh

Design trước định đặt mã trong `report/…`. Nay theo cấu trúc đã có trên nhánh:
- `features/dashboard/src/components/report/*`, `hooks/*`, `pages/*`, `services/*`, `constants/*`, `utils/*`;
- `apps/ops-fe/src/apis/report/index.ts` (`ReportAPI`);
- `libs/core/src/types/report.ts`.

Route có sẵn: `DASHBOARD_ROUTES.REPORT_ORG`, `REPORT_ORG_GROUP`, `REPORT_TRAINING`, mỗi route bọc `PermissionRoute`. Change này thêm route nhật ký thao tác, chặn bằng `SuperAdminRoute`. Đây là guard nhỏ trong feature: kiểm `role.code === CODE_ADMIN.SUPER_ADMIN` rồi vẽ `PageAccessDenied`. Không dùng `PermissionRoute` vì `useHasPermission` cho `superadmin` qua mọi key. Không sửa `libs/ui`.

### D4. Khớp hợp đồng Backend thật

Đây là các sửa trong `ReportAPI`, `libs/core/src/types/report.ts` và nơi đọc dữ liệu:

| # | Hiện trên nhánh | Sửa thành |
|---|---|---|
| 1 | Gửi `enrolled_from`, `enrolled_to`; URL và kiểu cũng dùng tên này | `date_from`, `date_to` ở query, URL và kiểu, đúng tên Backend (FE D2, quyết định 26/11) |
| 2 | Mảng id ghép bằng dấu phẩy `a,b` | Gửi mảng để mỗi giá trị là một tham số, theo cách `fetcher` tuần tự hoá mảng. Kiểm bằng request thật có 2 nhóm |
| 3 | `filter-options` gửi `field=person` | `field=user` (`DashboardFilterOptionField.USER`) |
| 4 | `sort_order` là `asc`, `desc` | `ASC`, `DESC`; `sort_by` chỉ dùng giá trị Backend khai cho từng bảng |
| 5 | Gửi `search` cho `members` | Giữ ô tìm và tham số, nhưng Backend chưa nhận (Q1). Ẩn ô tìm bằng hằng cho tới khi Backend thêm `search`, để không có ô tìm không hoạt động |
| 6 | Trường chỉ số `total_headcount`, `allocated_people`… | Theo tên Backend ở Context. Bảng hằng `metricDefinitions.ts` map từng key Backend sang nhãn, đơn vị, `metric` đi sâu |
| 7 | Danh sách `{items, total}`; meta có `is_stale`, `NOT_READY`, `enrolled_range` | Đọc `items` và `meta.total_records`; meta theo phần chung của Backend; khoảng ngày ở `date_range` |
| 8 | `422\|650005` coi là khoảng ngày sai | `422\|650008` là khoảng ngày sai, `404\|650007` là không tìm thấy, giữ `403\|650001`, `403\|650002`; `650003`, `650004` cho form vai |

Chỉ số đi sâu dùng `DashboardOrgDrilldownMetric` của Backend: `TOTAL_STAFF`, `ASSIGNED_STAFF`, `ALL`, `NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`, `OVERDUE`, `OVERDUE_STAFF`, `BEHIND`.

### D5. Bộ lọc trên URL, áp khi bấm Search

- Nhánh dùng thanh bộ lọc kiểu danh sách của repo (`GridLayout isListFilters`, `BaseFilterButton`): chọn xong bấm Search mới áp, Reset xoá hết và áp ngay. Giữ cách này vì là mẫu chung của các màn danh sách trong `ops-fe`.
- Spec `report-shell` cập nhật theo: Date range áp khi bấm Search (Spec Patch, xem bên dưới). Change #2 đổi design D1 của nó theo cùng cách khi vào phase design.
- Validate ngày giữ như nhánh (`validateRange`, `todayIso`), dùng câu lỗi của PRD.
- Năm bộ lọc Group, Person, Course, Course category, Class đã có trên thanh. Spec của change này chỉ nghiệm thu Date range. Bốn bộ lọc kia nghiệm thu ở change #2, cùng BR8.7 và ghi chú BR8.4.

### D6. Trạng thái của màn và lỗi

- `StateGate` và `useReportBodyState` đã có các trạng thái: đang tải, lỗi kèm Reload, rỗng theo `empty_reason`, ngoài phạm vi, `NO_MANAGED_BRANCH`, không tìm thấy. Chỉ đổi phần đọc dữ liệu theo D4.
- Bỏ `FreshnessBar` phần "số liệu cũ", vì Backend không có `is_stale`. Giữ dòng "Updated at" từ `as_of`.
- Nhánh không thêm cờ tắt toast vào `libs/service/src/request.ts`. Thay vào đó, `useLearnerProfile` thay toast chung bằng câu riêng. Giữ cách đó, nhưng kiểm các lỗi 403, 404 của API báo cáo: nếu interceptor toàn cục vẫn toast trùng với trạng thái trên màn thì thêm cờ tắt toast theo request như design trước (task 2.2).

### D7. Nhãn, định nghĩa chỉ số và định dạng số

Dùng `reportLabels.ts`, `metricDefinitions.ts`, `metricVisuals.ts`, `reportFormat.ts` của nhánh. Đổi key chỉ số theo D4. Câu cách tính còn chờ Design viết, PO duyệt (BR0.28); chỗ chưa có thì để `TODO(copy)`.

### D8. Organization Report

Giao diện giữ như nhánh: `HeroStrip`, `OrgOverviewCard`, `OrgComparisonTable`, `GroupPath`, `GroupTabs` (People, Courses), `OrgMemberTable`, `OrgCourseTable`, `OrgGroupSection`, `DrilldownDrawer`.
- **Drawer:** trạng thái giữ trong component (`useState`). Đưa trạng thái lên URL là requirement của change #2 (`report-drill-drawer`).
- **Hồ sơ học tập:** `LearnerNameLink` và `useLearnerProfile` mở trang học viên có sẵn `STUDENT_PROFILE/<id>/class`. Trước khi mở, hook gọi `UsersAPI.detail`; 404 thì báo chưa có hồ sơ, 403 thì báo không có quyền. Đây là cách tạm cho tới khi LMS-F004 có route; khi có thì chỉ đổi đường dẫn trong hook. AC5.4, AC5.5 nghiệm thu với trang học viên có sẵn, kèm ghi chú này trong báo cáo verify.
- **Thẻ Training Report:** đã có và mở `TrainingReportPage`, một khung trống có tiêu đề và breadcrumb. Giữ nguyên tới change #3, nên không ra trang không tìm thấy.

### D9. Form vai

Dùng `DashboardPermissionRows`, `PermissionGroupList`, `roleFormHelpers`, `dashboardPermission.ts` của nhánh. Kiểm lại ánh xạ `422|650003` và `400|650004` theo D4. Bổ sung phần hiển thị quyền báo cáo kèm phạm vi ở `PermissionDetail.tsx` (task 5.5).

### D10. Màn nhật ký thao tác (mới)

- `pages/AuditLogPage.tsx` dùng `Table` của `@ops/ui`, phân trang ở server, gọi `GET /reports/audit-logs`. Thêm hàm vào `ReportAPI`, kiểu vào `report.ts`.
- **Cột Action:** ánh xạ `DashboardLogAction` sang nhãn tiếng Anh của PRD.
- **Cột Target:** dựng đủ cho GRANT, REVOKE, CHANGE_SCOPE từ `dashboard_type`, `old_value`, `new_value`, `metadata`. Các action khác hiện thô có kiểm soát kèm `TODO(api)`.
- **Cột User:** "System" khi `actor` là `null`.
- Mục menu "Activity log" dưới Dashboard, chỉ `superadmin`.

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới, và lý do |
|---|---|---|
| 2 Nền | `ReportAPI`, `report.ts`, `reportService.ts`, `reportError.ts`, `reportLabels.ts`, `metricDefinitions.ts`, `reportFormat.ts` của nhánh; `fetcher`, `FeatureContext` | Không; chỉ sửa theo D4 |
| 3 Khung | `ReportShell`, `StateGate`, `MetricCard`, `StatusTile`, `RangeNotes`, `ReportFilterBar` của nhánh; `RangePicker`, `Tooltip`, `GridLayout`, `BaseFilterButton` của `@ops/ui` | Không |
| 4 Lối vào | `chartOptions.ts`, route, menu của nhánh; `PermissionRoute` | `SuperAdminRoute`: `PermissionRoute` không diễn tả được "chỉ `superadmin`" |
| 5 Form vai | Các component của nhánh; `BaseCheckbox`, `BaseRadio`, `Tooltip` | Không |
| 6 Nhật ký | `Table`, `PageLayouts`, `NotData` | `AuditLogPage`: màn mới theo PRD |
| 7, 8 Org Report | Các component của nhánh | Không |

Không màu cứng ngoài các token đã khai.

### Spec Patch đề xuất

`report-shell`, requirement "Bộ lọc Date range theo ngày ghi danh", scenario "Chọn một khoảng": đổi WHEN thành "người xem chọn từ 01/10/2026 tới 31/10/2026 và bấm Search". THEN giữ nguyên. Không đổi requirement nào khác.

## Risks / Trade-offs

- [Kiểu dữ liệu và tham số của nhánh lệch Backend ở 8 chỗ] → Sửa theo D4. Kiểm từng màn trên môi trường có WP4, so số với response trong DevTools.
- [Bỏ phiên giả lập dev mà anh Sơn đang dùng để chạy local] → Báo anh Sơn trước khi bỏ. Nếu cần chạy local không Keycloak thì mở change riêng.
- [Backend chưa có `search` cho danh sách người] → Ẩn ô tìm bằng hằng (D4 #5); hỏi Backend (Q1). Đây là chỗ lệch AC của US5 cho tới khi Backend thêm.
- [Bảng màu `--up-report-*` thêm vào `libs/styles/src/abstract/_tokens.scss` dùng chung] → Chỉ thêm biến mới, không sửa biến cũ. Hỏi người giữ design system của `ops-fe` có muốn chuyển sang biến cục bộ của feature không.
- [Rebase nhánh của anh Sơn lên `origin/staging` (7 commit) có thể conflict] → Làm trên nhánh mới, không đẩy đè nhánh của anh Sơn.
- [Phân công Jira khác thực tế: anh Sơn đã làm phần giao cho Dũng (UPLND-589 đến 593)] → Ghi trong báo cáo cho người dùng chốt lại phân công; không đổi Jira khi chưa được đồng ý.
- [LMS-F004 chưa có route] → D8: tạm mở trang học viên có sẵn.
- [Codekb `ops-fe` STALE] → Mọi dẫn chiếu đã đọc trên `origin/staging` và nhánh của anh Sơn.
- [Cùng số ở mọi nơi (BR0.14) chỉ đúng trong một request; không có trạng thái số liệu cũ] → Backend để chờ PO chốt; Frontend không bù được.

## Migration Plan

Không có dữ liệu cần chuyển. Frontend phát hành khi WP0 đến WP4 đã lên cùng môi trường. Rollback là revert nhánh của change. Bốn permission mới không đổi quyền hiện có của vai nào.

## Open Questions

- Backend: thêm `search` cho `GET /reports/organization/members` (Q1)?
- Backend: `metadata` của dòng nhật ký GRANT, REVOKE, CHANGE_SCOPE có tên vai không?
- Người giữ design system `ops-fe`: bảng màu `--up-report-*` để ở `libs/styles` hay chuyển vào feature?
