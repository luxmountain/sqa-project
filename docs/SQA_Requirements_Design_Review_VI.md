# Đánh giá SQA: Đặc tả Yêu cầu & Thiết kế - Chức năng Quản trị viên

---

## KẾ HOẠCH

| Mục                        | Chi tiết                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tên dự án**              | Cổng thông tin Khoa CNTT - PTIT                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Tài liệu được đánh giá** | Đặc tả yêu cầu (SRS) & Thiết kế                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Phạm vi đánh giá**       | 14 chức năng quản trị viên: (1) Xem thống kê hệ thống, (2) Quản lý sinh viên, (3) Quản lý giảng viên, (4) Quản lý doanh nghiệp, (5) Quản lý tin tức & sự kiện, (6) Quản lý tài liệu, (7) Quản lý bộ môn, (8) Quản lý chương trình đào tạo, (9) Quản lý tuyển sinh, (10) Quản lý nghiên cứu khoa học, (11) Quản lý hợp tác đối ngoại, (12) Quản lý tuyển dụng, (13) Quản lý doanh nghiệp thực tập, (14) Quản lý giảng viên hướng dẫn, (15) Duyệt đơn đăng ký thực tập, (16) Xem kết quả đăng ký thực tập |
| **Người đánh giá**         | SQA Team                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Ngày đánh giá**          | 2026-02-25                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

---

## MÔ TẢ CHỨC NĂNG QUẢN TRỊ VIÊN

### 1. Xem và theo dõi các thống kê của hệ thống

| Mã      | Mô tả yêu cầu                                                                                       |
| ------- | --------------------------------------------------------------------------------------------------- |
| ADM-001 | Admin có thể xem dashboard với các chỉ số thống kê tổng quan về sinh viên, giảng viên, doanh nghiệp |
| ADM-002 | Dashboard hiển thị số lượng đơn đăng ký thực tập đang chờ duyệt (pending preferences)               |
| ADM-003 | Dashboard hiển thị số lượng tin tức, sự kiện, vị trí tuyển dụng đang hoạt động                      |
| ADM-004 | Giao diện responsive trên các thiết bị (desktop, tablet, mobile)                                    |

### 2. Quản lý thông tin sinh viên (Thêm mới, Sửa, Xóa)

| Mã      | Mô tả yêu cầu                                                                                      |
| ------- | -------------------------------------------------------------------------------------------------- |
| ADM-005 | Admin có thể xem danh sách sinh viên với tìm kiếm theo mã SV, tên, email                           |
| ADM-006 | Admin có thể thêm mới sinh viên với các trường: mã SV, họ tên, email, ngày sinh, chuyên ngành, GPA |
| ADM-007 | Admin có thể sửa thông tin sinh viên hiện có                                                       |
| ADM-008 | Admin có thể xóa sinh viên (có dialog xác nhận)                                                    |
| ADM-009 | Admin có thể import sinh viên hàng loạt từ file Excel với validation                               |
| ADM-010 | Hệ thống kiểm tra trùng lặp mã sinh viên (student_code) khi thêm mới                               |

### 3. Quản lý thông tin giảng viên (Thêm mới, Sửa, Xóa)

| Mã      | Mô tả yêu cầu                                                                                           |
| ------- | ------------------------------------------------------------------------------------------------------- |
| ADM-011 | Admin có thể xem danh sách giảng viên với tìm kiếm theo tên, email, chuyên môn                          |
| ADM-012 | Admin có thể thêm mới giảng viên với các trường: họ tên, email, điện thoại, học vị, học hàm, chuyên môn |
| ADM-013 | Admin có thể sửa thông tin giảng viên hiện có                                                           |
| ADM-014 | Admin có thể xóa giảng viên (có dialog xác nhận)                                                        |
| ADM-015 | Hệ thống kiểm tra trùng lặp số điện thoại khi thêm/sửa giảng viên                                       |

### 4. Quản lý thông tin doanh nghiệp (Thêm mới, Sửa, Xóa)

| Mã      | Mô tả yêu cầu                                                                      |
| ------- | ---------------------------------------------------------------------------------- |
| ADM-016 | Admin có thể xem danh sách doanh nghiệp với tìm kiếm theo tên, ngành nghề          |
| ADM-017 | Admin có thể thêm mới doanh nghiệp với: tên, mô tả, logo, ngành nghề, ngày hợp tác |
| ADM-018 | Admin có thể sửa thông tin doanh nghiệp hiện có                                    |
| ADM-019 | Admin có thể xóa doanh nghiệp (có dialog xác nhận)                                 |

### 5. Quản lý tin tức và sự kiện của Khoa

| Mã      | Mô tả yêu cầu                                                                  |
| ------- | ------------------------------------------------------------------------------ |
| ADM-020 | Admin có thể CRUD tin tức với: tiêu đề, tóm tắt, nội dung, hình ảnh, ngày đăng |
| ADM-021 | Admin có thể CRUD sự kiện với: tiêu đề, mô tả, ngày, giờ, địa điểm, hình ảnh   |
| ADM-022 | Tin tức/sự kiện hỗ trợ trường nullable cho ngày đăng, tóm tắt, hình ảnh        |
| ADM-023 | Sự kiện có định dạng thời gian riêng (event_date + event_time)                 |

### 6. Quản lý tài liệu của Khoa

| Mã      | Mô tả yêu cầu                                                          |
| ------- | ---------------------------------------------------------------------- |
| ADM-024 | Admin có thể CRUD tài liệu với: tiêu đề, danh mục, URL tài liệu, mô tả |
| ADM-025 | Tài liệu được phân loại theo danh mục (category) để dễ tìm kiếm        |
| ADM-026 | Hệ thống hỗ trợ tìm kiếm tài liệu theo tiêu đề và danh mục             |

### 7. Quản lý các bộ môn trực thuộc Khoa

| Mã      | Mô tả yêu cầu                                                  |
| ------- | -------------------------------------------------------------- |
| ADM-027 | Admin có thể CRUD bộ môn với: tên bộ môn, mô tả, trưởng bộ môn |
| ADM-028 | Bộ môn có quan hệ với giảng viên (nhiều GV thuộc một bộ môn)   |
| ADM-029 | Hệ thống xử lý ràng buộc khóa ngoại khi xóa bộ môn             |

### 8. Quản lý chương trình đào tạo của các ngành trong Khoa

| Mã      | Mô tả yêu cầu                                                                             |
| ------- | ----------------------------------------------------------------------------------------- |
| ADM-030 | Admin có thể CRUD chuyên ngành (majors) với: mã ngành, tên ngành, mô tả, chương trình học |
| ADM-031 | Chương trình đào tạo hiển thị thông tin chi tiết về curriculum                            |
| ADM-032 | Sinh viên được liên kết với chuyên ngành qua major_id                                     |

### 9. Quản lý thông tin tuyển sinh

| Mã      | Mô tả yêu cầu                                                                           |
| ------- | --------------------------------------------------------------------------------------- |
| ADM-033 | Admin có thể CRUD thông tin tuyển sinh với: năm tuyển sinh, mô tả, hình ảnh, điểm chuẩn |
| ADM-034 | Hệ thống hỗ trợ tìm kiếm theo năm tuyển sinh và mô tả                                   |
| ADM-035 | Thông tin tuyển sinh có thể được phân loại theo các phương thức xét tuyển               |

### 10. Quản lý dự án nghiên cứu khoa học

| Mã      | Mô tả yêu cầu                                                                                       |
| ------- | --------------------------------------------------------------------------------------------------- |
| ADM-036 | Admin có thể CRUD dự án nghiên cứu với: tiêu đề, chủ nhiệm đề tài, đồng tác giả, thời kỳ nghiên cứu |
| ADM-037 | Hệ thống hỗ trợ tìm kiếm theo tiêu đề, chủ nhiệm đề tài, đồng tác giả                               |
| ADM-038 | Trường thời kỳ nghiên cứu cần validation định dạng (VD: 2024-2025)                                  |

### 11. Quản lý thông tin hợp tác đối ngoại

| Mã      | Mô tả yêu cầu                                                               |
| ------- | --------------------------------------------------------------------------- |
| ADM-039 | Admin có thể quản lý thông tin hợp tác với các đối tác trong và ngoài nước  |
| ADM-040 | Thông tin hợp tác bao gồm: tên đối tác, lĩnh vực hợp tác, thời gian hợp tác |
| ADM-041 | Hệ thống hiển thị thông tin hợp tác trên trang công khai                    |

### 12. Quản lý thông tin tuyển dụng của doanh nghiệp và Khoa

| Mã      | Mô tả yêu cầu                                                                                    |
| ------- | ------------------------------------------------------------------------------------------------ |
| ADM-042 | Admin có thể CRUD tin tuyển dụng với: tiêu đề, công ty, mô tả, yêu cầu, link ứng tuyển, deadline |
| ADM-043 | Tuyển dụng được phân loại theo nguồn: faculty (Khoa) hoặc enterprise (Doanh nghiệp)              |
| ADM-044 | Hệ thống hỗ trợ tìm kiếm theo tiêu đề, công ty, địa điểm                                         |
| ADM-045 | Link ứng tuyển có validation định dạng URL                                                       |

### 13. Quản lý doanh nghiệp thực tập

| Mã      | Mô tả yêu cầu                                                                        |
| ------- | ------------------------------------------------------------------------------------ |
| ADM-046 | Admin có thể CRUD doanh nghiệp tiếp nhận thực tập với: tên, mô tả, địa chỉ, số slots |
| ADM-047 | Doanh nghiệp thực tập được liên kết với các đợt thực tập (periods)                   |
| ADM-048 | Quản lý số lượng slots (vị trí) mà doanh nghiệp có thể tiếp nhận trong mỗi đợt       |
| ADM-049 | Hệ thống hiển thị danh sách doanh nghiệp có sẵn cho sinh viên đăng ký                |

### 14. Quản lý giảng viên hướng dẫn

| Mã      | Mô tả yêu cầu                                                      |
| ------- | ------------------------------------------------------------------ |
| ADM-050 | Admin có thể gán giảng viên hướng dẫn cho các đợt thực tập         |
| ADM-051 | Mỗi giảng viên hướng dẫn có thể được phân công cho nhiều sinh viên |
| ADM-052 | Hệ thống theo dõi số lượng sinh viên mà mỗi GV đang hướng dẫn      |

### 15. Duyệt đơn đăng ký thực tập doanh nghiệp

| Mã      | Mô tả yêu cầu                                                              |
| ------- | -------------------------------------------------------------------------- |
| ADM-053 | Admin có thể xem danh sách đơn đăng ký thực tập đang chờ duyệt             |
| ADM-054 | Admin có thể duyệt (approve) hoặc từ chối (reject) từng đơn đăng ký        |
| ADM-055 | Hệ thống có dialog xác nhận trước khi thực hiện thao tác duyệt/từ chối     |
| ADM-056 | Admin có thể lọc đơn theo trạng thái: tất cả, có ghi chú, không có ghi chú |
| ADM-057 | Admin có thể tìm kiếm đơn theo mã sinh viên hoặc tên sinh viên             |
| ADM-058 | Hệ thống gửi thông báo (notification popup) sau khi duyệt thành công       |

### 16. Xem kết quả đăng ký thực tập

| Mã      | Mô tả yêu cầu                                                                         |
| ------- | ------------------------------------------------------------------------------------- |
| ADM-059 | Admin có thể xem kết quả đăng ký thực tập của sinh viên                               |
| ADM-060 | Kết quả hiển thị: sinh viên, doanh nghiệp được phân, giảng viên hướng dẫn, trạng thái |
| ADM-061 | Admin có thể lọc kết quả theo đợt thực tập (period)                                   |
| ADM-062 | Dashboard hiển thị tổng quan số lượng đơn đã xử lý                                    |

---

## BẢNG TÓM TẮT

| Chỉ số        | Số lượng | Định nghĩa                               |
| ------------- | -------- | ---------------------------------------- |
| Số lượng Pass | 42       | Đạt chuẩn, UI ổn định.                   |
| Số lượng Fail | 14       | Tìm thấy ít nhất một lỗi hoặc thiếu sót. |
| Số lượng N/A  | 6        | Không áp dụng.                           |
| Số lượng lỗi  | 18       | Tổng số lỗi thực tế được xác định.       |

---

## BẢNG CÂU HỎI KIỂM TRA CHI TIẾT THEO CHỨC NĂNG

### 1. Xem và theo dõi các thống kê của hệ thống

| STT | Câu hỏi kiểm tra                                                 | Kết quả | Ghi chú                                                                                            |
| --- | ---------------------------------------------------------------- | ------- | -------------------------------------------------------------------------------------------------- |
| 1.1 | Dashboard có hiển thị đầy đủ các metrics quan trọng không?       | Pass    | Hiển thị: pending preferences, students, lecturers, enterprises, majors, news, events, recruitment |
| 1.2 | API endpoint dashboard có được bảo vệ bằng authentication không? | Pass    | `dashboardRoutes` sử dụng authGuard middleware                                                     |
| 1.3 | Data fetching có xử lý loading state đúng cách không?            | Pass    | Có kiểm tra `!stats` để hiển thị loading message                                                   |
| 1.4 | Error handling có được implement không?                          | Pass    | Có catch error và hiển thị error message                                                           |
| 1.5 | UI Dashboard có responsive trên mobile không?                    | Pass    | Sử dụng Tailwind grid classes `sm:grid-cols-2 lg:grid-cols-4`                                      |

### 2. Quản lý thông tin sinh viên (CRUD)

| STT | Câu hỏi kiểm tra                                             | Kết quả | Ghi chú                                                                                    |
| --- | ------------------------------------------------------------ | ------- | ------------------------------------------------------------------------------------------ |
| 2.1 | CRUD operations (Create/Read/Update/Delete) có đầy đủ không? | Pass    | Create, Read, Update, Delete được implement đầy đủ                                         |
| 2.2 | Input validation có đủ mạnh không?                           | Fail    | **Lỗi 1**: Password validation chỉ kiểm tra ở client, cần validate ở server với min length |
| 2.3 | GPA validation có đúng không?                                | Pass    | Có validate min=0, max=4, step=0.01                                                        |
| 2.4 | Import Excel có xử lý lỗi đúng cách không?                   | Pass    | Có `importStudentsFromExcel` với error handling                                            |
| 2.5 | Bulk delete có confirmation dialog không?                    | Pass    | Sử dụng ConfirmDialog component                                                            |
| 2.6 | Search functionality có hoạt động đúng không?                | Pass    | Có SearchBar với filteredItems                                                             |
| 2.7 | Pagination có được implement không?                          | Pass    | Sử dụng usePagination hook                                                                 |
| 2.8 | Date of birth handling có đúng timezone không?               | Fail    | **Lỗi 2**: Date conversion có thể bị lệch timezone khi parse ISO string với Z suffix       |

### 3. Quản lý thông tin giảng viên (CRUD)

| STT | Câu hỏi kiểm tra                                | Kết quả | Ghi chú                                        |
| --- | ----------------------------------------------- | ------- | ---------------------------------------------- |
| 3.1 | CRUD operations có đầy đủ không?                | Pass    | Sử dụng ResourceManager với config             |
| 3.2 | Email validation có đúng format không?          | Pass    | Input type="email"                             |
| 3.3 | Phone uniqueness có được validate không?        | Pass    | Có `uniqueFields: ['phone']` trong crudFactory |
| 3.4 | Academic degree/rank có dropdown options không? | Pass    | Có select options trong formFields             |
| 3.5 | Nullable fields có được xử lý đúng không?       | Pass    | `nullableFields: ['academic_rank']`            |

### 4. Quản lý thông tin doanh nghiệp (CRUD)

| STT | Câu hỏi kiểm tra                             | Kết quả | Ghi chú                                                 |
| --- | -------------------------------------------- | ------- | ------------------------------------------------------- |
| 4.1 | CRUD operations có đầy đủ không?             | Pass    | Sử dụng ResourceManager                                 |
| 4.2 | Logo URL có được validate đúng format không? | Fail    | **Lỗi 3**: Không có URL format validation cho logo_url  |
| 4.3 | Partnership date có format đúng không?       | Pass    | Type="date" trong formFields                            |
| 4.4 | Search có bao phủ đủ fields không?           | Pass    | `searchableFields: ['name', 'industry', 'description']` |

### 5. Quản lý tin tức và sự kiện

| STT | Câu hỏi kiểm tra                           | Kết quả | Ghi chú                                                           |
| --- | ------------------------------------------ | ------- | ----------------------------------------------------------------- |
| 5.1 | News CRUD có đầy đủ không?                 | Pass    | Full CRUD operations                                              |
| 5.2 | Event CRUD có đầy đủ không?                | Pass    | Full CRUD operations                                              |
| 5.3 | Published_at nullable handling đúng không? | Pass    | `nullableFields: ['published_at', 'summary', 'image_url']`        |
| 5.4 | Event time format có parse đúng không?     | Pass    | Xử lý substring(0, 5) để lấy HH:MM                                |
| 5.5 | Rich text editor cho content có không?     | Fail    | **Lỗi 4**: Chỉ dùng textarea đơn giản, không có rich text support |
| 5.6 | Image preview có không?                    | Fail    | **Lỗi 5**: Không có image preview trước khi submit                |
| 5.7 | Bộ lọc ngày cho tin tức/sự kiện có không?  | Fail    | **Lỗi 6**: Thiếu bộ lọc ngày cho tin tức và sự kiện               |
| 5.8 | Sắp xếp sự kiện có đúng thứ tự không?      | Fail    | **Lỗi 7**: Sự kiện mới hiển thị cuối thay vì đầu danh sách        |

### 6. Quản lý tài liệu của Khoa

| STT | Câu hỏi kiểm tra                            | Kết quả | Ghi chú                                                         |
| --- | ------------------------------------------- | ------- | --------------------------------------------------------------- |
| 6.1 | Student documents API có được expose không? | Pass    | `/api/student-documents` endpoint                               |
| 6.2 | Category search có hoạt động không?         | Pass    | `searchableFields: ['title', 'category']`                       |
| 6.3 | File upload handling có an toàn không?      | Fail    | **Lỗi 8**: Upload route cần validate file type và size giới hạn |
| 6.4 | Document access control có đúng không?      | N/A     | Cần thêm thông tin về access control requirements               |

### 7. Quản lý các bộ môn trực thuộc Khoa

| STT | Câu hỏi kiểm tra                                 | Kết quả | Ghi chú                                      |
| --- | ------------------------------------------------ | ------- | -------------------------------------------- |
| 7.1 | Departments CRUD có đầy đủ không?                | Pass    | Có `departmentsRoutes` riêng                 |
| 7.2 | Relationship với lecturers có được handle không? | N/A     | Cần kiểm tra foreign key constraints         |
| 7.3 | Delete cascade/restrict có đúng không?           | Pass    | Có error handling cho foreign key violations |

### 8. Quản lý chương trình đào tạo (Majors)

| STT | Câu hỏi kiểm tra                         | Kết quả | Ghi chú                                                      |
| --- | ---------------------------------------- | ------- | ------------------------------------------------------------ |
| 8.1 | Majors CRUD có đầy đủ không?             | Pass    | Có `majorsRoutes` riêng                                      |
| 8.2 | Lookup từ Students có hoạt động không?   | Pass    | `StudentsManager` fetch majors cho dropdown                  |
| 8.3 | Course curriculum có được quản lý không? | Fail    | **Lỗi 9**: Thiếu quản lý chi tiết chương trình học (courses) |

### 9. Quản lý thông tin tuyển sinh

| STT | Câu hỏi kiểm tra                              | Kết quả | Ghi chú                                                 |
| --- | --------------------------------------------- | ------- | ------------------------------------------------------- |
| 9.1 | Admissions API có hoạt động không?            | Pass    | `/api/admissions` endpoint                              |
| 9.2 | Admission year search có đúng không?          | Pass    | `searchableFields: ['admission_year', 'description']`   |
| 9.3 | Có support multiple admission types không?    | Fail    | **Lỗi 10**: Cấu trúc đơn giản, thiếu phân loại chi tiết |
| 9.4 | Pagination cho danh sách tuyển sinh có không? | Fail    | **Lỗi 11**: Thiếu phân trang cho danh sách tuyển sinh   |

### 10. Quản lý dự án nghiên cứu khoa học

| STT  | Câu hỏi kiểm tra                                  | Kết quả | Ghi chú                                                      |
| ---- | ------------------------------------------------- | ------- | ------------------------------------------------------------ |
| 10.1 | Research projects CRUD có đầy đủ không?           | Pass    | `/api/research` endpoint                                     |
| 10.2 | Lead lecturer và co-authors có search được không? | Pass    | `searchableFields: ['title', 'lead_lecturer', 'co_authors']` |
| 10.3 | Project status tracking có không?                 | N/A     | Cần xác định requirements                                    |
| 10.4 | Trường thời kỳ nghiên cứu có validation không?    | Fail    | **Lỗi 12**: Trường không bắt buộc và cho phép text tự do     |
| 10.5 | Pagination cho danh sách nghiên cứu có không?     | Fail    | **Lỗi 13**: Thiếu phân trang, gây lag với dữ liệu lớn        |

### 11. Quản lý thông tin hợp tác đối ngoại

| STT  | Câu hỏi kiểm tra                              | Kết quả | Ghi chú                      |
| ---- | --------------------------------------------- | ------- | ---------------------------- |
| 11.1 | Faculty info/cooperation có endpoint không?   | Pass    | `/api/faculty-info` endpoint |
| 11.2 | International partners có được quản lý không? | N/A     | Cần thêm thông tin chi tiết  |

### 12. Quản lý thông tin tuyển dụng

| STT  | Câu hỏi kiểm tra                                 | Kết quả | Ghi chú                                                   |
| ---- | ------------------------------------------------ | ------- | --------------------------------------------------------- |
| 12.1 | Recruitment posts CRUD có đầy đủ không?          | Pass    | Full CRUD với resourceConfig                              |
| 12.2 | Category (faculty/enterprise) có dropdown không? | Pass    | Select với options faculty/enterprise                     |
| 12.3 | Deadline validation có đúng không?               | Fail    | **Lỗi 14**: Không có validation deadline phải ở tương lai |
| 12.4 | Apply link URL validation có không?              | Pass    | Type="url" trong formFields                               |

### 13. Quản lý doanh nghiệp thực tập

| STT  | Câu hỏi kiểm tra                             | Kết quả | Ghi chú                            |
| ---- | -------------------------------------------- | ------- | ---------------------------------- |
| 13.1 | Internship enterprises CRUD có đầy đủ không? | Pass    | `InternshipEnterprisesManager.jsx` |
| 13.2 | Relationship với periods có đúng không?      | Pass    | Có `periodEnterprisesRoutes`       |
| 13.3 | Slots management có trong design không?      | Pass    | Quản lý số lượng slots per period  |

### 14. Quản lý giảng viên hướng dẫn

| STT  | Câu hỏi kiểm tra                           | Kết quả | Ghi chú                                                        |
| ---- | ------------------------------------------ | ------- | -------------------------------------------------------------- |
| 14.1 | Internship lecturers CRUD có đầy đủ không? | Pass    | `InternshipLecturersManager.jsx`                               |
| 14.2 | Assignment to students có tracking không?  | Pass    | Có trong internship-registrations                              |
| 14.3 | Workload management có không?              | Fail    | **Lỗi 15**: Thiếu quản lý số SV tối đa mỗi GV có thể hướng dẫn |

### 15. Duyệt đơn đăng ký thực tập doanh nghiệp

| STT  | Câu hỏi kiểm tra                                      | Kết quả | Ghi chú                                                      |
| ---- | ----------------------------------------------------- | ------- | ------------------------------------------------------------ |
| 15.1 | Approval workflow có đầy đủ không?                    | Pass    | `updatePreferenceStatus` và `approveStudentToAcademy`        |
| 15.2 | Status tracking (pending/approved/rejected) có không? | Pass    | Có confirmation dialog với status update                     |
| 15.3 | Batch approval có support không?                      | Fail    | **Lỗi 16**: Chỉ hỗ trợ approve từng sinh viên, thiếu batch   |
| 15.4 | Notification sau khi duyệt có không?                  | Pass    | NotificationPopup được sử dụng                               |
| 15.5 | Filter by status có không?                            | Pass    | `notesFilter` state với 'all', 'with_notes', 'without_notes' |
| 15.6 | Search by student code/name có không?                 | Pass    | `searchQuery` state                                          |

### 16. Xem kết quả đăng ký thực tập

| STT  | Câu hỏi kiểm tra                           | Kết quả | Ghi chú                                    |
| ---- | ------------------------------------------ | ------- | ------------------------------------------ |
| 16.1 | Results display có đầy đủ thông tin không? | Pass    | `InternshipResultsManager.jsx`             |
| 16.2 | Filter by period có không?                 | Pass    | Period dropdown selection                  |
| 16.3 | Export to Excel có không?                  | Fail    | **Lỗi 17**: Thiếu chức năng export kết quả |
| 16.4 | Statistics summary có không?               | Pass    | Dashboard hiển thị pending preferences     |

---

## KIỂM TRA BẢO MẬT

| STT | Câu hỏi kiểm tra                                           | Kết quả | Ghi chú                                        |
| --- | ---------------------------------------------------------- | ------- | ---------------------------------------------- |
| S.1 | JWT token expiration có được set không?                    | Pass    | Có trong auth.js                               |
| S.2 | SQL injection prevention (parameterized queries) có không? | Pass    | Sử dụng parameterized queries                  |
| S.3 | XSS prevention (ReactDOM escaping) có không?               | Pass    | React tự escape by default                     |
| S.4 | CORS configuration có đúng không?                          | Fail    | **Lỗi 18**: CORS allow all (`*`), cần restrict |
| S.5 | Sensitive data trong console.log có không?                 | N/A     | Cần audit code để xác định                     |
| S.6 | Rate limiting có không?                                    | N/A     | Thiếu rate limiting cho API                    |

---

## KẾT LUẬN

| Kết luận | Chấp thuận có điều kiện |
| -------- | ----------------------- |

---

## THẢO LUẬN

| Phần                 | Chi tiết                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Điểm mạnh**        | Dự án sử dụng React 19 + Vite + Tailwind CSS, tạo ra giao diện hiện đại, chuyên nghiệp và thời gian phản hồi nhanh. Hệ thống CRUD Factory pattern giúp giảm code duplication hiệu quả. JWT authentication với 4 roles (admin, super-admin, student, guest) được triển khai đầy đủ. Tất cả 14 chức năng quản trị được xác định đều có API endpoints và UI components tương ứng. Module quản lý thực tập (doanh nghiệp, giảng viên hướng dẫn, duyệt đơn, xem kết quả) được thiết kế với workflow rõ ràng. |
| **Vấn đề và Rủi ro** | Hệ thống thiếu một số tính năng quan trọng: (1) Rich text editor cho nội dung tin tức/sự kiện, (2) Image preview trước khi submit, (3) Batch approval cho đơn thực tập, (4) Export Excel cho kết quả thực tập. Validation còn thiếu ở một số chỗ: password length ở server, URL format cho logo, deadline future date check. CORS configuration quá mở (allow all) là rủi ro bảo mật.                                                                                                                   |
| **Rủi ro chính**     | Nếu không fix các vấn đề bảo mật (CORS, rate limiting) trước khi deploy production, hệ thống có thể bị tấn công. Thiếu phân trang cho danh sách nghiên cứu và tuyển sinh có thể gây lag React DOM với dữ liệu lớn. Admin workflow sẽ kém hiệu quả nếu không có batch operations. Nhóm cần ưu tiên: (1) Fix security issues, (2) Thêm pagination, (3) Implement batch approval, (4) Thêm export functionality.                                                                                           |

---

## TÓM TẮT LỖI

| Mã lỗi | Chức năng                    | Mô tả                                           | Mức độ     |
| ------ | ---------------------------- | ----------------------------------------------- | ---------- |
| Lỗi 1  | Quản lý sinh viên            | Password validation thiếu ở server              | Cao        |
| Lỗi 2  | Quản lý sinh viên            | Timezone conversion issues với dates            | Trung bình |
| Lỗi 3  | Quản lý doanh nghiệp         | Missing URL validation cho logo_url             | Thấp       |
| Lỗi 4  | Quản lý tin tức/sự kiện      | Thiếu rich text editor cho content              | Thấp       |
| Lỗi 5  | Quản lý tin tức/sự kiện      | Thiếu image preview                             | Thấp       |
| Lỗi 6  | Quản lý tin tức/sự kiện      | Thiếu bộ lọc ngày                               | Trung bình |
| Lỗi 7  | Quản lý tin tức/sự kiện      | Sắp xếp sự kiện sai thứ tự                      | Trung bình |
| Lỗi 8  | Quản lý tài liệu             | File upload validation không đầy đủ             | Cao        |
| Lỗi 9  | Quản lý chương trình đào tạo | Thiếu quản lý course curriculum chi tiết        | Trung bình |
| Lỗi 10 | Quản lý tuyển sinh           | Thiếu phân loại admission types                 | Thấp       |
| Lỗi 11 | Quản lý tuyển sinh           | Thiếu phân trang                                | Cao        |
| Lỗi 12 | Quản lý nghiên cứu khoa học  | Trường thời kỳ nghiên cứu thiếu validation      | Trung bình |
| Lỗi 13 | Quản lý nghiên cứu khoa học  | Thiếu phân trang                                | Cao        |
| Lỗi 14 | Quản lý tuyển dụng           | Deadline không validate future date             | Trung bình |
| Lỗi 15 | Quản lý giảng viên hướng dẫn | Thiếu workload management (số SV tối đa mỗi GV) | Trung bình |
| Lỗi 16 | Duyệt đơn đăng ký thực tập   | Thiếu batch approval                            | Trung bình |
| Lỗi 17 | Xem kết quả đăng ký thực tập | Thiếu export Excel                              | Trung bình |
| Lỗi 18 | Bảo mật                      | CORS allow all                                  | Cao        |

---

## PHÂN BỔ THEO MỨC ĐỘ

| Mức độ     | Số lượng | Danh sách lỗi                      |
| ---------- | -------- | ---------------------------------- |
| Cao        | 5        | Lỗi 1, 8, 11, 13, 18               |
| Trung bình | 9        | Lỗi 2, 6, 7, 9, 12, 14, 15, 16, 17 |
| Thấp       | 4        | Lỗi 3, 4, 5, 10                    |

---

## HÀNH ĐỘNG ƯU TIÊN

| Ưu tiên    | Mã lỗi     | Hành động cần thực hiện                                     |
| ---------- | ---------- | ----------------------------------------------------------- |
| Cao        | Lỗi 18     | Restrict CORS configuration chỉ allow domains cụ thể        |
| Cao        | Lỗi 1      | Thêm password validation ở server (min 8 characters)        |
| Cao        | Lỗi 8      | Validate file type và size limit trong upload route         |
| Cao        | Lỗi 11, 13 | Implement pagination cho danh sách tuyển sinh và nghiên cứu |
| Trung bình | Lỗi 16     | Implement batch approval cho đơn đăng ký thực tập           |
| Trung bình | Lỗi 17     | Thêm export Excel cho kết quả thực tập                      |
| Trung bình | Lỗi 6, 7   | Thêm bộ lọc ngày và sửa thứ tự sắp xếp cho tin tức/sự kiện  |
| Trung bình | Lỗi 15     | Thêm quản lý workload cho giảng viên hướng dẫn              |
| Thấp       | Lỗi 4, 5   | Implement rich text editor và image preview                 |

---

## MA TRẬN TRUY VẾT YÊU CẦU

| Mã yêu cầu  | Chức năng                     | API Endpoint                | UI Component                     | Trạng thái |
| ----------- | ----------------------------- | --------------------------- | -------------------------------- | ---------- |
| ADM-001→004 | Xem thống kê hệ thống         | /api/dashboard              | AdminDashboard.jsx               | ✅ Pass    |
| ADM-005→010 | Quản lý sinh viên             | /api/students               | StudentsManager.jsx              | ⚠️ Có lỗi  |
| ADM-011→015 | Quản lý giảng viên            | /api/lecturers              | ResourceManager (lecturers)      | ✅ Pass    |
| ADM-016→019 | Quản lý doanh nghiệp          | /api/enterprises            | ResourceManager (enterprises)    | ⚠️ Có lỗi  |
| ADM-020→023 | Quản lý tin tức/sự kiện       | /api/news, /api/events      | ResourceManager (news/events)    | ⚠️ Có lỗi  |
| ADM-024→026 | Quản lý tài liệu              | /api/student-documents      | ResourceManager (documents)      | ⚠️ Có lỗi  |
| ADM-027→029 | Quản lý bộ môn                | /api/departments            | DepartmentsManager.jsx           | ✅ Pass    |
| ADM-030→032 | Quản lý chương trình đào tạo  | /api/majors                 | MajorsManager.jsx                | ⚠️ Có lỗi  |
| ADM-033→035 | Quản lý tuyển sinh            | /api/admissions             | ResourceManager (admissions)     | ⚠️ Có lỗi  |
| ADM-036→038 | Quản lý nghiên cứu khoa học   | /api/research               | ResourceManager (research)       | ⚠️ Có lỗi  |
| ADM-039→041 | Quản lý hợp tác đối ngoại     | /api/faculty-info           | ResourceManager (faculty-info)   | ✅ Pass    |
| ADM-042→045 | Quản lý tuyển dụng            | /api/recruitment            | ResourceManager (recruitment)    | ⚠️ Có lỗi  |
| ADM-046→049 | Quản lý doanh nghiệp thực tập | /api/internship-enterprises | InternshipEnterprisesManager.jsx | ✅ Pass    |
| ADM-050→052 | Quản lý giảng viên hướng dẫn  | /api/internship-lecturers   | InternshipLecturersManager.jsx   | ⚠️ Có lỗi  |
| ADM-053→058 | Duyệt đơn đăng ký thực tập    | /api/internship-preferences | InternshipPreferencesManager.jsx | ⚠️ Có lỗi  |
| ADM-059→062 | Xem kết quả đăng ký thực tập  | /api/internship-results     | InternshipResultsManager.jsx     | ⚠️ Có lỗi  |

---

_Tài liệu tạo ngày: 2026-02-25_  
_Nhóm đánh giá: SQA Team_  
_Phiên bản: 3.0_
