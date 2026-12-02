---
change: dashboard-sis-organization-activity
design-doc: openspec/changes/dashboard-sis-organization-activity/design.md
base-ref: bc3a5d9a2f79ad5ba3561378ae067b6b62d274e6
archived-with: 2026-12-02-dashboard-sis-organization-activity
---

# Khối Points và Activity của Organization Report: kế hoạch thực hiện

> **Cho agent thực hiện:** dùng `superpowers:subagent-driven-development`. Danh sách task và trạng thái hoàn thành nằm ở `tasks.md`; file này chỉ mô tả phạm vi, thứ tự, ràng buộc và cách kiểm. Không thêm checkbox thứ hai.

<!-- comet-task-authority: openspec/changes/dashboard-sis-organization-activity/tasks.md -->

**Mục tiêu:** đưa khối Points và Activity (US21) đã có sẵn ở `ops-fe` khớp spec `organization-activity` và hợp đồng Backend WP5 thật. Không dựng mới: các tệp `ActivityBlock`, `ActivityCompare`, `ActivityGroupTable`, `ActivityPeopleTable` đã có và đã gắn vào `OrgOverviewPage`, `OrgGroupPage`.

**Công nghệ:** React 18, react-query v3, antd 5 qua `@ops/ui`, pnpm monorepo.

**Spec và design:** `openspec/changes/dashboard-sis-organization-activity/{design.md,specs/}`. Bảng lệch FE và Backend nằm ở phần Context của `design.md`.

## Nhánh và nguồn UI (yêu cầu của người giao việc)

- **Chỉ làm và đẩy trên `feature/report-dashboard` của `ops-fe`** (`E:\Upbase-comet\ops-fe`). Kéo `origin/feature/report-dashboard` về trước khi bắt đầu một nhóm task; đẩy bằng push thường, không force. Không đẩy vào `feat/report-filter-export` (đóng băng) hay `main`, `staging`.
- **UI tham chiếu: nhánh `origin/feat/ui-report-dashboard`** (commit `5163b8148`) và prototype `E:\Upbase-comet\Uplnd-comet\docs\prototype\report-dashboard\index-color.html`. Trước mỗi task, so tệp hiện có với tệp cùng đường dẫn trên nhánh UI (`git show origin/feat/ui-report-dashboard:<đường dẫn>`); chỉ lệch khi spec hoặc hợp đồng Backend đòi, và ghi lý do vào ghi chú task. Prototype thắng nhánh UI; PRD thắng prototype; màu trong prototype chỉ là gợi ý, mã dùng token của ops-fe.
- **Hợp đồng Backend:** `lms-be` `origin/feature/report-dashboard`: `libs/modules/src/lib/dashboard/activity/dashboard-activity.types.ts`, `libs/interface/src/lib/dto/dashboard/activity/dashboard-activity-query.dto.ts`, `apps/ops/src/dashboard/organization-activity/dashboard-organization-activity.service.ts` (đọc bằng `git show`, không đổi nhánh của `lms-be`).
- Mọi agent vào `ops-fe` đọc trước, theo thứ tự: `.claude/CLAUDE.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`, rồi `E:\Upbase-comet\Uplnd-comet\docs\codekb\ops-fe\architecture.md` và `code-structure.md` (codekb `STALE`, chỉ là gợi ý). Tìm bằng CodeGraph (`codegraph explore "<symbol>" -p E:\Upbase-comet\ops-fe`) trước khi viết UI; dùng wrapper `@ops/ui` trước `antd` thô; không màu cứng; chỉ tạo component mới khi không có cái nào hợp và ghi lý do vào ghi chú task.

## Ràng buộc chung

- Chữ trên màn bằng tiếng Anh từ `report/constants/labels.activity.ts` và `labels.ts`. Mỗi tệp dưới 300 dòng. URL là nguồn thật của trạng thái tab và lọc (`act_view`, `act_only`, ghi bằng replace).
- Khối chỉ theo `date_from`, `date_to`, `group_ids`, `user_ids` và `group_id`; đổi Course, Course category, Class không đổi khoá query và không tải lại khối.
- Phần trăm tăng giảm do Backend tính; Frontend chỉ định dạng.
- **Lệnh kiểm kiểu bị cấm trong phiên làm việc này:** không chạy lệnh có chữ `tsc` hay `typecheck` (hook của máy kill lượt kiểm kiểu đang chạy). Bằng chứng kiểm kiểu ghi `not-run` trừ khi người dùng tự chạy ở terminal riêng. Kiểm bằng `pnpm --dir E:\Upbase-comet\ops-fe lint:changed`, hook design-system, `build:ops-fe` ở mốc cuối, và trình duyệt với `VITE_REPORT_MOCK=true`.

## Trọng tâm review

- `sort_by` gửi lên phải nằm trong danh sách Backend: bảng nhóm `name|points|activities|active_users`, danh sách người `full_name|points|activities`; `active_people` hiện bị 422.
- `metrics` có thể `null` (người xem không có phạm vi); `average_*` và `active_user_rate` có thể `null`; `first_enabled_on` và `previous_not_enabled_in_range` có thể vắng.
- Ba endpoint phải đi qua `DashboardReportBeAPI` và lớp chuẩn hoá, không còn `fetcher` thẳng ở `DashboardReportAPI`.

---

## Thứ tự và phụ thuộc

1. **Nhóm 1 (1.1 đến 1.3):** kiểu, nối API qua lớp chuẩn hoá, dữ liệu giả. Làm trước, các nhóm sau dựa vào.
2. **Nhóm 2 (2.1 đến 2.3):** khối, năm con số, ghi chú. Phụ thuộc nhóm 1.
3. **Nhóm 3 (3.1 đến 3.3):** bảng theo nhóm, danh sách người. Phụ thuộc nhóm 1.
4. **Nhóm 4 (4.1):** kiểm tích hợp. Xuất Excel (gắn `ExportButton` vào danh sách người và kiểm file xuất) đã chuyển sang change `dashboard-sis-report-export` vì chờ Backend WP8; 4.1 cần môi trường có Gamification cho phần tenant thật.

## Task 1: Kiểu và API (nhóm 1)

<!-- comet-task-ref:e5e0d008-0b87-4638-8300-5f5d2dcbe4b4 --> 1.1 sửa kiểu `activity.ts` theo `dashboard-activity.types.ts`.
<!-- comet-task-ref:ab3d276f-5dc9-4a65-8412-ad70dcefb3e1 --> 1.2 ba endpoint qua `DashboardReportBeAPI` và chuẩn hoá, dịch tên cột sắp xếp.
<!-- comet-task-ref:698a835e-566c-4b55-9bde-b3ddced34755 --> 1.3 dữ liệu giả có đủ cờ và trường tuỳ chọn như Backend.

**Files:** `libs/core/src/types/dashboard/activity.ts`, `apps/ops-fe/src/apis/dashboard-report/{DashboardReportBeAPI,dashboardReportNormalize,DashboardReportAPI}.ts`, `apps/ops-fe/src/apis/report/reportModelToBe.ts` (nếu mock phải dựng lại hình Backend), `features/dashboard/src/report/mock/`.
**Produces:** mô hình màn hình `IOrgActivity`, `IOrgActivityGroupRow`, `IOrgActivityMemberRow` mà nhóm 2 và 3 dùng; không đổi tên trường mà `ActivityBlock` đang dùng trừ khi cần, ánh xạ ở lớp chuẩn hoá.
**Kiểm:** đối chiếu từng trường với DTO Backend; không còn `fetcher` thẳng cho ba endpoint; chế độ giả và thật cho cùng hình dạng; lint của tệp đã sửa sạch.

## Task 2: Khối và năm con số (nhóm 2)

<!-- comet-task-ref:a040509b-cf7b-499d-8a09-d66095e0d3a2 --> 2.1 năm chỉ số, `formatPercent` có dấu, `ActivityMetricTile` / dòng so sánh.
<!-- comet-task-ref:fdc4d245-4ad8-4ffb-bdc4-866fd36cfbbf --> 2.2 `ActivityBlock`: tiêu đề khoảng hoặc "All time", ba query, boundary riêng, gắn vào hai màn.
<!-- comet-task-ref:53f3a93c-3183-459e-a517-718e951a2c71 --> 2.3 ghi chú cách tính và ghi chú ngoại lệ theo cờ.

**Files:** `report/activity/{ActivityBlock,ActivityCompare}.tsx`, `report/constants/{metrics,labels.activity}.ts`, `report/utils/format.ts`, `report/hooks/useActivityQueries.ts`, `report/organization/{OrgOverviewPage,OrgGroupPage}.tsx`.
**Việc:** tệp đã có; so với spec từng yêu cầu và với nhánh UI, sửa chỗ lệch (ví dụ tên trường sau 1.1, dấu "−" của phần trăm âm theo spec, khi `metrics` null thì không vẽ số).
**Kiểm (trình duyệt, mock):** "+66.7%", "−50.0%", "No data"; đổi Course, Course category, Class không gửi lại request `activity*`, đổi Group hoặc Date range thì có; từng câu ghi chú hiện đúng theo cờ.

## Task 3: Bảng theo nhóm và danh sách người (nhóm 3)

<!-- comet-task-ref:6e047e8d-bf81-41d2-b63b-778d82df5f83 --> 3.1 `ActivityGroupTable`: bốn cột, sắp và phân trang ở server, ghi chú tổng, ẩn khi nhóm không có nhóm con.
<!-- comet-task-ref:c9da2bbd-ef2b-425a-ba6a-76432e4a3231 --> 3.2 `ActivityPeopleTable`: bốn cột, gồm người có 0, `ProfileLink`, lọc `act_only=1` kèm nhãn và nút bỏ lọc.
<!-- comet-task-ref:6877544b-d2b9-4717-bd7a-1d61e4a9fffb --> 3.3 bảng so sánh nhóm và danh sách người của Organization Report không có cột Points, Activities.

**Files:** `report/activity/{ActivityGroupTable,ActivityPeopleTable}.tsx`, `report/organization/{GroupCompareTable,MembersTable}.tsx` (chỉ đọc để kiểm 3.3).
**Kiểm:** sắp theo từng cột không bị 422; hai tab không đụng tham số URL của bảng Organization Report; số dòng sau khi lọc bằng con số People with Points or Activities.

## Task 4: Kiểm tích hợp (nhóm 4)

<!-- comet-task-ref:3524c73b-496b-49d6-aa85-cdbe12f6fe4a --> 4.1 đi hết AC21.1 đến AC21.6, lint và build.

**Việc:** chạy `lint:design-system`, `build:ops-fe` và duyệt AC21 trong chế độ giả; AC trên tenant thật ghi `not-run`. Xuất Excel của khối (gắn `ExportButton` vào danh sách người, kiểm file xuất của tổng quan và chi tiết nhóm có phần Points và Activity) đã chuyển sang change `dashboard-sis-report-export`, tasks 1.6 và 1.7.
