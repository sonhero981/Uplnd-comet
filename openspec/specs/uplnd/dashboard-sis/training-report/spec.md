# uplnd/dashboard-sis/training-report Specification

## Purpose

Training Report trên UpLMS Ops: L&D và quản lý xem tình hình học theo chiều đào tạo, từ số gộp và danh sách mọi khoá trong phạm vi, xuống một khoá trên mọi lớp theo lớp và theo nhóm, tới từng học viên của một lớp với kết quả bài kiểm tra.

## Requirements

### Requirement: Lối vào Training Report
Training Report SHALL có route riêng, chỉ người có quyền View Training Report mở được; người không có quyền mở đường dẫn thì gặp trang không có quyền. Thẻ Training Report ở màn Dashboard mở màn gộp mọi khoá. Menu Dashboard có mục con Training Report khi người xem có quyền này. Nguồn: BR2.3, US22.

#### Scenario: Mở bằng thẻ
- **WHEN** người có quyền Training Report bấm thẻ Training Report ở màn Dashboard
- **THEN** màn gộp mọi khoá mở ra

#### Scenario: Không có quyền
- **WHEN** người chỉ có quyền Organization Report mở đường dẫn của Training Report
- **THEN** người đó gặp trang không có quyền và không thấy số liệu nào

### Requirement: Khối chỉ số gộp mọi khoá
Màn gộp mọi khoá SHALL có khối chỉ số tính trên lượt khớp của mọi khoá đang lọc: Courses, Classes, Learners, Assigned enrollments, Not started, In progress, Completed, Overdue, Behind schedule, Enrollment completion rate, Average progress. Mỗi chỉ số có tooltip cách tính và đơn vị (khoá, lớp, người không trùng hoặc lượt ghi danh). Các số của khối này không bấm đi sâu. Nguồn: BR22.1, AC22.1.

#### Scenario: Mở màn gộp
- **WHEN** hệ thống trả Courses 2, Classes 3, Learners 8, Assigned enrollments 10 và bốn trạng thái 2, 3, 4, 1
- **THEN** khối chỉ số hiện các giá trị đó, tooltip của Learners ghi "Unit: unique people" và của Assigned enrollments ghi "Unit: enrollments"

### Requirement: Bảng theo nhóm của màn gộp
Màn gộp mọi khoá SHALL có bảng theo nhóm với các cột Group, Enrollments, Not started, In progress, Completed, Overdue, Behind schedule, Enrollment completion rate, Average progress, đếm theo lượt của mọi khoá đang lọc, mặc định theo tên nhóm, có ghi chú dưới bảng "A learner taking several courses is counted once per enrollment; a learner in several groups is counted in each group.". Nguồn: BR22.2, AC22.2.

#### Scenario: Ghi chú dưới bảng
- **WHEN** bảng theo nhóm có ít nhất một dòng
- **THEN** dưới bảng hiện câu ghi chú trên

### Requirement: Danh sách khoá
Màn gộp mọi khoá SHALL có danh sách khoá có lượt khớp trong phạm vi, với các cột Course, Course category, Classes, Learners, Overdue, Behind schedule, Learner completion rate, Average progress. Danh sách mặc định theo tên khoá, sắp được theo từng cột, có phân trang và ghi chú "A learner taking several courses appears under each course, so the Learners column total may exceed the Learners figure above.". Bấm tên khoá thì mở màn một khoá. Nguồn: BR22.3, AC22.3.

#### Scenario: Sắp để tìm khoá có vấn đề
- **WHEN** người xem bấm tiêu đề cột Learner completion rate
- **THEN** hệ thống sắp lại danh sách theo cột đó, và bấm lần nữa thì đảo chiều

#### Scenario: Khoá chưa giao ai
- **WHEN** khoá K3 không có lượt nào trong phạm vi
- **THEN** danh sách không có dòng K3

### Requirement: Ô tìm theo tên khoá chỉ thu hẹp danh sách
Ô tìm "Search by course name" SHALL chỉ thu hẹp danh sách khoá, không đổi khối chỉ số gộp và bảng theo nhóm. Bộ lọc Course và Course category thì thu hẹp cả ba khối. Nguồn: BR22.4, AC22.4.

#### Scenario: Gõ tên khoá
- **WHEN** người xem gõ "K2" vào ô tìm
- **THEN** danh sách chỉ còn khoá khớp tên, còn Courses ở khối chỉ số giữ nguyên

#### Scenario: Lọc danh mục
- **WHEN** người xem chọn Course category Bán hàng
- **THEN** khối chỉ số, bảng theo nhóm và danh sách khoá đều tải lại theo danh mục đó

### Requirement: Khối chỉ số của một khoá
Màn một khoá SHALL có khối chỉ số của khoá trên mọi lớp: Classes, Groups with assigned learners, Assigned learners, Not started, In progress, Completed, Overdue, Learner completion rate, Average progress, Learners behind schedule. Khối này cố định ở trên các tab. Nguồn: BR6.2, AC6.2.

#### Scenario: Mở một khoá
- **WHEN** người xem bấm khoá K ở danh sách khoá và hệ thống trả Classes 3, Assigned learners 10, Learner completion rate 30.0
- **THEN** màn một khoá hiện khối chỉ số với các giá trị đó, tỷ lệ là "30.0%"

### Requirement: Các tab của màn một khoá
Màn một khoá SHALL có các tab By class (mặc định) và By group dưới khối chỉ số. Tab đang mở nằm trên đường dẫn. Đổi tab không chuyển trang, không tải lại khối chỉ số và giữ mọi bộ lọc. Quay lại từ chi tiết lớp thì về đúng tab đã rời. Nguồn: BR6.5, AC6.1.

#### Scenario: Đổi tab
- **WHEN** người xem đang ở tab By class với Date range tháng 10/2026 và bấm tab By group
- **THEN** màn không chuyển trang, khối chỉ số không tải lại và Date range vẫn áp

#### Scenario: Quay lại từ chi tiết lớp
- **WHEN** người xem mở chi tiết lớp L1 từ tab By class rồi bấm Back
- **THEN** màn một khoá mở lại ở tab By class

### Requirement: Bảng theo lớp
Tab By class SHALL là bảng với các cột Class, Learners, Not started, In progress, Completed, Overdue, Behind schedule, Learner completion rate, Average progress, mặc định theo tên lớp, có phân trang. Bấm tên lớp thì mở chi tiết lớp. Nguồn: BR6.3, AC6.3.

#### Scenario: Bấm tên lớp
- **WHEN** người xem bấm L1 trong bảng theo lớp
- **THEN** màn chi tiết lớp L1 mở ra, giữ bộ lọc đang áp

### Requirement: Bảng theo nhóm của một khoá
Tab By group SHALL là bảng với các cột Group, Learners, Not started, In progress, Completed, Overdue, Behind schedule, Learner completion rate, Average progress, mặc định theo tên nhóm, có ghi chú dưới bảng "A learner in several groups is counted in each group, so row totals may exceed the course figures.". Nguồn: BR6.4, AC6.4.

#### Scenario: Người ở hai nhóm
- **WHEN** bảng theo nhóm có ít nhất một dòng
- **THEN** dưới bảng hiện câu ghi chú trên

### Requirement: Đi sâu trong Training Report
Bấm số Not started, In progress, Completed, Overdue hoặc Behind schedule ở khối chỉ số của khoá, ở bảng theo lớp, ở bảng theo nhóm, hoặc số Overdue, Behind schedule của danh sách khoá, SHALL mở drawer đi sâu trên màn đang xem, với cột Full name, Group, Class, Status, Progress, Due date, Behind schedule. Các số khoá, lớp, học viên và các tỷ lệ không bấm được. Nguồn: BR6.5, BR8.6.

#### Scenario: Ô tỷ lệ
- **WHEN** người xem bấm Learner completion rate của khoá K
- **THEN** không có drawer nào mở ra

### Requirement: Bộ lọc của drawer Training Report
Drawer mở từ một trong bốn số trạng thái SHALL có bộ lọc chọn một gồm All, Not started, In progress, Completed, Overdue, mở sẵn ở loại đã bấm; số Overdue của danh sách khoá mở sẵn ở Overdue. Drawer mở từ Behind schedule không có bộ lọc. Nguồn: BR8.6, AC8.8.

#### Scenario: Bấm số Overdue của danh sách khoá
- **WHEN** người xem bấm số Overdue 3 của khoá K1 ở danh sách khoá
- **THEN** drawer mở trên màn gộp với bộ lọc đang ở Overdue và 3 dòng

#### Scenario: Bấm Behind schedule
- **WHEN** người xem bấm Learners behind schedule của khoá K
- **THEN** drawer mở không có bộ lọc chọn một

#### Scenario: Đổi bộ lọc trong drawer
- **WHEN** drawer của lớp L1 đang ở Completed và người xem chọn All
- **THEN** danh sách tải lại với mọi học viên của L1 trong phạm vi và bộ lọc của màn

### Requirement: Danh sách học viên của một lớp
Màn chi tiết lớp SHALL có danh sách học viên có lượt khớp trong phạm vi, với các cột Full name, Status, Progress, Behind schedule, và mỗi bài kiểm tra của khoá một cột theo thứ tự hệ thống trả về. Danh sách mặc định theo họ tên, có phân trang. Bấm họ tên thì mở hồ sơ học tập như ở Organization Report. Nguồn: BR7.1, AC7.1, AC7.6.

#### Scenario: Lớp có hai bài kiểm tra
- **WHEN** người xem mở lớp L1 có 5 học viên và khoá có Test 1, Test 2
- **THEN** danh sách có 5 dòng với bốn cột trên và hai cột Test 1, Test 2

#### Scenario: Lọc khoảng ngày
- **WHEN** người xem chọn Date range mà chỉ An và Bình của L1 ghi danh trong khoảng đó
- **THEN** danh sách có đúng 2 dòng An và Bình

### Requirement: Ô bài kiểm tra
Ô của một bài kiểm tra SHALL phân biệt bốn tình huống theo dữ liệu hệ thống trả về: chưa làm hiện "Not attempted"; đã nộp chưa chấm hiện "Pending grading"; có điểm, kể cả điểm 0, hiện điểm kèm "Passed", "Failed", hoặc "N/A" khi bài không có ngưỡng đạt. Chưa làm và chờ chấm không bao giờ hiện thành 0. Nguồn: BR7.2, BR7.3, BR7.4, AC7.2, AC7.4, AC7.5.

#### Scenario: Ba tình huống trên cùng một bài
- **WHEN** Test 2 chấm tay; Dũng chưa làm, Em đã nộp chưa được chấm, Phương được chấm 0 trên bài có ngưỡng
- **THEN** ô Test 2 của Dũng là "Not attempted", của Em là "Pending grading", của Phương là "0" kèm "Failed"

#### Scenario: Bài không có ngưỡng đạt
- **WHEN** một Quiz trong Activity không có ngưỡng đạt và An đã làm được 8 điểm
- **THEN** ô của An là "8" kèm "N/A"

### Requirement: Ghi chú ngưỡng đạt
Cạnh tiêu đề các cột bài kiểm tra SHALL có tooltip "Passed and Failed are based on the pass mark currently set on the test, using the highest-scoring attempt. The pass mark doesn't affect course completion; a finished test counts toward progress.". Nguồn: BR0.18, AC7.3.

#### Scenario: Trỏ vào ghi chú
- **WHEN** người xem trỏ vào biểu tượng thông tin cạnh tiêu đề các cột bài kiểm tra
- **THEN** tooltip hiện câu ghi chú trên

### Requirement: Liên kết từ một khoá sang Organization Report
Màn một khoá SHALL có liên kết "Groups and people assigned to this course →" (nằm ở thẻ tiêu đề của khoá, theo prototype) mở Organization Report với bộ lọc Course là khoá đó cùng mọi bộ lọc khác đang áp, chỉ khi người xem có quyền Organization Report. Nguồn: BR8.2, US8 bảng giao diện.

#### Scenario: Có quyền Organization Report
- **WHEN** người xem có cả hai quyền, đang ở khoá K với Date range tháng 10/2026, bấm liên kết
- **THEN** Organization Report mở với Course K và Date range tháng 10/2026

#### Scenario: Không có quyền Organization Report
- **WHEN** người xem chỉ có quyền Training Report mở khoá K
- **THEN** màn không có liên kết sang Organization Report
