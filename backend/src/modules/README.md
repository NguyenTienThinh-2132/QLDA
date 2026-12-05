# Modules backend Mộc An Spa

Đây là khung thư mục, chưa có mã thực thi. Tách routes/controller/service/validation/truy cập dữ liệu khi triển khai. Mã WBS dưới đây theo **Excel**, YC theo mục 7 của Word.

| Module | Trách nhiệm | YC | Sprint | WBS Excel | Phụ trách |
|---|---|---|---|---|---|
| auth | Tài khoản, JWT, quên mật khẩu, ba vai trò | YC01 | S3 | 1.5.3.2, 1.5.3.3 | TV2 |
| catalog | Danh mục, tìm kiếm/lọc, quản trị dịch vụ/gói | YC02, YC06 | S3, S5 | 1.5.3.4, 1.10.3.7 | TV4 |
| time-slots | Khung giờ, tài nguyên, giờ trống | YC03 | S4 | 1.7.2.3, 1.7.3.1 | TV2 |
| appointments | Đặt/hủy, chống trùng, lịch sử, quản trị lịch | YC03, YC06, YC10 | S4, S7 | 1.7.3.2, 1.7.4.2, 1.14.2.1 | TV2; TV3 làm UI lịch sử |
| reminders | Email/SMS thử nghiệm, xác nhận email, log gửi | YC04 | S4 | 1.7.3.3, 1.7.3.5, 1.7.3.6 | TV4 |
| orders | Mua gói, đơn hàng, lịch sử, trạng thái | YC05, YC06, YC10 | S5, S7 | 1.10.3.1, 1.10.3.3, 1.14.2.2 | TV2 |
| payments | Thanh toán mô phỏng, kết quả, email xác nhận | YC05 | S5 | 1.10.3.4, 1.10.3.5 | TV2/TV4 |
| treatment-sessions | Số buổi đã dùng/còn lại, xác nhận hoàn tất | YC09 | S5, S7 | 1.10.3.8, 1.14.2.2 | TV4/TV2 |
| admin | Quản lý tài khoản, phối hợp quản trị phân hệ | YC01, YC06 | S3–S7 | 1.5.3.5, 1.10.3.7, 1.14.2.1, 1.14.2.2 | TV4/TV2 |
| reports | Thống kê lịch, đơn, giá trị đơn theo thời gian | YC07 | S7 | 1.14.3.1 | TV4 |
| faq | Thêm/sửa/ẩn FAQ cho Spa, nguồn RAG | YC08 | S6 | 1.12.2.2.3 | TV2; TV1 chuẩn hóa nội dung |
| ai-chat | LLM/RAG, log/cache, giới hạn chi tiêu, chuyển nhân viên | YC08 | S6 | 1.12.2.1, 1.12.2.2, 1.12.2.3 | TV4/TV2; TV3 UI |

Không lặp nghiệp vụ trong admin: dùng service của phân hệ tương ứng. Theo dõi buổi liệu trình dựa trên trạng thái đơn và lịch hẹn đã xác nhận.
