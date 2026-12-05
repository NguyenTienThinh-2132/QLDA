# Quản lý dự án Mộc An Spa

**PM/BA kiêm Scrum Master:** TV1 Phạm Văn Dương.

- [KeHoach_WBS_MocAnSpa_ChatBotAI.docx](KeHoach_WBS_MocAnSpa_ChatBotAI.docx): phạm vi, trách nhiệm, WBS, mốc, YC/PF.
- [WBS_MocAnSpa_ChatBotAI.xlsx](WBS_MocAnSpa_ChatBotAI.xlsx): lịch/phụ thuộc, tài nguyên, chi phí/PV, mốc; nguồn mã WBS cho README trong repo.

## Khác biệt giữa hai nguồn

Word dùng Sprint 1.1–1.8 và quản lý xuyên suốt 1.9, có 6 mốc M1–M6. Excel phân bổ quản lý vào từng Sprint, xen 9 mốc ở cấp 2; nhánh Sprint là 1.1, 1.3, 1.5, 1.7, 1.10, 1.12, 1.14, 1.16.

| Nội dung | WBS Word | WBS Excel |
|---|---|---|
| Đặc tả yêu cầu | 1.2.1 | 1.3.2 |
| Thiết kế hệ thống | 1.2.2 | 1.3.3 |
| Thiết kế giao diện | 1.2.3 | 1.3.4 |
| API tài khoản | 1.3.2.2 | 1.5.3.2 |
| API đặt/hủy | 1.4.3.2 | 1.7.3.2 |
| API mua gói | 1.5.2.3 | 1.10.3.3 |
| Chatbot AI | 1.6.1 | 1.12.2 |
| Quản trị lịch/đơn | 1.7.1 | 1.14.2 |
| Báo cáo thống kê | 1.7.2 | 1.14.3 |
| Phát hành | 1.8.1 | 1.16.2 |
| Bàn giao | 1.8.2 | 1.16.3 |

Giờ nhánh Sprint trong bảng WBS Word chưa gồm quản lý xuyên suốt. Tải Sprint dùng Excel: **120/80/120/80/120/80/120/80 giờ**, tổng **800 giờ**. Hai file nguồn giữ nguyên. Quy ước repo không thay thế việc PM chốt baseline và đồng bộ Jira/MS Project; trích mã phải ghi nguồn, không trộn hai hệ mã.

## Ngân sách và kiểm soát

- Nhân công 73.000.000đ + cố định 14.050.000đ = **BAC 87.050.000đ**.
- Dự phòng 10% BAC: 8.705.000đ; tổng ngân sách **95.755.000đ**.
- PV cuối S1–S8 (VNĐ): 12.700.000; 20.250.000; 32.650.000; 40.200.000; 51.400.000; 60.950.000; 74.700.000; 87.050.000.
- M2 **23/11/2026**: duyệt kế hoạch cơ sở, lưu Baseline. Thay đổi phạm vi cần PM/BA, đại diện Spa/giảng viên và nhà tài trợ duyệt, ghi Change Request rồi cập nhật WBS/backlog.
- Xem [README gốc](../../README.md) về Sprint/mốc/thành viên; không suy ra trạng thái thực tế từ ngày kế hoạch hoặc dòng trạng thái mẫu Excel.
