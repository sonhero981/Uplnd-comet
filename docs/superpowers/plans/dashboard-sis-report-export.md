---
change: dashboard-sis-report-export
design-doc: openspec/changes/dashboard-sis-report-export/design.md
base-ref: 65561477ed6764e4860f45214ac68d2bcef7506d
archived-with: 2026-12-04-dashboard-sis-report-export
---

# Xuất Excel theo trang: kế hoạch thực hiện

> **Cho agent thực hiện:** dùng `superpowers:subagent-driven-development`. Danh sách task và trạng thái nằm ở `tasks.md`; file này chỉ mô tả phạm vi, thứ tự, ràng buộc và cách kiểm. Không thêm checkbox thứ hai.

<!-- comet-task-authority: openspec/changes/dashboard-sis-report-export/tasks.md -->

**Mục tiêu:** đưa giao diện xuất Excel đã có sẵn ở `ops-fe` (`features/dashboard/src/report/export/*`, dữ liệu giả) khớp design D1 đến D4 và hợp đồng Backend WP8 như tài liệu mô tả. Không dựng mới. Backend WP8 chưa có code nên mọi kiểm với dữ liệu thật ghi `not-run`.

**Spec và design:** `openspec/changes/dashboard-sis-report-export/{design.md,specs/}`; bảng lệch hiện trạng ở phần Context của `design.md`. Hợp đồng Backend theo tài liệu: `lms-be` `origin/feature/report-dashboard`, `openspec/changes/upbase-221101-report-dashboard/{design.md,tasks.md (WP8),specs/report/export/spec.md}` (đọc bằng `git show`, không đổi nhánh của `lms-be`).

## Nhánh và nguồn UI

- **Chỉ làm và đẩy trên `feature/report-dashboard` của `ops-fe`** (`E:\Upbase-comet\ops-fe`): kéo `origin/feature/report-dashboard` về trước khi bắt đầu, push thường, không force.
- **UI tham chiếu:** `origin/feat/ui-report-dashboard` và prototype `E:\Upbase-comet\Uplnd-comet\docs\prototype\report-dashboard\index-color.html`. Trước mỗi task so tệp hiện có với tệp cùng đường dẫn trên nhánh UI (`git show origin/feat/ui-report-dashboard:<đường dẫn>`); chỉ lệch khi spec hoặc hợp đồng Backend đòi, ghi lý do vào thông điệp commit. Prototype thắng nhánh UI, PRD thắng prototype.
- Mọi agent vào `ops-fe` đọc trước: `.claude/CLAUDE.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`, rồi `E:\Upbase-comet\Uplnd-comet\docs\codekb\ops-fe\architecture.md` và `code-structure.md` (codekb STALE). Tìm bằng CodeGraph (`-p E:\Upbase-comet\ops-fe`), dùng wrapper `@ops/ui` trước `antd` thô, không màu cứng, không inline style (hook design-system chặn), mỗi tệp dưới 300 dòng.

## Quyết định của người giao việc (đã chốt)

- FE lấy từng trang `page_size = 1000`, ghép thành một file; Backend sẽ sửa theo (xung đột "không phân trang" ở spec Backend ghi ở Open Questions của design).
- Dừng và báo lỗi xuất nếu `as_of` đổi giữa các trang; không đặt trần tổng số dòng.
- Bỏ `EXPORT_ROW_LIMIT = 50_000`, mã giả `422|650099` và toast `tooLarge`.
- Màn chờ có tiến độ theo số trang; Cancel và rời trang huỷ request, không có file.

## Ràng buộc chung

- Chữ trên màn tiếng Anh từ `report/constants/labels.ts`; nội dung file giữ tiếng Việt Backend trả, không làm tròn lại.
- Sắp xếp: theo spec Backend nếu tên cặp tham số rõ, còn lại giữ `sort_by`, `sort_order` kèm `TODO(be-contract)`.
- **Không chạy lệnh có chữ `tsc` hay `typecheck`** (hook máy kill). Kiểm kiểu ghi `not-run`. Kiểm bằng `node scripts/lint-changed.mjs <ref>` trong `ops-fe`, `node scripts/design-system-hook.mjs` chỉ khi có đối số hoặc stdin hợp lệ (không chạy trần), `build:ops-fe` ở mốc cuối, và trình duyệt với `VITE_REPORT_MOCK=true` ở cổng 3000 (đường dẫn bắt đầu `/operation-dashboard`).

## Thứ tự

1. **1.1** kiểu `export.ts` và `getExportData` (có `page_index`, `page_size`, `as_of`, `{header, sections[]}`), bỏ mã giả và hằng trần.
2. **1.2** `workbook.ts` nhận các trang đã ghép.
3. **1.3** `useExport` vòng từng trang, kiểm `as_of`, tiến độ, huỷ; `ExportWaitModal` có tiến độ; `ExportButton`.
4. **1.4** gắn nút ở tổng quan, chi tiết nhóm, `DrillDrawer` qua `exportRequests.ts`.
5. **1.5, 1.6, 1.7** nhật ký (chờ Backend), nút ở danh sách người của khối Activity (`ORG_ACTIVITY_MEMBERS` kèm `only_active`), kiểm file có phần Points và Activity.
6. **2.1, 2.2** kiểm tích hợp: phần cần dữ liệu thật ghi `not-run`; lint, design-system, build chạy được.
7. **3.1 đến 3.5** khớp hợp đồng `export-data` thật của Backend (2026-12-03), nhánh `feat/report-export-be-contract` của `ops-fe`; **3.6** kiểm với dữ liệu thật (`not-run` nếu chưa có môi trường).

## Task 1: Kiểu, API, dựng file, vòng xuất (nhóm 1)

<!-- comet-task-ref:5650bc55-a95e-48e2-a437-20659ec48525 --> 1.1 kiểu `export.ts` và `exportData(params, {signal})`.
<!-- comet-task-ref:db367d22-b3ac-4f40-8dc4-08134d7e917a --> 1.2 `workbook.ts` dựng file từ các trang đã ghép.
<!-- comet-task-ref:95c541b6-bd99-4a52-9171-502d85fa1416 --> 1.3 `ExportWaitModal`, `useExport`, `ExportButton`.
<!-- comet-task-ref:326c845f-f223-4c3b-8ccb-0e42cb101d64 --> 1.4 gắn nút vào tổng quan, chi tiết nhóm, `DrillDrawer`.
<!-- comet-task-ref:0f2fc76e-a44b-498f-b677-8b59e690e388 --> 1.5 kiểm nhật ký xuất (chờ Backend).
<!-- comet-task-ref:5a5e4f6e-4258-4a83-b295-e9fd4d46df9e --> 1.6 `ExportButton` ở danh sách người của khối Points và Activity.
<!-- comet-task-ref:04a0fcf1-05ec-45da-8bce-eafdf9d16229 --> 1.7 kiểm file xuất có phần Points và Activity.

**Files:** `features/dashboard/src/report/export/*`, `libs/core/src/types/dashboard/export.ts`, `apps/ops-fe/src/apis/dashboard-report/{DashboardReportAPI,DashboardReportBeAPI,DashboardReportExportMock}.ts`, `report/activity/ActivityPeopleTable.tsx`, `report/mock/export/*`, `report/constants/labels.ts`.
**Kiểm:** dữ liệu giả trả nhiều trang (cần mock có `page_index`, `page_size`, `as_of`) để thấy vòng trang, tiến độ, huỷ giữa chừng, `as_of` đổi thì báo lỗi; không còn tham chiếu `EXPORT_ROW_LIMIT`, `EXPORT_TOO_LARGE_CODE`, `tooLarge`.

## Task 2: Kiểm tích hợp (nhóm 2)

<!-- comet-task-ref:2b4a357e-6222-4e02-a71b-1d91fa16eb6e --> 2.1 tài khoản My branches, file không có người ngoài nhánh (cần dữ liệu thật).
<!-- comet-task-ref:4ea1d8ca-5dcc-4ef2-b451-98b8195d9ab8 --> 2.2 lint, design-system, build; kiểm kiểu và các AC thật ghi `not-run` trong báo cáo verify.

## Task 3: Khớp hợp đồng export-data thật của Backend (nhóm 3)

<!-- comet-task-ref:e31e36f4-8d4e-4f48-8b21-202fad93560f --> 3.1 kiểu `export.ts` theo hợp đồng và vòng lấy trang theo `meta.total_pages`.
<!-- comet-task-ref:5140cb23-a20b-4061-8b13-0cac32c32299 --> 3.2 chuẩn hoá `data` từng section ở lớp API và đổi cột sắp xếp sang tên lms-be.
<!-- comet-task-ref:3fae81a9-6f0d-4d4f-8138-583561fd6007 --> 3.3 `workbook.ts`: sheet Summary và mỗi bảng một sheet.
<!-- comet-task-ref:9286e144-a457-4690-9b0f-e250c90d720b --> 3.4 cột và khối số các màn Organization.
<!-- comet-task-ref:a4718344-8c7d-4229-aee9-4e809e3506a7 --> 3.5 cột và khối số các màn Training.
<!-- comet-task-ref:bd7f8fc9-6d69-4252-b5b7-81d28ae7ddb5 --> 3.6 kiểm file với dữ liệu thật của Backend (`not-run` nếu chưa có môi trường).

**Files (ops-fe):** `features/dashboard/src/report/export/{exportPages,exportCommon,exportColumns,exportOrgColumns,exportTrainingColumns,workbook,useExport}.ts`, `apps/ops-fe/src/apis/dashboard-report/{dashboardReportExportNormalize,dashboardReportExportSort,DashboardReportAPI}.ts`, `libs/core/src/types/dashboard/export.ts`.
**Kiểm:** lint sạch; mỗi cặp `screen:key` của hợp đồng mục 4 có chuẩn hoá và cột; chạy lại kiểm kiểu ở terminal của người dùng; reviewer độc lập đọc 3.1 đến 3.5 trước khi tick; 3.6 và các AC9.x với dữ liệu thật ghi `not-run`.
