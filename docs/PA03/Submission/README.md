# Hồ sơ Thiết kế PA03 — Nhóm 02

> Phiên bản `1.0` hoàn thiện ngày `05/12/2026`, đồng bộ đầy đủ với bộ sơ đồ Figma ngày `05/12/2026`, [thông báo PA03](../Material/Thông_báo_PA03.md) và [biểu mẫu Design Report](../Material/Template%232-ThietKe-Compact-2019.pdf).\
> Hạn chót trên tiêu đề LMS: `05/12/2026` (đóng cổng `06/12/2026, 00:00`). **Trạng thái hiện tại: đã hoàn thiện bản `1.0` (`Design_Report.md` và `Design_Report.html`), sẵn sàng rà soát cuối và nộp LMS.**

[Xem báo cáo trên GitHub Pages](https://dungle939.github.io/hireus-pa03-design-report/)

## File và tài nguyên trong thư mục

- [Design_Report.md](./Design_Report.md): tài liệu thiết kế bản `1.0` trình bày tinh gọn theo hướng Visual-First, đủ 4 mục của biểu mẫu `Template#2-ThietKe-Compact-2019.pdf` (đồng bộ đủ 15 ảnh/SVG, 25 thực thể EER, 5 sơ đồ kiến trúc và luồng AI và đặc tả 27 bảng 3NF).
- [Design_Report.html](./Design_Report.html): bản trình bày trực quan sinh đồng bộ 1:1 từ `Design_Report.md` (bố cục theo mẫu PA01/PA02 với thanh điều hướng trên cùng, mục lục nổi và danh mục 11 sơ đồ, thu gọn mặc định 5 cụm bảng dạng accordion và tự mở đầy đủ khi in PDF A4). Bấm vào sơ đồ hoặc chữ ký để mở ảnh gốc. Giữ Space và kéo để di chuyển ảnh. Giữ Cmd (macOS) hoặc Ctrl (Windows/Linux) rồi lăn chuột để thu phóng tại con trỏ. Phím 0 đưa ảnh về vừa khung, Esc đóng trình xem.
- `images/`: toàn bộ ảnh chữ ký, **11 sơ đồ dùng trong báo cáo**, tổ chức thành 5 thư mục con:
  - `images/AI_flow/`:
    - [HireUS_VMI_Workflow.png](./images/AI_flow/HireUS_VMI_Workflow.png) — Sơ đồ luồng xử lý mô hình AI cho phân hệ `Voice Mock Interview` (Real-time & Hậu xử lý, Mục 3.5.2).
    - [HireUS_RAG_Workflow.png](./images/AI_flow/HireUS_RAG_Workflow.png) — Sơ đồ luồng Retrieval-Augmented Generation (RAG) kết hợp `Qdrant Vector Database` cho phân hệ `Skill Gap` (Mục 3.5.1).
  - `images/chu_ky/`: 4 ảnh chữ ký thành viên ([Khoa.jpg](./images/chu_ky/Khoa.jpg), [Hoang.png](./images/chu_ky/Hoang.png), [Cao.png](./images/chu_ky/Cao.png), [Dung.jpg](./images/chu_ky/Dung.jpg)), thay thế đường dẫn `image/` cũ.
  - `images/EER/`:
    - [HireUS_Conceptual_EER.png](./images/EER/HireUS_Conceptual_EER.png) — Sơ đồ mô hình quan niệm EER chuẩn Elmasri & Navathe (**25 thực thể chính** gồm 21 thực thể mạnh + 4 thực thể yếu `user_profiles`, `cv_documents`, `matching_results`, `interview_reports`; **8 lớp con** thuộc **4 nhóm chuyên biệt hóa rời nhau `(d)`** gồm 3 toàn phần `══(d)` và 1 từng phần `──(d)` tại `skill_gap_recommendations`; **32 mối kết hợp** dùng ký hiệu ràng buộc `(min,max)`, gồm 4 kết hợp định danh và 2 quan hệ `M:N` là `follows`, `saves_post`; 1 thuộc tính suy dẫn `job_opportunities.status` và 6 thuộc tính đa trị).
  - `images/architecture/`:
    - [HireUS_System_Decomposition_Tree.png](./images/architecture/HireUS_System_Decomposition_Tree.png) — Cây phân rã hệ thống theo chiều dọc (**5 phân hệ, 22 thành phần chức năng con**).
    - [HireUS_System_Architecture_Layered.png](./images/architecture/HireUS_System_Architecture_Layered.png) — Kiến trúc phân tầng 3 Tier (`Client Tier`, `Server Tier — NestJS Modular Monolith` 3 lớp, `Tầng 3A: Shared Repository` & `Tầng 3B: External AI & Nguồn bên ngoài`).
    - [HireUS_System_Architecture_Deployment.png](./images/architecture/HireUS_System_Architecture_Deployment.png) — Sơ đồ triển khai **5 khối** (`Client`, `Application Tier (Local)`, `Data, Auth & Storage Tier (Supabase Cloud)`, `Kaggle AI & RAG Infrastructure` gồm `Qdrant Vector Database` và `Backend for AI Infrastructure — FastAPI Speech Services (Local / GPU)`, cùng `External Services & APIs` gồm `Job & Portfolio (Social)`, `LLM API` và `Hugging Face Hub`).
  - `images/logical_ERD/`: bộ **5 sơ đồ ERD mức logic (Crow's Foot) chuẩn 3NF** gồm **27 bảng quan hệ, 230 cột, 5 cụm chức năng, 34 mối liên kết**:
    - [HireUS_Logical_ERD_Overview.svg](./images/logical_ERD/HireUS_Logical_ERD_Overview.svg) — Tổng quan toàn hệ thống (27 bảng, 5 cụm, đủ 34 liên kết và hộp chú giải duy nhất).
    - [HireUS_Logical_ERD_Cluster0_1_Core_CV.svg](./images/logical_ERD/HireUS_Logical_ERD_Cluster0_1_Core_CV.svg) — Cụm 0 (`Nền tảng chung`, 2 bảng) & Cụm 1 (`CV Builder & SeekerBot`, 4 bảng): 6 bảng, 47 cột, 5 liên kết.
    - [HireUS_Logical_ERD_Cluster2_JobMatching.svg](./images/logical_ERD/HireUS_Logical_ERD_Cluster2_JobMatching.svg) — Cụm 2 (`Job Matching & Skill Gap`): 11 bảng, 105 cột, 11 liên kết vẽ trực tiếp *(5 liên kết `user_id → users.id` được ghi chú chân khung và thể hiện đầy đủ trên `Overview.svg`, tổng toàn hệ thống là `5 + 11 + 5 + 7 + 6 = 34` liên kết)*.
    - [HireUS_Logical_ERD_Cluster3_JobTracking.svg](./images/logical_ERD/HireUS_Logical_ERD_Cluster3_JobTracking.svg) — Cụm 3 (`Job Tracking`): 5 bảng, 29 cột, 7 liên kết, `UK1(user_id, job_id)` trên `notifications`.
    - [HireUS_Logical_ERD_Cluster4_VoiceMockInterview.svg](./images/logical_ERD/HireUS_Logical_ERD_Cluster4_VoiceMockInterview.svg) — Cụm 4 (`Voice Mock Interview`): 5 bảng, 49 cột, 6 liên kết, `UK1(session_id, turn_order)` trên `interview_turns`.

## Mức độ hoàn thiện hiện tại theo từng mục

| Mục | Nội dung | Hiện trạng tài nguyên & bản `1.0` | Lưu ý đối chiếu triển khai |
| --- | --- | --- | --- |
| **1. Bảng đánh giá thành viên** | Đủ 4 thành viên (`100%` + chữ ký tại `images/chu_ky/`) | Đã đồng bộ đủ 4 ảnh chữ ký `./images/chu_ky/` trong `Design_Report.md` và `Design_Report.html` | Kiểm tra lại nếu nhóm có điều chỉnh `%` đóng góp trước khi nộp LMS. |
| **2. Mô hình quan niệm** | Sơ đồ EER Elmasri & Navathe ([HireUS_Conceptual_EER.png](./images/EER/HireUS_Conceptual_EER.png)) + diễn giải thực thể & quyết định mô hình hóa | Đã đồng bộ đủ **25 thực thể cốt lõi** (`21` mạnh + `4` yếu), `8` lớp con `(d)`, `32` mối kết hợp và bảng tổng hợp theo 5 phân hệ | Khớp 100% với bản thiết kế EER xuất từ Figma ngày `05/12/2026`. |
| **3. Thiết kế kiến trúc** | 3 sơ đồ kiến trúc tại `images/architecture/` (Cây phân rã 5 nhánh/22 mục, Phân tầng 3 Tier/3 Lớp, Triển khai 5 khối kèm Kaggle AI & RAG), hai sơ đồ AI cho [Skill Gap](./images/AI_flow/HireUS_RAG_Workflow.png) và VMI ([HireUS_VMI_Workflow.png](./images/AI_flow/HireUS_VMI_Workflow.png)) + Design Patterns | Đã nhúng đủ 5 ảnh PNG kiến trúc và luồng AI (`Decomposition`, `Layered`, `Deployment` tại Mục 3.1–3.3, RAG tại Mục 3.5.1 và VMI tại Mục 3.5.2), cập nhật cụm Audio AI (`Whisper STT`, `Qwen ASR`, `VieNeu TTS` qua `FastAPI Speech Services (Local / GPU)` trên Kaggle) và `Qdrant Vector Database` | Tách bạch kiến trúc mục tiêu PA03 với phần đã tích hợp trong mã nguồn nhánh code hiện tại. |
| **4. Thiết kế dữ liệu** | Bộ 5 sơ đồ Logical ERD chuẩn 3NF ([Overview](./images/logical_ERD/HireUS_Logical_ERD_Overview.svg) + 4 cụm chi tiết) cho **27 bảng quan hệ** | Đã nhúng đủ 5 SVG và đồng bộ đặc tả chi tiết **27 bảng** (231 dòng thuộc tính gồm `users.created_at`, Mục `4.2`) | Một số bảng thiết kế PA03 (`cv_documents`, cụm `Job Matching`...) chưa triển khai hết trên nhánh `main` của Backend (hiện trên `main` mới có 8 bảng khởi tạo). |

## Tóm tắt cập nhật từ bộ sơ đồ Figma (đồng bộ `05/12/2026`)

Các sơ đồ mới trong `images/` là bản thiết kế cập nhật mới nhất cho PA03 (chưa đồng nghĩa toàn bộ schema/dịch vụ đã triển khai trên nhánh `main` của Backend):

1. **Cụm 0 & Cụm 1 (`Core & CV Builder` — 6 bảng, 47 cột):**
   - Rút gọn `cvs` xuống 3 cột lõi (`id`, `user_id`, `title`; bỏ 6 cột cũ `template_id`, `target_role`, `content`, `is_default`, `created_at`, `updated_at`) và tách nội dung JSON cùng mẫu trình bày sang bảng thực thể yếu mới **`cv_documents`** (`cv_id` PK/FK → `cvs.id`, `template_code` `varchar(64)` FK → `cv_templates.code`, `schema_version` `integer`, `content` `jsonb`, `created_at`, `updated_at`).
   - `cv_templates` gồm 6 cột (`id`, `code` `varchar(64)` UK, `name`, `layout_config`, `is_ats_friendly`, `is_active`; bỏ `description` và `created_at` so với bản thảo cũ), dùng `code` làm đích tham chiếu cho `cv_documents.template_code`.
   - `user_achievements` bổ sung cột `description` (`text`).
   - *Lưu ý đối chiếu:* `users` trên Logical ERD hiển thị 3 cột (`id`, `full_name`, `job_preferences`), còn trên EER và `backend/database/migrations/001_core_job_tracking_vmi_bank.sql` *(trước đây là `SUPABASE_CREATION.sql`)* có thêm `created_at` (`timestamptz`).
2. **Cụm 2 (`Job Matching & Skill Gap` — 11 bảng, 105 cột):**
   - Giữ cấu trúc 11 bảng chuẩn 3NF (`uploaded_cvs`, `cv_snapshots`, `uploaded_jds`, `job_descriptions`, `matching_analyses`, `matching_results`, `matching_requirements`, `requirement_conditions`, `cv_evidences`, `skill_gap_recommendations`, `recommended_links`) cùng dịch vụ RAG ngoài trên **Qdrant Vector Database**; 5 liên kết xuyên cụm `user_id → users.id` được vẽ trên `Overview.svg` và ghi chú tại chân khung `Cluster2_JobMatching.svg`.
   - Trên EER, `uploaded_cvs`, `uploaded_jds`, `cv_evidences` và `requirement_conditions` được thể hiện là **thực thể mạnh** (có khóa chính `id` riêng); 2 lớp con chuyên biệt hóa đặt tên nhất quán là `uploaded_cv_snapshots` (nối `snapshot_from_file` tới `uploaded_cvs`) và `file_job_descriptions` (nối `extracts_jd_from` tới `uploaded_jds`); chuyên biệt hóa trên `skill_gap_recommendations` vẽ dạng từng phần rời nhau `──(d)`.
3. **Cụm 3 (`Job Tracking` — 5 bảng, 29 cột):**
   - `job_opportunities` bổ sung 3 cột trích xuất mới khớp commit `ceec692` trên nhánh `origin/cao/job-tracking`: `required_skills` (`text[]`), `min_experience_months` (`integer`), `education_requirement` (`text`); thuộc tính suy dẫn `status` thể hiện bằng bầu dục nét đứt trên EER (tính qua hàm PostgREST `public.status(job_opportunities)`, không lưu thành cột vật lý trên Logical ERD).
   - `job_sources` gồm 5 cột (`id`, `name`, `source`, `url`, `access_status`, bỏ `created_at` thừa so với bản thảo cũ) khớp `001_core_job_tracking_vmi_bank.sql` *(trước đây là `SUPABASE_CREATION.sql`)*.
   - `notifications` thể hiện rõ khóa duy nhất ghép `UK1(user_id, job_id)`.
4. **Cụm 4 (`Voice Mock Interview` — 5 bảng, 49 cột):**
   - `interview_sessions` bổ sung `interview_plan` (`jsonb`), `pending_next_question` (`boolean`) và `started_at` (`timestamptz`), đồng thời **bỏ cột `updated_at`**.
   - `interview_turns` thể hiện là thực thể mạnh trên EER và phản ánh luồng 2 tầng bản chép giọng nói trên ERD: thay `answer_text` bằng `draft_answer_text` (`text` — bản nháp theo lượt qua `Whisper STT`) và `final_answer_text` (`text` — bản chép cuối sau phiên qua `Qwen ASR`), bổ sung `audio_storage_path` (`text`), `cv_based` (`boolean`) và khóa duy nhất ghép `UK1(session_id, turn_order)`.
   - `interview_reports` gồm 12 cột (`session_id`, điểm 3 tiêu chí, `overall_score`, `band`, `strengths`, `knowledge_gaps`, `suggested_answers`, `review_topics`, `recommendation`, `created_at` — **bỏ cột `disclaimer`** so với bản thảo cũ).
5. **Kiến trúc hệ thống, triển khai & luồng RAG (`images/architecture/` & `images/AI_flow/HireUS_RAG_Workflow.png`):**
   - Chốt tổ hợp **Audio AI Workers** chạy qua **`FastAPI Speech Services (Local / GPU)`** trong hạ tầng AI & RAG trên **Kaggle** (tải trọng số từ **Hugging Face Hub**): **`Whisper STT`** (bản nháp theo lượt), **`Qwen ASR`** (nhãn `Qwen STT` trên sơ đồ phân tầng — bản chép cuối sau phiên) và **`VieNeu TTS`** (Việt/Anh), thay thế phương án `Zonos TTS` trong bản nháp cũ.
   - Hạ tầng **Kaggle AI & RAG Infrastructure** kết hợp `Qdrant Vector Database` (Filterable HNSW, Cosine Similarity Top-K, lọc `canonical_code`) và `FastAPI Speech Services (Local / GPU)`; tầng ứng dụng chạy cục bộ (`Next.js` + `NestJS` + `PostgreSQL Local` dev/test) kết nối `Supabase Cloud` (`PostgreSQL`, `Auth`, `Storage`), `Google Gemini / DeepSeek API` và các nguồn ngoài (`GitHub`, `Facebook / LinkedIn / TopCV`).
   - Bổ sung sơ đồ [HireUS_RAG_Workflow.png](./images/AI_flow/HireUS_RAG_Workflow.png) (`Retrieval-Augmented Generation (RAG) Workflow`) minh họa luồng truy xuất học liệu `Skill Gap`: `Knowledge Base` (`Official Docs`, `Skill Metadata`, `Learning Guides`) → `Embedding Model` (`Skill Context + Text Vector`) → `Vector Database` (`Stored Vectors` / `Query Vector` / `Similar Vector` trong vùng `Context`) → `LLM` (`Prompt: Context + Query`) → `Response` về `Application`.

## Trạng thái đồng bộ `Design_Report.md` & `Design_Report.html` (`05/12/2026`)

Cả [Design_Report.md](./Design_Report.md) và [Design_Report.html](./Design_Report.html) đã được nâng cấp lên phiên bản `1.0` và đồng bộ đầy đủ với toàn bộ 15 ảnh/SVG trong `images/` (gồm 5 thư mục con `AI_flow/`, `chu_ky/`, `EER/`, `architecture/`, `logical_ERD/`):

1. **Liên kết ảnh & tài liệu:** Sử dụng 100% đường dẫn tương đối `./images/...` (không còn đường dẫn `../` ra ngoài thư mục nộp), gỡ bỏ Mục 5 nội bộ và các nhãn `0.1-draft`.
2. **Mục 2 (EER):** Cập nhật đủ 25 thực thể cốt lõi (`21` mạnh + `4` yếu gồm `user_profiles`, `cv_documents`, `matching_results`, `interview_reports`), bổ sung đầy đủ bảng tổng hợp theo 5 phân hệ và chuẩn hóa tên lớp con (`uploaded_cv_snapshots`, `file_job_descriptions`).
3. **Mục 3 (Kiến trúc):** Thay toàn bộ Mermaid bằng 5 ảnh PNG (3 sơ đồ kiến trúc `Decomposition`, `Layered`, `Deployment` tại `images/architecture/` và hai sơ đồ RAG, VMI tại Mục 3.5.1 và 3.5.2), cập nhật cụm Audio AI (`Whisper STT`, `Qwen ASR`, `VieNeu TTS` qua `FastAPI Speech Services (Local / GPU)` trên Kaggle + `Hugging Face Hub`) và `Qdrant` RAG.
4. **Mục 4 (Dữ liệu):** Nhúng bộ 5 SVG tại `images/logical_ERD/`, nâng từ `26` lên **`27` bảng** chuẩn 3NF, chuẩn hóa ký hiệu khóa (`PK`, `PK (...)`, `FK`, `UK`, `UK1`, `NOT NULL`) và đồng bộ `interview_sessions.status` theo `vmi.openapi.yaml`.
5. **Lưu ý đối chiếu giữa tài liệu thiết kế PA03 và mã nguồn hiện có:**
   - `users.created_at` có trên `HireUS_Conceptual_EER.png` và `backend/database/migrations/001_core_job_tracking_vmi_bank.sql` *(trước đây là `SUPABASE_CREATION.sql`)*, được giữ trong bảng đặc tả Mục `4.2` kèm ghi chú lược gọn trên sơ đồ ERD logic 3 cột lõi.
   - `skill_gap_recommendations` cho phép trạng thái `'undetermined'` trong bảng đặc tả (chưa xác định ngoài CV) bên cạnh 2 phân loại `(d)` trên EER.
   - `interview_turns.audio_storage_path` dùng quy ước lưu tệp ghi âm tạm phục vụ hậu xử lý `Qwen ASR` sau phiên.
   - Các bảng thiết kế PA03 chưa triển khai hết trên nhánh `main` Backend (hiện `main` mới có 8 bảng khởi tạo, 3 cột bổ sung của `job_opportunities` nằm trên `origin/cao/job-tracking`).

## Nguồn đối chiếu chính

- Đặc tả yêu cầu hiện hành: [Requirements_Analysis.md](../../PA02/Submission/Requirements_Analysis.md) (`v1.1`).
- Hồ sơ quyết định nhóm: [Meetings/README.md](../../Meetings/README.md) (bao gồm các xác nhận dùng Supabase + PostgreSQL Local, Qdrant RAG và cập nhật sơ đồ thiết kế PA03).
- Schema Supabase và script đồng bộ local gốc trên nhánh `main` Backend (PR #7, commit `f2615c2`, 8 bảng khởi tạo: tên cũ `SUPABASE_DB_EXPLAINED.md`, `SUPABASE_CREATION.sql`, `SUPABASE_PULL_LOCAL.ps1`), nay được tổ chức lại thành `backend/database/docs/core_and_job_tracking.md`, `backend/database/migrations/001_core_job_tracking_vmi_bank.sql` và `backend/database/scripts/pull_local.{sh,ps1}` (3 cột bổ sung của `job_opportunities` nằm trên nhánh `origin/cao/job-tracking`, commit `ceec692`).
- Hợp đồng & taxonomy `VMI`: `contracts/vmi.openapi.yaml` và `src/vmi/data/question-taxonomy.json` trên nhánh `origin/hoang/voice-mock-interview`.
- Bảng thiết kế tổng hợp trên FigJam: [HireUS Tools — System Flow](https://www.figma.com/board/5cjp7B1PKDux0HeXxEEoPI/System-Flow?node-id=0-1&t=4aRf5NCTwGvMw6wl-1).

## Kiểm tra khi sửa

Chạy từ gốc repo `documents`:

```bash
python3 .agents/scripts/check_docs.py
```

Quy trình đóng gói nộp LMS:
1. Mở [Design_Report.html](./Design_Report.html) trên trình duyệt để rà soát hiển thị Desktop/Mobile/Dark Mode và kiểm tra bản in PDF (A4).
2. Chạy lại `python3 .agents/scripts/check_docs.py` từ gốc repo `documents` để bảo đảm `0 errors, 0 warnings`.
3. Nén/nộp đồng bộ `Design_Report.md`, `Design_Report.html` cùng thư mục `images/` theo quy định môn học.
