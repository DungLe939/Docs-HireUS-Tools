# Bối cảnh dự án HireUS Tools

> Cập nhật 17/12/2026 từ đặc tả PA02, hồ sơ họp, xác nhận của Dũng (gồm quyết định 17/12/2026 cho Job Matching), thông báo LMS cho PA03–PA04, hồ sơ thiết kế PA03, hồ sơ kiểm thử PA04 và cấu trúc mới của `backend/database/`.

## Nguồn đang dùng

| Nội dung | Nguồn |
| --- | --- |
| Hành vi, FR/BR/NFR, Use Case | [Requirements Analysis PA02](./PA02/Submission/Requirements_Analysis.md) và [HTML](./PA02/Submission/Requirements_Analysis.html) |
| Yêu cầu & thiết kế PA03 (Design Report) | [Thông báo PA03](./PA03/Material/Thông_báo_PA03.md), [Template#2-ThietKe-Compact-2019.pdf](./PA03/Material/Template%232-ThietKe-Compact-2019.pdf), [Design Report PA03](./PA03/Submission/Design_Report.md), [HTML](./PA03/Submission/Design_Report.html) (bản `1.0`, chưa xác nhận nộp/duyệt) và [hồ sơ tổng hợp PA03](./PA03/Submission/README.md) (kèm bộ sơ đồ Figma) |
| Yêu cầu & báo cáo PA04 (Test Report) | [Thông báo PA04](./PA04/Material/Thông_báo_PA04.md), [Template#3-KiemThu-Compact.pdf](./PA04/Material/Template%233-KiemThu-Compact.pdf), [Test Report PA04](./PA04/Submission/Test_Report.md) và [HTML](./PA04/Submission/Test_Report.html) (bản `1.0`, chưa xác nhận nộp/duyệt) |
| Quyết định họp, phân công và mốc công việc | [Hồ sơ họp](./Meetings/README.md), gồm PDF gốc và xác nhận bổ sung |
| Bối cảnh, dự toán và kế hoạch ban đầu | [Proposal PA01](./PA01/Submission/Project_Proposal.md) và [HTML](./PA01/Submission/Project_Proposal.html) |
| Theo dõi các mốc có nguồn | [Timeline](./WEEKLY_TIMELINE.md) |

Khi cùng nội dung mâu thuẫn, lấy phiên bản nội dung mới nhất theo
[quy tắc nguồn](../.agents/rules/source-of-truth.md). Proposal và bài nguồn thành viên
không thay thế các điều chỉnh mới hơn trong PA02. Biên bản xác nhận việc giao việc,
không chứng minh công việc đã hoàn thành.

## Môn học và thành viên

- Môn: Nhập môn Công nghệ Phần mềm, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.
- GVTH: Thầy Ngô Ngọc Đăng Khoa. GVLT: Thầy Phạm Minh Tuấn.
- Nhóm 02; trưởng nhóm: Lê Tấn Dũng.
- Scrum trên Jira; mã nguồn tổ chức thành repo cha và ba repo con Frontend, Backend, Docs
  theo [biên bản 12/10](./PA01/Team_Decision/Meeting_01.md).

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

Chi tiết nghiệp vụ và các điểm cần chốt xem [ghi chú PA02](./PA02/Submission/README.md).
CV có cả xem trước trang in và xuất PDF theo xác nhận của Dũng ngày 13/11/2026.
Ảnh prototype có thể khác đặc tả mới nhất; không lấy số câu hỏi, công thức điểm hoặc
chức năng trong ảnh để thay FR/BR/NFR.

## Đợt bài nộp đang mở (PA03 & PA04)

Thông tin lấy trực tiếp từ thông báo LMS và hai biểu mẫu mở ngày 26/11/2026; đây là yêu cầu đợt nộp mới, chưa phải trạng thái hoàn thành hay đã nộp:

- **PA03 — Tài liệu Design Report:** Hạn chót tiêu đề `05/12/2026` (hệ thống LMS đóng lúc `00:00` ngày `06/12/2026`). Nộp `01` `.md` + `01` `.html` visualize từ `.md`; mỗi nhóm `01` thành viên nộp. Nội dung theo [biểu mẫu PA03](./PA03/Material/Template%232-ThietKe-Compact-2019.pdf) gồm Bảng đánh giá thành viên, Mô hình quan niệm, Thiết kế kiến trúc và Thiết kế dữ liệu. Hiện đã có `Design_Report.md`, `Design_Report.html` bản `1.0` và bộ 11 sơ đồ thiết kế (9 sơ đồ Figma tại `EER/`, `architecture/`, `logical_ERD/` và 2 sơ đồ luồng AI trong `AI_flow/`) tại [PA03/Submission/README.md](./PA03/Submission/README.md) *(chưa xác nhận nộp/duyệt)*.
- **PA04 — Tài liệu kiểm thử (Test Report):** Hạn chót tiêu đề `12/12/2026` (hệ thống LMS đóng lúc `00:00` ngày `13/12/2026`). Nộp `01` `.md` + `01` `.html` visualize từ `.md`; mỗi nhóm `01` thành viên nộp. Nội dung theo [biểu mẫu PA04](./PA04/Material/Template%233-KiemThu-Compact.pdf) gồm Bảng đánh giá thành viên, Danh sách các test case và Đặc tả `9–10` test case quan trọng nhất. Hiện đã có `Test_Report.md` và `Test_Report.html` bản `1.0` (10 test case thuộc bốn phân hệ kèm 20 ảnh minh chứng kiểm thử và chữ ký) tại `PA04/Submission/` *(chưa xác nhận nộp/duyệt)*.

## Công nghệ và tình trạng

Next.js và NestJS được thống nhất từ họp 12/10. Phần cơ sở dữ liệu và ORM dự kiến
dùng Prisma cục bộ trong họp 12/10 và Proposal PA01 nay được nhóm chốt chuyển sang
**Supabase (nền PostgreSQL)** (dùng `Supabase Database`, `Supabase Auth`, `Supabase Storage`
và `RLS` qua `@supabase/supabase-js` / `@supabase/ssr`), kết hợp hỗ trợ đồng bộ schema/dữ liệu
về **PostgreSQL Local** khi phát triển và kiểm thử cục bộ phía Backend theo
[xác nhận 30/11–01/12](./Meetings/README.md#xác-nhận-bổ-sung-của-dũng--30112026);
các bài nộp `PA01`–`PA02` giữ nguyên lịch sử, còn tài liệu thiết kế 8 bảng đã có SQL khởi tạo (gốc PR #7 commit `f2615c2`: `SUPABASE_CREATION.sql`, `SUPABASE_PULL_LOCAL.ps1`), nay được quy hoạch trong `backend/database/` thành `migrations/` (`001_core_job_tracking_vmi_bank.sql`), `scripts/` (`pull_local.sh`, `pull_local.ps1`), `docs/` (`core_and_job_tracking.md`, `google_oauth.md`, `read_access.md`) và mục lục `README.md` (3 cột mở rộng của `job_opportunities` nằm trên nhánh `origin/cao/job-tracking`, commit `ceec692`). Theo bộ sơ đồ thiết kế PA03 xuất từ Figma (đồng bộ ngày `05/12/2026`, tổng hợp tại [PA03/Submission/README.md](./PA03/Submission/README.md)), kiến trúc tổng thể gồm tầng trình duyệt `Next.js App Router`, máy chủ `NestJS Modular Monolith` (3 lớp: Presentation/API Gateway, Domain Modules + Deterministic Scorers, Data Access & Provider Ports), kho dữ liệu chung `Supabase Cloud` + `PostgreSQL Local Sync`, cùng hạ tầng AI & RAG trên **Kaggle** gồm **Qdrant (`Qdrant Vector Database`)** (Filterable HNSW + Cosine, lọc `canonical_code`, phục vụ RAG cho `Skill Gap` `UC-JM-03`/`FR-JM-23`) và **`FastAPI Speech Services (Local / GPU)`** chạy các mô hình mã nguồn mở từ **Hugging Face Hub** (**`Whisper STT`** bản nháp theo lượt, **`Qwen ASR`** / `Qwen STT` bản chép cuối sau phiên và **`VieNeu TTS`** Việt/Anh — không còn `Zonos`), kết hợp **Google Gemini / DeepSeek API** và các nguồn ngoài (`GitHub`, `Facebook` / `LinkedIn` / `TopCV`). Thiết kế dữ liệu PA03 trên Figma gồm **25 thực thể** EER và **27 bảng quan hệ chuẩn 3NF** theo 5 cụm (bổ sung `cv_documents` tách khỏi `cvs`, 3 cột trích xuất mới trên `job_opportunities`, và cấu trúc 2 tầng bản chép `draft_answer_text`/`final_answer_text` cho `VMI`). Bộ sơ đồ phản ánh thiết kế mới nhất trên Figma; tài liệu này không xác nhận mọi dịch vụ, schema mở rộng hoặc tích hợp ứng dụng đã triển khai hoàn chỉnh. Theo [xác nhận ngày 17/12/2026](./Meetings/README.md#xác-nhận-bổ-sung-của-dũng--17122026), phân hệ Job Matching & Skill Gap đã bỏ bước *Kiểm tra và xác nhận thông tin bóc tách* (`UC-JM-02` / `FR-JM-11`) ở cả Frontend và Backend để chấm điểm thẳng sau khi bóc tách, vẫn giữ nguyên quy tắc dừng cảnh báo khi lệch hẳn chuyên môn (`BR-JM-01`). Theo [xác nhận ngày 18/12/2026](./Meetings/README.md#xác-nhận-bổ-sung-của-dũng--18122026), cơ chế chấm điểm được chuyển sang công thức nhị phân `2.0.0` (Đạt/Chưa đạt, đồng trọng số, bỏ trần `79%`, lọc tiêu chí ngoài trọng tâm và hạ trần kỹ năng mềm giữ lại xuống mức ưu tiên), vẫn tương thích ngược khi đọc các phiên `1.0.0` cũ.

Kế hoạch ban đầu là 8 tuần, 4 sprint, 8 giờ/người/tuần, tổng 256 người-giờ.
[Kế hoạch triển khai](./PA01/Team_Decision/Material/HireUS_Implementation_Plan.md)
tách các giả định này khỏi công việc được giao trong tháng 11.

Họp 09/11 giao triển khai từng epic đến **23:59 ngày 15/11/2026**, họp tiếp lúc
**21:00 ngày 16/11/2026**. Đây là mốc giao việc, chưa phải trạng thái hoàn thành.
Chưa xác nhận đã nộp bài, được giảng viên duyệt, database hoạt động hay tiến độ Jira.

## Quy ước duy trì

- Nội dung thay đổi trong báo cáo phải được cập nhật ở cả Markdown và HTML.
- Bài nguồn và PDF gốc được giữ để truy vết; không sửa lịch sử cho giống đặc tả mới.
- Cập nhật quyết định trong hồ sơ họp, yêu cầu trong PA02, đề bài/bài nộp các đợt trong `PA01`–`PA04`; các trang tổng quan dẫn về đó thay vì tạo thêm bản đặc tả.
- Không lưu khóa kết nối thực tế vào tài liệu hoặc suy trạng thái đã làm từ kế hoạch.
