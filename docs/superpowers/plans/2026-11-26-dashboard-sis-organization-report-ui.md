---
change: dashboard-sis-organization-report-ui
design-doc: openspec/changes/dashboard-sis-organization-report-ui/design.md
base-ref: bc3a5d9a2f79ad5ba3561378ae067b6b62d274e6
code-repo: ops-fe
code-base-ref: 7874dd341
archived-with: 2026-11-27-dashboard-sis-organization-report-ui
---

# Organization Report (UI + dữ liệu giả): kế hoạch thực hiện

> **Dành cho agent thực thi:** BẮT BUỘC dùng superpowers:subagent-driven-development, làm từng task. Không có checkbox riêng ở đây: tiến độ chỉ tick trong tasks.md của change.

<!-- comet-task-authority: openspec/changes/dashboard-sis-organization-report-ui/tasks.md -->

**Mục tiêu:** dựng khung báo cáo dùng chung và toàn bộ Organization Report trong `ops-fe`, chạy trên dữ liệu giả. Dữ liệu giả có cùng hình dạng với hợp đồng của Backend.

**Kiến trúc:**
- Một interface `IDashboardReportAPI` có hai implementation, `DashboardReportAPI` (thật) và `DashboardReportMockAPI`. Chọn bằng `VITE_REPORT_MOCK` và inject qua `FeatureContext`.
- Màn đọc dữ liệu qua hook react-query v3, mỗi khối một query. Bộ lọc giữ trên URL bằng `useReportFilters`.
- Mã mới đặt trong `features/dashboard/src/report/`.

**Tech stack:** React 18, React Router 6, react-query v3, antd và `@ops/ui`, dayjs, Vite, TypeScript, pnpm monorepo.

**Spec:**
- `openspec/changes/dashboard-sis-organization-report-ui/design.md` (cách làm);
- `specs/uplnd/dashboard-sis/report-shell/spec.md` và `specs/uplnd/dashboard-sis/organization-report/spec.md` (hành vi);
- `tasks.md` (danh sách việc và cách kiểm từng việc).

Người thực thi phải đọc cả bốn.

## Global Constraints

- **Repo và nhánh:** chỉ `../ops-fe`, nhánh `feat/ui-report-dashboard` (tạo từ `origin/staging` `7874dd341`). Không sửa `lms-be`, `lms-fe`, `lms-package`. Không merge vào `staging`.
- **Đọc trước khi code,** theo thứ tự:
  1. `ops-fe/.claude/CLAUDE.md`, `.claude/rules/01-code-placement.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`;
  2. `Uplnd-comet/docs/codekb/ops-fe/architecture.md`, `code-structure.md`, `areas/dashboard.md`.
- **Tra code:** dùng CodeGraph với `-p /Users/hello/Documents/upbase-sources/ops-fe` trước `grep`.
- **Component:** dùng lại trước khi viết mới. Import `@ops/ui` từ barrel; dùng wrapper trước `antd` thô. ESLint chặn `Button, Input, Select, Checkbox, Radio, DatePicker, TimePicker, Modal, Drawer, Table, Tabs, Pagination, Badge, Tag, Breadcrumb, Tooltip` của antd. Không viết hex, `rgb()` hay `hsl()` trong `.tsx`/`.scss`: dùng `var(--up-color-*)`, `var(--bs-*)` và lớp `badge-*` của `StatusBadge`. Ngoại lệ có lý do thì ghi `// ds-allow: <lý do>`.
- **Kích thước:** mọi file dưới 300 dòng. `features/dashboard/src/pages/index.tsx` (đang 288 dòng) không được vượt 300.
- **Hợp đồng Backend** (`lms-be` `origin/feature/report-dashboard`):
  - query dùng `date_from`, `date_to` (`YYYY-MM-DD`), `group_ids`, `user_ids`, `course_ids`, `course_category_ids`, `class_ids`, `sort_by`, `sort_order` (`ASC`|`DESC`), `page_index`, `page_size`;
  - `DashboardReportState` chỉ gồm `READY`, `NO_MANAGED_BRANCH`. Không có `is_stale`, không có `NOT_READY`.
- **Chữ trên màn:** tiếng Anh, lấy từ `report/constants/labels.ts`. Câu chính xác lấy nguyên từ hai spec. Chỗ chưa có chuỗi chính thức thì đánh `TODO(copy)`.
- **Định dạng:** số `en-US` (`1,250`); tỷ lệ một chữ số thập phân kèm `%` (`33.3%`), `null` hiện `No data`; ngày `dd/MM/yyyy`, giờ `HH:mm`; `as_of` hiện nguyên giờ có trong chuỗi, không đổi múi giờ.
- **Mã lỗi Backend:** `403|650001` ngoài phạm vi; `403|650002` thiếu quyền; `404|650007` không tìm thấy đối tượng.
- **Kiểu tạm:** mọi tên trường response không có trong DTO Backend đánh `// TODO(be-contract)`.
- **Kiểm sau mỗi task:**
  - `pnpm --dir /Users/hello/Documents/upbase-sources/ops-fe typecheck:ops-fe` exit 0;
  - `node /Users/hello/Documents/upbase-sources/ops-fe/scripts/lint-changed.mjs origin/staging` exit 0.
- **Xem trên trình duyệt:** `VITE_REPORT_MOCK=true pnpm --dir /Users/hello/Documents/upbase-sources/ops-fe dev:ops-fe`.
- **Commit:** mỗi task một commit trong `ops-fe`, message `feat(dashboard): <task> (UPLND-xxx)` khi task có sub-task Jira.

## Review Focus

1. **Tham số URL lạ hoặc sai** (`date_from` không phải ngày, `date_from` sau `date_to`, ngày sau hôm nay, `group_ids` rỗng hoặc có dấu phẩy thừa): màn bỏ qua giá trị sai, không crash, và không gửi giá trị sai xuống API. Thuộc Task 2.2.
2. **`?chart=` của trang SIS** bị xoá khi một bảng báo cáo đổi trang, hoặc tham số báo cáo lọt vào trang SIS: hai trang không được ghi đè tham số của nhau. Thuộc Task 2.6 và 3.1 (`isSetSearchParams={false}`).
3. **Tỷ lệ `null` hoặc mẫu số 0** ở mọi nơi (ô chỉ số, cột bảng, thanh tiến độ, thanh xếp chồng): hiện `No data`, thanh không vẽ `NaN`. Thuộc Task 2.1 và 2.5.
4. **Đổi bộ lọc khi drawer đang mở, hoặc mở drawer của chỉ số có giá trị 0:** drawer tải lại theo bộ lọc mới. Giá trị 0 thì ô không bấm được. Thuộc Task 2.6 và 4.1.
5. **`groupId` trên URL không tồn tại, hoặc nằm ngoài phạm vi khi `__mock_scope=branch`:** hiện câu trong màn, không hiện trang trắng. Thuộc Task 5.1.

---

## Sơ đồ file

Tạo mới (đường dẫn tính từ gốc `ops-fe`):

```
libs/core/src/types/dashboard/report.ts              kiểu, enum dạng const, query, response tạm
apps/ops-fe/src/apis/dashboard-report/index.ts       export cả hai class
apps/ops-fe/src/apis/dashboard-report/DashboardReportAPI.ts
apps/ops-fe/src/apis/dashboard-report/DashboardReportMockAPI.ts
features/dashboard/src/report/
  constants/labels.ts  constants/metrics.ts  constants/routes.ts
  utils/format.ts
  hooks/reportKeys.ts  hooks/useReportFilters.ts  hooks/useReportQueries.ts
  mock/seed.ts  mock/aggregate.ts  mock/invariants.ts  mock/state.ts
  shell/ReportShell.tsx  shell/ReportNotes.tsx  shell/report.scss
  filters/ReportFilterBar.tsx  filters/DateRangeFilter.tsx  filters/OptionFilter.tsx
  metrics/MetricTile.tsx  metrics/MetricGrid.tsx  metrics/StatusStackBar.tsx
  block/ReportBlock.tsx
  drill/DrillDrawer.tsx  drill/drillColumns.tsx
  organization/OrgOverviewPage.tsx  organization/OrgGroupPage.tsx
  organization/GroupCompareTable.tsx  organization/MembersTable.tsx
  organization/GroupCoursesTable.tsx  organization/GroupPath.tsx
  organization/ProfileLink.tsx
features/dashboard/src/components/chart-type-picker/reportOptions.ts
```

Sửa:
- `libs/core/src/constants/permission.ts`: thêm `TITLE_DASHBOARD_REPORT_GR`.
- `libs/core/src/types/api-service.interface.ts`: thêm `IDashboardReportAPI`.
- `libs/core/src/index.ts` hoặc barrel của types: export `report.ts`.
- `libs/state/src/context/FeatureContext.tsx`: thêm `DashboardReportAPI: IDashboardReportAPI`.
- `apps/ops-fe/src/index.tsx`: chọn class theo cờ.
- `apps/ops-fe/.env.example`: thêm `VITE_REPORT_MOCK=false`.
- `libs/service/src/request.ts` (`toastExceptions`) và `libs/service/src/en.exceptions.json`.
- `features/dashboard/src/routes.tsx` và `constants/routes.ts`.
- `features/dashboard/src/pages/index.tsx` và `components/chart-type-picker/index.tsx`.
- `libs/hooks/src/permission/useMenuData.tsx`: chỉ `active` của mục Dashboard.

## Kiểu dùng chung (Task 1.1 tạo, mọi task sau dùng)

Đặt ở `libs/core/src/types/dashboard/report.ts`. Enum viết dạng `const` object kèm `type` cùng tên, để file mock chỉ cần `import type`.

```ts
export const DashboardReportState = { READY: 'READY', NO_MANAGED_BRANCH: 'NO_MANAGED_BRANCH' } as const
export type DashboardReportState = (typeof DashboardReportState)[keyof typeof DashboardReportState]
// tương tự: DashboardType {ORGANIZATION, TRAINING}, DashboardScopeType {ALL, BRANCH, NONE},
// DashboardEmptyReason {NO_DATA, FILTERED_OUT}, DashboardLineState {NOT_STARTED, IN_PROGRESS, COMPLETED, OVERDUE},
// DashboardOrgDrilldownMetric {TOTAL_STAFF, ASSIGNED_STAFF, ALL, NOT_STARTED, IN_PROGRESS, COMPLETED, OVERDUE, OVERDUE_STAFF, BEHIND}

export interface IReportFilterQuery {
  date_from?: string; date_to?: string
  group_ids?: string[]; user_ids?: string[]; course_ids?: string[]; course_category_ids?: string[]; class_ids?: string[]
}
export interface IReportPageQuery { page_index: number; page_size: number; sort_by?: string; sort_order?: 'ASC' | 'DESC' }
export interface IReportMeta {
  as_of: string; state: DashboardReportState; empty_reason: DashboardEmptyReason | null
  date_range?: { from: string; to: string }; excluded_no_enrolled_date?: number
}
// TODO(be-contract): mọi kiểu dưới đây
export interface IOrgMetrics {
  total_staff: number; assigned_staff: number; training_coverage: number | null
  assigned_enrollments: number; not_started: number; in_progress: number; completed: number; overdue: number
  completion_rate: number | null; participation_rate: number | null; average_progress: number | null
  overdue_staff: number; behind: number
}
export type IOrgOverview = IReportMeta & { metrics: IOrgMetrics }
export type IOrgGroupDetail = IReportMeta & { metrics: IOrgMetrics; path: { id: string; name: string }[]; can_view_training_report: boolean; has_children: boolean }
export interface IOrgGroupRow { id: string; name: string; assigned_staff: number; participation_rate: number | null; average_progress: number | null; completion_rate: number | null }
export interface IOrgMemberRow { user_id: string; full_name: string; groups: string[]; required_courses: number; completed: number; in_progress: number; overdue: number; not_started: number; behind: number; average_progress: number | null }
export interface IOrgCourseRow { course_id: string; name: string; learners: number; learner_completion_rate: number | null; average_progress: number | null; overdue: number }
export interface IOrgDrillRow { key: string; user_id: string; full_name: string; groups: string[]; courses: string[]; class_name: string | null; status: DashboardLineState | null; progress: number | null; due_date: string | null }
export interface IReportPage<T> { items: T[]; meta: IMeta }
export type IReportPaged<T> = IReportMeta & { page: IReportPage<T>; may_differ_from_parent?: boolean }
export interface IReportAccess { dashboard_type: DashboardType; scope: DashboardScopeType; can_manage_schedules: boolean }
export interface IFilterOption { id: string; name: string; path?: string }
export type ReportFilterField = 'group' | 'user' | 'course' | 'course_category' | 'class'
```

Mọi method của API trả `Promise<IResponse<X>>` (`IResponse` của `@ops/core`). Phong bì như mọi API của `ops`, `fetcher` trả `res.data`.

---

## Task 1.1 + 1.2: Kiểu, hằng quyền, interface API, class thật

<!-- comet-task-ref:e882c99f-812e-4e84-9012-577d0fdf8fc0 -->
<!-- comet-task-ref:1f34ad7b-440a-4547-b5c2-0f23de5137cd -->

**Files:**
- Tạo `libs/core/src/types/dashboard/report.ts` (theo khối trên) và export nó qua barrel của `libs/core/src/types/dashboard/index.ts`.
- Sửa `libs/core/src/constants/permission.ts`:
  ```ts
  TITLE_DASHBOARD_REPORT_GR = {
    VIEW_ORG_ALL: 'gr_view_organization_report_all', VIEW_ORG_BRANCH: 'gr_view_organization_report_branch',
    VIEW_TRAINING_ALL: 'gr_view_training_report_all', VIEW_TRAINING_BRANCH: 'gr_view_training_report_branch',
  }
  ```
- Sửa `libs/core/src/types/api-service.interface.ts`, cạnh `IDashboardAPI`, và `libs/state/src/context/FeatureContext.tsx`.
- Tạo `apps/ops-fe/src/apis/dashboard-report/DashboardReportAPI.ts` và `index.ts`.

**Interfaces, produces:**
```ts
export interface IDashboardReportAPI {
  getAccess(): Promise<IResponse<IReportAccess[]>>                                   // GET reports/access
  getFilterOptions(q: { dashboard_type: DashboardType; field: ReportFilterField; search?: string; parent_group_id?: string } & IReportPageQuery): Promise<IResponse<IReportPage<IFilterOption>>> // GET reports/filter-options
  getOrgOverview(q: IReportFilterQuery): Promise<IResponse<IOrgOverview>>             // GET reports/organization/overview
  getOrgGroups(q: IReportFilterQuery & IReportPageQuery): Promise<IResponse<IReportPaged<IOrgGroupRow>>>
  getOrgGroupDetail(id: string, q: IReportFilterQuery): Promise<IResponse<IOrgGroupDetail>>
  getOrgGroupChildren(id: string, q: IReportFilterQuery & IReportPageQuery): Promise<IResponse<IReportPaged<IOrgGroupRow>>>
  getOrgMembers(q: IReportFilterQuery & IReportPageQuery & { group_id?: string; search?: string }): Promise<IResponse<IReportPaged<IOrgMemberRow>>>
  getOrgCourses(q: IReportFilterQuery & IReportPageQuery & { group_id?: string }): Promise<IResponse<IReportPaged<IOrgCourseRow>>>
  getOrgDrilldown(q: IReportFilterQuery & IReportPageQuery & { metric: DashboardOrgDrilldownMetric; group_id?: string }): Promise<IResponse<IReportPaged<IOrgDrillRow>>>
}
```

Class thật là static (như `DashboardAPI`) và gọi `fetcher('reports/...', { params })`. Mảng truyền qua `paramsSerializer` dạng `group_ids=a&group_ids=b`. Kiểm bằng cách so với cách `LearnerGroupAPI` gửi mảng (`apps/ops-fe/src/apis/learner-group/index.ts`) và làm giống.

- [ ] Kiểm: `typecheck:ops-fe` exit 0; `lint-changed` exit 0.
- [ ] Commit `feat(dashboard): report types, permissions and API contract`.

## Task 1.3: Seed, hàm tổng hợp, kiểm bất biến

<!-- comet-task-ref:e8299a3a-28b8-460d-b04e-f7e6ffb88c88 -->

**Files:** `features/dashboard/src/report/mock/seed.ts`, `aggregate.ts`, `invariants.ts`.

**Seed:**
- 1 gốc ẩn; 3 nhóm cấp 1: Sales, Engineering, Finance. Sales có Hà Nội và Hồ Chí Minh; Hà Nội có Team A. Finance là nhóm lá.
- 72 người. 3 người không thuộc nhóm nào. 2 người thuộc 2 nhóm. 7 người chưa được giao khoá nào.
- 6 khoá thuộc 3 danh mục.
- Khoảng 170 lượt, có ngày ghi danh trải từ 01/06/2026 đến 25/11/2026 và đủ bốn trạng thái. Một số lượt `behind`, một số lượt không có hạn học.
- Người dùng xem: `user-me`, quản lý trực tiếp Sales (cho `__mock_scope=branch`).
- Seed cố định, không random lúc chạy.

**Produces:**
```ts
export function aggregateOrgMetrics(lines: MockLine[], staff: MockUser[]): IOrgMetrics
export function filterLines(f: IReportFilterQuery, scope: 'all' | 'branch', groupId?: string): { lines: MockLine[]; staff: MockUser[]; excluded: number }
export function groupRows(parentId: string | null, f, scope): IOrgGroupRow[]   // parentId null = cấp so sánh
export function memberRows(f, scope, groupId?, search?): IOrgMemberRow[]
export function courseRows(f, scope, groupId?): IOrgCourseRow[]
export function drillRows(metric: DashboardOrgDrilldownMetric, f, scope, groupId?): IOrgDrillRow[]
export function sortAndPage<T>(rows: T[], q: IReportPageQuery, defaultSort: keyof T, defaultOrder: 'ASC'|'DESC'): IReportPage<T>
export function assertOrgInvariants(m: IOrgMetrics, drillCount?: { metric: DashboardOrgDrilldownMetric; rows: number; value: number }): void
```

Quy tắc tính theo bảng chỉ số PRD US4 (đã chép trong spec `organization-report`):
- **Tỷ lệ:** làm tròn một chữ số; mẫu số 0 trả `null`.
- **`total_staff`:** không lọc theo ngày, khoá, danh mục hay lớp.
- **`training_coverage`:** = người có lượt khớp (không lọc khoá/lớp) chia `total_staff`.
- **Cấp so sánh:**
  - phạm vi `all`: các nhóm cấp 1;
  - phạm vi `branch`: chỉ Sales;
  - có `group_ids`: chỉ các nhóm đó;
  - đang lọc ngày: ẩn nhóm không có lượt khớp.
- **Sắp mặc định:**
  - bảng nhóm theo `name` `ASC`;
  - người theo `overdue` `DESC`; hai dòng bằng nhau thì xếp theo tên.

`assertOrgInvariants` ném `Error('mock invariant: …')` khi:
- bốn trạng thái cộng lại khác `assigned_enrollments`;
- số dòng đi sâu khác con số;
- một tỷ lệ có mẫu số 0 mà không phải `null`.

Mọi import từ `@ops/core` trong `mock/` phải là `import type`.

- [ ] Kiểm: `typecheck:ops-fe` exit 0. Đọc lại `aggregate.ts` đối chiếu với từng dòng bảng chỉ số của spec.
- [ ] Commit.

## Task 1.4: Class mock và cờ env

<!-- comet-task-ref:53d5cc84-b192-456f-9cbf-3616468baccd -->

**Files:** `apps/ops-fe/src/apis/dashboard-report/DashboardReportMockAPI.ts`, `features/dashboard/src/report/mock/state.ts`, `apps/ops-fe/src/index.tsx`, `apps/ops-fe/.env.example`.

**Consumes:** `aggregate.ts` (Task 1.3). Vì cùng monorepo, class mock import từ `@ops/dashboard` nếu feature có export đó; nếu không thì export các hàm mock qua `features/dashboard/src/index.ts`.

**Produces:**
```ts
export function readMockState(): { state?: 'no_branch'|'filtered_out'|'no_data'|'error'|'out_of_scope'|'not_found'; scope: 'all'|'branch' } // đọc window.location.search
export class DashboardReportMockAPI /* implements IDashboardReportAPI, static methods */
```

- Mỗi method `await delay(400)`.
- Mỗi method gắn meta: `as_of` dạng `YYYY-MM-DDTHH:mm:ss+07:00` lấy giờ hiện tại; `state`; `empty_reason`; `date_range` và `excluded_no_enrolled_date` khi có `date_from`.
- Mỗi method gọi `assertOrgInvariants` khi `import.meta.env.DEV`.

Hành vi theo `__mock_state`:
- `no_branch`: `state: 'NO_MANAGED_BRANCH'`.
- `filtered_out` và `no_data`: `empty_reason` tương ứng. Khối 13 chỉ số vẫn trả `total_staff` và `training_coverage`.
- `error`: ném lỗi 500.
- `out_of_scope`: ném lỗi dạng axios
  ```ts
  { isAxiosError: true, response: { status: 403, data: { success: false, error: { code: '403|650001' } } } }
  ```
  Chỉ ném ở `getOrgGroupDetail` và các API có `group_id`.
- `not_found`: tương tự với `404|650007`.

Ngoài ra, khi `scope` là `branch` mà `groupId` nằm ngoài Sales thì ném lỗi `403|650001`.

Trong `index.tsx`:
```ts
DashboardReportAPI: import.meta.env.VITE_REPORT_MOCK === 'true' ? DashboardReportMockAPI : DashboardReportAPI
```

- [ ] Kiểm: `typecheck` và `lint-changed` exit 0. Chạy dev với cờ `true` thì tab Network không có `/reports/*`; chạy với cờ `false` thì có request `/reports/access`. Kiểm sau khi Task 3.1 xong.
- [ ] Commit.

## Task 1.5: Mã lỗi không toast

<!-- comet-task-ref:0b111d06-3f3d-4d40-a995-caa0186b4795 -->

**Files:** `libs/service/src/request.ts` (mảng `toastExceptions`, khoảng `:172-189`), `libs/service/src/en.exceptions.json`.

- Thêm `'403|650001', '403|650002', '404|650007'` cùng một dòng comment lý do: màn báo cáo tự hiện câu.
- Thêm message tiếng Anh cho `6500xx`: lấy message tiếng Việt của Backend (`lms-be:libs/constants/src/lib/exceptions/exceptions.message.ts` trên nhánh Backend) và viết tiếng Anh cùng nghĩa, đánh `TODO(copy)`.

- [ ] Kiểm: diff chỉ thêm 3 mã và các message; `typecheck` exit 0.
- [ ] Commit.

## Task 2.1: Nhãn, định nghĩa chỉ số, định dạng, query keys

<!-- comet-task-ref:27f8cda3-5e76-4f36-8787-3006d2e15a29 -->

**Produces:**
```ts
// report/utils/format.ts
export const formatNumber = (v: number | null | undefined): string          // 1250 -> "1,250"; null -> "No data"
export const formatPercent = (v: number | null | undefined): string         // 33.3 -> "33.3%"; 66.666 -> "66.7%"? KHÔNG làm tròn lại: hiển thị toFixed(1) của giá trị BE (BE đã làm tròn)
export const formatAsOf = (asOf: string): string                            // "2026-11-26T14:05:00+07:00" -> "14:05 on 26/11/2026" (dayjs.parseZone hoặc cắt chuỗi; không đổi múi giờ)
export const formatDate = (isoDate: string | null): string                  // "2026-11-21" -> "21/11/2026"; null -> ""
// report/constants/metrics.ts
export interface MetricDef { key: keyof IOrgMetrics; label: string; formula: string; unit: 'people' | 'enrollments' | 'percent'; drill?: DashboardOrgDrilldownMetric }
export const ORG_METRICS: MetricDef[]   // 13 mục, thứ tự như spec; drill: TOTAL_STAFF, ASSIGNED_STAFF, ALL, NOT_STARTED, IN_PROGRESS, COMPLETED, OVERDUE, OVERDUE_STAFF, BEHIND
// report/hooks/reportKeys.ts
export const reportKeys = { all: ['report-dashboard'] as const, access: () => [...], orgOverview: (f) => [...], orgGroups: (f, p) => [...], orgGroup: (id, f) => [...], orgChildren: (id, f, p) => [...], orgMembers: (id, f, p, s) => [...], orgCourses: (id, f, p) => [...], orgDrill: (metric, id, f, p) => [...], options: (field, search, parent) => [...] }
```

- `labels.ts` theo bảng nhãn PRD, gồm mọi câu của hai spec.
- Dòng đơn vị: `Unit: unique people` hoặc `Unit: enrollments`.

- [ ] Kiểm: `typecheck` exit 0. Trong phần mô tả task, ghi 4 ví dụ input và output của `format.ts` để reviewer đối chiếu.
- [ ] Commit `(UPLND-589)`.

## Task 2.2: `useReportFilters`

<!-- comet-task-ref:90a0ed8f-3d08-4556-83db-9d6d2459f7dc -->

**Produces:**
```ts
export interface ReportFilters extends IReportFilterQuery {}
export function useReportFilters(): {
  filters: ReportFilters                       // đã làm sạch: bỏ ngày sai định dạng, cặp ngày thiếu, date_from > date_to, ngày > hôm nay; bỏ id rỗng
  setFilters(next: Partial<ReportFilters>): void   // ghi URL, replace: true, giữ path và tham số không phải bộ lọc (drill, __mock_*)
  clear(): void                                 // xoá 7 tham số lọc và drill, giữ path và __mock_*
  drill: DashboardOrgDrilldownMetric | null
  setDrill(m: DashboardOrgDrilldownMetric | null): void
  hasCourseFilter: boolean                      // course_ids | course_category_ids | class_ids khác rỗng
}
```

Mảng mã hoá trên URL dạng `a,b`.

- [ ] Kiểm, theo Review Focus 1: mở `?date_from=abc&group_ids=,x,` thì màn chạy, `filters` chỉ còn `group_ids: ['x']`. Mở `?date_from=2026-10-20&date_to=2026-10-10` thì không có bộ lọc ngày. Ghi kết quả vào báo cáo task.
- [ ] Commit `(UPLND-594)`.

## Task 2.3: `ReportFilterBar`

<!-- comet-task-ref:f8722fba-1f12-4d9f-9e89-4f03779a66e8 -->

**Consumes:** `useReportFilters`, `getFilterOptions`.

**Props:**
```ts
{ dashboardType: DashboardType; parentGroupId?: string; onSingleGroupSelected?: (id: string) => void }
```

**Date range:**
- Dùng `RangeDateTimePicker` (cần `control` của react-hook-form: một `useForm` cục bộ cho riêng ô này), `disabledDate = d > today`.
- Chỉ điền một ô thì hiện dòng nhắc "Select both a start date and an end date.".
- Ngày bắt đầu sau ngày kết thúc thì hiện "The start date must be on or before the end date." và không gọi `setFilters`.

**Năm ô chọn nhiều:**
- Dùng `BaseSelectLoadMore` (`mode=multiple`), tìm có debounce 300ms, trang 20.
- Ô Group hiện `path` của option; khi có `parentGroupId` thì gửi `parent_group_id`.
- Chọn đúng 1 nhóm và có `onSingleGroupSelected` thì gọi hàm đó thay vì `setFilters`.

**Nút:** Clear filters gọi `clear()`.

- [ ] Kiểm: ba scenario "Kiểm khoảng ngày" và scenario "Bộ lọc nhiều giá trị".
- [ ] Commit `(UPLND-591, UPLND-594)`.

## Task 2.4: `ReportShell` và ghi chú

<!-- comet-task-ref:e63874f2-40b9-48bf-9477-8ccc949d60d0 -->

**Props:**
```ts
{ title: string; breadcrumbs: {title: string; path?: string}[]; meta?: IReportMeta; filterBar: ReactNode; children: ReactNode }
```

**Nội dung:**
- Đầu màn: `PageLayouts`, dòng `Updated at <formatAsOf>` khi có `meta`, nút Export Excel chưa hoạt động (`disabled`, tooltip `TODO(copy)` "Coming soon").
- `ReportNotes`: câu khoảng ngày khi `meta.date_range`; câu số lượt bị loại khi `excluded_no_enrolled_date > 0`.
- `meta.state === 'NO_MANAGED_BRANCH'`: thay `children` bằng câu của spec, nút Export mờ.

- [ ] Kiểm: `__mock_state=no_branch`; lọc 01/10/2026 đến 31/10/2026 thì hai câu ghi chú hiện.
- [ ] Commit `(UPLND-589)`.

## Task 2.5: `ReportBlock`, `MetricTile`, `MetricGrid`, `StatusStackBar`

<!-- comet-task-ref:6c93f5b8-b892-4d77-806a-5ad09b70e0c6 -->

**Produces:**
```ts
ReportBlock: { title?: string; query: { isLoading: boolean; isError: boolean; error: unknown; refetch(): void }; emptyReason?: DashboardEmptyReason | null; children: ReactNode; skeletonRows?: number }
// lỗi 403|650001 -> câu outside scope; 404|650007 -> câu not found; khác -> "Couldn't load data. Please reload the page." + nút "Reload" (refetch)
// đọc mã bằng helper getReportErrorCode(err): string | undefined  (err.response.data.error.code)
MetricTile: { def: MetricDef; value: number | null; onDrill?: () => void; note?: ReactNode }   // onDrill chỉ khi def.drill và value > 0
StatusStackBar: { counts: Record<DashboardLineState, number>; total: number }                 // 4 đoạn, lớp màu theo badge-pending/active/approved/reject; total 0 -> thanh rỗng, không NaN
MetricGrid: { metrics?: IOrgMetrics; emptyReason?: DashboardEmptyReason | null; hasCourseFilter: boolean; onDrill(m): void }
// emptyReason khác null: giữ ô total_staff và training_coverage, các ô theo lượt thay bằng câu rỗng (design 7a)
```

Bố cục lưới và ô theo prototype `index-color.html` màn Organization Report: hàng 5 ô, rồi khối bốn trạng thái và 3 ô. Đây là GAP: giữ đơn giản, đánh `TODO(design)`.

- [ ] Kiểm: `__mock_state=error`, `filtered_out`, `no_data`, `out_of_scope`. Tỷ lệ `null` hiện `No data` (Review Focus 3). Hook design-system không báo lỗi.
- [ ] Commit `(UPLND-589)`.

## Task 2.6: `DrillDrawer`

<!-- comet-task-ref:87ae590b-a97c-459f-a17d-9060ae7e0989 -->

**Props:**
```ts
{ open: boolean; title: string; value: number; columns: ColumnsType<T>; fetchPage(q: IReportPageQuery): Promise<IResponse<IReportPaged<T>>>; queryKey: unknown[]; onClose(): void; rowKey: keyof T }
```

- `BaseDrawer` với `width='50%'` và `showFooter={false}`.
- `Table` với `isSetSearchParams={false}`, phân trang bằng state cục bộ, `page_size` 20.
- Query key chứa bộ lọc, nên đổi bộ lọc thì tải lại (Review Focus 4).
- Cột theo spec; `due_date` null hiện `No due date`.

- [ ] Kiểm: mở drawer, tải lại trang, drawer mở lại đúng. `?chart=` của SIS không bị đụng (Review Focus 2).
- [ ] Commit `(UPLND-593)`.

## Task 3.1: Thẻ ở lưới chọn loại

<!-- comet-task-ref:badeb73e-e634-4989-85da-1e46c4bd6365 -->

**Files:** `components/chart-type-picker/index.tsx`, `components/chart-type-picker/reportOptions.ts` (mới), `pages/index.tsx`.

- Mở rộng kiểu:
  ```ts
  type PickerValue = ChartType | 'organization-report'
  ```
  `IChartTypeOption.value: PickerValue`, `onChange(value: PickerValue)`.
- `reportOptions.ts` export `REPORT_OPTIONS` (1 mục Organization Report) và `isReportOption(v)`.
- `pages/index.tsx`:
  - nối `REPORT_OPTIONS` khi `useHasPermission([VIEW_ORG_ALL, VIEW_ORG_BRANCH])` có một khoá `true`; superadmin qua sẵn trong hook;
  - `onChange` của mục báo cáo gọi `navigate(ORG_REPORT_ROUTES.OVERVIEW)`, không đặt `?chart=`;
  - thẻ báo cáo dùng icon có sẵn trong `ChartTypeIcons`, hoặc một icon Keenicons của `@ops/ui`.

- [ ] Kiểm: `wc -l features/dashboard/src/pages/index.tsx` nhỏ hơn 300. Thẻ SIS chạy như cũ. Thẻ mới mở route báo cáo.
- [ ] Commit.

## Task 3.2: Route và menu

<!-- comet-task-ref:04f422b8-d069-4c59-b555-22941f294b86 -->

**Produces:**
```ts
// report/constants/routes.ts
export const ORG_REPORT_ROUTES = {
  OVERVIEW: '/operation-dashboard/organization-report',
  GROUP: '/operation-dashboard/organization-report/groups/:groupId',
}
export const orgGroupPath = (id: string, search?: string) => string
```

- Trong `routes.tsx`, hai route bọc
  ```tsx
  withAuthComponents(() => <PermissionRoute permissions={[VIEW_ORG_ALL, VIEW_ORG_BRANCH]}><Page/></PermissionRoute>)
  ```
  theo mẫu `features/group/src/routes.tsx:20-36`. Thêm `ORG_REPORT_ROUTES` vào `DASHBOARD_ROUTES` để `pageLink` có.
- `useMenuData.tsx:189-195`: đổi `active` của mục SIS Operational/Dashboard thành `location.pathname.startsWith(PageLink.DASHBOARD)`.

- [ ] Kiểm: người không có quyền mở URL thì thấy `PageAccessDenied`. Menu sáng ở cả hai route.
- [ ] Commit.

## Task 4.1 + 4.2 + 4.3: Màn tổng quan

<!-- comet-task-ref:0add1701-ebb2-4a55-8518-5bdbc6723fae -->
<!-- comet-task-ref:24c9d052-0697-4bd4-af30-8d5c3270f5b6 -->
<!-- comet-task-ref:01b43b79-a905-4f90-aaad-d73f863b877e -->

**Files:** `organization/OrgOverviewPage.tsx`, `organization/GroupCompareTable.tsx`, `hooks/useReportQueries.ts`.

**Produces** (`useReportQueries.ts`):
```ts
export function useOrgOverview(f): UseQueryResult<IResponse<IOrgOverview>>
export function useOrgGroups(f, p): UseQueryResult<IResponse<IReportPaged<IOrgGroupRow>>>   // keepPreviousData: true
// tương tự: useOrgGroupDetail, useOrgGroupChildren, useOrgMembers, useOrgCourses, useOrgDrill (dùng ở Task 5.x)
```

`GroupCompareTable`:
- Props:
  ```ts
  { fetch: (p) => ...; queryKey; onOpenGroup(id: string): void; emptyText: string }
  ```
  Dùng lại cho bảng nhóm con ở Task 5.2.
- Cột Group, Employees assigned training, Participation rate, Average progress, Enrollment completion rate. Hai cột tỷ lệ tiến độ có thanh `Progress` của antd.
- Sort qua `onChange` của antd: map `sorter.field` thành `sort_by`, `ascend`/`descend` thành `ASC`/`DESC`. Không có sorter thì `name` `ASC`. Đổi sort thì về trang 1.
- Ghi chú dưới bảng. Rỗng hiện "There are no groups in the structure yet.".

`OrgOverviewPage`:
- Dùng `ReportShell`, `ReportFilterBar` với `onSingleGroupSelected={id => navigate(orgGroupPath(id, searchKhôngCóGroupIds))}`, `MetricGrid` và `DrillDrawer` (khi `drill` khác null).
- Bấm tên nhóm trong bảng thì `navigate(orgGroupPath(id, search bỏ group_ids và drill))`.
- Ghi chú khi `hasCourseFilter` hiện cạnh Total employees và Training coverage.

- [ ] Kiểm:
  - các scenario "Tổng quan 13 chỉ số", "Ghi chú khi lọc theo khoá hoặc lớp", "Bảng so sánh nhóm", "Chọn nhóm ở bộ lọc Group";
  - `__mock_scope=branch` thì bảng chỉ có Sales;
  - Review Focus 4: ô có giá trị 0 không bấm được.
- [ ] Commit `(UPLND-590, UPLND-591)`.

## Task 5.1 + 5.2: Chi tiết nhóm, nhóm con, khoá

<!-- comet-task-ref:df99026c-9a5c-4fe4-a0cb-654db9768f60 -->
<!-- comet-task-ref:800dc684-f9d1-4cb8-92fc-0e1c4c3c00ee -->

**Files:** `organization/OrgGroupPage.tsx`, `organization/GroupPath.tsx`, `organization/GroupCoursesTable.tsx`.

`OrgGroupPage`:
- `groupId` lấy từ `useParams`.
- `GroupPath` hiện `detail.path`; mỗi cấp là link `orgGroupPath(id, search bỏ group_ids)`.
- `ReportFilterBar` với `parentGroupId={groupId}` và `onSingleGroupSelected` sang nhóm con.
- `MetricGrid`.
- `GroupCompareTable` của `getOrgGroupChildren`, ẩn khi `detail.has_children === false`.
- `MembersTable` (Task 5.3), `GroupCoursesTable`, `DrillDrawer` với `group_id`.
- Lỗi của `useOrgGroupDetail` đi qua `ReportBlock`: `650001` và `650007` hiện câu thay toàn bộ nội dung (Review Focus 5).

`GroupCoursesTable`:
- Cột Course, Learners, Learner completion rate, Average progress, Overdue; phân trang server.
- Chưa có link sang Training Report.

- [ ] Kiểm: các scenario "Chi tiết một nhóm" và "Bảng nhóm con"; `__mock_state=out_of_scope`, `not_found`; `/groups/khong-ton-tai`.
- [ ] Commit `(UPLND-592)`.

## Task 5.3: Danh sách người

<!-- comet-task-ref:782abb43-f886-452b-99d2-f5d2cbcc0a05 -->

**File:** `organization/MembersTable.tsx`.

**Props:** `{ groupId: string; filters: ReportFilters }`.

- Cột theo spec; cột Group nối `groups` bằng `, `.
- Sort server, mặc định `overdue` `DESC`.
- Ô `Search` (`@ops/ui`) có placeholder "Search by full name", debounce 300ms, gõ thì về trang 1.
- Họ tên hiển thị bằng `ProfileLink` (Task 5.4).

- [ ] Kiểm: hai scenario của "Danh sách người của nhóm".
- [ ] Commit `(UPLND-592)`.

## Task 5.4: Đi sâu và hồ sơ học tập

<!-- comet-task-ref:eab6e420-9e75-47bf-8972-499debed99f4 -->

**Files:** `drill/drillColumns.tsx`, `organization/ProfileLink.tsx`.

**`drillColumns`:**
```ts
drillColumns(metric): ColumnsType<IOrgDrillRow>
```
- Cột Full name, Group, Course, Class, Status (`StatusBadge`), Progress, Due date.
- Chỉ số đếm người thì cột Course nối `courses`.
- Tiêu đề drawer:
  ```ts
  `${METRIC_LABEL[metric]}: ${formatNumber(value)}`
  ```

**`ProfileLink`:**
```ts
{ userId: string; name: string; dateFiltered: boolean }
```
- Hiện như link. Bấm thì `toast.info("This person doesn't have a learning profile yet.")`; đánh `TODO(LMS-F004)` cho hằng route.
- Khi `dateFiltered`, bọc `Tooltip` "The learning profile shows all enrollments, regardless of the date range.".

- [ ] Kiểm: các scenario "Đi sâu từ một chỉ số đếm" (kể cả người không có lượt) và "Mở hồ sơ học tập". Drawer vẫn mở sau khi bấm tên.
- [ ] Commit `(UPLND-593)`.

## Task 6.1 + 6.2: Kiểm tra tích hợp

<!-- comet-task-ref:f4f3d379-7053-494d-afe2-970cf5a2bbed -->
<!-- comet-task-ref:56e38602-447a-4a65-b738-306c9cf09aee -->

**Task 6.1** do phiên chính chạy, không giao subagent:
- `pnpm --dir ../ops-fe build:ops-fe`, `typecheck:ops-fe`, `lint-changed origin/staging`; cả ba exit 0.
- `git -C ../ops-fe diff --name-only origin/staging... | xargs wc -l`: không file mới nào từ 300 dòng trở lên.

**Task 6.2:**
- Đi hết các scenario của hai spec với `VITE_REPORT_MOCK=true`, chụp màn hình các trạng thái.
- So với prototype `index-color.html`. Ghi phần khác biệt và 6 GAP vào báo cáo verify.
- Console không có lỗi `mock invariant`.

## Ghi chú cho người điều phối

- **Thứ tự:** 1.1+1.2 → 1.3 → 1.4 → 1.5 → 2.1 → 2.2 → 2.3 → 2.4 → 2.5 → 2.6 → 3.1 → 3.2 → 4.x → 5.1+5.2 → 5.3 → 5.4 → 6.x. Phụ thuộc chặt, nên làm tuần tự, không song song.
- **Review standard:** review sau 1.4 (DI và mock), 2.2 (URL state), 2.6 + 3.1 (query string, trang SIS), 3.2 (quyền), 5.4 (luồng đầy đủ). Review tích hợp cuối nằm ở Verify.
- **Mọi prompt giao việc** (implementer, reviewer, fix) phải: nói rõ đường dẫn `ops-fe`; yêu cầu đọc các file ở mục Global Constraints trước tiên; tìm component có sẵn bằng `grep` hoặc `codegraph_search -p <ops-fe>` trước khi viết UI; không viết hex; chỉ tạo component mới khi không có cái nào phù hợp và ghi lý do vào ghi chú task.
