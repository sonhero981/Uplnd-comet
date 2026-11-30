# Brainstorm summary: dashboard-sis-report-ui

## Đã chốt (người dùng)
- Một change duy nhất cho toàn bộ UI của PRD LMS-F003 v1.4, chỉ `ops-fe`, dữ liệu giả, chưa merge `staging`. Change Org (`dashboard-sis-organization-report-ui`) đã bỏ archive (revert `630fb07`) và gộp vào đây; ba bản nháp Training riêng đã bỏ.
- Phạm vi: Org (đã làm ở `c3ca17fe7`, task tick sẵn), Training U4, U13, U14, xuất Excel U5, lịch gửi U6, Points U15, form vai và nhật ký thao tác US2, dọn M5–M11.
- Đi sâu ở màn gộp Training theo PRD (mock không cần `course_id`); khối chỉ số lớp theo PRD/BE; có thẻ, menu Training và liên kết chéo.
- Giữ các quyết định của phần Org: DI `IDashboardReportAPI` + `VITE_REPORT_MOCK`, hợp đồng BE `date_from`/`date_to`, không stale/NOT_READY.
- Không đụng Jira trong change này.

## Kết quả builder check (đã xử lý)
- Sửa tham chiếu cũ (design mục 0.3–0.5), mâu thuẫn Test pass rate ở mục 7, chỗ đặt nút Export trong drawer (dòng "<ctx> · N rows"), câu về `ProcessingModal`, proposal thiếu 2 điểm lệch, phần kiểm của task 13.4, chuyển trang sau khi tạo lịch (24.3), liên kết sang chi tiết nhóm Org đặt nhóm trên path.
- Theo PRD BR0.11/FR8.3: người xem phạm vi nhánh không tính chính mình; mock Org đã làm chưa loại → thêm task 27.6.
- **Spec Patch (chờ duyệt cùng design):** `organization-report` "Liên kết sang Training Report" sửa từ "giữ bộ lọc ngày và Person" thành "giữ bộ lọc của màn nguồn theo BR8.2, gồm ngày ghi danh, trừ ô không áp ở màn đích".

## Còn mở (không chặn build)
Chữ `TODO(copy)`, dạng hiển thị do Design PIC chốt, câu hỏi mở 3, 9–14 của PRD, nhãn sidebar M10, vị trí mục Activity log và khối Dashboard trong form vai.
