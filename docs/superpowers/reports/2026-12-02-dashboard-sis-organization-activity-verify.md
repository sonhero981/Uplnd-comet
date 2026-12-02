# Báo cáo verify: dashboard-sis-organization-activity

Ngày: 2026-12-02. Change: khối Points và Activity theo thời gian của Organization Report (US21, Unit U15). Mã ở `ops-fe`, nhánh `feature/report-dashboard`, đã đẩy tới commit `c0091c251`. Xuất Excel của khối đã chuyển sang change `dashboard-sis-report-export` (tasks 1.6, 1.7).

## Kết luận

Không còn lỗi CRITICAL hay IMPORTANT. Có các mục **chưa kiểm được** (`not-run`) ghi ở dưới, trong đó chính là kiểm kiểu TypeScript đầy đủ và AC21 trên tenant thật có Gamification.

## Hoàn thành

- 10/10 task trong `tasks.md` đã tick. Hai task xuất Excel chuyển sang change `dashboard-sis-report-export` cùng yêu cầu spec "Xuất danh sách người của khối".
- Hiện trạng khác bản mở change: Backend WP5 đã có và giao diện khối đã có sẵn ở `ops-fe`; việc của change là đưa phần có sẵn khớp spec và hợp đồng Backend thật (ghi ở `design.md`, phần Context).

## Review độc lập

Một reviewer độc lập đọc các commit `1c39cafa1` đến `7a2368f22` và các commit giao diện sau đó, đối chiếu spec và hợp đồng `lms-be` (`dashboard-activity.types.ts`, DTO truy vấn, service). Không có CRITICAL hay IMPORTANT. Hai cảnh báo nhỏ, đã sửa ở `9c648868a`:

1. Câu "Gamification wasn't enabled during this date range" hiện cả khi xem All time (Backend bật `not_enabled_in_range` khi tenant chưa từng bật Gamification): nay chỉ hiện khi có khoảng ngày.
2. Ô People with Points or Activities hiện "No data of employees in scope" khi Backend trả `active_user_rate = null`: nay bỏ dòng phụ.

Reviewer cũng ghi một lệch không thuộc yêu cầu: câu ghi chú dưới bảng nhóm luôn hiện, không dựa vào cờ `may_differ_from_total` của Backend; spec chỉ đòi "có ghi chú" nên đạt.

## Bằng chứng đã chạy

| Kiểm | Kết quả |
|---|---|
| `lint:changed` | sạch ở từng commit |
| Hook design-system | sạch |
| `pnpm build:ops-fe` với `VITE_REPORT_MOCK=false` | thành công (2m32s); không có chuỗi seed mock trong bản build |
| Trình duyệt, `VITE_REPORT_MOCK=true` (Organization Report) | khối hiện đúng: tiêu đề khoảng ngày, Previous/Change với `+5.7%` và `−11.1%` (dấu trừ thật), hai câu ghi chú, bảng nhóm có tiêu đề khoảng ngày; bấm People with Points or Activities bật `act_only=1`, bấm lại thì bỏ |
| Đẩy lên nhánh | push thường lên `origin/feature/report-dashboard` |

## Lệch có chủ ý so với nhánh UI `origin/feat/ui-report-dashboard`

Các tệp activity giống hệt nhánh UI, chỉ khác ở: dấu trừ U+2212 (spec), hai điều kiện ghi chú (Backend quyết `first_enabled_on`, spec), tiêu đề khoảng ngày của bảng nhóm (spec và prototype), bấm lại ô số người để bỏ lọc (spec). Giữ hai tab "By group" / "People" với tham số URL `act_view`, `act_only` thay vì hai bảng cùng hiện, chờ Design PIC xác nhận (ghi ở `design.md`).

## Chưa kiểm được (`not-run`)

- **Kiểm kiểu TypeScript đầy đủ (`pnpm typecheck:ops-fe`)**: hook `typecheck-guard` của máy kill lượt chạy qua Claude; cần người dùng chạy ở terminal riêng.
- **AC21.1 đến AC21.6 trên tenant có Gamification** với tài khoản Entire company và My branches: chưa có môi trường.
- **Đối chiếu response Backend thật** cho `date_range`, `previous_range` và các cờ: mới đối chiếu bằng đọc mã `lms-be`.
- **Câu hỏi mở 14 của PRD** (dữ liệu Gamification có đủ để tính theo khoảng bất kỳ): chưa có số thật để so với Gamification.

## Việc để lại

- Xuất danh sách người của khối và kiểm file xuất của tổng quan, chi tiết nhóm có phần Points và Activity: change `dashboard-sis-report-export`, tasks 1.6 và 1.7 (chờ Backend WP8).
- Hỏi Backend: vị trí `range`, `previous_range` trong response `activity` và việc `export-data` nhận `only_active`.
