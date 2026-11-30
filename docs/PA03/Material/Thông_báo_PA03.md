---
title: "Thông báo PA03: Tài liệu Design Report"
course: "Nhập môn Công nghệ Phần mềm (Introduction to Software Engineering)"
phase: "PA03"
opened: "26/11/2026 00:00"
deadline_title: "05/12/2026"
deadline_lms: "06/12/2026 00:00"
status: "Đã giao đề, chưa nộp"
---

# THÔNG BÁO PA03 — TÀI LIỆU DESIGN REPORT

| Thông tin | Chi tiết theo LMS |
| --- | --- |
| **Đợt nộp** | `PA03` — Tài liệu Design Report |
| **Mở nộp** | Thứ Năm, `26/11/2026`, `12:00 AM` (`00:00`) |
| **Hạn chót trên tiêu đề** | `05/12/2026` |
| **Hạn đóng trên LMS** | Chủ Nhật, `06/12/2026`, `12:00 AM` (`00:00`) |
| **Định dạng nộp** | `01` file `.md` và `01` file `.html` visualize từ `.md` |
| **Quy định nộp** | Mỗi nhóm chỉ `01` thành viên đại diện nộp |
| **Biểu mẫu đính kèm** | [Template#2-ThietKe-Compact-2019.pdf](./Template%232-ThietKe-Compact-2019.pdf) (export từ `Template#2-ThietKe-Compact-2019.docx`) |

## Ảnh chụp thông báo gốc trên LMS

![Thông báo PA03 trên LMS](./PA03_LMS_Announcement.png)

## Quy định và nguồn gốc biểu mẫu

- Nhóm sinh viên thực hiện tài liệu `Design Report`, tham khảo biểu mẫu đính kèm để lấy các mục cần thực hiện.
- File gốc tải từ LMS ngày `30/11/2026`: `Template#2-ThietKe-Compact-2019.docx` (thời điểm đăng trên LMS: `26/11/2026, 10:38 AM`, SHA-256 bản `.docx` gốc: `6ab4347605f60eebe392b453e90104ea9eb5522f3977758944e84aff338d944b`).
- File PDF trong thư mục này được export trực tiếp từ bản `.docx` gốc bằng LibreOffice để xem và đối chiếu thuận tiện trên Git.

## Các mục trong biểu mẫu Design Report

1. **Bảng đánh giá thành viên:** MSSV, Họ Tên, `% đóng góp (tối đa 100%)`, Chữ ký.
2. **Mô hình quan niệm:** Trình bày sơ đồ thể hiện các thực thể ngữ nghĩa trong phần mềm (có thể dùng mô hình EER tạo bởi MySQL Workbench hoặc Power Designer).
3. **Thiết kế kiến trúc:**
   - Hình vẽ cây phân rã hệ thống theo chiều dọc để thể hiện các thành phần của hệ thống.
   - Trình bày các điểm đặc biệt trong kiến trúc (Design Pattern, mô hình Client-Server/Tier/MVC..., cơ chế plug-in nếu có).
4. **Thiết kế dữ liệu:**
   - `4.1` **Sơ đồ dữ liệu:** Xác định các thành phần dữ liệu cần lưu trữ và mối quan hệ giữa chúng.
   - `4.2` **Đặc tả dữ liệu:** Mô tả các bảng CSDL (tên thuộc tính, ràng buộc kiểu dữ liệu và giá trị, ràng buộc khóa, diễn giải thuộc tính) hoặc cấu trúc XML/file lưu trữ kèm ví dụ nếu dùng file.

> **Lưu ý đối chiếu mẫu:** Phần dẫn nhập trang 1 của biểu mẫu có liệt kê thêm *"Thiết kế giao diện người dùng"* (kèm chữ mẫu cũ *"DataGridView"*), nhưng mục lục và các đề mục chính của bản Compact chỉ gồm 4 mục `1`–`4` nêu trên. Prototype giao diện của HireUS Tools hiện có tại [Requirements_Analysis.md](../../PA02/Submission/Requirements_Analysis.md).
