# SQA Review: Requirements Specification, Analysis & Design

## Hệ thống Cổng thông tin Khoa CNTT - FIT Portal

---

# 1. REQUIREMENTS SPECIFICATION REVIEW

## Thông tin chung

| **Mục**                                  | **Chi tiết**                                                                                                                                                                                                         |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Project Name**                         | FIT Portal - Cổng thông tin Khoa Công nghệ Thông tin                                                                                                                                                                 |
| **Reviewed Document**                    | Tài liệu yêu cầu chức năng Quản trị viên (Admin Features)                                                                                                                                                            |
| **Reviewed Feature/Scope**               | Toàn bộ 14 chức năng quản trị: Dashboard, CRUD Sinh viên/Giảng viên/Doanh nghiệp, Tin tức, Sự kiện, Tài liệu, Bộ môn, Chương trình đào tạo, Tuyển sinh, Nghiên cứu khoa học, Hợp tác đối ngoại, Tuyển dụng, Thực tập |
| **Reviewer**                             | SQA Team                                                                                                                                                                                                             |
| **Review Date**                          | 2026-02-25                                                                                                                                                                                                           |
| **Pass / Fail / N/A / Number of Errors** | Pass: 12 / Fail: 6 / N/A: 2 / Errors: 9                                                                                                                                                                              |

---

## Bảng câu hỏi kiểm tra Requirements

| No. | Checklist Question                                                                                                      | Review Result | Notes                                                                                                                                                                                                        |
| --- | ----------------------------------------------------------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Tài liệu đặc tả yêu cầu có tuân theo template/format chuẩn của dự án không?                                             | **Fail**      | **Lỗi RS-01**: Thiếu tài liệu SRS (Software Requirements Specification) chính thức. Yêu cầu chỉ được mô tả trong file README.md và copilot-instructions.md, không có format chuẩn IEEE 830 hoặc tương đương. |
| 2   | Tất cả các thuật ngữ kỹ thuật và nghiệp vụ có được định nghĩa rõ ràng trong glossary không?                             | **Fail**      | **Lỗi RS-02**: Không có glossary. Các thuật ngữ như "RAG", "embedding", "intent detection", "CRUD Factory" chưa được định nghĩa chính thức cho stakeholders không kỹ thuật.                                  |
| 3   | Các yêu cầu có được đánh số định danh duy nhất (ID) không?                                                              | **Fail**      | **Lỗi RS-03**: Không có hệ thống đánh số yêu cầu (VD: FR-001, NFR-001). Các yêu cầu được liệt kê dạng bullet points không có ID.                                                                             |
| 4   | Mỗi yêu cầu có thể truy vết (traceable) đến mục tiêu nghiệp vụ cụ thể không?                                            | **Fail**      | **Lỗi RS-04**: Thiếu traceability matrix từ business objectives đến functional requirements. Không rõ ràng mục tiêu nghiệp vụ nào được đáp ứng bởi từng chức năng.                                           |
| 5   | Các yêu cầu chức năng có mô tả rõ ràng đầu vào, xử lý và đầu ra không?                                                  | **Pass**      | README.md mô tả API endpoints với input/output format. VD: `POST /api/auth/login` với email, password input và JWT token output.                                                                             |
| 6   | Các yêu cầu phi chức năng (hiệu năng, bảo mật, khả năng mở rộng) có được định nghĩa với tiêu chí đo lường cụ thể không? | **Fail**      | **Lỗi RS-05**: Thiếu NFRs có thể đo lường. VD: Không định nghĩa response time target (<2s), concurrent users (100 users), uptime (99.9%).                                                                    |
| 7   | Yêu cầu về bảo mật JWT authentication có được mô tả chi tiết không?                                                     | **Pass**      | Có mô tả: JWT token trong Authorization header, token expiration 8h, roles (admin, super-admin, student, guest).                                                                                             |
| 8   | Yêu cầu về phân quyền người dùng có rõ ràng không?                                                                      | **Pass**      | Có 4 roles được định nghĩa: admin, super-admin, student, guest. AuthGuard và SuperAdminGuard middleware được implement.                                                                                      |
| 9   | Các yêu cầu về API endpoints có được định nghĩa với HTTP methods, request/response format không?                        | **Pass**      | README.md có danh sách đầy đủ endpoints: GET/POST/PUT/DELETE cho mỗi resource với pagination format.                                                                                                         |
| 10  | Yêu cầu về validation dữ liệu đầu vào có được mô tả không?                                                              | **Pass**      | Có trong resourceConfig.js: required fields, email type, URL type, number min/max. express-validator được sử dụng.                                                                                           |
| 11  | Các yêu cầu có nhất quán không?                                                                                         | **Pass**      | Không phát hiện mâu thuẫn giữa các yêu cầu. CRUD pattern áp dụng nhất quán cho tất cả resources.                                                                                                             |
| 12  | Các yêu cầu có khả thi về mặt kỹ thuật với stack công nghệ hiện tại không?                                              | **Pass**      | Tất cả yêu cầu khả thi với Node.js/Express, React, MySQL. Gemini AI integration đã được test thành công.                                                                                                     |
| 13  | Các yêu cầu về xử lý lỗi và thông báo lỗi có được định nghĩa không?                                                     | **Pass**      | README.md định nghĩa error format JSON với success, message, details fields.                                                                                                                                 |
| 14  | Yêu cầu về định dạng ngày tháng và timezone có được chỉ rõ không?                                                       | **Pass**      | copilot-instructions.md chỉ rõ: timezone +07:00 (Vietnam), DATE_FORMAT trong SQL, dateStrings: true.                                                                                                         |
| 15  | Các yêu cầu về responsive UI cho mobile có được mô tả không?                                                            | **N/A**       | Không có yêu cầu explicit về mobile. Tuy nhiên Tailwind CSS với responsive classes đã được sử dụng.                                                                                                          |
| 16  | Yêu cầu về tích hợp chatbot RAG có được định nghĩa chi tiết không?                                                      | **Pass**      | copilot-instructions.md mô tả đầy đủ: intent detection, structured SQL queries, vector search, Gemini LLM.                                                                                                   |
| 17  | Các edge cases và boundary conditions có được xác định không?                                                           | **Fail**      | **Lỗi RS-06**: Thiếu định nghĩa edge cases. VD: Không định nghĩa hành vi khi: import Excel với dữ liệu trùng, xóa entity đang được reference, batch operations failure.                                      |
| 18  | Các yêu cầu có thể kiểm thử được (testable) không?                                                                      | **Pass**      | Các yêu cầu CRUD có thể kiểm thử với API testing. Input validation rules có thể verify.                                                                                                                      |
| 19  | Có các tiêu chí chấp nhận (acceptance criteria) rõ ràng cho mỗi yêu cầu không?                                          | **Fail**      | **Lỗi RS-07**: Không có acceptance criteria formal. VD: "Quản lý sinh viên" không có criteria như "Có thể import tối đa 1000 SV trong 1 lần".                                                                |
| 20  | Các dependencies và constraints có được liệt kê không?                                                                  | **Pass**      | package.json liệt kê dependencies. copilot-instructions.md nêu constraints về module systems (CommonJS vs ES modules).                                                                                       |

---

## Kết luận Requirements Specification

**Conclusion**: ☑ **Conditionally Approved**

---

## Discussion - Requirements Specification

Tài liệu yêu cầu của hệ thống FIT Portal được mô tả chủ yếu trong các file README.md và copilot-instructions.md, thay vì một tài liệu SRS chính thức. Điều này phù hợp cho agile development nhưng thiếu tính formal cần thiết cho SQA.

**Điểm mạnh:**

- API endpoints được document đầy đủ với HTTP methods và response format
- Authentication/Authorization requirements rõ ràng với JWT và role-based access
- Timezone và date handling được chỉ rõ, tránh bugs phổ biến

**Vấn đề cần giải quyết:**

- **Critical**: Thiếu requirement IDs và traceability matrix (RS-03, RS-04)
- **High**: Thiếu NFRs có thể đo lường như performance benchmarks (RS-05)
- **Medium**: Thiếu edge cases/boundary conditions và acceptance criteria (RS-06, RS-07)

**Rủi ro chính:**

1. Không có requirement IDs → Khó track changes và trace bugs về requirements
2. Thiếu NFRs → Không có baseline để verify performance trong production
3. Thiếu acceptance criteria → Ambiguity về "khi nào feature được coi là complete"

**Khuyến nghị:**

- Tạo SRS document với requirement IDs (FR-001, NFR-001, etc.)
- Bổ sung NFRs: response time < 2s, support 100 concurrent users, 99% uptime
- Define edge cases cho mỗi chức năng CRUD

---

## Tóm tắt lỗi Requirements Specification

| Mã lỗi | Mô tả                        | Mức độ | Đề xuất khắc phục                          |
| ------ | ---------------------------- | ------ | ------------------------------------------ |
| RS-01  | Thiếu SRS document formal    | High   | Tạo SRS theo IEEE 830 template             |
| RS-02  | Thiếu glossary thuật ngữ     | Medium | Bổ sung glossary vào SRS                   |
| RS-03  | Yêu cầu không có ID          | High   | Đánh số tất cả requirements                |
| RS-04  | Thiếu traceability matrix    | High   | Tạo RTM (Requirements Traceability Matrix) |
| RS-05  | NFRs thiếu tiêu chí đo lường | High   | Define measurable NFRs                     |
| RS-06  | Thiếu edge cases/boundary    | Medium | Document edge cases cho mỗi feature        |
| RS-07  | Thiếu acceptance criteria    | Medium | Define AC cho mỗi user story               |
| RS-08  | Ambiguous priority           | Low    | Thêm MoSCoW priority cho requirements      |
| RS-09  | Missing stakeholder sign-off | Medium | Có approval process cho requirements       |

---

---

# 2. ANALYSIS REVIEW

## Thông tin chung

| **Mục**                                  | **Chi tiết**                                                            |
| ---------------------------------------- | ----------------------------------------------------------------------- |
| **Project Name**                         | FIT Portal - Cổng thông tin Khoa Công nghệ Thông tin                    |
| **Reviewed Document**                    | Analysis Artifacts: Database Schema, API Structure, Module Dependencies |
| **Reviewed Feature/Scope**               | Phân tích hệ thống Admin Module với 14 chức năng quản trị               |
| **Reviewer**                             | SQA Team                                                                |
| **Review Date**                          | 2026-02-25                                                              |
| **Pass / Fail / N/A / Number of Errors** | Pass: 13 / Fail: 5 / N/A: 2 / Errors: 8                                 |

---

## Bảng câu hỏi kiểm tra Analysis

| No. | Checklist Question                                                                | Review Result | Notes                                                                                                                                                         |
| --- | --------------------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Mô hình dữ liệu/ERD có phản ánh đầy đủ các entities trong hệ thống không?         | **Pass**      | Có file database-schema.xlsx. Các entities chính: admins, students, lecturers, enterprises, majors, news, events, recruitment_posts, etc.                     |
| 2   | Các quan hệ giữa các bảng MySQL có được xác định đúng (1-1, 1-N, N-N) không?      | **Pass**      | Quan hệ được xác định: students ↔ majors (N-1), internship_preferences ↔ students (N-1), period_enterprises ↔ periods & enterprises (N-N junction).           |
| 3   | Các use case diagram có bao phủ đầy đủ các actor không?                           | **Fail**      | **Lỗi AN-01**: Không có use case diagram formal. Các actors (admin, super-admin, student, guest) chỉ được đề cập trong code, không có diagram visualization.  |
| 4   | Flow phân tích luồng xử lý cho từng chức năng CRUD có đầy đủ không?               | **Pass**      | CRUD Factory (crudFactory.js) định nghĩa rõ flow: GET (list/single), POST (create), PUT (update), DELETE. Có search, pagination, date formatting.             |
| 5   | Phân tích đã xác định được tất cả các API endpoints cần thiết chưa?               | **Pass**      | 15+ resource endpoints được xác định trong server.js. README.md document đầy đủ.                                                                              |
| 6   | Các business rules đã được phân tích và tài liệu hóa chưa?                        | **Fail**      | **Lỗi AN-02**: Business rules embedded trong code, không document riêng. VD: uniqueFields ['phone'] cho lecturers, GPA range 0-4 cho students.                |
| 7   | Phân tích luồng authentication/authorization đã đầy đủ chưa?                      | **Pass**      | Luồng rõ ràng: Login → JWT issue → authGuard middleware → role check. Token expiry 8h. Refresh không có (stateless).                                          |
| 8   | Đã phân tích các trường hợp edge cases và error handling chưa?                    | **Fail**      | **Lỗi AN-03**: Error handling có nhưng edge cases chưa đầy đủ. VD: Concurrent edit conflicts, large file upload timeout, database connection pool exhaustion. |
| 9   | Phân tích có xác định rõ data validation rules cho từng field không?              | **Pass**      | resourceConfig.js và formFields định nghĩa: required, type (email, url, date, number), min/max, placeholder. express-validator cho server-side.               |
| 10  | Đã phân tích các dependency giữa các modules không?                               | **Pass**      | copilot-instructions.md mô tả rõ: chatbot → embedding-service, server → MySQL, client → server APIs. Module systems (ESM vs CommonJS) được phân biệt.         |
| 11  | Phân tích có xác định rõ các state transitions của entities không?                | **Pass**      | Internship preferences có states: pending → approved/rejected. Periods có is_active flag. Students có registration status.                                    |
| 12  | Đã xác định các integration points với external services không?                   | **Pass**      | External integrations: Gemini AI (LLM), FastAPI embedding service (port 8000), file storage (local uploads/).                                                 |
| 13  | Phân tích hiệu năng (performance analysis) đã được thực hiện chưa?                | **Fail**      | **Lỗi AN-04**: Không có performance analysis document. Database indexing strategy không được document. Query optimization chưa được phân tích.                |
| 14  | Các assumptions và constraints đã được ghi nhận chưa?                             | **Pass**      | Constraints có: 10MB file limit, dateStrings: true, connection pool limit 10, timezone +07:00.                                                                |
| 15  | Phân tích có truy vết ngược về requirements không?                                | **Fail**      | **Lỗi AN-05**: Không có formal traceability. Không thể verify coverage của requirements trong analysis artifacts.                                             |
| 16  | Các gaps hoặc ambiguities trong requirements đã được xác định và giải quyết chưa? | **Pass**      | Một số gaps đã được giải quyết trong code: nullable fields handling, date timezone conversion.                                                                |
| 17  | Đã phân tích các security considerations không?                                   | **Pass**      | SQL injection: parameterized queries. Password: bcrypt hashing. XSS: React DOM escaping. Authorization: middleware guards.                                    |
| 18  | Phân tích có cover được file upload handling và validation không?                 | **Pass**      | File upload analysis: multer middleware, 10MB limit, allowed types (jpeg, jpg, png, gif, pdf, doc, docx).                                                     |
| 19  | Đã xác định các search và filtering requirements cho từng resource không?         | **Pass**      | searchableFields defined per resource trong server.js. VD: lecturers searchable by name, email, phone, specialization.                                        |
| 20  | Phân tích pagination strategy cho các list endpoints đã đầy đủ chưa?              | **Pass**      | Pagination implemented: page, limit params, response với data, pagination object (page, limit, total, totalPages).                                            |

---

## Phân tích chi tiết các Entity và Relationships

### Database Entities Analysis

| Entity                     | Fields Analyzed                                                                                   | Relationships                                    | Validation Rules                           | Notes                     |
| -------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------ | ------------------------- |
| **admins**                 | id, email, password_hash, role, created_at                                                        | None                                             | email unique, password bcrypt              | Roles: admin, super-admin |
| **students**               | id, student_code, name, email, phone, class_name, major_id, date_of_birth, gpa, password_hash     | majors (N-1)                                     | student_code unique, email unique, GPA 0-4 | Có import Excel support   |
| **lecturers**              | id, lecturer_code, name, email, phone, academic_degree, academic_rank, research_direction         | departments (implied)                            | phone unique, email format                 | academic_rank nullable    |
| **enterprises**            | id, name, industry, description, logo_url, address, website, partnership_date                     | internship_enterprises (1-N)                     | name required                              | Partnership tracking      |
| **majors**                 | id, name, description, curriculum                                                                 | students (1-N), courses (1-N)                    | name required                              | Curriculum JSON/text      |
| **news**                   | id, title, summary, content, image_url, published_at, created_at                                  | None                                             | title required                             | published_at nullable     |
| **events**                 | id, title, description, event_date, event_time, location, cover_image                             | None                                             | title required, event_date required        | event_time format HH:MM   |
| **recruitment_posts**      | id, category, company_name, title, position, job_description, contact_email, apply_link, deadline | None                                             | category enum (faculty/enterprise)         | deadline date             |
| **internship_periods**     | id, name, start_date, end_date, is_active                                                         | period_enterprises (1-N), preferences (1-N)      | dates required                             | is_active boolean         |
| **internship_preferences** | id, student_id, period_id, enterprise_id, preference_order, status, notes, registered_at          | students (N-1), periods (N-1), enterprises (N-1) | status enum (pending/approved/rejected)    | preference_order 1-3      |

### API Flow Analysis

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   Express   │────▶│  Middleware │────▶│   MySQL     │
│   (React)   │◀────│   Router    │◀────│  (Auth/CRUD)│◀────│   Pool      │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │
       │            ┌──────┴──────┐            │
       │            │             │            │
       ▼            ▼             ▼            ▼
   Axios        authGuard    crudFactory   Parameterized
   Request      JWT verify   buildRouter   Queries
```

### Authentication Flow Analysis

```
1. POST /api/auth/login
   └── Input: { email, password }
   └── Validate: express-validator (isEmail, notEmpty)
   └── Query: SELECT * FROM admins WHERE email = ?
   └── Compare: bcrypt.compare(password, password_hash)
   └── Generate: jwt.sign({ id, email, role }, SECRET, { expiresIn: '8h' })
   └── Output: { success: true, token, user: { id, email, role } }

2. Protected Route Access
   └── Header: Authorization: Bearer <token>
   └── Middleware: authGuard
       └── jwt.verify(token, SECRET)
       └── req.user = payload
   └── Optional: superAdminGuard (role === 'super-admin')
```

---

## Kết luận Analysis

**Conclusion**: ☑ **Conditionally Approved**

---

## Discussion - Analysis

Phân tích hệ thống FIT Portal được thực hiện ở mức acceptable, với database schema và API structure được định nghĩa rõ ràng. Tuy nhiên thiếu formal analysis documents như use case diagrams và performance analysis.

**Điểm mạnh:**

- Database schema thiết kế tốt với relationships rõ ràng
- CRUD Factory pattern được analyze và implement hiệu quả
- Security considerations được address từ giai đoạn analysis
- Module dependencies được document trong copilot-instructions.md

**Vấn đề cần giải quyết:**

- **High**: Thiếu use case diagrams cho stakeholder communication (AN-01)
- **High**: Business rules chỉ embedded trong code, thiếu documentation (AN-02)
- **Medium**: Performance analysis chưa được thực hiện (AN-04)

**Rủi ro chính:**

1. Thiếu use case diagrams → Misunderstanding giữa dev team và stakeholders
2. Business rules trong code → Khó maintain và audit
3. Không có performance baseline → Khó detect performance degradation

**Khuyến nghị:**

- Tạo use case diagrams với draw.io hoặc PlantUML
- Extract business rules vào docs/business-rules.md
- Thực hiện performance testing và document baseline metrics

---

## Tóm tắt lỗi Analysis

| Mã lỗi | Mô tả                           | Mức độ | Đề xuất khắc phục                       |
| ------ | ------------------------------- | ------ | --------------------------------------- |
| AN-01  | Thiếu use case diagrams         | High   | Tạo UML diagrams cho mỗi module         |
| AN-02  | Business rules không document   | High   | Extract BR vào separate document        |
| AN-03  | Edge cases chưa đầy đủ          | Medium | Add edge case analysis                  |
| AN-04  | Thiếu performance analysis      | Medium | Conduct load testing, document baseline |
| AN-05  | Thiếu requirements traceability | High   | Tạo RTM linking requirements → analysis |
| AN-06  | Database indexes chưa document  | Medium | Document indexing strategy              |
| AN-07  | Sequence diagrams missing       | Low    | Add sequence diagrams cho complex flows |
| AN-08  | Capacity planning missing       | Medium | Estimate storage/compute requirements   |

---

---

# 3. DESIGN REVIEW

## Thông tin chung

| **Mục**                                  | **Chi tiết**                                                                     |
| ---------------------------------------- | -------------------------------------------------------------------------------- |
| **Project Name**                         | FIT Portal - Cổng thông tin Khoa Công nghệ Thông tin                             |
| **Reviewed Document**                    | Design Artifacts: Architecture, Component Structure, Database Design, API Design |
| **Reviewed Feature/Scope**               | Thiết kế tổng thể hệ thống và chi tiết Admin Module                              |
| **Reviewer**                             | SQA Team                                                                         |
| **Review Date**                          | 2026-02-25                                                                       |
| **Pass / Fail / N/A / Number of Errors** | Pass: 15 / Fail: 4 / N/A: 1 / Errors: 7                                          |

---

## Bảng câu hỏi kiểm tra Design

| No. | Checklist Question                                                          | Review Result | Notes                                                                                                                                                     |
| --- | --------------------------------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Kiến trúc hệ thống có được mô tả rõ ràng không?                             | **Pass**      | Client-Server architecture với 3 layers: React frontend, Express API, MySQL database. Chatbot as separate service.                                        |
| 2   | Các thành phần/modules có được xác định với responsibilities rõ ràng không? | **Pass**      | Modules rõ ràng: routes/ (API handlers), middleware/ (auth, error), utils/ (crudFactory), config/ (db). Frontend: admin/, components/, services/.         |
| 3   | Design có tuân theo nguyên tắc Separation of Concerns không?                | **Pass**      | Tốt: routes xử lý HTTP, middleware xử lý cross-cutting (auth, errors), config tách biệt, frontend components reusable.                                    |
| 4   | Database schema design có normalized phù hợp không?                         | **Pass**      | 3NF đạt được. Lookup tables (majors, departments), junction tables (period_enterprises). Tuy nhiên có một số denormalization (class_name trong students). |
| 5   | Indexes có được thiết kế cho các trường search và foreign keys không?       | **Fail**      | **Lỗi DES-01**: Không có explicit index design document. searchableFields không automatically có indexes. Foreign keys có indexes nhưng không documented. |
| 6   | API design có tuân theo RESTful conventions không?                          | **Pass**      | RESTful: GET /api/resource (list), GET /api/resource/:id (single), POST (create), PUT (update), DELETE (delete). Proper HTTP methods.                     |
| 7   | Design pattern CRUD Factory có được áp dụng nhất quán không?                | **Pass**      | crudFactory.js implement factory pattern tốt. 10+ resources sử dụng buildCrudRouter() với consistent options.                                             |
| 8   | Component hierarchy trong React có hợp lý và reusable không?                | **Pass**      | Hierarchy tốt: pages → \*Manager.jsx → ResourceModal, ConfirmDialog, SearchBar, Pagination. Reusable components trong components/.                        |
| 9   | State management strategy có được thiết kế đúng không?                      | **Pass**      | Context API cho auth (AuthContext.jsx). Local state cho forms. Custom hooks (useAuth, usePagination). Không cần Redux cho scale này.                      |
| 10  | Error handling strategy có nhất quán across all layers không?               | **Pass**      | Server: errorHandler middleware, try-catch in routes. Client: catch blocks, error state display. JSON error format consistent.                            |
| 11  | Logging và monitoring strategy có được thiết kế không?                      | **Fail**      | **Lỗi DES-02**: Chỉ có morgan logging for HTTP requests. Không có structured logging (winston/pino). Không có monitoring strategy (metrics, alerts).      |
| 12  | Caching strategy có phù hợp không?                                          | **N/A**       | Không có explicit caching hiện tại. Phụ thuộc vào use case - có thể acceptable cho MVP với < 1000 users.                                                  |
| 13  | Security design có đầy đủ không?                                            | **Pass**      | JWT auth, bcrypt hashing (salt 10), parameterized queries, authGuard middleware, role-based guards.                                                       |
| 14  | File storage và upload handling design có an toàn không?                    | **Pass**      | multer middleware, file type whitelist, size limit 10MB, stored in uploads/ folder. Static serving với express.static().                                  |
| 15  | Design có hỗ trợ scalability không?                                         | **Pass**      | Stateless API (JWT), connection pooling (10 connections), pagination, modular structure. Có thể scale horizontally.                                       |
| 16  | Middleware design có được tài liệu hóa không?                               | **Pass**      | Middleware rõ ràng: auth.js, adminGuard.js, superAdminGuard.js, errorHandler.js. Chức năng được mô tả trong code comments.                                |
| 17  | Design có xem xét timezone handling không?                                  | **Pass**      | Excellent: timezone +07:00 configured in pool, dateStrings: true, DATE_FORMAT() trong queries, client-side date conversion.                               |
| 18  | RAG chatbot architecture có được thiết kế rõ ràng không?                    | **Pass**      | Clear design: detectIntent → extractEntities → structured query / vector search → promptBuilder → Gemini LLM → response.                                  |
| 19  | Config-driven approach có được áp dụng nhất quán không?                     | **Pass**      | resourceConfig.js excellent: defines columns, formFields, validation per resource. DRY principle well applied.                                            |
| 20  | Design có truy vết được về analysis và requirements không?                  | **Fail**      | **Lỗi DES-03**: Không có formal traceability từ design decisions back to requirements và analysis artifacts.                                              |

---

## Architecture Design Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           FIT PORTAL SYSTEM                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    │
│  │   React Client  │    │  Chatbot (Node) │    │  Embedding Svc  │    │
│  │   (Vite + TW)   │    │   (Port 3000)   │    │  (FastAPI 8000) │    │
│  │   Port 5173     │    │                 │    │                 │    │
│  └────────┬────────┘    └────────┬────────┘    └────────┬────────┘    │
│           │                      │                      │              │
│           │ HTTP/JSON            │ HTTP/JSON            │ HTTP/JSON   │
│           ▼                      ▼                      ▼              │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                     Express API Server                          │  │
│  │                        (Port 4000)                              │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │  │
│  │  │   Routes    │  │ Middleware  │  │   Utils     │              │  │
│  │  │  - auth     │  │ - authGuard │  │ - crudFactory│             │  │
│  │  │  - students │  │ - errorHdlr │  │             │              │  │
│  │  │  - CRUD...  │  │ - cors      │  │             │              │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘              │  │
│  └────────────────────────────┬────────────────────────────────────┘  │
│                               │                                        │
│                               │ mysql2/promise                        │
│                               ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                     MySQL Database                              │  │
│  │                      (fit_portal)                               │  │
│  │  Tables: admins, students, lecturers, enterprises, majors,     │  │
│  │          news, events, recruitment_posts, internship_*...      │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                     External Services                           │  │
│  │  - Gemini AI API (LLM responses)                               │  │
│  │  - File Storage (local uploads/)                               │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Component Design - Admin Module

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        ADMIN MODULE COMPONENTS                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  AdminLayout.jsx                                                        │
│  ├── Navbar (navigation, logout)                                       │
│  ├── Sidebar (menu items per role)                                     │
│  └── Content Area                                                       │
│       ├── AdminDashboard.jsx (stats display)                           │
│       ├── ResourceManager.jsx (generic CRUD)                           │
│       │    ├── SearchBar.jsx                                           │
│       │    ├── DataTable (columns from resourceConfig)                 │
│       │    ├── Pagination.jsx                                          │
│       │    ├── ResourceModal.jsx (create/edit forms)                   │
│       │    └── ConfirmDialog.jsx (delete confirmation)                 │
│       ├── StudentsManager.jsx (custom with Excel import)               │
│       ├── InternshipPreferencesManager.jsx (approval workflow)         │
│       └── InternshipResultsManager.jsx (view results)                  │
│                                                                         │
│  Shared Components:                                                     │
│  ├── LoadingSpinner.jsx                                                │
│  ├── ErrorState.jsx                                                    │
│  ├── NotificationPopup.jsx                                             │
│  └── Modal.jsx (base modal component)                                  │
│                                                                         │
│  Services:                                                              │
│  └── api.js (fetchResource, createResource, updateResource,           │
│              deleteResource, importStudentsFromExcel, etc.)            │
│                                                                         │
│  Hooks:                                                                 │
│  ├── useAuth.js (get token, user from context)                        │
│  └── usePagination.js (pagination state management)                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Database Design Relationships

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│   majors     │◀──────│   students   │──────▶│   classes    │
│   (1)        │  N:1  │   (N)        │ (denorm)│   (implied) │
└──────────────┘       └──────────────┘       └──────────────┘
                              │
                              │ N:1
                              ▼
                    ┌──────────────────┐
                    │ internship_      │
                    │ preferences (N)  │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │  periods (1) │ │ enterprises  │ │   status     │
    │              │ │     (1)      │ │  (enum)      │
    └──────────────┘ └──────────────┘ └──────────────┘
              │              │
              │ 1:N          │ 1:N
              ▼              ▼
    ┌─────────────────────────────┐
    │   period_enterprises (N:N)  │
    │   (junction table)          │
    │   + available_slots         │
    └─────────────────────────────┘
```

## API Design Patterns

### RESTful Resource Design

| Resource        | GET (list)     | GET (single) | POST | PUT | DELETE | Auth     |
| --------------- | -------------- | ------------ | ---- | --- | ------ | -------- |
| /api/students   | ✓ + pagination | ✓            | ✓    | ✓   | ✓      | Required |
| /api/lecturers  | ✓ + search     | ✓            | ✓    | ✓   | ✓      | Required |
| /api/news       | ✓ + search     | ✓            | ✓    | ✓   | ✓      | Required |
| /api/events     | ✓ + search     | ✓            | ✓    | ✓   | ✓      | Required |
| /api/home       | ✓ (aggregate)  | -            | -    | -   | -      | Public   |
| /api/auth/login | -              | -            | ✓    | -   | -      | Public   |

### Error Response Design

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email format"
    }
  ],
  "details": "Stack trace (dev mode only)"
}
```

---

## Kết luận Design

**Conclusion**: ☑ **Conditionally Approved**

---

## Discussion - Design

Thiết kế hệ thống FIT Portal solid với architecture phân tầng rõ ràng, áp dụng các design patterns phù hợp (Factory, Repository-like CRUD, Component-based UI). Timezone handling và config-driven approach là highlights.

**Điểm mạnh:**

- **Architecture Clear**: 3-tier architecture với separation rõ ràng
- **CRUD Factory Pattern**: Reduce code duplication significantly, DRY principle
- **React Component Design**: Reusable components, proper state management với Context + hooks
- **Security Design**: JWT, bcrypt, parameterized queries, middleware guards
- **Config-Driven**: resourceConfig.js enable rapid feature development

**Vấn đề cần giải quyết:**

- **High**: Thiếu index design document cho database (DES-01)
- **Medium**: Thiếu structured logging và monitoring strategy (DES-02)
- **Medium**: Không có formal design traceability (DES-03)

**Rủi ro chính:**

1. Missing indexes → Performance degradation khi data grows
2. No structured logging → Khó debug production issues
3. No monitoring → Cannot detect problems proactively

**So sánh với best practices:**
| Aspect | Best Practice | Current Status | Gap |
|--------|--------------|----------------|-----|
| Logging | Structured (JSON) + levels | morgan only | Need winston/pino |
| Monitoring | Metrics + alerts | None | Need Prometheus/Grafana |
| Caching | Redis/in-memory | None | Consider for scale |
| API versioning | /api/v1/\* | Not versioned | Low priority for now |

**Khuyến nghị:**

1. Create index design document với EXPLAIN ANALYZE testing
2. Implement structured logging với winston
3. Add health check endpoint enhancements (/api/health/detailed)
4. Consider API versioning cho future breaking changes

---

## Tóm tắt lỗi Design

| Mã lỗi | Mô tả                                | Mức độ | Đề xuất khắc phục                      |
| ------ | ------------------------------------ | ------ | -------------------------------------- |
| DES-01 | Thiếu database index design          | High   | Document indexes, run EXPLAIN ANALYZE  |
| DES-02 | Thiếu structured logging             | Medium | Implement winston với JSON format      |
| DES-03 | Thiếu design traceability            | Medium | Link design docs to requirements       |
| DES-04 | No caching strategy documented       | Low    | Document decision (acceptable for MVP) |
| DES-05 | API không versioned                  | Low    | Consider /api/v1/\* cho future         |
| DES-06 | No circuit breaker cho external APIs | Medium | Add retry/circuit breaker cho Gemini   |
| DES-07 | Missing sequence diagrams            | Low    | Create cho complex workflows           |

---

---

# TỔNG HỢP REVIEW

## Summary Statistics

| Review Area                | Pass   | Fail   | N/A   | Total Errors | Status                     |
| -------------------------- | ------ | ------ | ----- | ------------ | -------------------------- |
| Requirements Specification | 12     | 6      | 2     | 9            | Conditionally Approved     |
| Analysis                   | 13     | 5      | 2     | 8            | Conditionally Approved     |
| Design                     | 15     | 4      | 1     | 7            | Conditionally Approved     |
| **TOTAL**                  | **40** | **15** | **5** | **24**       | **Conditionally Approved** |

## Overall Pass Rate

- **Pass Rate**: 40/55 = **72.7%**
- **Conditional items** cần address trước production: 15 items

## Priority Actions

### Must Fix Before Production (High Priority)

| #   | Issue        | Area         | Action                                        |
| --- | ------------ | ------------ | --------------------------------------------- |
| 1   | RS-03, RS-04 | Requirements | Create requirement IDs và traceability matrix |
| 2   | RS-05        | Requirements | Define measurable NFRs                        |
| 3   | AN-01        | Analysis     | Create use case diagrams                      |
| 4   | AN-02        | Analysis     | Extract và document business rules            |
| 5   | DES-01       | Design       | Create và test database indexes               |

### Should Fix (Medium Priority)

| #   | Issue        | Area         | Action                                     |
| --- | ------------ | ------------ | ------------------------------------------ |
| 6   | AN-04        | Analysis     | Conduct performance testing                |
| 7   | DES-02       | Design       | Implement structured logging               |
| 8   | RS-06, RS-07 | Requirements | Document edge cases và acceptance criteria |
| 9   | DES-06       | Design       | Add circuit breaker cho Gemini API         |

### Nice to Have (Low Priority)

| #   | Issue  | Area         | Action                   |
| --- | ------ | ------------ | ------------------------ |
| 10  | RS-02  | Requirements | Add glossary             |
| 11  | AN-07  | Analysis     | Create sequence diagrams |
| 12  | DES-05 | Design       | Consider API versioning  |

---

_Document generated: 2026-02-25_  
_Review Team: SQA Team_  
_Version: 1.0_
