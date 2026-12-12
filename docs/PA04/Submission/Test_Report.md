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
     - [Bằng chứng bổ sung: TC-JT-02](#tc-jt-02)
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
| 6 | `TC-VMI-01` | Luồng phỏng vấn giọng nói và xác nhận bản nháp STT | Cổng mic, VieNeu TTS, Whisper STT, đáp án nộp | Kiểm tra khóa bắt đầu khi chưa sẵn sàng thiết bị, phát audio câu hỏi, sửa bản chép nháp trước khi nộp và giữ nguyên đáp án vượt mốc 180 giây. |
| 7 | `TC-VMI-02` | Chấm điểm tất định 50/30/20 và kiểm tra biên chưa làm tròn | Chức năng tổng hợp transcript và chấm điểm | Xác minh backend tự tính điểm tổng độc lập với AI, phân loại band trên điểm chưa làm tròn và từ chối `422` khi chưa có câu trả lời. |
| 8 | `TC-VMI-03` | Bảo toàn dữ liệu và khôi phục phiên khi AI lỗi hoặc timeout | Chức năng xử lý sự cố và cơ chế retry | Kiểm tra câu trả lời và transcript không bị mất hay bị gán `0%` khi Gemini trả `503`/`504`, đồng thời khôi phục thành công qua endpoint retry. |
| 9 | `TC-JM-01` | Kiểm tra dữ liệu đầu vào CV và JD | Đầu vào CV và nội dung Job | Kiểm tra hệ thống từ chối tệp CV sai định dạng hoặc JD bỏ trống, đồng thời cho phép phân tích khi cả hai đầu vào hợp lệ. |
| 10 | `TC-JM-02` | Bóc tách kỹ năng từ mô tả công việc | Chức năng AI bóc tách kỹ năng từ JD | Kiểm tra AI nhận diện đúng từng kỹ năng, giữ đúng quan hệ lựa chọn và trích đúng đoạn nguồn trong JD. |

<a id="dac-ta-test-case"></a>

### 2.2. Đặc tả các test case

Các kết quả Job Tracking dưới đây được ghi nhận trên Supabase SQL Editor. TC-JT-02 bổ sung bằng chứng phân quyền cho thao tác xóa thông báo cá nhân.

<a id="tc-jt-01"></a>

#### Test case 1: TC-JT-01 (Job Tracking)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Từ chối URL nguồn sai tên miền |
| **Related Use case** | UC-JT-01 · Quản lý nguồn tuyển dụng theo dõi (FR-JT-01). |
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
| **Related Use case** | UC-JT-03 · Xem tin đã sàng lọc theo cá nhân hóa (FR-JT-07, NFR-JT-03). |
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
| **Related Use case** | UC-JT-02 · Nhận thông báo mới theo chu kỳ và UC-JT-04 · Xem chi tiết và mở tin tuyển dụng gốc (FR-JT-08, FR-JT-12, NFR-JT-04). |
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
| **Test case** | Tạo CV trống, điền thông tin từ Profile vào ô trống, chỉnh sửa, đổi mẫu, lưu và mở lại cùng nội dung |
| **Related Use case** | UC-CV-01<br>UC-CV-02<br>UC-CV-03 |
| **Context** | Frontend chạy ở chế độ development trong một hồ sơ trình duyệt kiểm thử riêng, đã xóa các bản ghi CV thử nghiệm cũ. Trên Dashboard bật "Lưu cục bộ (Development)" và chọn "Profile mô phỏng: Đầy đủ thông tin". Adapter CV dùng `localStorage` và Profile là dữ liệu mẫu, chưa có đăng nhập thật. Kiểm thử với adapter này chỉ xác nhận phạm vi development. |
| **Input Data** | Profile mẫu `complete`: họ tên `Nguyễn An Demo`, email `nguyen.an@example.test`, số điện thoại `0900 111 222`. Tạo CV trống, sửa `personalInfo.fullName` thành `Nguyễn An PA4` trước lần lưu đầu, nhập `headline = Frontend Intern`, `location = TP. Hồ Chí Minh`, `summary = Ứng tuyển thực tập Frontend; đã xây dựng giao diện React cho đồ án học phần.`, thêm dự án `Website đặt sân` (`React, TypeScript`, mô tả `Xây dựng giao diện đặt sân cho đồ án học phần.`) và kỹ năng `React`. Đổi sang mẫu `engineering-project-focused` (Engineering & Projects). |
| **Expected Output** | Ba ô họ tên, email và số điện thoại ban đầu lấy đúng từ Profile mẫu; các ô khác chỉ chứa nội dung vừa nhập. Live Preview hiển thị `Nguyễn An PA4` cùng summary, dự án và kỹ năng; đổi mẫu chỉ thay đổi cách trình bày. Sau khi lưu, giao diện báo "Đã lưu cục bộ" và Dashboard hiện đúng một bản ghi tên `Nguyễn An PA4` với mẫu Engineering & Projects. Khi mở lại và tải lại trang, toàn bộ nội dung, thứ tự mục và mã mẫu giữ nguyên. Khi đổi Profile mẫu sang `incomplete` (`Lê Mai Demo`) rồi mở lại cùng ID, hệ thống không ghi đè các ô đã có dữ liệu. |
| **Test steps** | 1. Cấu hình Dashboard theo đúng ngữ cảnh rồi tạo CV trống.<br>2. Đối chiếu ba ô tự điền với Profile mẫu, sau đó đổi họ tên và nhập các mục đã chuẩn bị.<br>3. Ghi lại snapshot dữ liệu, chuyển sang mẫu Engineering & Projects và kiểm tra nội dung không bị mất.<br>4. Bấm Lưu CV, ghi lại ID bản ghi, quay về Dashboard kiểm tra số lượng, tên CV và tên mẫu.<br>5. Mở lại CV, tải lại trang và so với snapshot. Đổi Profile mẫu sang `incomplete`, mở lại cùng ID để kiểm tra không bị ghi đè. |
| **Actual Output** | Chưa thực hiện. Phần lưu tài khoản và kiểm tra quyền sở hữu trên Supabase chưa chạy được vì chưa có các bảng `cvs` và `cv_documents` cùng API CV. |
| **Result** | **Failed** (chưa thực hiện kiểm thử). |

<a id="tc-cv-02"></a>

#### Test case 4: TC-CV-02 (CV Builder & SeekerBot)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | SeekerBot trả gợi ý cho một dự án; bỏ qua ở lần đầu, chỉnh sửa và chấp nhận ở lần thứ hai |
| **Related Use case** | UC-CV-04. |
| **Context** | Editor mở sẵn một CV thử gồm hai dự án có ID cố định. Chặng kiểm tra phản hồi tất định dùng HTTP fixture đúng contract backend hoặc mock provider trong HTTP E2E. Panel trên trình duyệt gọi HTTP adapter. Kiểm thử tất định trên trình duyệt cần công cụ chèn phản hồi mẫu. Kết quả dùng fixture chỉ áp dụng cho phạm vi mock. |
| **Input Data** | Dự án `P1` (`id: project-pa4-1`, `name: Website đặt sân`, `technologies: React, TypeScript`, `description: Xây dựng giao diện đặt sân cho đồ án học phần.`), dự án `P2` (`id: project-pa4-2`, `name: Quản lý thư viện`, `technologies: Next.js`, `description: Tạo màn hình tìm sách.`), `summary`: `Sinh viên CNTT tìm vị trí thực tập Frontend.`, thông tin liên hệ giả. Prompt gửi đi: `Viết lại mô tả dự án Website đặt sân cho rõ hành động, không thêm số liệu hoặc thành tích.` Hai fixture phản hồi khác `id` cùng trỏ đích `{section: project, itemId: project-pa4-1, field: description}` với `message`: `Bản mô tả có thể ngắn gọn hơn từ dữ kiện đã có.` và `replacementText`: `Xây dựng giao diện đặt sân cho đồ án học phần bằng React và TypeScript.`. Ở lần hai, người dùng sửa đề xuất thành `Xây dựng giao diện đặt sân bằng React và TypeScript cho đồ án học phần.` trước khi chấp nhận. |
| **Expected Output** | Request gửi `mode=guidance`, `targetType=project`, `itemId=project-pa4-1` kèm ngữ cảnh chỉ thuộc `P1`. Phản hồi chứa `message` và tối đa một gợi ý trỏ vào `P1`. Khung chat chỉ hiển thị `message`, còn vùng inline review cạnh `P1` hiển thị song song bản gốc và đề xuất. Khi đang chờ duyệt hoặc khi bấm Bỏ qua, cả `P1`, `P2` và trạng thái chỉnh sửa (`dirty state`) đều giữ nguyên. Ở lần hai, chỉ sau khi bấm Chấp nhận gợi ý thì mô tả `P1` mới cập nhật đúng đoạn văn đã sửa; `P2`, `summary` và thông tin liên hệ không đổi, Live Preview phản ánh ngay nội dung mới của `P1`. |
| **Test steps** | 1. Nạp CV mẫu, ghi nhận snapshot và trạng thái `dirty state`. Gửi prompt và kiểm tra payload nhắm đúng `P1` trong tab Network.<br>2. Trả fixture 1, đối chiếu khung chat, hai đoạn gốc/đề xuất trên inline review và trạng thái CV khi đang pending. Bấm Bỏ qua rồi so lại snapshot.<br>3. Gửi lại prompt với fixture 2, chỉnh sửa đoạn đề xuất và xác nhận CV vẫn chưa thay đổi. Bấm Chấp nhận gợi ý, sau đó kiểm tra từng trường `P1`, `P2`, `summary`, liên hệ, Live Preview và `dirty state`.<br>4. Nếu bật lưu cục bộ, lưu và mở lại bản ghi để kiểm tra nội dung đã duyệt được giữ nguyên. |
| **Actual Output** | Chưa thực hiện. Phần lưu CV về backend sau khi chấp nhận gợi ý chưa chạy được vì chưa có API CV. |
| **Result** | **Failed** (chưa thực hiện kiểm thử). |

<a id="tc-cv-03"></a>

#### Test case 5: TC-CV-03 (CV Builder & SeekerBot)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Đối chiếu CV từ Editor qua Live Preview, Print Preview đến tệp PDF tải trực tiếp |
| **Related Use case** | UC-CV-09<br>UC-CV-03 |
| **Context** | Chạy trên trình duyệt Microsoft Edge trong hồ sơ kiểm thử riêng có bật tải tệp, không cần kết nối backend CV. Mã nguồn dùng Paged.js để phân trang và `html2canvas` kết hợp `jsPDF` để tải tệp PDF trực tiếp không qua hộp thoại in. Dùng dữ liệu CV dài hợp lệ theo bộ fixture `PDF-LONG`. |
| **Input Data** | Fixture `PDF-LONG` gồm tên `Nguyễn Minh An`, văn bản tiếng Việt có dấu, học vấn, kinh nghiệm, hai dự án, kỹ năng, thành tích, liên kết và các dòng bullet nhiều dòng. Chọn mẫu `modern-clean` (Modern Professional) và sửa câu trong dự án P1 từ `Thiết kế biểu mẫu nhập liệu.` thành `Thiết kế biểu mẫu nhập liệu và phản hồi lỗi rõ ràng.` trước khi mở Print Preview. Ghi nhận số trang thực tế `N` sau khi phân trang hoàn tất. |
| **Expected Output** | Live Preview, Print Preview và tệp PDF đều có câu mới và đủ các mục của fixture theo đúng mẫu đang chọn. Print Preview và PDF đúng khổ A4 dọc (210 x 297 mm). Tệp PDF mở được, có đúng `N` trang, hiển thị rõ tiếng Việt có dấu và dấu đầu dòng, không xuất hiện trang trắng thừa, lặp mục, cắt chữ hay tràn mép, và không dính khung Editor, thanh công cụ hay khung chat. Nút Xuất PDF tải tệp trực tiếp mà không bật Print dialog. Đổi lần lượt qua hai mẫu còn lại và quay về Editor vẫn giữ nguyên toàn bộ dữ liệu `CvDocument`. |
| **Test steps** | 1. Nạp fixture `PDF-LONG`, chọn mẫu Modern Professional, kiểm tra Live Preview rồi sửa câu P1 theo đầu vào.<br>2. Mở màn hình Bản in và PDF, ghi lại số trang `N` và rà nội dung từng trang.<br>3. Bấm Xuất PDF, mở tệp vừa tải về để kiểm tra khổ giấy, hướng trang, số trang `N`, dấu tiếng Việt và câu P1 mới.<br>4. Quay về Editor, đổi lần lượt sang Engineering & Projects và Classic Professional, lặp lại bước 2 và bước 3 cho từng mẫu, rồi quay lại Editor đối chiếu dữ liệu gốc. |
| **Actual Output** | Chưa thực hiện. Khi chạy sẽ ghi lại phiên bản Edge, mã từng mẫu, số trang `N` tương ứng, tên và dung lượng tệp PDF cùng kết quả mở kiểm tra từng trang. |
| **Result** | **Failed** (chưa thực hiện kiểm thử). |

<a id="tc-vmi-01"></a>

#### Test case 6: TC-VMI-01 (Voice Mock Interview)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Luồng phỏng vấn giọng nói song ngữ, xác nhận bản nháp STT và xử lý câu trả lời vượt mốc 180 giây |
| **Related Use case** | UC-VMI-01<br>UC-VMI-02<br>UC-VMI-03 |
| **Context** | Kiểm thử đồng thời hai mức trên backend NestJS nhánh `hoang/voice-mock-interview`: (a) bộ E2E tự động (`vmi-sessions.e2e-spec.ts`, `vmi-audio.e2e-spec.ts`, `vmi-interview-flow.e2e-spec.ts`) kiểm tra đầy đủ trạng thái HTTP và nghiệp vụ; (b) lượt đo loopback thật ngày 30/11/2026 trên CPU i5-12500H với `faster-whisper` (`small`, CPU int8, 4 luồng), dịch vụ `VieNeu TTS` (Turbo FP32, giọng Nhật Phong cho VI và Alba cho EN) và ngân hàng 2.355 câu hỏi hoạt động trên Supabase. |
| **Input Data** | Tạo phiên không CV (`position = BACKEND`, `level = INTERN`, `language = vi` và `en`, `targetQuestionCount = 5`). Thử gọi `POST /vmi/sessions/:id/start` với `{ deviceReady: false }` rồi gọi lại với `{ deviceReady: true }`. Tải audio câu hỏi tại `GET /vmi/sessions/:id/questions/:questionId/audio`. Gửi tệp audio hợp lệ tới `POST /vmi/sessions/:id/transcribe` (clip 26,36 giây VI và 26,68 giây EN trong lượt đo thật; thêm một lượt nộp câu trả lời sau 185 giây trong E2E để kiểm tra ngưỡng `BR-VMI-03`). |
| **Expected Output** | Yêu cầu bắt đầu phiên với `deviceReady: false` bị từ chối `400` và giữ trạng thái `SETUP`. Khi `deviceReady: true`, phiên chuyển sang `IN_PROGRESS` và trả câu hỏi mở đầu. Endpoint TTS trả `200` kèm `audio/wav` hợp lệ (PCM16 mono 44,1 kHz) đúng ngôn ngữ phiên. Endpoint `/transcribe` chỉ trả bản nháp văn bản để ứng viên xem và sửa, không tự động nộp vào phiên. Khi người dùng xác nhận và gửi `POST /vmi/sessions/:id/answers`, hệ thống ghi nhận đáp án, đánh dấu `timedOut: true` nếu `elapsedSeconds > 180` mà không hủy câu trả lời, rồi chuyển sang câu kế tiếp cho tới câu kết thúc. |
| **Test steps** | 1. Gửi `POST /vmi/sessions` tạo phiên mới và xác nhận trạng thái ban đầu là `SETUP`.<br>2. Gửi `POST /vmi/sessions/:id/start` với `{ deviceReady: false }`, kiểm tra mã lỗi `400`, sau đó gửi lại `{ deviceReady: true }` để nhận câu hỏi mở đầu.<br>3. Gọi `GET /vmi/sessions/:id/questions/:questionId/audio` để lấy âm thanh WAV và xác nhận có thể phát lại nhiều lần không đổi trạng thái phiên.<br>4. Gửi audio tới `POST /vmi/sessions/:id/transcribe`, kiểm tra phản hồi trả bản nháp và trạng thái câu hỏi vẫn chờ xác nhận.<br>5. Sửa bản nháp rồi nộp qua `POST /vmi/sessions/:id/answers` (kèm một lượt vượt 180 giây), đối chiếu cờ `timedOut` và câu hỏi kế tiếp. |
| **Actual Output** | Toàn bộ ca E2E liên quan trong `vmi-sessions.e2e-spec.ts`, `vmi-audio.e2e-spec.ts` và `vmi-interview-flow.e2e-spec.ts` đạt (`167/167` test E2E pass khi chạy `npm run test:e2e -- --runInBand`): chặn `deviceReady: false` bằng `400`, STT chỉ trả bản nháp và không tự nộp, lượt quá 180 giây được ghi nhận với `timedOut: true`. Trong 12 lượt đo loopback thật với Whisper small và VieNeu TTS, 12/12 lượt giải mã WAV thành công; độ trễ gửi audio đến bản nháp p95 là 4,47 đến 5,36 giây (VI) và 3,30 đến 3,36 giây (EN); thời gian từ nộp câu trả lời đến có WAV câu kế p95 là 4,86 giây ở chế độ tag cục bộ và 9,75 đến 9,94 giây ở chế độ tự động (0/12 lượt vượt mốc 10 giây). Chưa kiểm thử nghiệm thu bằng micro thật trên trình duyệt người dùng cuối. |
| **Result** | **Passed** (E2E tự động và đo loopback dịch vụ Speech thật). |

<a id="tc-vmi-02"></a>

#### Test case 7: TC-VMI-02 (Voice Mock Interview)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Chấm điểm độc lập tại backend theo công thức 50/30/20 và kiểm tra giá trị biên phân loại chưa làm tròn |
| **Related Use case** | UC-VMI-04: Tổng hợp, đánh giá buổi phỏng vấn. |
| **Context** | Chạy bộ unit test (`vmi-scoring.util.spec.ts`, `gemini-ai.provider.spec.ts`) và E2E (`vmi-evaluation.e2e-spec.ts`) trên NestJS với mock `AiProvider` có kiểm soát điểm thành phần, gồm cả tình huống AI cố tình chèn thêm trường `overallScore` hoặc `band` sai lệch. |
| **Input Data** | Ba nhóm đầu vào kiểm thử: (1) Phiên đã `ENDED` nhưng có 0 câu trả lời; (2) Phiên đang ở `IN_PROGRESS` (chưa kết thúc); (3) Phiên đã `ENDED` có câu trả lời với các bộ điểm thành phần ở mốc biên: `(49.99, 49.99, 49.99)`, `(50, 50, 50)`, `(74.99, 74.99, 74.99)`, `(75, 75, 75)`, và bộ `(74.999, 74.999, 74.999)` có đính kèm trường giả `overallScore: 100, band: "GREEN"` từ AI. Chạy ở cả ngôn ngữ `vi` và `en`. |
| **Expected Output** | Phiên có 0 câu trả lời trả `422 Unprocessable Entity` và không lưu báo cáo. Phiên chưa kết thúc bị từ chối `409 Conflict`. Với phiên hợp lệ, backend bỏ qua mọi điểm tổng do AI gửi thêm, tự tính `rawScore = technical * 0.5 + problemSolving * 0.3 + communication * 0.2`, phân loại band trên giá trị chưa làm tròn (`49.99` và `49.999` thuộc `RED`; `50` và `74.99` và `74.999` thuộc `YELLOW`; `75` thuộc `GREEN`), sau đó mới làm tròn `overallScore` 2 chữ số thập phân khi trả JSON. Báo cáo trả đủ `strengths`, `knowledgeGaps`, `suggestedAnswers`, `reviewTopics`, `recommendation` và `disclaimer` đúng ngôn ngữ phiên. |
| **Test steps** | 1. Kết thúc sớm một phiên chưa có câu trả lời nào và gọi `POST /vmi/sessions/:id/evaluate`, kiểm tra mã `422`.<br>2. Gọi `POST /vmi/sessions/:id/evaluate` khi phiên vẫn đang `IN_PROGRESS`, kiểm tra mã `409`.<br>3. Hoàn tất lượt trả lời, gọi `POST /vmi/sessions/:id/evaluate` với từng bộ điểm biên `49.99`, `50`, `74.99`, `74.999`, `75`.<br>4. Đối chiếu giá trị `overallScore`, `band`, `recommendation` và `disclaimer` trả về ở cả `POST /evaluate` và `GET /report`, đồng thời kiểm tra tài khoản khác gọi vào bị trả `404`. |
| **Actual Output** | Toàn bộ test trong `vmi-scoring.util.spec.ts`, `gemini-ai.provider.spec.ts` và `vmi-evaluation.e2e-spec.ts` đều đạt (nằm trong tổng `352/352` unit test và `167/167` E2E test pass). Phiên 0 câu trả `422` không tạo báo cáo; điểm `49.99` xếp `RED`, `74.99` và `74.999` xếp `YELLOW` dù giá trị hiển thị làm tròn lên `75`, `75.00` xếp `GREEN`; mọi trường `overallScore`/`band` do AI tự chèn bị bỏ qua hoàn toàn; `recommendation` và `disclaimer` khớp ngôn ngữ phiên; người dùng khác nhận `404`. |
| **Result** | **Passed** (Unit test và HTTP E2E). |

<a id="tc-vmi-03"></a>

#### Test case 8: TC-VMI-03 (Voice Mock Interview)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Bảo toàn dữ liệu phiên và khôi phục câu hỏi, báo cáo khi dịch vụ AI lỗi hoặc timeout |
| **Related Use case** | UC-VMI-02<br>UC-VMI-04 |
| **Context** | Chạy bộ kiểm thử chịu lỗi `vmi-resilience.e2e-spec.ts` và `vmi.service.spec.ts` trên NestJS với mock `AiProvider` giả lập lỗi HTTP `502`, `503` (Service Unavailable) và `504` (Gateway Timeout), kèm kiểm tra gửi song song hai yêu cầu retry cùng lúc. |
| **Input Data** | Phiên `IN_PROGRESS` mục tiêu 5 câu: (1) Nộp câu trả lời hợp lệ ở lượt đang mở trong khi `generateNextQuestion` ném lỗi `504` (timeout) ở lần gọi đầu, sau đó hồi phục ở lần gọi retry; (2) Gửi đồng thời hai request `POST /vmi/sessions/:id/next-question/retry`; (3) Sau khi phiên `ENDED`, gọi `POST /vmi/sessions/:id/evaluate` khi `evaluateInterview` ném `503`/`504`, sau đó phục hồi và gọi `POST /vmi/sessions/:id/report/retry`. |
| **Expected Output** | Khi `generateNextQuestion` lỗi, câu trả lời vừa nộp vẫn được lưu trọn vẹn trong phiên, cờ `pendingNextQuestion` bật `true`, API trả mã lỗi `503`/`504` có cấu trúc (không lộ khóa bí mật hay nội dung lỗi nội bộ), và không cho nộp thêm câu trả lời trùng. Khi gọi `POST /next-question/retry`, yêu cầu song song thứ hai bị chặn `409`, chỉ gọi AI đúng 1 lần, sinh đúng câu tiếp theo mà không sinh thừa câu thứ 6. Khi `evaluateInterview` lỗi, phiên chuyển sang `REPORT_FAILED`, giữ nguyên 100% transcript, không tự gán `0%`, và cho tạo lại báo cáo thành công qua `POST /report/retry` khi AI hồi phục. |
| **Test steps** | 1. Nộp câu trả lời khi mock `generateNextQuestion` trả `504`, kiểm tra API trả `504` sạch và `GET /vmi/sessions/:id` vẫn giữ đủ câu trả lời vừa nộp.<br>2. Thử nộp lại câu trả lời trùng lúc `pendingNextQuestion = true`, kiểm tra bị chặn `409`.<br>3. Bật AI hồi phục và bắn song song hai request `POST /vmi/sessions/:id/next-question/retry`, xác nhận chỉ một request thành công, không trùng câu hỏi.<br>4. Kết thúc phiên, cho `evaluateInterview` trả `503`/`504`, xác nhận phiên chuyển `REPORT_FAILED` và transcript còn nguyên.<br>5. Cho AI hồi phục và gọi `POST /vmi/sessions/:id/report/retry`, kiểm tra trạng thái chuyển sang `EVALUATED` và báo cáo khớp toàn bộ transcript đã lưu. |
| **Actual Output** | Toàn bộ các ca trong `vmi-resilience.e2e-spec.ts` và `vmi.service.spec.ts` đều đạt (`352/352` unit test và `167/167` E2E test pass). Dữ liệu câu trả lời và transcript được bảo toàn 100% qua mọi lỗi `502`/`503`/`504`, khóa chống gọi đồng thời ngăn gọi AI hai lần, không rò rỉ chuỗi nhạy cảm trong phản hồi lỗi, và cả hai nhánh `/next-question/retry` lẫn `/report/retry` đều khôi phục phiên hoàn chỉnh. |
| **Result** | **Passed** (Unit test và HTTP E2E). |

<a id="tc-jm-01"></a>

#### Test case 9: TC-JM-01 (Job Matching & Skill Gap)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Kiểm tra dữ liệu đầu vào CV và JD |
| **Related Use case** | UC-JM-01: Đánh giá mức phù hợp CV–JD. |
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
