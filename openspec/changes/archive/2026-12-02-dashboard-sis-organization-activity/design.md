---
comet_change: dashboard-sis-organization-activity
role: technical-design
canonical_spec: openspec
archived-with: 2026-12-02-dashboard-sis-organization-activity
status: final
---

Tech design: /Users/hello/Documents/upbase-sources/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và delta spec `organization-activity`. Change này dựng trên change #1 `dashboard-sis-organization-report` (`OrgOverviewPage`, `OrgGroupPage`, `ReportShell`, `useReportFilters`, `metrics.ts`, `format.ts`, `ProfileLink`) và change #2 `dashboard-sis-report-filter-export` (năm bộ lọc trên URL, `ExportButton`). Mọi quyết định của hai change đó vẫn áp dụng.

FE tech design 0.4, D19: khối Points và Activity là khối riêng, có query riêng, theo Khoảng thời gian chung. Bản FE đó viết khi Backend chưa có thiết kế cho US21. BE design hiện tại trong `lms-be` (`openspec/changes/upbase-221101-report-dashboard/design.md` trên `origin/feature/report-dashboard`) đã có:

| Endpoint | Query | Trả về theo BE design |
|---|---|---|
| `GET /reports/organization/activity` | `group_ids[]`, `user_ids[]`, `group_id?`, `date_from?`, `date_to?` | 5 con số; khi có khoảng thì kèm `previous`, `change_percent`; khoảng tính và khoảng liền trước; cờ Gamification tắt, Points tắt, chưa bật; `includes_today`; `first_enabled_on` |
| `GET /reports/organization/activity/groups` | Như trên, cộng sắp và phân trang | Trang nhóm `points`, `activities`, `active_users`; `may_differ_from_total` |
| `GET /reports/organization/activity/members` | Như trên, cộng `only_active?`, sắp và phân trang | Trang người `user_id`, họ tên, nhóm, `points`, `activities` |

Backend tính khoảng liền trước và phần trăm tăng giảm. Nguồn là sổ `gamification_achievement_history` theo `occurred_at`, cắt ở `as_of`. Xuất dùng `ORG_ACTIVITY_MEMBERS`. Khối cũng có trong dữ liệu xuất của `ORG_OVERVIEW` và `ORG_GROUP_DETAIL` (BE spec export).

**Hiện trạng đã đọc lại ngày 2026-12-01 (thay cho phần "chưa có" ở bản mở change):**

- **Backend WP5 đã có** trên `lms-be` `origin/feature/report-dashboard` (commit `41d4b35`, `ae064d0`): controller `apps/ops/src/dashboard/organization-activity/dashboard-organization-activity.controller.ts`, DTO `libs/interface/src/lib/dto/dashboard/activity/dashboard-activity-query.dto.ts`, kiểu `libs/modules/src/lib/dashboard/activity/dashboard-activity.types.ts`. `export-data` (WP8) vẫn chưa có.
- **Giao diện đã có sẵn ở `ops-fe`** (từ nhánh UI, dữ liệu giả), không nằm ở `report/organization/activity/` như bản mở change ghi mà ở `features/dashboard/src/report/activity/` (`ActivityBlock`, `ActivityCompare`, `ActivityGroupTable`, `ActivityPeopleTable`), đã gắn vào `OrgOverviewPage` và `OrgGroupPage`; kiểu ở `libs/core/src/types/dashboard/activity.ts`; ba lời gọi ở `DashboardReportAPI` (`getOrgActivity`, `getOrgActivityGroups`, `getOrgActivityMembers`) gọi `fetcher` thẳng, **chưa qua lớp chuẩn hoá** của `DashboardReportBeAPI`.
- Vì vậy việc của change này là **đưa giao diện có sẵn khớp spec và hợp đồng Backend thật**, không dựng mới. Các chỗ lệch giữa FE và BE đã tìm được (căn cứ `lms-be` `dashboard-activity.types.ts` và service):

| Chỗ | FE hiện tại | Backend thật |
|---|---|---|
| Năm con số | `current` | `metrics` (và `metrics: null` khi người xem không có phạm vi) |
| Khoảng tính | `range` ở cấp ngoài | `range` và `previous_range` lấy từ `period`; cần đối chiếu vị trí trường trong response |
| Tên cột số người ở bảng nhóm | `active_people`, gửi `sort_by=active_people` | `active_users`; `sort_by` chỉ nhận `name`, `points`, `activities`, `active_users`, nên `active_people` bị 422 |
| Tỷ lệ số người, trung bình | `active_rate` | `active_user_rate`, `average_points`, `average_activities` (có thể `null`) |
| Nhóm của người | `groups: string[]` | `groups: {id,name}[]` |
| `sort_by` của danh sách người | tên cột FE | chỉ `full_name`, `points`, `activities` |
| Cờ | `first_enabled_on: string \| null` | chỉ có khi khoảng cắt ngang ngày bật; `previous_not_enabled_in_range` chỉ có khi có khoảng trước |
| Envelope danh sách | `data.page.{items,meta}` | `{data: items[], meta}` (đã có chuẩn hoá chung ở lớp API cho 10 endpoint khác, chưa áp cho ba endpoint này) |

Quyết định D1 đến D5 bên dưới giữ nguyên về hành vi; chỉ vị trí tệp và cách nối API đổi theo bảng trên.

## Goals / Non-Goals

**Goals:**
- Khối là một component độc lập, gắn vào hai màn của change #1, query riêng không phụ thuộc bộ lọc Course, Course category, Class.
- Frontend chỉ định dạng; không tính khoảng liền trước hay phần trăm.

**Non-Goals:**
- Không thêm cột Points, Activities vào bảng so sánh và danh sách người của change #1.
- Không có bộ chọn kỳ riêng.

## Decisions

### D1. Một component `ActivityBlock`, ba query, khoá query bỏ bộ lọc khoá

- `ActivityBlock` nhận `groupId?`: không có khi ở tổng quan, là id nhóm khi ở chi tiết nhóm.
- Từ `useReportFilters`, khối chỉ lấy `date_from`, `date_to`, `group_ids`, `user_ids`. Ba query `activity`, `activity/groups`, `activity/members` dùng khoá chỉ gồm các tham số đó cùng `group_id`. Vì vậy đổi Course, Course category hay Class không đổi khoá, và khối không tải lại (FE D19, BR21.3).
  - *Phương án đã xét:* gộp số của khối vào response của overview. Bị loại vì Backend đã tách endpoint, và gộp thì đổi bộ lọc khoá cũng làm khối tải lại.
- Khối có trạng thái tải, lỗi riêng qua `ReportStateBoundary` của change #1. Khi phần tính theo lượt của màn đang ở `FILTERED_OUT`, khối vẫn vẽ số của nó, vì khối có boundary riêng.
- Khi màn ở `NO_MANAGED_BRANCH`, khối cũng không hiện; câu chưa phụ trách nhánh nào của change #1 thay cho cả màn.

### D2. Năm con số và số so sánh

- Năm chỉ số thêm vào `metrics.ts`: đơn vị, tooltip cách tính theo PRD BR21.2, `TODO(copy)` cho câu chính thức, không bấm được, trừ People with Points or Activities (D4).
- Ô People with Points or Activities hiện số kèm tỷ lệ.
- `ActivityMetricTile` dựng trên `MetricTile` của change #1. Khi response có `previous`, ô thêm dòng phụ "Previous (dd/mm/yyyy to dd/mm/yyyy): <số> · Change: <±x.x%>".
- Phần trăm định dạng bằng `formatPercent` có dấu: dương thêm "+", âm giữ "−", `null` thành "No data". Hàm của change #1 thêm tuỳ chọn hiện dấu, mặc định giữ hành vi cũ.

### D3. Tiêu đề và ghi chú

- Tiêu đề khối: "Points and Activities", kèm khoảng đang áp từ response (`date_from` đến `date_to`), hoặc "All time" khi không lọc.
- `ActivityNotes` vẽ các câu ghi chú theo PRD:
  - hai câu luôn hiện: cách tính (bản có khoảng hoặc bản mọi thời gian) và khác bảng xếp hạng;
  - các câu theo cờ của response: `includes_today`, Gamification tắt, Points tắt, chưa bật trong khoảng, `first_enabled_on`. Tên trường chính xác chờ DTO.
- Ghi chú dùng `WarningText` hoặc khối chữ phụ của repo, không màu cứng.

### D4. Bảng theo nhóm, danh sách người và lọc theo người có hoạt động

- `ActivityGroupsTable` dựng trên `Table`: bốn cột, mặc định theo tên nhóm, sắp và phân trang ở server, ghi chú dưới bảng. Bảng ẩn khi nhóm đang xem không có nhóm con, tức trang đầu rỗng và không có bộ lọc. Bảng không có số so sánh.
- `ActivityMembersTable` dựng trên `Table`: bốn cột, mặc định theo họ tên, sắp và phân trang ở server, `ProfileLink`.
- Bấm ô People with Points or Activities thì bật hoặc tắt tham số URL `activity_active=1`. Tham số này đi vào query `activity/members` thành `only_active=true`, và danh sách hiện một nhãn "Showing people with Points or Activities" kèm nút bỏ lọc.
  - Lọc tại chỗ theo BR21.7, không mở drawer, vì PRD nói lọc danh sách của khối.
- Tham số trang, sắp của hai bảng có tiền tố `activity_`, để không đụng tham số bảng của change #1 trên cùng màn.
- **Chỗ lệch có chủ ý so với bản đầu, theo giao diện có sẵn:** giao diện hiện có hai tab "By group" và "People" trong khối (tab và lọc nằm trên URL ở `act_view=groups|people` và `act_only=1`, ghi bằng replace), thay vì hai bảng cùng hiện và tham số `activity_active=1`. Giữ tab và tên tham số `act_*` của bản có sẵn vì prototype `docs/prototype/report-dashboard/index-color.html` là chuẩn giao diện và PRD không quy định bố cục này; spec chỉ đòi lọc tại chỗ và trạng thái lọc nằm trên đường dẫn, cả hai đều thoả. Cần Design PIC xác nhận (Open Questions).

### D5. Xuất (đã chuyển sang change `dashboard-sis-report-export`, 2026-12-02)

Phần xuất của khối không làm trong change này: nút xuất của danh sách người và việc kiểm file xuất của tổng quan và chi tiết nhóm đã thành tasks 1.6 và 1.7 của `dashboard-sis-report-export`, cùng yêu cầu spec "Xuất danh sách người của khối", vì cùng chờ Backend WP8 và dùng `ExportButton` của change đó. Nội dung D5 dưới đây giữ làm ngữ cảnh cho change kia.

- `ActivityMembersTable` có `ExportButton` với `ORG_ACTIVITY_MEMBERS`, kèm `group_id`, `group_ids`, `user_ids`, `date_from`, `date_to` và `only_active` khi đang lọc.
- Nút xuất của tổng quan và chi tiết nhóm (change #2) đã gồm khối theo BE spec export, nên change này không đổi nút đó; chỉ kiểm file có phần Points và Activity (task 4.2).

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới, và lý do |
|---|---|---|
| 2 Khối và năm con số | `MetricTile`, `MetricGrid`, `ReportStateBoundary`, `formatPercent`, `InfoTooltip`, `WarningText` | `ActivityBlock`, `ActivityMetricTile`, `ActivityNotes`: khối có số so sánh và ghi chú riêng của Gamification; `ActivityMetricTile` bọc `MetricTile` chứ không thay nó |
| 3 Bảng và danh sách | `Table`, `ProfileLink`, `ButtonSecondary` | `ActivityGroupsTable`, `ActivityMembersTable`: cấu hình cột riêng dựng trên `Table` |

Không màu cứng; dấu tăng giảm không dùng màu riêng ngoài lớp có sẵn của repo.

## Risks / Trade-offs

- [Hợp đồng WP5 đã có nhưng FE còn gọi `fetcher` thẳng và dùng tên trường cũ (bảng ở Context)] → nhóm 1 đưa ba endpoint qua lớp `DashboardReportBeAPI` và chuẩn hoá về mô hình màn hình; `sort_by=active_people` hiện gây 422 trên Backend thật nên là việc đầu tiên.
- [Dữ liệu Gamification có đủ để tính theo khoảng bất kỳ không (PRD câu hỏi mở 14)] → Backend đã chọn đọc sổ `gamification_achievement_history`. Frontend hiện số Backend trả. Ghi vào báo cáo verify nếu số lệch với Gamification.
- [Tenant chưa chạy Gamification] → Khối vẫn hiện, kèm ghi chú theo cờ chưa bật (TR2).
- [Hai bảng của khối và bảng của change #1 cùng nằm trên một màn, tham số URL có thể đụng nhau] → Tiền tố `activity_` (D4).
- [Xuất danh sách người khi đang lọc người có hoạt động cần Backend nhận `only_active` ở `export-data`] → Hỏi Backend (Open Questions).
- [Codekb `ops-fe` STALE] → Dẫn chiếu đã đọc lại trên `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành khi WP5 đã lên và Gamification đã chạy trên tenant (PRD TR2). Rollback là revert nhánh `ops-fe` của change.

## Open Questions

- Backend: `export-data` với `ORG_ACTIVITY_MEMBERS` có nhận `only_active` không?
- Backend: vị trí chính xác của `range` và `previous_range` trong response `activity` (service trải `...summary` và `...meta` cùng cấp, cần đối chiếu một response thật).
- Design PIC: vị trí khối trên tổng quan, chi tiết nhóm, cách hiện số so sánh trong ô, và việc giữ hai tab "By group" / "People" của giao diện có sẵn so với hai bảng cùng hiện ở bản đầu.
