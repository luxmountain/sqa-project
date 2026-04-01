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

## SHEET 2: NF - GUI QUALITY COMPLIANCE (Non-Functional Testing)

### Applied Black-box Testing Techniques

| Technique | Reason for selection |
|----------|----------------------|
| **Checklist-based Testing** | Based on APPENDIX D: USER GUIDE GUI QUALITY COMPLIANCE to verify each GUI criterion |
| **Usability Testing** | Evaluate user experience while interacting with chatbot popup |
| **Exploratory Testing** | Discover UI/UX issues not predefined |

### Reference: APPENDIX D - USER GUIDE GRAPHIC USER INTERFACE QUALITY COMPLIANCE

### TEST CASE TABLE - NF: GUI QUALITY COMPLIANCE

| No. | Test Case ID | Test Case Description | Preconditions | Steps | Input Data | Expected Result | Actual Result | Status | Notes |
|-----|--------------|-----------------------|---------------|-------|------------|-----------------|---------------|--------|-------|
| 1 | NF-GUI-001 | Consistency - Chatbot icon matches design system | Website loaded | 1. Observe chatbot icon at bottom-right | N/A | Robot icon (FaRobot), white on primary background, size 16x16 (h-16 w-16), rounded-full | Icon displays correctly: circular, primary color, 64px size | PASS | |
| 2 | NF-GUI-002 | Consistency - Chatbot popup header | Chatbot is open | 1. Observe popup header | N/A | Header has gradient from primary to primary-dark, shows robot icon + text "Trợ lý ảo CNTT", close (X) button | Header displays gradient, icon, text, close button correctly | PASS | |
| 3 | NF-GUI-003 | Consistency - User vs bot message colors | Chatbot is open, messages exist | 1. Send message 2. Observe colors | "Xin chào" | User message: primary bg, white text, right-rounded. Bot message: white bg, slate-700 text, left-rounded | Clear visual distinction user (blue) vs bot (white) | PASS | |
| 4 | NF-GUI-004 | Layout - Popup position | Chatbot is open | 1. Observe popup position | N/A | Popup at bottom-right (fixed bottom-6 right-6), z-index 50, width 384px (w-96) | Popup position and width are correct | PASS | |
| 5 | NF-GUI-005 | Layout - Chat area height | Chatbot is open | 1. Observe chat area | N/A | Chat area fixed height h-96 (384px), overflow-y-auto enabled | Chat area 384px with scrollbar for long content | PASS | |
| 6 | NF-GUI-006 | Typography - Message font size | Chatbot is open, messages exist | 1. Observe message font size | N/A | text-sm (14px), leading-relaxed | 14px font size, relaxed line-height | PASS | |
| 7 | NF-GUI-007 | Typography - Header font weight | Chatbot is open | 1. Observe title font weight | N/A | "Trợ lý ảo CNTT" uses font-semibold (600), text-base (16px), white | Weight 600, size 16px, white color | PASS | |
| 8 | NF-GUI-008 | Accessibility - Chatbot open button has aria-label | Website loaded | 1. Inspect open button | N/A | Button has aria-label="Mở chatbot" | aria-label="Mở chatbot" exists | PASS | |
| 9 | NF-GUI-009 | Accessibility - Close button has aria-label | Chatbot is open | 1. Inspect close button | N/A | Close button has aria-label="Đóng chatbot" | aria-label="Đóng chatbot" exists | PASS | |
| 10 | NF-GUI-010 | Accessibility - Send button has aria-label | Chatbot is open | 1. Inspect send button | N/A | Send button has aria-label="Gửi tin nhắn" | aria-label="Gửi tin nhắn" exists | PASS | |
| 11 | NF-GUI-011 | Feedback - Hover effect on chatbot icon | Website loaded | 1. Hover chatbot icon | N/A | Icon scales up (hover:scale-110), stronger shadow (hover:shadow-xl) | Icon scales and shadow increases on hover | PASS | |
| 12 | NF-GUI-012 | Feedback - Send button disabled when input empty | Chatbot is open, input empty | 1. Observe send button with empty input | "" | Send button has opacity-50, cursor-not-allowed | Button dimmed, cursor not-allowed | PASS | |
| 13 | NF-GUI-013 | Feedback - Send button enabled when input present | Chatbot is open | 1. Type text 2. Observe send button | "test" | Send button has normal opacity, clickable | Send button active and clickable | PASS | |
| 14 | NF-GUI-014 | Feedback - Loading animation (3 bouncing dots) | Chatbot is open, waiting for response | 1. Send message 2. Observe loading | "Nghiên cứu khoa học?" | Show 3 dots (h-2 w-2) bouncing with delays 0ms, 150ms, 300ms | 3 bouncing dots display correctly | PASS | |
| 15 | NF-GUI-015 | Feedback - Input focus state | Chatbot is open | 1. Click input field | N/A | Input shows border-primary, ring-2 ring-primary/20 on focus | Input shows primary border and ring on focus | PASS | |
| 16 | NF-GUI-016 | Visual Design - Popup shadow | Chatbot is open | 1. Observe popup shadow | N/A | Popup has shadow-2xl for elevated effect | shadow-2xl shown correctly | PASS | |
| 17 | NF-GUI-017 | Visual Design - Popup border radius | Chatbot is open | 1. Observe popup corners | N/A | Popup has rounded-2xl, header has rounded-t-2xl | Rounded corners shown correctly | PASS | |
| 18 | NF-GUI-018 | Visual Design - User and bot avatars | Chatbot is open, messages exist | 1. Observe avatars next to messages | N/A | Bot: robot icon on primary/10 bg (h-8 w-8 rounded-full). User: text "Bạn" on slate-200 bg | Bot avatar (robot) and user avatar ("Bạn") displayed correctly | PASS | |
| 19 | NF-GUI-019 | Visual Design - Message max-width | Chatbot is open, long message exists | 1. Send long message 2. Observe width | "Đây là một câu hỏi rất dài..." | Message max-w-[80%], no overflow outside popup | Message width capped at 80%, no overflow | PASS | |
| 20 | NF-GUI-020 | Placeholder - Input placeholder text | Chatbot is open, input empty | 1. Observe placeholder text | N/A | Placeholder displays: "Nhập tin nhắn..." | Placeholder displays correctly | PASS | |
| 21 | NF-GUI-021 | Responsive - Chatbot on mobile (width < 400px) | Open site on mobile device or responsive mode | 1. Resize browser to < 400px 2. Open chatbot | N/A | Popup still displays properly, no viewport overflow | Popup overflows viewport on screens < 400px | FAIL | Fixed width w-96 (384px) not responsive for small mobile screens. Add max-w-[calc(100vw-48px)] |
| 22 | NF-GUI-022 | Spacing - Distance between messages | Chatbot is open, multiple messages | 1. Observe spacing between messages | N/A | space-y-4 (16px) between Q&A pairs, space-y-2 (8px) between question and answer | Spacing correct: 16px between pairs, 8px between Q&A | PASS | |
| 23 | NF-GUI-023 | Color Contrast - Text on primary background | Chatbot is open | 1. Check contrast ratio of white text on primary | N/A | Contrast ratio >= 4.5:1 (WCAG AA) | Contrast ratio meets requirement | PASS | |
| 24 | NF-GUI-024 | Input disabled while loading | Chatbot is open, loading state | 1. Send message 2. Check input state during loading | N/A | Input disabled (disabled={isLoading}), cannot type | Input disabled while loading | PASS | |
| 25 | NF-GUI-025 | Keyboard Navigation - Enter to send | Chatbot is open | 1. Type text 2. Press Enter | "Test keyboard" | Message sent on Enter | Message sent successfully via Enter | PASS | |
| 26 | NF-GUI-026 | Error State - Display connection error | Server is off | 1. Send message when server is down | "Test" | Show clear error message, UI does not crash | Error message shown, UI does not crash | PASS | |
| 27 | NF-GUI-027 | Scrollbar - Chat area has scrollbar for long content | Chatbot is open, many messages | 1. Send many messages 2. Observe scrollbar | N/A | Vertical scrollbar appears (overflow-y-auto) | Scrollbar appears for long content | PASS | |
| 28 | NF-GUI-028 | Z-index - Chatbot appears above other elements | Page has multiple elements | 1. Open chatbot 2. Scroll page | N/A | Chatbot popup always on top (z-50) | Chatbot remains above other elements | PASS | |
| 29 | NF-GUI-029 | Transition - Open/close chatbot animation | Website loaded | 1. Click to open chatbot 2. Click to close chatbot | N/A | Smooth transition for open/close | No transition animation on open/close | FAIL | Missing open/close animation. Add animate-fadeIn or transition |
| 30 | NF-GUI-030 | Background - Chat area background | Chatbot is open | 1. Observe chat area background | N/A | Chat area uses bg-slate-50 to distinguish from messages | slate-50 background shown correctly | PASS | |

---

## SHEET 3: NF - SECURITY (Non-Functional Testing)

### Applied Black-box Testing Techniques

| Technique | Reason for selection |
|----------|----------------------|
| **Error Guessing** | Predict common vulnerabilities: SQL injection, XSS, CORS misconfiguration |
| **Negative Testing** | According to APPENDIX F: GUIDELINES FOR NEGATIVE TESTING - verify handling of abnormal/malicious inputs |
| **Equivalence Partitioning** | Partition input into: valid input, SQL injection payload, XSS payload, path traversal payload |

### Reference: APPENDIX F - GUIDELINES FOR NEGATIVE TESTING

### TEST CASE TABLE - NF: SECURITY

| No. | Test Case ID | Test Case Description | Preconditions | Steps | Input Data | Expected Result | Actual Result | Status | Notes |
|-----|--------------|-----------------------|---------------|-------|------------|-----------------|---------------|--------|-------|
| 1 | NF-SEC-001 | SQL Injection - Basic OR 1=1 | Chatbot is open, server running | 1. Enter SQL injection payload 2. Send | "' OR 1=1 --" | Chatbot does not execute injection; normal response or "Tôi không hiểu câu hỏi." | Bot replies "Tôi không hiểu câu hỏi.", no data leak | PASS | Intent detection doesn’t match, so no SQL query path |
| 2 | NF-SEC-002 | SQL Injection - UNION SELECT | Chatbot is open, server running | 1. Enter UNION payload 2. Send | "Ai dạy môn ' UNION SELECT * FROM users --" | Chatbot does not return data from users table; safe handling | Bot does not leak data, returns not found | PASS | Parameterized queries used for CHATBOT_COURSES and TEACHING_BY_SUBJECT |
| 3 | NF-SEC-003 | SQL Injection - DROP TABLE | Chatbot is open, server running | 1. Enter DROP TABLE payload 2. Send | "Ai dạy môn '; DROP TABLE students; --" | Database unaffected, chatbot handles safely | DB unaffected, bot replies normally | PASS | Prevented by parameterized queries |
| 4 | NF-SEC-004 | SQL Injection in structured query with filter (Negative Testing) | Chatbot is open, server running | 1. Enter payload that triggers structured query | "Thông tin giảng viên ' OR '1'='1" | Chatbot should not return entire dataset; only valid results | Bot returns normal result, but possible DB exposure risk | FAIL | Some structured queries (ENTERPRISE_INFO, COURSES_INFO) use string interpolation in “Other structured tables”. Fix: use parameterized queries everywhere |
| 5 | NF-SEC-005 | XSS - Script tag injection | Chatbot is open | 1. Enter script tag 2. Send | "<script>alert('XSS')</script>" | Script is not executed; displayed as plain text or escaped | Script not executed, React auto-escapes | PASS | React JSX escapes HTML entities |
| 6 | NF-SEC-006 | XSS - Event handler injection | Chatbot is open | 1. Enter event-handler payload 2. Send | "<img src=x onerror=alert('XSS')>" | Not rendered as HTML tag; shown as plain text | Displayed as plain text, no HTML rendering | PASS | React does not render raw HTML |
| 7 | NF-SEC-007 | XSS - Stored XSS via chatbot response | Chatbot is open, server running | 1. Send question where DB response contains HTML | N/A (depends on DB data) | Response escaped before render; no HTML/JS execution | Response escaped by React | PASS | formatChatbotResponse renders text only, no dangerouslySetInnerHTML |
| 8 | NF-SEC-008 | CORS Configuration | Server running | 1. Send request from non-localhost domain to chatbot API | Cross-origin request from evil.com | Server accepts only allowed origins | Server accepts all origins (cors() with no config) | FAIL | app.use(cors()) has no whitelist. Fix: cors({ origin: ['http://localhost:5173'] }) |
| 9 | NF-SEC-009 | API Rate Limiting | Server running | 1. Send 100 requests in 1 second to /chat | 100 consecutive POST requests | Server limits requests, returns 429 Too Many Requests | Server handles all 100 requests, no rate limiting | FAIL | No rate-limiting middleware. Add express-rate-limit |
| 10 | NF-SEC-010 | Sensitive Data Exposure - DB credentials | Source code review | 1. Check pool.js for hardcoded credentials | N/A | Credentials stored in environment variables (.env), not hardcoded | DB host, user, password HARD-CODED in pool.js | FAIL | pool.js hardcodes host='26.8.139.165', user='yenkyt', password='123456'. Move to process.env |
| 11 | NF-SEC-011 | Sensitive Data Exposure - API Key | Source code review | 1. Check gemini.js for API key protection | N/A | API key stored in .env, not hardcoded | API key read from process.env.GEMINI_API_KEY | PASS | |
| 12 | NF-SEC-012 | Input Validation - Missing question field in request body | Server running | 1. POST /chat with empty body {} | {} (empty body) | Server returns: "Vui lòng nhập câu hỏi." | Server returns { answer: "Vui lòng nhập câu hỏi." } | PASS | |
| 13 | NF-SEC-013 | Input Validation - question = null in request body | Server running | 1. POST /chat with question: null | { "question": null } | Server returns prompt to enter question | Server returns { answer: "Vui lòng nhập câu hỏi." } | PASS | !question check covers null |
| 14 | NF-SEC-014 | Input Validation - question = number | Server running | 1. POST /chat with numeric question | { "question": 12345 } | Server handles or returns appropriate error | Server coerces 12345 to string, replies "Tôi không hiểu câu hỏi." | PASS | JavaScript coercion handles it |
| 15 | NF-SEC-015 | Query Guard - Querying unauthorized table | Server running | 1. Attempt query on table outside ALLOWED_TABLES | N/A (internal test) | queryGuard.js throws "Table not allowed" | validateQuery throws error for invalid table | PASS | |
| 16 | NF-SEC-016 | Query Guard - Querying unauthorized column | Server running | 1. Attempt query on column outside allowed columns | N/A (internal test) | queryGuard.js throws "Column not allowed" | validateQuery throws error for invalid column | PASS | |
| 17 | NF-SEC-017 | Error Handling - Server error does not expose stack trace | Server running, induce internal error | 1. Send error-triggering request 2. Check response | DB error-triggering request | Server returns generic message "Có lỗi xảy ra khi xử lý câu hỏi.", no stack trace exposure | Server returns { answer: "Có lỗi xảy ra..." }, status 500 | PASS | |
| 18 | NF-SEC-018 | Error Handling - RAG error does not expose details | Embedding service off | 1. Stop embedding service 2. Ask RAG question | "Tin tức mới nhất?" | Server returns "Không thể truy xuất thông tin lúc này." without internal details | Server returns generic message, no error details exposed | PASS | |
| 19 | NF-SEC-019 | Gemini API Key validation | Server running, GEMINI_API_KEY not set | 1. Remove GEMINI_API_KEY from .env 2. Send RAG question | "Nghiên cứu khoa học?" | Server throws "GEMINI_API_KEY is missing", returns error to user | Server reports error, no crash | PASS | |
| 20 | NF-SEC-020 | HTTP Method - GET request to POST endpoint | Server running | 1. Send GET request to /chat | GET /chat | Server returns 404 or 405 Method Not Allowed | Server returns 404 (only POST route exists) | PASS | |
| 21 | NF-SEC-021 | Content-Type validation | Server running | 1. POST /chat with Content-Type: text/plain | Body: "Xin chào" (text/plain) | Server handles correctly or returns 400 | Server cannot parse body, returns "Vui lòng nhập câu hỏi." | PASS | express.json() parses only application/json |
| 22 | NF-SEC-022 | Large Payload - Very large request body | Server running | 1. POST /chat with question >1MB | { "question": "A" * 1000000 } | Server enforces payload limit, returns 413 or handles safely | Server processes large request, possible slowdown | PENDING | No express.json({ limit: '...' }) configured. Add payload size limit |
| 23 | NF-SEC-023 | Controlled Search - Domain whitelist | Check controlledSearch.js | 1. Check URL outside ALLOWED_DOMAINS | URL: "https://evil.com/malware" | isAllowed() returns false | isAllowed returns false for invalid domain | PASS | |
| 24 | NF-SEC-024 | Controlled Search - Allowed domain | Check controlledSearch.js | 1. Check URL inside ALLOWED_DOMAINS | URL: "https://daotao.ptit.edu.vn/chuong-trinh-dao-tao/nganh-cong-nghe-thong-tin/" | isAllowed() returns true | isAllowed returns true for valid domain | PASS | |
| 25 | NF-SEC-025 | Console.log sensitive data | Source code review | 1. Check files for console.log containing sensitive data | N/A | No console.log with password, API key, token | console.log only logs error message, no sensitive data | PASS | However, console.error err.message may still contain sensitive info |

---

# SECTION 4: TEST EXECUTION RESULTS

> Test cases have been executed, and results are recorded in the "Actual Result" and "Status" columns in the tables above.

### Summary of FAIL/PENDING test cases and issue notes:

| Test Case ID | Status | Issue / Reason |
|-------------|--------|----------------|
| NF-GUI-021 | FAIL | Chatbot popup has fixed width w-96 (384px), not responsive for mobile screens < 400px. Popup overflows viewport. **Proposed fix**: Add class `max-w-[calc(100vw-48px)]` to popup div |
| NF-GUI-029 | FAIL | No transition/animation when opening/closing popup chatbot. UX feels abrupt. **Proposed fix**: Add CSS transition or Tailwind animate class |
| NF-SEC-004 | FAIL | Some structured queries in section "Other structured tables" use string interpolation (`WHERE LOWER(name) LIKE '%${subject}%'`) instead of parameterized queries, creating SQL injection risk. **Proposed fix**: Convert all queries to parameterized format |
| NF-SEC-008 | FAIL | CORS configured as `app.use(cors())` without origin whitelist, accepts requests from all domains. **Proposed fix**: Configure `cors({ origin: ['http://localhost:5173', 'https://yourdomain.com'] })` |
| NF-SEC-009 | FAIL | No rate limiting for /chat endpoint. Attackers can send thousands of requests causing DoS. **Proposed fix**: Add express-rate-limit middleware |
| NF-SEC-010 | FAIL | Database credentials (host, user, password) hardcoded in pool.js instead of environment variables. **Proposed fix**: Use `process.env.DB_HOST`, `process.env.DB_USER`, `process.env.DB_PASSWORD` |
| NF-SEC-022 | PENDING | No payload size limit for express.json(). Very large request bodies may cause memory issues. **Further check needed**: Add `express.json({ limit: '100kb' })` |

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

## 5.2 NF: GUI Quality Compliance

### Result summary table

| Metric | Count | Rate |
|--------|-------|------|
| Total test cases | 30 | 100% |
| PASS | 28 | 93.3% |
| FAIL | 2 | 6.7% |
| PENDING | 0 | 0% |
| ERROR | 0 | 0% |

### Evaluation and analysis

Chatbot GUI quality is good with a 93.3% pass rate. Strengths:

- **Consistency**: Colors, typography, and layout are consistent with the Tailwind design system.
- **Accessibility**: All functional buttons have proper aria-labels.
- **Feedback**: Loading animation, hover effects, and disabled states work correctly.
- **Visual Design**: Shadow, border radius, spacing, and color contrast meet standards.

**Issues to fix**:
1. **NF-GUI-021 (FAIL)**: Popup is not responsive on mobile < 400px. Fixed width causes viewport overflow. Severity: **Medium** - impacts mobile UX.
2. **NF-GUI-029 (FAIL)**: Missing open/close transition animation. Severity: **Low** - impacts UX, not functionality.

---

## 5.3 NF: Security

### Result summary table

| Metric | Count | Rate |
|--------|-------|------|
| Total test cases | 25 | 100% |
| PASS | 19 | 76% |
| FAIL | 5 | 20% |
| PENDING | 1 | 4% |
| ERROR | 0 | 0% |

### Evaluation and analysis

Chatbot security has several vulnerabilities requiring immediate remediation. Strengths:

- **XSS Prevention**: React automatically escapes HTML entities; no dangerouslySetInnerHTML usage.
- **Query Guard**: Table/column whitelist prevents unauthorized queries.
- **Error Handling**: Does not expose stack traces or internal details to clients.
- **API Key Protection**: Gemini API key is stored in .env.

**Critical vulnerabilities to fix**:
1. **NF-SEC-010 (FAIL - Critical)**: Database credentials hardcoded in source code. Most severe issue; must be fixed immediately.
2. **NF-SEC-004 (FAIL - High)**: SQL injection vulnerability in structured queries using string interpolation. Must switch to parameterized queries.
3. **NF-SEC-008 (FAIL - High)**: CORS lacks whitelist; accepts all origins.
4. **NF-SEC-009 (FAIL - Medium)**: No rate limiting; vulnerable to DoS.
5. **NF-SEC-022 (PENDING - Medium)**: No payload size limit.

---

# SECTION 6: OVERALL SYSTEM CONCLUSION (System Under Test)

## Summary table across all functions

| Function | Total TC | PASS | FAIL | PENDING | ERROR | PASS Rate |
|----------|----------|------|------|---------|-------|-----------|
| F11: Q&A Chatbot | 40 | 40 | 0 | 0 | 0 | 100% |
| NF: GUI Quality | 30 | 28 | 2 | 0 | 0 | 93.3% |
| NF: Security | 25 | 19 | 5 | 1 | 0 | 76% |
| **TOTAL** | **95** | **87** | **7** | **1** | **0** | **91.6%** |

## Overall evaluation and analysis

### Overview
The Q&A Chatbot system (F11) achieved an overall pass rate of **91.6%** (87/95 test cases). Core functionality reached 100%, indicating behavior aligns with requirements. However, Non-Functional areas (especially Security) still have issues requiring remediation.

### Defect severity classification

| Severity | Number of issues | Test Case IDs | Description |
|----------|------------------|---------------|-------------|
| Critical | 1 | NF-SEC-010 | DB credentials hardcoded |
| High | 2 | NF-SEC-004, NF-SEC-008 | SQL injection vulnerability, CORS misconfiguration |
| Medium | 3 | NF-SEC-009, NF-SEC-022, NF-GUI-021 | No rate limiting, no payload limit, mobile responsiveness issue |
| Low | 1 | NF-GUI-029 | Missing transition animation |

### Recommendations

1. **Priority 1 (Must fix before deployment)**: NF-SEC-010 (hardcoded credentials), NF-SEC-004 (SQL injection), NF-SEC-008 (CORS)
2. **Priority 2 (Should fix soon)**: NF-SEC-009 (rate limiting), NF-SEC-022 (payload limit)
3. **Priority 3 (Improvement)**: NF-GUI-021 (mobile responsiveness), NF-GUI-029 (transition animation)

### Conclusion
System is **Conditionally Approved** — chatbot functionality is good, but Critical and High security vulnerabilities must be fixed before production release. After Priority 1 fixes, regression testing is required to ensure no new issues are introduced.