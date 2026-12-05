---
title: "Tài liệu thiết kế: Nền tảng HireUS Tools"
group: "Nhóm 02"
course: "Nhập môn Công nghệ Phần mềm (Introduction to Software Engineering)"
institution: "Khoa Công nghệ Thông tin - Trường ĐH Khoa học Tự nhiên, ĐHQG-HCM"
date: "05/12/2026"
version: "1.0"
---

# NHẬP MÔN CÔNG NGHỆ PHẦN MỀM

# TÀI LIỆU THIẾT KẾ — NỀN TẢNG HIREUS TOOLS

> **Môn:** Nhập môn Công nghệ Phần mềm (Introduction to Software Engineering)\
> **Trường:** Đại học Khoa học Tự nhiên, ĐHQG-HCM\
> **Giảng viên thực hành (GVTH):** Thầy Ngô Ngọc Đăng Khoa\
> **Giảng viên lý thuyết (GVLT):** Thầy Phạm Minh Tuấn\
> **Nhóm thực hiện:** Nhóm 02\
> **Đợt báo cáo:** PA03 — Tài liệu thiết kế (Design Report)\
> **Phiên bản:** 1.0 — Cập nhật 05/12/2026\
---

## MỤC LỤC

1. [Bảng đánh giá thành viên](#bang-danh-gia-thanh-vien)
2. [Mô hình quan niệm](#mo-hinh-quan-niem)
3. [Thiết kế kiến trúc](#thiet-ke-kien-truc)
   - [3.1. Cây phân rã hệ thống](#cay-phan-ra-he-thong)
   - [3.2. Kiến trúc triển khai](#kien-truc-trien-khai)
   - [3.3. Kiến trúc phân tầng](#kien-truc-phan-tang)
   - [3.4. Mẫu thiết kế (Design Patterns) và cơ chế đặc biệt](#mau-thiet-ke-dac-biet)
   - [3.5. Workflow kiến trúc AI](#workflow-kien-truc-ai)
     - [3.5.1. Gợi ý học liệu cho kỹ năng còn thiếu (RAG)](#workflow-rag)
     - [3.5.2. Phỏng vấn thử bằng giọng nói (VMI)](#workflow-vmi)
4. [Thiết kế dữ liệu](#thiet-ke-du-lieu)
   - [4.1. Sơ đồ dữ liệu](#so-do-du-lieu)
   - [4.2. Đặc tả dữ liệu](#dac-ta-du-lieu)

---

<a id="bang-danh-gia-thanh-vien"></a>

## 1. BẢNG ĐÁNH GIÁ THÀNH VIÊN

| STT | MSSV | Họ và Tên | % Đóng góp (Tối đa 100%) | Chữ ký |
| :---: | :---: | :--- | :---: | :---: |
| 1 | 24120194 | **Võ Minh Khoa** | 100% | <img src="./images/chu_ky/Khoa.jpg" height="40" alt="Chữ ký Võ Minh Khoa" /> |
| 2 | 24120249 | **Võ Nguyễn Việt Hoàng** | 100% | <img src="./images/chu_ky/Hoang.png" height="40" alt="Chữ ký Võ Nguyễn Việt Hoàng" /> |
| 3 | 24120270 | **Đỗ Chí Cao** | 100% | <img src="./images/chu_ky/Cao.png" height="40" alt="Chữ ký Đỗ Chí Cao" /> |
| 4 | 24120290 | **Lê Tấn Dũng** | 100% | <img src="./images/chu_ky/Dung.jpg" height="40" alt="Chữ ký Lê Tấn Dũng" /> |

---

<a id="mo-hinh-quan-niem"></a>

## 2. MÔ HÌNH QUAN NIỆM

Để dễ triển khai nhóm sử dụng sơ đồ thực thể – kết hợp mở rộng (Enhanced Entity–Relationship) dưới đây thể hiện các thực thể chính của HireUS Tools và mối liên hệ giữa chúng trong các phân hệ. Sơ đồ sử dụng ký hiệu của Elmasri và Navathe.

![Sơ đồ mô hình quan niệm EER theo ký hiệu Elmasri & Navathe — HireUS Tools](./images/EER/HireUS_Conceptual_EER.png)

> *Sơ đồ gốc trên FigJam:* [HireUS Tools — Sơ đồ EER](https://www.figma.com/board/5cjp7B1PKDux0HeXxEEoPI/System-Flow?node-id=44-1032&t=4aRf5NCTwGvMw6wl-1)

| Phân hệ | Thực thể trên sơ đồ | Lý do thiết kế |
| --- | --- | --- |
| **Nền tảng chung** | `users`, `user_profiles` *(thực thể yếu)* | Bốn phân hệ dùng chung tài khoản. Người dùng có thể bổ sung hồ sơ năng lực khi cần. |
| **CV Builder & SeekerBot** | `cv_templates`, `cvs`, `cv_documents` *(thực thể yếu)*, `user_achievements` | Tách danh sách CV khỏi nội dung chi tiết để dễ quản lý. Mẫu và thành tựu có thể dùng lại cho nhiều CV. |
| **Job Matching & Skill Gap** | `uploaded_cvs`, `cv_snapshots`, `uploaded_jds`, `job_descriptions`, `matching_analyses`, `matching_results` *(thực thể yếu)*, `matching_requirements`, `requirement_conditions`, `cv_evidences`, `skill_gap_recommendations`, `recommended_links` | Lưu bản sao CV và JD để xem lại dữ liệu đã đối chiếu. Chỉ lưu kết quả sau khi xác nhận và ghi rõ bằng chứng cho từng điều kiện khi có. |
| **Job Tracking** | `job_sources`, `job_opportunities`, `notifications` | Dùng chung nguồn và tin tuyển dụng để tránh trùng lặp. Mỗi người có danh sách theo dõi, tin đã lưu và thông báo riêng. Hạn nộp được kiểm tra khi xem tin. |
| **Voice Mock Interview** | `interview_question_providers`, `interview_questions`, `interview_sessions`, `interview_turns`, `interview_reports` *(thực thể yếu)* | Dùng lại ngân hàng câu hỏi cho nhiều phiên. Lưu các lượt hỏi đáp riêng để có thể tạo lại báo cáo khi gặp lỗi. |

---

<a id="thiet-ke-kien-truc"></a>

## 3. THIẾT KẾ KIẾN TRÚC

<a id="cay-phan-ra-he-thong"></a>

### 3.1. Cây phân rã hệ thống

Sơ đồ dưới đây phân rã nền tảng HireUS Tools theo chiều dọc thành khối tài khoản, hồ sơ dùng chung và bốn phân hệ chính. Thể hiện rõ các nhóm chức năng con trong từng phân hệ.

![Cây phân rã chức năng hệ thống HireUS Tools theo chiều dọc](./images/architecture/HireUS_System_Decomposition_Tree.png)

> *Sơ đồ gốc trên FigJam:* [HireUS Tools — Cây phân rã hệ thống](https://www.figma.com/board/5cjp7B1PKDux0HeXxEEoPI/System-Flow?node-id=262-8595)

---

<a id="kien-truc-trien-khai"></a>

### 3.2. Kiến trúc triển khai

Sơ đồ tổng quan dưới đây thể hiện cách các thành phần của HireUS Tools kết nối và triển khai thực tế, từ trình duyệt người dùng qua cụm ứng dụng (`Next.js`, `NestJS`) đến nền tảng dữ liệu `Supabase`, hạ tầng AI & RAG trên `Kaggle` và các dịch vụ bên ngoài.

![Kiến trúc triển khai vật lý kèm hạ tầng Kaggle AI và RAG của HireUS Tools](./images/architecture/HireUS_System_Architecture_Deployment.png)

> *Sơ đồ gốc trên FigJam:* [HireUS Tools — Kiến trúc triển khai](https://www.figma.com/board/5cjp7B1PKDux0HeXxEEoPI/System-Flow?node-id=233-5551)

---

<a id="kien-truc-phan-tang"></a>

### 3.3. Kiến trúc phân tầng

Đi sâu vào cấu trúc phần mềm bên trong, sơ đồ kiến trúc phân tầng dưới đây làm rõ vai trò của từng tầng và ba lớp xử lý trong máy chủ `NestJS`.

![Kiến trúc phân tầng logic 3-Tier / 3-Layer NestJS của HireUS Tools](./images/architecture/HireUS_System_Architecture_Layered.png)

> *Sơ đồ gốc trên FigJam:* [HireUS Tools — Kiến trúc phân tầng](https://www.figma.com/board/5cjp7B1PKDux0HeXxEEoPI/System-Flow?node-id=262-6807)

| Mô hình kiến trúc | Áp dụng trong HireUS Tools | Mục tiêu chính |
| --- | --- | --- |
| **Multi-tier Client–Server** | Next.js phụ trách giao diện trên trình duyệt, NestJS xử lý yêu cầu, còn Supabase hoặc PostgreSQL cục bộ lưu dữ liệu. Các dịch vụ AI và RAG dùng FastAPI và Qdrant chạy trên Kaggle. | Giữ khóa bí mật ở phía máy chủ, kiểm soát xác thực và giảm tải cho trình duyệt khi xử lý AI hoặc âm thanh. |
| **3-Layer Modular Monolith** | Mỗi phân hệ trong NestJS có ba lớp. Lớp Presentation tiếp nhận và kiểm tra yêu cầu. Lớp Business Logic xử lý nghiệp vụ và tính điểm. Lớp Data Access & Ports phụ trách truy xuất dữ liệu và kết nối với dịch vụ bên ngoài. | Dễ phân công theo từng phân hệ và có thể thay mô hình AI hoặc nguồn dữ liệu mà không cần sửa giao diện. |
| **Shared Repository + RLS** | Bốn phân hệ dùng chung cơ sở dữ liệu PostgreSQL, trong đó có các bảng `users` và `cvs`, cùng hai kho tệp riêng tư `cv-uploads` và `jd-uploads`. Quyền truy cập dữ liệu được kiểm soát theo từng dòng bằng RLS. | Các phân hệ có thể dùng lại hồ sơ và CV. Mỗi phiên vẫn giữ bản chụp dữ liệu đã dùng tại thời điểm thực hiện. |
| **Pipe and Filter** | Khi đối chiếu CV với mô tả công việc (JD) hoặc phỏng vấn bằng giọng nói, hệ thống tiếp nhận đầu vào rồi trích xuất thông tin hoặc nhận dạng giọng nói. Sau khi người dùng xác nhận dữ liệu, hệ thống mới chấm điểm và tổng hợp kết quả. | Có thể kiểm tra dữ liệu sau từng bước và giữ lại phần đã xử lý nếu bước tiếp theo gặp lỗi. |

---

<a id="mau-thiet-ke-dac-biet"></a>

### 3.4. Mẫu thiết kế (Design Patterns) và cơ chế đặc biệt

Theo các luồng xử lý (workflow) và sơ đồ kiến trúc của hệ thống, HireUS Tools áp dụng các mẫu thiết kế và cơ chế đặc biệt sau:

| Mẫu thiết kế / Cơ chế | Cách áp dụng | Lợi ích |
| --- | --- | --- |
| **Adapter & Strategy (Plug-in)** | Tách phần kết nối dịch vụ AI, công cụ giọng nói và nguồn tuyển dụng khỏi mã nghiệp vụ. | Dễ thay dịch vụ và dùng bộ giả lập khi kiểm thử. |
| **Chấm điểm theo công thức cố định và RAG với Qdrant** | AI trích xuất thông tin, máy chủ tính điểm theo công thức cố định, còn Qdrant cung cấp tài liệu học tập. | Cùng dữ liệu chấm cho cùng điểm. Tài liệu đề xuất có nguồn để tra cứu. |
| **Xác nhận của người dùng (Human-in-the-Loop)** | Người dùng kiểm tra và xác nhận thông tin đã trích xuất trước khi hệ thống chấm điểm CV so với mô tả công việc. | Hạn chế lỗi trích xuất ảnh hưởng đến điểm chính thức. |
| **Triển khai mô hình AI trên Kaggle** | Mô hình chạy trên Kaggle và được cung cấp dưới dạng API bằng FastAPI. Backend NestJS gọi API để gửi dữ liệu và nhận kết quả. | Tách phần chạy mô hình khỏi backend NestJS và tận dụng tài nguyên tính toán của Kaggle. |

---

<a id="workflow-kien-truc-ai"></a>

### 3.5. Workflow kiến trúc AI

<a id="workflow-rag"></a>

#### 3.5.1. Gợi ý học liệu cho kỹ năng còn thiếu (RAG)

Sơ đồ dưới đây minh họa cụ thể luồng truy xuất học liệu kết hợp kho vector Qdrant (RAG) cho tính năng gợi ý bù đắp kỹ năng còn thiếu.

![Luồng Retrieval-Augmented Generation (RAG) kết hợp Qdrant Vector Database cho phân hệ Skill Gap](./images/AI_flow/HireUS_RAG_Workflow.png)

> *Sơ đồ gốc trên FigJam:* [HireUS Tools — Workflow kiến trúc AI (RAG)](https://www.figma.com/board/5cjp7B1PKDux0HeXxEEoPI/System-Flow?node-id=44-1035)

| Bước xử lý | Thành phần trên sơ đồ | Diễn giải |
| --- | --- | --- |
| **1. Chuẩn bị kho vector học liệu** | Knowledge Base, Embedding Model, Vector Database | Hệ thống dùng mô hình embedding để mã hóa tài liệu chính thức, thông tin kỹ năng và hướng dẫn học tập thành vector, rồi lưu các vector vào Qdrant trước khi xử lý truy vấn. |
| **2. Mã hóa truy vấn kỹ năng thiếu** | User, Application, Embedding Model | Ứng dụng tạo truy vấn từ kỹ năng còn thiếu sau khi đối chiếu CV với JD. Mô hình embedding mã hóa truy vấn thành vector tìm kiếm (Query Vector). |
| **3. Truy xuất tài liệu phù hợp** | Vector Database (Context) | Qdrant so sánh Query Vector với các vector đã lưu để tìm các vector tương đồng (Similar Vector). Nội dung học liệu tương ứng được truy xuất kèm liên kết nguồn và dùng làm ngữ cảnh (Context). |
| **4. Tổng hợp gợi ý cho người dùng** | Application, LLM | Ứng dụng kết hợp truy vấn ban đầu với ngữ cảnh học liệu để tạo prompt cho LLM. LLM đề xuất lộ trình học tập và ứng dụng hiển thị kết quả cho người dùng. |

<a id="workflow-vmi"></a>

#### 3.5.2. Phỏng vấn thử bằng giọng nói (VMI)

Sơ đồ dưới đây minh họa luồng dữ liệu đầu vào – mô hình AI – đầu ra cho phân hệ Phỏng vấn thử bằng giọng nói (Voice Mock Interview), tách rõ vòng lặp thời gian thực trong phiên (Real-time) và luồng hậu xử lý chấm điểm sau phiên.

![Luồng xử lý mô hình AI cho phân hệ Voice Mock Interview (Real-time & Hậu xử lý)](./images/AI_flow/HireUS_VMI_Workflow.png)

> *Bảng thiết kế chung trên FigJam:* [HireUS Tools — System Flow](https://www.figma.com/board/5cjp7B1PKDux0HeXxEEoPI/System-Flow)

| Bước xử lý | Thành phần trên sơ đồ | Diễn giải |
| --- | --- | --- |
| **1. Lập kế hoạch & phát câu hỏi (Real-time)** | Config + CV, Gemini (Plan), VieNeu TTS (FastAPI) | Từ cấu hình vị trí, cấp độ, ngôn ngữ và CV (`JSON`), Gemini tạo kế hoạch phiên và câu hỏi (`Question`). Dịch vụ `VieNeu TTS` tổng hợp âm thanh `WAV 44kHz` (hỗ trợ tiếng Việt và tiếng Anh) để phát cho ứng viên. |
| **2. Thu âm & chép lời nháp (Real-time)** | User Mic, Whisper small (FastAPI), Draft + Audio | Ứng viên có tối đa 180 giây để trả lời mỗi câu qua micro (`Audio`). Dịch vụ chép lời mặc định nhận tệp dài tối đa 195 giây, gồm 15 giây dự phòng. `Whisper small` nhận dạng nhanh bản chép nháp (`Draft`) để ứng viên xem hoặc chỉnh sửa trước khi nộp, đồng thời lưu đường dẫn tệp ghi âm (`audio_path`) phục vụ hậu xử lý. |
| **3. Điều phối câu hỏi kế tiếp (Real-time)** | Gemini (CV Follow-up ≥40%), Tag Classifier, Question Bank (Supabase) | Khi ứng viên cung cấp CV, ít nhất 40% câu hỏi chuyên môn phải bám vào CV. Dựa trên bản nháp đã xác nhận, hệ thống chọn nhánh bám CV (`≥40%`) để Gemini sinh câu đào sâu (`CV Q`), hoặc phân loại `3 Tags` (Gemini / Local) để rút câu hỏi từ `Question Bank` (`2.417` câu VI/EN, `Bank Q`) rồi quay lại `VieNeu TTS`. |
| **4. Hậu xử lý & chấm điểm sau phiên (Async)** | Qwen3-ASR 1.7B, Gemini (3-Criteria Eval), Scorer (50/30/20 · Band), Supabase | Sau khi phiên kết thúc, `Qwen3-ASR 1.7B` chép lại toàn bộ tệp âm thanh gốc thành `Transcript` chính xác cao. Gemini đánh giá 3 tiêu chí (`3 Scores`), máy chủ tính điểm tổng và xếp `Band` theo công thức cố định `50/30/20`, sau đó lưu báo cáo (`Report`) vào `Supabase` (`reports & turns`). |

---

<a id="thiet-ke-du-lieu"></a>

## 4. THIẾT KẾ DỮ LIỆU

<a id="so-do-du-lieu"></a>

### 4.1. Sơ đồ dữ liệu

Từ mô hình quan niệm EER ở Mục 2, hệ thống chuyển đổi 25 thực thể và 2 mối kết hợp nhiều nhiều thành 27 bảng đạt chuẩn 3NF trên PostgreSQL / Supabase, trong đó các nhánh chuyên biệt hóa được gộp vào bảng cha kèm cột phân loại. Bộ sơ đồ dưới đây gồm sơ đồ tổng quan toàn hệ thống và 4 sơ đồ tách riêng theo từng cụm phân hệ.

![Sơ đồ dữ liệu mức logic tổng quan — 27 bảng và 34 liên kết](./images/logical_ERD/HireUS_Logical_ERD_Overview.svg)

![Sơ đồ dữ liệu Cụm 0 Nền tảng chung và Cụm 1 CV Builder SeekerBot](./images/logical_ERD/HireUS_Logical_ERD_Cluster0_1_Core_CV.svg)

![Sơ đồ dữ liệu Cụm 2 Job Matching và Skill Gap](./images/logical_ERD/HireUS_Logical_ERD_Cluster2_JobMatching.svg)

![Sơ đồ dữ liệu Cụm 3 Job Tracking](./images/logical_ERD/HireUS_Logical_ERD_Cluster3_JobTracking.svg)

![Sơ đồ dữ liệu Cụm 4 Voice Mock Interview](./images/logical_ERD/HireUS_Logical_ERD_Cluster4_VoiceMockInterview.svg)

> *Sơ đồ gốc trên FigJam:* [HireUS Tools — Sơ đồ dữ liệu](https://www.figma.com/board/5cjp7B1PKDux0HeXxEEoPI/System-Flow?node-id=0-1&t=4aRf5NCTwGvMw6wl-1)

---

<a id="dac-ta-du-lieu"></a>

### 4.2. Đặc tả dữ liệu

Dưới đây là mô tả chi tiết các bảng và cột dữ liệu trong cơ sở dữ liệu PostgreSQL / Supabase của hệ thống, chia theo 5 cụm phân hệ tương ứng với sơ đồ ở Mục 4.1.

**Quy ước ký hiệu:** `PK` là khóa chính, `PK (...)` liệt kê các cột của khóa chính ghép, `FK` là khóa ngoại tham chiếu sang bảng khác, `UK` là giá trị duy nhất trên một cột, `UK1` là cặp cột có tổ hợp giá trị duy nhất, `NOT NULL` là bắt buộc có giá trị, `CHECK (...)` là điều kiện kiểm tra giá trị. Các cột thời gian dùng kiểu `TIMESTAMPTZ` (múi giờ Việt Nam `UTC+7`).

#### Cụm 0: Nền tảng chung (2 bảng)

**Bảng 1: `users`** — Lưu thông tin tài khoản cơ bản dùng chung cho tất cả phân hệ.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `FK → auth.users.id (CASCADE)` | Mã tài khoản đồng bộ từ hệ thống xác thực Supabase Auth. |
| `full_name` | `VARCHAR(150)` | — | Họ và tên người dùng dùng để hiển thị và điền sẵn khi tạo CV. |
| `job_preferences` | `JSONB` | `CHECK (jsonb_typeof(job_preferences) = 'object')` | Tiêu chí công việc quan tâm như vị trí, chuyên môn và địa điểm làm việc. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm tạo tài khoản trên hệ thống. |

**Bảng 2: `user_profiles`** — Lưu hồ sơ năng lực mở rộng mà người dùng bổ sung ngoài thông tin đăng nhập.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `user_id` | `UUID` | `PK`, `FK → users.id (CASCADE)` | Mã tài khoản sở hữu hồ sơ (mỗi tài khoản có tối đa một hồ sơ). |
| `contact_email` | `VARCHAR(255)` | — | Địa chỉ email liên hệ dùng để hiển thị trên CV. |
| `phone` | `VARCHAR(30)` | — | Số điện thoại liên hệ của người dùng. |
| `location` | `VARCHAR(150)` | — | Tỉnh hoặc thành phố nơi người dùng đang sinh sống. |
| `headline` | `VARCHAR(255)` | — | Tiêu đề nghề nghiệp ngắn gọn giới thiệu bản thân. |
| `bio` | `TEXT` | — | Đoạn giới thiệu bản thân hoặc mục tiêu nghề nghiệp. |
| `github_url` | `TEXT` | `CHECK (github_url ~* '^https?://[^[:space:]/?#]+([/?#][^[:space:]]*)?$')` | Đường dẫn trang GitHub cá nhân. |
| `linkedin_url` | `TEXT` | `CHECK (linkedin_url ~* '^https?://[^[:space:]/?#]+([/?#][^[:space:]]*)?$')` | Đường dẫn trang LinkedIn cá nhân. |
| `portfolio_url` | `TEXT` | `CHECK (portfolio_url ~* '^https?://[^[:space:]/?#]+([/?#][^[:space:]]*)?$')` | Đường dẫn trang portfolio hoặc website cá nhân. |
| `skills` | `JSONB` | `NOT NULL`, `DEFAULT '[]'`, `CHECK (jsonb_typeof(skills) = 'array')` | Danh sách kỹ năng chuyên môn và kỹ năng mềm do người dùng khai báo. |
| `education` | `JSONB` | `NOT NULL`, `DEFAULT '[]'`, `CHECK (jsonb_typeof(education) = 'array')` | Danh sách quá trình học tập gồm trường, ngành học và điểm trung bình (GPA). |
| `languages` | `JSONB` | `NOT NULL`, `DEFAULT '[]'`, `CHECK (jsonb_typeof(languages) = 'array')` | Danh sách ngoại ngữ và chứng chỉ tương ứng. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm tạo hồ sơ năng lực. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm cập nhật hồ sơ gần nhất. |

#### Cụm 1: CV Builder & SeekerBot (4 bảng)

**Bảng 3: `cv_templates`** — Lưu danh mục các mẫu trình bày CV có sẵn trên hệ thống.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của mẫu CV. |
| `code` | `VARCHAR(64)` | `NOT NULL`, `UK` | Mã định danh dạng chữ cố định của mẫu CV để các tài liệu CV tham chiếu tới. |
| `name` | `VARCHAR(150)` | `NOT NULL` | Tên mẫu CV hiển thị cho người dùng lựa chọn. |
| `layout_config` | `JSONB` | `NOT NULL`, `DEFAULT '{}'`, `CHECK (jsonb_typeof(layout_config) = 'object')` | Cấu hình phông chữ, căn lề khổ giấy A4 và bố cục hiển thị các mục trong CV. |
| `is_ats_friendly` | `BOOLEAN` | `NOT NULL`, `DEFAULT TRUE` | Cho biết mẫu CV có thân thiện với hệ thống lọc hồ sơ tự động (ATS) hay không. |
| `is_active` | `BOOLEAN` | `NOT NULL`, `DEFAULT TRUE` | Trạng thái cho phép người dùng chọn mẫu này khi tạo hoặc đổi mẫu CV. |

**Bảng 4: `cvs`** — Lưu danh sách các bản CV do người dùng tạo và quản lý.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của bản CV. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)` | Mã tài khoản sở hữu bản CV. |
| `title` | `VARCHAR(255)` | `NOT NULL`, `CHECK (title ~ '[^[:space:]]')` | Tên bản CV hiển thị trong danh sách quản lý của người dùng. |

**Bảng 5: `cv_documents`** — Lưu nội dung chi tiết và mẫu trình bày đang áp dụng cho từng bản CV.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `cv_id` | `UUID` | `PK`, `FK → cvs.id (CASCADE)` | Mã bản CV tương ứng (quan hệ một – một với bảng `cvs`). |
| `template_code` | `VARCHAR(64)` | `NOT NULL`, `FK → cv_templates.code (RESTRICT)` | Mã mẫu trình bày đang áp dụng cho bản CV này. |
| `schema_version` | `INTEGER` | `NOT NULL`, `DEFAULT 1`, `>= 1` | Phiên bản cấu trúc dữ liệu JSON của nội dung CV. |
| `content` | `JSONB` | `NOT NULL`, `CHECK (jsonb_typeof(content) = 'object')` | Toàn bộ nội dung các mục trong CV (thông tin liên hệ, học vấn, dự án, kỹ năng...). |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm khởi tạo nội dung CV. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm chỉnh sửa nội dung CV gần nhất. |

**Bảng 6: `user_achievements`** — Lưu ngân hàng dự án, kinh nghiệm và thành tựu cá nhân để tái sử dụng cho nhiều CV.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của mục thành tựu hoặc dự án. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)` | Mã tài khoản sở hữu mục thành tựu. |
| `item_type` | `VARCHAR(20)` | `NOT NULL`, `IN ('project','experience','award','certification','activity')` | Loại thành tựu: dự án, kinh nghiệm, giải thưởng, chứng chỉ hoặc hoạt động. |
| `source_type` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'manual'`, `IN ('manual','github')` | Cách tạo mục thành tựu: người dùng tự nhập tay hoặc lấy từ kho mã nguồn GitHub. |
| `github_repo_url` | `TEXT` | `CHECK (github_repo_url ~* '^https?://[^[:space:]/?#]+([/?#][^[:space:]]*)?$')` | Đường dẫn kho mã nguồn GitHub công khai (nếu lấy từ GitHub). |
| `repo_description_raw` | `TEXT` | — | Nội dung gốc trích từ tệp README trên GitHub để đối chiếu lại khi cần. |
| `title` | `VARCHAR(255)` | `NOT NULL`, `CHECK (title ~ '[^[:space:]]')` | Tên dự án, vị trí công việc hoặc thành tựu. |
| `description` | `TEXT` | — | Mô tả khái quát bối cảnh và kết quả đạt được. |
| `role` | `VARCHAR(150)` | — | Vai trò của người dùng trong dự án hoặc hoạt động. |
| `tech_stack` | `JSONB` | `NOT NULL`, `DEFAULT '[]'`, `CHECK (jsonb_typeof(tech_stack) = 'array')` | Danh sách ngôn ngữ lập trình và công nghệ đã sử dụng. |
| `personal_contribution` | `TEXT` | `NOT NULL`, `CHECK (personal_contribution ~ '[^[:space:]]')` | Phần đóng góp thực tế của cá nhân đã được người dùng xác nhận. |
| `start_date` | `DATE` | — | Ngày bắt đầu thực hiện. |
| `end_date` | `DATE` | `>= start_date` | Ngày kết thúc (để trống nếu vẫn đang thực hiện). |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm lưu mục thành tựu vào hệ thống. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm cập nhật thông tin gần nhất. |

#### Cụm 2: Job Matching & Skill Gap (11 bảng)

**Bảng 7: `uploaded_cvs`** — Lưu thông tin tệp CV định dạng PDF do người dùng tải lên để đối chiếu công việc.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của tệp CV tải lên. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)` | Mã tài khoản đã tải tệp CV lên. |
| `filename` | `VARCHAR(255)` | `NOT NULL`, `CHECK (filename ~ '[^[:space:]]')` | Tên tệp PDF gốc trên máy người dùng. |
| `storage_path` | `TEXT` | `NOT NULL`, `UK` | Đường dẫn lưu trữ tệp trong kho tệp riêng tư của hệ thống. |
| `file_size_bytes` | `INTEGER` | `NOT NULL`, `> 0` | Dung lượng tệp tính bằng byte. |
| `file_sha256` | `CHAR(64)` | `NOT NULL`, `CHECK (file_sha256 ~ '^[0-9A-Fa-f]{64}$')` | Mã băm SHA-256 dùng kiểm tra tính toàn vẹn của tệp. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm tải tệp CV lên hệ thống. |

**Bảng 8: `cv_snapshots`** — Lưu bản sao cố định của CV tại thời điểm phân tích để giữ nguyên lịch sử đối chiếu.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của bản chụp CV. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)` | Mã tài khoản sở hữu bản chụp CV. |
| `source_type` | `VARCHAR(20)` | `NOT NULL`, `IN ('system_cv','uploaded_pdf')` | Nguồn tạo bản chụp: lấy từ CV có sẵn trên hệ thống hoặc từ tệp PDF tải lên. |
| `source_cv_id` | `UUID` | `FK → cvs.id (SET NULL)` | Mã CV gốc trên hệ thống (để trống nếu dùng tệp PDF hoặc khi CV gốc đã bị xóa). |
| `uploaded_cv_id` | `UUID` | `FK → uploaded_cvs.id (SET NULL)` | Mã tệp PDF gốc đã tải lên (nếu tạo bản chụp từ tệp PDF). |
| `title` | `VARCHAR(255)` | `NOT NULL`, `CHECK (title ~ '[^[:space:]]')` | Tiêu đề CV tại thời điểm chụp để hiển thị trong lịch sử đối chiếu. |
| `specialization` | `VARCHAR(64)` | — | Nhóm chuyên môn chính xác định từ nội dung CV. |
| `content` | `JSONB` | `NOT NULL`, `CHECK (jsonb_typeof(content) = 'object')` | Nội dung CV đã chuẩn hóa theo từng mục tại thời điểm chụp. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm tạo bản chụp CV. |

**Bảng 9: `uploaded_jds`** — Lưu thông tin tệp PDF hoặc ảnh mô tả công việc (JD) do người dùng tải lên.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của tệp hoặc ảnh JD tải lên. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)` | Mã tài khoản đã tải tệp JD lên. |
| `file_type` | `VARCHAR(16)` | `NOT NULL`, `IN ('pdf','image')` | Nhóm định dạng tệp tải lên: tệp PDF hoặc hình ảnh. |
| `mime_type` | `VARCHAR(100)` | `NOT NULL` | Kiểu MIME cụ thể của tệp (ví dụ `application/pdf`, `image/png`). |
| `filename` | `VARCHAR(255)` | `NOT NULL`, `CHECK (filename ~ '[^[:space:]]')` | Tên tệp gốc khi người dùng tải lên. |
| `storage_path` | `TEXT` | `NOT NULL`, `UK` | Đường dẫn lưu trữ tệp JD trong kho tệp riêng tư. |
| `file_size_bytes` | `INTEGER` | `NOT NULL`, `> 0` | Dung lượng tệp tính bằng byte. |
| `file_sha256` | `CHAR(64)` | `NOT NULL`, `CHECK (file_sha256 ~ '^[0-9A-Fa-f]{64}$')` | Mã băm SHA-256 dùng kiểm tra tính toàn vẹn của tệp JD. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm tải tệp JD lên hệ thống. |

**Bảng 10: `job_descriptions`** — Lưu văn bản mô tả công việc (JD) đã trích xuất để làm đầu vào phân tích.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của bản mô tả công việc. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)` | Mã tài khoản tạo bản mô tả công việc này. |
| `source_type` | `VARCHAR(16)` | `NOT NULL`, `IN ('text','pdf','image')` | Cách người dùng cung cấp JD: dán văn bản trực tiếp, tải tệp PDF hoặc tải ảnh. |
| `uploaded_jd_id` | `UUID` | `FK → uploaded_jds.id (SET NULL)` | Mã tệp JD gốc đã tải lên (để trống nếu người dùng dán văn bản trực tiếp). |
| `title` | `VARCHAR(500)` | — | Tên vị trí tuyển dụng trích từ JD. |
| `company` | `VARCHAR(255)` | — | Tên công ty tuyển dụng để hiển thị cho người dùng dễ nhận biết. |
| `specialization` | `VARCHAR(64)` | — | Nhóm chuyên môn chính của vị trí tuyển dụng trong JD. |
| `raw_text` | `TEXT` | `NOT NULL`, `CHECK (raw_text ~ '[^[:space:]]')` | Toàn bộ văn bản gốc của JD dùng để bóc tách yêu cầu và đối chiếu trích dẫn. |
| `text_sha256` | `CHAR(64)` | `NOT NULL`, `CHECK (text_sha256 ~ '^[0-9A-Fa-f]{64}$')` | Mã băm SHA-256 của nội dung văn bản `raw_text`. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm lưu bản mô tả công việc. |

**Bảng 11: `matching_analyses`** — Quản lý trạng thái và thông tin xác nhận của từng phiên đối chiếu CV với JD.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của phiên phân tích đối chiếu. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)` | Mã tài khoản thực hiện phiên đối chiếu. |
| `cv_snapshot_id` | `UUID` | `NOT NULL`, `FK → cv_snapshots.id (RESTRICT)` | Mã bản chụp CV dùng trong phiên đối chiếu này. |
| `jd_id` | `UUID` | `NOT NULL`, `FK → job_descriptions.id (RESTRICT)` | Mã bản mô tả công việc dùng trong phiên đối chiếu này. |
| `alignment_status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'unknown'`, `IN ('unknown','same','overlap','different')` | Mức độ phù hợp về chuyên môn giữa CV và JD (chưa rõ, cùng ngành, giao thoa hoặc khác ngành). |
| `alignment_explanation` | `TEXT` | — | Lời giải thích về sự tương đồng hoặc khác biệt chuyên môn giữa CV và JD. |
| `status` | `VARCHAR(30)` | `NOT NULL`, `DEFAULT 'extracting'`, `IN ('extracting','awaiting_confirmation','incompatible_domain','matching','matched','extraction_failed','matching_failed')` | Trạng thái xử lý hiện tại của phiên (đang trích xuất, chờ xác nhận, lệch chuyên môn, đang chấm, hoàn tất hoặc gặp lỗi). |
| `extraction_revision` | `INTEGER` | `NOT NULL`, `DEFAULT 1`, `>= 1` | Số lần cập nhật danh sách thông tin trích xuất trước khi chấm điểm. |
| `confirmed_revision` | `INTEGER` | `>= 1` | Phiên bản dữ liệu trích xuất mà người dùng đã kiểm tra và xác nhận. |
| `confirmed_at` | `TIMESTAMPTZ` | — | Thời điểm người dùng xác nhận thông tin để bắt đầu chấm điểm chính thức. |
| `kb_version` | `VARCHAR(32)` | `NOT NULL` | Phiên bản bộ từ điển kỹ năng chuẩn hóa được áp dụng khi phân tích. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm khởi tạo phiên đối chiếu. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm cập nhật trạng thái phiên gần nhất. |

**Bảng 12: `matching_results`** — Lưu điểm số và nhận xét tổng quan sau khi hoàn tất chấm điểm đối chiếu CV với JD.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `analysis_id` | `UUID` | `PK`, `FK → matching_analyses.id (CASCADE)` | Mã phiên phân tích tương ứng (chỉ tạo bản ghi sau khi người dùng đã xác nhận dữ liệu). |
| `confirmed_input_hash` | `CHAR(64)` | `NOT NULL`, `CHECK (confirmed_input_hash ~ '^[0-9A-Fa-f]{64}$')` | Mã băm bộ dữ liệu đầu vào đã xác nhận để bảo đảm cùng đầu vào luôn cho cùng kết quả. |
| `raw_score` | `NUMERIC(6,2)` | `NOT NULL`, `CHECK (raw_score BETWEEN 0 AND 100)` | Điểm tương thích tính theo trọng số trước khi áp dụng giới hạn điểm trần. |
| `final_score` | `NUMERIC(6,2)` | `NOT NULL`, `CHECK (final_score BETWEEN 0 AND 100)` | Điểm tương thích cuối cùng (giới hạn tối đa 79 điểm nếu thiếu yêu cầu bắt buộc). |
| `has_required_gap` | `BOOLEAN` | `NOT NULL`, `DEFAULT FALSE` | Nhận giá trị `TRUE` nếu ứng viên còn thiếu ít nhất một yêu cầu bắt buộc của JD. |
| `classification` | `VARCHAR(10)` | `NOT NULL`, `IN ('red','yellow','green')` | Mức phân loại độ phù hợp theo ngưỡng điểm: thấp (`red`), trung bình (`yellow`) hoặc cao (`green`). |
| `overall_explanation` | `TEXT` | `NOT NULL` | Nhận xét tổng hợp về mức độ đáp ứng của CV so với JD. |
| `scoring_version` | `VARCHAR(32)` | `NOT NULL` | Phiên bản công thức tính điểm đã áp dụng cho phiên này. |
| `scored_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm hệ thống hoàn tất tính điểm. |

**Bảng 13: `matching_requirements`** — Lưu từng yêu cầu tuyển dụng bóc tách từ JD và mức độ đáp ứng tương ứng.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của yêu cầu tuyển dụng. |
| `analysis_id` | `UUID` | `NOT NULL`, `FK → matching_analyses.id (CASCADE)` | Mã phiên phân tích chứa yêu cầu này. |
| `category` | `VARCHAR(30)` | `NOT NULL`, `IN ('technical_skill','soft_skill','experience','project','education','foreign_language','evidence_link','other')` | Nhóm phân loại yêu cầu (kỹ năng chuyên môn, kỹ năng mềm, kinh nghiệm, dự án, học vấn, ngoại ngữ...). |
| `display_label` | `TEXT` | `NOT NULL`, `CHECK (display_label ~ '[^[:space:]]')` | Nội dung yêu cầu hiển thị cho người dùng kiểm tra và rà soát. |
| `logic_operator` | `VARCHAR(10)` | `NOT NULL`, `DEFAULT 'SINGLE'`, `IN ('SINGLE','AND','OR')` | Cách kết hợp các điều kiện con trong yêu cầu: đơn lẻ, bắt buộc đồng thời (`AND`) hoặc thay thế (`OR`). |
| `importance` | `VARCHAR(20)` | `NOT NULL`, `IN ('required','preferred','unspecified')` | Mức độ quan trọng của yêu cầu trong JD: bắt buộc, ưu tiên hoặc không ghi rõ. |
| `jd_section` | `VARCHAR(60)` | — | Tên mục trong JD nơi tìm thấy yêu cầu này. |
| `jd_quote` | `TEXT` | — | Câu chữ trích nguyên văn từ JD làm căn cứ cho yêu cầu. |
| `jd_span_start` | `INTEGER` | `>= 0` | Vị trí ký tự bắt đầu của đoạn trích trong văn bản `raw_text` của JD. |
| `jd_span_end` | `INTEGER` | `>= jd_span_start` | Vị trí ký tự kết thúc của đoạn trích trong văn bản `raw_text` của JD. |
| `user_edited` | `BOOLEAN` | `NOT NULL`, `DEFAULT FALSE` | Đánh dấu yêu cầu này đã được người dùng chỉnh sửa ở bước xác nhận hay chưa. |
| `fulfillment` | `NUMERIC(3,2)` | `IN (0.00, 0.25, 0.50, 1.00)` | Mức độ đáp ứng của CV đối với yêu cầu này (từ `0.00` là chưa đáp ứng đến `1.00` là đáp ứng đầy đủ). |
| `assessment_explanation` | `TEXT` | — | Lời giải thích lý do chấm mức đáp ứng dựa trên thông tin trong CV. |
| `sort_order` | `INTEGER` | `NOT NULL`, `DEFAULT 0` | Thứ tự hiển thị của yêu cầu trong bảng kết quả. |

**Bảng 14: `requirement_conditions`** — Tách mỗi yêu cầu của JD thành từng điều kiện cụ thể để chấm điểm chính xác.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của điều kiện con. |
| `requirement_id` | `UUID` | `NOT NULL`, `FK → matching_requirements.id (CASCADE)` | Mã yêu cầu tuyển dụng cha chứa điều kiện này. |
| `feature_key` | `VARCHAR(80)` | `NOT NULL` | Nhóm tiêu chí kỹ thuật dùng để đối chiếu trong bộ từ điển kỹ năng. |
| `canonical_code` | `VARCHAR(100)` | — | Mã kỹ năng chuẩn hóa (ví dụ `SKL_REACT`, `SKL_DOCKER`) dùng để tra cứu học liệu. |
| `condition_label` | `TEXT` | `NOT NULL`, `CHECK (condition_label ~ '[^[:space:]]')` | Nội dung mô tả cụ thể của điều kiện con. |
| `target_value_text` | `VARCHAR(150)` | — | Mức yêu cầu định lượng nếu có (ví dụ `GPA >= 3.0/4.0`, `IELTS 6.5`). |
| `fulfillment` | `NUMERIC(3,2)` | `IN (0.00, 0.25, 0.50, 1.00)` | Mức độ đáp ứng riêng của điều kiện con này. |
| `sort_order` | `INTEGER` | `NOT NULL`, `DEFAULT 0` | Thứ tự của điều kiện con bên trong yêu cầu cha. |

**Bảng 15: `cv_evidences`** — Lưu các đoạn trích trong CV làm bằng chứng cho từng điều kiện của JD.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của bằng chứng trích từ CV. |
| `condition_id` | `UUID` | `NOT NULL`, `FK → requirement_conditions.id (CASCADE)` | Mã điều kiện con được đoạn bằng chứng này chứng minh. |
| `cv_section` | `VARCHAR(40)` | `NOT NULL` | Mục trong CV chứa bằng chứng (ví dụ dự án, kinh nghiệm, kỹ năng, học vấn). |
| `evidence_type` | `VARCHAR(30)` | `NOT NULL`, `IN ('keyword_only','practical_contribution','formal_credential')` | Độ mạnh của bằng chứng: chỉ nêu tên từ khóa, có mô tả vận dụng thực tế hoặc có chứng chỉ chính thức. |
| `cv_quote` | `TEXT` | `NOT NULL` | Đoạn văn bản trích nguyên văn từ bản chụp CV. |
| `span_start` | `INTEGER` | `>= 0` | Vị trí ký tự bắt đầu của đoạn trích trong mục CV tương ứng. |
| `span_end` | `INTEGER` | `>= span_start` | Vị trí ký tự kết thúc của đoạn trích trong mục CV tương ứng. |

**Bảng 16: `skill_gap_recommendations`** — Lưu gợi ý cải thiện CV và lộ trình bù đắp cho từng yêu cầu chưa đáp ứng đủ.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của mục gợi ý bù đắp kỹ năng. |
| `requirement_item_id` | `UUID` | `NOT NULL`, `UK`, `FK → matching_requirements.id (CASCADE)` | Mã yêu cầu tuyển dụng chưa đạt mức tối đa gắn với gợi ý này. |
| `capability_status` | `VARCHAR(30)` | `NOT NULL`, `DEFAULT 'undetermined'`, `IN ('cv_presentation_gap','skill_deficit','undetermined')` | Nguyên nhân thiếu hụt: đã có năng lực nhưng chưa ghi rõ trong CV, thực sự thiếu kỹ năng hoặc chưa xác định. |
| `profile_evidence_source` | `VARCHAR(40)` | `NOT NULL`, `DEFAULT 'none'`, `IN ('none','user_profile','user_achievement','both')` | Nguồn dữ liệu ngoài CV tìm thấy năng lực liên quan (hồ sơ cá nhân, ngân hàng thành tựu hoặc cả hai). |
| `profile_evidence_note` | `TEXT` | — | Tóm tắt thông tin liên quan tìm thấy trong hồ sơ hoặc thành tựu của người dùng. |
| `user_confirmed_context` | `TEXT` | — | Thông tin bổ sung do người dùng xác nhận thêm về kinh nghiệm thực tế ngoài CV. |
| `cv_presentation_advice` | `TEXT` | — | Gợi ý cách trình bày bổ sung vào CV nếu người dùng đã có sẵn kỹ năng đó. |
| `learning_plan_advice` | `TEXT` | — | Lộ trình kiến thức và bài tập thực hành gợi ý để bù đắp kỹ năng còn thiếu. |
| `generation_status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'pending'`, `IN ('pending','completed','failed')` | Trạng thái tạo gợi ý (đang xử lý, đã hoàn tất hoặc gặp lỗi). |
| `error_message` | `TEXT` | — | Nội dung thông báo lỗi nếu quá trình tạo gợi ý hoặc tra cứu tài liệu không thành công. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm tạo mục gợi ý. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm cập nhật mục gợi ý gần nhất. |

**Bảng 17: `recommended_links`** — Lưu danh sách liên kết tài liệu học tập truy xuất từ kho Qdrant cho từng gợi ý.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của liên kết tài liệu học tập. |
| `recommendation_id` | `UUID` | `NOT NULL`, `FK → skill_gap_recommendations.id (CASCADE)` | Mã mục gợi ý kỹ năng chứa liên kết tài liệu này. |
| `title` | `VARCHAR(300)` | `NOT NULL` | Tiêu đề bài viết hoặc tài liệu học tập. |
| `provider_name` | `VARCHAR(150)` | `NOT NULL` | Tên đơn vị hoặc trang phát hành tài liệu (ví dụ tài liệu chính thức của công nghệ). |
| `url` | `TEXT` | `NOT NULL`, `CHECK (url ~* '^https?://[^[:space:]/?#]+([/?#][^[:space:]]*)?$')` | Đường dẫn trực tiếp tới tài liệu học tập lấy từ kho Qdrant. |
| `relevance_note` | `TEXT` | — | Ghi chú ngắn giải thích tài liệu này giúp ích gì cho kỹ năng còn thiếu. |
| `display_order` | `INTEGER` | `NOT NULL`, `DEFAULT 0` | Thứ tự hiển thị của tài liệu trong danh sách gợi ý. |

#### Cụm 3: Job Tracking (5 bảng)

**Bảng 18: `job_sources`** — Lưu danh sách các nguồn và kênh đăng tin tuyển dụng trên hệ thống.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của nguồn tuyển dụng. |
| `name` | `VARCHAR(255)` | `NOT NULL` | Tên công ty, trang tuyển dụng hoặc cộng đồng đăng tin. |
| `source` | `VARCHAR(20)` | `NOT NULL`, `IN ('facebook','linkedin','TopCV')` | Nền tảng gốc của nguồn tin (Facebook, LinkedIn hoặc TopCV). |
| `url` | `TEXT` | `NOT NULL`, `UK` | Đường dẫn chuẩn hóa của nguồn tuyển dụng. |
| `access_status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'unknown'`, `IN ('unknown','accessible','inaccessible')` | Tình trạng kết nối tới nguồn trong lần kiểm tra gần nhất (chưa rõ, truy cập được hoặc không truy cập được). |

**Bảng 19: `job_opportunities`** — Lưu thông tin chi tiết của các tin tuyển dụng đã thu thập được.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của tin tuyển dụng. |
| `source_id` | `UUID` | `NOT NULL`, `FK → job_sources.id (RESTRICT)` | Mã nguồn tuyển dụng nơi đăng bài viết này. |
| `url` | `TEXT` | `NOT NULL`, `UK`, `CHECK (url ~ '[^[:space:]]')` | Đường dẫn bài đăng gốc, đồng thời dùng để tránh lưu trùng tin. |
| `title` | `VARCHAR(500)` | — | Tiêu đề vị trí tuyển dụng. |
| `raw_content` | `TEXT` | `NOT NULL` | Toàn bộ nội dung bài đăng gốc tại thời điểm thu thập. |
| `locations` | `JSONB` | `CHECK (jsonb_typeof(locations) = 'array')` | Danh sách tỉnh/thành phố hoặc khu vực làm việc. |
| `requirements` | `TEXT` | — | Bản tóm tắt các yêu cầu ứng tuyển trích từ bài đăng. |
| `deadline_at` | `TIMESTAMPTZ` | — | Thời hạn nộp hồ sơ ứng tuyển (để trống nếu bài đăng không nêu rõ hạn nộp). |
| `published_at` | `TIMESTAMPTZ` | — | Thời điểm bài tuyển dụng được đăng trên nguồn gốc. |
| `required_skills` | `TEXT[]` | — | Danh sách các kỹ năng yêu cầu trích xuất từ bài đăng. |
| `min_experience_months` | `INTEGER` | `>= 0` | Số tháng kinh nghiệm tối thiểu mà tin tuyển dụng yêu cầu. |
| `education_requirement` | `TEXT` | — | Yêu cầu về trình độ học vấn hoặc chuyên ngành. |

> *Ghi chú:* Trạng thái còn hạn hay hết hạn của tin không lưu cố định thành cột riêng mà được xác định bằng cách so sánh `deadline_at` với thời điểm xem tin (nếu `deadline_at` để trống thì hiển thị là chưa rõ hạn nộp).

**Bảng 20: `users_follow`** — Lưu danh sách các nguồn tuyển dụng mà từng người dùng đang theo dõi.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `user_id` | `UUID` | `PK (user_id, source_id)`, `FK → users.id (CASCADE)` | Mã tài khoản người dùng đăng ký theo dõi nguồn. |
| `source_id` | `UUID` | `PK (user_id, source_id)`, `FK → job_sources.id (RESTRICT)` | Mã nguồn tuyển dụng được người dùng theo dõi. |
| `status` | `VARCHAR(10)` | `NOT NULL`, `DEFAULT 'active'`, `IN ('active','paused')` | Trạng thái nhận thông báo từ nguồn này: đang bật (`active`) hoặc tạm dừng (`paused`). |
| `followed_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm người dùng bắt đầu theo dõi nguồn. |

**Bảng 21: `users_saved_posts`** — Lưu danh sách các tin tuyển dụng mà người dùng đã đánh dấu lưu lại để xem sau.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `user_id` | `UUID` | `PK (user_id, job_id)`, `FK → users.id (CASCADE)` | Mã tài khoản người dùng thực hiện lưu tin. |
| `job_id` | `UUID` | `PK (user_id, job_id)`, `FK → job_opportunities.id (RESTRICT)` | Mã tin tuyển dụng được lưu lại. |
| `saved_at` | `TIMESTAMPTZ` | — | Thời điểm lưu tin (đặt về trống nếu người dùng bỏ lưu). |

**Bảng 22: `notifications`** — Lưu thông báo gửi tới người dùng khi có tin tuyển dụng mới phù hợp từ nguồn đang theo dõi.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của thông báo. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)`, `UK1 (user_id, job_id)` | Mã tài khoản nhận thông báo (mỗi tin chỉ tạo tối đa một thông báo cho mỗi người dùng). |
| `job_id` | `UUID` | `NOT NULL`, `FK → job_opportunities.id (RESTRICT)`, `UK1 (user_id, job_id)` | Mã tin tuyển dụng gắn với thông báo. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm hệ thống tạo thông báo. |
| `read_at` | `TIMESTAMPTZ` | — | Thời điểm người dùng đã mở xem thông báo (để trống nếu chưa đọc). |

#### Cụm 4: Voice Mock Interview (5 bảng)

**Bảng 23: `interview_question_providers`** — Lưu thông tin nguồn gốc và giấy phép của các bộ câu hỏi phỏng vấn.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của nguồn cung cấp bộ câu hỏi. |
| `name` | `TEXT` | `NOT NULL` | Tên đơn vị, tác giả hoặc kho tài liệu cung cấp câu hỏi. |
| `url` | `TEXT` | `NOT NULL`, `UK` | Đường dẫn tới nguồn gốc của bộ câu hỏi. |
| `license` | `TEXT` | — | Thông tin giấy phép sử dụng của bộ câu hỏi (nếu có). |

**Bảng 24: `interview_questions`** — Lưu ngân hàng câu hỏi phỏng vấn mẫu bằng tiếng Việt và tiếng Anh.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của câu hỏi trong ngân hàng câu hỏi. |
| `source_id` | `UUID` | `NOT NULL`, `FK → interview_question_providers.id (RESTRICT)` | Mã nguồn cung cấp câu hỏi này. |
| `content_eng` | `TEXT` | — | Nội dung câu hỏi bằng tiếng Anh. |
| `content_vie` | `TEXT` | — | Nội dung câu hỏi bằng tiếng Việt. |
| `question_tag` | `JSONB` | — | Nhãn phân loại vị trí chuyên môn và chủ đề kiến thức của câu hỏi. |

**Bảng 25: `interview_sessions`** — Lưu cấu hình, tiến độ và bản chụp CV ngữ cảnh của từng buổi luyện phỏng vấn.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của phiên luyện phỏng vấn. |
| `user_id` | `UUID` | `NOT NULL`, `FK → users.id (CASCADE)` | Mã tài khoản người dùng tham gia phỏng vấn. |
| `source_cv_id` | `UUID` | `FK → cvs.id (SET NULL)` | Mã CV người dùng chọn làm ngữ cảnh đặt câu hỏi (để trống nếu không dùng CV). |
| `cv_snapshot` | `JSONB` | `CHECK (jsonb_typeof(cv_snapshot) = 'object')` | Bản sao tóm tắt nội dung CV tại thời điểm bắt đầu phiên phỏng vấn. |
| `position` | `VARCHAR(20)` | `NOT NULL`, `IN ('FRONTEND','BACKEND','FULLSTACK','MOBILE','AI_DATA')` | Vị trí chuyên môn mà người dùng chọn để luyện phỏng vấn. |
| `level` | `VARCHAR(20)` | `NOT NULL`, `IN ('INTERN','FRESHER')` | Cấp độ ứng tuyển: thực tập sinh (`INTERN`) hoặc mới ra trường (`FRESHER`). |
| `language` | `VARCHAR(10)` | `NOT NULL`, `IN ('vi','en')` | Ngôn ngữ sử dụng cho câu hỏi, nhận dạng giọng nói và giọng đọc trong phiên. |
| `target_question_count` | `SMALLINT` | `NOT NULL`, `DEFAULT 6`, `CHECK (target_question_count BETWEEN 5 AND 8)` | Tổng số câu hỏi dự kiến trong buổi phỏng vấn. |
| `status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'SETUP'`, `IN ('SETUP','IN_PROGRESS','ENDED','EVALUATED','REPORT_FAILED')` | Trạng thái của phiên (mới khởi tạo, đang diễn ra, đã kết thúc, đã có báo cáo hoặc lỗi tạo báo cáo). |
| `interview_plan` | `JSONB` | `CHECK (jsonb_typeof(interview_plan) = 'object')` | Kế hoạch phân bổ số lượng câu hỏi và chủ đề theo từng giai đoạn mở đầu, chuyên môn và kết thúc. |
| `pending_next_question` | `BOOLEAN` | `NOT NULL`, `DEFAULT FALSE` | Đánh dấu hệ thống đang tạo câu hỏi tiếp theo để tránh gửi yêu cầu trùng lặp. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm người dùng tạo phiên phỏng vấn. |
| `started_at` | `TIMESTAMPTZ` | — | Thời điểm bắt đầu phát câu hỏi đầu tiên. |
| `ended_at` | `TIMESTAMPTZ` | — | Thời điểm kết thúc buổi phỏng vấn. |

**Bảng 26: `interview_turns`** — Lưu từng lượt hỏi đáp, tệp ghi âm tạm và văn bản nhận dạng giọng nói trong phiên phỏng vấn.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | Mã định danh của lượt hỏi đáp. |
| `session_id` | `UUID` | `NOT NULL`, `FK → interview_sessions.id (CASCADE)`, `UK1 (session_id, turn_order)` | Mã phiên phỏng vấn chứa lượt hỏi này. |
| `source_question_id` | `UUID` | `FK → interview_questions.id (SET NULL)` | Mã câu hỏi mẫu dùng làm gốc tham khảo trong ngân hàng câu hỏi (nếu có). |
| `turn_order` | `INTEGER` | `NOT NULL`, `>= 1`, `UK1 (session_id, turn_order)` | Số thứ tự của câu hỏi trong phiên phỏng vấn. |
| `stage` | `VARCHAR(20)` | `NOT NULL`, `IN ('OPENING','TECHNICAL','CLOSING')` | Giai đoạn của câu hỏi: mở đầu, hỏi chuyên môn hoặc kết thúc. |
| `question_text` | `TEXT` | `NOT NULL` | Nội dung câu hỏi hệ thống đặt ra cho ứng viên ở lượt này. |
| `draft_answer_text` | `TEXT` | — | Bản chép lời tạm thời nhận dạng nhanh bằng Whisper STT ngay sau khi người dùng trả lời. |
| `final_answer_text` | `TEXT` | — | Bản chép lời hoàn chỉnh xử lý lại bằng Qwen ASR dùng để chấm điểm cuối phiên. |
| `audio_storage_path` | `TEXT` | — | Đường dẫn tệp ghi âm tạm lưu lại để xử lý nhận dạng chính xác sau khi kết thúc phiên. |
| `elapsed_seconds` | `NUMERIC(8,2)` | `>= 0` | Thời lượng trả lời thực tế của ứng viên tính bằng giây (tối đa 180 giây mỗi câu). |
| `timed_out` | `BOOLEAN` | `NOT NULL`, `DEFAULT FALSE` | Nhận giá trị `TRUE` nếu lượt trả lời tự động dừng do hết thời gian tối đa 180 giây. |
| `cv_based` | `BOOLEAN` | `NOT NULL`, `DEFAULT FALSE` | Cho biết câu hỏi này có được đặt dựa trên dự án/kỹ năng trong CV của ứng viên hay không. |
| `asked_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm hệ thống phát câu hỏi. |
| `answered_at` | `TIMESTAMPTZ` | — | Thời điểm ứng viên hoàn tất nộp câu trả lời. |

**Bảng 27: `interview_reports`** — Lưu kết quả chấm điểm và nhận xét chi tiết sau khi kết thúc phiên phỏng vấn.

| Thuộc tính | Kiểu | Ràng buộc | Diễn giải |
| --- | --- | --- | --- |
| `session_id` | `UUID` | `PK`, `FK → interview_sessions.id (CASCADE)` | Mã phiên phỏng vấn tương ứng (mỗi phiên có tối đa một báo cáo tổng kết). |
| `technical_score` | `NUMERIC(5,2)` | `NOT NULL`, `CHECK (technical_score BETWEEN 0 AND 100)` | Điểm đánh giá kiến thức chuyên môn (chiếm trọng số 50%). |
| `problem_solving_score` | `NUMERIC(5,2)` | `NOT NULL`, `CHECK (problem_solving_score BETWEEN 0 AND 100)` | Điểm đánh giá tư duy giải quyết vấn đề (chiếm trọng số 30%). |
| `communication_score` | `NUMERIC(5,2)` | `NOT NULL`, `CHECK (communication_score BETWEEN 0 AND 100)` | Điểm đánh giá khả năng trình bày và phản xạ giao tiếp (chiếm trọng số 20%). |
| `overall_score` | `NUMERIC(5,2)` | `NOT NULL`, `CHECK (overall_score BETWEEN 0 AND 100)` | Điểm tổng kết tính theo công thức trọng số cố định từ ba tiêu chí trên. |
| `band` | `VARCHAR(10)` | `NOT NULL`, `IN ('RED','YELLOW','GREEN')` | Mức xếp loại kết quả luyện tập theo thang màu: cần cải thiện nhiều (`RED`), đạt mức khá (`YELLOW`) hoặc tốt (`GREEN`). |
| `strengths` | `JSONB` | `NOT NULL`, `DEFAULT '[]'`, `CHECK (jsonb_typeof(strengths) = 'array')` | Danh sách các điểm mạnh ghi nhận được qua phần trả lời của ứng viên. |
| `knowledge_gaps` | `JSONB` | `NOT NULL`, `DEFAULT '[]'`, `CHECK (jsonb_typeof(knowledge_gaps) = 'array')` | Danh sách các phần kiến thức ứng viên trả lời chưa rõ hoặc còn thiếu. |
| `suggested_answers` | `JSONB` | `NOT NULL`, `DEFAULT '[]'`, `CHECK (jsonb_typeof(suggested_answers) = 'array')` | Gợi ý cách trả lời đầy đủ và thuyết phục hơn cho từng câu hỏi trong phiên. |
| `review_topics` | `JSONB` | `NOT NULL`, `DEFAULT '[]'`, `CHECK (jsonb_typeof(review_topics) = 'array')` | Danh sách các chủ đề kiến thức trọng tâm ứng viên nên ôn tập thêm. |
| `recommendation` | `TEXT` | `NOT NULL` | Lời khuyên tổng quát dành cho ứng viên sau buổi luyện phỏng vấn. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Thời điểm tạo xong báo cáo tổng kết. |
