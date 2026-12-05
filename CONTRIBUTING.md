# Hướng dẫn làm việc nhóm (Git workflow & quy ước)

> Các quy ước thao tác Git, commit, review và DoD dưới đây là **bản đề xuất cho dự án Website đặt lịch và bán gói liệu trình cho spa tích hợp chatbot AI**. Theo **WBS Excel 1.1.1.5**, **TV5 – Nguyễn Văn Thái** phụ trách Definition of Done, quy ước nhánh và commit; TV1 điều phối việc chốt và áp dụng trong nhóm; **TV3 – Đỗ Đặng Lâm Vương (Tech Lead)** phối hợp TV5 thống nhất quy ước kỹ thuật.

Đọc [README.md](README.md) để nắm phạm vi, thành viên, Sprint và các mốc. Mã WBS trong file này theo **Excel**; nếu trích Word phải ghi rõ nguồn do hai tài liệu đánh mã khác nhau.

## 1. Mô hình nhánh

```text
main     ← bản đã review/demo/release; PM quản lý merge và tag
 └─ develop   ← nhánh tích hợp; merge qua Pull Request
      ├─ feature/<module>-<mo-ta>   ví dụ: feature/auth-login-api
      ├─ fix/<module>-<mo-ta>       ví dụ: fix/appointments-prevent-overlap
      ├─ docs/<mo-ta>              ví dụ: docs/update-booking-rules
      └─ chore/<mo-ta>             ví dụ: chore/setup-environment
```

- Tên nhánh chữ thường, dùng dấu gạch nối, không dấu.
- Module: auth, catalog, time-slots, appointments, reminders, orders, payments, treatment-sessions, admin, reports, faq, ai-chat.
- Không push code trực tiếp lên main/develop. Tên nhánh trên là quy ước; cần thiết lập nhánh và bảo vệ nhánh tương ứng trên GitHub.
- Cuối Sprint/tại mốc demo, PM quản lý PR từ develop vào main và gắn tag khi bản demo đạt điều kiện. Tag đề xuất ở README không xác nhận đã có release.
- Xóa nhánh công việc sau khi PR được merge.

## 2. Quy trình làm một task

1. Nhận task Jira, kiểm tra **Jira key, mã WBS Excel, YC/PF liên quan, người phụ trách và tiêu chí chấp nhận**. Ví dụ API đặt/hủy: WBS 1.7.3.2, YC03.
2. Đồng bộ nhánh tích hợp:

   ```bash
   git checkout develop
   git pull origin develop
   ```

3. Tạo nhánh công việc:

   ```bash
   git checkout -b feature/appointments-booking-api
   ```

4. Code/viết tài liệu đúng phạm vi task; commit nhỏ, thường xuyên. Kiểm tra tác động đến API, dữ liệu và module liên quan.
5. Đồng bộ develop trước PR, xử lý conflict trên nhánh công việc; không ghi đè thay đổi của thành viên khác.
6. Chạy build/test có sẵn và kiểm tra thủ công phù hợp. Nếu chưa có ứng dụng hoặc công cụ kiểm thử, ghi rõ phần chưa chạy được và lý do.
7. Push nhánh, mở **Pull Request vào develop**, mô tả vấn đề, thay đổi, WBS/Jira, tác động API/CSDL và kết quả kiểm tra. Repo chưa có PR template; ghi trực tiếp các nội dung này trong PR.
8. Reviewer phản hồi mục tiêu trong **24 giờ làm việc**; sửa theo góp ý. Khi đủ review và DoD, người có quyền merge dùng **Squash and merge**; PR release vào main do PM quản lý.
9. Cập nhật Jira sang Done khi đáp ứng DoD, ghi giờ thực tế, liên kết PR và bằng chứng kiểm thử.

Các lệnh trên áp dụng khi nhóm đã tạo develop; không tự coi tên nhánh trong tài liệu là nhánh đã tồn tại trên remote.

## 3. Quy ước commit (Conventional Commits)

```text
<type>(<module>): <mo ta ngan, the menh lenh>

feat(auth): them dang nhap JWT va phan quyen
fix(appointments): ngan dat trung khung gio
feat(orders): tao don mua goi lieu trinh
test(payments): kiem tra ket qua thanh toan mo phong
docs(faq): cap nhat chinh sach huy lich
```

Type: feat, fix, docs, test, refactor, style, chore. Mô tả ngắn bằng tiếng Việt không dấu; tên module theo danh sách ở mục 1. PR phải chứa Jira key và mã WBS, không tự đặt key Jira giả thành task đã có.

## 4. Review PR

| Phần thay đổi | Reviewer đề xuất |
|---|---|
| backend/, database/ | TV2 review chuyên môn; nếu TV2 là tác giả thì TV3 hoặc TV4 review; TV3 tham gia khi đổi kiến trúc/hợp đồng API |
| frontend/, UI/UX | TV3 (Tech Lead, Frontend/UI/UX); TV4 hoặc TV2 review nếu TV3 là tác giả |
| Chatbot/RAG, prompt, tích hợp LLM | TV4 và TV2 theo chuyên môn; TV3 tham gia khi đổi kiến trúc hoặc tích hợp FE/BE; người viết không tự approve |
| FAQ, giá, chính sách, nội dung chatbot | TV1 kiểm tra nghiệp vụ, phối hợp đại diện Spa khi cần |
| Test case, dữ liệu thử, báo cáo chất lượng | TV5 và người phụ trách phân hệ |
| docs/ | Người phụ trách nội dung theo bảng phân công trong README |
| Kiến trúc, công nghệ, quy ước code, thay đổi liên phân hệ | TV3 (Tech Lead) phối hợp TV2/TV4; nếu TV3 là tác giả thì TV2 hoặc TV4 review độc lập |
| Kế hoạch, Baseline, thay đổi phạm vi | TV1 điều phối; TV3 đánh giá tác động kỹ thuật; các bên có thẩm quyền duyệt theo CCB |

- Mỗi PR cần ít nhất **một người khác tác giả approve**; thay đổi nhiều lĩnh vực cần người có chuyên môn tương ứng review.
- Không tự approve PR của mình; nếu reviewer chính là tác giả thì dùng người thay thế.
- TV3 điều phối review và xử lý vướng mắc kỹ thuật liên phân hệ; reviewer chuyên môn vẫn chịu trách nhiệm phần mình. TV3 không tự approve PR và không thay thế thẩm quyền duyệt phạm vi/Baseline của PM/CCB.
- Review tập trung vào tính đúng nghiệp vụ, quyền truy cập, tính nhất quán dữ liệu, khả năng kiểm thử và phạm vi WBS.
- Repo hiện chưa có CODEOWNERS; chọn reviewer theo bảng trên cho đến khi nhóm bổ sung cấu hình.

## 5. Definition of Done (đề xuất)

Một task chỉ "xong" khi:

- [ ] Chạy đúng ở local, đạt tiêu chí chấp nhận của task.
- [ ] Có validation ở FE/BE, xử lý lỗi thân thiện, không lộ stack trace.
- [ ] Giao diện tiếng Việt, responsive desktop/mobile (PF03).
- [ ] Không lộ mật khẩu/token/key; phân quyền khách hàng, nhân viên spa, quản trị (PF02).
- [ ] Đúng nghiệp vụ liên quan: không trùng lịch, số buổi không âm, trạng thái đơn/thanh toán mô phỏng nhất quán.
- [ ] Đã cập nhật Swagger/docs nếu đổi API; có test case và kết quả kiểm thử TV5.
- [ ] PR được approve, merge vào `develop`; cập nhật Jira và giờ thực tế.

## 6. Quy ước code

- **Frontend**: component `PascalCase.tsx`, hook `useXxx.ts`; phân hệ trong `src/features/<module>/`, gọi API qua `services/`.
- **Backend**: phân hệ trong `src/modules/<module>/`, tách routes/controller/service/validation; controller mỏng, nghiệp vụ ở service, xử lý lỗi tập trung.
- **API**: prefix `/api/<module>`, JSON `{ success, data, message }`; tên tài nguyên số nhiều, ví dụ `/api/appointments`; kiểm tra quyền ở backend.
- **Database**: MySQL, schema theo ERD; không sửa DB chung trực tiếp, tạo migration trong `database/migrations/` và nhờ TV2 review.
- **Chatbot/AI**: chỉ gọi Gemini từ backend; client ở `backend/src/services/llm/`, prompt ở `backend/src/modules/ai-chat/prompts/`. Dùng FAQ đã duyệt, không bịa giá/chính sách, từ chối tư vấn y khoa; đổi prompt qua PR.
- **Kỹ thuật**: TV3 (Tech Lead) thống nhất kiến trúc, công nghệ và quy ước code cùng TV2/TV4.

## 7. Thay đổi phạm vi (CCB)

Sau mốc **M2 (23/11/2026)**, thêm/bớt/đổi tính năng phải: (1) báo TV1 → (2) PM ghi Change Request trong `docs/01-project-management/`, TV3 phối hợp đánh giá kỹ thuật → (3) CCB gồm PM/BA, đại diện Spa/giảng viên và nhà tài trợ duyệt → (4) cập nhật WBS/Backlog và kế hoạch liên quan. Không tự làm thêm ngoài WBS.

## 8. Họp & báo cáo

- Mỗi Sprint: Planning đầu tuần, Review & Retrospective cuối tuần do TV1 chủ trì; TV3 lưu biên bản tại `docs/meetings/`, tên `YYYY-MM-DD_sprintN_planning.md`.
- TV3 (Tech Lead) điều phối vướng mắc kỹ thuật và tích hợp FE/BE cùng TV2/TV4.
- Cập nhật Jira hằng ngày (trạng thái, giờ thực tế, trở ngại) để PM theo dõi tiến độ/EVM; task chậm hoặc vướng phải báo trong ngày.
- Sprint 7 làm và Review ngày **31/12/2026** thay ngày nghỉ **01/01/2027**.
