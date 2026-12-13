# HireUS Tools — Tài liệu đồ án

Đồ án môn Nhập môn Công nghệ Phần mềm, Nhóm 02, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.

## Đọc từ đâu

| Cần biết | Tài liệu |
| --- | --- |
| Tổng quan, công nghệ và phân công hiện tại | [Bối cảnh dự án](./docs/PROJECT_CONTEXT.md) |
| Hành vi và tiêu chí của bốn phân hệ | [Phân tích yêu cầu PA02](./docs/PA02/Submission/Requirements_Analysis.md), [HTML](./docs/PA02/Submission/Requirements_Analysis.html) và [ghi chú phạm vi](./docs/PA02/Submission/README.md) |
| Đề bài, biểu mẫu & thiết kế PA03 (Design Report) | [Thông báo PA03](./docs/PA03/Material/Thông_báo_PA03.md), [Template#2-ThietKe-Compact-2019.pdf](./docs/PA03/Material/Template%232-ThietKe-Compact-2019.pdf), [Design Report PA03](./docs/PA03/Submission/Design_Report.md), [HTML](./docs/PA03/Submission/Design_Report.html) (bản `1.0`, chưa xác nhận nộp/duyệt) và [hồ sơ tổng hợp PA03](./docs/PA03/Submission/README.md) (kèm bộ sơ đồ Figma) |
| Đề bài, biểu mẫu & kiểm thử PA04 (Test Report) | [Thông báo PA04](./docs/PA04/Material/Thông_báo_PA04.md), [Template#3-KiemThu-Compact.pdf](./docs/PA04/Material/Template%233-KiemThu-Compact.pdf), [Test Report PA04](./docs/PA04/Submission/Test_Report.md) và [HTML](./docs/PA04/Submission/Test_Report.html) (bản `1.0`, chưa xác nhận nộp/duyệt) |
| Quyết định họp và PDF gốc | [Hồ sơ họp](./docs/Meetings/README.md) |
| Mốc công việc và trạng thái có nguồn | [Timeline](./docs/WEEKLY_TIMELINE.md) |
| Ý tưởng, dự toán và kế hoạch ban đầu | [Proposal PA01](./docs/PA01/Submission/Project_Proposal.md), [HTML](./docs/PA01/Submission/Project_Proposal.html) và [hướng dẫn đóng gói](./docs/PA01/Submission/README.md) |
| Kế hoạch đã đối chiếu các quyết định mới | [Kế hoạch triển khai](./docs/PA01/Team_Decision/Material/HireUS_Implementation_Plan.md), [HTML](./docs/PA01/Team_Decision/Material/HireUS_Implementation_Plan.html) |
| Công cụ và hướng dẫn AI dùng chung | [AGENTS.md](./AGENTS.md) và [.agents](./.agents/README.md) |

HireUS Tools gồm CV Builder & SeekerBot, Voice Mock Interview, Job Matching & Skill Gap,
Job Tracking. Theo xác nhận ngày 13/11/2026, Khoa, Hoàng, Dũng và Cao lần lượt phụ trách
bốn epic này. Chi tiết và phần phối hợp chung được giữ tại trang bối cảnh.

## Nguồn và cách cập nhật

Khi cùng nội dung mâu thuẫn, dùng phiên bản nội dung mới nhất theo
[quy tắc nguồn](./.agents/rules/source-of-truth.md), không theo ngày copy file.
PA02 sở hữu yêu cầu hiện tại; Proposal giữ bối cảnh và kế hoạch ban đầu;
biên bản ghi quyết định và giao việc. Kế hoạch hoặc ảnh prototype không xác nhận code đã chạy.

- `docs/PA01/`: thông báo/template, bài mẫu, Proposal và các bản ghi đầu dự án.
- `docs/PA02/Submission/`: báo cáo đã chuẩn hóa; `Team Decision/` giữ bài nguồn thành viên.
- `docs/PA03/Material/`: đề bài LMS, ảnh chụp thông báo và PDF biểu mẫu Design Report (`Template#2-ThietKe-Compact-2019.pdf`).
- `docs/PA03/Submission/`: hồ sơ Design Report bản `1.0` (`Design_Report.md` và `Design_Report.html`, chưa xác nhận nộp/duyệt), [README tổng hợp](./docs/PA03/Submission/README.md) và bộ 11 sơ đồ thiết kế (9 sơ đồ Figma tại `images/{EER,architecture,logical_ERD}/` và 2 sơ đồ luồng AI cho Skill Gap và phỏng vấn thử trong `images/AI_flow/`) cùng chữ ký tại `images/chu_ky/`.
- `docs/PA04/Material/`: đề bài LMS, ảnh chụp thông báo và PDF biểu mẫu Test Report (`Template#3-KiemThu-Compact.pdf`).
- `docs/PA04/Submission/`: hồ sơ Test Report bản `1.0` (`Test_Report.md` và `Test_Report.html`, chưa xác nhận nộp/duyệt) gồm 10 test case cho bốn phân hệ cùng 20 ảnh minh chứng kiểm thử tại `images/{job-tracking,cv-builder,vmi,job-matching}/` và chữ ký tại `images/chu_ky/`.
- `docs/Meetings/`: mục lục họp, biên bản bổ sung và PDF gốc; hai biên bản đầu vẫn ở PA01.
- `.agents/`: skills và script dùng chung, được giữ trong Git.

Sửa nội dung báo cáo phải đồng bộ Markdown/HTML và giữ tài nguyên được tham chiếu.
Không sửa bài nguồn lịch sử cho giống bản mới hoặc ghi khóa kết nối vào tài liệu.
Không tự sync Git/Drive, commit/push hay cập nhật trạng thái nộp/duyệt chỉ vì sửa tài liệu.

Kiểm tra từ repo tài liệu: `python3 .agents/scripts/check_docs.py`.
