---
title: "Tài liệu kiểm thử: Nền tảng HireUS Tools"
group: "Nhóm 02"
course: "Nhập môn Công nghệ Phần mềm (Introduction to Software Engineering)"
institution: "Khoa Công nghệ Thông tin - Trường ĐH Khoa học Tự nhiên, ĐHQG-HCM"
date: "12/12/2026"
version: "1.0"
---

# NHẬP MÔN CÔNG NGHỆ PHẦN MỀM

# TÀI LIỆU KIỂM THỬ: NỀN TẢNG HIREUS TOOLS

> **Môn:** Nhập môn Công nghệ Phần mềm (Introduction to Software Engineering)\
> **Trường:** Đại học Khoa học Tự nhiên, ĐHQG-HCM\
> **Giảng viên thực hành (GVTH):** Thầy Ngô Ngọc Đăng Khoa\
> **Giảng viên lý thuyết (GVLT):** Thầy Phạm Minh Tuấn\
> **Nhóm thực hiện:** Nhóm 02\
> **Đợt báo cáo:** PA04: Tài liệu kiểm thử (Test Report)\
> **Phiên bản:** 1.0 (Cập nhật 12/12/2026)

## MỤC LỤC

1. [Bảng đánh giá thành viên](#bang-danh-gia-thanh-vien)
2. [Test case](#test-case)
   - [2.1. Danh sách các test case](#danh-sach-test-case)
   - [2.2. Đặc tả các test case](#dac-ta-test-case)
     - [Test case 1: TC-JT-01](#tc-jt-01)
     - [Test case 2: TC-JT-03](#tc-jt-03)
     - [Test case 3: TC-CV-01](#tc-cv-01)
     - [Test case 4: TC-CV-02](#tc-cv-02)
     - [Test case 5: TC-CV-03](#tc-cv-03)
     - [Test case 6: TC-VMI-01](#tc-vmi-01)
     - [Test case 7: TC-VMI-02](#tc-vmi-02)
     - [Test case 8: TC-VMI-03](#tc-vmi-03)
     - [Test case 9: TC-JM-01](#tc-jm-01)
     - [Test case 10: TC-JM-02](#tc-jm-02)

<a id="bang-danh-gia-thanh-vien"></a>

## 1. BẢNG ĐÁNH GIÁ THÀNH VIÊN

| STT | MSSV | Họ và Tên | % Đóng góp | Chữ ký |
| :---: | :---: | :--- | :---: | :---: |
| 1 | 24120194 | **Võ Minh Khoa** | 100% | <img src="./images/chu_ky/Khoa.jpg" height="40" alt="Chữ ký Võ Minh Khoa" /> |
| 2 | 24120249 | **Võ Nguyễn Việt Hoàng** | 100% | <img src="./images/chu_ky/Hoang.png" height="40" alt="Chữ ký Võ Nguyễn Việt Hoàng" /> |
| 3 | 24120270 | **Đỗ Chí Cao** | 100% | <img src="./images/chu_ky/Cao.png" height="40" alt="Chữ ký Đỗ Chí Cao" /> |
| 4 | 24120290 | **Lê Tấn Dũng** | 100% | <img src="./images/chu_ky/Dung.jpg" height="40" alt="Chữ ký Lê Tấn Dũng" /> |

<a id="test-case"></a>

## 2. TEST CASE

Đây là các test case của nhóm bao gồm 10 test case thuộc 4 phân hệ khác nhau của hệ thống HireUS Tools. Để tiện cho việc trình bày và tra cứu được rõ ràng hơn, các phân hệ được ký hiệu mã như sau:

- `TC-JT`: **Job Tracking**
- `TC-CV`: **CV Builder & SeekerBot**
- `TC-VMI`: **Voice Mock Interview**
- `TC-JM`: **Job Matching & Skill Gap**

**Quy ước trạng thái kiểm thử**

- `Passed`: **Đạt**.
- `Failed`: **Chưa đạt nghiệm thu**.

<a id="danh-sach-test-case"></a>

### 2.1. Danh sách các test case

| STT | Mã test case | Tên test case | Đối tượng test | Ý nghĩa |
| :---: | :---: | :--- | :--- | :--- |
| 1 | `TC-JT-01` | Từ chối nguồn không được hỗ trợ | Chức năng thêm nguồn tuyển dụng | Kiểm tra CSDL từ chối URL sai tên miền khi ghi nguồn LinkedIn. |
| 2 | `TC-JT-03` | Cập nhật thông báo khi tin hết hạn | Trạng thái tin và thông báo | Kiểm tra trạng thái trước và sau hạn, khả năng đọc thông báo cũ và chống trùng. |
| 3 | `TC-CV-01` | Tạo, điền Profile, lưu và mở lại CV | Dashboard, Editor, Auto-fill, đổi mẫu | Kiểm tra nội dung CV và mẫu đã chọn được giữ nguyên sau khi lưu, mở lại và tải lại trang. |
| 4 | `TC-CV-02` | Gợi ý SeekerBot cần người dùng duyệt | Prompt, phản hồi, inline review | Kiểm tra nội dung CV chỉ đổi sau khi người dùng chấp nhận gợi ý, không tự ý ghi đè khi chờ hoặc bỏ qua. |
| 5 | `TC-CV-03` | Xem trước và xuất PDF trực tiếp | Live Preview, Print Preview, PDF A4 | Đối chiếu nội dung, tiếng Việt có dấu và phân trang A4 giữa Editor, Print Preview và tệp PDF tải về trên cả ba mẫu. |
| 6 | `TC-VMI-01` | Luồng phỏng vấn giọng nói, sửa bản chép lời và giới hạn 3 phút | Phỏng vấn thử bằng giọng nói (âm thanh, nhận diện lời nói, nộp đáp án) | Kiểm tra hệ thống chặn bắt đầu khi chưa sẵn sàng micro/loa, đọc câu hỏi thành tiếng, cho sửa văn bản nhận diện trước khi nộp và không hủy câu trả lời quá 3 phút. |
| 7 | `TC-VMI-02` | Tính điểm tự động theo tỷ lệ 50/30/20 và xếp loại ở mốc biên | Chức năng chấm điểm và tạo báo cáo đánh giá sau phỏng vấn | Xác nhận hệ thống tự tính điểm tổng và xếp loại (Đỏ/Vàng/Xanh) chính xác ở các mốc biên, không bị lệch bởi kết quả AI trả thừa, và chặn chấm khi chưa có câu trả lời. |
| 8 | `TC-VMI-03` | Giữ nguyên câu trả lời và khôi phục buổi phỏng vấn khi AI gặp lỗi | Cơ chế xử lý sự cố và thử lại khi dịch vụ AI bị gián đoạn | Đảm bảo người dùng không bị mất câu trả lời hay bị chấm 0 điểm khi AI quá tải hoặc phản hồi chậm, đồng thời khôi phục được câu hỏi và báo cáo sau đó. |
| 9 | `TC-JM-01` | Kiểm tra dữ liệu đầu vào CV và JD | Đầu vào CV và nội dung Job | Kiểm tra hệ thống từ chối tệp CV sai định dạng hoặc JD bỏ trống, đồng thời cho phép phân tích khi cả hai đầu vào hợp lệ. |
| 10 | `TC-JM-02` | Bóc tách kỹ năng từ mô tả công việc | Chức năng AI bóc tách kỹ năng từ JD | Kiểm tra AI nhận diện đúng từng kỹ năng, giữ đúng quan hệ lựa chọn và trích đúng đoạn nguồn trong JD. |

<a id="dac-ta-test-case"></a>

### 2.2. Đặc tả các test case

<a id="tc-jt-01"></a>

#### Test case 1: TC-JT-01 (Job Tracking)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Từ chối URL nguồn sai tên miền |
| **Related Use case** | UC-JT-01: Quản lý nguồn tuyển dụng theo dõi |
| **Context** | Bảng `job_sources` kiểm tra tên miền URL theo giá trị nền tảng. |
| **Input Data** | Tên nguồn `TC-JT-01 - Nguồn thử`, nền tảng `linkedin`, URL `https://example.org/jobs`. |
| **Expected Output** | PostgreSQL từ chối câu lệnh `INSERT` vì URL không thuộc LinkedIn. |
| **Test steps** | 1. Chạy mã SQL kiểm thử trong Supabase SQL Editor.<br>2. Đọc mã lỗi, tên ràng buộc và URL trong dòng `DETAIL`. |
| **Actual Output** | PostgreSQL trả lỗi `23514` do vi phạm ràng buộc `job_sources_platform_url_check`. Dòng `DETAIL` xác nhận bản ghi bị từ chối có nền tảng `linkedin` và URL `https://example.org/jobs`. |
| **Result** | Passed |

![Kết quả Supabase của TC-JT-01](./images/job-tracking/TC-JT-01.png)

<a id="tc-jt-02"></a>

#### Bằng chứng bổ sung: TC-JT-02 (Job Tracking)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Xóa tin khỏi danh sách cá nhân |
| **Related Use case** | UC-JT-03: Xem tin đã sàng lọc theo cá nhân hóa |
| **Context** | Quyền xem tin được kiểm tra dưới quyền của từng tài khoản mẫu. |
| **Input Data** | Tin mẫu “Thực tập Backend” của công ty Alpha. A và B mỗi người nhận một thông báo về cùng tin này. |
| **Expected Output** | Ban đầu và sau khi hoàn tác lần xóa thử, A và B đều xem được tin. Sau khi xóa riêng thông báo của A, A thấy 0 tin và B vẫn thấy 1 tin. |
| **Test steps** | 1. Chạy mã SQL kiểm thử để tạo tin mẫu và hai thông báo.<br>2. Truy vấn tin dưới quyền A và B trước khi xóa.<br>3. Xóa thử thông báo của A, hoàn tác lần xóa rồi truy vấn lại dưới quyền cả hai tài khoản.<br>4. Xóa riêng thông báo của A lần nữa và đối chiếu kết quả của A với B. |
| **Actual Output** | Trước khi xóa và sau khi hoàn tác lần xóa thử, cả A và B đều có `so_tin = 1` và thấy tiêu đề “Thực tập Backend”. Sau khi xóa thông báo của A, kết quả của A là `so_tin = 0` và `tieu_de = NULL`. B vẫn có `so_tin = 1` và thấy đúng tiêu đề. |
| **Result** | Passed |

![Kết quả Supabase của TC-JT-02](./images/job-tracking/TC-JT-02.png)

<a id="tc-jt-03"></a>

#### Test case 2: TC-JT-03 (Job Tracking)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Kiểm tra thông báo khi tin hết hạn |
| **Related Use case** | UC-JT-02: Nhận thông báo mới theo chu kỳ<br>UC-JT-04: Xem chi tiết và mở tin tuyển dụng gốc |
| **Context** | A đã có một thông báo gắn với tin mẫu. Script đổi hạn ứng tuyển để kiểm tra trạng thái trước và sau hạn. |
| **Input Data** | Tin “Tuyển lập trình viên Frontend mới ra trường” của công ty Alpha. Hạn ứng tuyển được đặt lần lượt sau và trước thời điểm truy vấn 1 giờ. |
| **Expected Output** | CSDL trả `active` trước hạn và `expired` sau hạn. A vẫn truy xuất được thông báo cũ gắn với đúng tin. CSDL giữ 1 thông báo khi thử thêm lại cho cùng tài khoản và cùng tin. |
| **Test steps** | 1. Chạy mã SQL kiểm thử để tạo tin còn hạn và thông báo cho A.<br>2. Truy vấn trạng thái tin từ thông báo dưới quyền A.<br>3. Đổi hạn về quá khứ rồi truy vấn lại thông báo cũ.<br>4. Thử thêm thông báo cho cùng tài khoản và cùng tin, sau đó đếm lại. |
| **Actual Output** | Trước hạn, kết quả là `active` và `so_thong_bao = 1`. Sau hạn, thông báo cũ vẫn trả đúng tiêu đề, trạng thái là `expired` và số thông báo vẫn là 1. Sau lần thử thêm trùng, trạng thái và số thông báo giữ ở `expired` và `1`. |
| **Result** | Passed |

![Kết quả Supabase của TC-JT-03](./images/job-tracking/TC-JT-03.png)

<a id="tc-cv-01"></a>

#### Test case 3: TC-CV-01 (CV Builder & SeekerBot)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Tạo, chỉnh sửa, lưu và mở lại CV |
| **Related Use case** | UC-CV-01: Tạo, chỉnh sửa và xem trước CV<br>UC-CV-02: Lưu và mở lại CV<br>UC-CV-03: Chọn mẫu trình bày CV |
| **Context** | Giao diện **CV Builder** đang mở trên trình duyệt ở chế độ **Lưu cục bộ — Development**, bật sẵn **Profile mô phỏng: Đầy đủ thông tin** và chưa có CV nào. Kiểm thử thủ công trực tiếp trên UI. |
| **Input Data** | **Hồ sơ tự điền:** Hồ sơ mẫu đầy đủ thông tin (**Nguyễn An Demo**) và hồ sơ thiếu một số trường.<br>**Dữ liệu nhập:** Email sai định dạng (`email-khong-hop-le`), thông tin hợp lệ của **Nguyễn Minh An** (Frontend Intern, học vấn, 2 dự án, 3 kỹ năng), mẫu **Engineering & Projects** và câu tóm tắt sửa lại. |
| **Expected Output** | Hệ thống tự điền đúng thông tin từ hồ sơ, báo lỗi khi nhập sai email, giữ nguyên dữ liệu khi đổi mẫu hoặc tải lại trang; đồng thời phải hỗ trợ tự điền từ hồ sơ đăng nhập và lưu CV theo tài khoản. |
| **Test steps** | 1. Tại **CV của tôi**, tạo **CV trống** và kiểm tra các ô được tự điền.<br>2. Nhập email sai định dạng để kiểm tra cảnh báo, rồi sửa lại và nhập đủ các mục CV.<br>3. Chọn mẫu **Engineering & Projects**, bấm **Lưu CV** và kiểm tra danh sách CV.<br>4. Đổi hồ sơ mô phỏng sang **Thiếu một số trường**, tải lại trang, mở CV để sửa tóm tắt rồi lưu và mở lại. |
| **Actual Output** | Hệ thống tự điền đúng hồ sơ mẫu và báo lỗi **“Email chưa đúng định dạng.”** khi nhập email sai. Sau khi lưu, danh sách báo **1 CV đã lưu** (**Nguyễn Minh An**, mẫu **Engineering & Projects**) và vẫn giữ nguyên dữ liệu khi tải lại, đổi hồ sơ nguồn hay sửa tóm tắt. Tuy nhiên, bản thử chưa hỗ trợ đăng nhập và lưu CV theo tài khoản trên Supabase. |
| **Result** | **Passed** (kiểm thử thủ công trên UI nhưng chưa hỗ trợ lưu và mở CV theo tài khoản). |

**Ảnh bằng chứng**

![Cảnh báo hiển thị tại trường Email sau khi nhập sai định dạng](./images/cv-builder/cv01-05-invalid-email.png)

*Trường Email báo lỗi “Email chưa đúng định dạng.” ngay khi nhập sai định dạng.*

![Danh sách CV của tôi hiển thị bản ghi đã lưu cục bộ cùng mẫu đã chọn](./images/cv-builder/cv01-03-dashboard.png)

*Trang CV của tôi hiển thị đúng 1 CV đã lưu tên Nguyễn Minh An với mẫu Engineering & Projects.*

![CV mở lại sau lần lưu thứ hai giữ nguyên tóm tắt đã sửa và toàn bộ nội dung](./images/cv-builder/cv01-04-reopened.png)

*Mở lại CV từ danh sách cho thấy câu tóm tắt lần hai, học vấn, dự án, kỹ năng và mẫu Engineering & Projects đều được giữ nguyên.*

<a id="tc-cv-02"></a>

#### Test case 4: TC-CV-02 (CV Builder & SeekerBot)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Sử dụng và duyệt gợi ý SeekerBot |
| **Related Use case** | UC-CV-04: Nhận và duyệt gợi ý từ SeekerBot |
| **Context** | Giao diện chỉnh sửa CV mẫu **Nguyễn Minh An** (gồm 2 dự án) đang mở ở chế độ lưu cục bộ, khung **SeekerBot** kết nối DeepSeek. Kiểm thử thủ công trực tiếp trên UI. |
| **Input Data** | **CV đầu vào:** Dự án đích *Website đặt sân cầu lông* và dự án đối chiếu *Hệ thống quản lý thư viện*.<br>**Yêu cầu thử:** Ô nhập để trống, yêu cầu gợi ý sửa mô tả dự án đặt sân và câu chỉnh sửa lại (*“Xây dựng giao diện đặt sân cầu lông bằng React và TypeScript cho đồ án môn học.”*) trước khi duyệt. |
| **Expected Output** | Hệ thống khóa nút gửi khi ô trống; báo lỗi và giữ nguyên CV nếu dịch vụ gián đoạn; chỉ cập nhật đúng mô tả dự án đích sau khi người dùng bấm **Chấp nhận gợi ý**. |
| **Test steps** | 1. Mở SeekerBot, kiểm tra nút gửi khi ô trống và thử gửi yêu cầu lúc dịch vụ gián đoạn rồi thử lại.<br>2. Gửi yêu cầu gợi ý cho dự án đặt sân, đối chiếu bản xem trước rồi bấm **Bỏ qua**.<br>3. Gửi lại yêu cầu, chỉnh sửa câu đề xuất và bấm **Chấp nhận gợi ý**.<br>4. Lưu CV, quay về **CV của tôi** và mở lại để kiểm tra nội dung đã duyệt. |
| **Actual Output** | Ô trống khóa nút gửi. Khi lượt gọi đầu gặp sự cố, giao diện báo dịch vụ chưa khả dụng và giữ nguyên CV; lượt thử lại trả kết quả bình thường. Trong lúc chờ duyệt, khi **Bỏ qua** và khi sửa câu đề xuất, CV đều không đổi. Sau **Chấp nhận gợi ý**, chỉ mô tả dự án đặt sân cập nhật theo câu đã sửa và giữ nguyên khi mở lại. |
| **Result** | **Passed** (kiểm thử thủ công trên UI với SeekerBot). |

**Ảnh bằng chứng**

![Đề xuất chờ duyệt dưới mô tả dự án đặt sân, bản xem trước còn giữ câu gốc](./images/cv-builder/cv02-02-pending.png)

*Khung inline review hiển thị song song nội dung hiện tại và đề xuất của SeekerBot; CV xem trước vẫn giữ nguyên trước khi duyệt.*

![Bản xem trước sau khi duyệt, chỉ có mô tả dự án đặt sân thay đổi](./images/cv-builder/cv02-04-accepted.png)

*Sau khi bấm Chấp nhận gợi ý, chỉ mô tả dự án đặt sân cập nhật theo câu đã sửa; các mục khác giữ nguyên.*

<a id="tc-cv-03"></a>

#### Test case 5: TC-CV-03 (CV Builder & SeekerBot)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Xem trước và xuất CV thành PDF |
| **Related Use case** | UC-CV-09: Xem trước bố cục trang in và xuất PDF<br>UC-CV-03: Chọn mẫu trình bày CV |
| **Context** | Giao diện chỉnh sửa CV mẫu **Nguyễn Minh An** đang mở trên trình duyệt có bật quyền tải tệp; chuẩn bị thêm một phiên riêng cho **CV trống**. Kiểm thử thủ công trực tiếp trên UI. |
| **Input Data** | **CV đầu vào:** CV mẫu dài (6 mục kinh nghiệm, 1 liên kết Portfolio, câu mô tả dự án chỉnh sửa) và một **CV trống**.<br>**Mẫu thử nghiệm:** **Modern Professional**, **Engineering & Projects** và **Classic Professional**. |
| **Expected Output** | Bản xem trước và tệp PDF tải về khớp số trang, đúng khổ A4 dọc, rõ tiếng Việt có dấu, không cắt chữ hay dính khung giao diện; với CV trống thì hướng dẫn nhập nội dung và khóa nút xuất. |
| **Test steps** | 1. Nhập dữ liệu CV dài, lưu lại rồi mở **Xem trước khi in** cho từng mẫu và bấm **Xuất PDF**.<br>2. Mở từng tệp PDF tải về kiểm tra khổ A4, số trang, tiếng Việt và ngắt trang, rồi quay lại đối chiếu dữ liệu.<br>3. Trên phiên riêng, tạo **CV trống**, bấm **In** và kiểm tra thông báo cùng trạng thái nút **Xuất PDF**. |
| **Actual Output** | Cả 3 mẫu đều báo **2 trang** và tải trực tiếp tệp PDF đúng khổ A4 dọc, hiển thị rõ nội dung, không cắt chữ ở ngắt trang và giữ nguyên dữ liệu khi quay lại. Với CV trống, màn hình báo **“CV chưa có nội dung để xem”** và khóa nút xuất. *(Giới hạn: chữ trong PDF lưu dạng ảnh nên chưa kiểm chứng khả năng đọc của ATS.)* |
| **Result** | **Passed** (kiểm thử thủ công trên UI với cả 3 mẫu và CV trống). |

**Ảnh bằng chứng**

![Màn hình xem trước mẫu Classic Professional hiển thị hai trang và nút Xuất PDF](./images/cv-builder/cv03-02-print-classic.png)

*Màn hình Xem trước khi in của mẫu Classic Professional hiển thị đúng 2 trang A4 và nút Xuất PDF trực tiếp.*

![Trang cuối PDF Classic Professional hiển thị phần tiếp theo của mục Tra cứu và câu mô tả mới](./images/cv-builder/classic-pdf-visible-2-1.jpg)

*Trang 2 trong tệp PDF xuất ra không cắt chữ ở điểm ngắt trang và hiển thị đầy đủ câu mô tả mới cùng các mục cuối CV.*

![Màn hình hướng dẫn khi CV trống và nút Xuất PDF bị vô hiệu hóa](./images/cv-builder/cv03-05-empty.png)

*Khi CV trống, màn hình hướng dẫn quay lại chỉnh sửa và vô hiệu hóa nút Xuất PDF.*

<a id="tc-vmi-01"></a>

#### Test case 6: TC-VMI-01 (Voice Mock Interview)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Luồng phỏng vấn giọng nói, sửa bản chép lời và lưu câu trả lời quá 3 phút |
| **Related Use case** | UC-VMI-01: Thiết lập buổi phỏng vấn<br>UC-VMI-02: Tham gia phỏng vấn bằng giọng nói<br>UC-VMI-03: Kiểm tra microphone và âm thanh |
| **Context** | Chạy bộ kiểm thử tự động trên máy chủ phỏng vấn kết hợp thực nghiệm với dịch vụ đọc câu hỏi (VieNeu), nhận diện giọng nói (Whisper) và 2.355 câu hỏi có sẵn. |
| **Input Data** | Buổi phỏng vấn mẫu vị trí Backend (Thực tập sinh, 5 câu, tiếng Việt và tiếng Anh); thử bắt đầu khi thiết bị chưa sẵn sàng rồi bật sẵn sàng; gửi đoạn ghi âm (~26 giây) và thử nộp một câu trả lời kéo dài 185 giây. |
| **Expected Output** | Chặn bắt đầu khi chưa sẵn sàng micro/loa; phát đúng âm thanh câu hỏi và nghe lại không đổi câu; nhận diện giọng nói chỉ trả bản nháp chờ sửa; câu trả lời vượt 3 phút vẫn được lưu kèm đánh dấu quá giờ. |
| **Test steps** | 1. Tạo buổi phỏng vấn, thử bắt đầu lúc thiết bị chưa sẵn sàng rồi xác nhận sẵn sàng để nhận câu hỏi đầu.<br>2. Phát âm thanh câu hỏi và thử nghe lại.<br>3. Gửi ghi âm trả lời để nhận bản nháp, sửa nội dung rồi nộp (kèm một lượt quá 180 giây).<br>4. Kiểm tra câu trả lời được lưu, đánh dấu quá giờ và chuyển sang câu tiếp theo. |
| **Actual Output** | Đạt 108/108 ca kiểm thử tự động (Hình 1). Trong 12 lượt thử thực tế, 12/12 lượt phát âm thanh thành công, bản nháp trả về sau 3,3 đến 5,4 giây và câu tiếp theo đều dưới 10 giây. Chưa kiểm thử trực tiếp bằng micro trên trình duyệt. |
| **Result** | **Passed** (kiểm thử tự động và dịch vụ âm thanh thực tế). |

![Kết quả chạy kiểm thử tự động cho TC-VMI-01 (3 bộ kiểm thử, 108/108 ca đạt)](./images/vmi/tc-vmi-01-flow-e2e.png)

*Hình 1: Kết quả chạy kiểm thử tự động luồng phỏng vấn, âm thanh và nộp câu trả lời (108/108 ca đạt trong 2,404 giây).*

<a id="tc-vmi-02"></a>

#### Test case 7: TC-VMI-02 (Voice Mock Interview)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Tự tính điểm theo tỷ lệ 50/30/20 và xếp loại chính xác ở mốc biên |
| **Related Use case** | UC-VMI-04: Tổng hợp, đánh giá buổi phỏng vấn |
| **Context** | Chạy bộ kiểm thử tự động trên máy chủ cho phần tính điểm và tạo báo cáo đánh giá, chủ động kiểm tra các trường hợp đặc biệt và trường hợp AI trả kèm điểm tổng sai lệch. |
| **Input Data** | (1) Phiên đã kết thúc nhưng có 0 câu trả lời; (2) Phiên đang diễn ra; (3) Phiên đã hoàn thành với điểm thành phần ở mốc biên 49,99; 50; 74,99; 74,999 (kèm điểm tổng giả 100 từ AI) và 75 ở cả tiếng Việt và tiếng Anh. |
| **Expected Output** | Từ chối chấm khi phiên chưa có câu trả lời hoặc chưa kết thúc. Phiên hợp lệ tự tính theo 50% Kỹ thuật + 30% Giải quyết vấn đề + 20% Giao tiếp, xếp loại trước khi làm tròn (Đỏ dưới 50, Vàng 50 đến dưới 75, Xanh từ 75 trở lên), bỏ qua điểm AI chèn thêm và chặn tài khoản khác xem báo cáo. |
| **Test steps** | 1. Gọi chấm điểm với phiên 0 câu trả lời và phiên chưa kết thúc, xác nhận bị từ chối.<br>2. Chấm điểm phiên hoàn thành lần lượt với các mốc biên 49,99; 50; 74,99; 74,999 và 75.<br>3. Đối chiếu điểm tổng, mức xếp loại, ngôn ngữ báo cáo và thử truy cập bằng tài khoản khác. |
| **Actual Output** | Đạt 127/127 ca kiểm thử đơn vị và 12/12 ca kiểm thử luồng báo cáo (Hình 2, Hình 3). Mốc 49,99 xếp Đỏ; 74,99 và 74,999 xếp Vàng dù hiển thị làm tròn 75; từ 75,00 xếp Xanh; điểm giả từ AI bị bỏ qua và tài khoản khác bị chặn. |
| **Result** | **Passed** (kiểm thử đơn vị và kiểm thử luồng đánh giá). |

![Kết quả chạy kiểm thử đơn vị công thức tính điểm 50/30/20 và các mốc biên xếp loại (127/127 ca đạt)](./images/vmi/tc-vmi-02-scoring-unit.png)

*Hình 2: Kết quả chạy kiểm thử đơn vị công thức tính điểm 50/30/20 và các mốc biên xếp loại (127/127 ca đạt trong 1,161 giây).*

![Kết quả chạy kiểm thử luồng tạo báo cáo đánh giá cho TC-VMI-02 (12/12 ca đạt)](./images/vmi/tc-vmi-02-evaluation-e2e.png)

*Hình 3: Kết quả chạy kiểm thử luồng tạo báo cáo đánh giá và kiểm tra quyền truy cập (12/12 ca đạt trong 1,284 giây).*

<a id="tc-vmi-03"></a>

#### Test case 8: TC-VMI-03 (Voice Mock Interview)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Bảo toàn câu trả lời và khôi phục câu hỏi, báo cáo khi AI gặp lỗi |
| **Related Use case** | UC-VMI-02: Tham gia phỏng vấn bằng giọng nói<br>UC-VMI-04: Tổng hợp, đánh giá buổi phỏng vấn |
| **Context** | Chạy bộ kiểm thử xử lý sự cố trên máy chủ bằng cách giả lập dịch vụ AI lỗi kết nối, quá tải, hết thời gian chờ và tình huống người dùng bấm thử lại song song. |
| **Input Data** | Phiên 5 câu hỏi: (1) nộp câu trả lời khi AI sinh câu tiếp theo bị hết thời gian chờ; (2) gửi đồng thời hai yêu cầu lấy lại câu hỏi khi AI hồi phục; (3) yêu cầu tạo báo cáo lúc AI lỗi rồi bấm tạo lại sau khi AI hoạt động lại. |
| **Expected Output** | Câu trả lời đã nộp và toàn bộ lịch sử hỏi đáp được giữ nguyên, không gán nhầm 0 điểm và không lộ thông tin lỗi nhạy cảm; chặn nộp trùng và chỉ xử lý một yêu cầu thử lại khi bấm song song; lấy lại câu hỏi và tạo lại báo cáo thành công khi AI hồi phục. |
| **Test steps** | 1. Nộp câu trả lời lúc AI hết thời gian chờ, kiểm tra dữ liệu vẫn được lưu và hệ thống chặn nộp trùng.<br>2. Bật lại AI và gửi song song hai yêu cầu lấy lại câu hỏi, xác nhận không sinh câu trùng lặp.<br>3. Kết thúc phiên, chạy chấm điểm lúc AI lỗi và xác nhận lịch sử còn nguyên, không tạo báo cáo 0 điểm.<br>4. Bật lại AI và bấm tạo lại báo cáo, kiểm tra báo cáo được tạo đầy đủ từ lịch sử đã lưu. |
| **Actual Output** | Đạt 15/15 ca kiểm thử chịu lỗi và khôi phục phiên (Hình 4). Lịch sử hỏi đáp được bảo toàn 100% qua mọi lỗi kết nối, quá tải và quá thời gian chờ, chặn gọi AI trùng khi bấm song song và khôi phục thành công cả câu hỏi lẫn báo cáo. |
| **Result** | **Passed** (kiểm thử xử lý sự cố và khôi phục phiên). |

![Kết quả chạy kiểm thử bảo toàn dữ liệu và khôi phục phiên cho TC-VMI-03 (15/15 ca đạt)](./images/vmi/tc-vmi-03-resilience-e2e.png)

*Hình 4: Kết quả chạy kiểm thử bảo toàn dữ liệu và khôi phục phiên khi AI gặp sự cố (15/15 ca đạt trong 1,348 giây).*

<a id="tc-jm-01"></a>

#### Test case 9: TC-JM-01 (Job Matching & Skill Gap)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Kiểm tra dữ liệu đầu vào CV và JD |
| **Related Use case** | UC-JM-01: Đánh giá mức phù hợp CV–JD |
| **Context** | Giao diện demo cục bộ đang mở trên trình duyệt tại tab **Đối chiếu CV PDF & JD**. Kiểm thử thủ công (manual) trực tiếp trên UI để kiểm tra hợp lệ (validate) từng loại dữ liệu đầu vào. |
| **Input Data** | **CV đầu vào:** Tệp PDF giả không hợp lệ (chứa văn bản thuần) và CV PDF mẫu hợp lệ trên demo (chọn qua nút **Dùng CV mẫu**).<br>**JD đầu vào:** Ô JD để trống hoặc chỉ nhập khoảng trắng (`"   "`), và JD hợp lệ **Trainee – AI Engineering của MoMo** (nạp qua nút **Dán JD MoMo**). |
| **Expected Output** | Hệ thống từ chối tệp PDF giả, yêu cầu nhập JD nếu JD trống hoặc chỉ có khoảng trắng, và cho phân tích khi CV và JD đều hợp lệ. |
| **Test steps** | 1. Bấm **Chọn file PDF**, chọn tệp PDF giả và kiểm tra thông báo trên giao diện.<br>2. Bấm **Dùng CV mẫu**, xóa nội dung JD rồi bấm **Phân tích trường & Đối chiếu CV ngay**.<br>3. Nhập ba dấu cách vào ô JD và bấm phân tích lại.<br>4. Bấm **Dán JD MoMo** rồi phân tích lại với CV mẫu. |
| **Actual Output** | Giao diện báo **Đọc PDF thất bại** vì tệp sai định dạng. Khi ô JD để trống hoặc chỉ chứa ba dấu cách, giao diện yêu cầu nhập mô tả công việc. Sau khi nạp JD MoMo và phân tích với CV mẫu, giao diện báo đã đối chiếu xong **25 tiêu chí**. |
| **Result** | **Passed** (kiểm thử thủ công trên UI của demo cục bộ). |

**Ảnh bằng chứng**

![Demo từ chối tệp PDF giả](./images/job-matching/jm09-pdf-gia.jpg)

*Giao diện báo đọc PDF thất bại vì tệp chứa văn bản thuần dù có đuôi PDF.*

![Thông báo yêu cầu nhập JD khi bỏ trống](./images/job-matching/jm09-jd-trong.jpg)

*Giao diện yêu cầu nhập JD khi ô mô tả công việc đang trống.*

![Thông báo yêu cầu nhập JD khi chỉ có khoảng trắng](./images/job-matching/jm09-jd-khoang-trang.jpg)

*Giao diện yêu cầu nhập JD khi ô mô tả công việc chỉ chứa ba dấu cách.*

![Demo chấp nhận CV mẫu và JD MoMo](./images/job-matching/jm09-jd-momo.jpg)

*Giao diện báo đã đối chiếu 25 tiêu chí với CV mẫu và JD MoMo.*

<a id="tc-jm-02"></a>

#### Test case 10: TC-JM-02 (Job Matching & Skill Gap)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Bóc tách kỹ năng từ mô tả công việc |
| **Related Use case** | UC-JM-01: Đánh giá mức phù hợp CV–JD<br>UC-JM-02: Kiểm tra và xác nhận thông tin bóc tách |
| **Context** | Giao diện demo cục bộ đang mở trên trình duyệt tại tab **Soi tách JD & Highlight**. Kiểm thử thủ công trực tiếp trên UI với kết quả Gemini Live đã lưu. |
| **Input Data** | **JD đầu vào:** *Trainee – AI Engineering* của MoMo.<br>**Đoạn cần kiểm tra:** `PyTorch and/or Hugging Face Transformers` trong mục **Must-have**. |
| **Expected Output** | Giao diện hiển thị **PyTorch** và **Hugging Face Transformers** thành hai mục riêng trong cùng nhóm `OR`. Đoạn trích của mỗi mục khớp với tên kỹ năng trong JD. |
| **Test steps** | 1. Bấm **JD MoMo (AI Trainee)** để chọn JD và nạp kết quả Live đã lưu.<br>2. Tìm nhóm chứa **PyTorch** và **Hugging Face Transformers**, kiểm tra hai mục và nhãn `OR`.<br>3. Bấm **PyTorch** để xem phần tô sáng và đối chiếu đoạn trích của cả hai mục với JD. |
| **Actual Output** | Giao diện hiển thị hai kỹ năng riêng trong cùng nhóm `OR`. Đoạn trích của cả hai khớp với JD. Khi bấm **PyTorch**, giao diện tô sáng đúng từ này trong câu chứa `and/or`. |
| **Result** | **Passed** (kiểm thử thủ công trên UI với kết quả Gemini Live đã lưu). |

**Ảnh bằng chứng**

![Hai kỹ năng trong cùng nhóm OR và từ PyTorch được tô sáng trong JD MoMo](./images/job-matching/jm10-ky-nang-momo.png)

*JD MoMo ở bên trái và nhóm lựa chọn PyTorch hoặc Hugging Face Transformers ở bên phải.*
