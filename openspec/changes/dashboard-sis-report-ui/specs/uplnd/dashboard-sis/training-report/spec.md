# Spec Delta

## Purpose

Training Report cho L&D và quản lý xem kết quả đào tạo theo khoá học: màn gộp mọi khoá, chi tiết một khoá với các tab, chi tiết một lớp với kết quả bài kiểm tra của từng học viên, tỷ lệ đạt bài kiểm tra, và đi sâu từ một con số tới đúng lượt tạo nên nó. Nguồn: PRD LMS-F003 v1.4, US22, US6, US7, US11, US8 (BR8.2, BR8.6).

## ADDED Requirements

### Requirement: Khối chỉ số của màn gộp mọi khoá
Màn đầu của Training Report SHALL hiện khối chỉ số tính trên lượt khớp của mọi khoá trong phạm vi xem và bộ lọc: Courses, Classes, Learners, Assigned enrollments, Not started, In progress, Completed, Overdue, Behind schedule, Enrollment completion rate, Average progress, Test pass rate. Bốn trạng thái cộng bằng Assigned enrollments. Tooltip mỗi chỉ số ghi đơn vị.

#### Scenario: Số gộp theo khoá, lớp, người, lượt
- **WHEN** phạm vi có khoá K1 với 2 lớp và 6 lượt (3 hoàn thành, 2 đang học, 1 quá hạn) và khoá K2 với 1 lớp và 4 lượt (1 hoàn thành, 1 đang học, 2 chưa bắt đầu), An và Bình học cả hai khoá
- **THEN** khối hiện Courses 2, Classes 3, Learners 8, Assigned enrollments 10, Completed 4, In progress 3, Overdue 1, Not started 2 và Enrollment completion rate 40.0%

#### Scenario: Phạm vi nhánh
- **WHEN** người có phạm vi My branches quản lý nhóm Kỹ thuật mở Training Report
- **THEN** khối chỉ tính lượt của người trong nhóm Kỹ thuật và nhánh con

### Requirement: Bảng theo nhóm của màn gộp
Dưới khối chỉ số SHALL có bảng theo nhóm, mỗi dòng một nhóm cấp so sánh do Backend trả, với các cột Group, Enrollments, Not started, In progress, Completed, Overdue, Behind schedule, Enrollment completion rate, Average progress, đếm theo lượt của mọi khoá đang lọc. Mặc định sắp theo tên nhóm, sắp được theo cột ở phía server, có phân trang và ghi chú "A learner taking several courses is counted once per enrollment; a learner in several groups is counted in each group.".

#### Scenario: Đếm theo lượt
- **WHEN** An và Bình thuộc nhóm Kinh doanh, mỗi người học hai khoá
- **THEN** mỗi người được đếm hai lượt ở cột Enrollments của dòng Kinh doanh

#### Scenario: Phạm vi nhánh chỉ có nhóm quản lý
- **WHEN** người có phạm vi My branches quản lý trực tiếp nhóm Kỹ thuật xem bảng
- **THEN** bảng chỉ có dòng Kỹ thuật

### Requirement: Danh sách khoá của màn gộp
Màn gộp SHALL có danh sách khoá có ít nhất một lượt khớp trong phạm vi, với các cột Course, Course category, Classes, Learners, Overdue, Behind schedule, Learner completion rate, Average progress, Test pass rate. Danh sách có phân trang, sắp theo cột ở phía server (mặc định theo tên khoá), ô tìm "Search by course name" và ghi chú "A learner taking several courses appears under each course, so the Learners column total may exceed the Learners figure above.". Bấm tên khoá SHALL mở chi tiết khoá.

#### Scenario: Khoá chưa giao ai không có dòng
- **WHEN** khoá K3 chưa giao ai trong phạm vi
- **THEN** danh sách không có dòng K3

#### Scenario: Lọc ngày ẩn khoá không có lượt khớp
- **WHEN** người xem lọc ngày ghi danh 01/10/2026 đến 31/10/2026 và chỉ các lượt của K1 ghi danh trong tháng 10
- **THEN** danh sách chỉ còn K1 và ô Courses là 1

#### Scenario: Mở một khoá
- **WHEN** người xem bấm tên khoá K1 khi đang lọc ngày ghi danh
- **THEN** màn chuyển sang chi tiết khoá K1 và giữ bộ lọc ngày

### Requirement: Bộ lọc và ô tìm ở màn gộp
Ở màn gộp, bộ lọc Course và Course category SHALL thu hẹp cả khối chỉ số, bảng theo nhóm và danh sách khoá. Ô tìm theo tên khoá SHALL chỉ thu hẹp danh sách khoá, không đổi khối chỉ số và bảng theo nhóm. Bộ lọc Course category SHALL chỉ liệt kê danh mục có ít nhất một khoá có lượt trong phạm vi.

#### Scenario: Lọc danh mục
- **WHEN** người xem chọn Course category Bán hàng mà chỉ K1 thuộc danh mục này
- **THEN** Courses là 1, Assigned enrollments là 6 và danh sách chỉ có K1

#### Scenario: Tìm theo tên khoá
- **WHEN** không có bộ lọc và người xem gõ "K2" vào ô tìm
- **THEN** danh sách chỉ có K2, về trang đầu, còn ô Courses vẫn là 2

### Requirement: Khối chỉ số của chi tiết một khoá
Chi tiết khoá SHALL hiện tên khoá, danh mục khoá và khối chỉ số tính trên lượt khớp của khoá: Classes, Groups with assigned learners, Assigned learners, Not started, In progress, Completed, Overdue, Behind schedule, Learner completion rate, Average progress và Test pass rate. Bốn trạng thái đếm theo học viên và cộng bằng Assigned learners.

#### Scenario: Chỉ số của khoá qua nhiều lớp
- **WHEN** khoá K có lớp L1 với 5 học viên, L2 với 3, L3 với 2, gồm 3 hoàn thành, 1 quá hạn, 3 đang học, 3 chưa bắt đầu, học viên thuộc hai nhóm cấp so sánh
- **THEN** khối hiện Classes 3, Groups with assigned learners 2, Assigned learners 10 và Learner completion rate 30.0%

#### Scenario: Lọc ngày ở chi tiết khoá
- **WHEN** chỉ 3 học viên của lớp L2 ghi danh trong tháng 10/2026 và người xem lọc ngày ghi danh tháng 10/2026
- **THEN** khối hiện Classes 1, Assigned learners 3

### Requirement: Tab của chi tiết khoá
Dưới khối chỉ số, chi tiết khoá SHALL có bốn tab By class, By group, By test, By section theo thứ tự đó, mặc định By class. Tab đang mở SHALL nằm trên URL. Đổi tab SHALL NOT chuyển trang, SHALL NOT tải lại khối chỉ số và SHALL giữ mọi bộ lọc. Quay lại từ chi tiết lớp hoặc chi tiết bài SHALL về đúng tab đã rời.

#### Scenario: Thứ tự tab
- **WHEN** người xem mở chi tiết khoá K
- **THEN** màn có bốn tab By class, By group, By test, By section, và tab By class đang mở

#### Scenario: Đổi tab
- **WHEN** người xem đang ở tab By class có lọc ngày ghi danh và bấm tab By group
- **THEN** bảng theo nhóm hiện, khối chỉ số không tải lại và bộ lọc ngày vẫn áp

#### Scenario: Giá trị tab không hợp lệ
- **WHEN** URL có giá trị tab không thuộc các tab đang có
- **THEN** màn mở tab By class

### Requirement: Bảng theo lớp của khoá
Tab By class SHALL có mỗi dòng một lớp có lượt khớp, với các cột Class, Learners, Not started, In progress, Completed, Overdue, Behind schedule, Learner completion rate, Average progress, Test pass rate. Các cột đếm cộng bằng số của khoá. Mặc định sắp theo tên lớp, sắp được theo cột ở phía server. Bấm tên lớp SHALL mở chi tiết lớp.

#### Scenario: Cộng bằng số của khoá
- **WHEN** khoá K có ba lớp L1, L2, L3 với 5, 3, 2 học viên
- **THEN** bảng có ba dòng và mỗi cột đếm cộng bằng số tương ứng ở khối chỉ số của khoá

#### Scenario: Lọc ngày ẩn lớp
- **WHEN** người xem lọc ngày ghi danh mà lớp L1 và L3 không có lượt khớp
- **THEN** bảng chỉ còn dòng L2

### Requirement: Bảng theo nhóm của khoá
Tab By group SHALL có mỗi dòng một nhóm cấp so sánh có học viên của khoá, cùng các cột của bảng theo lớp trừ cột Class, mặc định sắp theo tên nhóm, và ghi chú "A learner in several groups is counted in each group, so row totals may exceed the course figures.".

#### Scenario: Người thuộc hai nhóm
- **WHEN** khoá có 10 học viên gồm 6 người chỉ thuộc Kinh doanh, 3 người chỉ thuộc Kỹ thuật và 1 người thuộc cả hai
- **THEN** dòng Kinh doanh có 7 và dòng Kỹ thuật có 4 học viên, và ghi chú hiện dưới bảng

### Requirement: Chi tiết một lớp
Chi tiết lớp SHALL hiện tên lớp, tên khoá, khối chỉ số có Test pass rate của lớp, và danh sách học viên có lượt khớp trong phạm vi với các cột Full name, Status, Progress, Behind schedule (Yes hoặc No) và mỗi bài kiểm tra của khoá một cột. Danh sách mặc định sắp theo họ tên và có phân trang. Bấm họ tên SHALL theo hành vi mở hồ sơ học tập của Organization Report.

#### Scenario: Danh sách học viên
- **WHEN** lớp L1 có 5 học viên và khoá có hai bài kiểm tra Test 1, Test 2
- **THEN** danh sách có 5 dòng với các cột Full name, Status, Progress, Behind schedule, Test 1, Test 2

#### Scenario: Lọc ngày ở chi tiết lớp
- **WHEN** chỉ An và Bình ghi danh trong tháng 10/2026 và người xem lọc ngày ghi danh tháng 10/2026
- **THEN** danh sách có đúng 2 dòng An và Bình

#### Scenario: Quản lý nhánh thấy điểm từng bài
- **WHEN** người có phạm vi My branches mở lớp có 2 học viên trong nhánh và 3 học viên ngoài nhánh
- **THEN** danh sách có đúng 2 dòng, mỗi dòng có điểm và kết quả từng bài

### Requirement: Ô kết quả bài kiểm tra
Mỗi ô bài kiểm tra ở chi tiết lớp SHALL lấy lần có điểm cao nhất và phân biệt: có điểm kèm "Passed" hoặc "Failed" theo ngưỡng đạt; có điểm nhưng bài không có ngưỡng kèm "N/A"; "Not attempted"; "Pending grading". Chưa làm và chờ chấm SHALL NOT hiện thành 0. Tiêu đề các cột bài SHALL có tooltip ngưỡng đạt của PRD.

#### Scenario: Biên của ngưỡng
- **WHEN** Test 1 có ngưỡng 70, An làm ba lần được 60, 80, 75, Bình được 70 và 65, Chi được 69
- **THEN** ô của An là 80 Passed, của Bình là 70 Passed, của Chi là 69 Failed

#### Scenario: Chưa làm, chờ chấm và điểm 0
- **WHEN** ở Test 2 Dũng chưa làm, Em đã nộp chưa được chấm, Phương được chấm 0
- **THEN** ba ô hiện "Not attempted", "Pending grading" và "0" kèm kết quả theo ngưỡng

#### Scenario: Quiz trong Activity
- **WHEN** khoá có một Quiz trong Activity, một Quiz trong Video và một Case Study
- **THEN** danh sách có cột Quiz trong Activity với kết quả "N/A" và không có cột cho Quiz trong Video hay Case Study

#### Scenario: Tooltip ngưỡng đạt
- **WHEN** người xem trỏ vào biểu tượng thông tin cạnh tiêu đề cột bài kiểm tra
- **THEN** tooltip hiện "Passed and Failed are based on the pass mark currently set on the test, using the highest-scoring attempt. The pass mark doesn't affect course completion; a finished test counts toward progress."

### Requirement: Tỷ lệ đạt bài kiểm tra
Test pass rate SHALL hiện ở khối chỉ số và danh sách khoá của màn gộp, khối chỉ số của khoá, mỗi dòng của bảng theo lớp và theo nhóm, và khối chỉ số của lớp, theo giá trị Backend trả. Cột Test pass rate của danh sách khoá SHALL sắp được. Khi không có kết quả hợp lệ, tỷ lệ SHALL hiện "No data". Tooltip SHALL ghi cách tính của PRD.

#### Scenario: Gộp tỷ lệ của nhiều khoá
- **WHEN** Final Test của K1 có 4 kết quả đã có điểm cuối với 3 đạt, và K2 không có bài nào có ngưỡng đạt
- **THEN** ô Test pass rate của màn gộp là 75.0%, cột Test pass rate của K1 là 75.0% và của K2 là "No data"

#### Scenario: Sắp theo tỷ lệ đạt
- **WHEN** người xem bấm tiêu đề cột Test pass rate của danh sách khoá
- **THEN** danh sách sắp theo tỷ lệ đạt và về trang đầu

#### Scenario: Tỷ lệ của lớp
- **WHEN** lớp L1 có 10 kết quả hợp lệ gồm 7 đạt
- **THEN** khối chỉ số của lớp hiện Test pass rate 70.0%

#### Scenario: Khoá không có bài có ngưỡng
- **WHEN** khoá K3 chỉ có Quiz và Case Study
- **THEN** Test pass rate của khoá hiện "No data", không hiện "0%"

### Requirement: Tỷ lệ đạt chỉ tính kết quả hợp lệ
Test pass rate SHALL bằng số kết quả đạt chia số kết quả hợp lệ nhân 100, một chữ số thập phân. Một kết quả là một học viên với một bài có ngưỡng đạt, lấy lần có điểm cao nhất; chưa làm, đang làm dở, chờ chấm và bài không có ngưỡng SHALL NOT vào mẫu số; chỉ xét lượt khớp bộ lọc. Tỷ lệ gộp SHALL cộng tử và mẫu, không lấy trung bình các tỷ lệ.

#### Scenario: Chưa làm và chờ chấm không vào mẫu số
- **WHEN** lớp L2 có 3 kết quả đã có điểm gồm 2 đạt, một học viên chưa làm và một bài đang chờ chấm
- **THEN** Test pass rate của lớp L2 là 66.7%

#### Scenario: Tỷ lệ của khoá qua hai lớp
- **WHEN** khoá K có lớp L1 với 7 đạt trên 10 kết quả hợp lệ và lớp L2 với 2 đạt trên 3
- **THEN** bảng theo lớp có 70.0% và 66.7%, khối chỉ số của khoá có 69.2%

#### Scenario: Lọc ngày ghi danh
- **WHEN** lớp L2 như trên, người xem lọc ngày ghi danh tháng 10/2026 mà chỉ 1 kết quả đạt và 1 kết quả trượt thuộc lượt ghi danh tháng 10
- **THEN** Test pass rate của lớp L2 là 50.0%

### Requirement: Đi sâu trong Training Report
Bấm số Not started, In progress, Completed, Overdue hoặc Behind schedule ở khối chỉ số, bảng theo nhóm, bảng theo lớp, hoặc số Overdue, Behind schedule ở danh sách khoá SHALL mở drawer bên phải trên màn đang xem, kể cả ở màn gộp. Tiêu đề ghi đối tượng và con số đã bấm. Số khoá, lớp, học viên và các tỷ lệ SHALL NOT bấm được. Trạng thái drawer SHALL nằm trên URL.

#### Scenario: Đi sâu từ một lớp
- **WHEN** người xem bấm Overdue có giá trị 2 ở dòng lớp L1
- **THEN** drawer mở với tiêu đề ghi L1, Overdue và 2, bảng có đúng 2 dòng

#### Scenario: Đi sâu từ màn gộp
- **WHEN** người xem bấm In progress có giá trị 3 ở khối chỉ số của màn gộp
- **THEN** drawer mở với 3 dòng, mỗi dòng một lượt, có cột Course

#### Scenario: Tải lại khi đang mở drawer
- **WHEN** người xem tải lại trang khi drawer đang mở ở bộ lọc Completed
- **THEN** màn mở lại cùng drawer với cùng bộ lọc drawer và bộ lọc màn

### Requirement: Bộ lọc chọn một trong drawer
Drawer đi sâu từ một số trạng thái SHALL có bộ lọc chọn một gồm All, Not started, In progress, Completed, Overdue, mở sẵn ở loại đã bấm. Đổi bộ lọc SHALL đổi danh sách trong cùng phạm vi và bộ lọc màn. Drawer từ Behind schedule SHALL NOT có bộ lọc. Bảng drawer có các cột Full name, Group, Course (chỉ ở màn gộp), Class, Status, Progress, Due date, có phân trang.

#### Scenario: Đổi sang All
- **WHEN** drawer mở từ Completed 3 của khoá có 10 học viên và người xem chọn All
- **THEN** danh sách có 10 dòng và dòng đếm cạnh bộ lọc ghi 10

#### Scenario: Behind schedule không có bộ lọc
- **WHEN** người xem bấm Behind schedule
- **THEN** drawer mở không có bộ lọc chọn một

#### Scenario: Đóng drawer giữ tab
- **WHEN** người xem đóng drawer mở từ tab By group
- **THEN** màn vẫn ở tab By group với bộ lọc cũ

### Requirement: Liên kết sang Organization Report
Khi người xem có quyền xem Organization Report, chi tiết khoá SHALL có liên kết "Groups and people assigned to this course" mở tổng quan Organization Report lọc theo khoá đó, và tên nhóm ở bảng theo nhóm SHALL mở chi tiết nhóm đó ở Organization Report. Màn đích giữ bộ lọc của màn nguồn. Không có quyền thì SHALL NOT hiện liên kết.

#### Scenario: Từ khoá sang Organization Report
- **WHEN** người có quyền cả hai loại đang lọc ngày tháng 10/2026 ở khoá K và bấm liên kết sang Organization Report
- **THEN** Organization Report mở với bộ lọc Course là K và cùng khoảng ngày

#### Scenario: Thiếu quyền loại đích
- **WHEN** người chỉ có quyền Training Report xem bảng theo nhóm
- **THEN** tên nhóm là chữ thường, không có liên kết sang Organization Report

### Requirement: Khoá hoặc lớp không mở được
Khi khoá hoặc lớp trên đường dẫn không tồn tại, hoặc lớp không thuộc khoá trên đường dẫn, màn SHALL hiện câu không tìm thấy theo đối tượng thay cho khối số liệu. Khi đối tượng nằm ngoài phạm vi xem, màn SHALL hiện câu ngoài phạm vi của shell và không có thông báo lỗi bật lên.

#### Scenario: Lớp không tồn tại
- **WHEN** người xem mở đường dẫn chi tiết lớp với mã lớp không tồn tại
- **THEN** màn hiện "This class doesn't exist or has been removed." và không có thông báo lỗi bật lên

### Requirement: Dữ liệu giả của Training Report nhất quán
Nguồn giả của Training Report SHALL tính số từ cùng seed với Organization Report và giữ các ràng buộc: bốn trạng thái cộng bằng tổng, cột đếm của bảng theo lớp cộng bằng số của khoá, số dòng drawer bằng con số đã bấm, tỷ lệ có mẫu số 0 là `null`, mỗi lượt thuộc đúng một lớp.

#### Scenario: Số dòng drawer bằng con số
- **WHEN** người kiểm thử bấm lần lượt các số trạng thái ở màn gộp, chi tiết khoá và bảng theo lớp từ nguồn giả
- **THEN** mỗi drawer có số dòng bằng con số đã bấm
