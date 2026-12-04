---
change: dashboard-sis-report-schedule
design-doc: openspec/changes/dashboard-sis-report-schedule/design.md
base-ref: bc3a5d9a2f79ad5ba3561378ae067b6b62d274e6
archived-with: 2026-12-02-dashboard-sis-report-schedule
---

# Lịch gửi báo cáo: nối giao diện với API WP9 thật Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Task completion is tracked in `tasks.md`, not here.

<!-- comet-task-authority: openspec/changes/dashboard-sis-report-schedule/tasks.md -->

**Goal:** Form, danh sách, công tắc và lối vào lịch gửi của `ops-fe` (đã dựng trên mock) chạy đúng với API WP9 thật của `lms-be`, đúng spec `report-schedule`.

**Architecture:** Giữ nguyên các màn. Đổi kiểu FE theo DTO của BE (`weekday`/`month_day`, bỏ `path` và `is_locked`), thêm bốn lời gọi lịch vào `DashboardReportBeAPI` và mapper BE → FE ở `dashboardReportNormalize.ts` (cùng kiểu các endpoint đã nối), rồi sửa điểm ở form và danh sách (lỗi theo `error.code`, người đặt `null`). Bản mock đổi theo cùng hình dạng để `VITE_REPORT_MOCK=true` vẫn chạy.

**Tech Stack:** `ops-fe` (Vite, React Router, antd qua wrapper `@ops/ui`, react-query, react-hook-form + zod), pnpm monorepo. Repo làm việc: `/Users/andrewngo/Documents/upbase-resource/ops-fe`, nhánh `feature/report-dashboard` (push thường, không force; pull trước mỗi nhóm; đã pull đến `c2aac63a7`).

**Spec:** `openspec/changes/dashboard-sis-report-schedule/design.md` (D1 đến D5), delta spec `specs/uplnd/dashboard-sis/report-schedule/spec.md`, tasks `tasks.md`.

## Global Constraints

- Đọc trước, theo thứ tự: `ops-fe/.claude/CLAUDE.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`, rồi `docs/codekb/ops-fe/{architecture,code-structure}.md` (đường dẫn tuyệt đối `/Users/andrewngo/Documents/upbase-resource/Uplnd-comet/docs/codekb/ops-fe/`; codekb đang STALE, chỉ là gợi ý).
- Tìm code bằng CodeGraph: `codegraph explore "<symbol>" -p /Users/andrewngo/Documents/upbase-resource/ops-fe`.
- Tìm component có sẵn trước khi viết UI; dùng wrapper `@ops/ui` trước `antd` thô; chỉ tạo component mới khi không có cái nào hợp, và ghi lý do vào ghi chú task; không màu cứng (hook design-system chặn).
- BE là nguồn sự thật cho tên trường: `git -C /Users/andrewngo/Documents/upbase-resource/lms-be show origin/feature/report-dashboard:libs/interface/src/lib/dto/dashboard/schedule/dashboard-schedule.dto.ts`; controller `apps/ops/src/dashboard/schedule/dashboard-schedule.controller.ts`; mã lỗi `libs/constants/src/lib/exceptions/exceptions.code.ts` (`DASHBOARD_SCHEDULE_NOT_FOUND` = `404|650005`, `DASHBOARD_SCHEDULE_GROUP_INVALID` = `400|650006`). Không sửa `lms-be`.
- Hình dạng BE: body tạo `{dashboard_type, group_ids, frequency, weekday?, month_day?}` (`weekday` 1 đến 7 khi `WEEKLY`, `month_day` 1 đến 31 khi `MONTHLY`); PATCH từng phần, có `status` (`ACTIVE`/`INACTIVE`), đổi ngày gửi thì gửi kèm `frequency`; mục danh sách `{id, dashboard_type, frequency, weekday|null, month_day|null, status, groups[{id,name,is_archived}], created_by{id, full_name|null}, created_at, updated_at}`; `GET` trả `{data: [...], meta}` phân trang; `DELETE` trả `Success()` không có dữ liệu.
- Người đặt: hiện `full_name`, `null` thì hiện "—". Không còn cờ khoá; bỏ dòng "Account locked".
- Nhóm không hợp lệ (`400|650006`) báo "Select at least one group."; mọi lỗi ghi khác báo "Couldn't save the schedule. Please try again.", giữ form; lỗi xoá giữ câu của `L.deleteError`.
- Không cập nhật lạc quan: công tắc, sửa, xoá chỉ đổi trên màn sau khi API trả thành công (đã có, không được làm mất).
- Không đụng code của change #1 đến #6 ngoài chỗ gắn nút và tên trường chung bắt buộc.
- Văn bản hiển thị bằng tiếng Anh theo PRD (BR0.28); nhãn đặt trong `features/dashboard/src/report/constants/labels.schedule.ts`, không hard-code.
- Kiểm trước khi báo xong: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system. Lệnh đầy đủ `typecheck:ops-fe`, `lint:design-system`, `build:ops-fe` chỉ ở task 5.2.

## Review Focus

- `created_by.full_name` là `null` (người đặt đã bị xoá hoặc không có chi tiết): cột Created by hiện "—", không crash, không hiện chữ "null" (task 4.1).
- Lịch có nhóm đã lưu trữ: sửa lịch giữ nguyên nhóm đó nếu người sửa không bỏ; nhãn nhóm chưa có `path` (BE không trả) vẫn hiện tên (task 3.1, 4.1).
- Đổi Frequency rồi lưu: body chỉ có đúng một trong `weekday` hoặc `month_day`, cùng `frequency`; công tắc chỉ gửi `{status}` (task 1.2, 3.2, 4.2).
- Lỗi `400|650006`, lỗi 403, 404, 500 khi tạo, sửa, bật tắt, xoá: không toast đôi (interceptor chung đã tắt), form giữ giá trị, công tắc trả về trạng thái cũ (task 3.2, 4.2).
- Người chỉ có My branches mở `/operation-dashboard/schedules`: `PageAccessDenied`, không có request `/reports/schedules` (task 2.2).

---

### Task 1 (tasks 1.1 đến 1.3): Kiểu, mapper và API thật
<!-- comet-task-ref:c212e4a9-a900-4040-9bcd-d6b031c86150 -->
<!-- comet-task-ref:e78fa528-2ad4-4cbc-add9-da32463e5b47 -->
<!-- comet-task-ref:bf53be2b-6b9e-41f0-adca-18ba6cf3df94 -->

**Files:**
- Modify: `libs/core/src/types/dashboard/schedule.ts`
- Modify: `apps/ops-fe/src/apis/dashboard-report/DashboardReportBeAPI.ts` (thêm kiểu BE và bốn method lịch), `dashboardReportNormalize.ts` (mapper), `DashboardReportAPI.ts` (dòng 143-161: đổi bốn method lịch sang `Be` + mapper)
- Modify: `apps/ops-fe/src/apis/dashboard-report/DashboardReportScheduleMock.ts`, `features/dashboard/src/report/mock/schedule/store.ts` (đổi theo kiểu mới)
- Test: ops-fe không có runner cho lớp API; kiểm bằng typecheck và mock trên trình duyệt, ghi rõ trong ghi chú task.

**Interfaces:**
- Produces (`@ops/core`):
  - `IReportScheduleGroup { id: string; name: string; is_archived: boolean }`
  - `IReportSchedule { id; dashboard_type; groups: IReportScheduleGroup[]; frequency; weekday: number | null; month_day: number | null; status; created_by: { id: string; full_name: string | null }; created_at: string }`
  - `IReportScheduleBody { dashboard_type; group_ids: string[]; frequency; weekday?: number; month_day?: number; status? }`
  - giữ `DashboardScheduleFrequency`, `DashboardScheduleStatus` (đúng giá trị BE).
- Produces (API): `toSchedule(item: BeSchedule): IReportSchedule`, `toSchedulePage(body: IBeList<BeSchedule>): IResponse<IReportPage<IReportSchedule>>` ở `dashboardReportNormalize.ts`; `DashboardReportAPI.getSchedules/createSchedule/updateSchedule/deleteSchedule` giữ chữ ký của `IDashboardReportAPI` (`libs/core/src/types/dashboard/api.ts:216-222`).
- Consumes: `toPage`, `wrap` của `dashboardReportNormalize.ts`; `REQ`, `compact` của `dashboardReportRequest.ts`.

- [ ] **Step 1: Sửa `schedule.ts`.** Đổi kiểu theo khối Interfaces; xoá `TODO(be-contract)` ở đầu `IReportSchedule`. So từng giá trị enum và từng trường với DTO BE (lệnh `git show` ở Global Constraints); ghi kết quả so vào ghi chú task.
- [ ] **Step 2: Thêm kiểu BE và bốn method vào `DashboardReportBeAPI`.** `getSchedules(params: IReportPageQuery): Promise<IBeList<BeSchedule>>` (`reports/schedules`, `params`), `createSchedule(data)`, `updateSchedule(id, data)` (PATCH), `deleteSchedule(id)`, đều kèm `...REQ`. Chuyển logic `fetcher` từ `DashboardReportAPI` sang đây.
- [ ] **Step 3: Viết `toSchedule` và `toSchedulePage`.** `toSchedule` chép `weekday`, `month_day`, `groups[{id,name,is_archived}]`, `created_by{id, full_name}` (giữ `null`). `toSchedulePage` dùng `toPage`. Mutation trả `wrap` của một `toSchedule`; `deleteSchedule` trả `IResponse<null>`.
- [ ] **Step 4: Đổi bốn method của `DashboardReportAPI`** sang `Be.…().then(toSchedulePage | toSchedule)`; cập nhật chú thích đầu file nếu đếm endpoint. Bản mock `ScheduleMock` và `store.ts` đổi sang `weekday`/`month_day`, bỏ `path` và `is_locked`, giữ nguyên bốn lịch mẫu (một lịch `created_by.full_name: null` để thử ô "—"). `scheduleUpdateActions` và `logScheduleAction` so và ghi theo `weekday`/`month_day`.
- [ ] **Step 5: Kiểm.** `pnpm --dir ../ops-fe` typecheck giới hạn trong `libs/core` và `apps/ops-fe/src/apis/dashboard-report`; `lint:changed`; `grep -rn "TODO(be-contract)" libs/core/src/types/dashboard/schedule.ts` rỗng. Lỗi type ở `features/dashboard` do đổi kiểu được sửa ở task 3, 4 (ghi lại trong ghi chú task).
- [ ] **Step 6: Commit** (trong `ops-fe`): `feat(dashboard): schedule types and API follow lms-be DTO`.

### Task 2 (tasks 2.1, 2.2): Quyền và lối vào
<!-- comet-task-ref:46f895f9-bd79-44f4-863f-05266e50b816 -->
<!-- comet-task-ref:d095762d-6975-42ed-9f72-edb7723f906c -->

Phần lớn là kiểm; code đã có (`ScheduleShellActions.tsx`, `ReportShell.tsx:56`, `routes.tsx:64-89`, hook `useReportAccess` ở `report/hooks/useReportQueries`).

- 2.1 Đọc `ScheduleShellActions` và hook `useReportAccess` (`report/hooks/useReportQueries`): nút và lối chỉ hiện khi `can_manage_schedules` của loại đang xem; hook phải tải lại ở lần mở màn (design D1, BR2.4: `staleTime: 0` hoặc tương đương). Sửa nếu `staleTime` làm quyền cũ còn hiệu lực. Kiểm với `VITE_REPORT_MOCK=false`: tài khoản Entire company thấy nút ở Organization Report và Training Report (màn gộp), tài khoản chỉ My branches không thấy (AC10.2).
- 2.2 Đọc `routes.tsx` và `SCHEDULE_ROUTES`: route `/operation-dashboard/schedules` bọc `PermissionRoute` với hai key `gr_view_organization_report_all`, `gr_view_training_report_all`. Kiểm bằng DevTools: tài khoản chỉ My branches mở đường dẫn gặp `PageAccessDenied`, không có request `/reports/schedules`. Sửa nếu khác.

### Task 3 (tasks 3.1, 3.2): Form lịch gửi
<!-- comet-task-ref:8c295507-8df5-4bdb-8870-40f2feb82487 -->
<!-- comet-task-ref:d9e4b2f6-136a-4d6a-b2d7-1b589cce0bc1 -->

**Files:** `features/dashboard/src/report/schedule/{ScheduleFormModal.tsx,scheduleSchema.ts}`, `report/constants/labels.schedule.ts`.

**Interfaces:**
- Produces: `toScheduleBody(v: ScheduleFormValues, editing: boolean): IReportScheduleBody` tách `send_day` của form thành `weekday` (khi `WEEKLY`) hoặc `month_day` (khi `MONTHLY`), kèm `frequency`; form tạo không gửi `status`.
- Consumes: kiểu mới từ task 1.

- [ ] **Step 1 (3.1): Sửa `scheduleSchema.ts` và `valuesOf` của `ScheduleFormModal`.** `toScheduleBody` theo khối Interfaces; `valuesOf` lấy `send_day = schedule.weekday ?? schedule.month_day` (mặc định `DEFAULT_SEND_DAY[frequency]`). Bỏ `g.path` trong `labels.current` cho nhóm của lịch (kiểu không còn `path`): nhãn nhóm đã chọn lấy `g.name`, nhóm lấy từ `filter-options` giữ `o.path || o.name`.
- [ ] **Step 2 (3.1): Rà form theo design D3:** Dashboard type chỉ các loại `can_manage_schedules`; Groups chọn nhiều, ô tìm, tooltip; Frequency radio, mặc định Weekly; đổi Frequency đặt Send day về Monday hoặc 1; chọn 29 đến 31 ở Monthly hiện ghi chú; Recipients chỉ đọc; Status chỉ ở form sửa; nút Lưu mờ khi chưa chọn nhóm. Chỉ sửa chỗ lệch spec, không viết lại.
- [ ] **Step 3 (3.2): Báo lỗi theo `error.code`.** Trong `onSave`, `catch (error)`: mã `400|650006` thì `toast.error(L.form.selectGroup)`, mọi mã khác `toast.error(L.saveError)`; giữ form và giá trị. Tìm cách đọc `code` từ lỗi `fetcher` trong code có sẵn (`mockHttpError` của mock cho thấy hình dạng; `ops-fe:libs/service/src/request.ts`); không tự đoán hình dạng.
- [ ] **Step 4 (3.2): Kiểm.** Typecheck giới hạn `features/dashboard`; trên mock (`VITE_REPORT_MOCK=true`, `?__mock_schedule=save_error`) tạo, sửa, lỗi lưu giữ form; trên BE thật (task 5.1) tạo lịch Weekly và Monthly, xem request trong DevTools chỉ có đúng một trong `weekday`/`month_day`. Ghi kết quả.
- [ ] **Step 5: Commit:** `feat(dashboard): schedule form sends weekday or month_day, group error by code`.

### Task 4 (tasks 4.1 đến 4.3): Danh sách, công tắc, nhật ký
<!-- comet-task-ref:7a0d5bbf-6910-4770-8e67-ac9a67575d30 -->
<!-- comet-task-ref:eca90343-59a5-4fb8-8cbf-bd3dc7baf3ed -->
<!-- comet-task-ref:eca4ce0a-f54a-4232-8340-eb6546996869 -->

**Files:** `features/dashboard/src/report/schedule/{scheduleColumns.tsx,ScheduleListPage.tsx,StatusSwitch.tsx}`, `report/constants/labels.schedule.ts`.

**Interfaces:**
- Produces: `sendDayText(s: Pick<IReportSchedule, 'frequency' | 'weekday' | 'month_day'>): string` (`WEEKLY` → `WEEKDAY_LABELS[weekday - 1]`, `MONTHLY` → `L.list.monthDay(month_day)`; thiếu giá trị → "—"); `createdByText(v: IReportSchedule['created_by']): string` (`full_name ?? "—"`).

- [ ] **Step 1 (4.1): Sửa `scheduleColumns.tsx`.** `sendDayText` theo khối Interfaces; cột Created by hiện `createdByText`, bỏ dòng `is_locked`; xoá `L.list.locked` nếu không còn dùng. Cột Groups liệt kê tên, nhóm lưu trữ kèm `L.list.archived` (đã có).
- [ ] **Step 2 (4.1): Rà `ScheduleListPage`:** `Table` sáu cột, phân trang server (`page_index`, `page_size`), trạng thái rỗng, lỗi 403 hiện trạng thái không quyền (xem `ReportBlock`). Chỉ sửa chỗ lệch.
- [ ] **Step 3 (4.2): Rà công tắc và Delete.** Công tắc gọi `updateSchedule(id, {status})`, khoá trong lúc chờ, lỗi giữ trạng thái cũ và báo `L.saveError`; Delete qua `useConfirm` với câu của PRD, một lệnh xoá cho hai lần bấm (`deleting` ref, giữ nguyên), lỗi báo `L.deleteError`. Chỉ sửa chỗ lệch spec.
- [ ] **Step 4 (4.3): Kiểm nhật ký.** Trên BE thật, sau tạo, sửa, tắt, bật, xoá, màn Audit log (`/operation-dashboard/audit-log`) có dòng `SCHEDULE_CREATE|UPDATE|DISABLE|ENABLE|DELETE` với nhãn đúng (`features/dashboard/src/constants/auditLabels.ts`). Nếu BE ghi `field_change_logs` khác tên action mà FE chưa có nhãn, ghi vào ghi chú task và báo, không tự đổi `lms-be`.
- [ ] **Step 5: Kiểm.** Typecheck giới hạn `features/dashboard`; `lint:changed`; trên mock: lịch `full_name: null` hiện "—", lịch có nhóm lưu trữ có ghi chú, chặn request trong DevTools thấy công tắc trả về. Commit: `fix(dashboard): schedule list shows weekday or month_day and null creator`.

### Task 5 (tasks 5.1, 5.2): Kiểm tích hợp
<!-- comet-task-ref:9bfcf63d-3512-4207-9776-f2bae593cf95 -->
<!-- comet-task-ref:c013f5d0-b705-48dd-b222-4a749a7753b6 -->

- 5.1 Với `VITE_REPORT_MOCK=false` trên môi trường có `lms-be` WP9: đi hết AC10.1, AC10.2, AC10.4, AC10.5, AC10.6 (phần màn) với một tài khoản Entire company, một tài khoản chỉ My branches và một tài khoản có cả hai vai; chụp màn hình cho PO, Design PIC. Nếu không có môi trường BE hoặc tài khoản, nói rõ phần nào chưa kiểm được và kiểm phần còn lại trên mock; không báo "đã kiểm" cho phần chưa chạy. Ghi vào báo cáo verify rằng AC10.3 và phần email, file của AC10.6 thuộc Backend WP10.
- 5.2 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới so với lỗi có sẵn, không màu cứng, không import `antd` thô trong danh sách cấm. Push thường lên `origin/feature/report-dashboard` (không force) sau khi pull.

### Task 6 (tasks 6.1, 6.2): Sửa theo review cuối
<!-- comet-task-ref:c3f2a4f2-cc02-4ca2-9a10-c3940c18d653 -->
<!-- comet-task-ref:db3034ee-5ac1-41c7-9030-c3685e9fb7c8 -->

Nguồn: báo cáo của reviewer độc lập ở Verify (findings 1, 2, 3, 5). Làm ở `ops-fe`, trên nhánh `feature/report-dashboard`.

**Files:** `features/dashboard/src/report/schedule/{ScheduleListPage.tsx,ScheduleFormModal.tsx,scheduleSchema.ts}`, `features/dashboard/src/report/constants/labels.schedule.ts`, `features/dashboard/src/report/mock/schedule/store.ts`, `apps/ops-fe/src/apis/dashboard-report/DashboardReportScheduleMock.ts`.

- 6.1 `ScheduleListPage.tsx` (~dòng 66): toast lỗi xoá dùng `L.saveError`; bỏ `L.deleteError` khỏi `labels.schedule.ts` nếu không còn dùng. `ScheduleFormModal.tsx` (~dòng 37, 147): sửa comment của `GROUP_REQUIRED_CODE` cho đúng nghĩa BE (`DASHBOARD_SCHEDULE_GROUP_INVALID` = nhóm lưu trữ, không tồn tại hoặc thuộc tổ chức khác; danh sách rỗng bị chặn từ trước bởi zod và nút Save mờ); giữ nguyên câu báo "Select at least one group." (design D5, câu cho nhóm không hợp lệ đang chờ PO).
- 6.2 `scheduleSchema.ts`: xoá export `scheduleSchema` (không ai import, kiểu sai); giữ `body` private cho `scheduleFormSchema`. Mock: `checkGroups` trong `DashboardReportScheduleMock.ts` trả 422 (không phải `400|650006`) khi `group_ids` rỗng; `sendDayOf` trong `mock/schedule/store.ts` từ chối (lỗi 400) khi có `frequency` mà thiếu ngày gửi tương ứng, như `ValidateIf` của BE.
- Kiểm: eslint `--max-warnings=0` trên file đã sửa; typecheck giới hạn `features/dashboard/src/report` không có lỗi mới; `grep -rn "deleteError\|scheduleSchema\b" features/dashboard/src` không còn tham chiếu thừa. Commit: `fix(dashboard): schedule review fixes (delete error message, group-invalid comment, dead export, mock parity)`.
