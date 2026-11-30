# Spec Delta

## Purpose

Xuất Excel đúng dữ liệu đang xem ở mọi màn, tab và drawer của Organization Report và Training Report: nút xuất, màn chờ huỷ được, nội dung và tên file, báo lỗi và vượt giới hạn dòng. Nguồn: PRD LMS-F003 v1.4, US9 (BR9.1 đến BR9.6), BR0.28.

## ADDED Requirements

### Requirement: Nút Export Excel ở mọi màn, tab và drawer
Mỗi màn của Organization Report và Training Report, mỗi tab của chi tiết khoá, màn chi tiết bài, màn theo câu hỏi và mỗi drawer đi sâu SHALL có một nút "Export Excel". Nút SHALL bật khi phần đang xem có dữ liệu, và mờ khi phần đó đang tải, rỗng, ngoài phạm vi, không tìm thấy, hoặc người xem chưa phụ trách nhánh nào. Trỏ vào nút SHALL hiện tooltip "Exports the data shown with the current filters, including all pages. Clear the filters to export all data for what you're viewing.".

#### Scenario: Màn có dữ liệu
- **WHEN** người xem mở tổng quan Organization Report có số liệu
- **THEN** nút Export Excel bật và có tooltip trên

#### Scenario: Màn bị lọc hết
- **WHEN** bộ lọc làm phần số liệu của màn rỗng với lý do `FILTERED_OUT`
- **THEN** nút Export Excel mờ và không bấm được

### Requirement: Xuất ngay theo đúng phần đang xem
Bấm Export Excel SHALL xuất ngay, không hỏi lựa chọn, theo đối tượng đang mở (nhóm, khoá, lớp, bài, câu), tab đang mở, bộ lọc màn, ô tìm, bộ lọc chọn một của drawer hoặc của danh sách, và phạm vi xem. Bảng và danh sách SHALL được xuất đủ mọi trang. Xuất từ drawer SHALL chỉ xuất danh sách của drawer.

#### Scenario: Xuất danh sách nhiều trang
- **WHEN** chi tiết nhóm A đang lọc Course K và khoảng ngày 01/10/2026 đến 31/10/2026, danh sách người có 45 dòng trên 3 trang và người xem bấm Export Excel
- **THEN** file có các chỉ số bằng trên màn và danh sách đủ 45 dòng

#### Scenario: Xuất từ drawer
- **WHEN** người xem đang mở drawer Not attempted 4 của Section Test 1 và bấm Export Excel trong drawer
- **THEN** file có đúng 4 dòng của drawer

#### Scenario: Xoá bộ lọc rồi xuất
- **WHEN** người xem đang ở chi tiết nhóm A, bấm "Clear filters" rồi bấm Export Excel
- **THEN** màn vẫn là chi tiết nhóm A, file tính trên mọi lượt của nhóm A và phần đầu file ghi không có bộ lọc

### Requirement: Màn chờ xuất huỷ được
Trong lúc chuẩn bị file, màn SHALL hiện màn chờ phủ màn đang xem, kể cả drawer, với câu "Preparing data for export. Please wait." và chỉ một nút "Cancel", và SHALL chặn bấm xuất lần nữa. Xong thì file SHALL tự tải về và màn chờ đóng. Bấm Cancel hoặc rời màn trong lúc chờ SHALL NOT tạo file.

#### Scenario: Xuất xong
- **WHEN** người xem bấm Export Excel và dữ liệu chuẩn bị xong
- **THEN** file tải về và màn chờ đóng

#### Scenario: Huỷ khi đang chờ
- **WHEN** người xem bấm Cancel trong lúc màn chờ đang hiện
- **THEN** màn chờ đóng, không có file nào được tải về và màn giữ nguyên trạng thái trước khi xuất

### Requirement: Nội dung file xuất
File SHALL có phần đầu gồm thời điểm cập nhật, đối tượng đã xuất, bộ lọc đã áp và người xuất; khi lọc ngày ghi danh, thêm khoảng ngày, câu ghi chú và số lượt bị loại vì không có ngày ghi danh. Sau phần đầu là các bảng số liệu. Tên cột và giá trị SHALL bằng tiếng Việt và lấy nguyên từ dữ liệu xuất, không dịch hay làm tròn lại ở Frontend.

#### Scenario: Phần đầu khi lọc ngày
- **WHEN** người xem xuất màn đang lọc ngày ghi danh 01/10/2026 đến 31/10/2026 có 2 lượt bị loại vì không có ngày ghi danh
- **THEN** các dòng đầu file ghi thời điểm cập nhật, bộ lọc, khoảng ngày kèm câu ghi chú và số 2 lượt bị loại, trước bảng số liệu

#### Scenario: Giá trị đặc biệt
- **WHEN** người xem xuất danh sách học viên của lớp L1 có ô chưa làm, chờ chấm, điểm 0 và một tỷ lệ có mẫu số 0
- **THEN** file ghi "Chưa làm", "Chờ chấm", "0" và "Không có dữ liệu"

### Requirement: Tên file xuất
Tên file SHALL gồm tên loại dashboard và thời điểm cập nhật theo dạng "<Dashboard type> yyyy-mm-dd HHmm.xlsx", ví dụ "Organization Report 2026-11-12 0200.xlsx".

#### Scenario: Tên file Training Report
- **WHEN** người xem xuất một màn Training Report có thời điểm cập nhật 14:05 ngày 26/11/2026
- **THEN** file tải về có tên "Training Report 2026-11-26 1405.xlsx"

### Requirement: Lỗi xuất và vượt giới hạn dòng
Khi lấy dữ liệu hoặc dựng file thất bại, màn SHALL đóng màn chờ, báo "Couldn't export the file. Please try again." và SHALL NOT tạo file. Khi dữ liệu vượt giới hạn số dòng của file, màn SHALL báo "The data has more rows than an export file allows. Narrow the filters and export again." và SHALL NOT tạo file thiếu dòng.

#### Scenario: Xuất lỗi
- **WHEN** lần lấy dữ liệu xuất thất bại
- **THEN** màn chờ đóng, màn báo "Couldn't export the file. Please try again." và không có file

#### Scenario: Vượt giới hạn
- **WHEN** danh sách theo bộ lọc có số dòng vượt giới hạn của file xuất
- **THEN** màn báo câu vượt giới hạn và không có file

### Requirement: Dữ liệu xuất giả nhất quán với màn
Trong đợt này, dữ liệu xuất SHALL lấy từ nguồn giả có cùng hình dạng với dữ liệu xuất của Backend, tính từ cùng seed và cùng bộ lọc với màn, nên mỗi con số và số dòng trong file SHALL bằng trên màn. Nguồn giả SHALL cho thử được lỗi xuất, vượt giới hạn và chờ lâu để huỷ.

#### Scenario: Số trong file bằng trên màn
- **WHEN** người kiểm thử xuất khối chỉ số và bảng của tab By class từ nguồn giả
- **THEN** mỗi con số và số dòng của file bằng con số và số dòng trên màn
