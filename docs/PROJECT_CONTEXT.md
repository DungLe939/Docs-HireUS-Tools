# Bối cảnh dự án HireUS Tools

> Cập nhật 13/11/2026 từ đặc tả Week02, biên bản họp và xác nhận của Dũng.

## Nguồn đang dùng

| Nội dung | Nguồn |
| --- | --- |
| Hành vi, FR/BR/NFR, Use Case | [Requirements Analysis Week02](./Week02/Submission/Requirements_Analysis.md) và [HTML](./Week02/Submission/Requirements_Analysis.html) |
| Quyết định họp, phân công và mốc công việc | [Hồ sơ họp](./Meetings/README.md), gồm PDF gốc và xác nhận bổ sung |
| Bối cảnh, dự toán và kế hoạch ban đầu | [Proposal](./Week01/Submission/Project_Proposal.md) và [HTML](./Week01/Submission/Project_Proposal.html) |
| Theo dõi các mốc có nguồn | [Timeline](./WEEKLY_TIMELINE.md) |

Khi cùng nội dung mâu thuẫn, lấy phiên bản nội dung mới nhất theo
[quy tắc nguồn](../.agents/rules/source-of-truth.md). Proposal và bài nguồn thành viên
không thay thế các điều chỉnh mới hơn trong Week02. Biên bản xác nhận việc giao việc,
không chứng minh công việc đã hoàn thành.

## Môn học và thành viên

- Môn: Nhập môn Công nghệ Phần mềm, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.
- GVTH: Thầy Ngô Ngọc Đăng Khoa. GVLT: Thầy Phạm Minh Tuấn.
- Nhóm 02; trưởng nhóm: Lê Tấn Dũng.
- Scrum trên Jira; mã nguồn tổ chức thành repo cha và ba repo con Frontend, Backend, Docs
  theo [biên bản 12/10](./Week01/Team_Decision/Meeting_01.md).

## Phạm vi và người phụ trách hiện tại

Phân công dưới đây được Dũng xác nhận ngày 13/11/2026, thay phân công dự kiến trong
Proposal cho công việc hiện tại. Mỗi thành viên triển khai epic của mình qua các lớp
FE/BE cần thiết; vai trò công nghệ trong Proposal không giới hạn thành viên vào một lớp.

| Thành viên | MSSV | Epic phụ trách | Phối hợp chung |
| --- | --- | --- | --- |
| Võ Minh Khoa | 24120194 | CV Builder & SeekerBot | Tìm hiểu style prototype Figma và MCP theo họp 01/11 |
| Võ Nguyễn Việt Hoàng | 24120249 | Voice Mock Interview | Tạo `ui_context` và nhánh UI theo họp 09/11 |
| Đỗ Chí Cao | 24120270 | Job Tracking | Tạo database và chia sẻ thông tin kết nối theo họp 09/11 |
| Lê Tấn Dũng | 24120290 | Job Matching & Skill Gap | Trưởng nhóm; rà phạm vi và duyệt các đầu việc đề xuất |

Chi tiết nghiệp vụ và các điểm cần chốt xem [ghi chú Week02](./Week02/Submission/README.md).
CV có cả xem trước trang in và xuất PDF theo xác nhận của Dũng ngày 13/11/2026.
Ảnh prototype có thể khác đặc tả mới nhất; không lấy số câu hỏi, công thức điểm hoặc
chức năng trong ảnh để thay FR/BR/NFR.

## Công nghệ và tình trạng

Next.js, NestJS và PostgreSQL được thống nhất trong họp 12/10. Prisma, dịch vụ AI
FastAPI trên Kaggle, DeepSeek, mô hình âm thanh Hugging Face và Docker Compose là
các lựa chọn trong Proposal; tài liệu này không xác nhận chúng đã được tích hợp.

Kế hoạch ban đầu là 8 tuần, 4 sprint, 8 giờ/người/tuần, tổng 256 người-giờ.
[Kế hoạch triển khai](./Week01/Team_Decision/Material/HireUS_Implementation_Plan.md)
tách các giả định này khỏi công việc được giao trong tháng 11.

Họp 09/11 giao triển khai từng epic đến **23:59 ngày 15/11/2026**, họp tiếp lúc
**21:00 ngày 16/11/2026**. Đây là mốc giao việc, chưa phải trạng thái hoàn thành.
Chưa xác nhận đã nộp bài, được giảng viên duyệt, database hoạt động hay tiến độ Jira.

## Voice Mock Interview — cập nhật sau review 13/11/2026

NFR-VMI-01 theo quyết định người dùng: Khi mạng ổn định, mỗi lần chờ không quá 10 giây: (a) từ lúc gửi audio đến lúc nhận văn bản STT, với clip trả lời thông thường đến khoảng 30 giây; (b) từ lúc nộp POST /answers đến khi có audio câu hỏi tiếp theo, gồm AI sinh câu hỏi và TTS. Không tính thời gian người dùng xác nhận/chỉnh sửa văn bản giữa hai bước.
Nguồn hiện hành: [NFR-VMI-01](./Week02/Submission/Requirements_Analysis.md#nfr-vmi-01).

**Cấu hình STT hiện hành 14/11/2026:** small cho CPU/CUDA/auto. Giọng thật trên CPU i5-12500H, 4 luồng, small/int8: các đoạn đến khoảng 20 giây mất khoảng 2–4,3 giây; đoạn 80 giây trung bình 12,4 giây, tối đa 13,2 giây. Số đo espeak trước đây (120s khoảng 5,2s; 180s khoảng 7,5–7,6s) là dữ liệu lịch sử không đại diện cho giọng thật, không chứng minh đạt NFR ở mọi độ dài. Nội suy thô: khoảng 45 giây còn biên an toàn, 60 giây sát trần; đây là ước lượng chưa đo, chưa cộng tinh chỉnh LLM. Trên bộ mẫu tiếng Việt, medium chậm hơn và kém chính xác hơn large-v3-turbo xét tổng thể, không còn là phương án dự phòng được khuyến nghị. Giữ small và khả năng override model; chưa đo GPU.

**Quyết định mở — NFR-VMI-01 và câu trả lời dài:** mục tiêu chờ STT 10 giây chưa được bảo đảm cho mọi câu trả lời tối đa 180 giây (BR-VMI-03, FR-VMI-14). Bản NFR hiện hành mô tả clip thông thường khoảng 30 giây; chưa có quyết định xử lý clip dài. Các hướng cần nhóm/người dùng chọn: giới hạn ghi âm; chấp nhận chờ lâu hơn với câu dài và hiển thị tiến trình; gửi từng đoạn khi đang ghi âm. Chưa chọn hướng nào, không đổi nghiệp vụ, cap audio 195s hay state machine. Deadline HTTP 60s chỉ là chốt lỗi, không chứng minh đạt NFR. Phần chờ AI + TTS chưa được xác nhận đạt.

| Phần việc | Bằng chứng hiện có | Phần còn thiếu |
| --- | --- | --- |
| Task 7/8 | Backend có TTS Zonos, draft STT tách `/answers`, ownership và lỗi sạch | Zonos chưa chạy thật; chưa có số đo AI + TTS |
| Sửa chuẩn hóa số | `9fb9d7a`, số theo vi/en; giữ URL/semver/ngày/IP | Chuỗi số nhóm nghìn trùng semver cần nhãn phiên bản |
| Cấu hình CPU + đo | `74698e6`, small/int8, auto tối đa 4 thread; 5/15/30/60s ×3; bảng small/large là dữ liệu lịch sử | Audio espeak lặp có WER cao; cần giọng người thật |
| Re-review 14/11 | `9f135b2`, `7798094`, `5917532`, `55e5238`: regression IPv4, NFR, deadline 60s, small mọi thiết bị | Số đo espeak là lịch sử; đã có 7 mẫu giọng thật, chưa đo 180s/195s giọng thật hoặc GPU |
| Shutdown + NFR | `34515aa`, teardown model/worker/cache; smoke SIGTERM cả hai model không còn cảnh báo semaphore | Chưa kiểm thử tải hoặc GPU |

Kiểm tra hiện tại: build pass; **305 unit / 8 suites**, **160 e2e / 7 suites**;
**20 test service Python** và **3 test script đo**. Baseline thực tế của re-review 14/11 là 289 unit (yêu cầu ghi 288), 160 e2e,
19 Python; hiện tại 305/160/20, test script vẫn 3. Backend không có test local
chưa commit ở đầu lượt; các ca reviewer đã được commit và giữ nguyên. Số đo/bảng WER và
điều kiện smoke Zonos: `backend/docs/vmi/tts-stt-integration-notes.md` trong workspace.
Small mặc định có max dưới 1,7s ở 5/15/30s trong mẫu tổng hợp này; large/fast có
max dưới 6s ở cùng mốc. Đây chỉ là kết quả latency mẫu; không chứng minh chất
lượng nhận diện hoặc NFR cho giọng thật/GPU. Xem [ngữ cảnh VMI](VMI_CONTEXT.md).

## Quy ước duy trì

- Nội dung thay đổi trong báo cáo phải được cập nhật ở cả Markdown và HTML.
- Bài nguồn và PDF gốc được giữ để truy vết; không sửa lịch sử cho giống đặc tả mới.
- Cập nhật quyết định trong hồ sơ họp, yêu cầu trong Week02; các trang tổng quan dẫn
  về đó thay vì tạo thêm bản đặc tả.
- Không lưu khóa kết nối thực tế vào tài liệu hoặc suy trạng thái đã làm từ kế hoạch.
