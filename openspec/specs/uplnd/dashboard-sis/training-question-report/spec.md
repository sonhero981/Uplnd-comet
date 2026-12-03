# uplnd/dashboard-sis/training-question-report Specification

## Purpose

Báo cáo theo câu hỏi của một bài kiểm tra trong Training Report, để L&D và quản lý thấy câu nào khó, đáp án nào gây nhầm, chủ đề nào yếu và ai trả lời sai, nhằm cải tiến câu hỏi và nội dung khoá.

## Requirements

### Requirement: Lối vào bảng theo câu hỏi
Mỗi dòng của tab By test và màn chi tiết bài SHALL có lối "View by question" mở bảng theo câu hỏi của bài đó, giữ bộ lọc đang áp. Quay lại thì về màn đã rời. Nguồn: US20 bảng giao diện, BR18.8.

#### Scenario: Mở từ màn chi tiết bài
- **WHEN** người xem ở màn chi tiết Section Test 1 bấm "View by question"
- **THEN** bảng theo câu hỏi của Section Test 1 mở ra với bộ lọc như trước, và Back trở về màn chi tiết bài

### Requirement: Bảng theo câu hỏi
Bảng theo câu hỏi SHALL có mỗi câu của bài một dòng theo thứ tự trong bài, với các cột Question, Type, Topic, Learners with this question, Correct, Incorrect, Blank, Correct rate, theo giá trị hệ thống trả về. Nội dung câu dài thì rút gọn, rê chuột để xem đủ. Bảng có phân trang. Nguồn: BR20.1, BR20.2, AC20.1.

#### Scenario: Câu trắc nghiệm
- **WHEN** hệ thống trả câu C1 với Learners with this question 5, Correct 3, Incorrect 1, Blank 1, Correct rate 60.0
- **THEN** dòng C1 hiện các số đó và "60.0%"

### Requirement: Câu tự luận trong bảng theo câu hỏi
Câu tự luận SHALL hiện "N/A" ở Correct và Incorrect, vẫn có Learners with this question và Blank, và ở chỗ Correct rate hiện Average score trên điểm tối đa kèm số Pending grading. Câu tự luận trong bài không bật chấm tay hiện "Not graded". Câu tự luận không có phân bố đáp án. Nguồn: BR20.1, BR20.3, AC20.3.

#### Scenario: Câu tự luận chấm tay
- **WHEN** câu C5 tự luận điểm tối đa 10 có Average score 8.0, Pending grading 1, Blank 1
- **THEN** dòng C5 hiện "N/A" ở Correct, Incorrect, hiện "8.0 / 10" kèm Pending grading 1, và Blank 1

### Requirement: Sắp theo Correct rate
Bảng theo câu hỏi SHALL mặc định theo thứ tự câu trong bài, và sắp được tăng hoặc giảm bằng cách bấm tiêu đề cột Correct rate; câu tự luận luôn xếp cuối khi sắp. Nguồn: BR20.1, US20 bảng giao diện.

#### Scenario: Sắp tăng dần
- **WHEN** người xem bấm tiêu đề cột Correct rate
- **THEN** bảng sắp theo Correct rate tăng dần, các câu tự luận ở cuối

### Requirement: Ghi chú câu đã sửa và lọc ngày
Câu mà hệ thống báo đã sửa sau khi có người làm SHALL có ghi chú "This question was edited after learners answered it.". Khi lọc Date range, bảng giữ mọi câu: cột đếm là 0 và Correct rate là "No data" khi không có học viên khớp. Nguồn: BR20.7, AC20.6.

#### Scenario: Câu đã sửa
- **WHEN** hệ thống báo câu C1 đã sửa
- **THEN** dòng C1 hiện nội dung hiện tại kèm câu ghi chú trên

### Requirement: Phân bố đáp án
Câu Đúng/Sai, Một lựa chọn và Nhiều lựa chọn SHALL mở được phân bố đáp án: mỗi đáp án kèm số học viên đã chọn, đáp án đúng được đánh dấu, và một dòng Blank. Câu Ghép, Chọn từ, Điền từ, Kéo thả và câu tự luận không có phân bố. Nguồn: BR20.4, AC20.4.

#### Scenario: Mở phân bố của C1
- **WHEN** người xem mở phân bố đáp án của C1 có đáp án đúng là B
- **THEN** phân bố hiện B 3 có dấu đáp án đúng, A 1, C 0, D 0 và Blank 1

### Requirement: Bảng theo chủ đề
Màn bảng theo câu hỏi SHALL có bảng theo chủ đề với các cột Topic, Questions, Correct rate, sắp theo Correct rate tăng dần, dòng "No topic" ở cuối, theo dữ liệu hệ thống trả về. Nguồn: BR20.5, AC20.4.

#### Scenario: Có câu không có chủ đề
- **WHEN** bài có câu C3 không có chủ đề
- **THEN** bảng theo chủ đề có dòng "No topic" ở cuối

### Requirement: Drawer học viên của một câu
Bấm một câu hoặc số Learners with this question SHALL mở drawer ở All với mọi học viên có câu đó trong lần được tính, sắp theo họ tên, với các cột Full name, Group, Class, Selected answer, Result. Selected answer dài thì rút gọn, rê chuột để xem đủ. Tiêu đề ghi câu và lựa chọn đã bấm. Nguồn: BR20.6, AC20.5.

#### Scenario: Bấm câu C1
- **WHEN** người xem bấm C1
- **THEN** drawer mở ở All với 5 dòng sắp theo họ tên, mỗi dòng có đáp án đã chọn và kết quả

### Requirement: Bộ lọc Kết quả của drawer theo loại câu
Drawer của câu trắc nghiệm SHALL có bộ lọc chọn một All, Correct, Incorrect, Blank. Drawer của câu tự luận có All, Graded, Pending grading, Not graded, Blank. Bấm số Correct, Incorrect, Blank hoặc Pending grading thì drawer mở sẵn ở kết quả đó. Lọc ra rỗng thì báo theo lý do bị lọc hết. Nguồn: BR20.6, AC20.3, AC20.5.

#### Scenario: Bấm số Blank của câu trắc nghiệm
- **WHEN** người xem bấm Blank 1 của C1
- **THEN** drawer mở sẵn ở Blank với 1 dòng

#### Scenario: Câu tự luận
- **WHEN** người xem bấm Pending grading 1 của C5
- **THEN** drawer mở với bộ lọc gồm All, Graded, Pending grading, Not graded, Blank, đang ở Pending grading với 1 dòng

### Requirement: Drawer học viên của một đáp án
Bấm một đáp án hoặc dòng Blank của phân bố SHALL mở drawer danh sách học viên đã chọn đáp án đó hoặc bỏ trống, cùng cột như drawer của câu, không có bộ lọc Kết quả. Đáp án không ai chọn thì drawer báo không có dữ liệu. Nguồn: BR20.6, AC20.4.

#### Scenario: Bấm đáp án không ai chọn
- **WHEN** người xem bấm đáp án C có 0 học viên
- **THEN** drawer báo không có dữ liệu
