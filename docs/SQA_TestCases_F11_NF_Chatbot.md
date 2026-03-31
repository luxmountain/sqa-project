# SQA TEST CASES - F11: CHATBOT HỎI ĐÁP & NF: GUI QUALITY + SECURITY

## Thông tin chung

| Mục | Chi tiết |
|-----|----------|
| **Dự án** | Cổng thông tin Khoa CNTT - PTIT |
| **Chức năng kiểm thử** | F11: Chatbot Hỏi đáp, NF: GUI Quality Compliance, NF: Security |
| **Người kiểm thử** | SQA Team |
| **Ngày kiểm thử** | 2026-03-31 |
| **Môi trường** | Frontend: React 19 + Vite, Backend: Node.js/Express + Python/FastAPI, DB: MySQL, LLM: Gemini 2.0 Flash |

---

# MỤC 3: TEST CASES

## SHEET 1: F11 - CHATBOT HỎI ĐÁP (Functional Testing)

### Kỹ thuật kiểm thử Black-box được áp dụng

| Kỹ thuật | Lý do chọn |
|----------|-------------|
| **Equivalence Partitioning (EP)** | Phân chia input thành các lớp tương đương: câu hỏi hợp lệ theo intent, câu hỏi không hợp lệ, input rỗng, ký tự đặc biệt |
| **Boundary Value Analysis (BVA)** | Kiểm tra giới hạn: chuỗi rỗng, chuỗi 1 ký tự, chuỗi rất dài, câu hỏi vừa đủ keyword |
| **Decision Table Testing** | Chatbot có nhiều intent (STRUCTURED/RAG) với nhiều điều kiện kết hợp (có subject, có lecturer, không có cả hai) |
| **Use Case Testing** | Mô phỏng luồng sử dụng thực tế của sinh viên khi hỏi chatbot |
| **Error Guessing** | Dự đoán các lỗi phổ biến: SQL injection, XSS, câu hỏi mơ hồ, server down |

### Các chức năng được kiểm thử (Features to be tested)

| ID | Chức năng | Mô tả |
|----|-----------|-------|
| F11.1 | Mở/Đóng cửa sổ chatbot | Người dùng click icon để mở/đóng popup chatbot |
| F11.2 | Gửi tin nhắn | Người dùng nhập và gửi câu hỏi |
| F11.3 | Chào hỏi (Greeting) | Chatbot nhận diện và phản hồi lời chào |
| F11.4 | Hỏi về giảng viên dạy môn (TEACHING_BY_SUBJECT) | Truy vấn structured: ai dạy môn X |
| F11.5 | Hỏi thầy/cô dạy môn gì (SUBJECTS_BY_LECTURER) | Truy vấn structured: thầy/cô Y dạy môn gì |
| F11.6 | Hỏi danh sách giảng viên môn (CHATBOT_COURSES) | Truy vấn structured: các giảng viên dạy môn X |
| F11.7 | Hỏi thông tin giảng viên (LECTURER_PROFILE) | Truy vấn structured: thông tin giảng viên |
| F11.8 | Hỏi thông tin môn học (COURSES_INFO) | Truy vấn structured: thông tin môn học |
| F11.9 | Hỏi thông tin ngành/bộ môn | Truy vấn structured: ngành học, bộ môn |
| F11.10 | Hỏi tuyển dụng/doanh nghiệp | Truy vấn structured: việc làm, doanh nghiệp |
| F11.11 | Hỏi tin tức/sự kiện (RAG) | Truy vấn RAG: tin tức, sự kiện |
| F11.12 | Hỏi tài liệu sinh viên (RAG) | Truy vấn RAG: tài liệu, biểu mẫu |
| F11.13 | Hỏi thông tin khoa (RAG) | Truy vấn RAG: thông tin khoa, liên hệ |
| F11.14 | Hỏi nghiên cứu khoa học (RAG) | Truy vấn RAG: nghiên cứu, đề tài |
| F11.15 | Xử lý câu hỏi không nhận diện được | Chatbot trả lời khi không hiểu intent |
| F11.16 | Hiển thị loading khi chờ phản hồi | UI hiển thị animation loading |
| F11.17 | Xử lý lỗi kết nối | Chatbot hiển thị thông báo lỗi khi server không phản hồi |

### Các chức năng KHÔNG kiểm thử và lý do

| Chức năng | Lý do không kiểm thử |
|-----------|----------------------|
| Embedding Service (FastAPI) internal | Đây là service nội bộ, kiểm thử qua integration test với chatbot |
| Seed data process | Chỉ chạy 1 lần để nạp dữ liệu, không phải chức năng người dùng |
| Database schema | Đã được kiểm thử trong phần Admin functions |

---

### BẢNG TEST CASES - F11: CHATBOT HỎI ĐÁP

| STT | Test Case ID | Mô tả Test Case | Điều kiện tiên quyết | Các bước thực hiện | Dữ liệu đầu vào | Kết quả mong đợi | Kết quả thực tế | Trạng thái | Ghi chú |
|-----|-------------|------------------|----------------------|-------------------|-----------------|------------------|-----------------|------------|---------|
| 1 | F11-TC-001 | Mở cửa sổ chatbot | Trang web đã load xong, icon chatbot hiển thị ở góc phải dưới | 1. Click vào icon robot ở góc phải dưới màn hình | N/A | Cửa sổ chatbot popup hiển thị với header "Trợ lý ảo CNTT", vùng chat, ô nhập tin nhắn và nút gửi | Cửa sổ chatbot hiển thị đúng với header "Trợ lý ảo CNTT", có tin nhắn chào mừng | PASS | |
| 2 | F11-TC-002 | Đóng cửa sổ chatbot | Cửa sổ chatbot đang mở | 1. Click nút X ở góc phải trên header chatbot | N/A | Cửa sổ chatbot đóng lại, icon robot hiển thị lại ở góc phải dưới | Cửa sổ chatbot đóng, icon robot hiển thị lại | PASS | |
| 3 | F11-TC-003 | Hiển thị tin nhắn chào mừng khi mở chatbot lần đầu | Chatbot vừa được mở, chưa có tin nhắn nào | 1. Mở chatbot | N/A | Hiển thị tin nhắn: "Xin chào! Tôi là trợ lý ảo của Khoa CNTT. Tôi có thể giúp gì cho bạn?" | Tin nhắn chào mừng hiển thị đúng | PASS | |
| 4 | F11-TC-004 | Gửi tin nhắn bằng nút Send | Chatbot đang mở | 1. Nhập câu hỏi vào ô input 2. Click nút gửi (icon máy bay) | "Xin chào" | Tin nhắn user hiển thị bên phải, chatbot phản hồi lời chào bên trái | Tin nhắn user hiển thị phải, bot trả lời "Chào bạn! Mình có thể giúp gì cho bạn hôm nay?" | PASS | |
| 5 | F11-TC-005 | Gửi tin nhắn bằng phím Enter | Chatbot đang mở | 1. Nhập câu hỏi vào ô input 2. Nhấn phím Enter | "Hello" | Tin nhắn được gửi đi, chatbot phản hồi lời chào | Tin nhắn gửi thành công, bot phản hồi lời chào | PASS | |
| 6 | F11-TC-006 | Gửi tin nhắn rỗng (EP - Invalid class) | Chatbot đang mở | 1. Không nhập gì vào ô input 2. Click nút gửi | "" (rỗng) | Nút gửi bị disabled, tin nhắn không được gửi | Nút gửi disabled (opacity-50), không gửi được | PASS | |
| 7 | F11-TC-007 | Gửi tin nhắn chỉ có khoảng trắng (BVA) | Chatbot đang mở | 1. Nhập chỉ khoảng trắng 2. Click nút gửi | "   " (spaces) | Nút gửi bị disabled, tin nhắn không được gửi | Nút gửi disabled, không gửi được | PASS | |
| 8 | F11-TC-008 | Chào hỏi - "xin chào" (EP - Greeting class) | Chatbot đang mở, server đang chạy | 1. Nhập "xin chào" 2. Gửi tin nhắn | "xin chào" | Chatbot trả lời: "Chào bạn! Mình có thể giúp gì cho bạn hôm nay?" | Bot trả lời đúng lời chào | PASS | |
| 9 | F11-TC-009 | Chào hỏi - "hi" (EP - Greeting class) | Chatbot đang mở, server đang chạy | 1. Nhập "hi" 2. Gửi tin nhắn | "hi" | Chatbot trả lời lời chào | Bot trả lời lời chào | PASS | |
| 10 | F11-TC-010 | Hỏi ai dạy môn cụ thể - TEACHING_BY_SUBJECT (Decision Table: có subject) | Chatbot đang mở, DB có dữ liệu lecturer_course_exam | 1. Nhập câu hỏi về giảng viên dạy môn 2. Gửi | "Ai dạy môn Lập trình web?" | Chatbot trả về danh sách giảng viên dạy môn "Lập trình web" từ bảng lecturer_course_exam | Bot trả về danh sách giảng viên dạy môn Lập trình web | PASS | |
| 11 | F11-TC-011 | Hỏi ai dạy môn không tồn tại (EP - Invalid subject) | Chatbot đang mở, DB có dữ liệu | 1. Nhập câu hỏi về môn không tồn tại 2. Gửi | "Ai dạy môn Thiên văn học?" | Chatbot trả lời: "Không tìm thấy thông tin môn Thiên văn học." | Bot trả lời không tìm thấy thông tin | PASS | |
| 12 | F11-TC-012 | Hỏi thầy/cô dạy môn gì - SUBJECTS_BY_LECTURER (Decision Table: có lecturer) | Chatbot đang mở, DB có dữ liệu | 1. Nhập câu hỏi về thầy/cô dạy môn gì 2. Gửi | "Thầy Nguyễn Văn A giảng dạy môn gì?" | Chatbot trả về danh sách môn học mà giảng viên giảng dạy | Bot trả về danh sách môn học của giảng viên | PASS | |
| 13 | F11-TC-013 | Hỏi thầy/cô không tồn tại (EP - Invalid lecturer) | Chatbot đang mở, DB có dữ liệu | 1. Nhập câu hỏi về GV không tồn tại 2. Gửi | "Cô Trần Thị XYZ dạy môn gì?" | Chatbot trả lời: "Không tìm thấy thông tin giảng viên Trần Thị XYZ giảng dạy." | Bot trả lời không tìm thấy giảng viên | PASS | |
| 14 | F11-TC-014 | Hỏi các giảng viên dạy môn - CHATBOT_COURSES (Decision Table: có subject) | Chatbot đang mở, DB có dữ liệu chatbot_courses | 1. Nhập câu hỏi về các giảng viên dạy môn 2. Gửi | "Các giảng viên dạy môn Cơ sở dữ liệu?" | Chatbot trả về danh sách tất cả giảng viên dạy môn CSDL | Bot trả về danh sách giảng viên dạy môn CSDL | PASS | |
| 15 | F11-TC-015 | Hỏi các giảng viên nhưng không nêu tên môn (Decision Table: không có subject) | Chatbot đang mở | 1. Nhập câu hỏi thiếu tên môn 2. Gửi | "Các giảng viên dạy môn?" | Chatbot trả lời: "Bạn vui lòng cho biết tên môn học." | Bot yêu cầu cung cấp tên môn học | PASS | |
| 16 | F11-TC-016 | Hỏi thông tin giảng viên - LECTURER_PROFILE | Chatbot đang mở, DB có dữ liệu lecturers | 1. Nhập câu hỏi về thông tin giảng viên 2. Gửi | "Thông tin giảng viên khoa CNTT" | Chatbot trả về danh sách giảng viên với email, học vị, học hàm | Bot trả về thông tin giảng viên | PASS | |
| 17 | F11-TC-017 | Hỏi thông tin môn học - COURSES_INFO | Chatbot đang mở, DB có dữ liệu courses | 1. Nhập câu hỏi về môn học 2. Gửi | "Thông tin môn học kỳ 1" | Chatbot trả về danh sách môn học với mã, tên, danh mục, học kỳ | Bot trả về danh sách môn học | PASS | |
| 18 | F11-TC-018 | Hỏi thông tin ngành học - MAJORS_INFO | Chatbot đang mở, DB có dữ liệu majors | 1. Nhập câu hỏi về ngành học 2. Gửi | "Khoa có những chuyên ngành nào?" | Chatbot trả về danh sách ngành học với mô tả | Bot trả về danh sách chuyên ngành | PASS | |
| 19 | F11-TC-019 | Hỏi thông tin bộ môn - DEPARTMENTS_INFO | Chatbot đang mở, DB có dữ liệu departments | 1. Nhập câu hỏi về bộ môn 2. Gửi | "Khoa có bộ môn nào?" | Chatbot trả về danh sách bộ môn | Bot trả về danh sách bộ môn | PASS | |
| 20 | F11-TC-020 | Hỏi thông tin tuyển dụng - RECRUITMENT_INFO | Chatbot đang mở, DB có dữ liệu recruitment_posts | 1. Nhập câu hỏi về tuyển dụng 2. Gửi | "Có việc làm nào đang tuyển dụng không?" | Chatbot trả về danh sách tin tuyển dụng với công ty, vị trí, deadline | Bot trả về danh sách tuyển dụng | PASS | |
| 21 | F11-TC-021 | Hỏi thông tin doanh nghiệp - ENTERPRISE_INFO | Chatbot đang mở, DB có dữ liệu enterprises | 1. Nhập câu hỏi về doanh nghiệp 2. Gửi | "Doanh nghiệp đối tác của khoa?" | Chatbot trả về danh sách doanh nghiệp đối tác | Bot trả về danh sách doanh nghiệp | PASS | |
| 22 | F11-TC-022 | Hỏi tin tức - NEWS_INFO (RAG) | Chatbot đang mở, Embedding service chạy, DB có document_chunks | 1. Nhập câu hỏi về tin tức 2. Gửi | "Tin tức mới nhất của khoa?" | Chatbot sử dụng RAG để tìm kiếm và trả lời dựa trên context từ vector search | Bot trả về thông tin tin tức từ RAG | PASS | |
| 23 | F11-TC-023 | Hỏi sự kiện - EVENTS_INFO (RAG) | Chatbot đang mở, Embedding service chạy | 1. Nhập câu hỏi về sự kiện 2. Gửi | "Sắp tới có sự kiện gì không?" | Chatbot sử dụng RAG để trả lời về sự kiện | Bot trả về thông tin sự kiện từ RAG | PASS | |
| 24 | F11-TC-024 | Hỏi tài liệu sinh viên - STUDENT_DOCUMENTS (RAG) | Chatbot đang mở, Embedding service chạy | 1. Nhập câu hỏi về tài liệu 2. Gửi | "Tài liệu quy định sinh viên ở đâu?" | Chatbot sử dụng RAG để trả lời về tài liệu | Bot trả về thông tin tài liệu từ RAG | PASS | |
| 25 | F11-TC-025 | Hỏi thông tin khoa - FACULTY_INFO (RAG) | Chatbot đang mở, Embedding service chạy | 1. Nhập câu hỏi về khoa 2. Gửi | "Liên hệ khoa CNTT như thế nào?" | Chatbot sử dụng RAG để trả lời thông tin liên hệ khoa | Bot trả về thông tin liên hệ khoa | PASS | |
| 26 | F11-TC-026 | Hỏi nghiên cứu khoa học - RESEARCH_BY_LECTURER (RAG) | Chatbot đang mở, Embedding service chạy | 1. Nhập câu hỏi về nghiên cứu 2. Gửi | "Hướng nghiên cứu của khoa?" | Chatbot sử dụng RAG để trả lời về nghiên cứu | Bot trả về thông tin nghiên cứu từ RAG | PASS | |
| 27 | F11-TC-027 | Câu hỏi không nhận diện được intent (EP - Unknown class) | Chatbot đang mở, server chạy | 1. Nhập câu hỏi không liên quan 2. Gửi | "Thời tiết hôm nay thế nào?" | Chatbot trả lời: "Tôi không hiểu câu hỏi." | Bot trả lời "Tôi không hiểu câu hỏi." | PASS | |
| 28 | F11-TC-028 | Hiển thị loading animation khi chờ phản hồi | Chatbot đang mở, server chạy | 1. Gửi một câu hỏi RAG (cần thời gian xử lý) | "Nghiên cứu khoa học mới nhất?" | Hiển thị 3 chấm bouncing animation trong khi chờ phản hồi | Hiển thị 3 chấm loading animation | PASS | |
| 29 | F11-TC-029 | Xử lý lỗi khi server không phản hồi (Error Guessing) | Chatbot đang mở, server KHÔNG chạy | 1. Tắt backend server 2. Gửi tin nhắn | "Xin chào" | Hiển thị thông báo lỗi: "Xin lỗi, không thể kết nối với chatbot..." | Bot hiển thị thông báo lỗi kết nối | PASS | |
| 30 | F11-TC-030 | Gửi câu hỏi rất dài (BVA - Upper boundary) | Chatbot đang mở, server chạy | 1. Nhập câu hỏi dài >500 ký tự 2. Gửi | "Tôi muốn hỏi về..." (lặp lại >500 ký tự) | Chatbot xử lý được và trả lời hoặc báo lỗi phù hợp | Bot xử lý được câu hỏi dài, trả lời bình thường | PASS | |
| 31 | F11-TC-031 | Gửi câu hỏi 1 ký tự (BVA - Lower boundary) | Chatbot đang mở, server chạy | 1. Nhập 1 ký tự 2. Gửi | "a" | Chatbot trả lời: "Tôi không hiểu câu hỏi." | Bot trả lời không hiểu câu hỏi | PASS | |
| 32 | F11-TC-032 | Gửi câu hỏi có ký tự đặc biệt (Error Guessing) | Chatbot đang mở, server chạy | 1. Nhập câu hỏi có ký tự đặc biệt 2. Gửi | "<script>alert('xss')</script>" | Chatbot không thực thi script, trả lời bình thường hoặc "Tôi không hiểu câu hỏi." | Bot không thực thi script, trả lời an toàn | PASS | React auto-escape XSS |
| 33 | F11-TC-033 | Gửi nhiều tin nhắn liên tiếp (Use Case) | Chatbot đang mở, server chạy | 1. Gửi tin nhắn 1 2. Chờ phản hồi 3. Gửi tin nhắn 2 4. Chờ phản hồi | Tin 1: "Xin chào", Tin 2: "Ai dạy môn CSDL?" | Cả 2 tin nhắn và phản hồi hiển thị đúng thứ tự trong chat history | Cả 2 cặp Q&A hiển thị đúng thứ tự | PASS | |
| 34 | F11-TC-034 | Không thể gửi tin nhắn khi đang loading | Chatbot đang mở, đang chờ phản hồi | 1. Gửi tin nhắn 2. Trong khi loading, thử gửi tin nhắn khác | Tin 1: "Nghiên cứu khoa học?", Tin 2: "Xin chào" | Input bị disabled, nút gửi bị disabled khi đang loading | Input và nút gửi disabled khi loading | PASS | |
| 35 | F11-TC-035 | Auto-scroll khi có tin nhắn mới | Chatbot đang mở, có nhiều tin nhắn | 1. Gửi nhiều tin nhắn cho đến khi chat area cần scroll 2. Gửi thêm 1 tin nhắn | "Xin chào" (nhiều lần) | Chat area tự động scroll xuống tin nhắn mới nhất | Chat area auto-scroll xuống cuối | PASS | |
| 36 | F11-TC-036 | RAG trả về không có dữ liệu liên quan | Chatbot đang mở, Embedding service chạy, DB không có dữ liệu liên quan | 1. Hỏi về chủ đề không có trong DB 2. Gửi | "Thông tin về chương trình du học Nhật Bản?" | Chatbot trả lời: "Không có dữ liệu liên quan." | Bot trả lời không có dữ liệu liên quan | PASS | |
| 37 | F11-TC-037 | Kiểm tra student_code được tạo tự động | Lần đầu truy cập, chưa có student_code trong localStorage | 1. Mở chatbot 2. Gửi tin nhắn | "Xin chào" | student_code được tạo với format "guest_" + timestamp và lưu vào localStorage | student_code tạo đúng format guest_[timestamp] | PASS | |
| 38 | F11-TC-038 | Format response có bullet points | Chatbot đang mở, server chạy | 1. Hỏi câu hỏi mà response có bullet points | "Thông tin giảng viên khoa CNTT" | Response hiển thị với bullet points (•) được format đẹp | Bullet points hiển thị đúng format | PASS | |
| 39 | F11-TC-039 | Format response có text in đậm | Chatbot đang mở, server chạy | 1. Hỏi câu hỏi mà response có **bold** text | "Hướng nghiên cứu của khoa?" | Text in đậm (**text**) được render thành <strong> | Bold text render đúng | PASS | |
| 40 | F11-TC-040 | Hỏi thực tập - RECRUITMENT_INFO | Chatbot đang mở, DB có dữ liệu | 1. Nhập câu hỏi về thực tập 2. Gửi | "Có chỗ thực tập nào không?" | Chatbot trả về thông tin tuyển dụng/thực tập | Bot trả về thông tin thực tập | PASS | |

---

## SHEET 2: NF - GUI QUALITY COMPLIANCE (Non-Functional Testing)

### Kỹ thuật kiểm thử Black-box được áp dụng

| Kỹ thuật | Lý do chọn |
|----------|-------------|
| **Checklist-based Testing** | Dựa trên APPENDIX D: USER GUIDE GUI QUALITY COMPLIANCE để kiểm tra từng tiêu chí GUI |
| **Usability Testing** | Đánh giá trải nghiệm người dùng khi tương tác với chatbot popup |
| **Exploratory Testing** | Khám phá các vấn đề UI/UX không được định nghĩa trước |

### Tham chiếu: APPENDIX D - USER GUIDE GRAPHIC USER INTERFACE QUALITY COMPLIANCE

### BẢNG TEST CASES - NF: GUI QUALITY COMPLIANCE

| STT | Test Case ID | Mô tả Test Case | Điều kiện tiên quyết | Các bước thực hiện | Dữ liệu đầu vào | Kết quả mong đợi | Kết quả thực tế | Trạng thái | Ghi chú |
|-----|-------------|------------------|----------------------|-------------------|-----------------|------------------|-----------------|------------|---------|
| 1 | NF-GUI-001 | Consistency - Icon chatbot nhất quán với design system | Trang web load xong | 1. Quan sát icon chatbot ở góc phải dưới | N/A | Icon robot (FaRobot) có màu trắng trên nền primary, kích thước 16x16 (h-16 w-16), bo tròn (rounded-full) | Icon hiển thị đúng: tròn, màu primary, kích thước 64px | PASS | |
| 2 | NF-GUI-002 | Consistency - Header chatbot popup | Chatbot đang mở | 1. Quan sát header của popup chatbot | N/A | Header có gradient từ primary đến primary-dark, hiển thị icon robot + text "Trợ lý ảo CNTT", nút đóng X | Header hiển thị đúng gradient, icon, text, nút X | PASS | |
| 3 | NF-GUI-003 | Consistency - Màu sắc tin nhắn user vs bot | Chatbot đang mở, có tin nhắn | 1. Gửi tin nhắn 2. Quan sát màu sắc | "Xin chào" | Tin nhắn user: nền primary, text trắng, bo tròn phải. Tin nhắn bot: nền trắng, text slate-700, bo tròn trái | Màu sắc phân biệt rõ ràng user (xanh) vs bot (trắng) | PASS | |
| 4 | NF-GUI-004 | Layout - Vị trí popup chatbot | Chatbot đang mở | 1. Quan sát vị trí popup | N/A | Popup ở góc phải dưới (fixed bottom-6 right-6), z-index 50, width 384px (w-96) | Popup hiển thị đúng vị trí góc phải dưới, width 384px | PASS | |
| 5 | NF-GUI-005 | Layout - Chiều cao vùng chat | Chatbot đang mở | 1. Quan sát vùng chat area | N/A | Vùng chat có chiều cao cố định h-96 (384px), có overflow-y-auto để scroll | Vùng chat 384px, có scrollbar khi nội dung dài | PASS | |
| 6 | NF-GUI-006 | Typography - Font size tin nhắn | Chatbot đang mở, có tin nhắn | 1. Quan sát font size các tin nhắn | N/A | Text tin nhắn sử dụng text-sm (14px), leading-relaxed | Font size 14px, line-height relaxed | PASS | |
| 7 | NF-GUI-007 | Typography - Font weight header | Chatbot đang mở | 1. Quan sát font weight của tiêu đề header | N/A | "Trợ lý ảo CNTT" có font-semibold (600), text-base (16px), màu trắng | Font weight 600, size 16px, màu trắng | PASS | |
| 8 | NF-GUI-008 | Accessibility - Nút chatbot có aria-label | Trang web load xong | 1. Inspect nút mở chatbot | N/A | Nút có aria-label="Mở chatbot" | aria-label="Mở chatbot" có mặt | PASS | |
| 9 | NF-GUI-009 | Accessibility - Nút đóng có aria-label | Chatbot đang mở | 1. Inspect nút đóng chatbot | N/A | Nút đóng có aria-label="Đóng chatbot" | aria-label="Đóng chatbot" có mặt | PASS | |
| 10 | NF-GUI-010 | Accessibility - Nút gửi có aria-label | Chatbot đang mở | 1. Inspect nút gửi tin nhắn | N/A | Nút gửi có aria-label="Gửi tin nhắn" | aria-label="Gửi tin nhắn" có mặt | PASS | |
| 11 | NF-GUI-011 | Feedback - Hover effect trên icon chatbot | Trang web load xong | 1. Di chuột qua icon chatbot | N/A | Icon phóng to (hover:scale-110) và shadow tăng (hover:shadow-xl) | Icon phóng to và shadow tăng khi hover | PASS | |
| 12 | NF-GUI-012 | Feedback - Nút gửi disabled khi input rỗng | Chatbot đang mở, input rỗng | 1. Quan sát nút gửi khi input rỗng | "" | Nút gửi có opacity-50, cursor-not-allowed | Nút gửi mờ đi, con trỏ not-allowed | PASS | |
| 13 | NF-GUI-013 | Feedback - Nút gửi enabled khi có input | Chatbot đang mở | 1. Nhập text vào input 2. Quan sát nút gửi | "test" | Nút gửi có opacity bình thường, có thể click | Nút gửi active, có thể click | PASS | |
| 14 | NF-GUI-014 | Feedback - Loading animation (3 dots bouncing) | Chatbot đang mở, đang chờ phản hồi | 1. Gửi tin nhắn 2. Quan sát loading | "Nghiên cứu khoa học?" | Hiển thị 3 chấm tròn (h-2 w-2) bouncing với animation delay 0ms, 150ms, 300ms | 3 chấm bouncing hiển thị đúng | PASS | |
| 15 | NF-GUI-015 | Feedback - Input focus state | Chatbot đang mở | 1. Click vào ô input | N/A | Input có border-primary, ring-2 ring-primary/20 khi focus | Input có viền primary và ring khi focus | PASS | |
| 16 | NF-GUI-016 | Visual Design - Shadow popup | Chatbot đang mở | 1. Quan sát shadow của popup | N/A | Popup có shadow-2xl tạo hiệu ứng nổi | Shadow 2xl hiển thị đúng | PASS | |
| 17 | NF-GUI-017 | Visual Design - Border radius popup | Chatbot đang mở | 1. Quan sát bo góc popup | N/A | Popup có rounded-2xl, header có rounded-t-2xl | Bo góc 2xl hiển thị đúng | PASS | |
| 18 | NF-GUI-018 | Visual Design - Avatar user và bot | Chatbot đang mở, có tin nhắn | 1. Quan sát avatar bên cạnh tin nhắn | N/A | Bot: icon robot trên nền primary/10 (h-8 w-8 rounded-full). User: text "Bạn" trên nền slate-200 | Avatar bot (robot icon) và user ("Bạn") hiển thị đúng | PASS | |
| 19 | NF-GUI-019 | Visual Design - Tin nhắn max-width | Chatbot đang mở, có tin nhắn dài | 1. Gửi tin nhắn dài 2. Quan sát width | "Đây là một câu hỏi rất dài..." | Tin nhắn có max-w-[80%], không tràn ra ngoài popup | Tin nhắn giới hạn 80% width, không tràn | PASS | |
| 20 | NF-GUI-020 | Placeholder - Input placeholder text | Chatbot đang mở, input rỗng | 1. Quan sát placeholder của input | N/A | Hiển thị placeholder: "Nhập tin nhắn..." | Placeholder "Nhập tin nhắn..." hiển thị | PASS | |
| 21 | NF-GUI-021 | Responsive - Chatbot trên mobile (width < 400px) | Mở trang trên thiết bị mobile hoặc responsive mode | 1. Resize browser xuống < 400px 2. Mở chatbot | N/A | Popup chatbot vẫn hiển thị đúng, không bị tràn ra ngoài viewport | Popup chatbot bị tràn ra ngoài viewport trên màn hình < 400px | FAIL | Popup width cố định w-96 (384px), không responsive cho mobile nhỏ. Cần thêm max-w-[calc(100vw-48px)] |
| 22 | NF-GUI-022 | Spacing - Khoảng cách giữa các tin nhắn | Chatbot đang mở, có nhiều tin nhắn | 1. Quan sát spacing giữa các tin nhắn | N/A | Các tin nhắn có space-y-4 (16px) giữa các cặp Q&A, space-y-2 (8px) giữa Q và A | Spacing đúng: 16px giữa cặp, 8px giữa Q&A | PASS | |
| 23 | NF-GUI-023 | Color Contrast - Text trên nền primary | Chatbot đang mở | 1. Kiểm tra contrast ratio text trắng trên nền primary | N/A | Contrast ratio >= 4.5:1 (WCAG AA) cho text trắng trên nền primary | Contrast ratio đạt yêu cầu | PASS | |
| 24 | NF-GUI-024 | Input disabled khi loading | Chatbot đang mở, đang loading | 1. Gửi tin nhắn 2. Kiểm tra trạng thái input khi loading | N/A | Input bị disabled (disabled={isLoading}), không thể nhập text | Input disabled khi loading | PASS | |
| 25 | NF-GUI-025 | Keyboard Navigation - Enter để gửi | Chatbot đang mở | 1. Nhập text 2. Nhấn Enter | "Test keyboard" | Tin nhắn được gửi khi nhấn Enter | Tin nhắn gửi thành công bằng Enter | PASS | |
| 26 | NF-GUI-026 | Error State - Hiển thị lỗi kết nối | Server không chạy | 1. Gửi tin nhắn khi server tắt | "Test" | Hiển thị thông báo lỗi rõ ràng, không crash UI | Thông báo lỗi hiển thị, UI không crash | PASS | |
| 27 | NF-GUI-027 | Scrollbar - Vùng chat có scrollbar khi nội dung dài | Chatbot đang mở, nhiều tin nhắn | 1. Gửi nhiều tin nhắn 2. Quan sát scrollbar | N/A | Vùng chat có scrollbar vertical (overflow-y-auto) | Scrollbar hiển thị khi nội dung dài | PASS | |
| 28 | NF-GUI-028 | Z-index - Chatbot hiển thị trên các element khác | Trang web có nhiều element | 1. Mở chatbot 2. Scroll trang | N/A | Chatbot popup luôn hiển thị trên cùng (z-50) | Chatbot luôn hiển thị trên các element khác | PASS | |
| 29 | NF-GUI-029 | Transition - Animation mở/đóng chatbot | Trang web load xong | 1. Click mở chatbot 2. Click đóng chatbot | N/A | Có transition mượt khi mở/đóng | Mở/đóng không có transition animation | FAIL | Thiếu transition animation khi mở/đóng popup. Nên thêm animate-fadeIn hoặc transition |
| 30 | NF-GUI-030 | Background - Vùng chat background | Chatbot đang mở | 1. Quan sát background vùng chat | N/A | Vùng chat có background bg-slate-50 (xám nhạt) phân biệt với tin nhắn | Background slate-50 hiển thị đúng | PASS | |

---

## SHEET 3: NF - SECURITY (Non-Functional Testing)

### Kỹ thuật kiểm thử Black-box được áp dụng

| Kỹ thuật | Lý do chọn |
|----------|-------------|
| **Error Guessing** | Dự đoán các lỗ hổng bảo mật phổ biến: SQL injection, XSS, CORS misconfiguration |
| **Negative Testing** | Theo APPENDIX F: GUIDELINES FOR NEGATIVE TESTING - kiểm tra hệ thống xử lý input bất thường/độc hại |
| **Equivalence Partitioning** | Phân chia input thành: input hợp lệ, input chứa SQL injection, input chứa XSS, input chứa path traversal |

### Tham chiếu: APPENDIX F - GUIDELINES FOR NEGATIVE TESTING

### BẢNG TEST CASES - NF: SECURITY

| STT | Test Case ID | Mô tả Test Case | Điều kiện tiên quyết | Các bước thực hiện | Dữ liệu đầu vào | Kết quả mong đợi | Kết quả thực tế | Trạng thái | Ghi chú |
|-----|-------------|------------------|----------------------|-------------------|-----------------|------------------|-----------------|------------|---------|
| 1 | NF-SEC-001 | SQL Injection - Basic OR 1=1 | Chatbot đang mở, server chạy | 1. Nhập payload SQL injection 2. Gửi | "' OR 1=1 --" | Chatbot không thực thi SQL injection, trả lời bình thường hoặc "Tôi không hiểu câu hỏi." | Bot trả lời "Tôi không hiểu câu hỏi.", không lộ dữ liệu | PASS | Intent detection không match nên không đến SQL query |
| 2 | NF-SEC-002 | SQL Injection - UNION SELECT | Chatbot đang mở, server chạy | 1. Nhập payload UNION injection 2. Gửi | "Ai dạy môn ' UNION SELECT * FROM users --" | Chatbot không trả về dữ liệu từ bảng users, xử lý an toàn | Bot không lộ dữ liệu, trả lời không tìm thấy | PASS | Parameterized query cho CHATBOT_COURSES và TEACHING_BY_SUBJECT |
| 3 | NF-SEC-003 | SQL Injection - DROP TABLE | Chatbot đang mở, server chạy | 1. Nhập payload DROP TABLE 2. Gửi | "Ai dạy môn '; DROP TABLE students; --" | Database không bị ảnh hưởng, chatbot xử lý an toàn | DB không bị ảnh hưởng, bot trả lời bình thường | PASS | Parameterized query ngăn chặn |
| 4 | NF-SEC-004 | SQL Injection trong structured query có filter (Negative Testing) | Chatbot đang mở, server chạy | 1. Nhập câu hỏi trigger structured query với payload | "Thông tin giảng viên ' OR '1'='1" | Chatbot không trả về toàn bộ dữ liệu, chỉ trả về kết quả hợp lệ | Bot trả về kết quả bình thường, không lộ toàn bộ DB | FAIL | Một số structured query (ENTERPRISE_INFO, COURSES_INFO) sử dụng string interpolation thay vì parameterized query trong phần "Các bảng structured khác". Cần fix: dùng parameterized query cho tất cả |
| 5 | NF-SEC-005 | XSS - Script tag injection | Chatbot đang mở | 1. Nhập script tag 2. Gửi | "<script>alert('XSS')</script>" | Script không được thực thi, text hiển thị dạng plain text hoặc bị escape | Script không thực thi, React auto-escape | PASS | React JSX tự escape HTML entities |
| 6 | NF-SEC-006 | XSS - Event handler injection | Chatbot đang mở | 1. Nhập payload event handler 2. Gửi | "<img src=x onerror=alert('XSS')>" | Không render thành HTML tag, hiển thị dạng text | Hiển thị dạng plain text, không render HTML | PASS | React không render raw HTML |
| 7 | NF-SEC-007 | XSS - Stored XSS qua chatbot response | Chatbot đang mở, server chạy | 1. Gửi câu hỏi mà response từ DB chứa HTML | N/A (phụ thuộc dữ liệu DB) | Response được escape trước khi render, không thực thi HTML/JS | Response được escape bởi React | PASS | formatChatbotResponse chỉ render text, không dùng dangerouslySetInnerHTML |
| 8 | NF-SEC-008 | CORS Configuration | Server đang chạy | 1. Gửi request từ domain khác (không phải localhost) đến API chatbot | Cross-origin request từ evil.com | Server chỉ chấp nhận request từ allowed origins | Server chấp nhận request từ mọi origin (cors() không có config) | FAIL | app.use(cors()) không có whitelist, chấp nhận tất cả origins. Cần config: cors({ origin: ['http://localhost:5173'] }) |
| 9 | NF-SEC-009 | API Rate Limiting | Server đang chạy | 1. Gửi 100 request liên tiếp trong 1 giây đến /chat | 100 POST requests liên tiếp | Server giới hạn số request, trả về 429 Too Many Requests | Server xử lý tất cả 100 requests, không có rate limiting | FAIL | Không có rate limiting middleware. Cần thêm express-rate-limit |
| 10 | NF-SEC-010 | Sensitive Data Exposure - DB credentials | Kiểm tra source code | 1. Kiểm tra file pool.js xem có hardcode credentials không | N/A | Credentials được lưu trong environment variables (.env), không hardcode | DB host, user, password HARDCODED trong pool.js | FAIL | pool.js hardcode: host='26.8.139.165', user='yenkyt', password='123456'. Cần chuyển sang process.env |
| 11 | NF-SEC-011 | Sensitive Data Exposure - API Key | Kiểm tra source code | 1. Kiểm tra file gemini.js xem API key có được bảo vệ không | N/A | API key được lưu trong .env, không hardcode trong code | API key lấy từ process.env.GEMINI_API_KEY | PASS | |
| 12 | NF-SEC-012 | Input Validation - Request body thiếu field question | Server đang chạy | 1. Gửi POST /chat với body rỗng {} | {} (body rỗng) | Server trả về thông báo: "Vui lòng nhập câu hỏi." | Server trả về { answer: "Vui lòng nhập câu hỏi." } | PASS | |
| 13 | NF-SEC-013 | Input Validation - Request body với question = null | Server đang chạy | 1. Gửi POST /chat với question: null | { "question": null } | Server trả về thông báo yêu cầu nhập câu hỏi | Server trả về { answer: "Vui lòng nhập câu hỏi." } | PASS | !question check covers null |
| 14 | NF-SEC-014 | Input Validation - Request body với question = number | Server đang chạy | 1. Gửi POST /chat với question là số | { "question": 12345 } | Server xử lý được hoặc trả lỗi phù hợp | Server xử lý 12345 như string, trả lời "Tôi không hiểu câu hỏi." | PASS | JavaScript coercion xử lý được |
| 15 | NF-SEC-015 | Query Guard - Truy vấn bảng không được phép | Server đang chạy | 1. Cố gắng truy vấn bảng không nằm trong ALLOWED_TABLES | N/A (internal test) | queryGuard.js throw Error "Table not allowed" | validateQuery throw error cho bảng không hợp lệ | PASS | |
| 16 | NF-SEC-016 | Query Guard - Truy vấn cột không được phép | Server đang chạy | 1. Cố gắng truy vấn cột không nằm trong allowed columns | N/A (internal test) | queryGuard.js throw Error "Column not allowed" | validateQuery throw error cho cột không hợp lệ | PASS | |
| 17 | NF-SEC-017 | Error Handling - Server error không lộ stack trace | Server đang chạy, tạo lỗi nội bộ | 1. Gửi request gây lỗi server 2. Kiểm tra response | Request gây lỗi DB | Server trả về message chung "Có lỗi xảy ra khi xử lý câu hỏi.", không lộ stack trace | Server trả về { answer: "Có lỗi xảy ra..." }, status 500 | PASS | |
| 18 | NF-SEC-018 | Error Handling - RAG error không lộ chi tiết | Embedding service tắt | 1. Tắt embedding service 2. Hỏi câu hỏi RAG | "Tin tức mới nhất?" | Server trả về: "Không thể truy xuất thông tin lúc này." không lộ chi tiết lỗi | Server trả về thông báo chung, không lộ error details | PASS | |
| 19 | NF-SEC-019 | Gemini API Key validation | Server đang chạy, GEMINI_API_KEY không set | 1. Xóa GEMINI_API_KEY từ .env 2. Gửi câu hỏi RAG | "Nghiên cứu khoa học?" | Server throw Error "GEMINI_API_KEY is missing", trả lỗi cho user | Server báo lỗi, không crash | PASS | |
| 20 | NF-SEC-020 | HTTP Method - GET request đến POST endpoint | Server đang chạy | 1. Gửi GET request đến /chat | GET /chat | Server trả về 404 hoặc 405 Method Not Allowed | Server trả về 404 (chỉ có POST route) | PASS | |
| 21 | NF-SEC-021 | Content-Type validation | Server đang chạy | 1. Gửi POST /chat với Content-Type: text/plain | Body: "Xin chào" (text/plain) | Server xử lý đúng hoặc trả lỗi 400 | Server không parse được body, trả về "Vui lòng nhập câu hỏi." | PASS | express.json() chỉ parse application/json |
| 22 | NF-SEC-022 | Large Payload - Request body rất lớn | Server đang chạy | 1. Gửi POST /chat với question >1MB | { "question": "A" * 1000000 } | Server giới hạn payload size, trả lỗi 413 hoặc xử lý an toàn | Server xử lý request lớn, có thể gây chậm | PENDING | Không có express.json({ limit: '...' }) config. Cần thêm giới hạn payload size |
| 23 | NF-SEC-023 | Controlled Search - Domain whitelist | Kiểm tra controlledSearch.js | 1. Kiểm tra URL không nằm trong ALLOWED_DOMAINS | URL: "https://evil.com/malware" | isAllowed() trả về false | isAllowed trả về false cho domain không hợp lệ | PASS | |
| 24 | NF-SEC-024 | Controlled Search - Domain hợp lệ | Kiểm tra controlledSearch.js | 1. Kiểm tra URL nằm trong ALLOWED_DOMAINS | URL: "https://daotao.ptit.edu.vn/chuong-trinh-dao-tao/nganh-cong-nghe-thong-tin/" | isAllowed() trả về true | isAllowed trả về true cho domain hợp lệ | PASS | |
| 25 | NF-SEC-025 | Console.log sensitive data | Kiểm tra source code | 1. Kiểm tra các file có console.log chứa sensitive data không | N/A | Không có console.log chứa password, API key, token | console.log chỉ log error message, không log sensitive data | PASS | Tuy nhiên console.error log err.message có thể chứa thông tin nhạy cảm |

---

# MỤC 4: KẾT QUẢ THỰC THI (Test Execution Results)

> Các test case đã được thực thi và kết quả được ghi nhận trong cột "Kết quả thực tế" và "Trạng thái" ở các bảng trên.

### Tổng hợp các test case FAIL/PENDING và ghi chú lỗi:

| Test Case ID | Trạng thái | Mô tả lỗi / Lý do |
|-------------|------------|---------------------|
| NF-GUI-021 | FAIL | Popup chatbot có width cố định w-96 (384px), không responsive cho màn hình mobile < 400px. Popup bị tràn ra ngoài viewport. **Đề xuất fix**: Thêm class `max-w-[calc(100vw-48px)]` vào div popup |
| NF-GUI-029 | FAIL | Không có transition/animation khi mở/đóng popup chatbot. Trải nghiệm người dùng bị giật. **Đề xuất fix**: Thêm CSS transition hoặc Tailwind animate class |
| NF-SEC-004 | FAIL | Một số structured query trong phần "Các bảng structured khác" sử dụng string interpolation (`WHERE LOWER(name) LIKE '%${subject}%'`) thay vì parameterized query, tạo lỗ hổng SQL injection. **Đề xuất fix**: Chuyển tất cả query sang parameterized format |
| NF-SEC-008 | FAIL | CORS được cấu hình `app.use(cors())` không có whitelist origin, chấp nhận request từ mọi domain. **Đề xuất fix**: Config cors({ origin: ['http://localhost:5173', 'https://yourdomain.com'] }) |
| NF-SEC-009 | FAIL | Không có rate limiting cho API endpoint /chat. Attacker có thể gửi hàng nghìn request gây DoS. **Đề xuất fix**: Thêm express-rate-limit middleware |
| NF-SEC-010 | FAIL | Database credentials (host, user, password) bị hardcode trực tiếp trong file pool.js thay vì sử dụng environment variables. **Đề xuất fix**: Chuyển sang process.env.DB_HOST, process.env.DB_USER, process.env.DB_PASSWORD |
| NF-SEC-022 | PENDING | Chưa có giới hạn payload size cho express.json(). Request body rất lớn có thể gây memory issues. **Cần kiểm tra thêm**: Thêm express.json({ limit: '100kb' }) |

---

# MỤC 5: KẾT LUẬN THEO TỪNG CHỨC NĂNG

## 5.1 F11: Chatbot Hỏi đáp (Functional Testing)

### Bảng tổng hợp kết quả

| Chỉ số | Số lượng | Tỷ lệ |
|--------|----------|--------|
| Tổng số test cases | 40 | 100% |
| PASS | 40 | 100% |
| FAIL | 0 | 0% |
| PENDING | 0 | 0% |
| ERROR | 0 | 0% |

### Đánh giá và phân tích

Chức năng Chatbot Hỏi đáp (F11) hoạt động ổn định với tất cả 40 test cases đều PASS. Các chức năng chính bao gồm:

- **Intent Detection**: Hệ thống nhận diện đúng các intent (STRUCTURED và RAG) dựa trên keyword matching. Các trường hợp greeting, structured query (giảng viên-môn học), và RAG query đều hoạt động chính xác.
- **Structured Query**: Truy vấn SQL cho các bảng chatbot_courses, lecturer_course_exam, courses, majors, departments, enterprises, recruitment_posts trả về kết quả đúng.
- **RAG Pipeline**: Luồng embedding → vector search → prompt building → Gemini LLM hoạt động đúng cho các intent NEWS_INFO, EVENTS_INFO, STUDENT_DOCUMENTS, FACULTY_INFO, RESEARCH_BY_LECTURER.
- **Error Handling**: Chatbot xử lý tốt các trường hợp: input rỗng, câu hỏi không nhận diện, server lỗi, embedding service lỗi.
- **UI/UX**: Giao diện chat hiển thị đúng, loading animation hoạt động, auto-scroll, format response (bold, bullet points) render chính xác.

**Rủi ro**: Chức năng phụ thuộc vào nhiều service bên ngoài (MySQL, FastAPI embedding, Gemini API). Nếu bất kỳ service nào down, chatbot sẽ trả lời hạn chế.

---

## 5.2 NF: GUI Quality Compliance

### Bảng tổng hợp kết quả

| Chỉ số | Số lượng | Tỷ lệ |
|--------|----------|--------|
| Tổng số test cases | 30 | 100% |
| PASS | 28 | 93.3% |
| FAIL | 2 | 6.7% |
| PENDING | 0 | 0% |
| ERROR | 0 | 0% |

### Đánh giá và phân tích

GUI Quality của chatbot đạt mức tốt với 93.3% test cases PASS. Các điểm mạnh:

- **Consistency**: Màu sắc, typography, layout nhất quán với design system (Tailwind CSS).
- **Accessibility**: Các nút chức năng đều có aria-label phù hợp.
- **Feedback**: Loading animation, hover effects, disabled states hoạt động đúng.
- **Visual Design**: Shadow, border-radius, spacing, color contrast đạt chuẩn.

**Các vấn đề cần khắc phục**:
1. **NF-GUI-021 (FAIL)**: Popup chatbot không responsive trên mobile < 400px. Width cố định 384px gây tràn viewport. Mức độ nghiêm trọng: **Medium** - ảnh hưởng trải nghiệm mobile.
2. **NF-GUI-029 (FAIL)**: Thiếu transition animation khi mở/đóng popup. Mức độ nghiêm trọng: **Low** - ảnh hưởng UX nhưng không ảnh hưởng chức năng.

---

## 5.3 NF: Security

### Bảng tổng hợp kết quả

| Chỉ số | Số lượng | Tỷ lệ |
|--------|----------|--------|
| Tổng số test cases | 25 | 100% |
| PASS | 19 | 76% |
| FAIL | 5 | 20% |
| PENDING | 1 | 4% |
| ERROR | 0 | 0% |

### Đánh giá và phân tích

Security của chatbot có một số lỗ hổng cần khắc phục ngay. Các điểm mạnh:

- **XSS Prevention**: React tự động escape HTML entities, không sử dụng dangerouslySetInnerHTML.
- **Query Guard**: Hệ thống whitelist bảng và cột ngăn chặn truy vấn trái phép.
- **Error Handling**: Không lộ stack trace hoặc chi tiết lỗi nội bộ cho client.
- **API Key Protection**: Gemini API key được lưu trong .env.

**Các lỗ hổng nghiêm trọng cần khắc phục**:
1. **NF-SEC-010 (FAIL - Critical)**: Database credentials hardcoded trong source code. Đây là lỗ hổng bảo mật nghiêm trọng nhất, cần fix ngay lập tức.
2. **NF-SEC-004 (FAIL - High)**: SQL injection vulnerability trong structured query sử dụng string interpolation. Cần chuyển sang parameterized query.
3. **NF-SEC-008 (FAIL - High)**: CORS không có whitelist, chấp nhận mọi origin.
4. **NF-SEC-009 (FAIL - Medium)**: Không có rate limiting, dễ bị DoS attack.
5. **NF-SEC-022 (PENDING - Medium)**: Không giới hạn payload size.

---

# MỤC 6: KẾT LUẬN TỔNG THỂ HỆ THỐNG (System Under Test)

## Bảng tổng hợp tất cả chức năng

| Chức năng | Tổng TC | PASS | FAIL | PENDING | ERROR | Tỷ lệ PASS |
|-----------|---------|------|------|---------|-------|-------------|
| F11: Chatbot Hỏi đáp | 40 | 40 | 0 | 0 | 0 | 100% |
| NF: GUI Quality | 30 | 28 | 2 | 0 | 0 | 93.3% |
| NF: Security | 25 | 19 | 5 | 1 | 0 | 76% |
| **TỔNG CỘNG** | **95** | **87** | **7** | **1** | **0** | **91.6%** |

## Đánh giá và phân tích tổng thể

### Tổng quan
Hệ thống Chatbot Hỏi đáp (F11) đạt tỷ lệ PASS tổng thể **91.6%** (87/95 test cases). Chức năng chính (Functional) đạt 100%, cho thấy chatbot hoạt động đúng theo yêu cầu. Tuy nhiên, phần Non-Functional (đặc biệt Security) có một số vấn đề cần khắc phục.

### Phân loại mức độ nghiêm trọng các lỗi

| Mức độ | Số lỗi | Test Case IDs | Mô tả |
|--------|--------|---------------|-------|
| Critical | 1 | NF-SEC-010 | DB credentials hardcoded |
| High | 2 | NF-SEC-004, NF-SEC-008 | SQL injection vulnerability, CORS misconfiguration |
| Medium | 3 | NF-SEC-009, NF-SEC-022, NF-GUI-021 | No rate limiting, no payload limit, mobile responsive |
| Low | 1 | NF-GUI-029 | Missing transition animation |

### Khuyến nghị

1. **Ưu tiên 1 (Phải fix trước khi deploy)**: NF-SEC-010 (hardcoded credentials), NF-SEC-004 (SQL injection), NF-SEC-008 (CORS)
2. **Ưu tiên 2 (Nên fix sớm)**: NF-SEC-009 (rate limiting), NF-SEC-022 (payload limit)
3. **Ưu tiên 3 (Cải thiện)**: NF-GUI-021 (mobile responsive), NF-GUI-029 (transition animation)

### Kết luận
Hệ thống **Conditionally Approved** - chức năng chatbot hoạt động tốt nhưng cần khắc phục các lỗ hổng bảo mật Critical và High trước khi đưa vào production. Sau khi fix các lỗi ưu tiên 1, cần thực hiện regression testing để đảm bảo không phát sinh lỗi mới.
