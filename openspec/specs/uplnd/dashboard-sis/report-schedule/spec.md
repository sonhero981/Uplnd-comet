# uplnd/dashboard-sis/report-schedule Specification

## Purpose

Cho người có phạm vi Entire company của một loại báo cáo đặt và quản lý lịch gửi báo cáo Excel của từng nhóm tới quản lý hiện tại của nhóm theo nhịp tuần hoặc tháng, trên UpLMS Ops.

## Requirements

### Requirement: Ai đặt và quản lý được lịch gửi
Nút "Schedule report", lối "Scheduled reports" và danh sách lịch gửi SHALL chỉ có với người có quyền xem loại báo cáo đó với phạm vi Entire company. Người chỉ có phạm vi My branches không thấy nút, không thấy lối và mở đường dẫn danh sách lịch gửi thì gặp trang không có quyền. Nguồn: BR10.1, BR10.7, AC10.2.

#### Scenario: Người chỉ có phạm vi nhánh
- **WHEN** Minh chỉ có Organization Report với phạm vi My branches mở Organization Report
- **THEN** màn không có nút "Schedule report" và không có lối "Scheduled reports"

#### Scenario: Mở danh sách bằng đường dẫn
- **WHEN** Minh mở đường dẫn của danh sách lịch gửi
- **THEN** Minh gặp trang không có quyền

### Requirement: Nút đặt lịch ở màn đầu
Màn tổng quan của Organization Report và màn gộp mọi khoá của Training Report SHALL có nút "Schedule report" mở form đặt lịch, với loại báo cáo đang xem điền sẵn. Nguồn: US10 luồng chính, bảng giao diện.

#### Scenario: Mở form từ Training Report
- **WHEN** Lan có Training Report phạm vi Entire company bấm "Schedule report" ở màn gộp mọi khoá
- **THEN** form đặt lịch mở với Dashboard type là Training Report

### Requirement: Các trường của form lịch gửi
Form đặt và sửa lịch SHALL có các trường sau.
- Dashboard type: bắt buộc, chỉ liệt kê loại người xem có phạm vi Entire company.
- Groups: chọn nhiều, ít nhất một, hiện đường dẫn đầy đủ, có ô tìm, không có nhóm đã lưu trữ, kèm tooltip theo PRD.
- Frequency: Weekly hoặc Monthly, mặc định Weekly.
- Send day: Monday đến Sunday (mặc định Monday) hoặc ngày 1 đến 31 (mặc định 1).
- Recipients: dòng chỉ đọc theo câu của PRD.

Nguồn: US10 bảng giao diện, BR10.2, BR10.3.

#### Scenario: Dòng người nhận
- **WHEN** người xem mở form đặt lịch
- **THEN** form có dòng chỉ đọc "Recipients are each group's current managers on the send date. If a group has no manager, the report goes to the managers of the nearest parent group."

#### Scenario: Đổi sang Monthly
- **WHEN** người xem chọn Frequency là Monthly
- **THEN** Send day đổi thành ô chọn ngày 1 đến 31 với mặc định là 1

#### Scenario: Chọn ngày 31
- **WHEN** người xem chọn Send day là 31 với Frequency Monthly
- **THEN** cạnh ô hiện tooltip "In months without this day, the report is sent on the last day of the month."

### Requirement: Validate và lưu lịch
Nút lưu SHALL mờ khi chưa chọn nhóm nào. Hệ thống từ chối vì thiếu nhóm thì form báo "Select at least one group.". Lưu lỗi vì lý do khác thì form giữ nguyên và báo "Couldn't save the schedule. Please try again.". Lưu được thì lịch mới ở trạng thái On và hiện trong danh sách. Nguồn: US10 bảng giao diện, BR10.1, AC10.1.

#### Scenario: Đặt lịch cho hai nhóm
- **WHEN** Lan chọn Organization Report, nhóm A và nhóm B, Weekly, Monday rồi lưu
- **THEN** danh sách lịch gửi có lịch mới ở trạng thái On với nhóm A, B

#### Scenario: Chưa chọn nhóm
- **WHEN** form chưa có nhóm nào
- **THEN** nút lưu mờ

### Requirement: Danh sách lịch gửi
Danh sách lịch gửi SHALL liệt kê mọi lịch của các loại người xem có phạm vi Entire company, không chỉ lịch mình đặt, với các cột Dashboard type, Groups, Frequency, Send day, Created by, Status, có phân trang. Nhóm đã lưu trữ trong lịch có dòng "This group is archived and won't receive reports.". Người đặt đã bị khoá vẫn hiện tên. Nguồn: BR10.6, US10 bảng giao diện.

#### Scenario: Nhóm đã lưu trữ
- **WHEN** một lịch có nhóm X đã lưu trữ
- **THEN** dòng của lịch hiện nhóm X kèm câu ghi chú trên

### Requirement: Bật, tắt lịch ngay trên danh sách
Cột Status SHALL là công tắc On/Off. Đổi công tắc gọi hệ thống, và chỉ đổi trên màn khi hệ thống lưu được; lỗi thì công tắc về trạng thái cũ và báo "Couldn't save the schedule. Please try again.". Nguồn: BR10.6, BR10.7, AC10.4.

#### Scenario: Tắt lịch của người khác
- **WHEN** Hà có phạm vi Entire company tắt lịch đang On do Lan đặt
- **THEN** sau khi hệ thống lưu được, lịch hiện Off

#### Scenario: Lưu lỗi
- **WHEN** hệ thống trả lỗi khi Hà tắt một lịch
- **THEN** công tắc về On và màn báo lỗi

### Requirement: Sửa lịch
Thao tác Edit SHALL mở form sửa với giá trị hiện tại và thêm công tắc Status mặc định là trạng thái hiện tại. Sửa các trường khác không đổi trạng thái, trừ khi người sửa đổi công tắc. Nguồn: BR10.6, AC10.6.

#### Scenario: Sửa và bật lại
- **WHEN** Hà sửa lịch đang Off sang Weekly Tuesday, chuyển Status sang On và lưu
- **THEN** danh sách hiện lịch với Weekly, Tuesday và trạng thái On

### Requirement: Xoá lịch có xác nhận
Thao tác Delete SHALL hỏi xác nhận "Delete this schedule? Group managers will no longer receive reports from it."; xác nhận và hệ thống xoá được thì lịch không còn trong danh sách. Nguồn: BR10.6, AC10.5.

#### Scenario: Xoá lịch của người đã nghỉ việc
- **WHEN** Hà xoá và xác nhận lịch do Lan đặt, Lan đã bị khoá
- **THEN** lịch không còn trong danh sách
