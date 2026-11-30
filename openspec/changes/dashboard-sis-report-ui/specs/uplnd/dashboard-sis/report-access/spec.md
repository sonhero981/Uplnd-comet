# Spec Delta

## Purpose

Phần quyền xem báo cáo trên form vai có sẵn của UpLMS Ops: admin bật View Organization Report, View Training Report cho một vai và chọn phạm vi dữ liệu Entire company hoặc My branches; form ghi ra đúng một trong hai permission `_all`, `_branch` của mỗi loại. Phần có sẵn của form giữ nguyên. Nguồn: PRD LMS-F003 v1.4, US2 (BR2.2, BR2.7, AC2.1, AC2.6), BR0.11, BR0.28.

## ADDED Requirements

### Requirement: Hai quyền báo cáo trên form vai
Form thêm và sửa vai SHALL có một khối Dashboard với hai hàng View Organization Report và View Training Report, mỗi hàng một công tắc, mặc định tắt khi tạo vai. Bốn permission `gr_view_*_report_all|branch` SHALL NOT hiện thành ô chọn thô trong các nhóm quyền khác. Các nhóm quyền có sẵn, cách lưu và quyền mở form SHALL giữ nguyên.

#### Scenario: Mở form tạo vai
- **WHEN** admin có quyền quản lý phân quyền mở form tạo vai
- **THEN** khối Dashboard có hai hàng ở trạng thái tắt, không có ô chọn thô nào mang bốn permission báo cáo, và các nhóm quyền có sẵn hiện như trước

#### Scenario: Không có quyền quản lý phân quyền
- **WHEN** người không có quyền sửa vai mở màn phân quyền
- **THEN** người đó không mở được form vai như hiện nay và không bật được hai quyền báo cáo

### Requirement: Phạm vi dữ liệu bắt buộc
Khi một hàng bật, form SHALL hiện ô Data scope chọn một giữa Entire company và My branches, không chọn sẵn, kèm tooltip của PRD; hàng tắt SHALL ẩn ô đó. Còn hàng bật chưa chọn phạm vi thì nút Save SHALL mờ kèm tooltip "Select a data scope for this permission." và form SHALL NOT gửi yêu cầu lưu.

#### Scenario: Bật quyền chưa chọn phạm vi
- **WHEN** admin bật View Organization Report và chưa chọn Data scope
- **THEN** nút Save mờ và trỏ vào nút thì hiện "Select a data scope for this permission."

#### Scenario: Tắt quyền
- **WHEN** admin tắt một hàng đang có phạm vi
- **THEN** ô Data scope của hàng đó ẩn và hàng đó không chặn nút Save

### Requirement: Ghi quyền theo phạm vi
Lưu form SHALL gửi trong danh sách permission của vai đúng một key cho mỗi hàng bật: `_all` với Entire company, `_branch` với My branches; hàng tắt SHALL không gửi key nào của loại đó. Mở form sửa SHALL dựng lại hai hàng từ permission của vai; vai có cả `_all` và `_branch` của một loại SHALL hiện Entire company.

#### Scenario: Gán một loại kèm phạm vi
- **WHEN** admin bật View Organization Report cho vai L&D, chọn Entire company và lưu
- **THEN** yêu cầu lưu vai có `gr_view_organization_report_all`, không có key nào khác của hai loại báo cáo, và các permission khác của vai không đổi

#### Scenario: Đổi phạm vi và gỡ quyền
- **WHEN** vai L&D đang có Organization Report Entire company và Training Report My branches; admin đổi Organization Report sang My branches, tắt Training Report và lưu
- **THEN** yêu cầu lưu chỉ còn `gr_view_organization_report_branch` trong bốn key báo cáo

### Requirement: Vai quản trị hệ thống
Với vai `superadmin`, khối Dashboard SHALL hiện cả hai hàng bật với Entire company ở trạng thái khoá, không sửa được, và lưu vai SHALL NOT gửi permission báo cáo nào.

#### Scenario: Sửa vai quản trị hệ thống
- **WHEN** admin mở form sửa vai `superadmin`
- **THEN** hai hàng hiện bật, Entire company, không đổi được, và yêu cầu lưu không có key báo cáo nào

### Requirement: Lỗi khi lưu quyền báo cáo
Khi lưu vai thất bại, form SHALL giữ nguyên mọi lựa chọn và báo lỗi theo cách form vai đang báo.

#### Scenario: Backend từ chối hai phạm vi của một loại
- **WHEN** yêu cầu lưu bị từ chối với lỗi xung đột phạm vi
- **THEN** form vẫn mở với các lựa chọn đã chọn và hiện thông báo lỗi

### Requirement: Quyền báo cáo của vai trên nguồn giả
Khi bật dữ liệu giả, quyền báo cáo của vai SHALL lưu vào nguồn giả theo mã vai thay vì gửi lên API vai, giữ được qua các lần mở form trong phiên, và mỗi lần lưu SHALL thêm dòng Grant access, Revoke access hoặc Change scope vào nhật ký thao tác giả.

#### Scenario: Lưu rồi mở lại form
- **WHEN** người kiểm thử bật Training Report My branches cho một vai, lưu, rồi mở lại form sửa vai đó
- **THEN** hàng Training Report hiện bật với My branches và nhật ký thao tác có dòng Grant access của vai đó
