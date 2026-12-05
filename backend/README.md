# Backend – Mộc An Spa API

**Phụ trách:** TV2 Nguyễn Tiến Thịnh phụ trách chuyên môn backend/CSDL; TV4 Trần Nhựt Tiến phụ trách AI, nhắc lịch, báo cáo và hỗ trợ tích hợp. TV3 Đỗ Đặng Lâm Vương (Tech Lead) điều phối kỹ thuật chung, phối hợp thống nhất kiến trúc/hợp đồng API và review thay đổi liên phân hệ.

Node.js + MySQL theo WBS Excel 1.1.3.3. Framework/thư viện cần chốt ở 1.3.3.5. Chưa có mã nguồn, package.json hoặc lệnh chạy/test.

## Cấu trúc dự kiến

- src/config/: biến môi trường, kết nối MySQL, dịch vụ ngoài.
- src/middlewares/: JWT, phân quyền ba vai trò, validation, rate limit, xử lý lỗi.
- src/modules/: [phân hệ và WBS](src/modules/README.md), tách HTTP, nghiệp vụ, truy cập dữ liệu.
- src/routes/: tập hợp route /api/*.
- src/services/llm/: client LLM, timeout, giới hạn chi tiêu; chưa chọn nhà cung cấp.
- src/utils/, tests/: tiện ích, unit/integration test.

## Quy ước dự kiến

Giữ prefix `/api/<module>`, JSON `{ success, data, message }` của khung hiện có. JWT qua Authorization: Bearer <JWT>. Ba vai trò nghiệp vụ: khách hàng, nhân viên spa, quản trị; giá trị role trong code cần chốt ở ERD/API. Kiểm tra quyền theo thao tác và quyền sở hữu dữ liệu.

Swagger tại docs/03-design/api/ (Excel 1.3.3.4, 1.5.3.6). Khi triển khai: chống trùng lịch đồng thời, số buổi không âm, trạng thái đơn/thanh toán mô phỏng nhất quán. Chatbot dùng FAQ/RAG, log/cache, bật/tắt khi lỗi, giới hạn chi tiêu, chuyển liên hệ nhân viên.

Copy .env.example thành .env khi có ứng dụng; không commit bí mật. Biến tích hợp là đề xuất cấu hình, cần nối với code sau khi chốt công nghệ.
