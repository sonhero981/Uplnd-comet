# Báo cáo verify: dashboard-sis-report-schedule

Change #7 của LMS-F003 (lịch gửi báo cáo theo nhóm, US10). Mã `ops-fe`, nhánh `feature/report-dashboard`, commit cuối `15141becf` (chưa push). BE `lms-be` nhánh `origin/feature/report-dashboard` (WP9). Ngày 2026-12-02.

## Tóm tắt

| Chiều | Kết quả |
|---|---|
| Hoàn thành | 14/14 task (nhóm 1 đến 5 theo plan, nhóm 6 là sửa theo review cuối) |
| Đúng spec | 8/8 requirement có code; 13/13 scenario có code, trong đó 1 lệch nhẹ (xem WARNING 1) |
| Nhất quán design | D1 đến D5 đúng; các ngoại lệ đã ghi vào `design.md` |
| Review độc lập | 1 vòng (Opus): 0 CRITICAL, 2 IMPORTANT (đã sửa ở 15141becf), 4 WARNING, 3 SUGGESTION |

## Bằng chứng

| Kiểm | Kết quả |
|---|---|
| `pnpm lint:design-system` (ops-fe) | 0 lỗi, 535 cảnh báo có sẵn, không có cảnh báo nào ở `features/dashboard` |
| `pnpm build:ops-fe` | exit 0 (trước sửa review). Chạy lại làm lệnh của guard verify, kết quả ở dưới |
| `pnpm typecheck:ops-fe` (toàn repo) | exit 2, 1126 lỗi ở các feature khác (và 11 lỗi chart cũ ở `features/dashboard`, gồm `OrgOverview`, `IProgressOfStudentInClass`); không có lỗi nào ở file lịch gửi, tầng API hay kiểu; chưa đo baseline trước thay đổi |
| `tsc` thu hẹp theo thư mục đã sửa | 0 lỗi ở các file đã sửa (lần cuối sau 15141becf: chỉ còn lỗi `OrgOverview` có sẵn) |
| ESLint `--max-warnings=0` và husky lint-staged | 5 commit đều qua hook, không bỏ qua |
| API với `lms-be` local, 5 tài khoản | `access`, danh sách (16 lịch, 2 trang), tạo/sửa/bật tắt/xoá, 403 và 404 đúng; mã lỗi nằm ở `response.data.error.code` |
| Trình duyệt, `localhost:3000`, BE local | AC10.1, 10.2, 10.4, 10.5, 10.6 và các case 1 đến 9, 11 đến 17 đạt (xem bảng dưới) |

Kết quả trình duyệt (tài khoản `rpt_all`, `rpt_branch`, `rpt_mixed`, `rpt_super`):
- Có nút "Schedule report" và link "Scheduled reports" ở Organization và Training Report cho `rpt_all`; không có cho `rpt_branch`; `rpt_mixed` chỉ có ở Organization.
- `rpt_branch` mở `/operation-dashboard/schedules`: "You do not have access to this page", không có request `/reports/schedules`.
- `rpt_mixed`: danh sách chỉ 8 lịch Organization, ô Dashboard type chỉ có Organization.
- Tạo Weekly: body `weekday: 3`, không có `month_day` và `status`, lịch mới On. Tạo Monthly: body `month_day: 31`, có ghi chú ngày cuối tháng.
- Sửa Weekly sang Monthly: Send day về 1; PATCH có `frequency` và `month_day`, giữ `status`. Sửa lịch có nhóm lưu trữ: PATCH 200, nhóm lưu trữ được giữ.
- Công tắc lịch của người khác: PATCH chỉ `{status}`, đổi sau khi API trả về. Lỗi giả lập (404): công tắc giữ trạng thái cũ, toast "Couldn't save the schedule. Please try again.".
- Xoá có hộp xác nhận đúng câu PRD; bấm OK hai lần chỉ một `DELETE`; xoá cả lịch do người đã bị khoá đặt.
- Danh sách: đủ sáu cột, người đặt `null` hiện "—", nhóm lưu trữ có ghi chú, phân trang 2 trang.
- Nhóm "Shopee" (BE từ chối): form giữ nguyên và báo "Select at least one group.".
- Audit log (superadmin): có đủ Create, Edit, Turn on, Turn off, Delete schedule; nhóm hiện UUID (xem phát hiện ngoài phạm vi).

## Độ phủ spec (`report-schedule`)

| Requirement | Scenario | Kết quả |
|---|---|---|
| Ai đặt và quản lý được lịch gửi | Người chỉ có phạm vi nhánh; Mở danh sách bằng đường dẫn | Đạt (trình duyệt) |
| Nút đặt lịch ở màn đầu | Mở form từ Training Report | Đạt |
| Các trường của form | Dòng người nhận; đổi Monthly (1 đến 31, mặc định 1); ngày 29 đến 31 | Đạt; ngày 29 đến 31 là ghi chú inline (WARNING 1) |
| Tạo lịch | Hai nhóm thì lịch mới ở On; chưa chọn nhóm thì Save mờ | Đạt |
| Danh sách lịch gửi | Nhóm đã lưu trữ; người đặt đã bị khoá | Đạt (người đặt `null` hiện "—", người bị khoá hiện tên) |
| Bật, tắt công tắc | Tắt lịch của người khác, chỉ đổi sau khi lưu; lỗi thì trả về | Đạt |
| Sửa và bật lại | Sửa, bật lại qua form | Đạt |
| Xoá lịch | Xoá có xác nhận | Đạt |

## Review độc lập và xử lý

IMPORTANT, đã sửa ở `15141becf`:
1. Lỗi xoá dùng câu riêng `deleteError`, lệch D4: đổi sang `saveError`, xoá nhãn thừa.
2. Comment và nghĩa của `400|650006` sai (BE dùng cho nhóm lưu trữ, không tồn tại hoặc thuộc tổ chức khác): sửa comment, giữ câu "Select at least one group." theo D5, ghi câu hỏi chờ PO vào `design.md`.

WARNING:
1. **Ngày 29 đến 31 hiện ghi chú inline, spec ghi tooltip.** Chữ đúng PRD, vị trí khác. Cần bạn xác nhận chấp nhận hay đổi sang `InfoTooltip`. Chưa sửa.
2. Export chết `scheduleSchema` và kiểu sai: đã xoá.
3. Mock `sendDayOf` khác BE khi thiếu ngày gửi: đã sửa theo `ValidateIf` của BE; mock trả 422 cho danh sách nhóm rỗng.
4. Nhãn nhóm đã chọn ở form sửa có thể chỉ có tên, không có `path` (BE không trả `path`): ghi vào `design.md`.
5. `StatusSwitch` dùng `<input>` thô có `eslint-disable`; `useConfirm` thay `ConfirmModal`; `HookFormSelectAntd` thay `HookFormWeekday`: ghi vào `design.md`.

SUGGESTION, chưa làm:
- Xoá dòng cuối ở trang N lớn hơn 1 thì refetch trang rỗng; tạo lịch khi đang ở trang lớn hơn 1 thì lịch mới không hiện (nằm ở trang 1).
- `refetchOnMount: 'always'` kèm `refetchOnWindowFocus` mặc định làm gọi `access` mỗi lần focus.
- Kiểu target của audit vẫn tên `send_day` (đã nhất quán, đổi cùng việc sửa tên nhóm ở change #1).

## Chưa chạy và ngoài phạm vi

Chưa chạy: phân trang và tìm trong ô Groups (case 10), đổi quyền ở màn role rồi mở lại màn (case 18), ảnh chụp màn hình cho PO và Design PIC. AC10.3 và phần email, file của AC10.6 thuộc Backend WP10 (gửi thật).

Phát hiện ngoài phạm vi, cần BE/PO:
- Nhật ký thao tác lưu `group_ids` (UUID), nên màn Audit log hiện id thay vì tên nhóm (change #1).
- Nhóm "Shopee" có trong `filter-options` nhưng `POST /reports/schedules` từ chối (`400|650006`).
- Câu báo cho nhóm không hợp lệ (đang dùng "Select at least one group.") và câu báo lỗi xoá cần PO chốt.
- Client Keycloak `ops-frontend` ban đầu thiếu `http://localhost:3000` trong Web origins (đã sửa ở môi trường local khi kiểm).

## Sai lệch được chấp nhận

Không có sai lệch nào được chấp nhận ngầm. Mục WARNING 1 chờ quyết định của bạn.
