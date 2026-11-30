---
title: "Thông báo PA04: Tài liệu Kiểm thử (Test Report)"
course: "Nhập môn Công nghệ Phần mềm (Introduction to Software Engineering)"
phase: "PA04"
opened: "26/11/2026 00:00"
deadline_title: "12/12/2026"
deadline_lms: "13/12/2026 00:00"
status: "Đã giao đề, chưa nộp"
---

# THÔNG BÁO PA04 — TÀI LIỆU KIỂM THỬ

| Thông tin | Chi tiết theo LMS |
| --- | --- |
| **Đợt nộp** | `PA04` — Tài liệu kiểm thử (`Test Report`) |
| **Mở nộp** | Thứ Năm, `26/11/2026`, `12:00 AM` (`00:00`) |
| **Hạn chót trên tiêu đề** | `12/12/2026` |
| **Hạn đóng trên LMS** | Chủ Nhật, `13/12/2026`, `12:00 AM` (`00:00`) |
| **Định dạng nộp** | `01` file `.md` và `01` file `.html` visualize từ `.md` |
| **Quy định nộp** | Mỗi nhóm chỉ `01` thành viên đại diện nộp |
| **Biểu mẫu đính kèm** | [Template#3-KiemThu-Compact.pdf](./Template%233-KiemThu-Compact.pdf) (export từ `Template#3-KiemThu-Compact.docx`) |

## Ảnh chụp thông báo gốc trên LMS

![Thông báo PA04 trên LMS](./PA04_LMS_Announcement.png)

## Quy định và nguồn gốc biểu mẫu

- Nhóm sinh viên thực hiện tài liệu `Test Report`, tham khảo biểu mẫu đính kèm để lấy các mục cần thực hiện.
- File gốc tải từ LMS ngày `30/11/2026`: `Template#3-KiemThu-Compact.docx` (thời điểm đăng trên LMS: `26/11/2026, 10:39 AM`, SHA-256 bản `.docx` gốc: `14de21f4ade580fe248b4530c35a1420843905f34a2714f0f3d52bfb028edf47`).
- File PDF trong thư mục này được export trực tiếp từ bản `.docx` gốc bằng LibreOffice để xem và đối chiếu thuận tiện trên Git.

## Các mục trong biểu mẫu Test Report

1. **Bảng đánh giá thành viên:** MSSV, Họ Tên, `% đóng góp (tối đa 100%)`, Chữ ký.
2. **Test case:**
   - `2.1` **Danh sách các test case:** Bảng gồm `STT | Tên test case | Đối tượng test | Ý nghĩa`.
   - `2.2` **Đặc tả các test case:** Chọn và trình bày đặc tả **9–10 test case quan trọng nhất** theo bảng:
     - `Test case`
     - `Related Use case`
     - `Context` (ngữ cảnh thực hiện test case)
     - `Input Data` (dữ liệu đầu vào)
     - `Expected Output` (kết quả mong muốn)
     - `Test steps` (các bước thực hiện)
     - `Actual Output`
     - `Result` (`Passed / Failed`)

> **Lưu ý đối chiếu mẫu:** Phần dẫn nhập trang 1 của biểu mẫu có nhắc *"Kế hoạch kiểm thử (Test plan)"* (kèm chữ mẫu cũ *"DataGridView"*), nhưng mục lục và các đề mục chính của bản Compact chỉ gồm mục `1` và `2` nêu trên. Bảng mẫu `Test case 1` có đủ `Actual Output` và `Result`, trong khi bảng `Test case 2` trong file gốc dừng ở hàng `Test steps`.
