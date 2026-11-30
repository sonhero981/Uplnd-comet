# Spec Delta

## Purpose

Lịch gửi báo cáo theo nhóm của UpLMS Ops: người có quyền xem một loại dashboard với phạm vi Entire company đặt, sửa, bật, tắt và xoá lịch gửi file Excel của loại đó cho quản lý của nhóm, và xem danh sách mọi lịch. Phần tạo file, chọn người nhận và gửi email thuộc Backend. Nguồn: PRD LMS-F003 v1.4, US10 (BR10.1 đến BR10.8), mục Vòng đời trạng thái.

## ADDED Requirements

### Requirement: Quyền đặt và quản lý lịch gửi
Nút "Schedule report", liên kết tới danh sách lịch gửi và màn danh sách lịch gửi SHALL chỉ dành cho người có quyền xem ít nhất một loại dashboard với phạm vi Entire company, hoặc là `superadmin`. Người chỉ có phạm vi My branches SHALL NOT thấy nút, và mở thẳng đường dẫn danh sách lịch gửi SHALL thấy trang không có quyền. Người xem chỉ thấy và chọn được lịch của các loại mình có phạm vi Entire company.

#### Scenario: Người chỉ có phạm vi nhánh
- **WHEN** người chỉ có `gr_view_organization_report_branch` mở Organization Report rồi mở thẳng đường dẫn danh sách lịch gửi
- **THEN** màn Organization Report không có nút "Schedule report" và đường dẫn danh sách lịch gửi hiện trang không có quyền

#### Scenario: Phạm vi toàn công ty ở một loại
- **WHEN** người có Organization Report phạm vi Entire company và Training Report phạm vi My branches mở danh sách lịch gửi
- **THEN** danh sách chỉ có lịch Organization Report và ô Dashboard type của form chỉ có Organization Report

### Requirement: Nút đặt lịch trên màn báo cáo
Tổng quan Organization Report và màn gộp mọi khoá của Training Report SHALL có nút "Schedule report" và liên kết "Scheduled reports" ở đầu màn khi người xem được phép quản lý lịch của loại đó. Bấm nút SHALL mở form đặt lịch với Dashboard type điền sẵn là loại đang xem.

#### Scenario: Mở form từ Training Report
- **WHEN** người có Training Report phạm vi Entire company bấm "Schedule report" ở màn gộp mọi khoá
- **THEN** form đặt lịch mở với Dashboard type là Training Report

### Requirement: Form đặt và sửa lịch gửi
Form SHALL có Dashboard type (bắt buộc, một giá trị), Groups (bắt buộc, chọn nhiều, hiện đường dẫn từ gốc, tìm theo tên, không liệt kê nhóm đã lưu trữ, có tooltip của PRD), Frequency (Weekly hoặc Monthly, mặc định Weekly), Send day và hộp Recipients chỉ đọc với câu của PRD. Form sửa SHALL có thêm công tắc Status với trạng thái hiện tại. Khi chưa chọn nhóm nào, nút "Save" SHALL mờ kèm tooltip "Select at least one group.".

#### Scenario: Chưa chọn nhóm
- **WHEN** người xem mở form đặt lịch và chưa chọn nhóm nào
- **THEN** nút "Save" mờ và trỏ vào nút thì hiện "Select at least one group."

#### Scenario: Hộp người nhận
- **WHEN** người xem mở form đặt lịch
- **THEN** hộp Recipients hiện "Recipients are each group's current managers on the send date. If a group has no manager, the report goes to the managers of the nearest parent group." và không sửa được

### Requirement: Ngày gửi theo nhịp
Với Weekly, Send day SHALL là một thứ từ Monday tới Sunday, mặc định Monday. Với Monthly, Send day SHALL là một ngày từ 1 tới 31, mặc định 1. Đổi Frequency SHALL đặt lại Send day về mặc định của nhịp mới. Chọn ngày 29, 30 hoặc 31 SHALL hiện ghi chú "In months without this day, the report is sent on the last day of the month.".

#### Scenario: Chọn ngày 31
- **WHEN** người xem chọn Monthly rồi chọn ngày 31
- **THEN** form hiện ghi chú về tháng không có ngày 31

#### Scenario: Đổi nhịp
- **WHEN** người xem đang chọn Weekly, Friday rồi đổi sang Monthly
- **THEN** Send day thành ngày 1

### Requirement: Lưu lịch gửi
Lưu form đặt lịch SHALL tạo lịch ở trạng thái On và đưa người xem tới danh sách lịch gửi có lịch đó. Lưu form sửa SHALL giữ trạng thái trừ khi người xem đổi công tắc Status. Lưu lỗi SHALL giữ nguyên form và báo "Couldn't save the schedule. Please try again.".

#### Scenario: Đặt lịch cho hai nhóm
- **WHEN** người có Organization Report phạm vi Entire company lưu lịch Weekly, Monday cho nhóm A và nhóm B
- **THEN** danh sách lịch gửi có lịch Organization Report với nhóm A, B, Weekly, Monday, trạng thái On

#### Scenario: Sửa và bật lại lịch
- **WHEN** người xem sửa một lịch đang Off sang Weekly, Tuesday, bật công tắc Status và lưu
- **THEN** lịch hiện Weekly, Tuesday, trạng thái On

#### Scenario: Lưu lỗi
- **WHEN** lần lưu lịch thất bại
- **THEN** form vẫn mở với các giá trị đã nhập và báo "Couldn't save the schedule. Please try again."

### Requirement: Danh sách lịch gửi
Màn danh sách SHALL liệt kê mọi lịch của các loại người xem được quản lý, kể cả lịch người khác đặt, với các cột Dashboard type, Groups, Frequency, Send day, Created by, Status, mỗi dòng có thao tác Edit và Delete. Nhóm đã lưu trữ SHALL hiện kèm "This group is archived and won't receive reports.". Người đặt đã bị khoá vẫn hiện tên. Không có lịch nào thì hiện câu rỗng.

#### Scenario: Lịch có nhóm đã lưu trữ
- **WHEN** một lịch có nhóm X đã bị lưu trữ
- **THEN** dòng của lịch hiện nhóm X kèm câu nhóm đã lưu trữ không nhận báo cáo

#### Scenario: Lịch của người đã bị khoá
- **WHEN** Lan đặt một lịch rồi tài khoản của Lan bị khoá và Hà có quyền mở danh sách
- **THEN** dòng của lịch vẫn hiện Created by là Lan và Hà sửa, tắt, xoá được lịch đó

### Requirement: Bật, tắt và xoá lịch gửi
Công tắc Status trên mỗi dòng SHALL đổi lịch giữa On và Off sau khi lưu thành công, không đổi trước; lưu lỗi SHALL trả công tắc về trạng thái cũ và báo "Couldn't save the schedule. Please try again.". Delete SHALL hỏi xác nhận "Delete this schedule? Group managers will no longer receive reports from it."; xác nhận thì lịch không còn trong danh sách.

#### Scenario: Tắt lịch
- **WHEN** người xem tắt công tắc của một lịch đang On
- **THEN** lịch chuyển sang Off sau khi lưu xong

#### Scenario: Xoá lịch
- **WHEN** người xem bấm Delete ở một lịch và xác nhận
- **THEN** lịch không còn trong danh sách

#### Scenario: Huỷ xoá
- **WHEN** người xem bấm Delete rồi huỷ hộp xác nhận
- **THEN** lịch vẫn trong danh sách với trạng thái cũ

### Requirement: Lịch gửi trên nguồn giả
Trong đợt này, lịch gửi SHALL lưu vào nguồn giả có cùng hình dạng với API lịch gửi của Backend, giữ được qua các lần chuyển màn trong phiên, và có sẵn lịch mẫu gồm lịch On, lịch Off, lịch có nhóm đã lưu trữ và lịch của người đã bị khoá. Nguồn giả SHALL cho thử được lưu lỗi.

#### Scenario: Lịch vừa lưu còn sau khi chuyển màn
- **WHEN** người kiểm thử lưu một lịch, mở Organization Report rồi quay lại danh sách lịch gửi
- **THEN** lịch vừa lưu vẫn có trong danh sách
