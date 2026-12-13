# Tiến độ và các mốc dự án

> Cập nhật 13/12/2026. Nguồn: [hồ sơ họp](./Meetings/README.md),
> [Proposal PA01](./PA01/Submission/Project_Proposal.md), [đặc tả PA02](./PA02/Submission/Requirements_Analysis.md), [hồ sơ thiết kế PA03](./PA03/Submission/README.md) ([Design Report bản `1.0`](./PA03/Submission/Design_Report.md)), [Test Report PA04 bản `1.0`](./PA04/Submission/Test_Report.md) và thông báo LMS cho [PA03](./PA03/Material/Thông_báo_PA03.md), [PA04](./PA04/Material/Thông_báo_PA04.md).

## Các mốc có căn cứ

| Ngày | Nội dung | Tính chất và nguồn |
| --- | --- | --- |
| 12/10/2026 | Chọn cấu trúc repo cha + FE/BE/Docs; Scrum/Jira; Next.js, NestJS, PostgreSQL. Ý tưởng chưa chốt. | Quyết định trong [họp 01](./PA01/Team_Decision/Meeting_01.md) |
| 14/10/2026 | Thảo luận bốn ý tưởng; biên bản ghi chọn ý tưởng của Dũng, đồng thời còn ghi hạn chọn 15/10. | Giữ ngày theo nguồn; không xác lập lại ngày chốt, xem [họp 02](./PA01/Team_Decision/Meeting_02.md) |
| 20/10/2026 | Bản kế hoạch tổng hợp từ Proposal có mốc cập nhật 20/10; dự kiến 8 tuần, 4 sprint. | Kế hoạch ban đầu, không phải xác nhận đã thực hiện |
| 01/11/2026, 21:00–22:00 (theo nguồn) | Làm quen Jira, mỗi người nhận một epic và đề xuất task để Dũng duyệt. | [Họp 03](./Meetings/Meeting_03.md); nguồn ghi deadline 31/10 trước ngày họp, có thể chưa sửa ngày |
| 01/11/2026, 21:00–23:00 | Phân tích P2, vẽ diagram và prototype Figma theo epic; Khoa tìm hiểu style chung và MCP. | Giao việc trong [họp 04](./Meetings/Meeting_04.md); thời gian trùng một phần họp 03, không tự gộp hai bản |
| 06/11/2026 | Deadline prototype 19:00; lịch họp 21:00. | Lịch được giao trong họp 04, chưa có biên bản xác nhận cuộc họp 06/11 diễn ra |
| 07–08/11/2026 | Báo cáo PA02 bản 1.0 ban đầu đề ngày 07/11; lịch sử Git có lần chỉnh nội dung ngày 08/11 (`5777fba`). | Artifact lịch sử; không xác nhận thời điểm nộp/duyệt |
| 09/11/2026, 21:00–23:00 | Chuyển sang thực hiện epic theo PA02; Hoàng làm `ui_context`/nhánh UI, Cao tạo database. | Giao việc trong [họp 05](./Meetings/Meeting_05.md) |
| 13/11/2026 | Dũng cung cấp PDF biên bản, xác nhận phân công bốn epic và phạm vi CV gồm preview + xuất PDF; cập nhật bản làm việc PA02 1.1. | Xác nhận bổ sung tại [hồ sơ họp](./Meetings/README.md) |
| 15/11/2026, 23:59 | Hạn thực hiện tính năng theo epic riêng. | Deadline được giao trong họp 05; chưa xác nhận hoàn thành |
| 16/11/2026, 21:00 | Họp tiếp theo. | Lịch hẹn trong họp 05; chưa có biên bản |
| 26/11/2026, 00:00 | Giảng viên mở đề và biểu mẫu PA03 (Design Report) và PA04 (Test Report) trên LMS. | Thông báo gốc trên LMS, lưu tại [PA03](./PA03/Material/Thông_báo_PA03.md) và [PA04](./PA04/Material/Thông_báo_PA04.md) |
| 30/11/2026 | Chốt dùng **Supabase** làm cơ sở dữ liệu chính cho triển khai và thiết kế PA03 (thay Prisma ORM dự kiến ban đầu; giữ nguyên bài nộp PA01–PA02). | Xác nhận của Dũng tại [hồ sơ họp](./Meetings/README.md#xác-nhận-bổ-sung-của-dũng--30112026) |
| 01/12/2026 | Dũng và Cao thống nhất mô hình **Supabase (PostgreSQL) trên Cloud** kết hợp đồng bộ schema/dữ liệu về **PostgreSQL Local** cho dev/test Backend (`SUPABASE_CREATION.sql` 8 bảng và `SUPABASE_PULL_LOCAL.ps1` đã gộp lên nhánh `main` của Backend qua PR #7, commit `f2615c2`). | Trao đổi thống nhất ngày 01/12 tại [hồ sơ họp](./Meetings/README.md#xác-nhận-bổ-sung-của-dũng--30112026) và lịch sử repo Backend |
| 02/12/2026 | Dũng chốt dùng **Qdrant (`Qdrant Vector Database`)** làm kho chỉ mục RAG ngoài CSDL chính cho chức năng gợi ý tài liệu học tập `Skill Gap` (`UC-JM-03`, `FR-JM-23`) trong thiết kế PA03. | Xác nhận của Dũng ngày 02/12 tại [hồ sơ họp](./Meetings/README.md#xác-nhận-bổ-sung-của-dũng--30112026) |
| 05/12/2026 | Đồng bộ bộ 10 sơ đồ thiết kế PA03 (9 sơ đồ Figma gồm EER 25 thực thể, 3 sơ đồ kiến trúc dọc/phân tầng/triển khai, 5 sơ đồ Logical ERD 27 bảng chuẩn 3NF, cùng sơ đồ luồng RAG `AI_flow/HireUS_RAG_Workflow.png`) cùng 4 ảnh chữ ký tại `docs/PA03/Submission/images/` vào các tài liệu tổng hợp của repo và hồ sơ `Design_Report` bản `1.0`. | Hồ sơ tại [PA03/Submission/README.md](./PA03/Submission/README.md) và ghi nhận tại [hồ sơ họp](./Meetings/README.md#xác-nhận-bổ-sung-của-dũng--30112026) |
| 05/12/2026 (đóng LMS 06/12/2026, 00:00) | Hạn nộp PA03 — Tài liệu Design Report (`1` `.md` + `1` `.html`). | Hạn nộp trên LMS; đã có `Design_Report.md`, `Design_Report.html` bản `1.0` và bộ 11 sơ đồ thiết kế tại [PA03/Submission/](./PA03/Submission/README.md), chưa xác nhận nộp/duyệt |
| 12/12/2026 (đóng LMS 13/12/2026, 00:00) | Hạn nộp PA04 — Tài liệu kiểm thử (`1` `.md` + `1` `.html`). | Hạn nộp trên LMS; đã có [Test_Report.md](./PA04/Submission/Test_Report.md) và [Test_Report.html](./PA04/Submission/Test_Report.html) bản `1.0` (10 test case cho bốn phân hệ kèm 20 ảnh minh chứng), chưa xác nhận nộp/duyệt |

Ngày họp còn bất nhất được giữ như PDF; Dũng cho biết có thể người ghi quên cập nhật
và không yêu cầu truy lại ngày chốt ý tưởng. Không tự tạo ngày thay thế.

## Việc đang được giao

- Mỗi thành viên triển khai epic theo [phân công hiện tại](./PROJECT_CONTEXT.md)
  và [đặc tả PA02](./PA02/Submission/Requirements_Analysis.md).
- Việt Hoàng chuẩn bị `ui_context` và nhánh UI; Đỗ Chí Cao chuẩn bị database/thông tin kết nối.
- Các điểm nghiệp vụ chưa chốt nằm tại [README PA02](./PA02/Submission/README.md).
- Hồ sơ **PA03 (Design Report)** bản `1.0` (`Design_Report.md`, `Design_Report.html` và bộ 11 sơ đồ thiết kế tại [PA03/Submission/README.md](./PA03/Submission/README.md)) và hồ sơ **PA04 (Test Report)** bản `1.0` ([Test_Report.md](./PA04/Submission/Test_Report.md), [Test_Report.html](./PA04/Submission/Test_Report.html) cùng 20 ảnh minh chứng kiểm thử) đã được biên soạn theo [biểu mẫu thiết kế](./PA03/Material/Template%232-ThietKe-Compact-2019.pdf) và [biểu mẫu kiểm thử](./PA04/Material/Template%233-KiemThu-Compact.pdf) *(chờ xác nhận nộp/duyệt trên LMS)*.

## Kế hoạch và kết quả

Kế hoạch 8 tuần, 4 sprint và công số dự kiến vẫn nằm trong
[Proposal, mục 4–5](./PA01/Submission/Project_Proposal.md) và
[bản kế hoạch cập nhật](./PA01/Team_Decision/Material/HireUS_Implementation_Plan.md).
Không quy đổi các ngày họp thành số sprint/tuần học khi chưa có lịch Jira xác nhận.

Repo đã có hồ sơ Proposal (`PA01`), phân tích yêu cầu (`PA02`), hồ sơ thiết kế bản `1.0` cùng bộ sơ đồ Figma (`PA03/Submission/`, chưa xác nhận nộp/duyệt), hồ sơ kiểm thử bản `1.0` (`PA04/Submission/`, chưa xác nhận nộp/duyệt) và đề bài/biểu mẫu (`PA03`, `PA04`). Chưa kiểm kê kết quả
code/test hoặc trạng thái Jira trong lần đồng bộ tài liệu này; không đánh dấu các
tính năng, UI chung, schema mở rộng hay dịch vụ AI đã triển khai hoàn tất. Trạng thái nộp/duyệt cần thông tin riêng.
