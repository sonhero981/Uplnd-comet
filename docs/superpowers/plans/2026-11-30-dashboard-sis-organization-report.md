---
change: dashboard-sis-organization-report
design-doc: openspec/changes/dashboard-sis-organization-report/design.md
base-ref: bc3a5d9a2f79ad5ba3561378ae067b6b62d274e6
code-repo: ops-fe
code-base: origin/uplnd-org-report-overview-groups
code-base-ref: 78d72b3c1
code-branch: feature/report-dashboard
archived-with: 2026-11-30-dashboard-sis-organization-report
---

# Quyền xem báo cáo, khung báo cáo chung và Organization Report: kế hoạch thực hiện

<!-- comet-task-authority: openspec/changes/dashboard-sis-organization-report/tasks.md -->

> **Dành cho agent thực thi:** BẮT BUỘC dùng superpowers:subagent-driven-development, giao theo **phân đoạn** ở mục "Phân đoạn thực thi" (mỗi phân đoạn một implementer, review theo `review_mode: standard`). Không có checkbox ở đây; tiến độ chỉ tick trong `tasks.md` của change.

**Goal:** Đưa nhánh `ops-fe` của anh Sơn (`origin/uplnd-org-report-overview-groups`) về đúng hợp đồng Backend thật, bỏ phần giả lập, và bổ sung phần còn thiếu của change #1.

**Architecture:** Nhánh mới `feature/report-dashboard` tách từ nhánh của anh Sơn, rebase lên `origin/staging`, giữ 6 commit của anh ấy; mọi sửa là commit mới. Màn và component của nhánh giữ nguyên; chỉ đổi kiểu dữ liệu, cách gọi API, đọc response, mã lỗi, rồi thêm màn nhật ký và phần quyền ở màn chi tiết vai.

**Tech Stack:** `ops-fe`: Vite, React 18, React Router, react-query 3, RHF, antd qua wrapper `@ops/ui`, `qs`.

**Spec:** `openspec/changes/dashboard-sis-organization-report/design.md` (D1 đến D10) và `specs/uplnd/dashboard-sis/{report-access,report-audit-log,report-shell,organization-report}/spec.md`.

## Global Constraints

- Mọi lệnh chạy trong `../ops-fe` (`/Users/hello/Documents/upbase-sources/ops-fe`).
- Mỗi implementer đọc trước tiên: `../ops-fe/.claude/CLAUDE.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`; codekb `docs/codekb/ops-fe/architecture.md`, `code-structure.md` của repo Uplnd-comet (STALE, chỉ là gợi ý); tra mã bằng CodeGraph với `-p ../ops-fe`.
- **Không sửa `libs/ui`** (wrapper chỉ dùng). Wrapper `@ops/ui` trước `antd`; không màu cứng; hook design-system phải sạch.
- **Không sửa hay squash 6 commit của anh Sơn**; mỗi task một hoặc vài commit mới, message `fix(report): …` hoặc `feat(report): …`.
- Hợp đồng là code Backend trên `lms-be` `origin/feature/report-dashboard` @ `025ecc0`. Không tự đặt tên trường; chỗ Backend chưa có thì để `TODO(api)` và báo lại.
- Kiểm mỗi task: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn (`pnpm --dir ../ops-fe exec tsc --noEmit -p <tsconfig của package đã sửa>` hoặc cách tương đương mà `CLAUDE.md` của `ops-fe` nêu). `typecheck:ops-fe` đầy đủ **chỉ** ở mốc 4.3, 6.2, 9.2 (khoảng 13 phút, có baseline lỗi sẵn; so lỗi mới với baseline).
- Kiểm trên trình duyệt cần đăng nhập Keycloak và môi trường có Backend WP0–WP4: agent con không làm được bước này; implementer ghi rõ bước nào cần người kiểm, phiên chính tổng hợp cho người dùng chạy.
- Nhãn trên màn bằng tiếng Anh theo PRD (BR0.28); chỗ chưa có câu thì `TODO(copy)`.

## Review Focus

1. Chọn từ 2 giá trị trong một bộ lọc: request phải ra nhiều tham số `group_ids=…&group_ids=…`, Backend trả 200 (trước đây ghép `a,b` bị 422).
2. Bấm tiêu đề cột để sắp: `sort_order` phải là `ASC`/`DESC` và `sort_by` nằm trong danh sách Backend khai cho bảng đó, nếu không Backend trả 422.
3. Đường dẫn có khoảng ngày cũ dạng `enrolled_from` (bookmark từ bản trước): không làm vỡ màn; bỏ qua tham số lạ.
4. Bỏ phiên giả lập không được làm hỏng đăng nhập: build production và chạy dev bình thường đều phải vào được qua Keycloak, `GET /me` gọi như `origin/staging`.
5. Mã lỗi Backend: `403|650001` ra trạng thái ngoài phạm vi, `404|650007` ra không tìm thấy, `422|650008` ra lỗi khoảng ngày; các 403 khác của báo cáo ra trang không có quyền.

---

## Bảng đối chiếu hợp đồng (dùng cho Task 2)

**Chỉ số** (`OrgMetrics`, cùng dùng ở tổng quan và chi tiết nhóm; nguồn `lms-be:docs/dashboard/organization-overview-metrics.md`):

| Key cũ trên nhánh | Key Backend | Nhãn PRD |
|---|---|---|
| `total_headcount` | `total_staff` | Total employees in scope |
| `allocated_people` | `assigned_staff` | Employees assigned training |
| `coverage_rate` | `coverage_rate` (tử số là `covered_staff`) | Training coverage |
| `allocated_enrolments` | `assigned_count` | Assigned enrollments |
| `not_started`, `in_progress`, `completed`, `overdue` | `not_started_count`, `in_progress_count`, `completed_count`, `overdue_count` | Not started, In progress, Completed, Overdue |
| `completion_rate` | `completion_rate` | Enrollment completion rate |
| `participation_rate` | `participation_rate` (tử số `active_staff`) | Participation rate |
| `average_progress` | `average_progress` | Average progress |
| `people_with_overdue` | `overdue_staff` | Employees with overdue courses |
| `behind_schedule` | `behind_count` | Behind schedule |

Backend còn trả `covered_staff`, `active_staff`, `course_count`, `class_count`: thêm vào kiểu, không hiện.

**Đi sâu** (`OrgDrillMetric` → `DashboardOrgDrilldownMetric`): `TOTAL_STAFF`, `ASSIGNED_STAFF`, `ALL` (Assigned enrollments), `NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`, `OVERDUE`, `OVERDUE_STAFF`, `BEHIND`. Ba mã đếm người (`TOTAL_STAFF`, `ASSIGNED_STAFF`, `OVERDUE_STAFF`) trả trang người `{user_id, full_name, groups[], lines[]}`; các mã còn lại trả trang lượt `{class_user_id, user_id, full_name, groups[], course_id, course_name, class_id, class_name, class_code, state, progress (0–100), finished_at, is_behind, enrolled_on}`.

**Dòng bảng:**
- Nhóm (so sánh, nhóm con): `{group_id, name, …chỉ số}`; meta có `may_differ_from_parent`.
- Người: `{user_id, full_name, groups[], assigned_count, not_started_count, in_progress_count, completed_count, overdue_count, behind_count, average_progress}`; mặc định Backend sắp `overdue_count` giảm dần.
- Khoá: `{course_id, name, course_category_id, course_category_name, …chỉ số}`.
- `sort_by` hợp lệ: nhóm `name` + các key chỉ số; người `full_name, assigned_count, not_started_count, in_progress_count, completed_count, overdue_count, behind_count, average_progress`; khoá `name, course_category_name` + các key chỉ số.

**Chi tiết nhóm:** `{…meta, path: string ("A / B / C"), can_view_training_report, metrics}` — `path` là chuỗi tên, **không có id từng cấp** (xem Câu hỏi Backend).

**Danh sách:** response của `fetcher` là `{data: items[], meta: {total_records, page_index, page_size, …meta chung, may_differ_from_parent?}}` (theo `SAPPResponse.PaginationSuccess`); đọc đúng dạng này khi nối, xác nhận bằng một response thật.

**Meta chung:** `as_of`, `state` (`READY` | `NO_MANAGED_BRANCH`), `empty_reason` (`NO_DATA` | `FILTERED_OUT` | null), `date_range?: {from, to}`, `excluded_no_enrolled_date?`.

**Câu hỏi Backend phát sinh khi lập kế hoạch** (ghi `TODO(api)`, không chặn):
- Q1: `members` chưa có `search`.
- Q10: `groups/:id` trả `path` là chuỗi; spec cần bấm từng cấp → cần mảng `{id, name}`. Tạm thời: chỉ cấp gốc (về tổng quan) và cấp cuối bấm được; các cấp giữa hiện chữ.
- Q11: dòng đi sâu không có hạn học (`due_on`); spec cần cột Due date. Tạm thời: cột Due date hiện "No due date" kèm `TODO(api)`.

---

## Phân đoạn thực thi

### Phân đoạn A: nhánh, bỏ giả lập, khớp hợp đồng (rủi ro cao, review bắt buộc)

<!-- comet-task-ref:329b36fc-8d53-4d19-a99d-fec20f9bcad4 -->
<!-- comet-task-ref:08fbe161-ae1c-4c9c-8a5d-3402fad96087 -->
<!-- comet-task-ref:ef562ad4-3c3c-4fa8-b188-f01caef101d2 -->
<!-- comet-task-ref:440962a7-a5c8-4a41-9670-b692c79d805b -->
<!-- comet-task-ref:6425529e-1b0e-4798-af6f-6683f8b8c709 -->
<!-- comet-task-ref:ab6ac7e3-ec87-48e9-9396-75599541b422 -->

**Files:**
- Delete: `features/dashboard/src/services/mock/*`, `features/dashboard/src/dev/*`, `libs/core/src/dev/devSession.ts`
- Modify: `libs/core/src/index.ts`, `apps/ops-fe/src/services/auth.ts`, `apps/ops-fe/src/index.tsx`, `libs/state/src/context/UserProvider.tsx`, `features/dashboard/src/routes.tsx`, `features/dashboard/src/index.ts`, `features/dashboard/src/hooks/useLearnerProfile.ts`, `features/dashboard/src/services/reportService.ts`
- Modify: `libs/core/src/types/report.ts`, `apps/ops-fe/src/apis/report/index.ts`, mọi nơi dùng key cũ (tìm bằng `codegraph callers` / `git grep`)
- Modify (nếu task 2.2 cần): `libs/service/src/request.ts`

**Interfaces:**
- Produces: `ReportFilters { group_ids?, user_ids?, course_ids?, course_category_ids?, class_ids?: string[]; date_from?, date_to?: string }`; `ReportEnvelope { as_of: string; state: 'READY' | 'NO_MANAGED_BRANCH'; empty_reason; date_range?: {from: string; to: string}; excluded_no_enrolled_date?: number }`; `SortQuery.sort_order?: 'ASC' | 'DESC'`; `ReportPaged<T> = { items: T[]; total: number; meta: ReportEnvelope & { may_differ_from_parent?: boolean } }` (API class tự đổi `meta.total_records` thành `total`); `ReportFilterField = 'group' | 'user' | 'course' | 'course_category' | 'class'`; `OrgMetrics` và `OrgDrillMetric` theo bảng đối chiếu; `ReportError` thêm loại `INVALID_RANGE` cho `422|650008`.

Bước:
1. **Task 1.1:** `git -C ../ops-fe fetch origin && git -C ../ops-fe switch -c feature/report-dashboard origin/uplnd-org-report-overview-groups && git -C ../ops-fe rebase origin/staging`; giải conflict giữ ý của cả hai phía; `pnpm --dir ../ops-fe install`; `pnpm --dir ../ops-fe build:ops-fe` phải qua. Kiểm `git log --oneline origin/staging..HEAD` có đủ 6 commit `9cb78e778`…`78d72b3c1` (hash mới sau rebase, tiêu đề giữ nguyên).
2. **Task 2.1:** bỏ phiên giả lập theo design D2. `auth.ts` trở về `export const auth = initAuth({...})` như `origin/staging`; `UserProvider` bỏ nhánh `getDevSessionProfile`; route bỏ `MockSessionPage`, `withReportAuth` thay bằng `withAuthComponents` của repo; `reportService` chỉ trả service thật; `useLearnerProfile` chỉ gọi `UsersAPI.detail`. Kiểm: `git grep -nE "IS_REPORT_MOCK|services/mock|devSession|VITE_REPORT_MOCK"` rỗng; `git diff origin/staging -- apps/ops-fe/src/services/auth.ts libs/state/src/context/UserProvider.tsx` rỗng; build qua. Commit `fix(report): remove the dev mock session and fixtures`.
3. **Task 2.3:** sửa `report.ts` theo Interfaces và bảng đối chiếu; thêm kiểu nhật ký `AuditLogItem { id; action: DashboardLogAction; dashboard_type; object_id: string | null; old_value: string | null; new_value: string | null; metadata: Record<string, unknown> | null; actor: { id: string; full_name: string | null } | null; created_at: string }` và `DashboardLogAction` (10 giá trị Backend). Đổi mọi chỗ dùng key cũ (`metricDefinitions.ts`, bảng, card) cho tới khi typecheck giới hạn của `libs/core`, `features/dashboard`, `apps/ops-fe` sạch. Commit `fix(report): align report types with the backend contract`.
4. **Task 2.4:** `ReportAPI`: `filterParams` trả mảng (không `join`), gửi `date_from`/`date_to`; mọi request báo cáo dùng `paramsSerializer: (p) => qs.stringify(p, { arrayFormat: 'repeat' })` (mẫu có sẵn ở `apps/ops-fe/src/apis/import-log/index.ts:31`); `sort_order` viết hoa; `getOrgMembers` không gửi `search` khi hằng `REPORT_MEMBER_SEARCH_ENABLED = false` (đặt ở `features/dashboard/src/constants`, kèm `TODO(api) Q1`); đọc danh sách thành `{items, total: meta.total_records, meta}`; `getFilterOptions` gửi `field=user`. Đổi tên tham số URL trong `useReportFilters` sang `date_from`/`date_to` (Task 3.3 kiểm hành vi). Commit `fix(report): send report queries in the backend format`.
5. **Task 2.5:** `toReportError`: `403|650001` → `OUT_OF_SCOPE`, `403|650002` hoặc 403 khác → `FORBIDDEN`, `404|650007` hoặc 404 → `NOT_FOUND`, `422|650008` → `INVALID_RANGE`; bỏ `650005`. Commit chung với bước 4 nếu nhỏ.
6. **Task 2.2:** mở một màn báo cáo với nhóm ngoài phạm vi (cần người kiểm trên trình duyệt) xem interceptor (`libs/service/src/request.ts`) có toast trùng không. Nếu có: thêm tuỳ chọn `skipErrorToast?: boolean` vào config request (mặc định `false`, request cũ không đổi), `ReportAPI` bật cho mọi request. Nếu không: ghi kết quả vào báo cáo phân đoạn, không sửa.
7. Kiểm phân đoạn: lint:changed, typecheck giới hạn, build qua; liệt kê các bước trình duyệt cần người kiểm (Review Focus 1, 2, 4, 5).

### Phân đoạn B: khung, bộ lọc, lối vào (mốc 4.3)

<!-- comet-task-ref:e89912a0-9258-40c9-bb0f-a01a883f3340 -->
<!-- comet-task-ref:9dc23da5-d68b-42cd-b831-aa551fdcad89 -->
<!-- comet-task-ref:0689f9af-18e6-46a6-9ac0-fc763b6d4b16 -->
<!-- comet-task-ref:89a3497e-e5a3-4760-a29c-1da41dc0bdea -->
<!-- comet-task-ref:fc295daa-7666-46d0-842c-80c153a52f4b -->
<!-- comet-task-ref:0a079e9f-dc6d-4ba8-acf2-5f10e60f44bf -->
<!-- comet-task-ref:7f394a3f-9b8c-4771-930d-1cfa7a3373aa -->
<!-- comet-task-ref:557fe140-4437-435f-a8d5-f88df3772c47 -->

**Files:** `features/dashboard/src/constants/metricDefinitions.ts`, `utils/reportFormat.ts`, `hooks/useReportFilters.ts`, `components/report/{ReportFilterBar,FreshnessBar,RangeNotes,StateGate,MetricCard,StatusTile}.tsx`, `pages/chartOptions.ts`, `routes.tsx`, `libs/hooks/src/permission/useMenuData.tsx`.

**Interfaces:**
- Consumes: kiểu và `ReportAPI` của phân đoạn A.
- Produces: `useReportFilters()` trả `{ applied, apply, clear, serviceFilters, rangeError }` với khoá URL `date_from`, `date_to` (giữ chữ ký hiện có của nhánh).

Bước:
1. **3.1:** `metricDefinitions.ts` dùng key Backend; mỗi mục có `label`, `unit` (`people` | `enrollments` | `percent`), `definition` (câu cách tính, `TODO(copy)` nếu chưa có), `drill?: DashboardOrgDrilldownMetric`; chỉ ô đếm có `drill`.
2. **3.2:** soát `reportFormat.ts`: số nguyên có dấu phẩy hàng nghìn, tỷ lệ in nguyên số Backend với một chữ số thập phân + "%", `null` → "No data", ngày `dd/mm/yyyy`, "Updated at HH:mm on dd/mm/yyyy".
3. **3.3:** `useReportFilters`, `ReportFilterBar` dùng `date_from`, `date_to`; tham số lạ trên URL (ví dụ `enrolled_from`) bị bỏ qua; khoảng có ngày tương lai từ URL không áp và trả `rangeError = "Dates after today can't be selected."`; chỉ một ô → "Select both a start date and an end date."; đầu sau cuối → "The start date must be on or before the end date."; Search áp, Reset xoá và áp.
4. **3.4:** `FreshnessBar` chỉ còn "Updated at" (bỏ nhánh `is_stale`); `RangeNotes` đọc `date_range`, `excluded_no_enrolled_date`; `StateGate` theo D6: `NO_MANAGED_BRANCH` → câu "You don't manage any branch in the group structure yet, so there is no data to show."; `FILTERED_OUT` → "No data matches the filters. Try removing some filters."; `NO_DATA` → "There are no enrollments in your scope yet."; `OUT_OF_SCOPE` → "This data is outside the scope you can view."; lỗi khác → "Couldn't load data. Please reload the page." + "Reload".
5. **3.5, 4.1, 4.2:** soát `MetricCard`, `StatusTile`, `chartOptions.ts`, route, menu chạy với kiểu mới; không thêm hành vi.
6. **4.3 (mốc):** `pnpm --dir ../ops-fe typecheck:ops-fe` (so baseline) và `build:ops-fe`.

### Phân đoạn C: form vai và màn chi tiết vai

<!-- comet-task-ref:c5dab796-b0d2-468c-8618-99f709cde3f6 -->
<!-- comet-task-ref:30a57db3-d4ca-4fd1-a88f-a5c4ca648c06 -->
<!-- comet-task-ref:ef2b19c1-36f9-487d-a9c5-c9438ecfc713 -->
<!-- comet-task-ref:ac8bf831-7182-4c88-8faf-3c29c9a28db0 -->
<!-- comet-task-ref:fff47ed4-fbb4-44b6-a730-23e7e0ca4ead -->
<!-- comet-task-ref:52b8ca30-3f8b-48ac-a3ba-66c4f4e2c803 -->

**Files:** `features/role/src/components/roles/add-role/{AddRole,DashboardPermissionRows,PermissionGroupList}.tsx`, `roleFormHelpers.ts`, `features/role/src/constants/dashboardPermission.ts`, `features/role/src/components/roles/detail/PermissionDetail.tsx`.

**Interfaces:**
- Consumes: `TITLE_DASHBOARD_REPORT_GR` (4 key), `CODE_ADMIN.SUPER_ADMIN`.
- Produces: `dashboardPermissionSummary(keys: string[]): { row: 'ORGANIZATION' | 'TRAINING'; scope: 'ALL' | 'BRANCH' }[]` trong `dashboardPermission.ts`, dùng chung cho form và màn chi tiết.

Bước:
1. **5.1–5.4:** soát và sửa ánh xạ lỗi: `422|650003` → "Select a data scope for every enabled dashboard permission.", form giữ nguyên; `400|650004` không được xảy ra vì hàng `superadmin` khoá và không gửi key. Ghi lại các bước trình duyệt (so payload `POST/PATCH /roles`).
2. **5.5:** `PermissionDetail.tsx` bỏ 4 key báo cáo khỏi danh sách thô của nhóm `dashboard_report`, hiện "View Organization Report: Entire company | My branches", "View Training Report: …" từ `dashboardPermissionSummary`. Giữ file dưới 300 dòng; nếu vượt thì tách component `DashboardPermissionSummary`.
3. **5.6:** bước đầu cuối, người kiểm làm (phiên chính tổng hợp).

### Phân đoạn D: màn nhật ký thao tác (mốc 6.2)

<!-- comet-task-ref:0bd1eb68-3843-4bb8-964d-dbcc090ecfd0 -->
<!-- comet-task-ref:5a178c43-4698-416f-99ff-77e771881d26 -->

**Files:**
- Create: `features/dashboard/src/pages/AuditLogPage.tsx`, `features/dashboard/src/components/report/SuperAdminRoute.tsx`, `features/dashboard/src/constants/auditLabels.ts`
- Modify: `apps/ops-fe/src/apis/report/index.ts`, `libs/core/src/types/report.ts` (interface API), `features/dashboard/src/constants/routes.ts` (`REPORT_AUDIT_LOG: '/operation-dashboard/audit-log'`), `routes.tsx`, `libs/core/src/constants/permission.ts` (`ID_SIDE_BAR.DASHBOARD_AUDIT_LOG`), `libs/hooks/src/permission/useMenuData.tsx`.

**Interfaces:**
- Produces: `ReportAPI.getAuditLogs(q: PageQuery): Promise<{ items: AuditLogItem[]; total: number }>` gọi `GET reports/audit-logs`.

Bước:
1. `SuperAdminRoute({ children })`: chưa có `profileMe` thì `null`; `profileMe.roles` có `code === CODE_ADMIN.SUPER_ADMIN` thì vẽ children, không thì `<PageAccessDenied />`.
2. `auditLabels.ts`: map 10 `DashboardLogAction` → "Grant access", "Revoke access", "Change scope", "Export file", "Create schedule", "Edit schedule", "Turn off schedule", "Turn on schedule", "Delete schedule", "Scheduled send".
3. `AuditLogPage`: `Table` (`@ops/ui`), phân trang server, cột Time (`dd/mm/yyyy HH:mm`), User (`actor?.full_name ?? 'System'`), Action, Target (GRANT/REVOKE: "<vai> · <loại báo cáo> · <phạm vi>" từ `object_id`, `new_value`/`old_value`, `metadata`; CHANGE_SCOPE: "… · <cũ> → <mới>"; action khác: `JSON.stringify(metadata)` rút gọn kèm `TODO(api)`); rỗng "No activity has been logged yet."; lỗi + Reload.
4. Menu "Activity log" dưới Dashboard, chỉ `superadmin`.
5. **6.2 (mốc):** typecheck đầy đủ và build.

### Phân đoạn E: Organization Report trên dữ liệu thật

<!-- comet-task-ref:5f76da10-7e02-46d9-9e86-1c3c740af6e9 -->
<!-- comet-task-ref:a68a419a-fbd3-44e7-b66f-1cf88d64989d -->
<!-- comet-task-ref:c986eaaf-61f2-4839-9ba5-86cad1ac4609 -->
<!-- comet-task-ref:835bc486-8786-4175-9de4-14db6dc4fc21 -->
<!-- comet-task-ref:cc121111-363c-48a2-8824-db78d21d57ef -->
<!-- comet-task-ref:f6361246-f0f8-43eb-938f-644915aa4eaf -->
<!-- comet-task-ref:5cdc9446-f9c0-426d-8cea-5981218f5372 -->

**Files:** `features/dashboard/src/hooks/useOrgReport.ts`, `useGroupBodyState.ts`, `pages/{OrganizationReportPage,OrganizationGroupPage}.tsx`, `components/report/{OrgComparisonTable,OrgGroupSection,GroupPath,GroupTabs,OrgMemberTable,OrgCourseTable,DrilldownDrawer,LearnerNameLink,OrgOverviewCard,HeroStrip}.tsx`.

Bước:
1. **7.1:** hook dùng kiểu mới; `sort_by` của từng bảng chỉ lấy từ danh sách hợp lệ ở bảng đối chiếu; mặc định bảng nhóm theo `name ASC`.
2. **7.2, 8.1:** `GroupPath` dựng từ `path` chuỗi: tách theo `" / "`; cấp đầu bấm về tổng quan, cấp cuối là nhóm đang xem, cấp giữa hiện chữ kèm `TODO(api) Q10`. Bảng nhóm con đọc `group_id`; ghi chú dưới bảng hiện khi có dòng.
3. **8.2:** `OrgMemberTable` đọc các key `*_count`, cột Group nối `groups[]`; ô tìm ẩn khi `REPORT_MEMBER_SEARCH_ENABLED = false`. `OrgCourseTable` đọc `course_id`, `name`; cột Learners lấy `assigned_staff`, Learner completion rate lấy `completion_rate`, Overdue lấy `overdue_count`.
4. **8.3:** `DrilldownDrawer` gọi với `DashboardOrgDrilldownMetric`; mã đếm người hiện mỗi người một dòng, Course/Class lấy dòng đầu của `lines[]` hoặc để trống khi `lines` rỗng; mã đếm lượt hiện `course_name`, `class_name`, `state`, `progress`; cột Due date hiện "No due date" + `TODO(api) Q11`.
5. **8.4:** `LearnerNameLink` giữ hành vi của nhánh (sau khi bỏ mock ở phân đoạn A); tooltip BR17.8 khi `serviceFilters` có `date_from`.
6. **7.3:** liệt kê bước kiểm phạm vi cho người kiểm.

### Phân đoạn F: tích hợp (phiên chính)

<!-- comet-task-ref:0d660c26-cc95-4109-b093-8e5200cb9423 -->
<!-- comet-task-ref:6b61f869-4dc9-4f4a-8d25-36a3f63f367e -->
<!-- comet-task-ref:899caeec-0cc4-4803-b5f8-510dcc64482e -->

1. **9.1:** gom mọi bước trình duyệt của các phân đoạn thành một danh sách cho người dùng chạy trên môi trường có Backend; ghi kết quả.
2. **9.2:** `typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`.
3. **9.3:** ghi các AC chờ ngoài change và các câu hỏi Backend Q1, Q10, Q11 vào báo cáo verify.

### Sửa sau verify (lần 1)

Verify độc lập (`docs/superpowers/reports/2026-11-30-dashboard-sis-organization-report-spec-verify.md`) có 0 CRITICAL, 5 WARNING. Người dùng chọn sửa W1, W2, W5 trước khi archive; W3 (hôm nay theo giờ trình duyệt, BE vẫn chặn bằng `422|650008`) và W4 (gỡ quyền cần tải lại trang mới mất thẻ, menu) ghi là lệch đã chấp nhận, chuyển sang change #2. Các sửa thuộc task đã xong, không thêm task:

<!-- comet-task-ref:e89912a0-9258-40c9-bb0f-a01a883f3340 -->
<!-- comet-task-ref:0689f9af-18e6-46a6-9ac0-fc763b6d4b16 -->
<!-- comet-task-ref:fc295daa-7666-46d0-842c-80c153a52f4b -->

1. **W1 (3.1, 3.5):** `StatusTile.tsx`: mỗi số Not started, In progress, Completed, Overdue có tooltip riêng gồm câu cách tính của chỉ số đó và dòng đơn vị, lấy từ `METRIC_DEFINITIONS`; tooltip Behind schedule thêm "Unit: enrollments".
2. **W2 (3.3):** `ReportFilterBar.tsx`: hiện nhãn "Date range" (dùng `REPORT_LABELS.dateFilterTitle` có sẵn) cho bộ lọc ngày.
3. **W5 (3.5):** `ReportMetrics.scss:8`: thay `rgba(0, 0, 0, 0.03)` bằng biến SCSS hoặc `var(--bs-*)` có sẵn.
4. Kiểm: `node scripts/lint-changed.mjs origin/staging` 0 cảnh báo, hook design-system sạch, `build:ops-fe` qua. Không chạy lại typecheck đầy đủ (sửa chỉ ở JSX, SCSS, không đổi kiểu dùng chung).

## Rollback

Mọi sửa nằm trên nhánh `feature/report-dashboard`; nhánh của anh Sơn không bị đổi. Bỏ nhánh là quay về trạng thái trước. Không có thay đổi dữ liệu hay Backend.
