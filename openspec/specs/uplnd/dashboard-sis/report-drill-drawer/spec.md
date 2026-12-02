# uplnd/dashboard-sis/report-drill-drawer Specification

## Purpose
Một cách đi sâu chung cho mọi màn báo cáo: bấm một con số thì danh sách người hoặc lượt tạo nên con số đó mở trong drawer trên màn đang xem, có bộ lọc chọn một, phân trang và xuất, không rời màn.

## Requirements

### Requirement: Drawer mở trên màn đang xem
Bấm một con số đi sâu được SHALL mở drawer bên phải trên màn đang xem, không chuyển trang. Drawer có tiêu đề ghi đối tượng và con số đã bấm, danh sách có phân trang, nút Export Excel và nút đóng. Đóng drawer thì màn giữ nguyên tab, bộ lọc và trang của bảng. Nguồn: BR8.6, US8 bảng giao diện.

#### Scenario: Mở rồi đóng drawer
- **WHEN** người xem ở chi tiết nhóm P bấm số Overdue 4 rồi đóng drawer
- **THEN** drawer có tiêu đề "Overdue enrollments: 4" khi mở, và sau khi đóng màn vẫn ở chi tiết nhóm P với bộ lọc như trước

### Requirement: Bộ lọc chọn một trong drawer
Khi màn cấu hình bộ lọc cho loại con số đã bấm, drawer SHALL có bộ lọc chọn một gồm All và các loại kết quả tạo nên dòng đó, mở sẵn ở loại đã bấm. Đổi bộ lọc thì danh sách tải lại trong cùng phạm vi xem và bộ lọc của màn, và tiêu đề ghi số dòng của lựa chọn mới. Loại con số không có cấu hình bộ lọc thì drawer không có bộ lọc. Nguồn: BR8.6, AC8.8.

#### Scenario: Đổi sang All
- **WHEN** drawer đang mở ở loại Done với 6 dòng và người xem chọn All
- **THEN** danh sách tải lại với mọi dòng của đối tượng đó

#### Scenario: Con số không có bộ lọc
- **WHEN** người xem bấm một con số mà loại của nó không có cấu hình bộ lọc
- **THEN** drawer mở không có bộ lọc chọn một

### Requirement: Trạng thái drawer trên đường dẫn
Drawer đang mở, loại con số và lựa chọn của bộ lọc chọn một SHALL nằm trên đường dẫn, nên tải lại trang vẫn mở lại đúng drawer, và nút Back của trình duyệt đóng drawer. Nguồn: FE D2, D15, BR8.6.

#### Scenario: Tải lại khi drawer đang mở
- **WHEN** drawer đang mở ở lựa chọn All và người xem tải lại trang
- **THEN** màn mở lại với drawer ở đúng con số và lựa chọn All

### Requirement: Số dòng bằng con số đã bấm
Khi mở ở loại đã bấm, số dòng của drawer SHALL bằng con số đã bấm trên màn, vì cả hai lấy từ cùng điều kiện của hệ thống. Nguồn: BR5.3, BR0.14.

#### Scenario: Mở từ một con số
- **WHEN** người xem bấm con số 4
- **THEN** drawer có tổng 4 dòng
