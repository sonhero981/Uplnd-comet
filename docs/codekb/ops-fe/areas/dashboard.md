# Area: Dashboard, role form và bộ UI cho báo cáo (chuẩn bị LMS-F003)

> `origin/staging` @ `7874dd341`, đọc qua git (`git show origin/staging:<path>`), không đọc working tree. Quy ước repo (đọc trước khi code, không chép lại): `ops-fe:.claude/CLAUDE.md`, `.claude/rules/01-code-placement.md` (đặt file, file < 300 dòng), `.claude/rules/05-ui-and-styling.md` (reuse-first, wrapper trước antd, không hardcode màu), `.claude/inventory/01-ui.md` (danh mục `@ops/ui`), `.claude/inventory/02-hooks-utils.md`.
> Mục đích: LMS-F003 (Report & Dashboard) sẽ thêm Organization Report và Training Report **bên trong** Dashboard hiện có. Tệp này ghi những gì đang có để dùng lại, và chỗ còn thiếu.
> Viết tắt: `D/` = `ops-fe:features/dashboard/src/`, `R/` = `ops-fe:features/role/src/`, `UI/` = `ops-fe:libs/ui/src/`.

## 1. Module Dashboard hiện có

**Đăng ký.** `dashboardModule: AppModule { name:'dashboard', routes, pageLink: DASHBOARD_ROUTES, sidebarIds:[ID_SIDE_BAR.DASHBOARD] }` (`D/index.ts:5-10`); có trong `apps/ops-fe/src/module-registry.ts:5,24` và map white-label `scripts/generate-customer.js:24`. Một route duy nhất `DASHBOARD_ROUTES.DASHBOARD = '/operation-dashboard'` (`D/constants/routes.ts:1-3`, `D/routes.tsx:4-9`), `PageLink.DASHBOARD` có từ `pageLink` của module (bản cứng trong `apps/ops-fe/src/constants/pageLink.ts:17` đã comment).

**Guard.** Route chỉ bọc `withAuthComponents` ở chính trang (`D/pages/index.tsx:288`), **không** có `PermissionRoute`. Trang tự lọc loại biểu đồ theo quyền: `useHasPermission([5 khoá TITLE_SIS_GR])` (`:47-53`) rồi `filteredOptionChart` (`:167`); không còn loại nào thì `ChartTypePicker` hiện "Bạn chưa được cấp quyền xem loại biểu đồ nào." (`D/components/chart-type-picker/index.tsx:25-31`).

**Trang SIS (`D/pages/index.tsx`, 288 dòng).**
- Loại biểu đồ giữ trên URL: `?chart=<ChartType>` (`CHART_TYPE_PARAM`, `:23`), kiểm hợp lệ bằng `isChartType` (`:25-26`), đổi bằng `setSearchParams(next, { replace: true })` (`:169-173`). Chưa có `chart` → màn chọn `ChartTypePicker` (`:274-282`, skeleton khi `profileMe` chưa có: `loading={!profileMe}`); có rồi → `BaseSelect` ở góc phải để đổi loại (`:219-232`) + `ChartFilter` + `ChartGrid`.
- Bộ lọc **không** nằm trên URL: `queryParams` là `useState<IChartFilter>` (`:34-44`), reset mỗi lần đổi loại (`:174-183`). Chỉ `chart` sống qua reload.
- `optionChart` có 5 mục, 2 mục đầu (BAR, PIE) đang comment "tạm ẩn" (`:138-165`).
- `ChartType` = `bar | pie | vertical-bar-threshold | combo | grouped-bar`, `IChartFilter` (`ops-fe:libs/core/src/types/dashboard/index.ts:4-24`).
- Tiêu đề và breadcrumb: `PageLayouts pageTitle={LANG_SIDEBAR.SISdashboard}` (`:218`; chuỗi `'SIS Operational Dashboard'` ở `libs/core/src/constants/lang.ts:16`).

**Lấy dữ liệu.**
- API qua DI: `const { DashboardAPI } = useFeature()` (`D/pages/index.tsx:29`). Class `DashboardAPI` (static, `fetcher`) ở `ops-fe:apps/ops-fe/src/apis/dashboard/index.ts:17-97`, 12 method, tất cả `GET sis-dashboard/*`; interface `IDashboardAPI` ở `libs/core/src/types/api-service.interface.ts:1505`; wire ở `apps/ops-fe/src/index.tsx:49,144`.
- react-query v3, **không có key factory**: `useQueries` một query mỗi `class_code`, key `['operation-dashboard','combo-class',chartType,code,JSON.stringify(queryParams)]` (`:65-117`); đường trung bình của COMBO là `useQuery(['operation-dashboard','combo-line',…], { enabled, staleTime: 5 phút, retry:false })` (`:120-131`). Modal chi tiết dùng key chuỗi tự đặt: `['list-student-attendent', queryParams, …]` ở `ModalBarChartDetail.tsx:67-76` và cùng tiền tố `'list-student-attendent'` ở `grouped-bar-chart/ModalGroupedBarDetail/index.tsx:65-66`.
- Không dùng `useAppMutation`, không có mutation.

**Thành phần (`D/components/`).** `chart-type-picker/` (lưới chọn, `ChartTypeIcons.tsx` 210 dòng SVG), `chart-filter/index.tsx` (RHF + zod, schema theo loại biểu đồ `:67-97`, dùng `ClassMultiSelect`, `CoursesSelect`, `QuizSelect`, `RangeDateTimePicker`, `BaseFilterButton`… từ `@ops/ui`, `:5-18`), `charts/chart-grid` (switch theo `ChartType`, `Row/Col` của antd, `:30-60`), 5 biểu đồ `recharts` (`bar-chart`, `pie-chart`, `vertical-bar-chart-threshold`, `combo-chart`, `grouped-bar-chart`), mỗi cái có **modal** chi tiết (`BaseModal` + `Table` phân trang server, ví dụ `ModalBarChartDetail.tsx:245-254`), thẻ tóm tắt `PerformanceSummaryCard`, `AverageScoreCard`, trạng thái rỗng `no-chart-content` (`NoChartDataIcon` + chữ, `:10-20`).

**Phụ thuộc (`features/dashboard/package.json`).** `recharts ^3.1.0` (dependency, `:30`); `exceljs ^4.4.0` chỉ là peerDependency (`:15`) và **không có import nào** trong `D/` (grep `exceljs|ExcelJS` chỉ khớp `package.json`). `@upbase-tech/test-result-package ^1.0.4` (`:31`).

**Kích thước tệp** (rule < 300 dòng): đã vượt `chart-filter/index.tsx` 384, `grouped-bar-chart/index.tsx` 437, `pie-chart/index.tsx` 306, `pages/OperationDashboard.scss` 577. Trang `pages/index.tsx` 288 (sát ngưỡng): thêm loại báo cáo vào đây sẽ vượt.

## 2. Role form (`R/components/roles/add-role/AddRole.tsx`, 317 dòng, đã vượt 300)

- Mở trong `BaseModal` fullscreen + `CreateEditLayout` (`:263-280`), RHF + zod (`name`, `code` ≤ 1000, `groups: z.array(z.any())`, `:128-140`). `code` khoá khi sửa (`:287-293`).
- Danh mục quyền lấy **từ BE**: `RolesAPI.permissionsDetail()` → `GET /permissions` (`apps/ops-fe/src/apis/roles/index.ts:35-37`) trả `Record<group, Permission[]>`, `Permission { key, display_name, group, description }` (`ops-fe:libs/core/src/types/roles.ts:4-18`). FE không có danh sách quyền cứng cho form: quyền mới chỉ cần BE trả trong `/permissions` là hiện.
- Render: `Object.entries(res.data)` (`:56`), chia hai cột (`half_length`, `:196,296-309`), mỗi nhóm một `Collapse` antd có checkbox "chọn cả nhóm" là `<input type='checkbox'>` thô (`:219-236`) và `HookFormCheckBoxGroup options={group[1]} showToolTip` (`:245-252`). Nhãn nhóm = khoá nhóm bỏ `_management`/`_`, riêng `groups` đổi thành "Nhóm gửi thông báo" (`:238-240`).
- Giá trị form theo **chỉ số** nhóm: `groups.${index}` = mảng key (`:68-75,222-227`); submit làm phẳng thành `permissions: string[]` (`:178-188`). Không có trường nào khác ngoài `name`, `code`, `description` (giữ nguyên khi sửa, `:185-186`) và `permissions`: **chưa có khái niệm data scope** trong form hay type `Role` (`roles.ts:30-41`).
- `HookFormCheckBoxGroup` (`UI/base/checkbox/HookFormCheckBoxGroup.tsx:8-34`): props `options[{key, display_name?, description?, group?}]`, `onChange`, `classItem`, `showToolTip`, `disabled`; giá trị là mảng chuỗi.
- Lỗi: `notifySaveError` (`:33-45`) tự toast 422/413 vì interceptor bỏ qua hai mã này (mục 5). Lưu thành công toast `Saved successfully!` / `Update Successfully!` (`:91,116`). Lỗi giữ modal mở (`:194`).
- Ai được tạo role: `pages/roles/index.tsx:41` kiểm `TITLE_ROLE_GR.CREATE_ROLES` hoặc `SUPER_ADMIN` trực tiếp trên `role.permissions` (khoá ở `libs/core/src/constants/permission.ts:25-30`).
- Xuất báo cáo quyền ra Excel đã có: `UserExportHelper.exportDataPermission` (`ops-fe:libs/utils/src/helpers/export.ts:318-399`, 3 sheet).

## 3. Menu và quyền

- Khoá quyền là chuỗi `gr_*` trong `libs/core/src/constants/permission.ts` (406 dòng). Dashboard dùng `TITLE_SIS_GR` (5 khoá, `:397-406`). `CODE_ADMIN.SUPER_ADMIN = 'superadmin'` (`:158-160`). `ID_SIDE_BAR.DASHBOARD = 'dashboard'` (`:176`); `SIS_OPERATIONAL_DASHBOARD` khai ở `:177` nhưng **không nơi nào dùng** (grep).
- `useHasPermission` (`libs/hooks/src/permission/useHasPermission.tsx:13-43`): nhận một khoá (trả boolean) hoặc mảng (trả map); role `superadmin` qua mọi khoá.
- Menu `Dashboard` ở `useMenuData` (`libs/hooks/src/permission/useMenuData.tsx`, 1869 dòng): mục cha `id: DASHBOARD` (`:149-197`) có **một** mục con `SIS Operational` cũng `id: DASHBOARD`, `link: PageLink.DASHBOARD`, `active: location.pathname === PageLink.DASHBOARD` (so bằng tuyệt đối, `:189-195`). Lọc cho người không phải admin: `case ID_SIDE_BAR.DASHBOARD` hiện cả mục khi có một trong 5 `allowRender…Dashboard` (`:201-221`); **con không được lọc riêng**, id không có `case` thì bị bỏ (`default: return null`, `:214-215`).
- `allowRender*` đến từ `permissionsToCheck` (`apps/ops-fe/src/constants/sidebar.ts:25-187`, nhóm SIS ở `:178-186`), inject qua `FeatureProvider` (`apps/ops-fe/src/index.tsx:134`) và tính trong `usePermissions` (`libs/hooks/src/permission/usePermissions.ts:6-37`). Lưu ý `usePermissions` **không** coi superadmin là có từng khoá; nhánh admin đi qua `allowRenderOptimized.adminPermission` (`useMenuData.tsx:203,217-219`).
- Guard route theo quyền: `PermissionRoute permissions=[…]` (đủ một khoá; `null` khi chưa có profile; `PageAccessDenied` khi thiếu) (`UI/common/permission-route/PermissionRoute.tsx:13-24`). Mẫu dùng: `withAuthComponents(() => <PermissionRoute …><Page/></PermissionRoute>)` (`ops-fe:features/group/src/routes.tsx:22-36`).
- Mẫu gom quyền thành cờ: `useGroupPermissions` (`features/group/src/hooks/useGroupPermissions.ts:13-22`) trả `canView/canManage/…`, ghi rõ FE chỉ ẩn lối vào, BE chặn thật (`:8-9`).
- `HomeRedirect`: tài khoản chỉ có vai quản lý vào `MY_GROUP`, còn lại `PROFILE_OVERVIEW` (`apps/ops-fe/src/routes/HomeRedirect.tsx:9-19`). Không đụng Dashboard.

## 4. Tầng dữ liệu

- **DI**: `FeatureContextProps` liệt kê `DashboardAPI: IDashboardAPI`, `RolesAPI: IRolesAPI`… (`ops-fe:libs/state/src/context/FeatureContext.tsx:4-67`). Thêm API báo cáo theo bốn bước ở `architecture.md` mục DI (interface ở `libs/core/src/types/`, thêm vào `FeatureContextProps`, static class ở `apps/ops-fe/src/apis/<domain>/`, truyền ở `index.tsx`).
- **Client**: `fetcher(url, cfg)` trả `res.data` (phong bì `{success,data,error}`), lỗi ném tiếp (`ops-fe:libs/service/src/request.ts:57-64`).
- **Query key**: mẫu tốt nhất là factory `groupKeys` (gốc `['groups']`, `features/group/src/hooks/groupKeys.ts:3-17`); Dashboard hiện không có.
- **Bộ lọc trên URL**: `useTableFilters(form, isGetParamsFromUrl = true, isSyncParamsToUrl = false)` (`ops-fe:libs/hooks/src/useTableQuery.tsx:39-104`): đọc `location.search` vào form, `onSubmit` gộp filter + về trang 1, `handleReset`, đẩy `queryParams` lên URL khi bật cờ thứ ba (mảng nối bằng `,`, `Date` → ISO, `:23-37,87-95`). Đọc lại từ URL thì mọi giá trị là **chuỗi** (`Object.fromEntries`, `:50-54`): mảng phải tự tách. Dùng ở ~9 trang (vd `features/gamification/src/pages/learners/LearnersPage.tsx`).
- **Bảng phân trang server**: `Table` của `@ops/ui` (mục 6) nhận `queryParams/setQueryParams/total` và tự đồng bộ `page_index/page_size`; mặc định đẩy `queryParams` lên URL (`isSetSearchParams = true`, `UI/common/table/Table.tsx:70-80`).
- **Ô chọn nhóm có đường dẫn, cuộn trang, tìm qua BE**: `useGroupPathSelect(purpose, selectedId)` (`features/group/src/hooks/useGroups.ts:111-194`): `useInfiniteQuery` 20/trang trên `GET groups/options`, debounce 300ms, nạp riêng mục đã chọn ngoài các trang đã tải; trả `options, loading, onSearch, onNextPage, onDropdownVisibleChange`.
- **Xuất Excel trong trình duyệt** đã có helper: `UserExportHelper.exportDataToExcel(fileName, sheetName, rows)` (`ops-fe:libs/utils/src/helpers/export.ts:408-440`: `ExcelJS.Workbook`, cột = khoá của dòng đầu, `writeBuffer` + `file-saver`; mảng rỗng → toast "No data to export"). Hàm gom mọi trang `fetchAllPages` (`:585-…`) là nội bộ cho user/staff. Mẫu tự dựng workbook ở `features/class-and-course/.../TableTestQuiz/TableTestQuiz.tsx:7,372-377`. `exceljs` và `file-saver` là dependency của `libs/utils` (`libs/utils/package.json:14,28`).

## 5. Xử lý lỗi

- Interceptor response (`ops-fe:libs/service/src/request.ts:202-278`): lấy `error.response.data.error.code`, tra message ở `en.exceptions.json` (594 mã; `:9,194-200`), thay `replacements`, rồi `toast.error` **trừ khi** status 422, 413, `/me` trả 403, hoặc mã nằm trong `toastExceptions` (`:172-189,220-225`). 5xx không có mã map → "Có lỗi xảy ra, vui lòng thử lại sau" (`:191-192,231-236`). Lỗi con `error.others[].errors[].message` cũng toast (`:243-274`).
- Hệ quả: **403 của API báo cáo sẽ tự toast** (message theo mã, hoặc `statusText`); muốn hiện màn "không có quyền" mà không toast thì phải thêm mã vào `toastExceptions` (sửa lib dùng chung) hoặc chặn trước bằng `PermissionRoute`. 422/413 không toast: form phải tự báo (mẫu `notifySaveError`, mục 2).
- Message lỗi mới của BE phải thêm vào `ops-fe:libs/service/src/en.exceptions.json` (commit `7874dd341` vừa thêm `404|000406`, `404|630016`).
- 401: thử làm mới token Keycloak một lần (`request.ts:116-170`).

## 6. Wrapper `@ops/ui` cho màn báo cáo

Import từ barrel `@ops/ui`. ESLint chặn import raw antd cho `Button, Input, Select, Checkbox, Radio, DatePicker, TimePicker, Modal, Drawer, Table, Tabs, Pagination, Badge, Tag, Breadcrumb, Tooltip` (`ops-fe:configs/design-system.eslint.mjs:4-21,35-44`); các phần antd khác (`Progress`, `Segmented`, `Empty`, `Skeleton`, `Flex`, `Row/Col`, `Spin`) **không** bị chặn.

| Nhu cầu | Component | path:line | Props chính | Ghi chú |
|---|---|---|---|---|
| Drawer phải (drill-down) | `BaseDrawer` | `UI/base/BaseDrawer.tsx:8-60,62-102` | `open`, `title`, `handleClose`, `placement='right'`, `width` (`'normal'` = 550px từ 1200px trở lên, 350px dưới đó; kiểu `'normal' \| string`), `showFooter`, `showSubmitBtn`, `showCancelBtn`, `footer`, `toolbar`, `confirmOnclose`/`isDirty` | có; drawer chỉ xem thì `showFooter={false}` |
| Tab | `BaseTabs` | `UI/base/tabs/BaseTabs.tsx:6-25` | `tabs[{key,label}\|ITabs{title,link}]`, `onChange`, `activeKey` | hai chế độ: theo `link` (route) hoặc theo state khi có `onChange` |
| Badge trạng thái | `BaseBadge`, `StatusBadge` | `UI/base/BaseBadge/BaseBadge.tsx:4-18`; `UI/base/statusBadge/StatusBadge.tsx:6-15` | `label`, `className` (→ `badge-<className>`), `badgeType` (class gắn thẳng) | lớp màu trong `StatusBadge.scss:1-17`: `open pending approved reject cancel denied canceled accepted active sla-*` |
| Bảng phân trang/sort server | `Table` | `UI/common/table/Table.tsx:16-32,34-163` | `queryParams`, `setQueryParams`, `total`, `isShowIndex`, `isSetSearchParams`, `hidePaginationOnSinglePage`, + mọi prop antd | sort: wrapper **không** đưa `sorter` vào `queryParams` (`:141-154`), phải tự xử lý; xem Pitfall |
| Ô hành động trong bảng | `BaseActionCellV2`, `BaseActionPopover` | `UI/base/action/BaseActionCellV2.tsx:6-11`; `UI/base/action/BaseActionPopover.tsx:7-29` | `items[{label,disable,onClick}]`; Popover: `children` menu-item, `placement`, `open` | Popover dùng khi vùng có overflow |
| Modal | `BaseModal` | `UI/base/modal/BaseModal.tsx:27-60` | `open`, `title`, `handleClose`, `handleSubmit`, `showFooter`, `customFooter`, `confirmOnclose` | Dashboard hiện dùng modal cho chi tiết |
| Tiến độ khi xuất | `ProcessingModal` | `UI/base/modal/ProcessingModal.tsx:3-28` | `isOpen`, `progress`, `title` | antd `Modal` + `Progress` |
| Rỗng | `NotData`; `EmptyStateGraphic`; `NoChartContent` (riêng Dashboard) | `UI/common/NotData.tsx:1-11`; `UI/common/graphic/EmptyStateGraphic.tsx:3-5`; `D/components/charts/no-chart-content/index.tsx:5-20` | `NotData`: chỉ `className`, chữ cứng "No matching records found"; `EmptyStateGraphic`: SVG; `NoChartContent`: `height`, `title` | Group dùng antd `Empty` thẳng (`features/group/.../shared/GroupEmptyState.tsx:8-12`, `tabs/ReportTab.tsx:65-71`) |
| Khoảng ngày | `RangePicker` (RHF, 2 field) ; `RangeDateTimePicker` | `UI/base/rangeDateTime/RangePicker.tsx:11-34`; `RangeDateTimePicker.tsx:10-30` | `control`, `names:[from,to]`, `formatFunction` (mặc định ISO); `name`, `onChange({fromDate,toDate})`, `disabledDate`, `showTime` | có |
| Chọn nhiều | `HookFormSelectMultiple`, `BaseSelect`, `BaseSelectLoadMore` | `UI/base/select/HookFormSelectMultiple.tsx:14-30`; `BaseSelect.tsx:9-30` | `options`, `handleNextPage`, `onSearch`, `maxCount`, `loading` | select theo miền có sẵn ở `UI/base/select/common/` (`ClassMultiSelect`, `CoursesSelect`, `DepartmentSelect`…) |
| Chọn cây | — | — | — | **không có** TreeSelect wrapper; không nơi nào dùng antd `TreeSelect` (grep) |
| Segmented | — (chỉ `PrimarySegmented` trong Group) | `features/group/src/components/groups/shared/PrimarySegmented.tsx:19-44` | `SegmentedProps` + `compact` | `TODO(ui)` chờ đưa vào kit (`:4`); nằm trong feature nên feature khác không import được đúng quy tắc |
| Tooltip | `Tooltip`, `BaseTooltip`, `InfoTooltip` | `UI/base/tooltip/Tooltip.tsx:8-25`; `UI/common/BaseTooltip.tsx`; `UI/common/InfoTooltip.tsx:6-19` | `title`, `placement`, `showTooltip`; `InfoTooltip` = icon "i" cạnh nhãn | có |
| Tiến độ % | `ProgressCircle` (vòng); `Progress` (thanh đơn giản) | `UI/base/progress-circle/ProgressCircle.tsx:22-26,28-52`; `UI/base/Progress.tsx:1-18` | `percent`, `size`, `precision`, `onClick`, `tooltip`; màu `getProgressColor` (0% đỏ, 100% xanh, giữa vàng) | `Processbar` (`UI/common/progress-bar/Processbar.tsx`) là **stepper nhiều bước**, không phải thanh tiến độ |
| Ô chỉ số (metric tile) | — | — | — | **không có** wrapper; antd `Statistic` không ai dùng; `Card` (`UI/base/card/Card.tsx:13-20`) là thẻ hồ sơ người dùng. Gần nhất: `PerformanceSummaryCard`, `AverageScoreCard` trong Dashboard (riêng biểu đồ) |
| Bộ lọc | `BaseFilterButton`, `ListFilterLayout`, `GridLayout`, `Search` | `UI/common/index.ts:38`; `UI/layout/listFilter/ListFilterLayout.tsx:4-30`; `UI/layout/grid/GridLayout.tsx`; `UI/base/search/Search.tsx` | `okClick`, `resetClick`, `loading`; layout lưới `xs/sm/xl` | dùng ở `chart-filter` và modal chi tiết |
| Khung trang | `PageLayouts`, `ChartHeader` | `UI/layout/page-layout/PageLayouts.tsx:11-24`; `UI/common/ChartHeader.tsx:7-25` | `pageTitle`, `breadcrumbs`, `showFooter`, `truncateTitle` (mới); `ChartHeader` gắn với `ChartType` | |
| Icon tải về | `Download`, `DownloadFileIcon` | `UI/common/icons/Download.tsx`, `DownloadFileIcon.tsx` | | |

## 7. Theme và hook design system

- Token CSS: `--up-color-primary` (+ `-active`, `-light`, `-soft`, `-rgb`), `--up-color-success|warning|danger`, `--up-radius-card`, `--up-shadow-card` (`ops-fe:libs/styles/src/abstract/_tokens.scss:16-49`); `--color-success-green` (`_colors.scss:24`). Wrapper hiện dùng `var(--bs-primary)`, `var(--bs-danger)`, `var(--bs-warning)` (`ProcessingModal.tsx:11`, `ProgressCircle.tsx:22-26`).
- `scripts/design-system-hook.mjs` (90 dòng): `PostToolUse` kiểm tệp vừa sửa, `Stop` kiểm mọi tệp đổi theo `git status` (`:23-30,71-80`); `.ts/.tsx` chạy ESLint và chỉ giữ lỗi `no-restricted-*` (`:32-55`); `.scss` báo mọi dòng có `#hex`, `rgb(a)`, `hsl(a)` trừ `libs/styles`, `libs/_metronic`, `libs/ui` (`:17-18,57-69`); có vi phạm → exit 2 (`:87-90`). ESLint còn chặn hex/rgb trong literal TSX và `style={{…}}` dạng object (`design-system.eslint.mjs:53-67`, mức `warn`, `lint-staged --max-warnings=0`).
- Hệ quả cho biểu đồ: màu series `recharts` viết hex trong `.tsx` sẽ bị chặn; Dashboard hiện có hex trong `.tsx` và `.scss` (vd `bar-chart/index.tsx`, `OperationDashboard.scss`, đếm bằng grep) là nợ cũ. Hằng màu biểu đồ dùng chung có ở `@ops/core` (`GROUPED_BAR_CHART_COLORS`, `PIE_CHART_COLORS`, import ở `chart-grid/index.tsx:18`) và `mapChartColor` ở `@ops/utils` (`:7`).

## 8. Dữ liệu giả (mock)

**Không có hạ tầng mock** trong repo: không có `msw`, `faker`, `miragejs`, `json-server`, `axios-mock-adapter` trong bất kỳ `package.json` nào; không có thư mục `mocks/`/`__mocks__`/`fixtures`; không có cờ `VITE_*` hay `import.meta.env` nào để đổi nguồn dữ liệu. Biến `VITE_*` chỉ có `API_PUBLIC`, `WEB_LMS_URL`, `PORT`, `KEYCLOAK_*`, `WEB_SHORT_COURSE_URL`, `BASE_LAYOUT_CONFIG_KEY` (`apps/ops-fe/.env.example:1-9`, `libs/service/src/request.ts:45-50`).
Mẫu duy nhất là mock viết tay trong bộ nhớ của Group: `features/group/src/services/mock-state.ts` (`delay(value, ms)` giả độ trễ `:17-18`, mảng `groups` `:26`), `mock-data.ts`, `mock-report.ts`, gọi trực tiếp từ các `*.service.ts`, không có công tắc; phần lớn đã thay bằng API thật (`areas/group.md` mục 3). Nếu LMS-F003 cần mock, phải tự dựng (ví dụ một class cùng interface `IXxxAPI` inject qua `FeatureProvider`).

## 9. Khoảng trống (báo cáo cần mà kit chưa có)

1. Ô chỉ số (metric tile/KPI card) dùng chung.
2. TreeSelect (chọn nhóm theo cây) và Segmented trong `@ops/ui` (Segmented chỉ có bản riêng của Group).
3. Sort server trong `Table`: phải tự đọc `sorter` từ `onChange` (và giữ phân trang, xem Pitfall 3).
4. Bộ lọc Dashboard không lên URL; chỉ `?chart=` có. URL-held filters phải dùng `useTableFilters(form, true, true)` hoặc tự đồng bộ `useSearchParams`.
5. Không có query-key factory cho Dashboard; không có mock.
6. Không có route con dưới `/operation-dashboard` và menu chỉ có một mục con; `active` so khớp tuyệt đối nên route con sẽ không sáng menu.
7. Role form không có data scope và không có nhóm quyền báo cáo; type `Role` chỉ có `permissions: string[]`.
8. `exceljs` chưa được dùng trong Dashboard; helper chung `exportDataToExcel` chỉ ghi cột theo khoá (không định dạng, không nhiều sheet).

## 10. Gotcha / Pitfall

1. **File < 300 dòng** (`.claude/rules/01-code-placement.md:39-43`): đã vượt `D/pages/OperationDashboard.scss` 577, `D/components/charts/grouped-bar-chart/index.tsx` 437, `D/components/chart-filter/index.tsx` 384, `pie-chart/index.tsx` 306, `R/components/roles/add-role/AddRole.tsx` 317, `R/components/roles/add-staff/tableUsers.tsx` 340, `libs/hooks/src/permission/useMenuData.tsx` 1869, `libs/utils/src/helpers/export.ts` 1078. Sửa các tệp này nên tách phần mới ra tệp riêng; `D/pages/index.tsx` 288 không còn chỗ.
2. `useMenuData`: mục mới phải có `case` cho id (mặc định bị loại) và mỗi mục con không tự lọc theo quyền; `active` của Dashboard dùng `===` (`useMenuData.tsx:193`).
3. `Table` trải `{...props}` **sau** `onChange`, `pagination`, `className`, `scroll`, `rowKey` của chính nó (`UI/common/table/Table.tsx:115-158`): truyền `onChange` riêng sẽ **thay** bộ đồng bộ `page_index/page_size` của wrapper; truyền `pagination` sẽ thay cả cấu hình phân trang; truyền `className` làm mất lớp `base-table`. Chỉ `columns` và `onRow` được wrapper ghép sau.
4. `Table` mặc định `isSetSearchParams = true`: đẩy `queryParams` lên URL bằng `navigate({search}, {replace:true})` (`:70-80`), **ghi đè cả query string**, kể cả `?chart=` của Dashboard. Bảng trong drawer/modal phải đặt `isSetSearchParams={false}` (như `ModalBarChartDetail.tsx:253`, `ReportTab.tsx:62`).
5. `useTableFilters` đọc lại URL ra chuỗi; mảng thành `"a,b"`.
6. Interceptor toast mọi 403 (trừ `/me`) và 4xx/5xx có mã; đừng toast lại trong `onError`. 422/413 thì ngược lại, phải tự báo.
7. `PerformanceSummaryCard` hiển thị phần trăm cứng `'70%'` (`D/components/charts/bar-chart/PerformanceSummaryCard/PerformanceSummaryCard.tsx:27`), không phải dữ liệu.
8. Hai modal chi tiết cùng tiền tố key `'list-student-attendent'` (`ModalBarChartDetail.tsx:68`, `ModalGroupedBarDetail/index.tsx:66`): dùng factory riêng cho báo cáo để không đụng.
9. `PrimarySegmented` ghi rằng antd của `features/group` là bản riêng với antd của `apps/ops-fe` nên `ConfigProvider` ở `App.tsx` không tới feature (`PrimarySegmented.tsx:29-33`); chưa kiểm lại, nhưng đây là lý do Group tô màu bằng `var(--bs-primary)` thay vì token antd.
10. `ID_SIDE_BAR.SIS_OPERATIONAL_DASHBOARD` tồn tại nhưng không dùng; menu cha và con Dashboard dùng chung id `DASHBOARD`.
11. Trang Dashboard không có `PermissionRoute`: ai đăng nhập cũng vào được `/operation-dashboard` (chỉ thấy picker rỗng). Route báo cáo mới nên có guard riêng.
