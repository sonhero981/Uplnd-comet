# Proposal: Khối Points và Activity theo thời gian của Organization Report

PRD: LMS-F003

## Why

L&D cần biết mức độ tham gia học của toàn công ty, từng nhóm và từng người trong một khoảng thời gian, và so với khoảng liền trước (PRD LMS-F003 v1.4, US21, mục tiêu O4). Các chỉ số tính theo lượt ghi danh của Organization Report không trả lời được câu này. Điểm và số Learning Activity hoàn thành mà Gamification (LMS-F001) ghi nhận thì trả lời được.

Đây là change #6 trong 7 change của LMS-F003 (batch `lms-f003-report-dashboard`), gồm Unit U15. Change dựng trên change #1 (Organization Report, Date range) và change #2 (bộ lọc Group, Person, xuất). Frontend gọi API thật của `lms-be`; Backend làm theo flow riêng (change `upbase-221101-report-dashboard`).

## What Changes

- **Khối Points và Activity ở tổng quan và chi tiết một nhóm của Organization Report:**
  - tiêu đề ghi khoảng đang áp, hoặc "All time" khi không lọc;
  - năm con số: Total Points, Total Activities, People with Points or Activities kèm tỷ lệ, Average Points per person, Average Activities per person. Mỗi số có tooltip cách tính và đơn vị;
  - khi có Date range, mỗi số kèm "Previous (<khoảng liền trước>): <số> · Change: <±%>";
  - không có bộ chọn kỳ riêng: khối dùng Date range chung của màn, áp vào thời điểm cộng điểm và hoàn thành Activity.
- **Phạm vi của khối:** theo nhóm đang mở và bộ lọc Group, Person; không theo Course, Course category, Class. Đổi ba bộ lọc đó không làm khối tải lại. Phần tính theo lượt bị lọc hết thì khối vẫn hiện số của nó.
- **Bảng theo nhóm của khối:**
  - Group, Points, Activities, People with Points or Activities, cộng dồn nhánh con;
  - tiêu đề ghi khoảng; sắp, phân trang; có ghi chú tổng có thể khác;
  - nhóm không có nhóm con thì không có bảng.
- **Danh sách người của khối:**
  - Full name, Group, Points, Activities, gồm cả người có 0; mặc định theo họ tên; sắp, phân trang;
  - bấm People with Points or Activities thì danh sách lọc tại chỗ chỉ còn người tạo nên con số đó;
  - bấm họ tên thì mở hồ sơ học tập.
- **Ghi chú theo PRD:**
  - cách tính theo khoảng hoặc mọi thời gian;
  - số có thể khác bảng xếp hạng Gamification;
  - khoảng chứa hôm nay;
  - Gamification tắt, Points tắt, khoảng trước khi bật, khoảng cắt ngang ngày bật lần đầu.
- **Xuất (chuyển sang change `dashboard-sis-report-export`, 2026-12-02, chờ Backend WP8):** danh sách người của khối có nút Export Excel. Khối được Backend đưa vào file xuất của tổng quan và chi tiết nhóm (change #2), theo đúng khoảng đang áp.

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/organization-activity`: khối Points và Activity theo thời gian của Organization Report: năm con số kèm khoảng liền trước, bảng theo nhóm, danh sách người, các ghi chú ngoại lệ của Gamification.

### Modified Capabilities

Không có spec chính nào trong `openspec/specs/`. Change này thêm một khối vào các màn của capability `organization-report` (change #1, đang mở), không sửa requirement của change #1. Bảng so sánh nhóm và danh sách người của change #1 không thêm cột Points, Activity (BR21.5).

## Ngoài phạm vi

- Huy hiệu, hạng, số khoá hoàn thành của Gamification; Points và Activity trong Training Report và trong file gửi theo lịch; chuỗi xu hướng nhiều kỳ (PRD US21, ngoài phạm vi).
- Mã Backend thuộc `lms-be`.

## Impact

- **`ops-fe`:**
  - `features/dashboard/src/report/organization/activity/`: khối, bảng theo nhóm, danh sách người, ghi chú;
  - gắn vào `OrgOverviewPage`, `OrgGroupPage` của change #1;
  - `DashboardReportAPI` và `libs/core` kiểu dữ liệu.
- **API dùng (WP5 của Backend, chưa có, DTO còn trống):** `GET /reports/organization/activity`, `/activity/groups`, `/activity/members`, cùng `export-data` với `ORG_ACTIVITY_MEMBERS`.
- **Phụ thuộc:**
  - change #1, #2 build xong; WP5 và WP8 của Backend;
  - Gamification (LMS-F001) đã chạy trên tenant (PRD TR2; câu hỏi mở 14 về dữ liệu Gamification chưa trả lời).
