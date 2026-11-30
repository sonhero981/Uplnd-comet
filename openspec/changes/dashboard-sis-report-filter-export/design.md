Tech design: /Users/hello/Documents/upbase-sources/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và các delta spec. Change này dựng trên change #1 `dashboard-sis-organization-report` (đang ở phase design): `ReportShell`, `ReportStateBoundary`, `useReportFilters`, `DashboardReportAPI`, `OrgDrillDrawer`, các màn Organization Report (design của change #1, D2 đến D9). Mọi quyết định của change #1 vẫn áp dụng; dưới đây chỉ ghi phần riêng của change này.

FE tech design 0.4 dùng cho change này: D2 (bộ lọc trên URL), D8 (xuất Excel), D9 (giá trị bộ lọc theo phạm vi), D15 (drawer), D21 (nhóm đang mở). Hợp đồng theo thiết kế Backend mới nhất trong `lms-be`, `openspec/changes/upbase-221101-report-dashboard/` trên `origin/feature/report-dashboard`, gọi tắt "BE design" và "BE spec export":

- `GET /reports/filter-options` đã có (`lms-be:libs/interface/src/lib/dto/dashboard/access/dashboard-filter-option.dto.ts`):
  - query: `dashboard_type`, `field` (`group`, `user`, `course`, `course_category`, `class`), `parent_group_id?`, `search?`, phân trang;
  - item: `{id, name, path?}`;
  - meta có `state`, `empty_reason`.
- `DashboardFilterQueryDto` đã có đủ `group_ids[]`, `user_ids[]`, `course_ids[]`, `course_category_ids[]`, `class_ids[]`, `date_from`, `date_to`.
- `GET /reports/export-data` (WP8) chưa làm, DTO còn trống. Những gì Frontend dựa vào lấy từ BE design và BE spec export:
  - query: `screen` (`DashboardExportScreen`: `ORG_OVERVIEW`, `ORG_GROUP_DETAIL`, `ORG_MEMBERS`, `ORG_DRILLDOWN` …), `id?`, `tab?`, `metric?`, … cùng bộ lọc;
  - response: `{header, sections[]}` đủ dòng, giá trị cùng làm tròn với API màn, kèm tên dashboard và thời điểm cập nhật để đặt tên file;
  - nhật ký `EXPORT` chỉ ghi khi client còn kết nối lúc tính xong;
  - không có giới hạn số dòng.

Hiện trạng `ops-fe` (`origin/staging`):
- `exceljs` `^4.4.0` có sẵn ở `features/dashboard/package.json:15`.
- `HookFormSelectMultiple` có `onSearch` (debounce) và `handleNextPage` (`ops-fe:libs/ui/src/base/select/HookFormSelectMultiple.tsx:21-24,91`).
- `BaseSelect` có truyền `onSearch` (`ops-fe:libs/ui/src/base/select/BaseSelect.tsx:35`).
- `BaseSelectLoadMore` không có `onSearch` nên không dùng được cho tìm ở server.
- Bộ lọc SIS hiện có dùng RHF và zod (`ops-fe:features/dashboard/src/components/chart-filter/index.tsx:5-23`).
- `BaseModal` và `BaseDrawer` là wrapper được dùng; `libs/ui` chỉ dùng, không sửa.

## Goals / Non-Goals

**Goals:**
- Bộ lọc, drawer, nút xuất và liên kết chéo là component chung có cấu hình, để change #3 đến #6 chỉ khai báo cấu hình cho màn của mình.
- Nghiệm thu đầy đủ trên màn Organization Report của change #1.

**Non-Goals:**
- Không dựng màn Training Report.
- Không thêm giới hạn số dòng ở Frontend.
- Không đổi API của Backend.

## Decisions

### D1. Thanh bộ lọc: một form RHF đồng bộ hai chiều với URL

`ReportFilterBar` là một form RHF nhỏ. Giá trị đầu vào đọc từ `useReportFilters` (URL). Chọn hay bỏ một giá trị thì ghi lại URL ngay, không có nút Apply, giống Date range của change #1. URL là nguồn thật duy nhất, nên F5, Back và liên kết chéo đều đúng.

`useReportFilters` của change #1 mở rộng thêm năm mảng id, cùng tên với query của Backend. Khi đổi bộ lọc, trang của mọi bảng về 1.

- *Phương án đã xét:* nút Apply gom nhiều thay đổi rồi mới gọi API. Bị loại vì Date range của change #1 đã áp ngay. Hai cách khác nhau trên cùng một thanh làm người dùng khó hiểu.

### D2. Ô chọn giá trị: `HookFormSelectMultiple` lấy dữ liệu từ `filter-options`

Mỗi bộ lọc là một `ReportOptionSelect`, bọc `HookFormSelectMultiple` của `@ops/ui`:
- `onSearch` gửi `search`;
- `handleNextPage` tải trang kế qua `useInfiniteQuery` của react-query 3, khoá theo `dashboard_type`, `field`, `search`, `parent_group_id`;
- nhãn của Group là `path` (FE D9).

Chip của giá trị đã chọn cần tên ngay cả khi giá trị đến từ URL mà chưa có trong trang đã tải. Vì vậy hook giữ một bộ nhớ id → nhãn: lấy từ các trang đã tải, và khi thiếu thì tìm theo id. Hiện `filter-options` chưa nhận danh sách id (xem Open Questions). Nếu Backend không thêm, chip hiện tên khi tìm thấy trong các trang đã tải, còn không thì hiện tạm "1 selected" kèm `TODO(api)`.

Không dùng `BaseSelectLoadMore` vì nó không có `onSearch`.

### D3. Nhóm đang mở và bộ lọc Group (BR8.7, FE D21)

- **Ở tổng quan:**
  - chọn đúng một nhóm thì điều hướng sang `/operation-dashboard/organization/groups/:id`, bỏ `group_ids` khỏi URL và giữ các bộ lọc còn lại;
  - từ hai nhóm trở lên thì giữ `group_ids` trên URL và ở lại tổng quan;
  - bỏ bớt về còn một nhóm thì vẫn ở tổng quan với một `group_ids`, không tự điều hướng lần nữa, để tránh nhảy trang khi người dùng đang bỏ chọn dần (PRD chưa nói; FE mục 9, câu 25).
- **Ở chi tiết nhóm:** bộ lọc Group gọi `filter-options` với `parent_group_id` là nhóm đang mở, nên chỉ ra nhóm con. Giá trị chọn ở đây là `group_ids`, không đổi nhóm đang mở.
- **Clear filters** xoá năm bộ lọc và Date range khỏi URL, giữ `:groupId` của route.

### D4. Ghi chú Course/Class và trạng thái của bộ lọc

- Ghi chú BR8.4 là một phần của `MetricGrid` ở Organization Report, hiện khi URL có `course_ids` hoặc `class_ids`.
- Rỗng vì bị lọc hết dùng `empty_reason = FILTERED_OUT` (change #1, D6).
- Giá trị ngoài phạm vi đến từ URL làm Backend trả 403, và `ReportStateBoundary` hiện câu ngoài phạm vi.
- Bộ lọc Course category cũng hiện ở Organization Report, vì PRD (BR8.1) đặt năm bộ lọc ở cả hai loại.

### D5. Liên kết chéo: một hàm dựng URL và một component kiểm quyền

- `buildCrossLink(target, {extraFilters, current})` trả về route đích kèm query: bộ lọc hiện tại cộng bộ lọc của đối tượng nguồn (`group_ids=[id]` hoặc `course_ids=[id]`).
- `CrossLink` dùng `useHasPermission` với hai key của loại đích, không có quyền thì không vẽ gì (BR8.2).
- Change này gắn liên kết "View courses and classes in Training Report" ở chi tiết nhóm, trỏ tới route Training Report dự kiến `/operation-dashboard/training`. Route này change #3 đăng ký. Hằng route đặt ở `report/constants/routes.ts` để change #3 dùng chung.
- Nghiệm thu AC8.3 làm ở change #3, khi màn đích có.

### D6. Drawer chung: `DrillDrawer` có cấu hình

`OrgDrillDrawer` của change #1 tổng quát hoá thành `report/drill/DrillDrawer`. Nó dựng trên `BaseDrawer` chỉ đọc và nhận các cấu hình sau:

| Cấu hình | Ý nghĩa |
|---|---|
| `title(total)` | Tiêu đề kèm con số |
| `columns` | Cột của `Table` |
| `filterOptions?` | Danh sách lựa chọn của bộ lọc chọn một (có All); không có thì không có bộ lọc |
| `query(params)` | Hàm gọi API danh sách, nhận phân trang và lựa chọn đang chọn |
| `exportRequest(params)` | Tham số `export-data` của drawer, gồm lựa chọn đang chọn |

Trạng thái trên URL theo FE D15: `drill` là đối tượng và chỉ số, `drill_filter` là lựa chọn đang chọn, cùng trang của drawer. Bộ lọc chọn một dùng control chọn một có sẵn: `HookFormRadioGroup` dạng nút, hoặc `BaseSelect`, theo bố cục Design PIC. Organization Report dùng `DrillDrawer` không có `filterOptions` (A24, bố cục chờ Design PIC).

### D7. Xuất Excel

- **Luồng:** `ExportButton` nhận `exportRequest` của màn, tab hoặc drawer. Bấm thì:
  1. mở `ExportWaitingOverlay`;
  2. gọi `DashboardReportAPI.exportData(params, {signal})` kèm một `AbortController`;
  3. nhận `{header, sections[]}`;
  4. `buildWorkbook` dựng file bằng `exceljs`: các dòng đầu từ `header`, rồi mỗi `section` thành một bảng có tiêu đề;
  5. tải file;
  6. đóng màn chờ.
- **Huỷ:** "Cancel" hoặc unmount (rời trang) gọi `abort()`. Backend thấy client ngắt kết nối nên không ghi nhật ký.
- **Màn chờ:** `ExportWaitingOverlay` là `BaseModal` không có nút đóng, chỉ có "Cancel", `zIndex` cao hơn drawer, để phủ cả drawer (BR9.6). Đồng thời đặt cờ chặn để không bấm xuất lần nữa.
  - *Phương án đã xét:* overlay tự viết bằng `div` cố định. Bị loại vì `BaseModal` đã có focus trap và lớp phủ.
- **Màn và màn xuất:**

  | Màn | `screen` |
  |---|---|
  | Tổng quan | `ORG_OVERVIEW` |
  | Chi tiết nhóm | `ORG_GROUP_DETAIL` (`id`) |
  | Drawer Organization | `ORG_DRILLDOWN` (`metric`, `group_id`) |

  `ORG_MEMBERS` chưa dùng, vì PRD chỉ đòi một nút mỗi màn và màn chi tiết nhóm đã xuất danh sách người.
- **Dựng file:** tên cột và giá trị lấy nguyên từ Backend, không dùng `labels.ts` (FE D16), không làm tròn lại (FE D5). Tên file là `<tên dashboard> <YYYY-MM-DD HHmm>.xlsx`, ghép từ hai trường Backend trả.
- **Mã:** mã dựng file nằm ở `report/export/buildWorkbook.ts`, tách khỏi component. Lệnh `import('exceljs')` động để không đưa `exceljs` vào bundle của trang khi chưa xuất.
- **Lỗi:** lỗi mạng, lỗi của Backend, hay lỗi dựng file đều đóng màn chờ và báo bằng toast "Couldn't export the file. Please try again.". Request `export-data` bật cờ tắt toast của change #1, để không báo hai lần.
- **Nút mờ** khi `ReportStateBoundary` đang ở trạng thái rỗng, `NO_MANAGED_BRANCH`, đang tải hoặc lỗi.

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới, và lý do |
|---|---|---|
| 2 Bộ lọc | `HookFormSelectMultiple`, `useReportFilters` và `ReportShell` (change #1), react-query `useInfiniteQuery`, `ButtonSecondary` (Clear filters) | `ReportFilterBar`, `ReportOptionSelect`: ô chọn nhiều lấy giá trị theo phạm vi từ một endpoint riêng, không có wrapper nào nối sẵn với `filter-options` |
| 3 Liên kết chéo | `useHasPermission`, `Link` của router | `CrossLink`, `buildCrossLink`: logic giữ bộ lọc riêng của báo cáo |
| 4 Drawer | `BaseDrawer`, `Table`, `HookFormRadioGroup` hoặc `BaseSelect` | `DrillDrawer`: tổng quát hoá `OrgDrillDrawer` của change #1, không phải component mới song song |
| 5 Xuất | `BaseModal`, `ButtonPrimary`, `Tooltip`, `exceljs` | `ExportButton`, `ExportWaitingOverlay`, `buildWorkbook`: repo không có luồng xuất theo dữ liệu JSON kèm huỷ |

Không màu cứng; màu lấy từ token của repo.

## Risks / Trade-offs

- [WP8 `export-data` chưa có, DTO trống; hình dạng `header`, `sections` mới chỉ có ở mức mô tả] → Kiểu tạm ở `libs/core/src/types/dashboard-report/export.ts`, ghi rõ chỗ suy đoán. `buildWorkbook` chỉ dựa vào `header` là danh sách cặp nhãn–giá trị, và mỗi `section` có tiêu đề, cột và dòng. Task 1.3 đối chiếu khi WP8 có DTO. Các task xuất chờ WP8.
- [Nhật ký vẫn ghi khi trình duyệt dựng file lỗi sau khi nhận dữ liệu] → Lệch BR9.6, đã ghi ở proposal. Dựng file trên dữ liệu đã có hiếm khi lỗi. Báo PO trong báo cáo verify.
- [Dữ liệu đủ dòng đi qua một JSON nên danh sách rất lớn tốn bộ nhớ và thời gian] → Không có giới hạn (PRD câu hỏi mở 3). Màn chờ có Cancel. Đo với tenant lớn nhất khi verify.
- [Chip của giá trị đến từ URL có thể thiếu tên vì `filter-options` chưa nhận id] → D2: dùng tên đã biết, còn không thì "1 selected"; hỏi Backend thêm tham số `ids`.
- [Liên kết chéo trỏ tới route chưa có cho tới change #3] → Hằng route dùng chung; nghiệm thu AC8.3, AC8.4 khi change #3 xong. Nếu change này phát hành trước change #3, ẩn liên kết bằng một hằng.
- [Codekb `ops-fe` STALE] → Dẫn chiếu ở trên đã đọc lại trên `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành cùng hoặc sau change #1, khi WP4 và WP8 đã lên cùng môi trường. Rollback là revert nhánh `ops-fe` của change.

## Open Questions

- Backend: `filter-options` có thể nhận `ids[]` để lấy tên của giá trị đã chọn từ URL không (D2)?
- Backend: tên trường chính xác của `header` và `sections` trong `export-data`, và trường cho tên dashboard và thời điểm cập nhật dùng đặt tên file.
- Design PIC: dạng bộ lọc chọn một trong drawer (nút radio hay select) và vị trí nút Export Excel, Clear filters trên thanh.
