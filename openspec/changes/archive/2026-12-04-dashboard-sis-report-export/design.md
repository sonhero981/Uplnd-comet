---
comet_change: dashboard-sis-report-export
role: technical-design
canonical_spec: openspec
archived-with: 2026-12-04-dashboard-sis-report-export
status: final
---

Tech design: /Users/hello/Documents/upbase-sources/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem `proposal.md` và spec `report-export`. Change này tách ra từ `dashboard-sis-report-filter-export` (change #2): các quyết định về xuất Excel (D7 cũ, FE D8) chuyển sang đây. Dựng trên `ReportShell`, `DrillDrawer`, `DashboardReportAPI` của change #2, màn Organization Report và Activity log của change #1.

Hợp đồng Backend (`lms-be`, `openspec/changes/upbase-221101-report-dashboard/` trên `origin/feature/report-dashboard`): `GET /reports/export-data` (WP8). Bản mở change ghi "chưa làm, DTO còn trống"; **từ 2026-12-03 Backend đã có code và `docs/dashboard/export-contract.md`** (xem phần cập nhật 2026-12-03 và D5). Mô tả ban đầu dùng để dựng bản đầu: query `screen` (`ORG_OVERVIEW`, `ORG_GROUP_DETAIL`, `ORG_DRILLDOWN` …), `id?`, `metric?`, `group_id?`, các bộ lọc; phản hồi `{header, sections[]}`; nhật ký `EXPORT` do Backend ghi. Hiện trạng `ops-fe`: `exceljs ^4.4.0` có ở `features/dashboard/package.json`; nhánh UI `origin/feat/ui-report-dashboard` đã có bản dùng dữ liệu giả của `report/export/*` (`useExport`, `ExportButton`, `ExportWaitModal`, `exportRequests`, `workbook.ts`), nên change này nối bản đó vào API thật.

Quy tắc dùng chung: kiểm bằng `lint:changed`, typecheck giới hạn, hook design-system; không màu cứng; mỗi tệp dưới 300 dòng; chữ trên màn bằng tiếng Anh từ `constants/labels.ts`, còn nội dung file giữ tiếng Việt Backend trả.

**Hiện trạng đã đọc lại ngày 2026-12-02 (thay cho phần "chưa có" ở bản mở change):**

- **(Đã lỗi thời từ 2026-12-03, xem phần cập nhật bên dưới.) Backend WP8 vẫn chưa làm**: `libs/interface/src/lib/dto/dashboard/export/index.ts` còn `export {}`, `DashboardExportModule` còn rỗng. Spec Backend (`lms-be` `openspec/changes/upbase-221101-report-dashboard/specs/report/export/spec.md`) nói API trả "mọi dòng, **không phân trang**", ghi nhật ký `EXPORT` sau khi tính xong chỉ khi socket của request chưa đóng, và nhận sắp xếp theo từng bảng bằng cặp có tiền tố (`group`, `course`, `member`, `activity_group`, `activity_member`) thay vì một cặp `sort_by`, `sort_order`.
- **Giao diện xuất đã có sẵn ở `ops-fe`** (từ nhánh UI, dữ liệu giả, đã gắn vào `ReportShell` và `DrillDrawer`): `features/dashboard/src/report/export/{ExportButton,ExportWaitModal,useExport,exportRequests,exportScreenLabels,exportErrors,workbook}`, kiểu `libs/core/src/types/dashboard/export.ts`, `DashboardReportAPI.getExportData` (gọi `fetcher('reports/export-data')` thẳng), dữ liệu giả ở `report/mock/export/`. Vì vậy việc của change là **đưa phần có sẵn khớp spec và design (D1 đến D4)**, không dựng mới.

| Chỗ | Hiện trạng ở `ops-fe` | Cần theo design và spec |
|---|---|---|
| Lấy dữ liệu | `useExport` gọi `getExportData` đúng một lần, không có `page_index`, `page_size` | Vòng gọi từng trang 1.000 dòng tới hết, ghép theo thứ tự, `header` lấy từ trang đầu (D1) |
| Tính nhất quán | Không kiểm `as_of` | Không so `as_of` giữa các trang: Backend tính `as_of` theo từng request (`dashboard-export.service.ts:95`), file lấy `as_of` của trang 1 (D1, cập nhật 2026-12-03) |
| Màn chờ | Chỉ vòng quay và Cancel | Thêm tiến độ theo số trang (D2) |
| Giới hạn dòng | `EXPORT_ROW_LIMIT = 50_000`, mã giả `422|650099`, toast `tooLarge` | Bỏ cả ba: không đặt trần tổng (D1, PRD BR9.5 còn là đề xuất) |
| Danh sách người của khối | `ExportButton` chưa có ở `ActivityPeopleTable`; `exportRequests` chưa có hàm cho `ORG_ACTIVITY_MEMBERS` | Tasks 1.6 và 1.7 (chuyển từ change Activity) |
| Tên tham số sắp xếp | Một cặp `sort_by`, `sort_order` | Backend nhận cặp có tiền tố theo bảng (xem trên): đối chiếu khi WP8 có DTO |
| Phân trang | FE đã chốt 1.000 dòng mỗi lần (quyết định của người giao việc) | **Xung đột với spec Backend "không phân trang"**: cần Backend chọn (xem Open Questions) |

**Cập nhật 2026-12-03: khớp hợp đồng Backend thật.** `lms-be` `origin/feature/report-dashboard` có `docs/dashboard/export-contract.md` và API `GET /api/v1/reports/export-data`. Điểm khác với bản đầu:

| Chỗ | Bản đầu (suy đoán) | Hợp đồng thật |
|---|---|---|
| Phân trang | Dừng khi mọi bảng ít hơn `page_size` dòng | Mỗi bảng có `meta.total_pages`; còn trang khi `page_index < total_pages`; chi tiết lớp dùng `data.students.meta`; tab By section không phân trang |
| Dạng phản hồi | `{header: {as_of, lines}, sections: [{title, columns, rows}]}` | `{header: {dashboard_type, screen, tab?, as_of, opened, filters, exported_by, date_range?, excluded_no_enrolled_date?}, sections: [{key, type: BLOCK|TABLE, sheet, data}]}`; `data` giống response API màn (snake_case, chưa chuẩn hoá) |
| Cột | Backend trả sẵn `columns` | Backend không trả định nghĩa cột: FE dùng lại cột của bảng tương ứng trên màn Ops, tiêu đề tiếng Anh |
| Tiếng | Giữ tiếng Việt Backend trả | Tên sheet, tiêu đề cột, nhãn phần đầu bằng tiếng Anh như màn Ops (lệch BR0.28 của PRD, chờ PO xác nhận) |
| Sắp xếp | `sort_by`, `sort_order` | Cặp có tiền tố theo bảng (`group`, `course`, `member`, `activity_group`, `activity_member`) ở màn nhiều bảng; `sort_by`, `sort_order` ở màn một bảng; cột sai là 422 |
| Tham số | Một số còn `TODO(be-contract)` | `name`, `search`, `group_id`, `class_id`, `score_bucket`, `answer_id`, `blank_only`, `only_active` đã có trong hợp đồng |

Xung đột "không phân trang" ở Open Questions đã được Backend chọn cách (a): có `page_index`, `page_size`, `as_of` ở `header` mọi trang, nhật ký `EXPORT` chỉ ghi ở trang 1.

## Goals / Non-Goals

**Goals:** xuất Excel đúng dữ liệu đang xem, đủ dòng, huỷ được, dùng chung cho mọi màn; để các change Training Report chỉ gắn `ExportButton`.

**Non-Goals:** không đặt trần tổng số dòng; không đổi API Backend; không làm xuất của Training Report, Points và Activity, lịch gửi.

## Decisions

### D1. Lấy dữ liệu theo trang 1.000 dòng, ghép thành một file

`useExport.start(req)` gọi `DashboardReportAPI.exportData({...req.params, screen, page_index, page_size: 1000}, {signal})` lần lượt tới hết, ghép các dòng theo thứ tự trang, `header` lấy từ trang đầu, màn chờ cập nhật tiến độ theo số trang. Không so `as_of` giữa các trang (Backend tính `as_of` theo từng request nên trang sau luôn muộn hơn; file lấy `as_of` của trang 1); lỗi xuất chỉ khi `page_index` trả về không đúng hoặc request lỗi. Không đặt trần tổng. Đã kiểm: PRD BR9.5 còn [đề xuất], câu hỏi mở 3 chưa trả lời; thiết kế BE hiện trả đủ dòng; các sprint trước không có giới hạn xuất ở FE (chỉ Gamification có `EXPORT_MAX_ROWS = 1_000_000` ở BE). Bỏ hằng 50.000 và mã giả `422|650099` của nhánh UI. Phụ thuộc BE: `export-data` có phân trang, trả `as_of` ở mọi trang, ghi nhật ký `EXPORT` một lần cho cả lượt xuất.

### D2. Huỷ, chặn bấm hai lần, màn chờ

`Cancel` hoặc rời trang gọi `abort()` và đặt cờ `cancelled`: bỏ mọi trang đã tải, không có file. `start` không làm gì khi đang chạy. `ExportWaitModal` là `BaseModal` không có nút đóng, chỉ nút "Cancel", `zIndex` cao hơn drawer để phủ cả drawer (BR9.6); không dùng `ProcessingModal` vì không có nút huỷ và có chữ tiếng Việt cứng. Phương án đã xét: overlay tự viết bằng `div` cố định, bị loại vì `BaseModal` đã có focus trap và lớp phủ.

### D3. Dựng file

`workbook.ts` dựng bằng `import('exceljs')` động (không đưa `exceljs` vào bundle trang khi chưa xuất): các dòng đầu từ `header`, mỗi `section` thành một bảng có tiêu đề. Tên cột và giá trị lấy nguyên từ Backend, không dùng `labels.ts`, không làm tròn lại. Tên file `<tên dashboard> <YYYY-MM-DD HHmm>.xlsx` từ hai trường Backend trả.

### D5. Chuẩn hoá ở lớp API, cột theo bảng trên màn

`DashboardReportAPI.getExportData` gọi `export-data` rồi `normalizeExport` (`dashboardReportExportNormalize.ts`) đổi `data` của từng section sang mô hình màn hình bằng chính các hàm chuẩn hoá của API màn tương ứng (`toGroupRow`, `normalizeTrainingClasses`...), theo khoá `screen:key`. Lớp feature (`export/exportOrgColumns.ts`, `exportTrainingColumns.ts`) chỉ định nghĩa cột và nhãn theo bảng trên màn, nên file xuất khớp bảng trên màn (trạng thái, ô bài kiểm tra chưa làm, chờ chấm, không chấm điểm, điểm 0). Cột sắp xếp đổi sang tên cột lms-be ở `dashboardReportExportSort.ts` (cùng bảng đổi tên của API từng bảng) để không bị 422. Phương án đã xét: định nghĩa cột trên dữ liệu thô của Backend, bị loại vì phải chép lại phép đổi tên của API màn và lệch nhãn. Màn nào chưa có định nghĩa cột thì xuất báo lỗi thay vì ra file thiếu bảng.

### D4. Màn xuất và nút

| Màn | `screen` |
|---|---|
| Tổng quan | `ORG_OVERVIEW` |
| Chi tiết nhóm | `ORG_GROUP_DETAIL` (`id`) |
| Drawer Organization | `ORG_DRILLDOWN` (`metric`, `group_id`) |

`exportRequests.ts` là một chỗ ánh xạ màn → `ExportRequest`, tên tham số theo `DashboardExportQueryDto` của Backend; tham số chưa có trong DTO đánh dấu `TODO(be-contract)`. Nút ở cụm phải của card lọc (cùng Schedule report) và ở chân drawer cạnh Close; mờ khi rỗng, đang tải, lỗi, `NO_MANAGED_BRANCH`. Lỗi mạng, lỗi Backend hay lỗi dựng file đều đóng màn chờ và báo toast "Couldn't export the file. Please try again."; request `export-data` bật cờ tắt toast chung.

### Thành phần dùng lại và mới (ops-fe)

| Dùng lại | Mới và lý do |
|---|---|
| `BaseModal`, `ButtonPrimary`/`ButtonSecondary`, `Tooltip`, `exceljs`, `react-hot-toast` | `ExportButton`, `ExportWaitModal`, `useExport`, `workbook.ts`: repo không có luồng xuất theo dữ liệu JSON kèm huỷ và phân trang |

### Prototype mà task bám theo

Prototype `docs/prototype/report-dashboard/index-color.html`: nút Export Excel màu chính ở cụm phải card lọc, tooltip "Exports the data shown with the current filters, including all pages. Clear the filters to export all data for what you're viewing."; chân drawer có Close và Export Excel; màn chờ có vòng quay, "Preparing data for export. Please wait." và Cancel. Nhánh UI đã khớp các điểm này (đọc mã, chưa so hình). Khác biệt có chủ ý: màn chờ có thêm tiến độ theo số trang.

## Risks / Trade-offs

- [WP8 `export-data` chưa có DTO; tên `page_index`, `page_size`, `as_of`, `header`, `sections` là suy đoán] → kiểu tạm ở `libs/core/src/types/dashboard/export.ts`, đối chiếu khi WP8 có DTO; mọi task xuất chờ WP8.
- [Nhật ký vẫn ghi khi trình duyệt dựng file lỗi sau khi nhận dữ liệu] → lệch BR9.6, báo PO ở báo cáo verify.
- [Xuất theo trang 1.000 dòng cần nhiều lần gọi, tốn bộ nhớ khi ghép] → màn chờ có tiến độ và Cancel; đo với tenant lớn nhất khi verify.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành sau change #2 và khi WP8 đã lên cùng môi trường; rollback là revert nhánh `ops-fe`.

## Open Questions

**Đã trả lời bằng hợp đồng 2026-12-03:** xung đột phân trang (Backend chọn (a)), tên cặp sắp xếp có tiền tố, `only_active`, `page_index`, `page_size`, `as_of`, tên trường `header` và `sections`. **Còn mở:** Backend ghim cùng `as_of` cho mọi trang của một lượt xuất như hợp đồng mục 3 hứa (code hiện tính `as_of` theo từng request, nên FE đã bỏ kiểm tra; khi Backend ghim thì có thể kiểm lại), định dạng `as_of` (FE chỉ lấy `YYYY-MM-DD HHmm` từ chuỗi), tên cột sắp xếp hợp lệ của các bảng Training khi xuất, tham số sắp xếp của hai bảng Activity ở `ORG_OVERVIEW` (FE chưa gửi `activity_group_*`, `activity_member_*`), tiếng Anh của file so với BR0.28.

Bản ghi gốc:

- **Xung đột cần chốt với Backend (Cường, Việt):** spec Backend của `export-data` nói trả mọi dòng không phân trang, còn FE đã chốt lấy từng trang 1.000 dòng rồi ghép (D1). Hai cách: (a) Backend thêm `page_index`, `page_size`, `as_of` ở mọi trang và ghi nhật ký `EXPORT` một lần cho cả lượt xuất, hoặc (b) Backend trả đủ một lần và FE bỏ vòng trang (D1 đổi, giữ tiến độ bằng trạng thái "đang chuẩn bị"). Design này làm theo (a); nếu Backend chọn (b) thì D1 và task 1.3 sửa lại.
- Backend: tên cặp sắp xếp có tiền tố theo bảng (`group`, `course`, `member`, `activity_group`, `activity_member`) và việc `export-data` nhận `only_active` cho `ORG_ACTIVITY_MEMBERS`.

- Backend: `export-data` có nhận `page_index`, `page_size` (FE dùng 1.000) và trả `as_of` ở mọi trang không; nhật ký `EXPORT` chỉ ghi một lần cho cả lượt xuất?
- Backend: tên trường chính xác của `header` và `sections`, và trường cho tên dashboard và thời điểm cập nhật dùng đặt tên file.
