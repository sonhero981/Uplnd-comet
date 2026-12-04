# Proposal: Lịch gửi báo cáo theo nhóm

PRD: LMS-F003

## Why

L&D phải nhớ xuất tay báo cáo của từng nhóm đúng ngày chốt kỳ, và phải tự theo dõi ai đang là quản lý của nhóm để gửi. Lịch gửi để báo cáo Excel của mỗi nhóm tự đến tay quản lý hiện tại của nhóm theo nhịp tuần hoặc tháng (PRD LMS-F003 v1.4, US10, ưu tiên Should).

Đây là change #7, change cuối trong 7 change của LMS-F003 (batch `lms-f003-report-dashboard`), gồm Unit U6. Frontend chỉ làm phần đặt và quản lý lịch. Tạo file, tìm người nhận và gửi email là việc của Backend (WP9 API lịch, WP10 job gửi), làm theo flow riêng của `lms-be` (change `upbase-221101-report-dashboard`).

## What Changes

- **Nút "Schedule report"** ở màn đầu của Organization Report (tổng quan) và Training Report (màn gộp mọi khoá). Nút chỉ hiện khi người xem có quyền loại báo cáo đó với phạm vi Entire company. Kèm một lối "Scheduled reports" mở danh sách lịch.
- **Form đặt và sửa lịch** (modal):
  - Dashboard type: chỉ các loại người xem có phạm vi Entire company, mặc định là loại đang xem.
  - Groups: chọn nhiều, ít nhất một, có đường dẫn đầy đủ và ô tìm, không có nhóm đã lưu trữ, kèm tooltip.
  - Frequency: Weekly hoặc Monthly, mặc định Weekly.
  - Send day: Monday đến Sunday, hoặc ngày 1 đến 31; chọn 29 đến 31 thì có tooltip.
  - Recipients: dòng chỉ đọc.
  - Status: công tắc On/Off, chỉ có ở form sửa.
  - Nút lưu mờ khi chưa chọn nhóm. Lưu lỗi thì giữ form và báo lỗi theo PRD.
- **Danh sách lịch gửi** (route riêng):
  - các cột Dashboard type, Groups, Frequency, Send day, Created by, Status;
  - Status là công tắc On/Off ngay trên dòng; mỗi dòng có Edit và Delete, Delete hỏi xác nhận;
  - nhóm đã lưu trữ có ghi chú; người đặt đã bị khoá vẫn hiện tên;
  - chỉ liệt kê lịch của các loại người xem có phạm vi Entire company.
- **Chặn quyền:** người chỉ có phạm vi My branches không thấy nút, không thấy lối và không mở được danh sách lịch bằng đường dẫn. Bật, tắt, sửa, xoá không cập nhật lạc quan: gọi API xong mới đổi trên màn, lỗi thì trả về trạng thái cũ.
- **Nhãn tiếng Anh theo PRD** (BR0.28). Email và file gửi theo lịch bằng tiếng Việt là phần của Backend.

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/report-schedule`: đặt, sửa, bật, tắt, xoá lịch gửi báo cáo theo nhóm cho quản lý nhóm, và danh sách lịch gửi, chỉ cho người có phạm vi Entire company của loại báo cáo.

### Modified Capabilities

Không có spec chính nào trong `openspec/specs/`. Change này thêm nút và lối vào màn đầu của `organization-report` (change #1) và `training-report` (change #3), cả hai đang mở, không sửa requirement của chúng.

## Ngoài phạm vi

- Tạo file, xác định người nhận, gửi email, chống gửi trùng, ghi nhật ký gửi: Backend WP10.
- Chọn người nhận bằng tay, gửi ra email ngoài hệ thống, nhịp hằng ngày hay hằng quý, chọn giờ gửi (PRD US10, ngoài phạm vi).
- Mã Backend thuộc `lms-be`.

## Impact

- **`ops-fe`:**
  - `features/dashboard/src/report/schedule/`: nút, form, danh sách;
  - route mới;
  - gắn nút vào `OrgOverviewPage` (change #1) và `TrainingOverviewPage` (change #3);
  - `DashboardReportAPI` và `libs/core` kiểu dữ liệu.
- **API dùng:**
  - `GET /reports/access` (đã có), để đọc `can_manage_schedules`;
  - `GET /reports/filter-options` (đã có), để chọn nhóm;
  - `GET`, `POST /reports/schedules` và `PATCH`, `DELETE /reports/schedules/:id` của WP9, chưa có.
- **Phụ thuộc:** change #1 và #3 build xong; WP9, WP10 của Backend.
