---
comet_change: dashboard-sis-report-schedule
role: technical-design
canonical_spec: openspec
archived-with: 2026-12-02-dashboard-sis-report-schedule
status: final
---

Tech design: /Users/andrewngo/Documents/upbase-resource/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và delta spec `report-schedule`. Change này gắn nút vào `OrgOverviewPage` (change #1) và `TrainingOverviewPage` (change #3), và dùng lại `DashboardReportAPI`, `reportKeys`, `ReportOptionSelect` (change #2, chọn nhóm từ `filter-options`), `PermissionRoute`, `labels.ts`. Mọi quyết định của các change đó vẫn áp dụng.

FE tech design 0.4, D12: danh sách có công tắc ngay trên dòng và menu hành động, form trong `BaseModal`, không cập nhật lạc quan. Hợp đồng theo BE design trong `lms-be` (`openspec/changes/upbase-221101-report-dashboard/design.md` trên `origin/feature/report-dashboard`):

| Endpoint | Theo BE design |
|---|---|
| `GET /reports/access` (đã có) | `[{dashboard_type, scope, can_manage_schedules}]` (`lms-be:libs/interface/src/lib/dto/dashboard/access/dashboard-access.dto.ts`) |
| `GET /reports/schedules` | Phân trang; trang lịch kèm nhóm, người đặt, cờ nhóm lưu trữ; 403 |
| `POST /reports/schedules` | `CreateDashboardScheduleDto`; trả lịch; 400, 403, 422 |
| `PATCH /reports/schedules/:id` | `UpdateDashboardScheduleDto` có `status`; 400, 403, 404, 422 |
| `DELETE /reports/schedules/:id` | 200; 403, 404 |

- Quyền: tags `DASHBOARD_SCHEDULE_TAGS` gồm `gr_view_organization_report_all` và `gr_view_training_report_all`. Service kiểm thêm `_all` đúng loại của lịch.
- Enum có trên nhánh Backend: `DashboardScheduleFrequency` (`WEEKLY`, `MONTHLY`), `DashboardScheduleStatus` (`ACTIVE`, `INACTIVE`).
- WP9 đã có trên `lms-be` `origin/feature/report-dashboard`: controller `apps/ops/src/dashboard/schedule/dashboard-schedule.controller.ts`, DTO `libs/interface/src/lib/dto/dashboard/schedule/dashboard-schedule.dto.ts`. Body tạo: `dashboard_type`, `group_ids`, `frequency`, `weekday` (1 đến 7, khi Weekly), `month_day` (1 đến 31, khi Monthly). Body sửa là PATCH từng phần, đổi ngày gửi thì gửi kèm `frequency`, có `status`. Mục trong danh sách: `groups[{id, name, is_archived}]` (không có `path`), `created_by {id, full_name | null}`, `weekday`, `month_day`.
- Nhóm không hợp lệ (lưu trữ, không tồn tại, tổ chức khác) trả HTTP 400 `DashboardScheduleGroupInvalidException`; thiếu `_all` trả 403; không thấy lịch trả 404. Các exception dashboard dùng chung mã HTTP nên FE phân biệt bằng `error.code`.
- **Hiện trạng `ops-fe` `origin/feature/report-dashboard`:** form, danh sách, công tắc, route và nút đã có, chạy trên mock (`features/dashboard/src/report/schedule/*`, `DashboardReportScheduleMock.ts`, `useScheduleQueries.ts`). Change này nối chúng với BE thật.

Hiện trạng `ops-fe` (`origin/staging`): `@ops/ui` có `HookFormWeekday`, `HookFormSwitch`, `HookFormRadioGroup`, `HookFormSelectAntd`, `BaseModal`, `ConfirmModal`, `PopupConfirm`, `BaseActionCellV2` (`ops-fe:.claude/inventory/01-ui.md`). Không có Segmented trong `@ops/ui` (FE D12).

## Goals / Non-Goals

**Goals:**
- Nút, form và danh sách lịch gửi gọi API thật.
- Chặn đúng người chỉ có phạm vi My branches.
- Không cập nhật lạc quan.

**Non-Goals:**
- Không dựng màn xem trước email hay file.
- Không chọn người nhận.

## Decisions

### D1. Ai quản lý được lịch: `GET /reports/access`, không suy từ permission

- Nút "Schedule report", lối "Scheduled reports" và danh sách Dashboard type trong form dựa vào `can_manage_schedules` của từng `dashboard_type` trong `GET /reports/access`, theo FE D12.
- Backend tính cờ này theo phạm vi rộng nhất, nên người có cả `_all` và `_branch` vẫn quản lý được. Frontend không phải tự ghép vai.
- `useReportAccess` là hook query của `access`, đặt `staleTime: 0` và tải lại khi mở màn, để đổi quyền có hiệu lực ở lần tải kế tiếp (BR2.4).
- *Phương án đã xét:* kiểm `useHasPermission` với hai key `_all`. Bị loại cho nút và form, vì Backend là nơi quyết định `can_manage_schedules`. Key `_all` vẫn dùng cho chặn route (D2), vì `PermissionRoute` cần quyết định đồng bộ.

### D2. Route danh sách lịch

- Route: `/operation-dashboard/schedules`, bọc `withAuthComponents` và `PermissionRoute` với hai key `gr_view_organization_report_all` và `gr_view_training_report_all`. `superadmin` qua được như mọi quyền.
- Người chỉ có `_branch` gặp `PageAccessDenied` (AC10.2).
- Trong trang, danh sách gọi `GET /reports/schedules`. Backend chỉ trả lịch của các loại người xem có `_all`.
- Lối vào trang là một link "Scheduled reports" cạnh nút "Schedule report". Có thêm mục menu hay không thì chờ Design PIC.

### D3. Form lịch gửi

- `ScheduleFormModal` dùng `BaseModal`, RHF và zod, cho cả tạo và sửa:

  | Trường | Thành phần | Ghi chú |
  |---|---|---|
  | Dashboard type | `HookFormSelectAntd` | Lựa chọn là các loại có `can_manage_schedules`; mặc định là loại của màn mở form |
  | Groups | `ReportOptionSelect` (change #2) | `field=group`, `dashboard_type` theo lựa chọn ở trên; hiện `path`; tooltip theo PRD. Người có phạm vi Entire company nên `filter-options` trả mọi nhóm chưa lưu trữ của tenant |
  | Frequency | `HookFormRadioGroup` dạng nút | Weekly, Monthly. Không có Segmented trong `@ops/ui`, và không dùng `PrimarySegmented` riêng của Group (có `TODO(ui)`) |
  | Send day | `HookFormSelectAntd` (Monday đến Sunday khi Weekly, 1 đến 31 khi Monthly) | Đổi Frequency thì đặt lại giá trị mặc định (Monday, hoặc 1). Chọn 29 đến 31 thì hiện ghi chú inline có chữ của PRD (không dùng `HookFormWeekday`; đã chọn khi dựng bản mock, giữ nguyên) |
  | Recipients | Chữ chỉ đọc | Câu của PRD |
  | Status | `HookFormSwitch` | Chỉ ở form sửa |

- Zod chặn khi thiếu nhóm, nên nút lưu mờ. Lỗi 422 hay 400 về nhóm thì báo "Select at least one group.". Lỗi khác báo "Couldn't save the schedule. Please try again." và giữ form.
- Các request lịch bật cờ tắt toast của change #1, để form tự báo lỗi.
- Lưu được thì đóng modal và làm mới query danh sách.
- Nhãn nhóm đã chọn ở form sửa lấy `path` từ `filter-options`; nhóm của lịch chưa nằm trong các trang đã tải (và nhóm lưu trữ) chỉ hiện tên, vì BE không trả `path` trong danh sách lịch.

### D4. Danh sách lịch: công tắc và hành động không lạc quan (FE D12)

- `ScheduleListPage` dùng `Table`, phân trang ở server, sáu cột:
  - Groups liệt kê tên nhóm; nhóm lưu trữ có dòng ghi chú theo PRD;
  - Created by là họ tên, kể cả người đã bị khoá;
  - Send day hiện "Monday" … hoặc "Day 15".
- Công tắc Status là `StatusSwitch`, một `<input>` có chú thích `eslint-disable no-restricted-syntax` vì `HookFormSwitch` cần `control` của form. Nhãn On/Off theo PRD. Ngoại lệ này được chấp nhận, ghi trong bảng dùng lại bên dưới.
  - Đổi công tắc thì gọi `PATCH` với `status` và khoá công tắc trong lúc chờ.
  - Lưu được thì làm mới danh sách.
  - Lỗi thì trả về giá trị cũ và toast "Couldn't save the schedule. Please try again.".
- Hành động Edit, Delete dùng `BaseActionCellV2` theo mẫu bảng của repo.
  - Delete mở hộp xác nhận bằng `useConfirm` (mẫu của các màn ops, tương đương `ConfirmModal`) với câu của PRD; xác nhận thì gọi `DELETE` rồi làm mới.
  - Lỗi thì báo bằng toast cùng câu lưu lỗi. PRD không có câu riêng cho lỗi xoá; xem Open Questions.

### D5. Kiểu dữ liệu và nối BE thật

Kiểu lịch ở `libs/core/src/types/dashboard/schedule.ts` đang dùng `send_day`, `groups[].path` và `created_by.is_locked`, lệch với DTO của BE. Đổi như sau:

- Body: `weekday` hoặc `month_day` thay `send_day`; PATCH từng phần, gửi kèm `frequency` khi đổi ngày gửi. Form vẫn giữ một giá trị ngày gửi, hàm `toScheduleBody` tách theo `frequency`.
- Response: `weekday: number | null`, `month_day: number | null`; `groups[{id, name, is_archived}]`; `created_by {id, full_name: string | null}`. Bỏ `is_locked`.
- `path` của nhóm không có trong danh sách lịch. Form lấy `path` từ `filter-options` (`ReportOptionSelect`); danh sách chỉ hiện tên nhóm.
- Người đặt: hiện `full_name`, `null` thì hiện "—". Người đã bị khoá vẫn hiện tên (BE không trả cờ khoá).
- Chuẩn hoá response lịch ở lớp API, như các endpoint đã nối BE. Mock đổi theo cùng hình dạng.
- Lỗi: phân biệt bằng `error.code`, không bằng mã HTTP. Nhóm không hợp lệ (400) báo "Select at least one group."; mã khác báo "Couldn't save the schedule. Please try again.".

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới, và lý do |
|---|---|---|
| 2 Quyền và lối vào | `useReportAccess` (hook query mới trên API đã có), `PermissionRoute`, `ButtonPrimary`, `Link` | `ScheduleReportButton`: nút kèm lối, hiện theo `can_manage_schedules` |
| 3 Form | `BaseModal`, `HookFormSelectAntd`, `HookFormRadioGroup`, `HookFormWeekday`, `HookFormSwitch`, `InfoTooltip`, `ReportOptionSelect` (change #2) | `ScheduleFormModal`: ghép các wrapper có sẵn theo trường của PRD |
| 4 Danh sách | `Table`, `BaseActionCellV2`, `useConfirm` | `ScheduleListPage`: cấu hình cột riêng dựng trên `Table`; `StatusSwitch`: `<input>` thô có `eslint-disable` vì `HookFormSwitch` cần `control` (không màu cứng) |

Không màu cứng.

## Risks / Trade-offs

- [FE đang chạy trên mock với hình dạng lệch DTO của BE] → D5 đổi theo DTO thật; nối BE và kiểm trên môi trường có WP9.
- [`can_manage_schedules` và chặn route dùng hai nguồn khác nhau] → Cả hai cùng xuất phát từ bốn permission `_all`/`_branch`; Backend kiểm lại ở mọi API lịch.
- [Không có câu lỗi riêng cho xoá trong PRD] → Dùng câu lưu lỗi; hỏi PO (Open Questions).
- [Gửi email thật cần WP10 và môi trường có mail] → Kiểm đầu cuối gửi email (AC10.3, AC10.6) là phần của Backend. Frontend chỉ kiểm lịch được lưu đúng và nhật ký có dòng đặt, sửa, tắt, xoá.
- [Codekb `ops-fe` STALE] → Dẫn chiếu đã đọc lại trên `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Lịch gửi bắt đầu rỗng (PRD TR1). Phát hành khi WP9 đã lên; gửi thật cần WP10. Rollback là revert nhánh `ops-fe` của change. Lịch đã tạo vẫn nằm ở Backend, và tắt bằng API (PRD TR4).

## Open Questions

- Backend: chuỗi `error.code` cho `DashboardScheduleGroupInvalidException` (BE design mục 9, câu 23); cờ người đặt bị khoá (hiện chỉ trả `full_name`).
- PO: câu báo lỗi khi xoá lịch không được (mặc định dùng câu lưu lỗi).
- PO: câu báo khi BE từ chối nhóm (`400|650006`: nhóm đã lưu trữ, không tồn tại hoặc thuộc tổ chức khác). Hiện dùng "Select at least one group."; có thể gây hiểu nhầm, ví dụ "One or more groups can't receive reports.".
- BE/PO: nhật ký thao tác lưu `group_ids` (UUID) nên màn Audit log hiện id thay vì tên nhóm; `filter-options` liệt kê nhóm (ví dụ "Shopee") mà `POST /reports/schedules` từ chối.
- Design PIC: vị trí nút "Schedule report", lối "Scheduled reports", và có cần mục menu riêng không.
