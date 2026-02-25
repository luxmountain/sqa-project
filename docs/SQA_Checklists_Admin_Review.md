# Software Quality Assurance (SQA) Checklists & Admin Review

## Hệ thống Cổng thông tin và Chatbot - Khoa CNTT

---

# PHẦN I: MẪU CHECKLIST SQA

Dựa trên sách "Mastering Software Quality Assurance", các checklist dưới đây đã được điều chỉnh phù hợp với dự án sử dụng:

- **Backend**: Node.js/Express (CommonJS), Python/Flask
- **Frontend**: React 19 + Vite + Tailwind CSS
- **Database**: MySQL
- **Authentication**: JWT
- **API**: RESTful

---

## 1. Requirements Specification Checklist

### Template

| **Thông tin chung**                      | **Chi tiết**                                   |
| ---------------------------------------- | ---------------------------------------------- |
| **Project Name**                         |                                                |
| **Reviewed Document**                    |                                                |
| **Reviewed Feature/Scope**               |                                                |
| **Reviewer**                             |                                                |
| **Review Date**                          |                                                |
| **Pass / Fail / N/A / Number of Errors** | Pass: **_ / Fail: _** / N/A: **_ / Errors: _** |

### Bảng câu hỏi kiểm tra

| No. | Checklist Question                                                                                                      | Review Result (Pass/Fail/N/A) | Notes |
| --- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ----- |
| 1   | Tài liệu đặc tả yêu cầu có tuân theo template/format chuẩn của dự án không?                                             |                               |       |
| 2   | Tất cả các thuật ngữ kỹ thuật và nghiệp vụ có được định nghĩa rõ ràng trong glossary không?                             |                               |       |
| 3   | Các yêu cầu có được đánh số định danh duy nhất (ID) không?                                                              |                               |       |
| 4   | Mỗi yêu cầu có thể truy vết (traceable) đến mục tiêu nghiệp vụ cụ thể không?                                            |                               |       |
| 5   | Các yêu cầu chức năng có mô tả rõ ràng đầu vào, xử lý và đầu ra không?                                                  |                               |       |
| 6   | Các yêu cầu phi chức năng (hiệu năng, bảo mật, khả năng mở rộng) có được định nghĩa với tiêu chí đo lường cụ thể không? |                               |       |
| 7   | Yêu cầu về bảo mật JWT authentication có được mô tả chi tiết không? (token expiration, refresh, roles)                  |                               |       |
| 8   | Yêu cầu về phân quyền người dùng (admin, super-admin, student, guest) có rõ ràng không?                                 |                               |       |
| 9   | Các yêu cầu về API endpoints có được định nghĩa với HTTP methods, request/response format không?                        |                               |       |
| 10  | Yêu cầu về validation dữ liệu đầu vào có được mô tả không? (email format, required fields, length limits)               |                               |       |
| 11  | Các yêu cầu có nhất quán không? (không mâu thuẫn với nhau)                                                              |                               |       |
| 12  | Các yêu cầu có khả thi về mặt kỹ thuật với stack công nghệ hiện tại không? (Node.js, React, MySQL)                      |                               |       |
| 13  | Các yêu cầu về xử lý lỗi và thông báo lỗi có được định nghĩa không?                                                     |                               |       |
| 14  | Yêu cầu về định dạng ngày tháng và timezone (UTC+7 Vietnam) có được chỉ rõ không?                                       |                               |       |
| 15  | Các yêu cầu về responsive UI cho mobile có được mô tả không?                                                            |                               |       |
| 16  | Yêu cầu về tích hợp chatbot RAG có được định nghĩa chi tiết không?                                                      |                               |       |
| 17  | Các edge cases và boundary conditions có được xác định không?                                                           |                               |       |
| 18  | Các yêu cầu có thể kiểm thử được (testable) không?                                                                      |                               |       |
| 19  | Có các tiêu chí chấp nhận (acceptance criteria) rõ ràng cho mỗi yêu cầu không?                                          |                               |       |
| 20  | Các dependencies và constraints có được liệt kê không?                                                                  |                               |       |

**Conclusion**: ☐ Fully Approved / ☐ Conditionally Approved / ☐ Rejected

**Discussion** (3-10 dòng):

```
[Mô tả các điểm mạnh, vấn đề và rủi ro chính được xác định trong quá trình review]
```

---

## 2. Analysis Checklist

### Template

| **Thông tin chung**                      | **Chi tiết**                                   |
| ---------------------------------------- | ---------------------------------------------- |
| **Project Name**                         |                                                |
| **Reviewed Document**                    |                                                |
| **Reviewed Feature/Scope**               |                                                |
| **Reviewer**                             |                                                |
| **Review Date**                          |                                                |
| **Pass / Fail / N/A / Number of Errors** | Pass: **_ / Fail: _** / N/A: **_ / Errors: _** |

### Bảng câu hỏi kiểm tra

| No. | Checklist Question                                                                             | Review Result (Pass/Fail/N/A) | Notes |
| --- | ---------------------------------------------------------------------------------------------- | ----------------------------- | ----- |
| 1   | Mô hình dữ liệu/ERD có phản ánh đầy đủ các entities trong hệ thống không?                      |                               |       |
| 2   | Các quan hệ giữa các bảng MySQL có được xác định đúng (1-1, 1-N, N-N) không?                   |                               |       |
| 3   | Các use case diagram có bao phủ đầy đủ các actor (admin, student, guest) không?                |                               |       |
| 4   | Flow phân tích luồng xử lý cho từng chức năng CRUD có đầy đủ không?                            |                               |       |
| 5   | Phân tích đã xác định được tất cả các API endpoints cần thiết chưa?                            |                               |       |
| 6   | Các business rules đã được phân tích và tài liệu hóa chưa?                                     |                               |       |
| 7   | Phân tích luồng authentication/authorization đã đầy đủ chưa?                                   |                               |       |
| 8   | Đã phân tích các trường hợp edge cases và error handling chưa?                                 |                               |       |
| 9   | Phân tích có xác định rõ data validation rules cho từng field không?                           |                               |       |
| 10  | Đã phân tích các dependency giữa các modules không?                                            |                               |       |
| 11  | Phân tích có xác định rõ các state transitions của entities không?                             |                               |       |
| 12  | Đã xác định các integration points với external services (Gemini AI, embedding service) không? |                               |       |
| 13  | Phân tích hiệu năng (performance analysis) đã được thực hiện chưa?                             |                               |       |
| 14  | Các assumptions và constraints đã được ghi nhận chưa?                                          |                               |       |
| 15  | Phân tích có truy vết ngược về requirements không?                                             |                               |       |
| 16  | Các gaps hoặc ambiguities trong requirements đã được xác định và giải quyết chưa?              |                               |       |
| 17  | Đã phân tích các security considerations (SQL injection, XSS, CSRF) chưa?                      |                               |       |
| 18  | Phân tích có cover được file upload handling và validation không?                              |                               |       |
| 19  | Đã xác định các search và filtering requirements cho từng resource không?                      |                               |       |
| 20  | Phân tích pagination strategy cho các list endpoints đã đầy đủ chưa?                           |                               |       |

**Conclusion**: ☐ Fully Approved / ☐ Conditionally Approved / ☐ Rejected

**Discussion** (3-10 dòng):

```
[Mô tả các điểm mạnh, vấn đề và rủi ro chính được xác định trong quá trình review]
```

---

## 3. Design Checklist

### Template

| **Thông tin chung**                      | **Chi tiết**                                   |
| ---------------------------------------- | ---------------------------------------------- |
| **Project Name**                         |                                                |
| **Reviewed Document**                    |                                                |
| **Reviewed Feature/Scope**               |                                                |
| **Reviewer**                             |                                                |
| **Review Date**                          |                                                |
| **Pass / Fail / N/A / Number of Errors** | Pass: **_ / Fail: _** / N/A: **_ / Errors: _** |

### Bảng câu hỏi kiểm tra

| No. | Checklist Question                                                                          | Review Result (Pass/Fail/N/A) | Notes |
| --- | ------------------------------------------------------------------------------------------- | ----------------------------- | ----- |
| 1   | Kiến trúc hệ thống có được mô tả rõ ràng (client-server, microservices) không?              |                               |       |
| 2   | Các thành phần/modules của hệ thống có được xác định với responsibilities rõ ràng không?    |                               |       |
| 3   | Design có tuân theo nguyên tắc Separation of Concerns không?                                |                               |       |
| 4   | Database schema design có normalized phù hợp không?                                         |                               |       |
| 5   | Indexes có được thiết kế cho các trường search và foreign keys không?                       |                               |       |
| 6   | API design có tuân theo RESTful conventions không?                                          |                               |       |
| 7   | Design pattern CRUD Factory có được áp dụng nhất quán không?                                |                               |       |
| 8   | Component hierarchy trong React có hợp lý và reusable không?                                |                               |       |
| 9   | State management strategy (Context, hooks) có được thiết kế đúng không?                     |                               |       |
| 10  | Error handling strategy có nhất quán across all layers không?                               |                               |       |
| 11  | Logging và monitoring strategy có được thiết kế không?                                      |                               |       |
| 12  | Caching strategy (nếu có) có phù hợp không?                                                 |                               |       |
| 13  | Security design (JWT, password hashing, input sanitization) có đầy đủ không?                |                               |       |
| 14  | File storage và upload handling design có an toàn không?                                    |                               |       |
| 15  | Design có hỗ trợ scalability (database pooling, stateless API) không?                       |                               |       |
| 16  | Middleware design (auth, error handler) có được tài liệu hóa không?                         |                               |       |
| 17  | Design có xem xét timezone handling (UTC+7) không?                                          |                               |       |
| 18  | RAG chatbot architecture (intent detection, embedding, LLM) có được thiết kế rõ ràng không? |                               |       |
| 19  | Config-driven approach (resourceConfig) có được áp dụng nhất quán không?                    |                               |       |
| 20  | Design có truy vết được về analysis và requirements không?                                  |                               |       |

**Conclusion**: ☐ Fully Approved / ☐ Conditionally Approved / ☐ Rejected

**Discussion** (3-10 dòng):

```
[Mô tả các điểm mạnh, vấn đề và rủi ro chính được xác định trong quá trình review]
```

---

## 4. Source Code Checklist

### Template

| **Thông tin chung**                      | **Chi tiết**                                   |
| ---------------------------------------- | ---------------------------------------------- |
| **Project Name**                         |                                                |
| **Reviewed Document**                    |                                                |
| **Reviewed Feature/Scope**               |                                                |
| **Reviewer**                             |                                                |
| **Review Date**                          |                                                |
| **Pass / Fail / N/A / Number of Errors** | Pass: **_ / Fail: _** / N/A: **_ / Errors: _** |

### Bảng câu hỏi kiểm tra - General

| No. | Checklist Question                                                           | Review Result (Pass/Fail/N/A) | Notes |
| --- | ---------------------------------------------------------------------------- | ----------------------------- | ----- |
| 1   | Code có tuân theo coding conventions của dự án không?                        |                               |       |
| 2   | Naming conventions (camelCase cho JS, snake_case cho DB) có nhất quán không? |                               |       |
| 3   | Code có comments giải thích logic phức tạp không?                            |                               |       |
| 4   | Không có hardcoded values (magic numbers, API keys) trong code không?        |                               |       |
| 5   | Environment variables có được sử dụng đúng cách không? (.env)                |                               |       |
| 6   | Code có xử lý tất cả error cases không? (try-catch, .catch())                |                               |       |
| 7   | Có dead code hoặc commented-out code không cần thiết không?                  |                               |       |
| 8   | Import/require statements có được tổ chức hợp lý không?                      |                               |       |
| 9   | Code duplication có được tối thiểu hóa không?                                |                               |       |
| 10  | Functions có single responsibility không?                                    |                               |       |

### Bảng câu hỏi kiểm tra - Node.js/Express Backend

| No. | Checklist Question                                                               | Review Result (Pass/Fail/N/A) | Notes |
| --- | -------------------------------------------------------------------------------- | ----------------------------- | ----- |
| 11  | Module system (CommonJS vs ES modules) có được sử dụng đúng không?               |                               |       |
| 12  | Express middleware có được áp dụng đúng thứ tự không?                            |                               |       |
| 13  | SQL queries có sử dụng parameterized queries để tránh SQL injection không?       |                               |       |
| 14  | Database connection pooling có được sử dụng không?                               |                               |       |
| 15  | Async/await có được sử dụng đúng cách với proper error handling không?           |                               |       |
| 16  | HTTP status codes có được sử dụng đúng ngữ nghĩa không?                          |                               |       |
| 17  | Input validation (express-validator) có được áp dụng cho tất cả endpoints không? |                               |       |
| 18  | JWT token có được verify và decode đúng không?                                   |                               |       |
| 19  | Password có được hash bằng bcrypt với salt rounds phù hợp không?                 |                               |       |
| 20  | File uploads có được validate (type, size) không?                                |                               |       |

### Bảng câu hỏi kiểm tra - React Frontend

| No. | Checklist Question                                                      | Review Result (Pass/Fail/N/A) | Notes |
| --- | ----------------------------------------------------------------------- | ----------------------------- | ----- |
| 21  | React hooks có tuân theo Rules of Hooks không?                          |                               |       |
| 22  | useEffect có cleanup function khi cần không?                            |                               |       |
| 23  | Dependencies array của useEffect, useMemo, useCallback có đầy đủ không? |                               |       |
| 24  | Component có memoization phù hợp (React.memo, useMemo) không?           |                               |       |
| 25  | State management có tránh unnecessary re-renders không?                 |                               |       |
| 26  | Event handlers có được bind đúng cách không?                            |                               |       |
| 27  | Conditional rendering có handle null/undefined không?                   |                               |       |
| 28  | Keys có được sử dụng đúng trong lists không?                            |                               |       |
| 29  | Forms có controlled components với proper validation không?             |                               |       |
| 30  | API calls có xử lý loading và error states không?                       |                               |       |

### Bảng câu hỏi kiểm tra - Security

| No. | Checklist Question                                                   | Review Result (Pass/Fail/N/A) | Notes |
| --- | -------------------------------------------------------------------- | ----------------------------- | ----- |
| 31  | Không có sensitive data (passwords, tokens) trong logs không?        |                               |       |
| 32  | CORS có được cấu hình đúng không?                                    |                               |       |
| 33  | Authorization checks có được thực hiện ở server-side không?          |                               |       |
| 34  | User input có được sanitize trước khi render (XSS prevention) không? |                               |       |
| 35  | File paths có được validate để tránh path traversal không?           |                               |       |

**Conclusion**: ☐ Fully Approved / ☐ Conditionally Approved / ☐ Rejected

**Discussion** (3-10 dòng):

```
[Mô tả các điểm mạnh, vấn đề và rủi ro chính được xác định trong quá trình review]
```

---

## 5. SQA Plan Checklist

### Template

| **Thông tin chung**                      | **Chi tiết**                                   |
| ---------------------------------------- | ---------------------------------------------- |
| **Project Name**                         |                                                |
| **Reviewed Document**                    |                                                |
| **Reviewed Feature/Scope**               |                                                |
| **Reviewer**                             |                                                |
| **Review Date**                          |                                                |
| **Pass / Fail / N/A / Number of Errors** | Pass: **_ / Fail: _** / N/A: **_ / Errors: _** |

### Bảng câu hỏi kiểm tra

| No. | Checklist Question                                                       | Review Result (Pass/Fail/N/A) | Notes |
| --- | ------------------------------------------------------------------------ | ----------------------------- | ----- |
| 1   | SQA Plan có xác định rõ scope và objectives không?                       |                               |       |
| 2   | Các roles và responsibilities của team members có được định nghĩa không? |                               |       |
| 3   | Các QA activities (review, testing, audits) có được liệt kê không?       |                               |       |
| 4   | Schedule và milestones của QA activities có được xác định không?         |                               |       |
| 5   | Các deliverables của SQA có được liệt kê không?                          |                               |       |
| 6   | Testing strategy (unit, integration, E2E) có được mô tả không?           |                               |       |
| 7   | Test environment requirements có được định nghĩa không?                  |                               |       |
| 8   | Defect tracking và reporting process có được thiết lập không?            |                               |       |
| 9   | Defect severity và priority levels có được định nghĩa không?             |                               |       |
| 10  | Entry và exit criteria cho mỗi phase có được xác định không?             |                               |       |
| 11  | Code review process có được mô tả không?                                 |                               |       |
| 12  | Configuration management procedures có được định nghĩa không?            |                               |       |
| 13  | Risk assessment và mitigation strategies có được thực hiện không?        |                               |       |
| 14  | Metrics và KPIs để đo lường quality có được định nghĩa không?            |                               |       |
| 15  | Training requirements cho team có được xác định không?                   |                               |       |
| 16  | Tools và technologies cho QA có được liệt kê không?                      |                               |       |
| 17  | Documentation standards có được định nghĩa không?                        |                               |       |
| 18  | Change control procedures có được thiết lập không?                       |                               |       |
| 19  | Compliance requirements có được đề cập không?                            |                               |       |
| 20  | SQA Plan có được review và approve bởi stakeholders không?               |                               |       |

**Conclusion**: ☐ Fully Approved / ☐ Conditionally Approved / ☐ Rejected

**Discussion** (3-10 dòng):

```
[Mô tả các điểm mạnh, vấn đề và rủi ro chính được xác định trong quá trình review]
```

---

# PHẦN II: REVIEW CHỨC NĂNG QUẢN TRỊ VIÊN

## Admin Source Code Review

| **Thông tin chung**                      | **Chi tiết**                              |
| ---------------------------------------- | ----------------------------------------- |
| **Project Name**                         | FIT Portal - Cổng thông tin Khoa CNTT     |
| **Reviewed Document**                    | Source Code - Admin Module                |
| **Reviewed Feature/Scope**               | Tất cả chức năng quản trị viên            |
| **Reviewer**                             | SQA Team                                  |
| **Review Date**                          | 2026-02-25                                |
| **Pass / Fail / N/A / Number of Errors** | Pass: 32 / Fail: 12 / N/A: 6 / Errors: 18 |

---

### 1. Xem và theo dõi các thống kê của hệ thống

| No. | Checklist Question                                         | Review Result | Notes                                                                                              |
| --- | ---------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------- |
| 1.1 | Dashboard có hiển thị đầy đủ các metrics quan trọng không? | Pass          | Hiển thị: pending preferences, students, lecturers, enterprises, majors, news, events, recruitment |
| 1.2 | API endpoint có được bảo vệ bằng authentication không?     | Pass          | `dashboardRoutes` sử dụng authGuard                                                                |
| 1.3 | Data fetching có xử lý loading state không?                | Pass          | Có kiểm tra `!stats` để hiển thị loading message                                                   |
| 1.4 | Error handling có được implement không?                    | Pass          | Có catch error và hiển thị error message                                                           |
| 1.5 | UI có responsive trên mobile không?                        | Pass          | Sử dụng Tailwind grid classes `sm:grid-cols-2 lg:grid-cols-4`                                      |

---

### 2. Quản lý thông tin sinh viên (CRUD)

| No. | Checklist Question                             | Review Result | Notes                                                                                      |
| --- | ---------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------ |
| 2.1 | CRUD operations có đầy đủ không?               | Pass          | Create, Read, Update, Delete được implement                                                |
| 2.2 | Input validation có đủ mạnh không?             | Fail          | **Lỗi 1**: Password validation chỉ kiểm tra ở client, cần validate ở server với min length |
| 2.3 | GPA validation có đúng không?                  | Pass          | Có validate min=0, max=4, step=0.01                                                        |
| 2.4 | Import Excel có xử lý lỗi không?               | Pass          | Có `importStudentsFromExcel` với error handling                                            |
| 2.5 | Bulk delete có confirmation không?             | Pass          | Sử dụng ConfirmDialog                                                                      |
| 2.6 | Search functionality có hoạt động không?       | Pass          | Có SearchBar với filteredItems                                                             |
| 2.7 | Pagination có được implement không?            | Pass          | Sử dụng usePagination hook                                                                 |
| 2.8 | Date of birth handling có đúng timezone không? | Fail          | **Lỗi 2**: Date conversion có thể bị lệch timezone khi parse ISO string với Z suffix       |

---

### 3. Quản lý thông tin giảng viên (CRUD)

| No. | Checklist Question                              | Review Result | Notes                                          |
| --- | ----------------------------------------------- | ------------- | ---------------------------------------------- |
| 3.1 | CRUD operations có đầy đủ không?                | Pass          | Sử dụng ResourceManager với config             |
| 3.2 | Email validation có đúng format không?          | Pass          | Input type="email"                             |
| 3.3 | Phone uniqueness có được validate không?        | Pass          | Có `uniqueFields: ['phone']` trong crudFactory |
| 3.4 | Academic degree/rank có dropdown options không? | Pass          | Có select options trong formFields             |
| 3.5 | Nullable fields có được xử lý đúng không?       | Pass          | `nullableFields: ['academic_rank']`            |

---

### 4. Quản lý thông tin doanh nghiệp (CRUD)

| No. | Checklist Question                     | Review Result | Notes                                                   |
| --- | -------------------------------------- | ------------- | ------------------------------------------------------- |
| 4.1 | CRUD operations có đầy đủ không?       | Pass          | Sử dụng ResourceManager                                 |
| 4.2 | Logo URL có được validate không?       | Fail          | **Lỗi 3**: Không có URL format validation cho logo_url  |
| 4.3 | Partnership date có format đúng không? | Pass          | Type="date" trong formFields                            |
| 4.4 | Search có bao phủ đủ fields không?     | Pass          | `searchableFields: ['name', 'industry', 'description']` |

---

### 5. Quản lý tin tức và sự kiện

| No. | Checklist Question                         | Review Result | Notes                                                             |
| --- | ------------------------------------------ | ------------- | ----------------------------------------------------------------- |
| 5.1 | News CRUD có đầy đủ không?                 | Pass          | Full CRUD operations                                              |
| 5.2 | Event CRUD có đầy đủ không?                | Pass          | Full CRUD operations                                              |
| 5.3 | Published_at nullable handling đúng không? | Pass          | `nullableFields: ['published_at', 'summary', 'image_url']`        |
| 5.4 | Event time format có parse đúng không?     | Pass          | Xử lý substring(0, 5) để lấy HH:MM                                |
| 5.5 | Rich text editor cho content có không?     | Fail          | **Lỗi 4**: Chỉ dùng textarea đơn giản, không có rich text support |
| 5.6 | Image preview có không?                    | Fail          | **Lỗi 5**: Không có image preview trước khi submit                |

---

### 6. Quản lý tài liệu của Khoa

| No. | Checklist Question                          | Review Result | Notes                                                           |
| --- | ------------------------------------------- | ------------- | --------------------------------------------------------------- |
| 6.1 | Student documents API có được expose không? | Pass          | `/api/student-documents` endpoint                               |
| 6.2 | Category search có hoạt động không?         | Pass          | `searchableFields: ['title', 'category']`                       |
| 6.3 | File upload handling có an toàn không?      | Fail          | **Lỗi 6**: Upload route cần validate file type và size giới hạn |
| 6.4 | Document access control có đúng không?      | N/A           | Cần thêm thông tin về access control requirements               |

---

### 7. Quản lý các bộ môn trực thuộc Khoa

| No. | Checklist Question                               | Review Result | Notes                                        |
| --- | ------------------------------------------------ | ------------- | -------------------------------------------- |
| 7.1 | Departments CRUD có đầy đủ không?                | Pass          | Có `departmentsRoutes` riêng                 |
| 7.2 | Relationship với lecturers có được handle không? | N/A           | Cần kiểm tra foreign key constraints         |
| 7.3 | Delete cascade/restrict có đúng không?           | Pass          | Có error handling cho foreign key violations |

---

### 8. Quản lý chương trình đào tạo (Majors)

| No. | Checklist Question                       | Review Result | Notes                                                        |
| --- | ---------------------------------------- | ------------- | ------------------------------------------------------------ |
| 8.1 | Majors CRUD có đầy đủ không?             | Pass          | Có `majorsRoutes` riêng                                      |
| 8.2 | Lookup từ Students có hoạt động không?   | Pass          | `StudentsManager` fetch majors cho dropdown                  |
| 8.3 | Course curriculum có được quản lý không? | Fail          | **Lỗi 7**: Thiếu quản lý chi tiết chương trình học (courses) |

---

### 9. Quản lý thông tin tuyển sinh

| No. | Checklist Question                         | Review Result | Notes                                                  |
| --- | ------------------------------------------ | ------------- | ------------------------------------------------------ |
| 9.1 | Admissions API có hoạt động không?         | Pass          | `/api/admissions` endpoint                             |
| 9.2 | Admission year search có đúng không?       | Pass          | `searchableFields: ['admission_year', 'description']`  |
| 9.3 | Có support multiple admission types không? | Fail          | **Lỗi 8**: Cấu trúc đơn giản, thiếu phân loại chi tiết |

---

### 10. Quản lý dự án nghiên cứu khoa học

| No.  | Checklist Question                                | Review Result | Notes                                                        |
| ---- | ------------------------------------------------- | ------------- | ------------------------------------------------------------ |
| 10.1 | Research projects CRUD có đầy đủ không?           | Pass          | `/api/research` endpoint                                     |
| 10.2 | Lead lecturer và co-authors có search được không? | Pass          | `searchableFields: ['title', 'lead_lecturer', 'co_authors']` |
| 10.3 | Project status tracking có không?                 | N/A           | Cần xác định requirements                                    |

---

### 11. Quản lý thông tin hợp tác đối ngoại

| No.  | Checklist Question                            | Review Result | Notes                        |
| ---- | --------------------------------------------- | ------------- | ---------------------------- |
| 11.1 | Faculty info/cooperation có endpoint không?   | Pass          | `/api/faculty-info` endpoint |
| 11.2 | International partners có được quản lý không? | N/A           | Cần thêm thông tin chi tiết  |

---

### 12. Quản lý thông tin tuyển dụng

| No.  | Checklist Question                               | Review Result | Notes                                                    |
| ---- | ------------------------------------------------ | ------------- | -------------------------------------------------------- |
| 12.1 | Recruitment posts CRUD có đầy đủ không?          | Pass          | Full CRUD với resourceConfig                             |
| 12.2 | Category (faculty/enterprise) có dropdown không? | Pass          | Select với options faculty/enterprise                    |
| 12.3 | Deadline validation có đúng không?               | Fail          | **Lỗi 9**: Không có validation deadline phải ở tương lai |
| 12.4 | Apply link URL validation có không?              | Pass          | Type="url" trong formFields                              |

---

### 13. Quản lý doanh nghiệp thực tập

| No.  | Checklist Question                           | Review Result | Notes                              |
| ---- | -------------------------------------------- | ------------- | ---------------------------------- |
| 13.1 | Internship enterprises CRUD có đầy đủ không? | Pass          | `InternshipEnterprisesManager.jsx` |
| 13.2 | Relationship với periods có đúng không?      | Pass          | Có `periodEnterprisesRoutes`       |
| 13.3 | Slots management có trong design không?      | Pass          | Quản lý số lượng slots per period  |

---

### 14. Quản lý giảng viên hướng dẫn

| No.  | Checklist Question                         | Review Result | Notes                                                          |
| ---- | ------------------------------------------ | ------------- | -------------------------------------------------------------- |
| 14.1 | Internship lecturers CRUD có đầy đủ không? | Pass          | `InternshipLecturersManager.jsx`                               |
| 14.2 | Assignment to students có tracking không?  | Pass          | Có trong internship-registrations                              |
| 14.3 | Workload management có không?              | Fail          | **Lỗi 10**: Thiếu quản lý số SV tối đa mỗi GV có thể hướng dẫn |

---

### 15. Duyệt đơn đăng ký thực tập doanh nghiệp

| No.  | Checklist Question                                    | Review Result | Notes                                                        |
| ---- | ----------------------------------------------------- | ------------- | ------------------------------------------------------------ |
| 15.1 | Approval workflow có đầy đủ không?                    | Pass          | `updatePreferenceStatus` và `approveStudentToAcademy`        |
| 15.2 | Status tracking (pending/approved/rejected) có không? | Pass          | Có confirmation dialog với status update                     |
| 15.3 | Batch approval có support không?                      | Fail          | **Lỗi 11**: Chỉ hỗ trợ approve từng sinh viên, thiếu batch   |
| 15.4 | Notification sau khi duyệt có không?                  | Pass          | NotificationPopup được sử dụng                               |
| 15.5 | Filter by status có không?                            | Pass          | `notesFilter` state với 'all', 'with_notes', 'without_notes' |
| 15.6 | Search by student code/name có không?                 | Pass          | `searchQuery` state                                          |

---

### 16. Xem kết quả đăng ký thực tập

| No.  | Checklist Question                         | Review Result | Notes                                      |
| ---- | ------------------------------------------ | ------------- | ------------------------------------------ |
| 16.1 | Results display có đầy đủ thông tin không? | Pass          | `InternshipResultsManager.jsx`             |
| 16.2 | Filter by period có không?                 | Pass          | Period dropdown selection                  |
| 16.3 | Export to Excel có không?                  | Fail          | **Lỗi 12**: Thiếu chức năng export kết quả |
| 16.4 | Statistics summary có không?               | Pass          | Dashboard hiển thị pending preferences     |

---

### Security Review

| No. | Checklist Question                           | Review Result | Notes                                            |
| --- | -------------------------------------------- | ------------- | ------------------------------------------------ |
| S.1 | JWT token expiration có được set không?      | Pass          | Có trong auth.js                                 |
| S.2 | SQL injection prevention có không?           | Pass          | Sử dụng parameterized queries                    |
| S.3 | XSS prevention (ReactDOM escaping) có không? | Pass          | React tự escape by default                       |
| S.4 | CORS configuration có đúng không?            | Fail          | **Lỗi 13**: CORS allow all (`*`), cần restrict   |
| S.5 | Sensitive data trong console.log có không?   | Fail          | **Lỗi 14**: Một số chỗ có thể log sensitive data |
| S.6 | Rate limiting có không?                      | Fail          | **Lỗi 15**: Thiếu rate limiting cho API          |
| S.7 | HTTPS enforcement có không?                  | N/A           | Phụ thuộc deployment                             |

---

### Code Quality Review

| No. | Checklist Question            | Review Result | Notes                                                                 |
| --- | ----------------------------- | ------------- | --------------------------------------------------------------------- |
| Q.1 | Consistent naming conventions | Pass          | camelCase cho JS, snake_case cho DB                                   |
| Q.2 | Error messages user-friendly  | Pass          | Tiếng Việt, rõ ràng                                                   |
| Q.3 | Code duplication              | Fail          | **Lỗi 16**: Nhiều Manager components có code tương tự có thể abstract |
| Q.4 | Comments cho logic phức tạp   | Pass          | Có comments tiếng Việt giải thích                                     |
| Q.5 | Unused imports/variables      | Fail          | **Lỗi 17**: Một số files có unused imports                            |
| Q.6 | Console.log cleanup           | Fail          | **Lỗi 18**: Còn nhiều console.log debug statements                    |

---

## Conclusion: ☑ Conditionally Approved

---

## Discussion

Hệ thống quản trị FIT Portal được thiết kế tốt với kiến trúc config-driven (resourceConfig) giúp giảm code duplication cho các chức năng CRUD cơ bản. Các điểm mạnh bao gồm: sử dụng CRUD Factory pattern hiệu quả, xử lý timezone cho dates, UI responsive với Tailwind, và hệ thống authentication JWT đầy đủ.

**Các vấn đề chính cần giải quyết:**

1. **Security**: CORS quá mở, thiếu rate limiting, cần cleanup console.log trong production
2. **Validation**: Một số fields thiếu validation mạnh (URL format, password length ở server, deadline future check)
3. **Features gap**: Thiếu batch approval, export Excel cho kết quả thực tập, rich text editor cho nội dung

**Rủi ro chính:**

- Security vulnerabilities nếu deploy production với config hiện tại
- User experience có thể bị ảnh hưởng bởi thiếu image preview và rich text editor
- Maintenance overhead do code duplication trong các Manager components

**Khuyến nghị:**

- Fix tất cả security issues (CORS, rate limiting) trước khi production
- Implement batch operations để improve admin efficiency
- Consider sử dụng form validation library (react-hook-form + zod) để standardize validation

---

## Tóm tắt lỗi tìm được

| Mã lỗi | Mô tả                                | Mức độ | Component             |
| ------ | ------------------------------------ | ------ | --------------------- |
| Lỗi 1  | Password validation thiếu ở server   | High   | StudentsManager       |
| Lỗi 2  | Timezone conversion issues với dates | Medium | ResourceManager       |
| Lỗi 3  | Missing URL validation cho logo_url  | Low    | Enterprises           |
| Lỗi 4  | Thiếu rich text editor cho content   | Low    | News/Events           |
| Lỗi 5  | Thiếu image preview                  | Low    | Multiple              |
| Lỗi 6  | File upload validation không đầy đủ  | High   | Upload route          |
| Lỗi 7  | Thiếu quản lý course curriculum      | Medium | Majors                |
| Lỗi 8  | Admission types không phân loại      | Low    | Admissions            |
| Lỗi 9  | Deadline không validate future date  | Medium | Recruitment           |
| Lỗi 10 | Thiếu workload management cho GV     | Medium | InternshipLecturers   |
| Lỗi 11 | Thiếu batch approval                 | Medium | InternshipPreferences |
| Lỗi 12 | Thiếu export Excel                   | Medium | InternshipResults     |
| Lỗi 13 | CORS allow all                       | High   | Server config         |
| Lỗi 14 | Sensitive data trong logs            | High   | Multiple              |
| Lỗi 15 | Thiếu rate limiting                  | High   | Server                |
| Lỗi 16 | Code duplication                     | Low    | Manager components    |
| Lỗi 17 | Unused imports                       | Low    | Multiple              |
| Lỗi 18 | Console.log không cleanup            | Medium | Multiple              |

---

## Phân bổ theo mức độ

- **High Severity**: 5 lỗi (Lỗi 1, 6, 13, 14, 15)
- **Medium Severity**: 7 lỗi (Lỗi 2, 7, 9, 10, 11, 12, 18)
- **Low Severity**: 6 lỗi (Lỗi 3, 4, 5, 8, 16, 17)

---

_Document generated: 2026-02-25_
_Version: 1.0_
