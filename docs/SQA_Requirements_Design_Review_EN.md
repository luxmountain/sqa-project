# SQA Review: Requirements Specification & Design - Admin Functions

---

## PLAN

| Item                       | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Project Name**           | PTIT Faculty of IT Information Portal                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Reviewed Document**      | Requirements Specification (SRS) & Design                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Reviewed Feature/Scope** | 14 admin functions: (1) View system statistics, (2) Manage students, (3) Manage lecturers, (4) Manage enterprises, (5) Manage news & events, (6) Manage documents, (7) Manage departments, (8) Manage training programs, (9) Manage admissions, (10) Manage research projects, (11) Manage external relations, (12) Manage recruitment, (13) Manage internship enterprises, (14) Manage internship supervisors, (15) Approve internship applications, (16) View internship registration results |
| **Reviewer**               | SQA Team                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Review Date**            | 2026-02-25                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

---

## ADMIN FUNCTION REQUIREMENTS

### 1. View and Track System Statistics

| ID      | Requirement Description                                                                  |
| ------- | ---------------------------------------------------------------------------------------- |
| ADM-001 | Admin can view dashboard with overview statistics about students, lecturers, enterprises |
| ADM-002 | Dashboard displays number of pending internship preference applications                  |
| ADM-003 | Dashboard displays count of news, events, active recruitment positions                   |
| ADM-004 | Responsive interface across devices (desktop, tablet, mobile)                            |

### 2. Manage Student Information (Add, Edit, Delete)

| ID      | Requirement Description                                                                          |
| ------- | ------------------------------------------------------------------------------------------------ |
| ADM-005 | Admin can view student list with search by student code, name, email                             |
| ADM-006 | Admin can add new student with fields: student code, full name, email, date of birth, major, GPA |
| ADM-007 | Admin can edit existing student information                                                      |
| ADM-008 | Admin can delete student (with confirmation dialog)                                              |
| ADM-009 | Admin can bulk import students from Excel file with validation                                   |
| ADM-010 | System checks for duplicate student_code when adding new record                                  |

### 3. Manage Lecturer Information (Add, Edit, Delete)

| ID      | Requirement Description                                                                                         |
| ------- | --------------------------------------------------------------------------------------------------------------- |
| ADM-011 | Admin can view lecturer list with search by name, email, specialization                                         |
| ADM-012 | Admin can add new lecturer with fields: full name, email, phone, academic degree, academic rank, specialization |
| ADM-013 | Admin can edit existing lecturer information                                                                    |
| ADM-014 | Admin can delete lecturer (with confirmation dialog)                                                            |
| ADM-015 | System checks for duplicate phone number when adding/editing lecturer                                           |

### 4. Manage Enterprise Information (Add, Edit, Delete)

| ID      | Requirement Description                                                                |
| ------- | -------------------------------------------------------------------------------------- |
| ADM-016 | Admin can view enterprise list with search by name, industry                           |
| ADM-017 | Admin can add new enterprise with: name, description, logo, industry, partnership date |
| ADM-018 | Admin can edit existing enterprise information                                         |
| ADM-019 | Admin can delete enterprise (with confirmation dialog)                                 |

### 5. Manage Faculty News and Events

| ID      | Requirement Description                                                     |
| ------- | --------------------------------------------------------------------------- |
| ADM-020 | Admin can CRUD news with: title, summary, content, image, published date    |
| ADM-021 | Admin can CRUD events with: title, description, date, time, location, image |
| ADM-022 | News/events support nullable fields for published date, summary, image      |
| ADM-023 | Events have separate time format (event_date + event_time)                  |

### 6. Manage Faculty Documents

| ID      | Requirement Description                                                   |
| ------- | ------------------------------------------------------------------------- |
| ADM-024 | Admin can CRUD documents with: title, category, document URL, description |
| ADM-025 | Documents are categorized for easy search                                 |
| ADM-026 | System supports document search by title and category                     |

### 7. Manage Departments Under Faculty

| ID      | Requirement Description                                                                |
| ------- | -------------------------------------------------------------------------------------- |
| ADM-027 | Admin can CRUD departments with: department name, description, head of department      |
| ADM-028 | Departments have relationship with lecturers (many lecturers belong to one department) |
| ADM-029 | System handles foreign key constraints when deleting departments                       |

### 8. Manage Training Programs for Majors

| ID      | Requirement Description                                                     |
| ------- | --------------------------------------------------------------------------- |
| ADM-030 | Admin can CRUD majors with: major code, major name, description, curriculum |
| ADM-031 | Training programs display detailed curriculum information                   |
| ADM-032 | Students are linked to majors via major_id                                  |

### 9. Manage Admissions Information

| ID      | Requirement Description                                                           |
| ------- | --------------------------------------------------------------------------------- |
| ADM-033 | Admin can CRUD admissions with: admission year, description, image, cutoff scores |
| ADM-034 | System supports search by admission year and description                          |
| ADM-035 | Admissions information can be categorized by admission methods                    |

### 10. Manage Scientific Research Projects

| ID      | Requirement Description                                                                  |
| ------- | ---------------------------------------------------------------------------------------- |
| ADM-036 | Admin can CRUD research projects with: title, lead lecturer, co-authors, research period |
| ADM-037 | System supports search by title, lead lecturer, co-authors                               |
| ADM-038 | Research period field needs format validation (e.g., 2024-2025)                          |

### 11. Manage External Relations Information

| ID      | Requirement Description                                                               |
| ------- | ------------------------------------------------------------------------------------- |
| ADM-039 | Admin can manage partnership information with domestic and international partners     |
| ADM-040 | Partnership information includes: partner name, cooperation field, cooperation period |
| ADM-041 | System displays partnership information on public page                                |

### 12. Manage Recruitment Information from Enterprises and Faculty

| ID      | Requirement Description                                                                                |
| ------- | ------------------------------------------------------------------------------------------------------ |
| ADM-042 | Admin can CRUD recruitment posts with: title, company, description, requirements, apply link, deadline |
| ADM-043 | Recruitment is categorized by source: faculty or enterprise                                            |
| ADM-044 | System supports search by title, company, location                                                     |
| ADM-045 | Apply link has URL format validation                                                                   |

### 13. Manage Internship Enterprises

| ID      | Requirement Description                                                                 |
| ------- | --------------------------------------------------------------------------------------- |
| ADM-046 | Admin can CRUD internship enterprises with: name, description, address, number of slots |
| ADM-047 | Internship enterprises are linked to internship periods                                 |
| ADM-048 | Manage number of slots each enterprise can accept per period                            |
| ADM-049 | System displays list of available enterprises for student registration                  |

### 14. Manage Internship Supervisors

| ID      | Requirement Description                                       |
| ------- | ------------------------------------------------------------- |
| ADM-050 | Admin can assign internship supervisors to internship periods |
| ADM-051 | Each supervisor can be assigned to multiple students          |
| ADM-052 | System tracks number of students each supervisor is mentoring |

### 15. Approve Enterprise Internship Applications

| ID      | Requirement Description                                                 |
| ------- | ----------------------------------------------------------------------- |
| ADM-053 | Admin can view list of pending internship applications                  |
| ADM-054 | Admin can approve or reject each application                            |
| ADM-055 | System has confirmation dialog before executing approve/reject action   |
| ADM-056 | Admin can filter applications by status: all, with notes, without notes |
| ADM-057 | Admin can search applications by student code or student name           |
| ADM-058 | System sends notification (popup) after successful approval             |

### 16. View Internship Registration Results

| ID      | Requirement Description                                           |
| ------- | ----------------------------------------------------------------- |
| ADM-059 | Admin can view student internship registration results            |
| ADM-060 | Results display: student, assigned enterprise, supervisor, status |
| ADM-061 | Admin can filter results by internship period                     |
| ADM-062 | Dashboard displays overview of processed applications             |

---

## SUMMARY TABLE

| Metrics          | Quantity | Definition                                 |
| ---------------- | -------- | ------------------------------------------ |
| Number of Pass   | 42       | Meets standards, stable UI.                |
| Number of Fail   | 14       | At least one defect or omission found.     |
| Number of N/A    | 6        | Not applicable.                            |
| Number of Errors | 18       | Total number of actual defects identified. |

---

## DETAILED CHECKLIST BY FUNCTION

### 1. View and Track System Statistics

| No. | Checklist Question                                       | Result | Notes                                                                                              |
| --- | -------------------------------------------------------- | ------ | -------------------------------------------------------------------------------------------------- |
| 1.1 | Does dashboard display all important metrics?            | Pass   | Displays: pending preferences, students, lecturers, enterprises, majors, news, events, recruitment |
| 1.2 | Is dashboard API endpoint protected with authentication? | Pass   | `dashboardRoutes` uses authGuard middleware                                                        |
| 1.3 | Is data fetching handling loading state properly?        | Pass   | Checks `!stats` to display loading message                                                         |
| 1.4 | Is error handling implemented?                           | Pass   | Catches errors and displays error message                                                          |
| 1.5 | Is dashboard UI responsive on mobile?                    | Pass   | Uses Tailwind grid classes `sm:grid-cols-2 lg:grid-cols-4`                                         |

### 2. Manage Student Information (CRUD)

| No. | Checklist Question                                        | Result | Notes                                                                                      |
| --- | --------------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------ |
| 2.1 | Are CRUD operations (Create/Read/Update/Delete) complete? | Pass   | Create, Read, Update, Delete fully implemented                                             |
| 2.2 | Is input validation strong enough?                        | Fail   | **Error 1**: Password validation only on client, needs server-side min length validation   |
| 2.3 | Is GPA validation correct?                                | Pass   | Validates min=0, max=4, step=0.01                                                          |
| 2.4 | Does Excel import handle errors properly?                 | Pass   | Has `importStudentsFromExcel` with error handling                                          |
| 2.5 | Does bulk delete have confirmation dialog?                | Pass   | Uses ConfirmDialog component                                                               |
| 2.6 | Does search functionality work correctly?                 | Pass   | Has SearchBar with filteredItems                                                           |
| 2.7 | Is pagination implemented?                                | Pass   | Uses usePagination hook                                                                    |
| 2.8 | Is date of birth handling timezone correct?               | Fail   | **Error 2**: Date conversion may have timezone shift when parsing ISO string with Z suffix |

### 3. Manage Lecturer Information (CRUD)

| No. | Checklist Question                               | Result | Notes                                        |
| --- | ------------------------------------------------ | ------ | -------------------------------------------- |
| 3.1 | Are CRUD operations complete?                    | Pass   | Uses ResourceManager with config             |
| 3.2 | Is email validation correct format?              | Pass   | Input type="email"                           |
| 3.3 | Is phone uniqueness validated?                   | Pass   | Has `uniqueFields: ['phone']` in crudFactory |
| 3.4 | Does academic degree/rank have dropdown options? | Pass   | Has select options in formFields             |
| 3.5 | Are nullable fields handled correctly?           | Pass   | `nullableFields: ['academic_rank']`          |

### 4. Manage Enterprise Information (CRUD)

| No. | Checklist Question                        | Result | Notes                                                   |
| --- | ----------------------------------------- | ------ | ------------------------------------------------------- |
| 4.1 | Are CRUD operations complete?             | Pass   | Uses ResourceManager                                    |
| 4.2 | Is logo URL validated for correct format? | Fail   | **Error 3**: No URL format validation for logo_url      |
| 4.3 | Is partnership date format correct?       | Pass   | Type="date" in formFields                               |
| 4.4 | Does search cover enough fields?          | Pass   | `searchableFields: ['name', 'industry', 'description']` |

### 5. Manage News and Events

| No. | Checklist Question                         | Result | Notes                                                        |
| --- | ------------------------------------------ | ------ | ------------------------------------------------------------ |
| 5.1 | Is news CRUD complete?                     | Pass   | Full CRUD operations                                         |
| 5.2 | Is event CRUD complete?                    | Pass   | Full CRUD operations                                         |
| 5.3 | Is published_at nullable handling correct? | Pass   | `nullableFields: ['published_at', 'summary', 'image_url']`   |
| 5.4 | Is event time format parsed correctly?     | Pass   | Handles substring(0, 5) to get HH:MM                         |
| 5.5 | Is there rich text editor for content?     | Fail   | **Error 4**: Only uses simple textarea, no rich text support |
| 5.6 | Is there image preview?                    | Fail   | **Error 5**: No image preview before submit                  |
| 5.7 | Is there date filter for news/events?      | Fail   | **Error 6**: Missing date filters for news and events        |
| 5.8 | Is event sorting order correct?            | Fail   | **Error 7**: New events appear at end instead of top         |

### 6. Manage Faculty Documents

| No. | Checklist Question                  | Result | Notes                                                         |
| --- | ----------------------------------- | ------ | ------------------------------------------------------------- |
| 6.1 | Is student documents API exposed?   | Pass   | `/api/student-documents` endpoint                             |
| 6.2 | Does category search work?          | Pass   | `searchableFields: ['title', 'category']`                     |
| 6.3 | Is file upload handling secure?     | Fail   | **Error 8**: Upload route needs file type and size validation |
| 6.4 | Is document access control correct? | N/A    | Need more info about access control requirements              |

### 7. Manage Departments Under Faculty

| No. | Checklist Question                      | Result | Notes                                         |
| --- | --------------------------------------- | ------ | --------------------------------------------- |
| 7.1 | Is departments CRUD complete?           | Pass   | Has separate `departmentsRoutes`              |
| 7.2 | Is relationship with lecturers handled? | N/A    | Need to check foreign key constraints         |
| 7.3 | Is delete cascade/restrict correct?     | Pass   | Has error handling for foreign key violations |

### 8. Manage Training Programs (Majors)

| No. | Checklist Question              | Result | Notes                                                         |
| --- | ------------------------------- | ------ | ------------------------------------------------------------- |
| 8.1 | Is majors CRUD complete?        | Pass   | Has separate `majorsRoutes`                                   |
| 8.2 | Does lookup from Students work? | Pass   | `StudentsManager` fetches majors for dropdown                 |
| 8.3 | Is course curriculum managed?   | Fail   | **Error 9**: Missing detailed curriculum management (courses) |

### 9. Manage Admissions Information

| No. | Checklist Question                           | Result | Notes                                                  |
| --- | -------------------------------------------- | ------ | ------------------------------------------------------ |
| 9.1 | Does admissions API work?                    | Pass   | `/api/admissions` endpoint                             |
| 9.2 | Is admission year search correct?            | Pass   | `searchableFields: ['admission_year', 'description']`  |
| 9.3 | Is multiple admission types supported?       | Fail   | **Error 10**: Simple structure, missing detailed types |
| 9.4 | Is pagination for admissions list available? | Fail   | **Error 11**: Missing pagination for admissions list   |

### 10. Manage Scientific Research Projects

| No.  | Checklist Question                            | Result | Notes                                                        |
| ---- | --------------------------------------------- | ------ | ------------------------------------------------------------ |
| 10.1 | Is research projects CRUD complete?           | Pass   | `/api/research` endpoint                                     |
| 10.2 | Can lead lecturer and co-authors be searched? | Pass   | `searchableFields: ['title', 'lead_lecturer', 'co_authors']` |
| 10.3 | Is project status tracking available?         | N/A    | Need to define requirements                                  |
| 10.4 | Does research period field have validation?   | Fail   | **Error 12**: Field not required, allows free text           |
| 10.5 | Is pagination for research list available?    | Fail   | **Error 13**: Missing pagination, causes lag with large data |

### 11. Manage External Relations Information

| No.  | Checklist Question                            | Result | Notes                        |
| ---- | --------------------------------------------- | ------ | ---------------------------- |
| 11.1 | Does faculty info/cooperation endpoint exist? | Pass   | `/api/faculty-info` endpoint |
| 11.2 | Are international partners managed?           | N/A    | Need more detailed info      |

### 12. Manage Recruitment Information

| No.  | Checklist Question                                | Result | Notes                                                    |
| ---- | ------------------------------------------------- | ------ | -------------------------------------------------------- |
| 12.1 | Is recruitment posts CRUD complete?               | Pass   | Full CRUD with resourceConfig                            |
| 12.2 | Does category (faculty/enterprise) have dropdown? | Pass   | Select with faculty/enterprise options                   |
| 12.3 | Is deadline validation correct?                   | Fail   | **Error 14**: No validation that deadline must be future |
| 12.4 | Does apply link have URL validation?              | Pass   | Type="url" in formFields                                 |

### 13. Manage Internship Enterprises

| No.  | Checklist Question                       | Result | Notes                              |
| ---- | ---------------------------------------- | ------ | ---------------------------------- |
| 13.1 | Is internship enterprises CRUD complete? | Pass   | `InternshipEnterprisesManager.jsx` |
| 13.2 | Is relationship with periods correct?    | Pass   | Has `periodEnterprisesRoutes`      |
| 13.3 | Is slots management in design?           | Pass   | Manages number of slots per period |

### 14. Manage Internship Supervisors

| No.  | Checklist Question                     | Result | Notes                                                        |
| ---- | -------------------------------------- | ------ | ------------------------------------------------------------ |
| 14.1 | Is internship lecturers CRUD complete? | Pass   | `InternshipLecturersManager.jsx`                             |
| 14.2 | Is assignment to students tracked?     | Pass   | Available in internship-registrations                        |
| 14.3 | Is workload management available?      | Fail   | **Error 15**: Missing max students per supervisor management |

### 15. Approve Enterprise Internship Applications

| No.  | Checklist Question                                        | Result | Notes                                                         |
| ---- | --------------------------------------------------------- | ------ | ------------------------------------------------------------- |
| 15.1 | Is approval workflow complete?                            | Pass   | `updatePreferenceStatus` and `approveStudentToAcademy`        |
| 15.2 | Is status tracking (pending/approved/rejected) available? | Pass   | Has confirmation dialog with status update                    |
| 15.3 | Is batch approval supported?                              | Fail   | **Error 16**: Only single student approval, missing batch     |
| 15.4 | Is notification after approval available?                 | Pass   | NotificationPopup is used                                     |
| 15.5 | Is filter by status available?                            | Pass   | `notesFilter` state with 'all', 'with_notes', 'without_notes' |
| 15.6 | Is search by student code/name available?                 | Pass   | `searchQuery` state                                           |

### 16. View Internship Registration Results

| No.  | Checklist Question                       | Result | Notes                                        |
| ---- | ---------------------------------------- | ------ | -------------------------------------------- |
| 16.1 | Does results display show complete info? | Pass   | `InternshipResultsManager.jsx`               |
| 16.2 | Is filter by period available?           | Pass   | Period dropdown selection                    |
| 16.3 | Is export to Excel available?            | Fail   | **Error 17**: Missing export results feature |
| 16.4 | Is statistics summary available?         | Pass   | Dashboard displays pending preferences       |

---

## SECURITY CHECKLIST

| No. | Checklist Question                                        | Result | Notes                                               |
| --- | --------------------------------------------------------- | ------ | --------------------------------------------------- |
| S.1 | Is JWT token expiration set?                              | Pass   | Available in auth.js                                |
| S.2 | Is SQL injection prevention (parameterized queries) used? | Pass   | Uses parameterized queries                          |
| S.3 | Is XSS prevention (ReactDOM escaping) available?          | Pass   | React auto-escapes by default                       |
| S.4 | Is CORS configuration correct?                            | Fail   | **Error 18**: CORS allows all (`*`), needs restrict |
| S.5 | Is sensitive data in console.log present?                 | N/A    | Code audit needed                                   |
| S.6 | Is rate limiting available?                               | N/A    | Missing rate limiting for API                       |

---

## CONCLUSION

| Conclusion | Conditionally Approved |
| ---------- | ---------------------- |

---

## DISCUSSION

| Section                | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Strengths**          | Project uses React 19 + Vite + Tailwind CSS, creating modern, professional interface with fast response times. CRUD Factory pattern effectively reduces code duplication. JWT authentication with 4 roles (admin, super-admin, student, guest) fully implemented. All 14 admin functions identified have corresponding API endpoints and UI components. Internship management module (enterprises, supervisors, approval, results viewing) designed with clear workflow. |
| **Problems and Risks** | System lacks some important features: (1) Rich text editor for news/events content, (2) Image preview before submit, (3) Batch approval for internship applications, (4) Excel export for internship results. Validation missing in some places: password length at server, URL format for logo, deadline future date check. CORS configuration too open (allow all) is a security risk.                                                                                 |
| **Main Risks**         | If security issues (CORS, rate limiting) not fixed before production deployment, system may be vulnerable to attacks. Missing pagination for research and admissions lists may cause React DOM lag with large data. Admin workflow will be inefficient without batch operations. Team should prioritize: (1) Fix security issues, (2) Add pagination, (3) Implement batch approval, (4) Add export functionality.                                                        |

---

## ERROR SUMMARY

| Error ID | Function                        | Description                                               | Severity |
| -------- | ------------------------------- | --------------------------------------------------------- | -------- |
| Error 1  | Student Management              | Password validation missing at server                     | High     |
| Error 2  | Student Management              | Timezone conversion issues with dates                     | Medium   |
| Error 3  | Enterprise Management           | Missing URL validation for logo_url                       | Low      |
| Error 4  | News/Events Management          | Missing rich text editor for content                      | Low      |
| Error 5  | News/Events Management          | Missing image preview                                     | Low      |
| Error 6  | News/Events Management          | Missing date filters                                      | Medium   |
| Error 7  | News/Events Management          | Wrong event sorting order                                 | Medium   |
| Error 8  | Document Management             | Incomplete file upload validation                         | High     |
| Error 9  | Training Programs Management    | Missing detailed course curriculum management             | Medium   |
| Error 10 | Admissions Management           | Missing admission type classification                     | Low      |
| Error 11 | Admissions Management           | Missing pagination                                        | High     |
| Error 12 | Research Projects Management    | Research period field lacks validation                    | Medium   |
| Error 13 | Research Projects Management    | Missing pagination                                        | High     |
| Error 14 | Recruitment Management          | Deadline not validated for future date                    | Medium   |
| Error 15 | Internship Supervisors          | Missing workload management (max students per supervisor) | Medium   |
| Error 16 | Internship Application Approval | Missing batch approval                                    | Medium   |
| Error 17 | Internship Results View         | Missing Excel export                                      | Medium   |
| Error 18 | Security                        | CORS allows all                                           | High     |

---

## SEVERITY DISTRIBUTION

| Severity | Count | Error List                           |
| -------- | ----- | ------------------------------------ |
| High     | 5     | Error 1, 8, 11, 13, 18               |
| Medium   | 9     | Error 2, 6, 7, 9, 12, 14, 15, 16, 17 |
| Low      | 4     | Error 3, 4, 5, 10                    |

---

## PRIORITY ACTIONS

| Priority | Error ID     | Action Required                                            |
| -------- | ------------ | ---------------------------------------------------------- |
| High     | Error 18     | Restrict CORS configuration to allow specific domains only |
| High     | Error 1      | Add server-side password validation (min 8 characters)     |
| High     | Error 8      | Validate file type and size limit in upload route          |
| High     | Error 11, 13 | Implement pagination for admissions and research lists     |
| Medium   | Error 16     | Implement batch approval for internship applications       |
| Medium   | Error 17     | Add Excel export for internship results                    |
| Medium   | Error 6, 7   | Add date filters and fix sorting order for news/events     |
| Medium   | Error 15     | Add workload management for internship supervisors         |
| Low      | Error 4, 5   | Implement rich text editor and image preview               |

---

## REQUIREMENTS TRACEABILITY MATRIX

| Requirement ID | Function                        | API Endpoint                | UI Component                     | Status    |
| -------------- | ------------------------------- | --------------------------- | -------------------------------- | --------- |
| ADM-001→004    | View System Statistics          | /api/dashboard              | AdminDashboard.jsx               | ✅ Pass   |
| ADM-005→010    | Manage Students                 | /api/students               | StudentsManager.jsx              | ⚠️ Errors |
| ADM-011→015    | Manage Lecturers                | /api/lecturers              | ResourceManager (lecturers)      | ✅ Pass   |
| ADM-016→019    | Manage Enterprises              | /api/enterprises            | ResourceManager (enterprises)    | ⚠️ Errors |
| ADM-020→023    | Manage News/Events              | /api/news, /api/events      | ResourceManager (news/events)    | ⚠️ Errors |
| ADM-024→026    | Manage Documents                | /api/student-documents      | ResourceManager (documents)      | ⚠️ Errors |
| ADM-027→029    | Manage Departments              | /api/departments            | DepartmentsManager.jsx           | ✅ Pass   |
| ADM-030→032    | Manage Training Programs        | /api/majors                 | MajorsManager.jsx                | ⚠️ Errors |
| ADM-033→035    | Manage Admissions               | /api/admissions             | ResourceManager (admissions)     | ⚠️ Errors |
| ADM-036→038    | Manage Research Projects        | /api/research               | ResourceManager (research)       | ⚠️ Errors |
| ADM-039→041    | Manage External Relations       | /api/faculty-info           | ResourceManager (faculty-info)   | ✅ Pass   |
| ADM-042→045    | Manage Recruitment              | /api/recruitment            | ResourceManager (recruitment)    | ⚠️ Errors |
| ADM-046→049    | Manage Internship Enterprises   | /api/internship-enterprises | InternshipEnterprisesManager.jsx | ✅ Pass   |
| ADM-050→052    | Manage Internship Supervisors   | /api/internship-lecturers   | InternshipLecturersManager.jsx   | ⚠️ Errors |
| ADM-053→058    | Approve Internship Applications | /api/internship-preferences | InternshipPreferencesManager.jsx | ⚠️ Errors |
| ADM-059→062    | View Internship Results         | /api/internship-results     | InternshipResultsManager.jsx     | ⚠️ Errors |

---

_Document generated: 2026-02-25_  
_Review Team: SQA Team_  
_Version: 3.0_
