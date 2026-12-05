# Frontend – Mộc An Spa Web

**Phụ trách:** TV3 Đỗ Đặng Lâm Vương – **Tech Lead kiêm Frontend + UI/UX**; điều phối kỹ thuật, review, quy ước code và tích hợp FE/BE cùng TV2/TV4. TV4 hỗ trợ quản trị tài khoản, tích hợp API.

Giữ định hướng React + TypeScript từ khung hiện có. TV4 phụ trách khung/chốt công nghệ theo WBS Excel 1.3.3.5, phối hợp TV3 (Tech Lead) và TV2; chưa có package.json, ứng dụng hay thư viện UI đã cài.

## Cấu trúc dự kiến

- src/features/: auth, catalog, time-slots, appointments, reminders, orders, payments, treatment-sessions, admin, reports, faq, ai-chat.
- components/, layouts/, assets/: thành phần chung và tài nguyên trong src/.
- pages/, routes/: trang, định tuyến theo khách hàng / nhân viên spa / quản trị.
- services/: API client; context/, hooks/, types/, utils/: phần dùng chung.

| Sprint | Màn hình | WBS Excel |
|---|---|---|
| S3 | Tài khoản/hồ sơ, trang chủ, danh mục/chi tiết/bộ lọc, quản trị tài khoản | 1.5.4.1–1.5.4.4 |
| S4 | Chọn dịch vụ/ngày/giờ, đặt/hủy, lịch sử lịch hẹn | 1.7.4.1, 1.7.4.2 |
| S5 | Mua gói, thanh toán mô phỏng, đơn/số buổi, quản trị dịch vụ/gói | 1.10.4.1–1.10.4.3 |
| S6 | Chatbot FAQ/RAG, hướng dẫn sang luồng đặt lịch | 1.12.2.3.1, 1.12.2.3.2 |
| S7 | Quản lý lịch/đơn cho nhân viên, báo cáo theo thời gian | 1.14.2.3, 1.14.2.4, 1.14.3.2 |

Giao diện tiếng Việt, responsive (PF03), theo [thiết kế UI/UX](../docs/03-design/ui-ux/README.md). Hiển thị loading/lỗi rõ ràng; backend vẫn kiểm tra quyền. Không đặt khóa LLM/Email/SMS ở frontend. Copy .env.example khi triển khai.
