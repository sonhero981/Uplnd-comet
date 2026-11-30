# Spec Delta

## Purpose

Báo cáo theo câu hỏi của một bài kiểm tra trong Training Report của UpLMS Ops: bảng theo câu với lần được tính và tỷ lệ đúng, câu tự luận, phân bố đáp án, bảng theo chủ đề kiến thức, đi sâu tới học viên của một câu hoặc một đáp án, câu đã sửa, lọc ngày và phạm vi xem. Nguồn: PRD LMS-F003 v1.4, US20 (BR20.1 đến BR20.7, AC20.1 đến AC20.6), BR8.6.

## ADDED Requirements

### Requirement: Lối vào bảng theo câu hỏi
Mỗi dòng bài của tab By test và màn chi tiết một bài SHALL có liên kết "View by question". Bấm liên kết SHALL mở khối theo câu hỏi của đúng bài đó trong khung màn chi tiết bài, trên một đường dẫn riêng của bài, giữ bộ lọc đang áp. Breadcrumb SHALL là `Dashboard / Training Report / <Course> / <Test> / View by question`.

#### Scenario: Mở từ tab By test
- **WHEN** người xem đang lọc ngày tháng 10/2026 ở tab By test của khoá K và bấm "View by question" ở dòng bài T
- **THEN** khối theo câu hỏi của bài T mở với cùng khoảng ngày, breadcrumb kết thúc bằng "T / View by question"

#### Scenario: Tải lại giữ màn
- **WHEN** người xem tải lại trang khi đang ở khối theo câu hỏi của bài T
- **THEN** màn mở lại đúng khối theo câu hỏi của bài T với bộ lọc cũ

### Requirement: Quyền và bộ lọc của màn theo câu hỏi
Thanh bộ lọc của màn theo câu hỏi SHALL có Date range, Group, Person, Class, vì khoá và bài đã cố định bởi đường dẫn; ô Class chỉ liệt kê lớp của khoá. Người không có `gr_view_training_report_all` hoặc `gr_view_training_report_branch` và không phải `superadmin` mở thẳng đường dẫn SHALL thấy trang không có quyền.

#### Scenario: Bộ lọc của màn
- **WHEN** người xem mở màn theo câu hỏi của bài T thuộc khoá K
- **THEN** thanh bộ lọc chỉ có Date range, Group, Person, Class, và ô Class chỉ có lớp của khoá K

#### Scenario: Không có quyền
- **WHEN** người không có permission Training Report nào mở thẳng đường dẫn theo câu hỏi của một bài
- **THEN** màn hiện trang không có quyền truy cập, không gọi dữ liệu báo cáo

### Requirement: Bảng theo câu hỏi
Bảng theo câu hỏi SHALL có mỗi câu của bài một dòng, mặc định theo thứ tự trong bài, với các cột Question, Type, Topic, Learners with this question, Correct, Incorrect, Blank, Correct rate. Correct, Incorrect, Blank SHALL là số học viên có kết quả đó trong lần được tính và cộng lại bằng Learners with this question. Correct rate SHALL là Correct chia Learners with this question, một chữ số thập phân, mẫu số 0 hiện "No data".

#### Scenario: Ba số cộng đủ
- **WHEN** người xem xem bất kỳ dòng câu trắc nghiệm nào
- **THEN** Correct cộng Incorrect cộng Blank bằng Learners with this question

### Requirement: Sắp xếp và cách hiện của bảng theo câu hỏi
Bấm tiêu đề cột Correct rate SHALL sắp tăng hoặc giảm, câu tự luận luôn xếp cuối ở cả hai chiều. Nội dung câu dài SHALL được rút gọn và hiện đủ khi rê chuột. Cột Topic SHALL hiện mọi chủ đề của câu, hoặc "No topic" khi câu không có chủ đề. Bảng SHALL có phân trang.

#### Scenario: Thứ tự mặc định và sắp theo tỷ lệ đúng
- **WHEN** người xem mở bảng của bài có câu C1 đến C6, trong đó C5 là tự luận, rồi bấm tiêu đề Correct rate
- **THEN** lúc mở các dòng theo thứ tự C1 đến C6; sau khi bấm, các câu trắc nghiệm sắp theo tỷ lệ đúng và C5 nằm cuối

#### Scenario: Câu không có chủ đề
- **WHEN** câu C3 không thuộc chủ đề nào
- **THEN** cột Topic của dòng C3 hiện "No topic"

### Requirement: Lần được tính và tỷ lệ đúng
Lần được tính của mỗi học viên SHALL là lần có điểm cuối cao nhất, cùng điểm thì lần nộp sau cùng; học viên chưa có lần nào có điểm cuối, hoặc bài không chấm điểm, thì lấy lần nộp sau cùng; học viên chưa nộp lần nào SHALL NOT vào bảng. Bỏ trống SHALL nằm trong mẫu số của Correct rate và ở cột Blank, không ở cột Incorrect. Câu trắc nghiệm trong lần đang chờ chấm SHALL vẫn vào mẫu số.

#### Scenario: Tỷ lệ đúng có bỏ trống
- **WHEN** bài T có câu C1 loại Một lựa chọn; 5 học viên đã nộp; An làm hai lần, lần một 60 điểm C1 sai, lần hai 80 điểm C1 đúng; Bình đúng; Chi bỏ trống C1; Dũng sai; Em có bài chờ chấm phần tự luận và C1 đúng ở lần nộp sau cùng
- **THEN** dòng C1 có Learners with this question 5, Correct 3, Incorrect 1, Blank 1, Correct rate 60.0%

#### Scenario: Hai lần cùng điểm cao nhất
- **WHEN** Phương làm bài T hai lần cùng 70 điểm, lần một C1 đúng, lần hai C1 sai
- **THEN** câu trả lời C1 của Phương được tính là sai, theo lần nộp sau cùng

### Requirement: Câu tự luận ở bảng theo câu hỏi
Dòng câu tự luận SHALL có Learners with this question và Blank như câu khác; Correct và Incorrect SHALL hiện "N/A"; chỗ Correct rate SHALL hiện "Avg x / max", với điểm trung bình một chữ số thập phân trên học viên mà câu đã có điểm cuối, kèm "Pending grading n" là số học viên đã viết câu trả lời mà câu chưa có điểm cuối. Học viên để trống câu SHALL tính vào Blank, không vào Pending grading. Câu tự luận trong bài không bật chấm tay SHALL hiện "Not graded". Câu tự luận SHALL NOT có phân bố đáp án.

#### Scenario: Câu tự luận chấm tay
- **WHEN** câu C5 tự luận điểm tối đa 10 trong bài chấm tay; 5 học viên có C5 trong lần được tính; 3 người đã được duyệt điểm 8, 6, 10; 1 người chưa duyệt; 1 người để trống
- **THEN** dòng C5 hiện Learners with this question 5, Blank 1, Correct và Incorrect "N/A", "Avg 8.0 / 10" và "Pending grading 1", không có nút mở phân bố đáp án

#### Scenario: Bài không bật chấm tay
- **WHEN** câu C6 tự luận thuộc bài không bật chấm tay
- **THEN** dòng C6 hiện "Not graded" ở chỗ Correct rate

### Requirement: Phân bố đáp án
Câu Đúng/Sai, Một lựa chọn và Nhiều lựa chọn SHALL mở được phân bố đáp án ngay trong bảng: mỗi đáp án một dòng với số học viên đã chọn trong lần được tính và thanh tỷ lệ trên Learners with this question, đáp án đúng được đánh dấu, thêm một dòng Blank. Với câu Nhiều lựa chọn, một học viên SHALL được đếm ở mỗi đáp án đã chọn. Câu Ghép, Chọn từ, Điền từ, Kéo thả và câu tự luận SHALL NOT có phân bố đáp án.

#### Scenario: Phân bố của C1
- **WHEN** dữ liệu như scenario "Tỷ lệ đúng có bỏ trống"; C1 có bốn đáp án A, B, C, D, đáp án đúng là B; An, Bình, Em chọn B, Dũng chọn A; người xem mở phân bố của C1
- **THEN** phân bố hiện B 3 được đánh dấu đúng, A 1, C 0, D 0, Blank 1

#### Scenario: Câu không có phân bố
- **WHEN** người xem xem dòng câu loại Điền từ
- **THEN** dòng có Correct rate nhưng không có nút mở phân bố đáp án

### Requirement: Bảng theo chủ đề
Màn theo câu hỏi SHALL có bảng By topic với các cột Topic, Questions, Correct rate, tính trên mọi câu trắc nghiệm của bài, không phụ thuộc trang đang xem của bảng câu. Correct rate của một chủ đề SHALL bằng tổng số câu trả lời đúng chia tổng số câu có trong lần được tính, gồm cả câu bỏ trống, của các câu trắc nghiệm thuộc chủ đề. Câu thuộc nhiều chủ đề SHALL được tính vào mỗi chủ đề; câu không có chủ đề gộp vào dòng "No topic".

#### Scenario: Câu thuộc hai chủ đề
- **WHEN** dữ liệu như scenario "Phân bố của C1"; C1 thuộc chủ đề Bán hàng; C2 loại Một lựa chọn thuộc hai chủ đề Bán hàng và Sản phẩm, 5 học viên có câu, 2 người đúng; C3 không có chủ đề
- **THEN** chủ đề Bán hàng có Correct rate 50.0%, chủ đề Sản phẩm 40.0%, và dòng "No topic" ở cuối gồm C3

#### Scenario: Câu tự luận không vào bảng chủ đề
- **WHEN** câu tự luận C5 thuộc chủ đề Sản phẩm
- **THEN** Questions và Correct rate của chủ đề Sản phẩm không tính C5

### Requirement: Thứ tự và ghi chú của bảng theo chủ đề
Bảng By topic SHALL sắp theo Correct rate tăng dần, dòng "No topic" luôn ở cuối, không phân trang, và có ghi chú "Choice questions only. A question in several topics counts in each." dưới bảng.

#### Scenario: Thứ tự chủ đề
- **WHEN** dữ liệu như scenario "Câu thuộc hai chủ đề"
- **THEN** bảng By topic có thứ tự Sản phẩm 40.0%, Bán hàng 50.0%, rồi "No topic"

### Requirement: Đi sâu từ một câu
Bấm nội dung câu hoặc số Learners with this question SHALL mở drawer học viên của câu ở bộ lọc All, số dòng bằng Learners with this question. Bấm số Correct, Incorrect, Blank hoặc Pending grading SHALL mở drawer sẵn ở kết quả đó. Bộ lọc Result chọn một SHALL là All, Correct, Incorrect, Blank với câu trắc nghiệm, và All, Graded, Pending grading, Not graded, Blank với câu tự luận. Số bằng 0 trong bảng câu SHALL NOT bấm được.

#### Scenario: Mọi học viên của C1 rồi lọc Incorrect
- **WHEN** dữ liệu như scenario "Phân bố của C1"; người có phạm vi toàn công ty bấm C1, rồi chọn Incorrect
- **THEN** lúc mở drawer ở All có 5 dòng theo thứ tự An chọn B, Correct; Bình chọn B, Correct; Chi Blank; Dũng chọn A, Incorrect; Em chọn B, Correct
- **AND** sau khi chọn Incorrect còn 1 dòng Dũng

#### Scenario: Bấm số Blank
- **WHEN** người xem bấm số Blank 1 của C1
- **THEN** drawer mở sẵn ở Blank với 1 dòng Chi

#### Scenario: Drawer của câu tự luận
- **WHEN** dữ liệu như scenario "Câu tự luận chấm tay"; người xem bấm C5, rồi chọn Pending grading
- **THEN** lúc mở drawer có 5 dòng với Result 8, 6, 10, Pending grading và Blank, cột Selected answer hiện câu trả lời đã viết; sau khi chọn Pending grading còn 1 dòng
- **AND** bấm số Pending grading 1 ở bảng thì drawer mở sẵn ở Pending grading

### Requirement: Drawer học viên của câu hỏi
Drawer học viên của câu hoặc của đáp án SHALL mở bên phải trên màn đang xem, tiêu đề ghi câu và lựa chọn đã bấm, có các cột Full name, Group, Class, Selected answer, Result, sắp theo họ tên, có phân trang và nút Export Excel. Lọc ra rỗng SHALL hiện câu "No data matches the filters. Try removing some filters.". Trạng thái drawer SHALL nằm trên URL.

#### Scenario: Tiêu đề drawer
- **WHEN** người xem bấm số Incorrect 1 của C1
- **THEN** tiêu đề drawer ghi Q1, Incorrect và 1

#### Scenario: Tải lại khi đang mở drawer
- **WHEN** người xem tải lại trang khi drawer của C1 đang ở bộ lọc Incorrect
- **THEN** màn mở lại cùng drawer với cùng bộ lọc drawer và bộ lọc màn

### Requirement: Đi sâu từ một đáp án
Bấm một đáp án hoặc dòng Blank trong phân bố đáp án SHALL mở drawer liệt kê học viên đã chọn đáp án đó hoặc bỏ trống câu, cùng cột và cách hiện như drawer của một câu, SHALL NOT có bộ lọc Result. Đáp án không ai chọn SHALL vẫn bấm được và drawer báo không có dữ liệu với câu của lý do bị lọc hết.

#### Scenario: Theo đáp án và dòng Blank
- **WHEN** dữ liệu như scenario "Phân bố của C1"; người xem bấm đáp án B, rồi dòng Blank, rồi đáp án C
- **THEN** đáp án B có 3 dòng An, Bình, Em và không có bộ lọc Result; dòng Blank có 1 dòng Chi; đáp án C hiện "No data matches the filters. Try removing some filters."

### Requirement: Đáp án đã chọn trong drawer
Cột Selected answer SHALL hiện đúng câu trả lời của lần được tính: Một lựa chọn, Đúng/Sai hiện đáp án đã chọn; Nhiều lựa chọn liệt kê mọi đáp án đã chọn; Ghép hiện các cặp đã ghép; Chọn từ, Điền từ, Kéo thả hiện nội dung từng chỗ trống; tự luận hiện câu trả lời đã viết; bỏ trống hiện "—". Nội dung dài SHALL được rút gọn và hiện đủ khi rê chuột.

#### Scenario: Câu Nhiều lựa chọn
- **WHEN** Giang chọn hai đáp án A và C của câu Nhiều lựa chọn C7 và hệ thống chấm câu là sai
- **THEN** dòng của Giang trong drawer C7 có Selected answer gồm A và C, Result Incorrect

### Requirement: Kết quả trong drawer
Cột Result SHALL hiện Correct, Incorrect hoặc Blank với câu trắc nghiệm; điểm của câu, Pending grading, Not graded hoặc Blank với câu tự luận. Bấm họ tên SHALL theo hành vi hồ sơ học tập hiện có của Dashboard.

#### Scenario: Câu tự luận ở bài không chấm tay
- **WHEN** người xem bấm câu tự luận C6 của bài không bật chấm tay
- **THEN** mọi dòng đã viết câu trả lời có Result "Not graded", dòng để trống có Result "Blank"

### Requirement: Câu đã sửa và lọc ngày ở bảng theo câu hỏi
Câu được sửa nội dung sau khi đã có người làm SHALL vẫn tính theo mã câu, hiện nội dung hiện tại, kèm ghi chú "This question was edited after learners answered it." khi phản hồi cho biết câu đã sửa. Khi lọc ngày ghi danh, bảng SHALL giữ mọi câu của bài, cột đếm hiện 0 và tỷ lệ hiện "No data" khi không có học viên khớp; bảng chủ đề giữ mọi chủ đề theo cùng cách.

#### Scenario: Câu đã sửa và lọc tháng 10
- **WHEN** dữ liệu như scenario "Tỷ lệ đúng có bỏ trống"; nội dung C1 được sửa sau khi 5 người đã làm; chỉ An và Bình ghi danh trong tháng 10/2026; người xem lọc từ 01/10/2026 đến 31/10/2026
- **THEN** dòng C1 hiện nội dung mới kèm ghi chú câu đã sửa, Learners with this question 2, Correct rate 100.0%; mọi câu của bài vẫn có dòng
- **AND** bấm C1 thì drawer có 2 dòng An và Bình

#### Scenario: Không còn học viên khớp
- **WHEN** khoảng ngày đang lọc không có lượt nào của bài T
- **THEN** mọi câu của bài T vẫn có dòng với số đếm 0 và Correct rate "No data"

### Requirement: Phạm vi xem ở bảng theo câu hỏi
Bảng câu, phân bố đáp án, bảng chủ đề và mọi drawer SHALL chỉ tính học viên có lượt khớp trong phạm vi xem và bộ lọc của màn. Người có quyền Training Report, kể cả phạm vi nhánh, SHALL thấy đáp án đã chọn của từng học viên trong phạm vi.

#### Scenario: Quản lý phạm vi nhánh
- **WHEN** dữ liệu như scenario "Phân bố của C1"; Minh có phạm vi nhánh, quản lý nhóm A; trong 5 học viên chỉ Chi và Dũng thuộc nhóm A; Minh bấm C1, rồi chọn Correct
- **THEN** dòng C1 của Minh có Learners with this question 2, Blank 1, Correct rate 0.0%; drawer lúc mở có 2 dòng Chi và Dũng kèm đáp án A của Dũng
- **AND** sau khi chọn Correct drawer hiện "No data matches the filters. Try removing some filters."

### Requirement: Bài không mở được ở bảng theo câu hỏi
Khi bài trên đường dẫn không tồn tại hoặc không thuộc khoá trên đường dẫn, màn SHALL hiện câu không tìm thấy bài thay cho khối số liệu và không có thông báo lỗi bật lên. Khi bài nằm ngoài phạm vi xem, màn SHALL hiện câu ngoài phạm vi của shell.

#### Scenario: Bài không thuộc khoá
- **WHEN** người xem mở đường dẫn theo câu hỏi với mã bài không thuộc khoá trên đường dẫn
- **THEN** màn hiện câu không tìm thấy bài và không có thông báo lỗi bật lên

### Requirement: Dữ liệu giả của bảng theo câu hỏi nhất quán
Nguồn giả SHALL tính từ cùng seed với các màn Training khác và giữ: ba số Correct, Incorrect, Blank cộng bằng Learners with this question; số dòng drawer bằng con số đã bấm; số ở các đáp án của câu Một lựa chọn, Đúng/Sai cộng Blank bằng Learners with this question; Learners with this question không vượt Done cộng Pending grading của bài; mẫu số 0 cho tỷ lệ `null`. Seed SHALL có một bài dựng đúng dữ liệu AC20.1 đến AC20.6.

#### Scenario: Số dòng drawer bằng con số
- **WHEN** người kiểm thử bấm lần lượt mọi số đếm khác 0 và mọi đáp án của bài dựng theo AC20 từ nguồn giả
- **THEN** mỗi drawer có số dòng bằng con số đã bấm
