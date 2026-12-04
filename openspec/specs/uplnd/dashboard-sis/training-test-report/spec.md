# uplnd/dashboard-sis/training-test-report Specification

## Purpose

Kết quả theo bài kiểm tra và theo phần của một khoá trong Training Report, để L&D và quản lý đánh giá từng bài và tìm phần làm người học bỏ dở, rồi đi sâu tới đúng học viên.

## Requirements

### Requirement: Tab By test
Màn khoá SHALL có tab By test sau By class và By group. Tab là bảng mỗi bài kiểm tra một dòng theo thứ tự trong khoá, với các cột Test, Type, Not attempted, Done, Pending grading, Average score, Highest score, Lowest score, Pass rate, Average attempts. Mỗi cột có tooltip cách tính và đơn vị. Ô không áp dụng hiện "N/A", ô không có dữ liệu hiện "No data". Bảng sắp được theo cột, có phân trang khi khoá nhiều bài, mỗi dòng có nút "View details". Nguồn: BR18.1, BR18.4, BR6.5, AC18.1, AC18.5.

#### Scenario: Bài không chấm điểm
- **WHEN** khoá có một Quiz trong Activity không chấm điểm
- **THEN** dòng của Quiz đó hiện "N/A" ở các cột điểm và Pass rate

#### Scenario: Đổi sang tab By test
- **WHEN** người xem ở màn khoá bấm tab By test
- **THEN** màn không chuyển trang, khối chỉ số không tải lại, và bảng theo bài kiểm tra hiện ra

### Requirement: Bảng theo bài giữ mọi bài khi lọc ngày
Khi lọc Date range, bảng theo bài kiểm tra SHALL giữ mọi bài của khoá theo dữ liệu hệ thống trả về: cột đếm là 0 và cột điểm, Pass rate là "No data" khi không có học viên khớp. Nguồn: BR18.7, AC18.6.

#### Scenario: Không ai trong khoảng làm bài
- **WHEN** người xem lọc Date range mà không học viên khớp nào làm Section Test 1
- **THEN** dòng Section Test 1 vẫn có, Not attempted là số học viên khớp, điểm và Pass rate là "No data"

### Requirement: Đi sâu từ bảng theo bài
Bấm số Not attempted, Done hoặc Pending grading của một bài SHALL mở drawer với tiêu đề ghi tên bài và con số, các cột Full name, Group, Class, Test status, Score, Result, Attempts, và bộ lọc chọn một All, Not attempted, Done, Pending grading mở sẵn ở số đã bấm. Điểm, Pass rate và Average attempts không bấm được. Nguồn: BR18.7, AC18.4, AC8.8.

#### Scenario: Bấm Not attempted
- **WHEN** người xem bấm Not attempted 4 của Section Test 1
- **THEN** drawer mở với bộ lọc Not attempted và đúng 4 dòng

#### Scenario: Đổi sang All
- **WHEN** drawer đang ở Done với 6 dòng và người xem chọn All
- **THEN** drawer tải lại với mọi học viên có lượt khớp ở khoá

### Requirement: Màn chi tiết một bài
Bấm tên bài hoặc "View details" SHALL mở màn chi tiết bài, gồm: các con số của bài như dòng ở bảng theo bài; phân bố điểm; danh sách mọi học viên có lượt khớp ở khoá với các cột Full name, Group, Class, Test status, Score, Result, Attempts, bộ lọc chọn một All, Not attempted, Done, Pending grading mặc định All, có phân trang; và lối "View by question". Màn giữ bộ lọc của màn khoá. Quay lại thì về tab By test. Nguồn: BR18.8, AC18.4, AC6.1.

#### Scenario: Mở và lọc danh sách
- **WHEN** người xem bấm tên Section Test 1 rồi chọn Done ở bộ lọc của danh sách
- **THEN** màn chi tiết bài hiện các con số, phân bố điểm, và danh sách chỉ còn học viên ở trạng thái Done

#### Scenario: Quay lại
- **WHEN** người xem đang ở màn chi tiết bài và bấm Back
- **THEN** màn khoá mở lại ở tab By test với bộ lọc như trước

### Requirement: Phân bố điểm
Phân bố điểm SHALL hiện mười khoảng đều theo phần trăm điểm tối đa (0 tới dưới 10% … 90 tới 100%), mỗi khoảng là số học viên do hệ thống trả về. Bấm một khoảng có học viên thì mở drawer danh sách học viên của khoảng đó, không có bộ lọc chọn một. Bài không chấm điểm không có phân bố. Nguồn: BR18.5, BR18.7, AC18.3.

#### Scenario: Bấm một khoảng
- **WHEN** khoảng 50 tới dưới 60% có 2 học viên và người xem bấm khoảng đó
- **THEN** drawer mở không có bộ lọc chọn một, với đúng 2 dòng

### Requirement: Tab By section
Màn khoá SHALL có tab By section khi khoá có phần; khoá không có phần thì không có tab này. Tab là bảng mỗi phần một dòng theo thứ tự trong khoá, không sắp lại được, với các cột Section, Completed, In progress, Not started, Completion rate, Stopped here. Nguồn: BR19.1, BR19.6, AC19.1, AC19.4.

#### Scenario: Khoá có ba phần
- **WHEN** người xem mở tab By section của khoá K có P1, P2, P3
- **THEN** bảng có dòng P1, P2, P3 theo thứ tự đó và hai dòng Course not started, All sections done

#### Scenario: Khoá không có phần
- **WHEN** người xem mở khoá K5 không có phần nào
- **THEN** màn khoá không có tab By section

### Requirement: Hai dòng điểm dừng cuối bảng theo phần
Cuối bảng theo phần SHALL có hai dòng Course not started và All sections done, chỉ có số ở cột Stopped here, và dưới bảng có ghi chú "Each learner who hasn't completed the course is placed at the first section they haven't finished.". Nguồn: BR19.4, AC19.2.

#### Scenario: Đọc cột Stopped here
- **WHEN** hệ thống trả Stopped here của P1, P2, P3 là 2, 3, 0, Course not started 2 và All sections done 1
- **THEN** bảng hiện các số đó, hai dòng cuối để trống mọi cột khác, và dưới bảng có ghi chú trên

### Requirement: Đi sâu từ bảng theo phần
Bấm số Completed, In progress hoặc Not started của một phần SHALL mở drawer có bộ lọc chọn một All, Completed, In progress, Not started của phần đó, mở sẵn ở số đã bấm. Bấm số Stopped here của một phần hoặc số của hai dòng cuối thì mở drawer không có bộ lọc. Drawer có các cột Full name, Group, Class, Section status, Course progress, tiêu đề ghi tên phần và con số. Completion rate không bấm được. Nguồn: BR19.5, AC19.3.

#### Scenario: Bấm Stopped here
- **WHEN** người xem bấm Stopped here 3 của P2
- **THEN** drawer mở không có bộ lọc chọn một, với đúng 3 dòng

#### Scenario: Bấm Completed rồi đổi sang All
- **WHEN** người xem bấm Completed 3 của P2 rồi chọn All
- **THEN** drawer mở ở Completed với 3 dòng, và sau khi đổi thì có mọi học viên có lượt khớp ở khoá
