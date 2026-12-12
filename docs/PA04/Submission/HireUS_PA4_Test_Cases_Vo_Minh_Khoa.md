# TÀI LIỆU KIỂM THỬ — CV BUILDER & SEEKERBOT

- **Dự án** HireUS Tools
- **Thành viên** Võ Minh Khoa · **MSSV** 24120194
- **Phân hệ** CV Builder & SeekerBot
- **Ngày kiểm thử** 12/12/2026 (UTC+7)
- **Môi trường** HireUS chạy cục bộ tại `http://localhost:3014/cv-builder`, dùng Microsoft Edge 158.0.4370.61.

## 2.1. Danh sách các test case

| STT | Tên test case | Đối tượng test | Ý nghĩa |
| --- | --- | --- | --- |
| 1 | TC-CV-01 — Tạo, chỉnh sửa, lưu và mở lại CV | Danh sách CV, trình chỉnh sửa, tự điền từ hồ sơ, chọn mẫu và lưu CV | Kiểm tra thông tin tự điền, cảnh báo email sai và khả năng mở lại đúng nội dung, mẫu đã lưu. |
| 2 | TC-CV-02 — Sử dụng và duyệt gợi ý SeekerBot | Khung trò chuyện, gợi ý viết lại mô tả dự án và bản xem trước CV | Kiểm tra nội dung CV chỉ đổi sau khi người dùng chấp nhận gợi ý, kể cả khi đã sửa câu đề xuất trước đó. |
| 3 | TC-CV-03 — Xem trước và xuất CV thành PDF | Xem trước khi in và xuất PDF trên cả ba mẫu CV | Đối chiếu bố cục, số trang, nội dung tiếng Việt của tệp tải về và kiểm tra trường hợp CV trống. |

## 2.2. Đặc tả các test case

### 2.2.1. Test case 1 — TC-CV-01

| Trường | Nội dung |
| --- | --- |
| **Test case** | Tạo, chỉnh sửa, lưu và mở lại CV. |
| **Related Use case** | UC-CV-01 — Tạo, chỉnh sửa và xem trước CV.<br>UC-CV-02 — Lưu và mở lại CV.<br>UC-CV-03 — Chọn mẫu trình bày CV. |
| **Context** | Mở **CV của tôi** trong một hồ sơ trình duyệt thử chưa có CV. Mở **Developer**, bật **Lưu cục bộ — Development** và đặt **Profile mô phỏng** thành **Đầy đủ thông tin**. Đây là dữ liệu mẫu có sẵn trong môi trường thử. Việc lưu vào tài khoản cần luồng đăng nhập và dịch vụ lưu CV theo tài khoản. |
| **Input Data** | **Giá trị tự điền:** Nguyễn An Demo, `nguyen.an@example.test`, `0900 111 222`.<br>**Thông tin nhập:** Nguyễn Minh An, Frontend Intern, TP. Hồ Chí Minh, `minh.an@example.test`, `0900000001`. Email sai để thử: `email-khong-hop-le`.<br>**Tóm tắt lần đầu:** “Ứng tuyển thực tập Frontend; đã xây dựng giao diện React cho đồ án học phần.”<br>**Học vấn:** Trường Đại học Minh Họa, Cử nhân Công nghệ thông tin, 2023 — 2027.<br>**Dự án 1:** Website đặt sân cầu lông. Công nghệ React, TypeScript. Mô tả “Xây dựng giao diện đặt sân cho đồ án môn học.”<br>**Dự án 2:** Hệ thống quản lý thư viện. Công nghệ TypeScript, Git. Mô tả “Xây dựng chức năng tìm kiếm sách.”<br>**Kỹ năng:** React, TypeScript, Git.<br>**Mẫu:** Engineering & Projects.<br>**Tóm tắt lần hai:** “Ứng tuyển thực tập Frontend; thực hành thiết kế giao diện với React và TypeScript.” |
| **Expected Output** | Họ và tên, email và điện thoại được tự điền vào các ô còn trống. Email sai hiển thị lỗi tại ô nhập. Bản xem trước phản ánh nội dung đã sửa và đổi bố cục khi chọn mẫu. Sau mỗi lần lưu, mở lại CV thấy đúng nội dung và mẫu. Tải lại trang hoặc đổi hồ sơ nguồn vẫn giữ các trường đã lưu. Theo PA02, thông tin tự điền phải lấy từ hồ sơ của tài khoản đang đăng nhập, và CV cùng mẫu phải được lưu và mở đúng theo tài khoản (FR-CV-01, FR-CV-04, BR-CV-09). |
| **Test steps** | 1. Tại **CV của tôi**, chọn **Tạo CV mới**, giữ lựa chọn **CV trống**. So tên, email và điện thoại với ba giá trị tự điền trong bảng.<br>2. Đổi tên thành **Nguyễn Minh An**, nhập email sai rồi chuyển sang ô **Tiêu đề nghề nghiệp** để kiểm tra cảnh báo. Sửa email và điền các thông tin còn lại. Dùng **Thêm học vấn**, **Thêm dự án** và **Thêm kỹ năng** để nhập các mục đã liệt kê.<br>3. Chọn **Engineering & Projects** trong danh sách **Mẫu**. Kiểm tra dự án đặt sân trên bản xem trước, bấm **Lưu CV** và đọc trạng thái lưu.<br>4. Quay về **CV của tôi** và kiểm tra thẻ **Nguyễn Minh An**. Trong **Developer**, đổi Profile mô phỏng sang **Thiếu một số trường**, tải lại danh sách và chọn **Chỉnh sửa**. Tải lại trình chỉnh sửa rồi so dữ liệu và mẫu với lần lưu đầu.<br>5. Thay câu tóm tắt bằng nội dung lần hai, bấm **Lưu CV** và mở lại từ danh sách. Đối chiếu câu mới và các mục còn lại. |
| **Actual Output** | CV mới hiển thị đủ tên, email và điện thoại của **Nguyễn An Demo**. Khi rời ô email sai, giao diện hiện “Email chưa đúng định dạng.”. Lần lưu đầu hiện **Đã lưu cục bộ** và danh sách báo **1 CV đã lưu**, với tên **Nguyễn Minh An** và mẫu **Engineering & Projects**. Sau khi đổi hồ sơ mô phỏng, tải lại và mở CV, kiểm tra thấy liên hệ, học vấn, thứ tự hai dự án, ba kỹ năng, tóm tắt và mẫu vẫn khớp. Mở lại sau lần lưu thứ hai thấy đúng câu tóm tắt đã sửa. Cả năm bước lưu cục bộ đều đạt. Bản chạy thử mới hỗ trợ hồ sơ mô phỏng và lưu cục bộ, nên chưa đáp ứng các tiêu chí bắt buộc về tự điền từ hồ sơ đăng nhập và lưu, mở CV theo tài khoản. Chưa thực hiện được các thao tác đó với tài khoản thật. |
| **Result** | **Failed** |

**Hình ảnh minh chứng**

![Bước 1 — CV trống hiển thị tên, email và điện thoại từ hồ sơ mô phỏng](./images/khoa/tc-cv-01/cv01-01-autofill.png)

![Bước 2 — Cảnh báo hiển thị tại trường Email sau khi nhập sai định dạng](./images/khoa/tc-cv-01/cv01-05-invalid-email.png)

![Bước 3 — Trạng thái Đã lưu cục bộ và mẫu Engineering & Projects](./images/khoa/tc-cv-01/cv01-02-saved.png)

![Bước 4 — Danh sách hiển thị một CV tên Nguyễn Minh An cùng mẫu đã chọn](./images/khoa/tc-cv-01/cv01-03-dashboard.png)

![Bước 5 — CV mở lại với tóm tắt đã sửa và mẫu Engineering & Projects](./images/khoa/tc-cv-01/cv01-04-reopened.png)

### 2.2.2. Test case 2 — TC-CV-02

| Trường | Nội dung |
| --- | --- |
| **Test case** | Sử dụng và duyệt gợi ý SeekerBot. |
| **Related Use case** | UC-CV-04 — Nhận và duyệt gợi ý từ SeekerBot. |
| **Context** | Từ **CV của tôi**, mở **Chỉnh sửa** ở CV giả **Nguyễn Minh An** đã lưu ở TC-CV-01. CV có hai dự án với mô tả gốc. Giữ chế độ lưu cục bộ để kiểm tra lại CV sau khi duyệt. SeekerBot kết nối DeepSeek thật qua máy chủ NestJS của HireUS trong môi trường thử. |
| **Input Data** | **Dự án đích:** Website đặt sân cầu lông, công nghệ React và TypeScript, mô tả gốc “Xây dựng giao diện đặt sân cho đồ án môn học.”<br>**Dự án đối chiếu:** Hệ thống quản lý thư viện, mô tả gốc “Xây dựng chức năng tìm kiếm sách.”<br>**Ô yêu cầu trống:** để nguyên khi mở khung SeekerBot.<br>**Yêu cầu thăm dò:** “Hãy viết lại mô tả dự án Website đặt sân cầu lông để thể hiện rõ công việc đã thực hiện. Không thêm số liệu hoặc thành tích chưa được cung cấp.”<br>**Yêu cầu dùng để duyệt:** “Hãy đề xuất một câu thay thế hoàn chỉnh cho mô tả dự án Website đặt sân cầu lông. Dữ kiện đã xác nhận: tôi xây dựng giao diện đặt sân cho đồ án môn học bằng React và TypeScript. Viết một câu từ các dữ kiện này, không thêm công việc, số liệu hoặc thành tích.”<br>**Câu sửa trước khi chấp nhận:** “Xây dựng giao diện đặt sân cầu lông bằng React và TypeScript cho đồ án môn học.” |
| **Expected Output** | Khi ô yêu cầu trống, nút gửi bị khóa. Với yêu cầu đủ dữ kiện, gợi ý nằm cạnh mô tả dự án đặt sân và chỉ sử dụng công việc, công nghệ đã xác nhận. Nội dung CV giữ nguyên khi đang chờ duyệt, khi bỏ qua hoặc đang sửa câu đề xuất. Sau khi chấp nhận, chỉ mô tả dự án đặt sân thay đổi trên trình chỉnh sửa và bản xem trước. Mở lại CV cục bộ vẫn thấy câu đã duyệt. Khi dịch vụ lỗi, giao diện báo lỗi, cho thử lại và giữ nguyên CV. |
| **Test steps** | 1. Mở SeekerBot, ghi nhận hai mô tả gốc trong CV và kiểm tra nút gửi khi ô yêu cầu trống.<br>2. Gửi yêu cầu thăm dò, đọc phản hồi và kiểm tra CV. Trong lượt gặp lỗi, kiểm tra thông báo và thử lại cùng yêu cầu sau khi kết nối được khôi phục.<br>3. Gửi yêu cầu dùng để duyệt. Tìm phần **SeekerBot đề xuất thay thế** dưới mô tả dự án đặt sân và so câu đề xuất với hai mô tả đang hiển thị trong bản xem trước.<br>4. Bấm **Bỏ qua**. Kiểm tra thông báo và xác nhận cả hai mô tả giữ nguyên.<br>5. Gửi lại yêu cầu dùng để duyệt. Điền câu đã chuẩn bị vào **Nội dung thay thế**. Kiểm tra mô tả trong CV vẫn là câu gốc trước khi bấm **Chấp nhận gợi ý**. Sau khi bấm, so mô tả hai dự án và các mục liên hệ, học vấn, tóm tắt, kỹ năng. Kiểm tra câu mới trên bản xem trước.<br>6. Bấm **Lưu CV**, về **CV của tôi** và chọn **Chỉnh sửa** để kiểm tra câu đã duyệt. |
| **Actual Output** | Nút gửi bị vô hiệu hóa khi ô trống và hệ thống không gửi yêu cầu. Lượt thăm dò đầu trả **HTTP 502**. Giao diện báo dịch vụ chưa khả dụng, cho thử lại và giữ nguyên CV. Lượt thăm dò lại trả **HTTP 200** cùng nhận xét đề nghị làm rõ phần việc, chưa có câu thay thế. Hai lượt dùng để duyệt đều trả **HTTP 200** và đề xuất đúng dự án đặt sân: “Xây dựng giao diện đặt sân cho đồ án môn học bằng React và TypeScript.” Nội dung CV giữ nguyên khi chờ, khi bấm **Bỏ qua** và khi sửa câu đề xuất trước lúc duyệt. Sau **Chấp nhận gợi ý**, bản xem trước hiện đúng câu sửa. Mô tả thư viện vẫn là “Xây dựng chức năng tìm kiếm sách.”, các mục còn lại giữ nguyên và câu đã duyệt vẫn xuất hiện khi mở lại CV. |
| **Result** | **Passed** |

**Hình ảnh minh chứng**

![Bước 1 — Hai mô tả dự án trước khi gửi yêu cầu](./images/khoa/tc-cv-02/cv02-01-before.png)

![Bước 1 — Nút gửi bị vô hiệu hóa khi ô yêu cầu trống](./images/khoa/tc-cv-02/cv02-05-empty.png)

![Bước 3 — Đề xuất chờ duyệt dưới mô tả dự án đặt sân, bản xem trước còn giữ câu gốc](./images/khoa/tc-cv-02/cv02-02-pending.png)

![Minh chứng bổ sung cho bước 3 — Yêu cầu đã gửi và câu đề xuất từ một lượt DeepSeek riêng](./images/khoa/tc-cv-02/cv02-07-prompt-response.png)

![Bước 4 — Thông báo đã bỏ qua gợi ý và hai mô tả vẫn giữ nguyên](./images/khoa/tc-cv-02/cv02-03-rejected.png)

![Bước 5 — Bản xem trước sau khi duyệt, chỉ có mô tả dự án đặt sân thay đổi](./images/khoa/tc-cv-02/cv02-04-accepted.png)

### 2.2.3. Test case 3 — TC-CV-03

| Trường | Nội dung |
| --- | --- |
| **Test case** | Xem trước và xuất CV thành PDF. |
| **Related Use case** | UC-CV-09 — Xem trước bố cục trang in và xuất PDF.<br>UC-CV-03 — Chọn mẫu trình bày CV. |
| **Context** | Mở bản CV giả **Nguyễn Minh An** sau lần lưu thứ hai của TC-CV-01. Trình duyệt cho phép tải tệp. Chuẩn bị một phiên trình duyệt riêng để thử CV trống. |
| **Input Data** | **CV gốc:** thông tin, học vấn, hai dự án, ba kỹ năng và tóm tắt lần hai của TC-CV-01.<br>**Mô tả mới cho dự án đặt sân:** “Thiết kế biểu mẫu đặt sân và hiển thị phản hồi lỗi rõ ràng.”<br>**Sáu mục kinh nghiệm** theo thứ tự: Nhóm thực hành Biểu mẫu (01/2026), Nhóm thực hành Thư viện (02/2026), Nhóm thực hành Hồ sơ (03/2026), Nhóm thực hành Lịch đặt (04/2026), Nhóm thực hành Thống kê (05/2026), Nhóm thực hành Tra cứu (06/2026). Mỗi mục có vai trò **Phát triển giao diện** và ba dòng sau trong ô **Trách nhiệm và kết quả**:<br>• Thiết kế bố cục tiếng Việt có dấu cho trang tổng quan và màn hình tra cứu.<br>• Xây dựng bộ lọc, hỗ trợ điều hướng bằng bàn phím và kiểm tra trạng thái trống.<br>• Kiểm tra hiển thị trên điện thoại và máy tính, ghi lại các lỗi đã tái hiện.<br>**Liên kết:** Portfolio kiểm thử, URL `https://example.test/portfolio-pa4`.<br>**Mẫu theo thứ tự kiểm tra:** Modern Professional, Engineering & Projects, Classic Professional. |
| **Expected Output** | Bản xem trước và PDF thể hiện đúng mẫu và nội dung vừa sửa. Tệp tải trực tiếp, mở được và có số trang khớp màn hình xem trước khi in, khổ A4 dọc. Đọc được tiếng Việt và đủ các dấu đầu dòng. Dữ liệu không mất, cắt chữ, lặp hoặc bị chồng lấn. Tệp chỉ chứa nội dung CV. Sau khi đóng màn hình xem trước, mô tả mới, sáu mục kinh nghiệm và mẫu vẫn giữ nguyên. CV trống được hướng dẫn quay lại nhập nội dung và chưa thể xuất. |
| **Test steps** | 1. Thay mô tả dự án đặt sân. Dùng **Thêm kinh nghiệm** để tạo sáu mục theo dữ liệu trên và **Thêm liên kết** để nhập tên cùng URL. Bấm **Lưu CV** và kiểm tra câu mới trên bản xem trước trực tiếp.<br>2. Chọn mẫu đầu tiên rồi bấm **In** để mở màn hình **Xem trước khi in**. Kiểm tra mẫu, số trang và vị trí câu mới.<br>3. Bấm **Xuất PDF** để tải tệp. Mở tệp tải về và đối chiếu kích thước, hướng giấy, số trang, nội dung tiếng Việt và các dòng ở điểm ngắt trang. Kiểm tra trang đầu, trang cuối và sự vắng mặt của thanh công cụ, trình chỉnh sửa và khung SeekerBot trong tệp.<br>4. Chọn **Quay lại chỉnh sửa**, so mô tả vừa sửa, số mục kinh nghiệm và mẫu. Lặp bước 2–4 lần lượt cho hai mẫu còn lại.<br>5. Trong phiên thử riêng, chọn **Tạo CV mới**, giữ **CV trống** và bấm **In**. Kiểm tra hướng dẫn trên màn hình và trạng thái nút xuất. |
| **Actual Output** | Mỗi mẫu báo **2 trang** và tải trực tiếp tệp **nguyen-minh-an.pdf**. Cả ba tệp mở được và đều có **2 trang A4 dọc (210 × 297 mm)**. Câu mô tả mới ở trang 2 của Modern Professional và Classic Professional, ở trang 1 của Engineering & Projects. Cả sáu mục kinh nghiệm và 18 dấu đầu dòng đều đọc được. Ở Modern và Classic, các dòng còn lại của mục Tra cứu tiếp tục ở trang 2 và không bị cắt. Không thấy trang trắng, mục trùng, mất chữ hoặc thành phần trình chỉnh sửa hay SeekerBot. Sau khi quay lại chỉnh sửa, câu mới, sáu mục kinh nghiệm và mẫu vẫn còn. Với CV trống, màn hình hiện “CV chưa có nội dung để xem” và không cho xuất.<br>**Giới hạn:** Chữ trong PDF được lưu dưới dạng ảnh nên không thể chọn, tìm kiếm hoặc trích xuất trực tiếp dưới dạng văn bản. PA02 nêu mục tiêu thân thiện với hệ thống lọc hồ sơ (ATS), còn FR-CV-22 và NFR-CV-05 quy định tiêu chí xuất tệp và đọc bố cục cho ca này. Mức tương thích ATS chưa được xác minh. |
| **Result** | **Passed** |

**Hình ảnh minh chứng**

![Bước 1 — Bản xem trước trực tiếp hiển thị câu mô tả vừa chỉnh sửa](./images/khoa/tc-cv-03/cv03-01-live-preview.png)

![Bước 2 — Màn hình xem trước mẫu Classic Professional hiển thị hai trang và nút Xuất PDF](./images/khoa/tc-cv-03/cv03-02-print-classic.png)

![Bước 3 — Trang đầu trích từ tệp PDF Classic Professional đã tải về](./images/khoa/tc-cv-03/classic-pdf-visible-1-1.jpg)

![Bước 3 — Trang cuối PDF Classic Professional hiển thị phần tiếp theo của mục Tra cứu và câu mô tả mới](./images/khoa/tc-cv-03/classic-pdf-visible-2-1.jpg)

![Bước 5 — Màn hình hướng dẫn khi CV trống và nút Xuất PDF bị vô hiệu hóa](./images/khoa/tc-cv-03/cv03-05-empty.png)
