# Hồ sơ họp nhóm HireUS

> Đồng bộ 13/11/2026 từ PDF do Dũng cung cấp. Các số 01–05 là thứ tự bản ghi trong
> PDF, không suy ra có đủ biên bản cho mọi cuộc họp đã diễn ra.

## Nguồn gốc

[PDF gốc](./Material/Meeting_Minutes_2026-11-13.pdf) được sao chép nguyên byte từ
“Biên bản họp nhóm NMCNPM.pdf” do Dũng chỉ ra trong Downloads; ngày trong tên file
là ngày tiếp nhận, không phải ngày của mọi cuộc họp. PDF có 10 trang:
năm bản ghi họp ở trang 1–9 và bảng thông tin thành viên ở trang 10.
SHA-256 của bản gốc được lưu tại [Material/README.md](./Material/README.md).

Các bản Markdown là bản chép có biên tập trình bày, giữ quyết định và mốc như nguồn.
Cột điểm danh đã được đối chiếu trực quan với các ô đánh dấu trong PDF.
Không bổ sung người chủ trì, thư ký, deadline hoặc task không được nguồn xác nhận.

## Các biên bản

| Bản ghi | Ngày/giờ theo nguồn | Nội dung | Trang PDF |
| --- | --- | --- | --- |
| [01](../PA01/Team_Decision/Meeting_01.md) | 12/10/2026, 20:25–22:00 | Cấu trúc repo, Scrum/Jira, công nghệ và hạn chọn ý tưởng | 1–2 |
| [02](../PA01/Team_Decision/Meeting_02.md) | 14/10/2026, 20:30–22:00 | Bốn ý tưởng và lựa chọn đề tài | 3 |
| [03](./Meeting_03.md) | 01/11/2026, 21:00–22:00; ngày có thể ghi nhầm | Quy trình Jira, nhận epic, đề xuất task để Dũng duyệt | 4–5 |
| [04](./Meeting_04.md) | 01/11/2026, 21:00–23:00 | Phân tích P2, diagram, prototype Figma và style chung | 6–7 |
| [05](./Meeting_05.md) | 09/11/2026, 21:00–23:00 | Triển khai epic, UI chung và database | 8–9 |

Hai biên bản đầu giữ vị trí cũ ở PA01 để không làm hỏng đường dẫn.

## Xác nhận bổ sung của Dũng — 13/11/2026

- Phân công hiện tại: **Khoa — CV Builder & SeekerBot; Hoàng — Voice Mock Interview;
  Dũng — Job Matching & Skill Gap; Cao — Job Tracking**.
  Đây là xác nhận hiện tại, không chép ngược vào các cuộc họp như lời nói tại thời điểm đó.
- Phạm vi CV có **cả preview và xuất PDF**. Đã cập nhật trong đặc tả PA02
  (FR-CV-22, BR-CV-04/08, NFR-CV-05, UC-CV-09), thay ghi chú SCRUM-16 chưa chốt.
  Bài nguồn cũ và PDF không bị sửa ngược theo quyết định mới này.
- Bản ghi 03 ghi ngày 01/11 nhưng deadline 31/10; Dũng cho biết có thể người ghi
  biên bản quên cập nhật. Giữ nguyên mốc theo PDF, chưa tự thay bằng một ngày khác.
- Với chỗ vừa ghi chọn ý tưởng ngày 14/10 vừa ghi hạn 15/10, Dũng không yêu cầu
  truy lại ngày chốt chính xác. Giữ diễn biến theo nguồn, không dùng nó để suy lịch sprint.

Thời gian bản ghi 03 trùng một phần bản ghi 04. Chưa đủ căn cứ kết luận là một buổi
hay hai buổi; giữ hai bản riêng theo PDF. Các bất nhất này không chặn triển khai epic.

## Xác nhận bổ sung của Dũng — 30/11/2026

- Nhóm chốt chuyển cơ sở dữ liệu sang **Supabase** (nền PostgreSQL vận hành trên Supabase, dùng `Supabase Database`, `Supabase Auth`, `Supabase Storage` và `RLS` qua SDK `@supabase/supabase-js` / `@supabase/ssr`) thay cho phương án Prisma ORM dự kiến trong họp 12/10 và Proposal PA01.
- Các bài nộp `PA01` và `PA02` đã nộp được giữ nguyên làm tài liệu lịch sử; quyết định mới này là căn cứ cho triển khai hiện tại và phần thiết kế dữ liệu của **PA03 (Design Report)**.
- **Bổ sung thống nhất 01/12/2026 (Dũng & Cao):** Dùng **Supabase (PostgreSQL)** trên Cloud làm nguồn chung, kết hợp hỗ trợ đồng bộ schema và dữ liệu từ Supabase về **PostgreSQL Local** để phục vụ phát triển và kiểm thử cục bộ phía Backend (script khởi tạo 8 bảng `backend/database/SUPABASE_CREATION.sql` và `SUPABASE_PULL_LOCAL.ps1` đã có trên nhánh `main` của Backend qua PR #7, commit `f2615c2`).
- **Bổ sung xác nhận 02/12/2026 (Dũng — Job Matching & Skill Gap):** Chốt dùng **Qdrant (`Qdrant Vector Database`)** làm kho chỉ mục tri thức RAG bên ngoài CSDL PostgreSQL chính (lọc payload `canonical_code` trên chỉ mục *Filterable HNSW* kết hợp độ tương đồng `Cosine`) phục vụ truy xuất tài liệu học tập chính thống cho chức năng gợi ý bổ sung kỹ năng thiếu (`UC-JM-03`, `FR-JM-23`) trong thiết kế **PA03**.
- **Bổ sung đồng bộ sơ đồ thiết kế PA03 từ Figma — 05/12/2026 (nguồn tại `docs/PA03/Submission/images/`):** Nhóm cập nhật bộ 10 sơ đồ thiết kế (9 sơ đồ xuất từ Figma gồm 1 EER chuẩn Elmasri & Navathe với **25 thực thể chính** — 21 mạnh + 4 yếu, 4 nhóm chuyên biệt hóa rời nhau `(d)` gồm 8 lớp con với 3 toàn phần `══(d)` và 1 từng phần `──(d)` tại `skill_gap_recommendations`, 32 mối kết hợp; 3 sơ đồ kiến trúc dọc/phân tầng/triển khai 5 khối; 5 sơ đồ Logical ERD gồm **27 bảng quan hệ chuẩn 3NF**, 230 cột hiển thị trên sơ đồ logic, 34 mối liên kết theo 5 cụm; cùng sơ đồ luồng RAG `AI_flow/HireUS_RAG_Workflow.png` cho `Skill Gap`, kèm 4 ảnh chữ ký tại `images/chu_ky/`). Các điểm kiến trúc và dữ liệu trọng yếu chốt trên bộ sơ đồ Figma gồm: tách bảng yếu `cv_documents` khỏi `cvs` (`cvs` giữ 3 cột lõi, `cv_documents.template_code` `varchar(64)` tham chiếu `cv_templates.code`, `cv_templates` gồm 6 cột) và có `user_achievements.description` (Cụm 1); bổ sung 3 cột trích xuất `required_skills`, `min_experience_months`, `education_requirement` trên `job_opportunities` (Cụm 3, khớp commit `ceec692` trên `origin/cao/job-tracking`), giữ 5 cột `job_sources` và `UK1(user_id, job_id)` trên `notifications`; cập nhật `VMI` sang mô hình 2 tầng bản chép giọng nói (**`Whisper STT`** bản nháp theo lượt + **`Qwen ASR`** / `Qwen STT` bản chép cuối sau phiên + **`VieNeu TTS`** Việt/Anh chạy qua **`FastAPI Speech Services (Local / GPU)`** trong hạ tầng AI & RAG trên **Kaggle** cùng **Qdrant Vector Database**, tải trọng số từ **Hugging Face Hub**, bỏ `Zonos`), tương ứng trên CSDL gồm `interview_sessions` 14 cột (có `interview_plan`/`pending_next_question`/`started_at`, không dùng `updated_at`), `interview_turns` 14 cột (tách cặp bản chép `draft_answer_text`/`final_answer_text`, kèm `audio_storage_path`, `cv_based` và `UK1(session_id, turn_order)`), và `interview_reports` 12 cột (không lưu cột `disclaimer`). Chi tiết đối chiếu nằm tại [PA03/Submission/README.md](../PA03/Submission/README.md); các bài nộp `PA01`–`PA02` vẫn giữ nguyên làm tài liệu lịch sử.

## Xác nhận bổ sung của Dũng — 17/12/2026

- Đối với phân hệ **Job Matching & Skill Gap**, Dũng chốt **loại bỏ bước Kiểm tra và xác nhận thông tin bóc tách** (`UC-JM-02` / yêu cầu chức năng *Kiểm tra, chỉnh sửa và xác nhận dữ liệu bóc tách* `FR-JM-11`) khỏi luồng triển khai hiện tại ở cả Frontend và Backend để tránh buộc người dùng xác nhận lại giữa chừng trước khi xem kết quả.
- Luồng đánh giá mức phù hợp CV–JD hiện chạy liền mạch trong một yêu cầu (`POST /job-matching/analyses`): bóc tách dữ liệu CV–JD, kiểm tra quy tắc hướng chuyên môn (*Xác định và kiểm tra hướng chuyên môn* `BR-JM-01`), rồi đối chiếu bằng chứng và chấm điểm chính xác (`BigInt` kèm trần `79%` khi thiếu yêu cầu bắt buộc); gỡ bỏ endpoint `PATCH /job-matching/analyses/:id/confirm`.
- Vẫn **giữ nguyên quy tắc dừng và cảnh báo khi lệch hẳn chuyên môn** (`BR-JM-01`, trạng thái `incompatible_domain`) để nhắc người dùng chọn lại CV hoặc JD phù hợp trước khi chấm điểm.
- Các bài nộp `PA02`, `PA03`, `PA04` trước đó được giữ nguyên làm tài liệu lịch sử; xác nhận ngày `17/12/2026` này là căn cứ cho hợp đồng REST API tại `backend/contracts/job-matching.openapi.yaml` và triển khai thực tế hiện tại.

## Xác nhận bổ sung của Dũng — 18/12/2026

- Đối với phân hệ **Job Matching & Skill Gap**, chuyển cơ chế chấm điểm sang công thức nhị phân `2.0.0`: mỗi tiêu chí chỉ nhận hai mức **Đạt** (`1`) hoặc **Chưa đạt** (`0`) theo quy tắc Chặt (bắt buộc có bằng chứng thực hành cụ thể trong dự án/kinh nghiệm hoặc đạt ngưỡng; kỹ năng chỉ liệt kê ở mục kỹ năng/tiêu đề được tính chưa đạt).
- Áp dụng **đồng trọng số `1:1`** cho mọi mức độ quan trọng và **bỏ quy tắc trần `79%`** (`finalScore = rawScore = Số tiêu chí đạt / Tổng số tiêu chí`). Migration `003_job_matching_remove_79_cap.sql` gỡ ràng buộc trần điểm cũ trên bảng kết quả đối chiếu nhưng vẫn giữ đọc tương thích ngược cho các phiên `1.0.0` trước đó.
- Chuyển nhóm **điều kiện làm việc** (toàn thời gian/bán thời gian, onsite/remote/hybrid, cam kết thời gian, lịch làm việc) sang chỉ ghi nhận nguồn (`source_record_only`), loại năm phẩm chất/thái độ chung khó kiểm chứng nguyên văn cùng khẩu hiệu chung `"clean code"`, và hạ trần các kỹ năng mềm giữ lại xuống mức ưu tiên (`preferred`) để không báo thiếu mục bắt buộc.
- Nguồn ghi nhận nằm tại `backend/README.md`, `backend/contracts/job-matching.openapi.yaml` và `backend/database/migrations/003_job_matching_remove_79_cap.sql`. Các bài nộp `PA02`–`PA04` trước đó được giữ nguyên làm tài liệu lịch sử.

## Đưa quyết định vào công việc

- [Bối cảnh dự án](../PROJECT_CONTEXT.md): phân công và cách phối hợp hiện tại.
- [Timeline](../WEEKLY_TIMELINE.md): các mốc giao việc; lịch hẹn khác với đã diễn ra.
- [PA02](../PA02/Submission/README.md): yêu cầu hiện tại và điểm nghiệp vụ cần chốt.
- [PA03](../PA03/Submission/README.md): danh mục sơ đồ Figma mới nhất cùng [Design Report PA03](../PA03/Submission/Design_Report.md) và [HTML](../PA03/Submission/Design_Report.html) (bản `1.0`, chưa xác nhận nộp/duyệt).
- Khi có biên bản mới, lưu nguồn và trang đối chiếu, thêm dòng vào mục lục này,
  cập nhật trang bối cảnh/timeline nếu quyết định mới thay đổi công việc.
- Giao việc không xác nhận đã hoàn thành, đã nộp hoặc được giảng viên duyệt.
