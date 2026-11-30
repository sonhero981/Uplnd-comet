# uplnd/dashboard-sis/report-audit-log Specification

## Purpose
Cho vai quản trị hệ thống xem lại ai đã đổi quyền xem báo cáo, xuất dữ liệu hay thao tác với lịch gửi, qua một màn nhật ký thao tác chỉ đọc trên UpLMS Ops.

## Requirements

### Requirement: Chỉ vai quản trị hệ thống mở được nhật ký thao tác
Màn nhật ký thao tác SHALL chỉ mở được với người giữ vai quản trị hệ thống. Người khác, kể cả người có quyền xem báo cáo, mở đường dẫn của màn thì gặp trang không có quyền, và lối vào của màn không hiện với họ. Nguồn: BR0.20, AC2.5.

#### Scenario: Người có quyền báo cáo nhưng không phải quản trị hệ thống
- **WHEN** Lan có quyền xem Organization Report, không giữ vai quản trị hệ thống, mở đường dẫn của màn nhật ký thao tác
- **THEN** Lan gặp trang không có quyền

#### Scenario: Vai quản trị hệ thống mở màn
- **WHEN** người giữ vai quản trị hệ thống mở màn nhật ký thao tác
- **THEN** màn hiện bảng nhật ký

### Requirement: Bảng nhật ký thao tác
Màn nhật ký thao tác SHALL là bảng chỉ đọc với các cột Time, User, Action, Target, mới nhất ở trên, có phân trang. Time viết dd/mm/yyyy kèm giờ 24 giờ. User là người làm, hoặc "System" khi hệ thống làm. Không có lọc hay tìm kiếm. Nguồn: US2 bảng màn mới, BR0.20, BR0.28.

#### Scenario: Thứ tự và phân trang
- **WHEN** nhật ký có nhiều dòng hơn một trang và người giữ vai quản trị hệ thống mở màn
- **THEN** trang đầu có các dòng mới nhất, và chuyển trang thì ra các dòng cũ hơn

#### Scenario: Dòng do hệ thống làm
- **WHEN** một dòng nhật ký không có người làm
- **THEN** cột User của dòng đó là "System"

### Requirement: Nhãn tiếng Anh của Action
Cột Action SHALL hiện nhãn tiếng Anh theo bảng nhãn giao diện của PRD: Grant access, Revoke access, Change scope, Export file, Create schedule, Edit schedule, Turn off schedule, Turn on schedule, Delete schedule, Scheduled send. Nguồn: AC2.5, bảng Nhãn giao diện tiếng Anh.

#### Scenario: Dòng gán quyền
- **WHEN** admin vừa bật View Organization Report phạm vi Entire company cho vai L&D và lưu, rồi mở màn nhật ký thao tác
- **THEN** dòng mới nhất có Action là Grant access, User là admin đó, Target gồm vai L&D, Organization Report và Entire company

### Requirement: Target theo loại thao tác
Cột Target SHALL mô tả đối tượng theo BR0.20 từ dữ liệu hệ thống trả về: gán, gỡ, đổi phạm vi thì gồm vai, loại báo cáo và phạm vi; xuất file thì gồm màn, tab hoặc drawer đã xuất kèm bộ lọc; lịch gửi thì gồm loại báo cáo, các nhóm và nhịp gửi; gửi theo lịch thì gồm nhóm và người nhận. Nguồn: BR0.20, BR2.6.

#### Scenario: Dòng đổi phạm vi
- **WHEN** admin đổi phạm vi Organization Report của vai L&D từ Entire company sang My branches
- **THEN** màn nhật ký có dòng Action Change scope, Target ghi vai L&D, Organization Report và phạm vi mới My branches

### Requirement: Trạng thái rỗng và lỗi của nhật ký
Màn nhật ký thao tác SHALL hiện "No activity has been logged yet." khi chưa có dòng nào, và khi tải lỗi thì hiện "Couldn't load data. Please reload the page." kèm nút "Reload". Nguồn: US2 bảng màn mới, US1 bảng giao diện.

#### Scenario: Chưa có dòng nào
- **WHEN** người giữ vai quản trị hệ thống mở màn nhật ký khi tenant chưa có thao tác nào được ghi
- **THEN** màn hiện "No activity has been logged yet."
