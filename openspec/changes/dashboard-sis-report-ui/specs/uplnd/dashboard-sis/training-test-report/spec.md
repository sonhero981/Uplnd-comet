# Spec Delta

## Purpose

Kết quả học theo bài kiểm tra và theo phần của một khoá trong Training Report: tab By test và By section của chi tiết khoá, màn chi tiết một bài với phân bố điểm và danh sách học viên, đi sâu theo bài và theo phần. Nguồn: PRD LMS-F003 v1.4, US18, US19, BR8.6.

## ADDED Requirements

### Requirement: Bảng theo bài kiểm tra
Tab By test SHALL có mỗi dòng một bài của khoá gồm Section Test, Midterm Test, Final Test và Quiz trong Activity, theo thứ tự trong khoá, với các cột Test, Type, Not attempted, Done, Pending grading, Average score, Highest score, Lowest score, Pass rate, Average attempts và nút View details. Quiz trong Video và Case Study SHALL NOT có dòng. Bấm tiêu đề cột sắp ở phía server; có phân trang khi khoá nhiều bài.

#### Scenario: Loại bài có dòng
- **WHEN** khoá K có Section Test 1, Final Test, một Quiz trong Activity, một Quiz trong Video và một Case Study
- **THEN** bảng có ba dòng Section Test 1, Final Test, Quiz trong Activity theo thứ tự trong khoá

#### Scenario: Mở chi tiết bài
- **WHEN** người xem bấm tên Section Test 1 hoặc nút View details của dòng đó
- **THEN** màn chi tiết bài Section Test 1 mở và giữ bộ lọc của chi tiết khoá

### Requirement: Ba nhóm học viên của một bài
Mỗi học viên có lượt khớp ở khoá SHALL thuộc đúng một nhóm của một bài: Not attempted (chưa có lần nộp nào thuộc lượt khớp, kể cả đang làm dở lần đầu), Done (có lần nộp đã có điểm cuối, hoặc đã nộp bài theo thiết kế không có điểm cuối), Pending grading (đã nộp bài có chấm nhưng chưa lần nào có điểm cuối). Ba số SHALL cộng bằng số học viên có lượt khớp ở khoá.

#### Scenario: Người làm lại vẫn ở Done
- **WHEN** khoá K có 10 học viên, ở Section Test 1 chấm tự động có 6 người đã có lần nộp có điểm (An đang làm dở lần thứ hai), Bình đang làm dở lần đầu, 3 người chưa mở bài
- **THEN** dòng Section Test 1 có Not attempted 4, Done 6, Pending grading 0

#### Scenario: Bài chấm tay chưa duyệt
- **WHEN** Final Test chấm tay có 5 người chưa làm, 3 người đã được Mentor chính duyệt điểm, 1 người Mentor đã chấm nhưng Mentor chính chưa duyệt, 1 người chưa được chấm
- **THEN** dòng Final Test có Not attempted 5, Done 3, Pending grading 2

#### Scenario: Bài Constructed không bật chấm tay
- **WHEN** 3 học viên đã nộp một bài Constructed không bật chấm tay
- **THEN** dòng bài đó có Done 3, Pending grading 0, và cột Type ghi phần tự luận "Not graded"

### Requirement: Điểm, tỷ lệ đạt và số lần làm của một bài
Average score, Highest score, Lowest score SHALL tính trên học viên có điểm cuối, mỗi người lấy lần có điểm cao nhất (cùng điểm thì lần nộp sau cùng); Average score làm tròn một chữ số thập phân. Pass rate của bài theo cách tính tỷ lệ đạt chung. Average attempts SHALL bằng tổng lần nộp thuộc lượt khớp của người ở Done hoặc Pending grading chia số người đó, một chữ số thập phân.

#### Scenario: Điểm của bài chấm tay
- **WHEN** Final Test điểm tối đa 100, ngưỡng đạt 50, có ba điểm cuối 80, 60, 45 và hai người chờ chấm
- **THEN** dòng Final Test có Average score 61.7, Highest score 80, Lowest score 45, Pass rate 66.7%

#### Scenario: Số lần làm trung bình
- **WHEN** Section Test 2 có 4 học viên đã nộp với số lần nộp 1, 2, 3 và 2
- **THEN** Average attempts của Section Test 2 là 2.0

#### Scenario: Bài không chấm điểm và bài không có ngưỡng
- **WHEN** khoá có một Quiz trong Activity không chấm điểm và một Quiz trong Activity có chấm điểm
- **THEN** Quiz không chấm điểm hiện "N/A" ở các cột điểm và Pass rate, Quiz có chấm điểm hiện điểm và Pass rate "N/A"

#### Scenario: Chưa ai có điểm cuối
- **WHEN** chưa học viên nào của Section Test 1 có điểm cuối
- **THEN** các cột điểm, Pass rate và Average attempts hiện "No data", không hiện 0

### Requirement: Lọc ngày ghi danh giữ mọi bài và mọi phần
Khi có bộ lọc ngày ghi danh hoặc phạm vi nhánh, bảng By test SHALL giữ mọi bài của khoá và bảng By section SHALL giữ mọi phần; chỉ lượt khớp được tính, cột đếm hiện 0 và cột điểm, tỷ lệ hiện "No data" khi không có học viên khớp.

#### Scenario: Nhánh và lọc ngày ở By test
- **WHEN** Minh có phạm vi My branches quản lý nhóm A, chọn ngày ghi danh tháng 10/2026 mà chỉ An (Final Test 70) và Bình (chưa làm Final Test) khớp, và chưa ai trong hai người làm Section Test 1
- **THEN** bảng vẫn có mọi bài, dòng Final Test có Not attempted 1, Done 1, Pending grading 0, Average score 70.0, dòng Section Test 1 có Not attempted 2 và điểm, Pass rate "No data"

#### Scenario: Lọc ngày ở By section
- **WHEN** chỉ 3 học viên xong P1, đang học P2 ghi danh tháng 10/2026 và người xem lọc ngày ghi danh tháng 10/2026
- **THEN** P1 có Completed 3, In progress 0, Not started 0; P2 có 0, 3, 0; P3 có 0, 0, 3; hai dòng cuối là 0

### Requirement: Màn chi tiết một bài
Màn chi tiết bài SHALL có tên bài, loại bài, điểm tối đa hoặc "Not scored", ngưỡng đạt hoặc "No pass mark"; khối kết quả là các con số của dòng bài ở tab By test; phân bố điểm; danh sách học viên; và liên kết "View by question". Màn dùng bộ lọc của chi tiết khoá. Bấm Not attempted, Done, Pending grading SHALL mở drawer như ở tab By test. Quay lại khoá trên breadcrumb SHALL về tab By test với bộ lọc cũ.

#### Scenario: Khối kết quả khớp dòng bài
- **WHEN** người xem mở chi tiết Section Test 1 từ tab By test có Not attempted 4, Done 6, Pending grading 0
- **THEN** khối kết quả có Not attempted 4, Done 6, Pending grading 0 và các con số điểm, Pass rate, Average attempts giống dòng bài

#### Scenario: Quay lại từ chi tiết bài
- **WHEN** người xem đang lọc ngày ghi danh tháng 10/2026, mở Section Test 1 từ tab By test rồi bấm tên khoá trên breadcrumb
- **THEN** màn mở tab By test với bộ lọc ngày tháng 10/2026

### Requirement: Phân bố điểm của một bài
Màn chi tiết bài SHALL hiện phân bố điểm mười khoảng đều theo phần trăm điểm tối đa (0 tới dưới 10%, ..., 90 tới 100%), mỗi khoảng là số học viên có điểm cuối nằm trong khoảng, tổng bằng số học viên có điểm cuối. Bài không chấm điểm SHALL NOT có phân bố. Bấm một khoảng SHALL mở drawer danh sách học viên của khoảng đó, không có bộ lọc.

#### Scenario: Mười khoảng
- **WHEN** Section Test 2 điểm tối đa 10 có 4 học viên với điểm cao nhất 2, 5, 5 và 10
- **THEN** khoảng 20-30% có 1, khoảng 50-60% có 2, khoảng 90-100% có 1, các khoảng khác 0

#### Scenario: Bấm một khoảng
- **WHEN** người xem bấm khoảng 50-60% có 2 học viên
- **THEN** drawer mở không có bộ lọc chọn một, danh sách có đúng 2 dòng

### Requirement: Danh sách học viên của một bài
Màn chi tiết bài SHALL có danh sách mọi học viên có lượt khớp ở khoá với các cột Full name, Group, Class, Test status, Score, Result, Attempts, có phân trang và bộ lọc chọn một All, Not attempted, Done, Pending grading mặc định All. Result là Passed, Failed, N/A hoặc trống khi chưa có điểm cuối. Người có quyền Training Report, kể cả phạm vi nhánh, SHALL thấy điểm từng học viên.

#### Scenario: Lọc Done
- **WHEN** Section Test 1 có 10 học viên khớp và người xem chọn bộ lọc Done
- **THEN** danh sách còn 6 dòng

#### Scenario: Học viên chưa làm
- **WHEN** Minh phạm vi nhánh lọc ngày tháng 10/2026 và mở Final Test mà An có điểm 70, Bình chưa làm
- **THEN** danh sách có 2 dòng: An với Score 70, Bình với Test status "Not attempted" và ô Score trống

### Requirement: Đi sâu theo bài kiểm tra
Bấm Not attempted, Done hoặc Pending grading của một bài SHALL mở drawer trên màn đang xem, tiêu đề ghi tên bài và con số đã bấm, bộ lọc chọn một All, Not attempted, Done, Pending grading mở sẵn ở nhóm đã bấm, cột Full name, Group, Class, Test status, Score, Result, Attempts, có phân trang. Điểm, tỷ lệ và số lần làm SHALL NOT bấm được. Trạng thái drawer SHALL nằm trên URL.

#### Scenario: Đi sâu từ Not attempted
- **WHEN** người xem bấm Not attempted 4 của Section Test 1
- **THEN** drawer mở với bộ lọc Not attempted, danh sách có đúng 4 dòng gồm Bình

#### Scenario: Đổi bộ lọc và đóng drawer
- **WHEN** drawer mở từ Done 6 của khoá có 10 học viên, người xem chọn All rồi đóng drawer
- **THEN** danh sách có 10 dòng khi chọn All, và sau khi đóng màn vẫn ở tab By test với bộ lọc cũ

### Requirement: Bảng theo phần của khoá
Tab By section SHALL có mỗi dòng một phần theo thứ tự hiện tại của khoá với các cột Section, Completed, In progress, Not started, Completion rate, Stopped here, không sắp lại được, không phân trang. Với một học viên, phần hoàn thành khi hệ thống ghi phần hoàn thành; đang học khi có tiến độ nhưng chưa hoàn thành; chưa bắt đầu khi chưa có tiến độ. Ba số SHALL cộng bằng số học viên khớp; Completion rate = Completed / số học viên khớp.

#### Scenario: Ba số của từng phần
- **WHEN** khoá K có ba phần P1, P2, P3 và Final Test ở cấp khoá; trong 10 học viên có 2 hoàn thành khoá, 1 xong ba phần chưa làm Final Test, 3 xong P1 đang học P2, 2 đang học P1, 2 chưa có tiến độ
- **THEN** P1 có Completed 6, In progress 2, Not started 2, Completion rate 60.0%; P2 có 3, 3, 4, 30.0%; P3 có 3, 0, 7, 30.0%

#### Scenario: Phần mới thêm sau khi đã hoàn thành khoá
- **WHEN** khoá K thêm phần P4 sau khi An đã hoàn thành khoá và An chưa có tiến độ ở P4
- **THEN** bảng có dòng P4, An được đếm ở Not started của P4 và An không có điểm dừng

### Requirement: Điểm dừng và hai dòng cuối của bảng theo phần
Mỗi học viên khớp chưa hoàn thành khoá SHALL được đếm ở đúng một chỗ của cột Stopped here: phần đầu tiên theo thứ tự chưa hoàn thành nếu đã có tiến độ ở ít nhất một phần; dòng "Course not started" nếu chưa có tiến độ ở phần nào; dòng "All sections done" nếu xong mọi phần nhưng chưa hoàn thành khoá. Hai dòng cuối chỉ có số ở cột Stopped here. Bảng có ghi chú "Each learner who hasn't completed the course is placed at the first section they haven't finished.".

#### Scenario: Điểm dừng cộng đủ
- **WHEN** dữ liệu như scenario "Ba số của từng phần"
- **THEN** Stopped here của P1 là 2, P2 là 3, P3 là 0, "Course not started" là 2, "All sections done" là 1, tổng 8 bằng số học viên chưa hoàn thành khoá

### Requirement: Đi sâu theo phần
Bấm Completed, In progress hoặc Not started của một phần SHALL mở drawer với bộ lọc chọn một All, Completed, In progress, Not started của phần đó, mở sẵn ở số đã bấm. Bấm Stopped here hoặc số của hai dòng cuối SHALL mở drawer không có bộ lọc. Drawer có tiêu đề ghi tên phần và con số, cột Full name, Group, Class, Section status, Course progress, có phân trang. Completion rate SHALL NOT bấm được.

#### Scenario: Stopped here không có bộ lọc
- **WHEN** người xem bấm Stopped here 3 của P2
- **THEN** drawer mở không có bộ lọc, có đúng 3 dòng là ba học viên đang học P2

#### Scenario: Completed có bộ lọc
- **WHEN** người xem bấm Completed 3 của P2 rồi chọn All
- **THEN** drawer mở ở bộ lọc Completed với 3 dòng, sau khi chọn All có 10 dòng

#### Scenario: Phạm vi nhánh ở drawer phần
- **WHEN** Minh phạm vi nhánh quản lý nhóm A, trong khoá chỉ 3 người xong P1 đang học P2 và 1 người đang học P1 thuộc nhóm A, và Minh bấm Stopped here 3 của P2
- **THEN** drawer chỉ có 3 học viên của nhóm A

### Requirement: Khoá không có phần
Khi khoá không có phần nào, tab By section SHALL hiện câu cho biết khoá không có phần thay cho bảng, không có hai dòng cuối.

#### Scenario: Khoá K5 không có phần
- **WHEN** người xem mở tab By section của khoá K5 không có phần nào
- **THEN** tab hiện "This course has no sections." và không có bảng theo phần

### Requirement: Bài không mở được
Khi bài trên đường dẫn không tồn tại hoặc không thuộc khoá trên đường dẫn, màn chi tiết bài SHALL hiện câu không tìm thấy bài thay cho khối số liệu, không có thông báo lỗi bật lên. Khi khoá nằm ngoài phạm vi xem, màn SHALL hiện câu ngoài phạm vi của shell.

#### Scenario: Bài không thuộc khoá
- **WHEN** người xem mở đường dẫn chi tiết bài với mã bài của một khoá khác
- **THEN** màn hiện "This test doesn't exist or has been removed." và không có thông báo lỗi bật lên

### Requirement: Dữ liệu giả theo bài và theo phần nhất quán
Nguồn giả SHALL tính số theo bài và theo phần từ cùng seed với Training Report và Organization Report và giữ các ràng buộc: ba nhóm của một bài cộng bằng số học viên khớp; tổng phân bố điểm bằng số người có điểm cuối; ba số của một phần cộng bằng số học viên khớp; tổng Stopped here và hai dòng cuối bằng số học viên chưa hoàn thành khoá; số dòng drawer bằng con số đã bấm; tỷ lệ có mẫu số 0 là `null`.

#### Scenario: Số dòng drawer bằng con số
- **WHEN** người kiểm thử bấm lần lượt các số đếm của tab By test, chi tiết bài, phân bố điểm và tab By section từ nguồn giả
- **THEN** mỗi drawer có số dòng bằng con số đã bấm
