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
| 1 | `TC-JT-01` | Từ chối nguồn không được hỗ trợ | Chức năng thêm nguồn tuyển dụng | Kiểm tra hệ thống chặn URL ngoài nền tảng cho phép và giữ nguyên nguồn hợp lệ đang theo dõi. |
| 2 | `TC-JT-03` | Cập nhật thông báo khi tin hết hạn | Trạng thái tin và thông báo | Kiểm tra chuyển trạng thái tự động sau hạn ứng tuyển và cơ chế chống trùng thông báo. |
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
| **Test case** | Từ chối nguồn không được hỗ trợ |
| **Related Use case** | UC-JT-01: Quản lý nguồn tuyển dụng theo dõi. |
| **Context** | Cơ sở dữ liệu hiện có dữ liệu tuyển dụng từ ITviec và TopCV. Phép thử SQL chạy trên tài khoản A với hai nguồn theo dõi tạm. |
| **Input Data** | Thử thêm URL `https://example.org/jobs`. Dùng tập tin ITviec đã nhập sẵn trong cơ sở dữ liệu để đối chiếu liên kết nguồn. |
| **Expected Output** | Hệ thống từ chối URL không hợp lệ và giữ nguyên hai nguồn đang theo dõi của tài khoản A. Toàn bộ tin ITviec vẫn liên kết đúng với nguồn có `job_sources.source = ITviec`. |
| **Test steps** | 1. Ghi lại hai URL mà tài khoản A đang theo dõi.<br>2. Thử thêm URL `https://example.org/jobs`.<br>3. Kiểm tra thông báo từ chối, sau đó tải lại danh sách để đối chiếu hai URL ban đầu.<br>4. Truy vấn các tin ITviec và kiểm tra khóa liên kết với bảng nguồn. |
| **Actual Output** | Supabase từ chối bản ghi thử khi nền tảng là `example.org` hoặc `sample.org`. Tài khoản A vẫn giữ đủ 2 nguồn theo dõi tạm. Toàn bộ 332 tin ITviec còn liên kết đúng với nguồn. Sau khi hoàn tác dữ liệu thử, số bản ghi thử còn lại là 0. |
| **Result** | **Passed** (tầng cơ sở dữ liệu). |

<a id="tc-jt-03"></a>

#### Test case 2: TC-JT-03 (Job Tracking)

| Trường | Nội dung |
| :--- | :--- |
| **Test case** | Cập nhật thông báo khi tin hết hạn |
| **Related Use case** | UC-JT-02: Nhận thông báo mới theo chu kỳ<br>UC-JT-04: Xem chi tiết và mở tin tuyển dụng gốc. |
| **Context** | Tài khoản A đã nhận thông báo cho tin `JT-102` khi tin còn hạn. Môi trường thử cho phép đổi mốc thời gian và chạy lại lượt kiểm tra nguồn. |
| **Input Data** | Tin `JT-102` ("Frontend Fresher") có hạn nộp lúc 17:00 ngày 10/12/2026 (UTC+7). Kiểm tra ở hai thời điểm 16:55 và 17:05. |
| **Expected Output** | Trước hạn nộp, tin hiển thị nhãn "Còn hạn". Sau hạn nộp, danh sách tin, trang chi tiết và thông báo cùng chuyển sang nhãn "Hết hạn". Thông báo cũ vẫn mở đúng tin `JT-102`, và lượt quét sau hạn không tạo thêm thông báo trùng. |
| **Test steps** | 1. Đặt thời gian 16:55, mở thông báo và kiểm tra trạng thái tin `JT-102`.<br>2. Chuyển sang 17:05 và chạy một lượt kiểm tra nguồn.<br>3. Tải lại danh sách tin và danh sách thông báo, đếm tổng số thông báo gắn với `JT-102`.<br>4. Mở lại thông báo cũ, đối chiếu mã tin và nhãn trạng thái trên cả ba màn hình. |
| **Actual Output** | Trong phép thử SQL, `JT-102` trả trạng thái còn hạn ở truy vấn đầu và tự chuyển sang hết hạn sau khi chờ 2,2 giây vượt mốc deadline. Thông báo cũ vẫn trỏ đúng tới tin `JT-102`. Khi chèn thêm thông báo trùng cho cùng tài khoản và cùng mã tin, ràng buộc duy nhất của cơ sở dữ liệu bỏ qua bản ghi trùng nên vẫn giữ 1 thông báo. Tác vụ định kỳ và nhãn hiển thị trên giao diện chưa được kiểm thử. |
| **Result** | **Passed** (tầng cơ sở dữ liệu cho chuyển trạng thái và chống trùng thông báo). |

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
| **Related Use case** | UC-VMI-04: Tổng hợp, đánh giá buổi phỏng vấn. |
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
