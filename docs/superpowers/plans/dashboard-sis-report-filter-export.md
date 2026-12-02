---
change: dashboard-sis-report-filter-export
design-doc: openspec/changes/dashboard-sis-report-filter-export/design.md
base-ref: bc3a5d9a2f79ad5ba3561378ae067b6b62d274e6
archived-with: 2026-12-02-dashboard-sis-report-filter-export
---

# Bộ lọc chung, liên kết chéo, drawer và xuất Excel: kế hoạch thực hiện

> **Cho agent thực hiện:** dùng `superpowers:subagent-driven-development`. Danh sách task và trạng thái hoàn thành nằm ở `tasks.md`; file này chỉ mô tả phạm vi, thứ tự, ràng buộc và cách kiểm. Không thêm checkbox thứ hai.

<!-- comet-task-authority: openspec/changes/dashboard-sis-report-filter-export/tasks.md -->

**Mục tiêu:** dựng bộ lọc chung (có nút Search), liên kết chéo, `DrillDrawer` dùng chung và xuất Excel theo trang cho báo cáo ở `ops-fe`.

**Kiến trúc:** mọi mã ở `ops-fe/features/dashboard/src/report/` (`filters/`, `drill/`, `export/`, `utils/crossLinks.ts`), kiểu dữ liệu ở `libs/core/src/types/dashboard/`, API ở `DashboardReportAPI`. Bộ lọc là giá trị chờ rồi Search ghi URL; drawer phân trang cục bộ; xuất gọi `export-data` từng trang 1.000 dòng rồi ghép bằng `exceljs` nạp động.

**Công nghệ:** React 18, react-query v3, antd 5 qua `@ops/ui`, `exceljs ^4.4.0` (đã có), pnpm monorepo.

**Spec và design:** `openspec/changes/dashboard-sis-report-filter-export/{design.md,specs/}`. Tài liệu Tech PIC: `fe-technical-design.md` (bản 0.4) và `be-technical-design.md` ở repo PO.

## Nền tảng và nhánh làm việc

- **Nhánh làm việc chính thức: `feature/report-dashboard`** (quyết định 2026-12-01; đã gộp code của change này và của Training Report). Chỉ làm và đẩy trên nhánh này, đẩy thường, không force; `feat/report-filter-export` đã đóng băng (cùng commit `24db2fb27`), không đẩy vào đó. Các đoạn dưới nói tách nhánh từ `origin/feat/ui-report-dashboard` là bối cảnh lúc mở change.
- Repo làm việc: `E:\Upbase-comet\ops-fe`. **Tham chiếu UI đã làm:** nhánh `origin/feat/ui-report-dashboard` (commit `5163b8148`, dữ liệu giả) và prototype `docs/prototype/report-dashboard/index-color.html` của repo spec. Task bám các tệp tương ứng của nhánh đó (`filters/ReportFilterBar.tsx`, `filters/OptionFilter.tsx`, `filters/usePendingFilters.ts`, `drill/DrillDrawer.tsx`, `export/*`, `utils/crossLinks.ts`, `constants/routes.ts`).
- Trước task 1.1 người thực hiện phải chốt với người giao việc nền tảng: tạo nhánh làm việc từ `origin/feat/ui-report-dashboard` (đã có sẵn khung `ReportShell`, `useReportFilters`, `DashboardReportAPI` mà change #1 phải cung cấp), hay chờ change #1. Mặc định trong plan: **nhánh mới tách từ `origin/feat/ui-report-dashboard`**, và mọi tệp đã có thì sửa cho khớp design, không viết song song.
- Mọi agent vào `ops-fe` đọc trước, theo thứ tự: `.claude/CLAUDE.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`, rồi `docs/codekb/ops-fe/architecture.md`, `code-structure.md` ở repo spec (codekb `STALE`, chỉ là gợi ý). Tìm component có sẵn trước khi viết UI (`grep` hoặc `codegraph_search -p E:\Upbase-comet\ops-fe`), dùng wrapper `@ops/ui` trước `antd` thô, không màu cứng, chỉ tạo component mới khi không có cái nào hợp và ghi lý do vào ghi chú task.

## Ràng buộc chung

- Chữ trên màn bằng tiếng Anh, lấy từ `report/constants/labels.ts` (PRD BR0.28); tên cột và giá trị trong file Excel giữ nguyên tiếng Việt Backend trả, không làm tròn lại.
- Mỗi tệp dưới 300 dòng. URL là nguồn thật của số liệu; bộ lọc chỉ ghi URL khi bấm Search.
- Kiểm theo từng thư mục đã sửa: `pnpm --dir E:\Upbase-comet\ops-fe lint:changed`, typecheck giới hạn, hook design-system sạch. `typecheck:ops-fe` đầy đủ, `lint:design-system`, `build:ops-fe` chỉ chạy ở mốc 4.4 và 6.3. `ops-fe` không chạy test trong CI nên kiểm bằng trình duyệt theo từng task.

## Trọng tâm review

- Chọn một nhóm khi ô Group đã có nhiều nhóm rồi bỏ bớt về một: ở lại tổng quan, không nhảy trang.
- Giá trị bộ lọc đến từ URL ngoài trang đầu của `filter-options`: chip hiện id thô, không lỗi.
- Giá trị ngoài phạm vi từ URL: Backend trả 403 và màn hiện câu ngoài phạm vi, không toast trùng.

---

## Thứ tự và phụ thuộc

1. **Nhóm 1 (1.1 đến 1.3):** kiểu dữ liệu và API. Làm trước, các nhóm sau dùng.
2. **Nhóm 2 (2.1 đến 2.6):** thanh bộ lọc. Phụ thuộc nhóm 1.
3. **Nhóm 3 (3.1, 3.2):** liên kết chéo. Phụ thuộc 2.1 (`useReportFilters`).
4. **Nhóm 4 (4.1 đến 4.4):** `DrillDrawer`. Phụ thuộc nhóm 1; 4.2 dùng `OptionFilter` của 2.2. 4.4 là mốc typecheck và build.
5. **Nhóm 5 (5.1):** kiểm cuối. Xuất Excel đã tách sang change `dashboard-sis-report-export` (chờ Backend WP8).

## Task 1: Kiểu dữ liệu và API (nhóm 1)

<!-- comet-task-ref:57a8dc74-6d66-4fa1-88a4-9286b3d22f11 --> 1.1 kiểu `filter-options`.
<!-- comet-task-ref:a5652de6-6226-445a-a415-d223abd4ec14 --> 1.2 `filterOptions` trong `DashboardReportAPI`, cờ tắt toast.
<!-- comet-task-ref:674e8f64-1bf8-49e8-85e0-d06eee4ba593 --> 1.3 kiểu `export.ts` và `exportData(params, {signal})` có `page_index`, `page_size`.

**Files:** `libs/core/src/types/dashboard/{report,api,export}.ts`, `apps/ops-fe/src/apis/dashboard-report/*`.
**Produces:** `IFilterOption {id, name, path?}`, `filterOptions(query)`, `exportData(params, {signal})` mà nhóm 2, 4, 5 dùng. Đối chiếu tên trường với `lms-be:libs/interface/src/lib/dto/dashboard/access/dashboard-filter-option.dto.ts` và (khi có) DTO `export`.
**Kiểm:** `GET /reports/filter-options?dashboard_type=ORGANIZATION&field=group` trả đúng trên staging; typecheck trong `libs/core` và thư mục API không lỗi mới.

## Task 2: Thanh bộ lọc chung (nhóm 2)

<!-- comet-task-ref:9c862316-7b6e-43e1-b992-51db23ff4ff9 --> 2.1 `useReportFilters` thêm năm mảng id.
<!-- comet-task-ref:9d3ed9d0-1017-4e8f-901f-fb15975da79e --> 2.2 `OptionFilter` (`BaseSelect`, tìm ở server, tải thêm khi cuộn, chip id thô).
<!-- comet-task-ref:655a5cd1-ac7d-4786-84ea-da6c2109d10f --> 2.3 `ReportFilterBar`, `usePendingFilters`, Search, Clear filters, Filter dưới 768px.
<!-- comet-task-ref:34638666-7ab6-4fe2-bffa-dbc7e40fa1dc --> 2.4 BR8.7: chọn đúng một nhóm thì sang chi tiết nhóm.
<!-- comet-task-ref:04ea40bb-93f8-4ee3-aedb-c208748c74ed --> 2.5 ghi chú BR8.4 khi lọc Course hoặc Class.
<!-- comet-task-ref:73782c54-fe57-4912-9614-c90a191ef869 --> 2.6 kiểm phạm vi và rỗng.

**Files:** `report/filters/*`, `report/hooks/useReportFilters.ts`, `report/shell/ReportShell.tsx`, `report/constants/labels.ts`.
**Interfaces:** consumes `filterOptions` của Task 1; produces `ReportFilterBar` (props `dashboardType`, `parentGroupId?`, `onSingleGroupSelected?`, `fields?`, `courseId?`, `searching?`, `allowed?`) và `OptionFilter` (props `field`, `dashboardType`, `label`, `value`, `onChange(ids)`, `parentGroupId?`, `courseId?`) mà Task 4.2 dùng lại.
**Kiểm trên trình duyệt (bám prototype):** Date range đứng đầu; chọn ô chưa gọi API, bấm Search mới tải lại và ghi URL; F5 và Back giữ đúng; Clear filters xoá cả Date range và giữ `:groupId`; nút Search quay khi đang tải.

## Task 3: Liên kết chéo (nhóm 3)

<!-- comet-task-ref:09a6f9fe-6ea9-4d06-a5c8-2d4423d8eec7 --> 3.1 hằng route, `crossLinks.ts`, `carrySearch`, kiểm quyền loại đích.
<!-- comet-task-ref:f9fb24b0-d9ec-4244-949d-ba2888db1a79 --> 3.2 liên kết "View courses and classes in Training Report" ở chi tiết nhóm, kèm ghi chú "Links keep your filters, including the date range (BR8.2)".

**Files:** `report/constants/routes.ts`, `report/utils/{crossLinks,carrySearch}.ts`, màn chi tiết nhóm.
**Kiểm:** tài khoản chỉ có quyền Organization không thấy liên kết; có cả hai quyền thì liên kết mang đúng `group_ids` và bộ lọc, Back về đúng màn nguồn. AC8.3 nghiệm thu ở change #3 khi màn đích có.

## Task 4: `DrillDrawer` dùng chung (nhóm 4)

<!-- comet-task-ref:324f7721-e57e-44b5-9ce8-3a82cfd3f70f --> 4.1 `DrillDrawer` theo cấu hình.
<!-- comet-task-ref:e08b8cfb-e44c-47e9-9e45-f803d06df31d --> 4.2 bộ lọc chọn một có All.
<!-- comet-task-ref:d7606f40-c88c-4523-b561-79c30258acf3 --> 4.3 chuyển drawer Organization sang `DrillDrawer`, xoá `OrgDrillDrawer` cũ.
<!-- comet-task-ref:69f23718-4000-49ec-b1f6-070f6811309c --> 4.4 mốc typecheck và build.

**Files:** `report/drill/DrillDrawer.tsx`, `report/organization/OrgDrillDrawer.tsx` (xoá hoặc thu thành lớp mỏng), `report/export/ExportButton.tsx` (dùng ở chân drawer).
**Interfaces:** `DrillDrawer<T>` nhận `open`, `title`, `value`, `columns`, `fetchPage(paging)`, `queryKey` (chứa bộ lọc hiện hành), `onClose`, `rowKey`, `filter?: {options, value, onChange}`, `context?`, `exportRequest?`. Phân trang cục bộ, 20 dòng mỗi trang, về trang 1 khi `queryKey` đổi. Drawer rộng 50% (100% dưới 992px), chân có Close và Export Excel.
**Kiểm:** đổi lựa chọn bộ lọc gọi lại API và về trang 1; không còn import tới `OrgDrillDrawer` cũ; mốc 4.4 không có lỗi mới so với baseline.

## Task 5: Kiểm tra cuối (nhóm 5)

<!-- comet-task-ref:173392df-a9bc-4d0d-87c0-612b5dae2f22 --> 5.1 `typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; ghi vào báo cáo verify các AC chờ change khác và AC8.1, AC8.9 kiểm ở Verify trên môi trường có WP4.

Xuất Excel (US9) đã tách sang change `dashboard-sis-report-export`; không làm ở plan này.

## Phản hồi đã tự rà

- **Phủ spec:** `report-filters` (Task 2), `report-cross-link` (Task 3), `report-drill-drawer` (Task 4).
- **Điểm mở:** nền tảng nhánh làm việc (xem đầu file), `filter-options` nhận `ids[]`, dạng bộ lọc chọn một trong drawer (Design PIC).
