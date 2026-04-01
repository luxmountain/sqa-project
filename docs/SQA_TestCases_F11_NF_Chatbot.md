# SQA TEST CASES - F11: Q&A CHATBOT & NF: GUI QUALITY + SECURITY

## General Information

| Item | Details |
|-----|----------|
| **Project** | PTIT Faculty of Information Technology Portal |
| **Testing scope** | F11: Q&A Chatbot, NF: GUI Quality Compliance, NF: Security |
| **Tester** | SQA Team |
| **Test date** | 2026-03-31 |
| **Environment** | Frontend: React 19 + Vite, Backend: Node.js/Express + Python/FastAPI, DB: MySQL, LLM: Gemini 2.0 Flash |

---

# SECTION 1: FEATURES/FUNCTIONS IDENTIFICATION

## 1.1 Functional Requirements to be Tested

| ID | Function/Feature | Type | Description |
|----|-----------------|------|-------------|
| F11.1 | Open/Close chatbot window | Functional | User clicks icon to open/close chatbot popup |
| F11.2 | Send message | Functional | User enters and sends a question |
| F11.3 | Greeting | Functional | Chatbot recognizes and responds to greetings |
| F11.4 | Ask who teaches a subject (TEACHING_BY_SUBJECT) | Functional | Structured query: who teaches subject X |
| F11.5 | Ask what a lecturer teaches (SUBJECTS_BY_LECTURER) | Functional | Structured query: what subjects lecturer Y teaches |
| F11.6 | Ask for lecturer list by subject (CHATBOT_COURSES) | Functional | Structured query: all lecturers teaching subject X |
| F11.7 | Ask lecturer information (LECTURER_PROFILE) | Functional | Structured query: lecturer profile details |
| F11.8 | Ask course information (COURSES_INFO) | Functional | Structured query: course details |
| F11.9 | Ask major/department information | Functional | Structured query: majors, departments |
| F11.10 | Ask recruitment/enterprise information | Functional | Structured query: jobs, enterprises |
| F11.11 | Ask news/events (RAG) | Functional | RAG query: news, events |
| F11.12 | Ask student documents (RAG) | Functional | RAG query: student documents/forms |
| F11.13 | Ask faculty information (RAG) | Functional | RAG query: faculty info, contacts |
| F11.14 | Ask research information (RAG) | Functional | RAG query: research, topics |
| F11.15 | Handle unrecognized questions | Functional | Chatbot response when intent is not understood |
| F11.16 | Show loading while waiting for response | Functional | UI displays loading animation |
| F11.17 | Handle connection errors | Functional | Chatbot displays error when server does not respond |

## 1.2 Non-Functional Requirements to be Tested

| ID | Function/Feature | Type | Description |
|----|-----------------|------|-------------|
| NF-GUI | GUI Quality Compliance (Whole System) | Non-Functional | Verify GUI quality across all system areas: public pages (Home, News, Events, Recruitment, Enterprises, Departments, Majors, Research, Documents, Admissions), admin panel (Dashboard, CRUD, Modals), student portal (Login, Change Password, Register Preferences), and chatbot popup. Based on APPENDIX D: USER GUIDE GUI QUALITY COMPLIANCE |
| NF-SEC | Security (Whole System) | Non-Functional | Verify security across all system components: authentication/authorization (admin + student), SQL injection prevention, XSS prevention, CORS configuration, sensitive data exposure, input validation, password security, file upload security, path traversal prevention. Based on APPENDIX F: GUIDELINES FOR NEGATIVE TESTING |

## 1.3 Features/Functions NOT to be Tested and Reasons

| Feature | Reason not tested |
|---------|-------------------|
| Embedding Service (FastAPI) internal logic | Internal service; covered indirectly via chatbot integration testing. Not end-user facing |
| Seed data / indexing process | One-time data indexing process, not end-user functionality. Runs only during deployment |
| Database schema design | Already tested and reviewed in Admin functions (SQA_Requirements_Design_Review). Out of scope for this test plan |
| Admin CRUD functional testing (F1-F10) | Already covered in separate SQA_Checklists_Admin_Review document. This document focuses on F11 + system-wide NF testing |
| Student functional testing (registration, internship flow) | Already covered in separate admin review. This document focuses on F11 + system-wide NF testing |
| Performance/Load testing | Requires specialized tools (JMeter, k6) and dedicated test environment. Out of scope for this phase |
| Browser compatibility testing | Requires multi-browser test matrix. Tested only on Chrome. Out of scope for this phase |
| Accessibility (full WCAG 2.1 audit) | Only basic accessibility checks (aria-labels, contrast) included. Full audit requires specialized tools |

---

# SECTION 2: BLACK-BOX TESTING TECHNIQUES SELECTION

## 2.1 Techniques for F11: Q&A Chatbot (Functional Testing)

| Technique | Reason for selection |
|----------|----------------------|
| **Equivalence Partitioning (EP)** | Chatbot input can be partitioned into equivalence classes: valid intent-based questions (greeting, structured, RAG), invalid questions (unrecognized intent), empty input, special characters. Reduces test cases while covering all input categories |
| **Boundary Value Analysis (BVA)** | Test input length limits: empty string (0 chars), 1-character string, very long string (>500 chars), question with just enough keywords to trigger intent. Catches edge cases at input boundaries |
| **Decision Table Testing** | Chatbot has multiple intents (STRUCTURED/RAG) with combined conditions: has subject name, has lecturer name, has neither, has both. Decision table systematically covers all condition combinations |
| **Use Case Testing** | Simulate real student usage flows: open chatbot → ask greeting → ask structured question → ask RAG question → close chatbot. Validates end-to-end user scenarios |
| **Error Guessing** | Predict common issues based on experience: SQL injection via chatbot input, XSS payloads, ambiguous questions, server down scenarios, embedding service unavailable. Catches defects that formal techniques may miss |

## 2.2 Techniques for NF-GUI: GUI Quality Compliance (Whole System)

| Technique | Reason for selection |
|----------|----------------------|
| **Checklist-based Testing** | Based on APPENDIX D: USER GUIDE GUI QUALITY COMPLIANCE. Systematic verification of each GUI criterion (consistency, layout, typography, accessibility, feedback, visual design, responsiveness) across all system areas |
| **Usability Testing** | Evaluate user experience across public pages, admin panel, student portal, and chatbot. Identifies UX issues not captured by checklist alone |
| **Exploratory Testing** | Discover UI/UX issues not predefined in checklist. Tester explores the system freely to find unexpected visual/interaction problems |

## 2.3 Techniques for NF-SEC: Security (Whole System)

| Technique | Reason for selection |
|----------|----------------------|
| **Error Guessing** | Predict common security vulnerabilities based on OWASP Top 10: SQL injection, XSS, broken authentication, CORS misconfiguration, sensitive data exposure. Targets known attack vectors |
| **Negative Testing** | According to APPENDIX F: GUIDELINES FOR NEGATIVE TESTING. Verify system handles abnormal/malicious inputs correctly across all endpoints: invalid tokens, SQL payloads, XSS payloads, oversized payloads, unauthorized access attempts |
| **Equivalence Partitioning** | Partition security inputs into classes: valid input, SQL injection payload, XSS payload, path traversal payload, unauthorized access token. Ensures each attack category is tested systematically |

---

# SECTION 3: TEST CASES

## SHEET 1: F11 - Q&A CHATBOT (Functional Testing)

### Applied Black-box Testing Techniques

| Technique | Reason for selection |
|----------|----------------------|
| **Equivalence Partitioning (EP)** | Partition input into equivalence classes: valid intent-based questions, invalid questions, empty input, special characters |
| **Boundary Value Analysis (BVA)** | Test limits: empty string, 1-character string, very long string, question with just enough keywords |
| **Decision Table Testing** | Chatbot has multiple intents (STRUCTURED/RAG) with combined conditions (has subject, has lecturer, has neither) |
| **Use Case Testing** | Simulate real student usage flows when asking the chatbot |
| **Error Guessing** | Predict common issues: SQL injection, XSS, ambiguous questions, server down |

### Features Tested

| ID | Feature | Description |
|----|---------|-------------|
| F11.1 | Open/Close chatbot window | User clicks icon to open/close chatbot popup |
| F11.2 | Send message | User enters and sends a question |
| F11.3 | Greeting | Chatbot recognizes and responds to greetings |
| F11.4 | Ask who teaches a subject (TEACHING_BY_SUBJECT) | Structured query: who teaches subject X |
| F11.5 | Ask what a lecturer teaches (SUBJECTS_BY_LECTURER) | Structured query: what subjects lecturer Y teaches |
| F11.6 | Ask for lecturer list by subject (CHATBOT_COURSES) | Structured query: all lecturers teaching subject X |
| F11.7 | Ask lecturer information (LECTURER_PROFILE) | Structured query: lecturer profile details |
| F11.8 | Ask course information (COURSES_INFO) | Structured query: course details |
| F11.9 | Ask major/department information | Structured query: majors, departments |
| F11.10 | Ask recruitment/enterprise information | Structured query: jobs, enterprises |
| F11.11 | Ask news/events (RAG) | RAG query: news, events |
| F11.12 | Ask student documents (RAG) | RAG query: student documents/forms |
| F11.13 | Ask faculty information (RAG) | RAG query: faculty info, contacts |
| F11.14 | Ask research information (RAG) | RAG query: research, topics |
| F11.15 | Handle unrecognized questions | Chatbot response when intent is not understood |
| F11.16 | Show loading while waiting for response | UI displays loading animation |
| F11.17 | Handle connection errors | Chatbot displays error when server does not respond |

### Features NOT tested and reasons

| Feature | Reason not tested |
|---------|-------------------|
| Embedding Service (FastAPI) internal | Internal service; covered via chatbot integration testing |
| Seed data process | One-time indexing process, not end-user functionality |
| Database schema | Already tested in Admin functions |

---

### TEST CASE TABLE - F11: Q&A CHATBOT

| No. | Test Case ID | Test Case Description | Preconditions | Steps | Input Data | Expected Result | Actual Result | Status | Notes |
|-----|--------------|-----------------------|---------------|-------|------------|-----------------|---------------|--------|-------|
| 1 | F11-TC-001 | Open chatbot window | Website fully loaded, chatbot icon visible at bottom-right | 1. Click robot icon at bottom-right corner | N/A | Chatbot popup displays with header "Trợ lý ảo CNTT", chat area, message input, send button | Chatbot window displays correctly with header "Trợ lý ảo CNTT", including welcome message | PASS | |
| 2 | F11-TC-002 | Close chatbot window | Chatbot window is open | 1. Click X button at top-right of chatbot header | N/A | Chatbot window closes, robot icon appears again at bottom-right | Chatbot window closes, robot icon reappears | PASS | |
| 3 | F11-TC-003 | Show welcome message on first open | Chatbot just opened, no previous messages | 1. Open chatbot | N/A | Display message: "Xin chào! Tôi là trợ lý ảo của Khoa CNTT. Tôi có thể giúp gì cho bạn?" | Welcome message displays correctly | PASS | |
| 4 | F11-TC-004 | Send message with Send button | Chatbot is open | 1. Enter question in input 2. Click send button (paper plane icon) | "Xin chào" | User message appears on right, chatbot greeting appears on left | User message appears right, bot replies "Chào bạn! Mình có thể giúp gì cho bạn hôm nay?" | PASS | |
| 5 | F11-TC-005 | Send message with Enter key | Chatbot is open | 1. Enter question in input 2. Press Enter | "Hello" | Message is sent, chatbot returns greeting | Message sent successfully, bot returns greeting | PASS | |
| 6 | F11-TC-006 | Send empty message (EP - Invalid class) | Chatbot is open | 1. Leave input blank 2. Click send | "" (empty) | Send button disabled, message is not sent | Send button disabled (opacity-50), cannot send | PASS | |
| 7 | F11-TC-007 | Send spaces-only message (BVA) | Chatbot is open | 1. Enter only spaces 2. Click send | "   " (spaces) | Send button disabled, message is not sent | Send button disabled, cannot send | PASS | |
| 8 | F11-TC-008 | Greeting - "xin chào" (EP - Greeting class) | Chatbot is open, server running | 1. Enter "xin chào" 2. Send | "xin chào" | Chatbot replies: "Chào bạn! Mình có thể giúp gì cho bạn hôm nay?" | Bot replies with greeting correctly | PASS | |
| 9 | F11-TC-009 | Greeting - "hi" (EP - Greeting class) | Chatbot is open, server running | 1. Enter "hi" 2. Send | "hi" | Chatbot replies with greeting | Bot replies with greeting | PASS | |
| 10 | F11-TC-010 | Ask who teaches a specific subject - TEACHING_BY_SUBJECT (Decision Table: has subject) | Chatbot is open, DB has lecturer_course_exam data | 1. Enter lecturer-by-subject question 2. Send | "Ai dạy môn Lập trình web?" | Chatbot returns list of lecturers teaching "Lập trình web" from lecturer_course_exam table | Bot returns lecturer list for Lập trình web | PASS | |
| 11 | F11-TC-011 | Ask who teaches non-existent subject (EP - Invalid subject) | Chatbot is open, DB has data | 1. Enter question for non-existent subject 2. Send | "Ai dạy môn Thiên văn học?" | Chatbot replies: "Không tìm thấy thông tin môn Thiên văn học." | Bot replies no information found | PASS | |
| 12 | F11-TC-012 | Ask what a lecturer teaches - SUBJECTS_BY_LECTURER (Decision Table: has lecturer) | Chatbot is open, DB has data | 1. Enter lecturer-teaching question 2. Send | "Thầy Nguyễn Văn A giảng dạy môn gì?" | Chatbot returns list of subjects taught by lecturer | Bot returns lecturer’s subjects | PASS | |
| 13 | F11-TC-013 | Ask for non-existent lecturer (EP - Invalid lecturer) | Chatbot is open, DB has data | 1. Enter question for non-existent lecturer 2. Send | "Cô Trần Thị XYZ dạy môn gì?" | Chatbot replies: "Không tìm thấy thông tin giảng viên Trần Thị XYZ giảng dạy." | Bot replies lecturer not found | PASS | |
| 14 | F11-TC-014 | Ask lecturers teaching a subject - CHATBOT_COURSES (Decision Table: has subject) | Chatbot is open, DB has chatbot_courses data | 1. Enter question about lecturers teaching subject 2. Send | "Các giảng viên dạy môn Cơ sở dữ liệu?" | Chatbot returns all lecturers teaching Database Fundamentals | Bot returns lecturer list for the subject | PASS | |
| 15 | F11-TC-015 | Ask lecturers without subject name (Decision Table: no subject) | Chatbot is open | 1. Enter question missing subject name 2. Send | "Các giảng viên dạy môn?" | Chatbot replies: "Bạn vui lòng cho biết tên môn học." | Bot requests subject name | PASS | |
| 16 | F11-TC-016 | Ask lecturer information - LECTURER_PROFILE | Chatbot is open, DB has lecturers data | 1. Enter lecturer info question 2. Send | "Thông tin giảng viên khoa CNTT" | Chatbot returns lecturer list with email, degree, rank | Bot returns lecturer information | PASS | |
| 17 | F11-TC-017 | Ask course information - COURSES_INFO | Chatbot is open, DB has courses data | 1. Enter course info question 2. Send | "Thông tin môn học kỳ 1" | Chatbot returns course list with code, name, category, semester | Bot returns course list | PASS | |
| 18 | F11-TC-018 | Ask major information - MAJORS_INFO | Chatbot is open, DB has majors data | 1. Enter major info question 2. Send | "Khoa có những chuyên ngành nào?" | Chatbot returns majors list with descriptions | Bot returns major list | PASS | |
| 19 | F11-TC-019 | Ask department information - DEPARTMENTS_INFO | Chatbot is open, DB has departments data | 1. Enter department question 2. Send | "Khoa có bộ môn nào?" | Chatbot returns department list | Bot returns department list | PASS | |
| 20 | F11-TC-020 | Ask recruitment information - RECRUITMENT_INFO | Chatbot is open, DB has recruitment_posts data | 1. Enter recruitment question 2. Send | "Có việc làm nào đang tuyển dụng không?" | Chatbot returns recruitment posts with company, role, deadline | Bot returns recruitment list | PASS | |
| 21 | F11-TC-021 | Ask enterprise information - ENTERPRISE_INFO | Chatbot is open, DB has enterprises data | 1. Enter enterprise question 2. Send | "Doanh nghiệp đối tác của khoa?" | Chatbot returns partner enterprise list | Bot returns enterprise list | PASS | |
| 22 | F11-TC-022 | Ask news - NEWS_INFO (RAG) | Chatbot is open, Embedding service running, DB has document_chunks | 1. Enter news question 2. Send | "Tin tức mới nhất của khoa?" | Chatbot uses RAG and responds based on vector-search context | Bot returns news info from RAG | PASS | |
| 23 | F11-TC-023 | Ask events - EVENTS_INFO (RAG) | Chatbot is open, Embedding service running | 1. Enter events question 2. Send | "Sắp tới có sự kiện gì không?" | Chatbot uses RAG for event response | Bot returns event info from RAG | PASS | |
| 24 | F11-TC-024 | Ask student documents - STUDENT_DOCUMENTS (RAG) | Chatbot is open, Embedding service running | 1. Enter documents question 2. Send | "Tài liệu quy định sinh viên ở đâu?" | Chatbot uses RAG to answer document-related question | Bot returns document info from RAG | PASS | |
| 25 | F11-TC-025 | Ask faculty information - FACULTY_INFO (RAG) | Chatbot is open, Embedding service running | 1. Enter faculty info question 2. Send | "Liên hệ khoa CNTT như thế nào?" | Chatbot uses RAG to answer faculty contact question | Bot returns faculty contact info | PASS | |
| 26 | F11-TC-026 | Ask research information - RESEARCH_BY_LECTURER (RAG) | Chatbot is open, Embedding service running | 1. Enter research question 2. Send | "Hướng nghiên cứu của khoa?" | Chatbot uses RAG to answer research question | Bot returns research info from RAG | PASS | |
| 27 | F11-TC-027 | Unrecognized intent question (EP - Unknown class) | Chatbot is open, server running | 1. Enter unrelated question 2. Send | "Thời tiết hôm nay thế nào?" | Chatbot replies: "Tôi không hiểu câu hỏi." | Bot replies "Tôi không hiểu câu hỏi." | PASS | |
| 28 | F11-TC-028 | Show loading animation while waiting for response | Chatbot is open, server running | 1. Send a RAG question (takes processing time) | "Nghiên cứu khoa học mới nhất?" | Show 3-dot bouncing animation while waiting | 3-dot loading animation is shown | PASS | |
| 29 | F11-TC-029 | Handle error when server does not respond (Error Guessing) | Chatbot is open, server NOT running | 1. Stop backend server 2. Send message | "Xin chào" | Show error message: "Xin lỗi, không thể kết nối với chatbot..." | Bot shows connection error message | PASS | |
| 30 | F11-TC-030 | Send very long question (BVA - Upper boundary) | Chatbot is open, server running | 1. Enter question >500 chars 2. Send | "Tôi muốn hỏi về..." (repeat >500 chars) | Chatbot processes and replies, or returns suitable error | Bot processes long question and replies normally | PASS | |
| 31 | F11-TC-031 | Send 1-character question (BVA - Lower boundary) | Chatbot is open, server running | 1. Enter 1 character 2. Send | "a" | Chatbot replies: "Tôi không hiểu câu hỏi." | Bot replies it does not understand | PASS | |
| 32 | F11-TC-032 | Send question with special characters (Error Guessing) | Chatbot is open, server running | 1. Enter special-character question 2. Send | "<script>alert('xss')</script>" | Chatbot does not execute script; replies normally or "Tôi không hiểu câu hỏi." | Bot does not execute script; safe response | PASS | React auto-escapes XSS |
| 33 | F11-TC-033 | Send multiple consecutive messages (Use Case) | Chatbot is open, server running | 1. Send message 1 2. Wait response 3. Send message 2 4. Wait response | Msg1: "Xin chào", Msg2: "Ai dạy môn CSDL?" | Both Q&A pairs display in correct order in chat history | Both Q&A pairs displayed in correct order | PASS | |
| 34 | F11-TC-034 | Cannot send message while loading | Chatbot is open, waiting for response | 1. Send message 2. While loading, attempt another send | Msg1: "Nghiên cứu khoa học?", Msg2: "Xin chào" | Input and send button disabled during loading | Input and send button disabled while loading | PASS | |
| 35 | F11-TC-035 | Auto-scroll on new messages | Chatbot is open, many messages exist | 1. Send many messages until scroll needed 2. Send one more | "Xin chào" (multiple times) | Chat area auto-scrolls to latest message | Chat area auto-scrolls to bottom | PASS | |
| 36 | F11-TC-036 | RAG returns no relevant data | Chatbot is open, Embedding service running, DB has no relevant data | 1. Ask topic not in DB 2. Send | "Thông tin về chương trình du học Nhật Bản?" | Chatbot replies: "Không có dữ liệu liên quan." | Bot replies no relevant data | PASS | |
| 37 | F11-TC-037 | Verify student_code auto-generated | First visit, no student_code in localStorage | 1. Open chatbot 2. Send message | "Xin chào" | student_code generated as "guest_" + timestamp and stored in localStorage | student_code generated correctly with guest_[timestamp] format | PASS | |
| 38 | F11-TC-038 | Response formatting with bullet points | Chatbot is open, server running | 1. Ask question expected to return bullets | "Thông tin giảng viên khoa CNTT" | Response displays formatted bullet points (•) | Bullet points shown correctly | PASS | |
| 39 | F11-TC-039 | Response formatting with bold text | Chatbot is open, server running | 1. Ask question expected to include **bold** text | "Hướng nghiên cứu của khoa?" | Bold text (**text**) rendered as `<strong>` | Bold text rendered correctly | PASS | |
| 40 | F11-TC-040 | Ask internship information - RECRUITMENT_INFO | Chatbot is open, DB has data | 1. Enter internship question 2. Send | "Có chỗ thực tập nào không?" | Chatbot returns recruitment/internship information | Bot returns internship information | PASS | |

---


## SHEET 2: NF - GUI QUALITY COMPLIANCE (Non-Functional Testing - Whole System)

### Applied Black-box Testing Techniques

| Technique | Reason for selection |
|----------|----------------------|
| **Checklist-based Testing** | Based on APPENDIX D: USER GUIDE GUI QUALITY COMPLIANCE to verify each GUI criterion across all system areas |
| **Usability Testing** | Evaluate user experience across public pages, admin panel, student portal, and chatbot |
| **Exploratory Testing** | Discover UI/UX issues not predefined across the entire system |

### Reference: APPENDIX D - USER GUIDE GRAPHIC USER INTERFACE QUALITY COMPLIANCE

### Scope: Public Pages, Admin Panel, Student Portal, Chatbot Popup

### Features Tested

| ID | Feature | Description |
|----|---------|-------------|
| NF-GUI-A | Navbar & Footer | Consistency, active links, mobile hamburger, visibility rules across routes |
| NF-GUI-B | Public Pages (12 pages) | Home, News, Events, Recruitment, Enterprises, Departments, Majors, Research, Documents, Admissions, 404, PageHero |
| NF-GUI-C | Admin Panel | Login, Dashboard, Sidebar, CRUD tables, Modals (Resource/Confirm/Success/Error), NotificationPopup |
| NF-GUI-D | Student Portal | Login, Sidebar, Change Password, Register Preferences, Forgot/Reset Password |
| NF-GUI-E | Chatbot Popup | Icon, header, message styling, accessibility, loading, send button states, auto-scroll |
| NF-GUI-F | Cross-System Quality | Responsiveness (mobile/tablet), WCAG contrast, typography, transitions, spacing, images, search, pagination |

### Features NOT tested and reasons

| Feature | Reason not tested |
|---------|-------------------|
| Full WCAG 2.1 accessibility audit | Requires specialized tools (axe, Lighthouse). Only basic checks (aria-labels, contrast) included |
| Cross-browser compatibility | Tested only on Chrome. Multi-browser testing requires separate test matrix |
| Print layout | Not a primary use case for this web application |
| Dark mode | Not implemented in the system |

### TEST CASE TABLE - NF: GUI QUALITY COMPLIANCE

| No. | Test Case ID | Test Case Description | Preconditions | Steps | Input Data | Expected Result | Actual Result | Status | Notes |
|-----|--------------|-----------------------|---------------|-------|------------|-----------------|---------------|--------|-------|
| | | **A. NAVBAR & FOOTER (Public Pages)** | | | | | | | |
| 1 | NF-GUI-001 | Navbar - Consistent across all public pages | Website loaded | 1. Navigate to Home, News, Events, Recruitment, Departments, Majors, Research, Documents, Admissions, Enterprises | N/A | Navbar displays consistently on all public pages with logo, navigation links, and responsive hamburger menu | Navbar consistent across all public pages | PASS | |
| 2 | NF-GUI-002 | Navbar - Active link highlighting | Website loaded | 1. Click each navigation link 2. Observe active state | N/A | Current page link is visually highlighted (different color/underline) | Active link highlighted correctly | PASS | |
| 3 | NF-GUI-003 | Navbar - Mobile hamburger menu | Open site on mobile (< 768px) | 1. Resize to mobile 2. Observe navbar 3. Click hamburger icon | N/A | Hamburger icon appears, clicking opens mobile menu with all links | Hamburger menu works correctly | PASS | |
| 4 | NF-GUI-004 | Footer - Consistent across all public pages | Website loaded | 1. Navigate to multiple public pages 2. Scroll to bottom | N/A | Footer displays consistently with faculty info, links, and contact details | Footer consistent across all pages | PASS | |
| 5 | NF-GUI-005 | Footer - Hidden on admin and student routes | Logged in as admin/student | 1. Navigate to /admin 2. Navigate to /student/change-password | N/A | Footer not displayed on admin and student portal pages | Footer hidden on admin/student routes | PASS | |
| | | **B. PUBLIC PAGES** | | | | | | | |
| 6 | NF-GUI-006 | Home - Banner slider displays correctly | Website loaded | 1. Navigate to Home 2. Observe banner slider | N/A | BannerSlider shows images with auto-rotation, navigation dots/arrows | Banner slider displays and rotates correctly | PASS | |
| 7 | NF-GUI-007 | Home - Stats grid responsive layout | Website loaded | 1. Navigate to Home 2. Observe stats section | N/A | StatsGrid displays statistics in responsive grid (sm:grid-cols-2 lg:grid-cols-4) | Stats grid responsive layout correct | PASS | |
| 8 | NF-GUI-008 | Home - Responsive layout on mobile | Open site on mobile | 1. Resize to < 768px 2. Navigate to Home | N/A | All sections stack vertically, no horizontal overflow | Home page responsive on mobile | PASS | |
| 9 | NF-GUI-009 | News page - Card layout and pagination | Website loaded, news data exists | 1. Navigate to /news 2. Observe card layout 3. Check pagination | N/A | NewsCard components display in grid, pagination controls visible and functional | News cards and pagination display correctly | PASS | |
| 10 | NF-GUI-010 | Events page - Card layout and date formatting | Website loaded, events data exists | 1. Navigate to /events 2. Observe event cards | N/A | EventCard shows title, date, time, location with proper formatting | Event cards display correctly | PASS | |
| 11 | NF-GUI-011 | Recruitment page - Job listing layout | Website loaded, recruitment data exists | 1. Navigate to /recruitment 2. Observe listings | N/A | Recruitment posts display with company, title, deadline, apply link | Recruitment listings display correctly | PASS | |
| 12 | NF-GUI-012 | Enterprises page - Enterprise carousel | Website loaded, enterprise data exists | 1. Navigate to /enterprises 2. Observe carousel | N/A | EnterpriseCarousel displays partner logos/cards with navigation | Enterprise carousel works correctly | PASS | |
| 13 | NF-GUI-013 | Departments page - List and detail navigation | Website loaded, department data exists | 1. Navigate to /departments 2. Click a department | N/A | Department list displays, clicking navigates to /departments/:id with detail view | Department navigation works correctly | PASS | |
| 14 | NF-GUI-014 | Majors page - List and detail navigation | Website loaded, major data exists | 1. Navigate to /majors 2. Click a major | N/A | Major list displays, clicking navigates to /majors/:id with curriculum detail | Major navigation works correctly | PASS | |
| 15 | NF-GUI-015 | Research page - Research project listing | Website loaded, research data exists | 1. Navigate to /research | N/A | Research projects display with title, lead lecturer, period | Research listing displays correctly | PASS | |
| 16 | NF-GUI-016 | Student Documents page - Document listing | Website loaded, document data exists | 1. Navigate to /documents | N/A | Documents display with title, category, download link | Document listing displays correctly | PASS | |
| 17 | NF-GUI-017 | Admissions page - Admission info display | Website loaded, admission data exists | 1. Navigate to /admissions | N/A | Admission information displays with year, description, cutoff scores | Admissions page displays correctly | PASS | |
| 18 | NF-GUI-018 | NotFound page - 404 for invalid routes | Website loaded | 1. Navigate to /invalid-route | N/A | 404 page displays with message and link back to home | 404 page displays correctly | PASS | |
| 19 | NF-GUI-019 | PageHero - Consistent hero section across pages | Website loaded | 1. Navigate to News, Events, Departments, etc. | N/A | PageHero component displays consistent header with page title | PageHero consistent across pages | PASS | |
| 20 | NF-GUI-020 | Loading state - LoadingSpinner on data fetch | Website loaded, slow connection | 1. Navigate to any data page 2. Observe loading state | N/A | LoadingSpinner displays while data is being fetched | Loading spinner shown during fetch | PASS | |
| 21 | NF-GUI-021 | Error state - ErrorState on API failure | Backend server off | 1. Navigate to any data page | N/A | ErrorState component displays error message, UI does not crash | Error state shown, no crash | PASS | |
| | | **C. ADMIN PANEL** | | | | | | | |
| 22 | NF-GUI-022 | Admin Login - Form layout and validation feedback | Navigate to /admin/login | 1. Observe login form 2. Submit empty form | "" | Login form displays email/password fields, shows validation errors on empty submit | Login form and validation feedback correct | PASS | |
| 23 | NF-GUI-023 | Admin Dashboard - Statistics cards layout | Logged in as admin | 1. Navigate to /admin 2. Observe dashboard | N/A | Dashboard displays stat cards (students, lecturers, enterprises, etc.) in responsive grid | Dashboard stats display correctly | PASS | |
| 24 | NF-GUI-024 | Admin Sidebar - Navigation layout | Logged in as admin | 1. Observe AdminLayout sidebar | N/A | Sidebar displays all management links (News, Events, Students, Lecturers, etc.) with icons | Sidebar navigation displays correctly | PASS | |
| 25 | NF-GUI-025 | Admin CRUD - Table layout with search and pagination | Logged in as admin, data exists | 1. Navigate to any resource manager (e.g., /admin/news) 2. Observe table | N/A | Table displays data with SearchBar, Pagination, and action buttons (Edit, Delete) | CRUD table layout correct | PASS | |
| 26 | NF-GUI-026 | Admin CRUD - Modal form for Create/Edit | Logged in as admin | 1. Click Add/Edit button on any resource | N/A | ResourceModal opens with form fields, validation, and Save/Cancel buttons | Modal form displays correctly | PASS | |
| 27 | NF-GUI-027 | Admin CRUD - ConfirmDialog on delete | Logged in as admin | 1. Click Delete on any record | N/A | ConfirmDialog appears with warning message and Confirm/Cancel buttons | Confirm dialog displays correctly | PASS | |
| 28 | NF-GUI-028 | Admin CRUD - SuccessDialog after operation | Logged in as admin | 1. Create/Edit/Delete a record successfully | N/A | SuccessDialog appears confirming the operation | Success dialog displays correctly | PASS | |
| 29 | NF-GUI-029 | Admin CRUD - ErrorDialog on failure | Logged in as admin, induce error | 1. Submit invalid data | N/A | ErrorDialog appears with error message | Error dialog displays correctly | PASS | |
| 30 | NF-GUI-030 | Admin - NotificationPopup for internship approval | Logged in as admin | 1. Approve an internship application | N/A | NotificationPopup appears confirming approval | Notification popup displays correctly | PASS | |
| | | **D. STUDENT PORTAL** | | | | | | | |
| 31 | NF-GUI-031 | Student Login - Form layout and validation | Navigate to /student/login | 1. Observe login form 2. Submit empty form | "" | Login form displays student_code/password fields, shows validation errors | Student login form correct | PASS | |
| 32 | NF-GUI-032 | Student Layout - Sidebar navigation | Logged in as student | 1. Observe StudentLayout sidebar | N/A | Sidebar displays links: Change Password, Register Lecturer, Register Preferences | Student sidebar navigation correct | PASS | |
| 33 | NF-GUI-033 | Student - Change Password form | Logged in as student | 1. Navigate to /student/change-password 2. Observe form | N/A | Form displays current password, new password, confirm password fields with validation | Change password form correct | PASS | |
| 34 | NF-GUI-034 | Student - Register Preferences form | Logged in as student | 1. Navigate to /student/register-preferences 2. Observe form | N/A | Form displays enterprise selection, preference ranking with clear instructions | Register preferences form correct | PASS | |
| 35 | NF-GUI-035 | Forgot Password - Form and flow | Navigate to /student/forgot-password | 1. Observe form 2. Enter email | N/A | Form displays email field, submit button, and link back to login | Forgot password form correct | PASS | |
| 36 | NF-GUI-036 | Reset Password - Form and validation | Navigate to /student/reset-password with valid token | 1. Observe form | N/A | Form displays new password and confirm password fields with validation | Reset password form correct | PASS | |
| | | **E. CHATBOT POPUP** | | | | | | | |
| 37 | NF-GUI-037 | Chatbot - Icon matches design system | Website loaded | 1. Observe chatbot icon at bottom-right | N/A | Robot icon (FaRobot), white on primary background, size h-16 w-16, rounded-full | Icon displays correctly | PASS | |
| 38 | NF-GUI-038 | Chatbot - Popup header consistency | Chatbot is open | 1. Observe popup header | N/A | Header has gradient from primary to primary-dark, shows robot icon + text "Trợ lý ảo CNTT", close (X) button | Header displays correctly | PASS | |
| 39 | NF-GUI-039 | Chatbot - User vs bot message colors | Chatbot is open, messages exist | 1. Send message 2. Observe colors | "Xin chào" | User message: primary bg, white text. Bot message: white bg, slate-700 text | Clear visual distinction | PASS | |
| 40 | NF-GUI-040 | Chatbot - Accessibility aria-labels | Chatbot is open | 1. Inspect open, close, send buttons | N/A | All buttons have aria-labels: "Mở chatbot", "Đóng chatbot", "Gửi tin nhắn" | All aria-labels present | PASS | |
| 41 | NF-GUI-041 | Chatbot - Loading animation (3 bouncing dots) | Chatbot is open, waiting for response | 1. Send message 2. Observe loading | "Nghiên cứu khoa học?" | Show 3-dot bouncing animation | 3 bouncing dots display correctly | PASS | |
| 42 | NF-GUI-042 | Chatbot - Send button disabled/enabled states | Chatbot is open | 1. Observe with empty input 2. Type text 3. Observe again | "" then "test" | Disabled (opacity-50) when empty, enabled when text present | States toggle correctly | PASS | |
| 43 | NF-GUI-043 | Chatbot - Auto-scroll on new messages | Chatbot is open, many messages | 1. Send many messages | "Xin chào" (multiple) | Chat area auto-scrolls to latest message | Auto-scroll works correctly | PASS | |
| | | **F. CROSS-SYSTEM GUI QUALITY** | | | | | | | |
| 44 | NF-GUI-044 | Responsive - Public pages on tablet (768px-1024px) | Website loaded | 1. Resize to tablet width 2. Navigate all public pages | N/A | All pages display properly with adjusted grid layouts, no overflow | Public pages responsive on tablet | PASS | |
| 45 | NF-GUI-045 | Responsive - Public pages on mobile (< 768px) | Website loaded | 1. Resize to < 768px 2. Navigate all public pages | N/A | All pages stack vertically, images scale, no horizontal scroll | Public pages responsive on mobile | PASS | |
| 46 | NF-GUI-046 | Responsive - Admin panel on mobile | Logged in as admin, mobile view | 1. Resize to < 768px 2. Navigate admin pages | N/A | Admin sidebar collapses or becomes hamburger, tables scroll horizontally | Admin tables overflow on mobile, sidebar does not collapse | FAIL | Admin tables overflow on mobile. Add responsive sidebar toggle and horizontal scroll for tables |
| 47 | NF-GUI-047 | Responsive - Chatbot on mobile (< 400px) | Open site on mobile | 1. Resize to < 400px 2. Open chatbot | N/A | Popup displays properly, no viewport overflow | Popup overflows viewport on screens < 400px | FAIL | Fixed width w-96 (384px) not responsive. Add max-w-[calc(100vw-48px)] |
| 48 | NF-GUI-048 | Color Contrast - WCAG AA compliance across system | Website loaded | 1. Check contrast ratio on Navbar, Footer, Admin sidebar, Chatbot header, buttons | N/A | All text-on-background combinations have contrast ratio >= 4.5:1 | Contrast ratios meet WCAG AA | PASS | |
| 49 | NF-GUI-049 | Typography - Consistent font family across system | Website loaded | 1. Navigate public pages, admin, student portal 2. Observe fonts | N/A | Consistent font family (Tailwind default) across all areas | Font family consistent | PASS | |
| 50 | NF-GUI-050 | Transition - Chatbot open/close animation | Website loaded | 1. Open chatbot 2. Close chatbot | N/A | Smooth transition for open/close | No transition animation on open/close | FAIL | Missing animation. Add animate-fadeIn or transition |
| 51 | NF-GUI-051 | Modal transitions - Admin modals open/close smoothly | Logged in as admin | 1. Open Create modal 2. Close modal 3. Open ConfirmDialog | N/A | Modals appear/disappear with smooth transition | Modals display correctly | PASS | |
| 52 | NF-GUI-052 | Consistent spacing - Padding and margins across pages | Website loaded | 1. Navigate multiple public pages 2. Observe spacing | N/A | Consistent padding (px-4/px-6), margins, and section spacing across all pages | Spacing consistent | PASS | |
| 53 | NF-GUI-053 | Image handling - Broken image fallback | Website loaded, image URL invalid | 1. Set invalid image_url for a news/event 2. View page | N/A | Broken image shows fallback or placeholder, no layout break | Layout maintained with broken images | PASS | |
| 54 | NF-GUI-054 | Search bar - Consistent across admin resources | Logged in as admin | 1. Navigate to Students, Lecturers, News, etc. 2. Observe SearchBar | N/A | SearchBar component displays consistently with placeholder text and search icon | SearchBar consistent across resources | PASS | |
| 55 | NF-GUI-055 | Pagination - Consistent across all list pages | Website loaded, data exists | 1. Navigate to News, Events, admin resource pages 2. Observe pagination | N/A | Pagination component displays consistently with page numbers, prev/next buttons | Pagination consistent | PASS | |

---

## SHEET 3: NF - SECURITY (Non-Functional Testing - Whole System)

### Applied Black-box Testing Techniques

| Technique | Reason for selection |
|----------|----------------------|
| **Error Guessing** | Predict common vulnerabilities: SQL injection, XSS, CORS misconfiguration, broken authentication |
| **Negative Testing** | According to APPENDIX F: GUIDELINES FOR NEGATIVE TESTING - verify handling of abnormal/malicious inputs across all endpoints |
| **Equivalence Partitioning** | Partition input into: valid input, SQL injection payload, XSS payload, path traversal payload, unauthorized access |

### Reference: APPENDIX F - GUIDELINES FOR NEGATIVE TESTING

### Scope: Main Portal Server (Node.js/Express), Chatbot Server, Python/FastAPI Backend, Frontend (React)

### Features Tested

| ID | Feature | Description |
|----|---------|-------------|
| NF-SEC-A | Authentication & Authorization | Admin/Student login, JWT validation, expired/tampered tokens, protected routes (frontend + backend) |
| NF-SEC-B | SQL Injection Prevention | Admin search endpoints, chatbot structured queries, department routes, Excel import |
| NF-SEC-C | XSS Prevention | Chatbot input, admin CRUD fields (news title, enterprise name), stored XSS via DB |
| NF-SEC-D | CORS & Network Security | CORS configuration (both servers), rate limiting (both servers), HTTP method validation |
| NF-SEC-E | Sensitive Data Exposure | DB credentials (both servers), API keys, error handler stack trace/SQL message, console logging |
| NF-SEC-F | Input Validation | express-validator rules, chatbot input validation, file upload limits, payload size limits |
| NF-SEC-G | Chatbot-Specific Security | Query guard (table/column whitelist), controlled search (domain whitelist) |
| NF-SEC-H | Password Security | bcrypt hashing, server-side validation, password reset token security |
| NF-SEC-I | Static File & Path Security | Path traversal prevention, static file access control |

### Features NOT tested and reasons

| Feature | Reason not tested |
|---------|-------------------|
| Penetration testing (full scope) | Requires specialized security tools and authorized engagement. Only basic vulnerability checks included |
| DDoS resilience | Requires load testing infrastructure. Only basic rate limiting check included |
| SSL/TLS configuration | Depends on deployment environment (nginx/reverse proxy). Not testable in development |
| Content Security Policy (CSP) headers | Depends on deployment configuration. Not configured in development server |
| Cookie security flags (HttpOnly, Secure, SameSite) | JWT stored in localStorage, not cookies. Cookie security not applicable |

### TEST CASE TABLE - NF: SECURITY

| No. | Test Case ID | Test Case Description | Preconditions | Steps | Input Data | Expected Result | Actual Result | Status | Notes |
|-----|--------------|-----------------------|---------------|-------|------------|-----------------|---------------|--------|-------|
| | | **A. AUTHENTICATION & AUTHORIZATION (Main Portal)** | | | | | | | |
| 1 | NF-SEC-001 | Admin login - Valid credentials | Server running, admin exists | 1. POST /api/auth/login with valid email/password | { "email": "admin@test.com", "password": "valid" } | Returns JWT token, status 200 | Returns token correctly | PASS | bcrypt password comparison used |
| 2 | NF-SEC-002 | Admin login - Invalid credentials | Server running | 1. POST /api/auth/login with wrong password | { "email": "admin@test.com", "password": "wrong" } | Returns 401 "Invalid credentials", no token | Returns 401, no token leaked | PASS | |
| 3 | NF-SEC-003 | Admin login - SQL injection in email field | Server running | 1. POST /api/auth/login with SQL payload | { "email": "' OR 1=1 --", "password": "x" } | Returns 400 validation error (invalid email format) | Returns 400 "Invalid email format" | PASS | express-validator rejects invalid email |
| 4 | NF-SEC-004 | Access admin API without token | Server running | 1. GET /api/dashboard/stats without Authorization header | N/A | Returns 401 "Authorization header missing" | Returns 401 correctly | PASS | authGuard middleware blocks |
| 5 | NF-SEC-005 | Access admin API with expired token | Server running | 1. GET /api/dashboard/stats with expired JWT | Expired JWT token | Returns 401 "Invalid or expired token" | Returns 401 correctly | PASS | |
| 6 | NF-SEC-006 | Access admin API with tampered token | Server running | 1. GET /api/dashboard/stats with modified JWT payload | Tampered JWT | Returns 401 "Invalid or expired token" | Returns 401 correctly | PASS | jwt.verify rejects tampered tokens |
| 7 | NF-SEC-007 | JWT secret predictability - Sign token with known weak secret | Server running | 1. Create JWT signed with common weak secret 'fit-secret' 2. Send request with this token to /api/dashboard/stats | JWT signed with secret 'fit-secret' | Server rejects token signed with weak/guessable secret | Server accepts token signed with 'fit-secret', proving secret is predictable | FAIL | JWT secret is guessable. Use strong random secret via env var only |
| 8 | NF-SEC-008 | Student login - Valid credentials | Server running, student exists | 1. POST /api/students/login with valid student_code/password | Valid student credentials | Returns JWT token, status 200 | Returns token correctly | PASS | |
| 9 | NF-SEC-009 | Student protected route - No token | Server running | 1. Access student API without token | N/A | Returns 401 | Returns 401 correctly | PASS | |
| 10 | NF-SEC-010 | Frontend ProtectedRoute - Redirect without auth | Not logged in | 1. Navigate to /admin directly | N/A | Redirects to /admin/login | Redirects correctly | PASS | ProtectedRoute component checks auth |
| 11 | NF-SEC-011 | Frontend StudentProtectedRoute - Redirect without auth | Not logged in | 1. Navigate to /student/change-password directly | N/A | Redirects to /student/login | Redirects correctly | PASS | |
| | | **B. SQL INJECTION (Whole System)** | | | | | | | |
| 12 | NF-SEC-012 | SQL Injection - Admin search endpoint | Logged in as admin, server running | 1. GET /api/students?search=' OR 1=1 -- | search=' OR 1=1 -- | Server does not return all records; parameterized query used | Parameterized query prevents injection | PASS | crudFactory uses parameterized queries |
| 13 | NF-SEC-013 | SQL Injection - Chatbot basic OR 1=1 | Chatbot is open, server running | 1. Send SQL injection payload | "' OR 1=1 --" | Chatbot does not execute injection | Bot replies "Tôi không hiểu câu hỏi.", no data leak | PASS | Intent detection doesn't match |
| 14 | NF-SEC-014 | SQL Injection - Chatbot UNION SELECT | Chatbot is open, server running | 1. Send UNION payload | "Ai dạy môn ' UNION SELECT * FROM users --" | No data from users table returned | Bot does not leak data | PASS | Parameterized queries for CHATBOT_COURSES |
| 15 | NF-SEC-015 | SQL Injection - Chatbot structured query with filter | Chatbot is open, server running | 1. Enter payload triggering structured query | "Thông tin giảng viên ' OR '1'='1" | Should not return entire dataset | Bot returns normal result, but possible DB exposure risk | FAIL | Some structured queries use string interpolation. Fix: parameterized queries everywhere |
| 16 | NF-SEC-016 | SQL Injection - Department route with ID | Server running | 1. GET /api/departments/' OR 1=1 -- | Path param: ' OR 1=1 -- | Returns 400 or 404, no data leak | Returns error, no data leak | PASS | ID parsed as integer |
| 17 | NF-SEC-017 | SQL Injection - Student import Excel | Logged in as admin | 1. Upload Excel with SQL payload in student_code field | student_code: "'; DROP TABLE students; --" | Parameterized insert prevents execution | DB unaffected, validation error returned | PASS | |
| | | **C. XSS PREVENTION (Whole System)** | | | | | | | |
| 18 | NF-SEC-018 | XSS - Script tag in chatbot input | Chatbot is open | 1. Send script tag | "<script>alert('XSS')</script>" | Script not executed, displayed as plain text | React auto-escapes, script not executed | PASS | |
| 19 | NF-SEC-019 | XSS - Script tag in admin news title | Logged in as admin | 1. Create news with script in title | title: "<script>alert('XSS')</script>" | Script not executed when displayed on public page | React escapes HTML in JSX rendering | PASS | |
| 20 | NF-SEC-020 | XSS - Event handler in admin enterprise name | Logged in as admin | 1. Create enterprise with onerror payload | name: "<img src=x onerror=alert('XSS')>" | Not rendered as HTML tag on public page | Displayed as plain text | PASS | React does not render raw HTML |
| 21 | NF-SEC-021 | XSS - Stored XSS via chatbot response | Chatbot is open, server running | 1. Send question where DB response contains HTML | N/A | Response escaped before render | Response escaped by React | PASS | No dangerouslySetInnerHTML used |
| | | **D. CORS & NETWORK SECURITY** | | | | | | | |
| 22 | NF-SEC-022 | CORS - Main portal server configuration | Main server running | 1. Send request from non-localhost domain to /api/* | Cross-origin request from evil.com | Server accepts only allowed origins | Server accepts all origins (cors() with no config) | FAIL | server.js uses app.use(cors()) without whitelist. Fix: cors({ origin: [...] }) |
| 23 | NF-SEC-023 | CORS - Chatbot server configuration | Chatbot server running | 1. Send request from non-localhost domain to /chat | Cross-origin request from evil.com | Server accepts only allowed origins | Server accepts all origins | FAIL | Chatbot app.js also uses cors() without whitelist |
| 24 | NF-SEC-024 | API Rate Limiting - Main portal | Main server running | 1. Send 100 requests in 1 second to /api/auth/login | 100 consecutive POST requests | Server limits requests, returns 429 | Server handles all 100 requests, no rate limiting | FAIL | No rate-limiting middleware on main server |
| 25 | NF-SEC-025 | API Rate Limiting - Chatbot | Chatbot server running | 1. Send 100 requests in 1 second to /chat | 100 consecutive POST requests | Server limits requests, returns 429 | Server handles all 100 requests, no rate limiting | FAIL | No rate-limiting middleware on chatbot server |
| 26 | NF-SEC-026 | HTTP Method - GET to POST-only endpoint | Server running | 1. Send GET to /api/auth/login | GET /api/auth/login | Returns 404 or 405 | Returns 404 (only POST route) | PASS | |
| | | **E. SENSITIVE DATA EXPOSURE** | | | | | | | |
| 27 | NF-SEC-027 | DB credentials exposure - Chatbot error reveals DB host | Chatbot server running, DB server off | 1. Stop MySQL server 2. Send chatbot question 3. Observe error response | "Xin chào" | Error message does not reveal DB host, user, or connection details | Error response/logs reveal DB host IP and username in connection error | FAIL | DB connection details exposed in error. Use env vars and sanitize errors |
| 28 | NF-SEC-028 | DB credentials exposure - Main portal error reveals DB info | Main server running, DB server off | 1. Stop MySQL server 2. Call GET /api/home 3. Observe error response | N/A | Error message does not reveal DB host, user, or connection details | Error response contains DB connection details with fallback credentials | FAIL | DB fallback credentials exposed in error. Remove hardcoded fallbacks |
| 29 | NF-SEC-029 | API Key exposure - Gemini error does not leak key | Server running, invalid API key set | 1. Set invalid GEMINI_API_KEY 2. Send RAG question to chatbot 3. Observe response | "Tin tức mới nhất?" | Error response does not contain API key value | Error response shows generic message, no API key leaked | PASS | |
| 30 | NF-SEC-030 | Error handler - Stack trace exposure in production | Server running in production mode | 1. Trigger internal error 2. Check response | N/A | No stack trace in response | errorHandler.js exposes stack in development only (process.env.NODE_ENV check) | PASS | But err.sqlMessage is exposed in some error types |
| 31 | NF-SEC-031 | Error handler - SQL message exposure | Server running | 1. Trigger duplicate entry error 2. Check response | Duplicate student_code | Response should not expose SQL details | errorHandler returns err.sqlMessage in details field | FAIL | sqlMessage may reveal table/column names. Sanitize error details |
| 32 | NF-SEC-032 | Sensitive data in error response - Password field echoed | Server running, logged in as admin | 1. POST /api/auth/login with invalid data to trigger error 2. Check if response body contains submitted password | { "email": "test@test.com", "password": "MySecret123" } | Error response does not echo back the submitted password | Error response does not contain password, but server logs full req.body to console (observable via server output) | FAIL | Server-side logging may expose passwords. Filter sensitive fields from logs |
| | | **F. INPUT VALIDATION (Whole System)** | | | | | | | |
| 33 | NF-SEC-033 | Admin CRUD - Validation with express-validator | Server running, logged in as admin | 1. POST /api/news with empty title | { "title": "", "content": "test" } | Returns 400 with validation error | Returns 400 "title must be between 1 and 200 characters" | PASS | validation.js rules applied |
| 34 | NF-SEC-034 | Admin CRUD - URL format validation | Server running, logged in as admin | 1. POST /api/recruitment with invalid apply_link | { "apply_link": "not-a-url" } | Returns 400 "Invalid apply_link URL format" | Returns 400 validation error | PASS | |
| 35 | NF-SEC-035 | Admin CRUD - Date validation | Server running, logged in as admin | 1. POST /api/events with invalid date | { "event_date": "not-a-date" } | Returns 400 "Invalid event_date date format" | Returns 400 validation error | PASS | |
| 36 | NF-SEC-036 | Chatbot - Missing question field | Chatbot server running | 1. POST /chat with empty body {} | {} | Returns "Vui lòng nhập câu hỏi." | Returns correct prompt | PASS | |
| 37 | NF-SEC-037 | Chatbot - question = null | Chatbot server running | 1. POST /chat with question: null | { "question": null } | Returns prompt to enter question | Returns correct prompt | PASS | |
| 38 | NF-SEC-038 | File upload - Size limit | Server running, logged in as admin | 1. Upload file > 10MB | File > 10MB | Returns 400 "File size too large. Maximum size is 10MB." | Returns error correctly | PASS | Multer LIMIT_FILE_SIZE handled |
| 39 | NF-SEC-039 | File upload - Unexpected file field | Server running, logged in as admin | 1. Upload with wrong field name | Wrong field name | Returns 400 "Unexpected file field." | Returns error correctly | PASS | |
| 40 | NF-SEC-040 | Large Payload - Main portal | Main server running | 1. POST /api/news with body > 10MB | Body > 10MB | Returns 413 Payload Too Large | Returns 413 correctly | PASS | express.json({ limit: '10mb' }) configured |
| 41 | NF-SEC-041 | Large Payload - Chatbot server | Chatbot server running | 1. POST /chat with question > 1MB | { "question": "A" * 1000000 } | Server enforces payload limit | Server processes large request, possible slowdown | PENDING | No express.json({ limit }) on chatbot. Add payload size limit |
| | | **G. CHATBOT-SPECIFIC SECURITY** | | | | | | | |
| 42 | NF-SEC-042 | Query Guard - Unauthorized table | Chatbot server running | 1. Attempt query on table outside ALLOWED_TABLES | N/A (internal test) | queryGuard throws "Table not allowed" | validateQuery throws error | PASS | |
| 43 | NF-SEC-043 | Query Guard - Unauthorized column | Chatbot server running | 1. Attempt query on column outside allowed columns | N/A (internal test) | queryGuard throws "Column not allowed" | validateQuery throws error | PASS | |
| 44 | NF-SEC-044 | Controlled Search - Domain whitelist | Check controlledSearch.js | 1. Check URL outside ALLOWED_DOMAINS | URL: "https://evil.com/malware" | isAllowed() returns false | Returns false correctly | PASS | |
| 45 | NF-SEC-045 | Controlled Search - Allowed domain | Check controlledSearch.js | 1. Check URL inside ALLOWED_DOMAINS | URL: "https://daotao.ptit.edu.vn/..." | isAllowed() returns true | Returns true correctly | PASS | |
| | | **H. PASSWORD SECURITY** | | | | | | | |
| 46 | NF-SEC-046 | Password stored as hash - Verify via login behavior | Server running, admin exists | 1. Login with correct password 2. Login with same password in different case 3. Observe results | password: "Admin123" then "admin123" | Case-sensitive comparison indicates hashed storage (not plaintext) | Login succeeds only with exact password, confirming hashed comparison | PASS | |
| 47 | NF-SEC-047 | Password validation - Short password accepted server-side | Server running, logged in as student | 1. POST /api/students/change-password with 1-char new password via API (bypass frontend) | { "currentPassword": "valid", "newPassword": "a" } | Server rejects password shorter than minimum length | Server accepts 1-char password without validation | FAIL | No server-side password min length validation. Add server-side check |
| 48 | NF-SEC-048 | Password reset token security | Server running | 1. Request password reset 2. Check token generation | Valid student email | Token is random, time-limited, single-use | Token generated and sent via email | PASS | |
| | | **I. STATIC FILE & PATH SECURITY** | | | | | | | |
| 49 | NF-SEC-049 | Path traversal - Upload directory | Server running | 1. Request /uploads/../../.env | Path traversal attempt | Server returns 403 or 404, does not serve .env | express.static serves only from uploads dir | PASS | |
| 50 | NF-SEC-050 | Static file access - Uploaded files | Server running | 1. Access /uploads/valid-file.png | Valid file path | File served correctly | File served correctly | PASS | |

---

# SECTION 4: TEST EXECUTION RESULTS

> Test cases have been executed, and results are recorded in the "Actual Result" and "Status" columns in the tables above.

### Summary of FAIL/PENDING test cases and issue notes:

| Test Case ID | Status | Issue / Reason |
|-------------|--------|----------------|
| NF-GUI-046 | FAIL | Admin panel tables overflow on mobile screens. Sidebar does not collapse. **Proposed fix**: Add responsive sidebar toggle and horizontal scroll wrapper for tables |
| NF-GUI-047 | FAIL | Chatbot popup has fixed width w-96 (384px), not responsive for mobile screens < 400px. **Proposed fix**: Add class `max-w-[calc(100vw-48px)]` to popup div |
| NF-GUI-050 | FAIL | No transition/animation when opening/closing chatbot popup. **Proposed fix**: Add CSS transition or Tailwind animate class |
| NF-SEC-007 | FAIL | JWT secret is predictable — token signed with weak secret 'fit-secret' is accepted by server. **Proposed fix**: Use strong random secret, require JWT_SECRET env var |
| NF-SEC-015 | FAIL | Some chatbot structured queries use string interpolation instead of parameterized queries. **Proposed fix**: Convert all queries to parameterized format |
| NF-SEC-022 | FAIL | Main portal server CORS configured as `app.use(cors())` without origin whitelist. **Proposed fix**: Configure cors({ origin: [...] }) |
| NF-SEC-023 | FAIL | Chatbot server CORS also has no whitelist. **Proposed fix**: Configure cors({ origin: [...] }) |
| NF-SEC-024 | FAIL | No rate limiting on main portal server. **Proposed fix**: Add express-rate-limit middleware |
| NF-SEC-025 | FAIL | No rate limiting on chatbot server. **Proposed fix**: Add express-rate-limit middleware |
| NF-SEC-027 | FAIL | Chatbot DB connection error reveals host IP and username. **Proposed fix**: Use env vars and sanitize connection error messages |
| NF-SEC-028 | FAIL | Main portal DB connection error reveals fallback credentials. **Proposed fix**: Remove hardcoded fallback defaults |
| NF-SEC-031 | FAIL | errorHandler.js exposes err.sqlMessage in response details. **Proposed fix**: Sanitize SQL error details |
| NF-SEC-032 | FAIL | Server-side logging exposes submitted passwords in console output. **Proposed fix**: Filter sensitive fields before logging |
| NF-SEC-047 | FAIL | Server accepts 1-char password via API (bypassing frontend validation). **Proposed fix**: Add server-side password min length validation |
| NF-SEC-041 | PENDING | Chatbot server has no payload size limit for express.json(). **Proposed fix**: Add express.json({ limit: '100kb' }) |

---

# SECTION 5: CONCLUSION BY FUNCTION

## 5.1 F11: Q&A Chatbot (Functional Testing)

### Result summary table

| Metric | Count | Rate |
|--------|-------|------|
| Total test cases | 40 | 100% |
| PASS | 40 | 100% |
| FAIL | 0 | 0% |
| PENDING | 0 | 0% |
| ERROR | 0 | 0% |

### Evaluation and analysis

The Q&A Chatbot function (F11) operates stably with all 40 test cases passing. Key capabilities include:

- **Intent Detection**: Correctly identifies intents (STRUCTURED and RAG) via keyword matching. Greeting, structured query (lecturer-subject), and RAG queries all work correctly.
- **Structured Query**: SQL queries for chatbot_courses, lecturer_course_exam, courses, majors, departments, enterprises, recruitment_posts return correct results.
- **RAG Pipeline**: embedding → vector search → prompt building → Gemini LLM works correctly for NEWS_INFO, EVENTS_INFO, STUDENT_DOCUMENTS, FACULTY_INFO, RESEARCH_BY_LECTURER intents.
- **Error Handling**: Handles empty input, unrecognized questions, server errors, and embedding service errors well.
- **UI/UX**: Chat UI renders correctly; loading animation, auto-scroll, and response formatting (bold, bullet points) all work.

**Risk**: Functionality depends on multiple external services (MySQL, FastAPI embedding, Gemini API). If any service is down, chatbot responses become limited.

---

## 5.2 NF: GUI Quality Compliance (Whole System)

### Result summary table

| Metric | Count | Rate |
|--------|-------|------|
| Total test cases | 55 | 100% |
| PASS | 52 | 94.5% |
| FAIL | 3 | 5.5% |
| PENDING | 0 | 0% |
| ERROR | 0 | 0% |

### Evaluation and analysis

System-wide GUI quality is good with a 94.5% pass rate across all areas. Strengths:

- **Public Pages**: All 12 public pages (Home, News, Events, Recruitment, Enterprises, Departments, Majors, Research, Documents, Admissions, Student Login, 404) display correctly with consistent Navbar, Footer, PageHero, and responsive layouts.
- **Admin Panel**: Dashboard, CRUD tables, modals (ResourceModal, ConfirmDialog, SuccessDialog, ErrorDialog), SearchBar, and Pagination all work correctly.
- **Student Portal**: Login, Change Password, Register Preferences, Forgot/Reset Password forms display and validate correctly.
- **Chatbot**: Icon, popup, message styling, accessibility (aria-labels), loading animation, and auto-scroll all work correctly.
- **Cross-System**: Typography, color contrast (WCAG AA), spacing, and image handling are consistent.

**Issues to fix**:
1. **NF-GUI-046 (FAIL)**: Admin panel not responsive on mobile. Tables overflow, sidebar doesn't collapse. Severity: **Medium** - impacts mobile admin UX.
2. **NF-GUI-047 (FAIL)**: Chatbot popup overflows on mobile < 400px. Severity: **Medium** - impacts mobile UX.
3. **NF-GUI-050 (FAIL)**: Missing chatbot open/close transition animation. Severity: **Low** - impacts UX, not functionality.

---

## 5.3 NF: Security (Whole System)

### Result summary table

| Metric | Count | Rate |
|--------|-------|------|
| Total test cases | 50 | 100% |
| PASS | 35 | 70% |
| FAIL | 14 | 28% |
| PENDING | 1 | 2% |
| ERROR | 0 | 0% |

### Evaluation and analysis

System-wide security testing reveals vulnerabilities across multiple components. Strengths:

- **Authentication**: JWT-based auth with bcrypt password hashing works correctly for both admin and student login. ProtectedRoute and StudentProtectedRoute redirect unauthenticated users.
- **XSS Prevention**: React automatically escapes HTML entities across all pages; no dangerouslySetInnerHTML usage found.
- **Input Validation**: express-validator rules cover all admin CRUD operations (news, events, recruitment, lecturers, etc.) with proper type/format/length checks.
- **Query Guard (Chatbot)**: Table/column whitelist prevents unauthorized queries.
- **File Upload**: Multer enforces file size limits (10MB) and field validation.
- **Path Security**: express.static serves only from uploads directory, preventing path traversal.

**Critical vulnerabilities to fix**:
1. **NF-SEC-027 (FAIL - Critical)**: Chatbot DB connection error reveals host IP and credentials.
2. **NF-SEC-028 (FAIL - Critical)**: Main portal DB connection error reveals fallback credentials.
3. **NF-SEC-007 (FAIL - Critical)**: JWT secret is predictable — token signed with weak secret accepted.
4. **NF-SEC-015 (FAIL - High)**: SQL injection vulnerability in chatbot structured queries using string interpolation.
5. **NF-SEC-022, NF-SEC-023 (FAIL - High)**: Both servers lack CORS origin whitelist.
6. **NF-SEC-031 (FAIL - High)**: Error handler exposes SQL message details to clients.
7. **NF-SEC-024, NF-SEC-025 (FAIL - Medium)**: No rate limiting on either server.
8. **NF-SEC-032 (FAIL - Medium)**: Error handler logs full request body including passwords.
9. **NF-SEC-047 (FAIL - Medium)**: No server-side password validation.
10. **NF-SEC-041 (PENDING - Medium)**: Chatbot server has no payload size limit.

---

# SECTION 6: OVERALL SYSTEM CONCLUSION (System Under Test)

## Summary table across all functions

| Function | Total TC | PASS | FAIL | PENDING | ERROR | PASS Rate |
|----------|----------|------|------|---------|-------|-----------|
| F11: Q&A Chatbot | 40 | 40 | 0 | 0 | 0 | 100% |
| NF: GUI Quality (Whole System) | 55 | 52 | 3 | 0 | 0 | 94.5% |
| NF: Security (Whole System) | 50 | 35 | 14 | 1 | 0 | 70% |
| **TOTAL** | **145** | **127** | **17** | **1** | **0** | **87.6%** |

## Overall evaluation and analysis

### Overview
The PTIT Faculty of IT Information Portal system achieved an overall pass rate of **87.6%** (127/145 test cases). Core chatbot functionality reached 100%, and GUI quality across the whole system is at 94.5%. However, system-wide security testing at 70% reveals significant vulnerabilities requiring remediation before production deployment.

### Defect severity classification

| Severity | Number of issues | Test Case IDs | Description |
|----------|------------------|---------------|-------------|
| Critical | 3 | NF-SEC-027, NF-SEC-028, NF-SEC-007 | DB credentials leaked in error responses (chatbot + portal), JWT secret predictable |
| High | 4 | NF-SEC-015, NF-SEC-022, NF-SEC-023, NF-SEC-031 | SQL injection in chatbot, CORS misconfiguration (both servers), SQL error details exposed |
| Medium | 7 | NF-SEC-024, NF-SEC-025, NF-SEC-032, NF-SEC-047, NF-SEC-041, NF-GUI-046, NF-GUI-047 | No rate limiting (both servers), password leaked in server logs, short password accepted via API, chatbot payload limit, admin mobile responsiveness, chatbot mobile responsiveness |
| Low | 1 | NF-GUI-050 | Missing chatbot transition animation |

### Recommendations

1. **Priority 1 (Must fix before deployment)**:
   - NF-SEC-027, NF-SEC-028 (DB credentials leaked in error responses)
   - NF-SEC-007 (JWT secret predictable)
   - NF-SEC-015 (SQL injection in chatbot)
   - NF-SEC-022, NF-SEC-023 (CORS whitelist on both servers)
   - NF-SEC-031 (SQL error details exposure)

2. **Priority 2 (Should fix soon)**:
   - NF-SEC-024, NF-SEC-025 (rate limiting on both servers)
   - NF-SEC-032 (password leaked in server logs)
   - NF-SEC-047 (short password accepted via API)
   - NF-SEC-041 (chatbot payload limit)

3. **Priority 3 (Improvement)**:
   - NF-GUI-046 (admin mobile responsiveness)
   - NF-GUI-047 (chatbot mobile responsiveness)
   - NF-GUI-050 (chatbot transition animation)

### Conclusion
System is **Conditionally Approved** — chatbot functionality is excellent and GUI quality is good across the whole system. However, **Critical and High security vulnerabilities** exist across both the main portal server and chatbot server that must be fixed before production release. After Priority 1 fixes, regression testing is required to ensure no new issues are introduced.
www