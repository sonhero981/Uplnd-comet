---
comet_change: dashboard-sis-report-filter-export
role: technical-design
canonical_spec: openspec
archived-with: 2026-12-02-dashboard-sis-report-filter-export
status: final
---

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
- `GET /reports/export-data` (WP8) thuộc change `dashboard-sis-report-export`, không dùng ở đây.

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

### D1. Thanh bộ lọc: giá trị chờ, nút Search ghi URL, URL là nguồn thật

Theo nhánh UI `origin/feat/ui-report-dashboard` của `ops-fe` (đã làm theo design system như các màn lọc khác của Ops) và quyết định của người giao việc: thanh bộ lọc **có nút Search**.

- Chọn hay bỏ một giá trị ở ô chỉ đổi **giá trị chờ áp** (`usePendingFilters`); chưa gọi API, chưa đổi URL.
- Bấm **Search** thì kiểm khoảng ngày rồi ghi URL một lần (replace, giữ mọi tham số không thuộc bộ lọc); lỗi khoảng ngày hiện ngay dưới Date range và không ghi URL.
- **Clear filters** xoá cả bộ lọc trên URL lẫn giá trị chờ, kể cả Date range.
- Dưới 768px nút Search và Clear filters nằm trong nút "Filter" mở khung bộ lọc (như nhánh UI).
- URL vẫn là nguồn thật duy nhất của số liệu: F5, Back và liên kết chéo đều đọc URL; khi URL đổi từ ngoài thì giá trị chờ đồng bộ lại theo URL. Nút Search quay khi query chính đang tải.

`useReportFilters` của change #1 mở rộng thêm năm mảng id (`group_ids`, `user_ids`, `course_ids`, `course_category_ids`, `class_ids`), cùng tên với query của Backend. Khi đổi bộ lọc, trang của mọi bảng về 1.

- *Phương án đã xét:* áp ngay khi chọn (không nút). Bị loại vì không giống các màn lọc khác trong Ops và mỗi lần chọn một giá trị trong ô nhiều giá trị sẽ gọi lại mọi khối của màn. Hệ quả: Date range của change #1 cũng phải đi qua giá trị chờ và nút Search; phần này sửa trong `ReportShell` của change #1.

### D2. Ô chọn giá trị: `OptionFilter` bọc `BaseSelect` lấy dữ liệu từ `filter-options`

Theo nhánh UI, mỗi bộ lọc là một `OptionFilter` bọc `BaseSelect` của `@ops/ui` (chọn nhiều):
- `onSearch` gửi `search`;
- tải trang kế khi cuộn tới đáy danh sách, qua `useInfiniteQuery` của react-query 3, khoá theo `dashboard_type`, `field`, `search`, `parent_group_id`, `course_id` (ô Class chỉ lấy lớp của khoá đang mở);
- nhãn của Group là `path` (FE D9).

Chip của giá trị đã chọn cần tên ngay cả khi giá trị đến từ URL mà chưa có trong trang đã tải. Hook giữ bộ nhớ id → nhãn từ các trang đã tải. `filter-options` chưa nhận danh sách id (xem Open Questions); khi chưa có, giá trị ngoài trang đầu hiện **id thô** kèm `TODO(be-contract)`, như nhánh UI.

Không dùng `BaseSelectLoadMore` vì nó không có `onSearch`.

### D3. Nhóm đang mở và bộ lọc Group (BR8.7, FE D21)

- **Ở tổng quan** (kích hoạt khi bấm Search, theo D1):
  - ô Group đang áp trống và giá trị chờ có đúng một nhóm thì điều hướng sang `/operation-dashboard/organization-report/groups/:groupId` (`onSingleGroupSelected`), bỏ `group_ids` khỏi URL và mang theo các bộ lọc chờ khác;
  - từ hai nhóm trở lên thì ghi `group_ids` lên URL và ở lại tổng quan;
  - đang áp nhiều nhóm rồi bỏ bớt về một nhóm thì ở lại tổng quan với một `group_ids`, không tự điều hướng, để tránh nhảy trang khi người dùng đang bỏ chọn dần (PRD chưa nói; FE mục 9, câu 25).
- **Ở chi tiết nhóm:** bộ lọc Group gọi `filter-options` với `parent_group_id` là nhóm đang mở, nên chỉ ra nhóm con. Giá trị chọn ở đây là `group_ids`, không đổi nhóm đang mở.
- **Clear filters** xoá năm bộ lọc và Date range khỏi URL, giữ `:groupId` của route.

### D4. Ghi chú Course/Class và trạng thái của bộ lọc

- Ghi chú BR8.4 là một phần của `MetricGrid` ở Organization Report, hiện khi URL có `course_ids` hoặc `class_ids`.
- Rỗng vì bị lọc hết dùng `empty_reason = FILTERED_OUT` (change #1, D6).
- Giá trị ngoài phạm vi đến từ URL làm Backend trả 403, và `ReportStateBoundary` hiện câu ngoài phạm vi.
- Bộ lọc Course category cũng hiện ở Organization Report, vì PRD (BR8.1) đặt năm bộ lọc ở cả hai loại.

### D5. Liên kết chéo: một hàm dựng URL và một component kiểm quyền

- Theo nhánh UI: một nhóm hàm thuần ở `report/utils/crossLinks.ts` (`orgGroupFromOrg`, `trainingCourseFromOrg`, `trainingOverviewFromOrgGroup`, `orgOverviewFromCourse`...) cùng `carrySearch` chép query hiện tại, bỏ trạng thái điều hướng của màn nguồn (`drill*`, `tab`, `act_*`...) và đặt `group_ids` hoặc `course_ids` của đối tượng nguồn. Chuỗi trả về dùng cho `navigate` hoặc `<Link to>` nên Back về đúng màn nguồn.
- Quyền loại đích kiểm bằng `useCanViewReport` (hai key của loại đích); không có quyền thì không vẽ liên kết (BR8.2).
- Route theo nhánh UI (`report/constants/routes.ts`): Organization `/operation-dashboard/organization-report` và `/groups/:groupId`; Training `/operation-dashboard/training-report`, `/courses/:courseId`, `/classes/:classId`, `/tests/:quizId`. Change này gắn liên kết "View courses and classes in Training Report" ở chi tiết nhóm; route Training Report do change #3 đăng ký.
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

Theo nhánh UI: chỉ số đang mở nằm trên URL (`drill`, kèm loại chỉ số), còn **phân trang của drawer là state cục bộ** (20 dòng một trang, về trang 1 khi đổi chỉ số hoặc bộ lọc), không đụng query string. Bộ lọc chọn một có All truyền qua prop `filter` (`options`, `value`, `onChange`) và dùng `BaseSelect`; Organization Report không truyền. Nút Export Excel nằm ở chân drawer cạnh nút Close. `queryKey` phải chứa bộ lọc hiện hành để đổi thì drawer tải lại. Lệch FE D15 (trạng thái drawer trên URL): đã chấp nhận theo nhánh đã làm; F5 giữ chỉ số đang mở nhưng không giữ trang và bộ lọc chọn một. Organization Report dùng `DrillDrawer` không có `filterOptions` (A24, bố cục chờ Design PIC).

### D7. Xuất Excel đã tách

Xuất Excel (nút, màn chờ, lấy dữ liệu theo trang 1.000 dòng, dựng file bằng `exceljs`) chuyển sang change `dashboard-sis-report-export` vì chờ Backend WP8. Quyết định về trang 1.000 dòng, không đặt trần tổng, huỷ bằng `AbortController` và kiểm `as_of` nằm ở design của change đó. Change này chỉ giữ hai điều: `DrillDrawer` có chỗ cho nút xuất ở chân drawer cạnh Close (prop `exportRequest`), và kiểu `export.ts` cùng `getExportData(params, signal)` đã có ở nhóm 1 để change kia dùng tiếp.

### D8. Số bấm được: gạch chân và ghi chú dưới bảng

Theo prototype (đã cập nhật) và yêu cầu của người giao việc: số trong ô bảng, giá trị thẻ KPI và số ở chú giải trạng thái mà bấm được để mở drawer SHALL có gạch chân (`underline`, cách chữ 3px, dày 1px), để người dùng biết là bấm được. Dưới mỗi bảng có ít nhất một số bấm được (giá trị lớn hơn 0) có một dòng ghi chú `Click an underlined number to view details.` (kiểu `report-note`, chuỗi ở `constants/labels.ts`, component `DrillHint`). Số 0, "No data" và tên bấm sang màn khác (nhóm, khoá, lớp, bài) không gạch chân; link tên câu hỏi, phân bố đáp án và phân bố điểm giữ nguyên kiểu cũ vì không phải số trong ô bảng. Cài đặt: lớp `report-drill-num` do `renderDrillCount` đặt và quy tắc `.is-link[role='button']` cho thẻ KPI, chú giải; `hasDrillFigure(rows, keys)` quyết định hiện ghi chú. Các change Training Report dùng lại `renderDrillCount` và `DrillHint`.

### D9. Chọn nhiều: mục đã chọn lên đầu, giữ thứ tự khi đang mở

Ở `OptionFilter` (chọn nhiều có tìm ở server), các mục đã chọn đứng đầu danh sách theo thứ tự chọn, rồi tới các mục còn lại theo thứ tự danh sách. Để danh sách không nhảy khi đang chọn, thứ tự được đóng băng lúc mở dropdown (`onDropdownVisibleChange`, antd mới báo deprecated, nên đổi sang `onOpenChange` khi nâng antd); chỉ khi đóng mới sắp lại với mục đã chọn lên đầu. Trang tải thêm hoặc kết quả tìm vẫn nối vào hoặc thay phần còn lại. Mục đã chọn không có trong kết quả hiện tại giữ ở cuối để chip còn nhãn (hoặc id thô).

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới, và lý do |
|---|---|---|
| 2 Bộ lọc | `BaseSelect`, `useReportFilters` và `ReportShell` (change #1), react-query `useInfiniteQuery`, `ButtonPrimary`, `ButtonSecondary` (Search, Clear filters) | `ReportFilterBar`, `OptionFilter`, `usePendingFilters`: ô chọn nhiều lấy giá trị theo phạm vi từ một endpoint riêng và giữ giá trị chờ áp, không wrapper nào có sẵn |
| 3 Liên kết chéo | `useCanViewReport`, `Link` của router | hàm thuần `crossLinks.ts`, `carrySearch`: logic giữ bộ lọc riêng của báo cáo |
| 4 Drawer | `BaseDrawer`, `Table`, `BaseSelect` | `DrillDrawer`: tổng quát hoá `OrgDrillDrawer` của change #1, không phải component mới song song |

Không màu cứng; màu lấy từ token của repo.

### Prototype mà từng nhóm task bám theo

Prototype: `docs/prototype/report-dashboard/index-color.html` (mở bằng trình duyệt, thư mục `assets/` nằm cạnh). Phần dưới đối chiếu mã nguồn của prototype với nhánh UI `origin/feat/ui-report-dashboard` của `ops-fe` (commit `5163b8148`), đọc mã chứ chưa chạy so hình; cần so mắt trên trình duyệt khi build. Màu của prototype chỉ là tham khảo, ship token của `ops-fe`. Khi prototype và PRD lệch thì PRD thắng.

| Nhóm task | Phần prototype bám theo | Nhánh UI so với prototype | Khác biệt có chủ ý hoặc còn lệch |
|---|---|---|---|
| 2 Bộ lọc | Card lọc: Date range đứng đầu, bốn ô còn lại, hàng nút trái gồm Clear filters, Search (quay khi đang tìm), Filter (chỉ dưới 768px); dòng `Updated at`; ghi chú BR8.4 | Khớp: `ReportFilterBar` có Date range trước, Clear filters, Search có `loading`, nút Filter `d-md-none` | Prototype mở bộ lọc bằng ô tuỳ biến (`.ctl`, `.dd`); nhánh UI dùng `BaseSelect` của `@ops/ui`, chấp nhận theo kit |
| 3 Liên kết chéo | Ghi chú "Links keep your filters, including the date range (BR8.2)" ở chi tiết nhóm | Hàm `crossLinks.ts` giữ bộ lọc và bỏ trạng thái điều hướng | Chưa thấy câu ghi chú trong nhánh UI; kiểm khi build |
| 4 Drawer | Drawer rộng 50% (100% dưới 992px), đầu 70px có tiêu đề và nút đóng, chân có Close và Export Excel, bộ lọc chọn một kèm nhãn ở đầu thân | Khớp: `BaseDrawer` `width='50%'`, chân drawer có `Close` và `ExportButton` | Drawer của nhánh `uplnd-org-report-overview-groups` (nhánh của chính bạn) đang `showFooter={false}` và chưa có nút xuất: phải thêm chân drawer khi gộp |

## Risks / Trade-offs

- [Chip của giá trị đến từ URL có thể thiếu tên vì `filter-options` chưa nhận id] → D2: dùng tên đã biết, còn không thì "1 selected"; hỏi Backend thêm tham số `ids`.
- [Liên kết chéo trỏ tới route chưa có cho tới change #3] → Hằng route dùng chung; nghiệm thu AC8.3, AC8.4 khi change #3 xong. Nếu change này phát hành trước change #3, ẩn liên kết bằng một hằng.
- [Codekb `ops-fe` STALE] → Dẫn chiếu ở trên đã đọc lại trên `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành cùng hoặc sau change #1, khi WP4 đã lên cùng môi trường. Rollback là revert nhánh `ops-fe` của change.

## Open Questions

- Backend: `filter-options` có thể nhận `ids[]` để lấy tên của giá trị đã chọn từ URL không (D2)?
- Design PIC: dạng bộ lọc chọn một trong drawer (nút radio hay select) và vị trí nút Export Excel, Clear filters trên thanh.
