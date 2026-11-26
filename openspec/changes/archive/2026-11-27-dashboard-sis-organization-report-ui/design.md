---
comet_change: dashboard-sis-organization-report-ui
role: technical-design
canonical_spec: openspec
archived-with: 2026-11-27-dashboard-sis-organization-report-ui
status: final
---

Tech design: ../uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md @ 6edf8ed

# Design

## Context

Lý do làm change này và phạm vi của nó: xem `proposal.md`. Yêu cầu: xem hai delta spec `report-shell` và `organization-report`. Kiến trúc Frontend chung đã nằm ở `fe-technical-design.md` 0.4 (D1 đến D21) và không chép lại ở đây. File này chỉ ghi những quyết định riêng của đợt UI với dữ liệu giả, và những điểm sửa lại bản 0.4 cho khớp Backend.

**Nguồn và độ tin cậy:**
- **Code `ops-fe`.** Đọc qua codekb `docs/codekb/ops-fe/` (CURRENT tại `origin/staging` `7874dd341`), đặc biệt `areas/dashboard.md`. Nhánh làm việc `feat/ui-report-dashboard` tạo từ chính commit đó.
- **Hợp đồng Backend.** Lấy từ `lms-be` `origin/feature/report-dashboard`, gồm:
  - `openspec/changes/upbase-221101-report-dashboard/design.md` mục API;
  - `libs/interface/src/lib/dto/dashboard/common/dashboard-filter-query.dto.ts`;
  - `dashboard-report-meta.dto.ts`;
  - `libs/constants/src/lib/dashboard/dashboard.constants.ts:75-130`.
- **Bố cục.** Prototype `upbase-aidlc/.../261126-report-dashboard-prototy/prototype/index-color.html`. Chưa được duyệt chính thức, có 6 chỗ đánh dấu GAP.

**Ràng buộc từ code hiện có** (`docs/codekb/ops-fe/areas/dashboard.md`):
- `ops-fe:features/dashboard/src/pages/index.tsx` đã 288 dòng, sát giới hạn 300 dòng mỗi file (`ops-fe:.claude/rules/01-code-placement.md:39-43`).
- Route `/operation-dashboard` không có `PermissionRoute`.
- Chỉ `?chart=` nằm trên URL.
- Interceptor tự toast mọi lỗi 403 (`ops-fe:libs/service/src/request.ts:172-189,220-225`).
- `Table` của `@ops/ui` ghi đè toàn bộ query string khi `isSetSearchParams` là `true` (`ops-fe:libs/ui/src/common/table/Table.tsx:70-80`), và `{...props}` truyền vào sẽ thay `onChange` của nó (`:115-158`).

## Goals / Non-Goals

**Goals:**
- Dựng đủ màn của Organization Report và khung dùng chung trên dữ liệu giả, sao cho khi nối Backend chỉ phải đổi một chỗ: chọn implementation của API.
- Khung (`ReportShell`, bộ lọc, ô chỉ số, trạng thái, drawer) đủ chung để change Training Report dùng lại nguyên vẹn.

**Non-Goals:**
- Không gọi API thật.
- Không làm Export Excel thật: nút có mặt nhưng chưa hoạt động.
- Không đổi form vai hay menu theo quyền mới; quyền trong đợt này đọc từ `GET /reports/access` của nguồn giả.
- Không làm Training Report, Points và Activity, lịch gửi, nhật ký thao tác.
- Không sửa `lms-be`, `lms-fe`, `lms-package`.

## Decisions

### 1. Đi theo hợp đồng Backend, sửa lại bản FE 0.4 ở ba điểm

| Bản FE 0.4 | Backend (`feature/report-dashboard`) | Change này |
|---|---|---|
| `enrolled_from`, `enrolled_to` | `date_from`, `date_to` (`DashboardFilterQueryDto`) | Dùng `date_*` trên URL và trong query |
| `is_stale`, `state: NOT_READY` | `DashboardReportState` chỉ có `READY`, `NO_MANAGED_BRANCH`; `as_of` là thời điểm request | Không làm cảnh báo số liệu cũ và màn "đang tính lần đầu" (lệch có chủ ý với PRD AC1.5) |
| `enrolled_range` | `date_range: {from, to}`, `excluded_no_enrolled_date` | Theo `DashboardReportMetaDto` |

Đã cân nhắc giữ trạng thái stale để chờ Backend đổi ý, nhưng không chọn: mã chết, và QA sẽ kiểm một trạng thái không bao giờ xảy ra.

### 2. Kiểu dữ liệu ở `libs/core`; response Organization Report là bản tạm

- Enum và kiểu chung chép theo Backend, để ở `ops-fe:libs/core/src/types/dashboard/report.ts` (file mới):
  - `DashboardType`, `DashboardScopeType`, `DashboardReportState`, `DashboardEmptyReason`, `DashboardLineState`, `DashboardOrgDrilldownMetric`;
  - `IReportFilterQuery`, `IReportMeta`.
- Hằng 4 permission `gr_view_*` thêm vào `ops-fe:libs/core/src/constants/permission.ts`.
- DTO response của Organization Report chưa có trên Backend (`dto/dashboard/organization/index.ts` rỗng). Frontend đặt tạm tên trường theo snake_case của Backend, theo bảng chỉ số PRD US4, và đánh dấu `// TODO(be-contract)`:
  - 13 chỉ số: `total_staff`, `assigned_staff`, `training_coverage`, `assigned_enrollments`, `not_started`, `in_progress`, `completed`, `overdue`, `completion_rate`, `participation_rate`, `average_progress`, `overdue_staff`, `behind`;
  - bảng nhóm, người, khoá và đi sâu đặt tương tự.

  Lý do chọn snake_case theo Backend: khi Backend viết DTO thì phần lệch nhỏ nhất. Phương án dùng camelCase rồi map sẽ thêm một lớp chuyển đổi không cần thiết.

### 3. Nguồn dữ liệu: một interface, hai implementation, chọn bằng cờ env

- `IDashboardReportAPI` khai ở `ops-fe:libs/core/src/types/api-service.interface.ts`, cạnh `IDashboardAPI` (`:1505`). Method bám đường dẫn Backend:
  - `getAccess`;
  - `getFilterOptions`;
  - `getOrgOverview`;
  - `getOrgGroups`;
  - `getOrgGroupDetail`;
  - `getOrgGroupChildren`;
  - `getOrgMembers`;
  - `getOrgCourses`;
  - `getOrgDrilldown`.
- Hai class ở `ops-fe:apps/ops-fe/src/apis/dashboard-report/`:
  - `DashboardReportAPI` gọi `fetcher` tới `/reports/*`. Viết sẵn nhưng chưa dùng.
  - `DashboardReportMockAPI` trả dữ liệu giả, có `delay()` như mẫu Group (`ops-fe:features/group/src/services/mock-state.ts:17-18`).
- Chọn class trong `apps/ops-fe/src/index.tsx` bằng `import.meta.env.VITE_REPORT_MOCK === 'true'`, rồi inject qua `FeatureContextProps` (`ops-fe:libs/state/src/context/FeatureContext.tsx:4-67`) theo 4 bước DI ở `docs/codekb/ops-fe/architecture.md`.

Các phương án đã cân nhắc:
- `msw`: thêm phụ thuộc và service worker, trong khi repo chưa có tiền lệ.
- Mock thẳng trong hook như Group: lúc nối Backend phải sửa từng hook.

Chọn DI vì component và hook không biết nguồn nào đang chạy.

### 4. Dữ liệu giả được tính, không viết cứng con số

- Một bộ seed nhỏ (khoảng 3 nhóm cấp 1, 2 cấp sâu, khoảng 70 người, 6 khoá, khoảng 170 lượt) ở `features/dashboard/src/report/mock/`.
- Hàm tổng hợp tính 13 chỉ số, bảng nhóm và đi sâu từ seed theo bộ lọc. Nhờ vậy bốn trạng thái luôn cộng bằng tổng, số dòng đi sâu bằng con số, và lọc ngày làm đổi số thật.
- Nhóm cấp so sánh theo Backend (`lms-be` design, mục Khái niệm chính, "Nhóm cấp so sánh"): phạm vi `ALL` lấy các nhóm ngay dưới gốc; phạm vi `BRANCH` lấy các nhóm người xem quản lý trực tiếp.
- Hai tham số URL chỉ dùng khi mock. Ngoài chế độ mock thì chúng bị bỏ qua.
  - `__mock_scope=all|branch`, mặc định `all`. Dùng để QA xem phạm vi nhánh mà chưa cần form vai.
  - `__mock_state=no_branch|filtered_out|no_data|error|out_of_scope|not_found`, để QA xem từng trạng thái.
- Lỗi do mock ném ra có cùng dạng lỗi axios mà `request.ts` sinh ra: `response.status` và `response.data.error.code`. Nhờ vậy mã xử lý lỗi của màn không phân biệt mock hay thật.

### 5. Route, URL state và nơi đặt mã

- Route mới trong `ops-fe:features/dashboard/src/routes.tsx`, bọc `withAuthComponents` và `PermissionRoute permissions=[ORG_ALL, ORG_BRANCH]`, theo mẫu `ops-fe:features/group/src/routes.tsx:22-36`:
  - `/operation-dashboard/organization-report`;
  - `/operation-dashboard/organization-report/groups/:groupId`.
- Mã mới nằm dưới `features/dashboard/src/report/`, gồm `shell/`, `filters/`, `metrics/`, `drill/`, `organization/`, `mock/`, `hooks/`, `constants/`. Cách đặt này tránh làm phình `pages/index.tsx`.
- Bộ lọc giữ trên URL bằng một hook riêng `useReportFilters` đọc và ghi `useSearchParams`:
  - mảng nối bằng `,`, ngày dạng `YYYY-MM-DD`;
  - drawer dùng thêm `drill` (giá trị là metric).

  Không dùng `useTableFilters` (`ops-fe:libs/hooks/src/useTableQuery.tsx:39-104`), vì hàm này đổi `Date` sang ISO và đọc mọi giá trị ra chuỗi, nên vẫn phải viết lại phần chuyển đổi.
- Phân trang và sắp xếp của từng bảng nằm trong state của component, không lên URL, để không đụng `?chart=`. `Table` luôn được truyền `isSetSearchParams={false}`. Sort đọc từ `onChange` của antd và giữ phân trang (pitfall 3 và 4 ở `areas/dashboard.md` mục 10).
- `group_ids` khi đi giữa tổng quan và chi tiết nhóm:
  - mở một nhóm (từ bảng, hoặc chọn đúng một nhóm ở bộ lọc) thì nhóm đó nằm trên path `:groupId` và `group_ids` cũ bị bỏ; các tham số lọc khác giữ nguyên;
  - ở chi tiết nhóm, bộ lọc Group chỉ liệt kê nhóm con (`filter-options` với `parent_group_id`); chọn đúng một nhóm con thì sang chi tiết nhóm con đó, chọn nhiều thì lọc tại chỗ bằng `group_ids`;
  - "Clear filters" chỉ xoá query string, không rời nhóm đang mở.
- react-query v3, query key factory `reportKeys` gốc `['report-dashboard']`, theo mẫu `groupKeys` (`ops-fe:features/group/src/hooks/groupKeys.ts:3-17`).
  - Mỗi khối là một query riêng, nên lỗi và tải theo từng khối.
  - `keepPreviousData` chỉ dùng cho đổi trang của bảng (D13 của bản 0.4).

### 6. Lối vào và menu

- Thẻ Organization Report thêm vào danh sách thẻ của `ChartTypePicker`. Danh sách được tách ra file riêng để `pages/index.tsx` không vượt 300 dòng. `IChartTypeOption.value` được mở rộng để nhận thẻ báo cáo; bấm thẻ báo cáo thì `navigate` sang route báo cáo, không đặt `?chart=`.
- Thẻ hiện theo permission trong profile (`useHasPermission` với 2 khoá Organization Report; `superadmin` luôn qua), cùng nguồn với `PermissionRoute`, để thẻ và route không bao giờ lệch nhau. `getAccess()` chỉ dùng để biết phạm vi (`ALL` hay `BRANCH`).
- Câu "chưa được cấp quyền" chỉ hiện khi không có thẻ nào.
- Menu: chỉ sửa `active` của mục Dashboard để route con vẫn sáng (`ops-fe:libs/hooks/src/permission/useMenuData.tsx:189-195`, hiện so bằng `===`). Không thêm `case` quyền mới vì form vai chưa cấp các quyền này.

### 7. Lỗi 403 ngoài phạm vi

Nguồn giả ném lỗi có `error.code` là `403|650001` (`DASHBOARD_OUT_OF_SCOPE` ở `lms-be:libs/constants/src/lib/exceptions/exceptions.code.ts` trên nhánh Backend). Cùng với `403|650002` (`DASHBOARD_FORBIDDEN_SCOPE`) và `404|650007` (`DASHBOARD_OBJECT_NOT_FOUND`, ví dụ `groupId` trên URL không tồn tại), mã này thêm vào `toastExceptions` (`ops-fe:libs/service/src/request.ts:172-189`), để màn tự hiện câu "outside the scope" mà không bị toast đè. Đã cân nhắc chặn trước bằng `PermissionRoute`, nhưng không đủ: người có quyền mà mở nhóm ngoài nhánh vẫn nhận 403 từ dữ liệu.

Câu hiện trong màn:
- 650001 dùng câu "outside the scope" của PRD;
- 650002 dùng trang không có quyền;
- 650007 tạm "This group doesn't exist or has been removed.", đánh `TODO(copy)`.

### 7a. Rỗng theo khối và định dạng `as_of`

- Mỗi khối đọc `empty_reason` trong response của chính nó. Ở khối 13 chỉ số, Total employees in scope và Training coverage (tính theo người trong phạm vi, không theo lượt) vẫn hiện số; các ô tính theo lượt thay bằng câu rỗng (BR8.3). Bảng so sánh, bảng nhóm con, danh sách người và danh sách khoá mỗi bảng hiện rỗng theo response của mình.
- `as_of`: Backend ghi "trả theo giờ tenant". Frontend hiện nguyên ngày giờ có trong chuỗi, không đổi sang giờ trình duyệt; mock trả dạng `YYYY-MM-DDTHH:mm:ss+07:00`. Đánh `TODO(be-contract)`.

### 8. Dùng lại component của `@ops/ui`

Danh mục: `ops-fe:.claude/inventory/01-ui.md`, `docs/codekb/ops-fe/areas/dashboard.md` mục 6.

| Nhu cầu | Dùng lại |
|---|---|
| Khung trang, breadcrumb | `PageLayouts` (`ops-fe:libs/ui/src/layout/page-layout/PageLayouts.tsx:11-24`) |
| Drawer đi sâu | `BaseDrawer` với `width='50%'` theo prototype và `showFooter={false}` (`libs/ui/src/base/BaseDrawer.tsx:8-60`) |
| Bảng | `Table` (`libs/ui/src/common/table/Table.tsx`) |
| Badge trạng thái | `StatusBadge` với lớp có sẵn: `pending` cho Not started, `active` cho In progress, `approved` cho Completed, `reject` cho Overdue (`libs/ui/src/base/statusBadge/StatusBadge.scss:1-17`) |
| Tooltip định nghĩa | `InfoTooltip` (`libs/ui/src/common/InfoTooltip.tsx:6-19`) |
| Thanh tiến độ trong ô | antd `Progress`, không bị ESLint chặn |
| Khoảng ngày | `RangeDateTimePicker` với `disabledDate` (`libs/ui/src/base/rangeDateTime/RangeDateTimePicker.tsx:10-30`) |
| Chọn nhiều | `BaseSelectLoadMore` hoặc `HookFormSelectMultiple` (`libs/ui/src/base/select/`) |
| Nút lọc, khung lọc | `BaseFilterButton`, `ListFilterLayout` |
| Trạng thái rỗng | antd `Empty` kèm câu tuỳ biến, như Group; `NotData` cố định một câu tiếng Anh nên không dùng |
| Đang tải | antd `Skeleton` |

**Component mới,** đặt trong `features/dashboard/src/report/`, không đưa vào `libs/ui` (theo `01-code-placement.md:35`):
- `MetricTile`: kit chưa có ô chỉ số, `Card` là thẻ hồ sơ. Đây là GAP của prototype, nên bố cục và kích thước chờ Design PIC.
- `StatusStackBar`: thanh xếp chồng bốn trạng thái, kit chưa có.
- `ReportBlock`: khung khối có loading, lỗi và rỗng.
- `ReportShell`, `ReportFilterBar`, `DrillDrawer`.

Chọn nhóm trên bộ lọc Group dùng select nhiều giá trị, hiện đường dẫn đầy đủ như `useGroupPathSelect` (`ops-fe:features/group/src/hooks/useGroups.ts:111-194`). Repo chưa có TreeSelect wrapper.

Màu chỉ lấy từ token (`ops-fe:libs/styles/src/abstract/_tokens.scss:16-49`) và lớp của `StatusBadge`. Không viết hex: hook `scripts/design-system-hook.mjs` chặn hex.

### 9. Nhãn

Mọi chữ trên màn để ở `features/dashboard/src/report/constants/labels.ts`, theo bảng nhãn tiếng Anh của PRD mục "Nhãn giao diện tiếng Anh". Tooltip cách tính chưa có chuỗi chính thức thì viết tạm tiếng Anh cùng nghĩa, đánh `TODO(copy)`. Số định dạng `en-US` (`1,250`, `33.3%`); ngày `dd/MM/yyyy`, giờ `HH:mm`.

## Risks / Trade-offs

- [Tên trường response Organization Report chưa có từ Backend] → Mọi kiểu tạm có `TODO(be-contract)`. Change nối API sẽ đối chiếu lại; nhờ DI, sửa chỉ nằm ở kiểu và mock.
- [Prototype chưa được duyệt; ô chỉ số và thanh trạng thái là GAP] → Dựng thành component riêng, nhỏ, để đổi bố cục không chạm logic. Ghi lại các GAP trong báo cáo verify.
- [Bỏ cảnh báo stale lệch AC1.5 của PRD đã duyệt] → Ghi rõ trong proposal. PO cần biết, và PRD có thể cần một CR.
- [Hồ sơ học tập LMS-F004 chưa có route] → Bấm họ tên thì hiện thông báo chưa có hồ sơ; một hằng `PageLink` để nối sau (D10 của bản 0.4).
- [Thêm mã vào `toastExceptions` sửa lib dùng chung] → Chỉ thêm mã của dashboard, không đổi logic interceptor.
- [Lỗi do mock ném ra không đi qua interceptor axios, nên kiểm "không bật toast" trên mock không chứng minh được gì] → Kiểm bằng đọc code `toastExceptions` lúc verify; kiểm thật khi nối API (ghi vào Workflow follow-up).
- [`ops-fe` không chạy lint, typecheck, test trong CI] → Khi build, chạy `pnpm --dir ../ops-fe build:ops-fe` làm bằng chứng. Hook design-system chạy khi sửa file.
- [Codekb của `lms-be` STALE] → Không ảnh hưởng: hợp đồng đọc thẳng từ nhánh Backend, không qua codekb.

## Migration Plan

Không có dữ liệu hay API thay đổi. **Người dùng chốt: nhánh này chưa merge vào `staging`.** PO, Design và QA xem trên máy local hoặc bản preview với `VITE_REPORT_MOCK=true`. Merge khi change nối API thật xong. Vì vậy không sửa cấu hình deploy và không cần cờ để ẩn thẻ, route hay menu. Gỡ bỏ bằng cách bỏ nhánh.

## Open Questions

- Thứ tự thẻ trong lưới chọn loại: Design PIC quyết, mặc định đặt sau các thẻ SIS.
