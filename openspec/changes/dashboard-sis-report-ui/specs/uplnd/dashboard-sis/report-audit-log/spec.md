# Spec Delta

## Purpose

Màn nhật ký thao tác của Report & Dashboard trong UpLMS Ops: người giữ vai quản trị hệ thống xem lại các lần gán, gỡ, đổi phạm vi quyền xem báo cáo, xuất file, thao tác lịch gửi và lần gửi theo lịch. Màn chỉ đọc; ghi nhật ký và giữ dữ liệu ít nhất 12 tháng thuộc Backend. Nguồn: PRD LMS-F003 v1.4, US2 (BR2.6, AC2.5), BR0.20, BR9.3, BR10.6, BR0.28.

## ADDED Requirements

### Requirement: Quyền xem nhật ký thao tác
Màn nhật ký thao tác SHALL chỉ mở được với người giữ vai `superadmin`; người khác, kể cả người có quyền xem báo cáo, SHALL thấy trang không có quyền và màn SHALL NOT gọi dữ liệu nhật ký. Mục menu tới màn SHALL chỉ hiện với `superadmin`.

#### Scenario: Người có quyền báo cáo nhưng không phải quản trị
- **WHEN** Lan có `gr_view_organization_report_all` nhưng không giữ vai `superadmin` mở thẳng đường dẫn nhật ký thao tác
- **THEN** Lan thấy trang không có quyền và thanh bên không có mục Activity log

#### Scenario: Quản trị hệ thống mở màn
- **WHEN** người giữ vai `superadmin` bấm mục Activity log
- **THEN** màn nhật ký thao tác mở với bảng dữ liệu

### Requirement: Bảng nhật ký thao tác
Bảng SHALL có các cột Time, User, Action, Target, chỉ đọc, mới nhất ở trên, phân trang server, không có bộ lọc và ô tìm. Time SHALL hiện ngày giờ theo định dạng chung của báo cáo. User SHALL là họ tên người làm, hoặc "System" với lần gửi theo lịch.

#### Scenario: Thứ tự và phân trang
- **WHEN** nhật ký có nhiều dòng hơn một trang
- **THEN** dòng mới nhất ở đầu trang 1 và chuyển trang tải trang kế từ server

#### Scenario: Lần gửi theo lịch
- **WHEN** một dòng là lần gửi theo lịch
- **THEN** cột User hiện "System"

### Requirement: Nhãn việc làm
Cột Action SHALL hiện nhãn tiếng Anh theo bảng nhãn PRD cho mười việc: Grant access, Revoke access, Change scope, Export file, Create schedule, Edit schedule, Turn off schedule, Turn on schedule, Delete schedule, Scheduled send.

#### Scenario: Dòng gán quyền
- **WHEN** admin vừa bật View Organization Report Entire company cho vai L&D
- **THEN** dòng mới nhất có Action là Grant access

### Requirement: Đối tượng theo loại việc
Cột Target SHALL hiện: với gán, gỡ, đổi phạm vi là vai, loại dashboard và phạm vi; với xuất file là loại dashboard, màn, tab hoặc drawer và bộ lọc đã áp; với lịch gửi là loại dashboard, các nhóm và nhịp gửi; với lần gửi theo lịch là nhóm và người nhận. Target dài SHALL rút gọn, đủ nội dung trong tooltip.

#### Scenario: Dòng xuất file
- **WHEN** một dòng là lần xuất tab By test của khoá Kỹ năng bán hàng với Date range 01/10/2026 đến 31/10/2026
- **THEN** Target có Training Report, tên khoá, By test và khoảng ngày đó

#### Scenario: Dòng đổi phạm vi
- **WHEN** một dòng là lần đổi phạm vi Organization Report của vai L&D sang My branches
- **THEN** Target có vai L&D, Organization Report và My branches

### Requirement: Trạng thái rỗng và lỗi của nhật ký
Không có dòng nào thì bảng SHALL hiện "No activity has been logged yet.". Tải lỗi SHALL hiện câu lỗi kèm nút Reload chỉ tải lại bảng.

#### Scenario: Nhật ký rỗng
- **WHEN** tenant chưa có dòng nhật ký nào
- **THEN** bảng hiện "No activity has been logged yet."

### Requirement: Nhật ký trên nguồn giả
Khi bật dữ liệu giả, nhật ký SHALL có sẵn dòng mẫu của đủ mười việc trong 12 tháng gần nhất, và các thao tác trong phiên trên nguồn giả SHALL thêm dòng mới: lưu quyền báo cáo của vai, xuất file, đặt, sửa, tắt, bật, xoá lịch gửi.

#### Scenario: Xoá lịch rồi mở nhật ký
- **WHEN** người kiểm thử là `superadmin` xoá một lịch gửi rồi mở nhật ký thao tác
- **THEN** dòng đầu là Delete schedule với loại dashboard, các nhóm và nhịp gửi của lịch đó
