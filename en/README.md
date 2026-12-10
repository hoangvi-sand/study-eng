# Bộ Huấn Luyện AI Gia Sư Tiếng Anh (`Study Eng` — Mất gốc A1–A2)

Thư mục này chứa bộ tài liệu huấn luyện AI (ChatGPT Project, Custom GPT, Claude Project, Gemini Gem hoặc Web Chat cục bộ `free-ai-models`) thành **Gia sư Tiếng Anh 1-kèm-1** dành riêng cho người Việt mới bắt đầu, kết hợp **Giao tiếp hằng ngày** và **Tiếng Anh nhà máy điện tử SMT/AOI**.

## Danh sách tệp
1. [index.html](file:///c:/d/project/Study/en/index.html) — **Ứng dụng Web học tiếng Anh độc lập (Zero-Dependency)** mở trực tiếp bằng trình duyệt Chrome/Edge (`file:///...`), đầy đủ 9 phân hệ: Tổng quan + Biểu đồ SVG, Bài học & Bộ tạo bài học, AI Gia sư (Mic + Giọng đọc + Gemini/Groq/OpenRouter/Offline), Flashcard SM-2, Từ điển Oxford 3000 + SMT/AOI, Bảng IPA + Shadowing + Nghe chép chính tả, Ngữ pháp & Bẫy người Việt, Thi thử bấm giờ, Sao lưu JSON & Xuất Anki.
2. [01_System_Instructions_English.txt](file:///c:/d/project/Study/en/01_System_Instructions_English.txt) — Bộ luật sư phạm cốt lõi (giải thích tiếng Việt dễ hiểu, luôn kèm IPA + mẹo đọc gần âm Việt, cảnh báo bẫy người Việt hay gặp, sửa lỗi 3 bước, đóng vai từng lượt ngắn, ôn tập Flashcard SRS).
3. [02_Knowledge_Base_English.md](file:///c:/d/project/Study/en/02_Knowledge_Base_English.md) — Sổ tay kiến thức đầu vào gồm: Hồ sơ học viên, Kho từ vựng Đời sống + SMT/AOI, Ngữ pháp A1–A2 + Lỗi hay gặp, Kịch bản Roleplay, và Nhật ký SRS tự cập nhật.
4. [03_Prompts_Hang_Ngay.md](file:///c:/d/project/Study/en/03_Prompts_Hang_Ngay.md) — 6 Prompt thực chiến dùng hằng ngày (15–30 phút/ngày) từ học từ mới, luyện nói Voice Mode, ôn Flashcard SRS, đến viết tin nhắn công việc và train vòng lặp.
5. [04_Oxford_3000_A1_A2_Core_100.md](file:///c:/d/project/Study/en/04_Oxford_3000_A1_A2_Core_100.md) — Danh sách `100` từ vựng cốt lõi theo chuẩn **Oxford 3000 (CEFR A1–A2)** (tải kèm lên Project để AI dạy theo chuẩn quốc tế).
6. [05_Nguyen_Ly_Hoc_Nhanh_4_Tru_Cot.md](file:///c:/d/project/Study/en/05_Nguyen_Ly_Hoc_Nhanh_4_Tru_Cot.md) — Tóm tắt 5 nguyên lý học nhanh chuẩn quốc tế (4 Trụ cột `25% × 4`, Chunking, Active Recall, kỹ thuật `4–3–2`, Nghe 3 lượt).
7. [anki_study_eng_import.txt](file:///c:/d/project/Study/en/anki_study_eng_import.txt) — File nhập **Anki** 1-click (`200` thẻ: `150` thẻ Oxford 3000 A1–A2 + `30` thẻ SMT/AOI + `20` cụm giao tiếp sống còn, tự chia 3 sub-deck).
8. [oxford_3000_a1_a2_core_100.csv](file:///c:/d/project/Study/en/oxford_3000_a1_a2_core_100.csv) & [study_eng_full_200.csv](file:///c:/d/project/Study/en/study_eng_full_200.csv) — Bảng từ vựng UTF-8 mở trực tiếp bằng Excel hoặc Google Sheets.

## Hướng dẫn sử dụng nhanh
### Cách 1: Mở Web App độc lập trên máy (Nhanh nhất, 0 cài đặt)
- Nhấp đúp mở [index.html](file:///c:/d/project/Study/en/index.html) bằng Chrome hoặc Edge.
- Toàn bộ tiến độ học, Flashcard SM-2, lịch sử thi và từ thêm mới tự động lưu trong `localStorage` của trình duyệt. Có thể nhập Gemini/Groq/OpenRouter API Key ở tab **⚙️ Cài đặt** hoặc dùng ngay **Offline Tutor** hoàn toàn miễn phí.

### Cách 2: Dùng với ChatGPT Project (Có Voice Mode luyện nói)
1. Mở ChatGPT → Chọn **Projects** → **New Project** → Đặt tên `Study Eng`.
2. Mở mục **Instructions** → Dán toàn bộ nội dung [01_System_Instructions_English.txt](file:///c:/d/project/Study/en/01_System_Instructions_English.txt).
3. Mở mục **Files** → Tải lên [02_Knowledge_Base_English.md](file:///c:/d/project/Study/en/02_Knowledge_Base_English.md) và [04_Oxford_3000_A1_A2_Core_100.md](file:///c:/d/project/Study/en/04_Oxford_3000_A1_A2_Core_100.md).
4. Mở [03_Prompts_Hang_Ngay.md](file:///c:/d/project/Study/en/03_Prompts_Hang_Ngay.md), copy Prompt bạn muốn để bắt đầu học. Cuối tuần chạy **Prompt 6** và cập nhật lại file Knowledge Base.

### Cách 2: Nhập Flashcard vào Anki (PC / AnkiDroid)
1. Mở **Anki** trên máy tính → **File → Import...** → chọn [anki_study_eng_import.txt](file:///c:/d/project/Study/en/anki_study_eng_import.txt).
2. Anki sẽ tự nhận sẵn dấu phân cách Tab, HTML, Note type `Basic`, Tag (`Oxford3000`, `A1`, `A2`, `SMT_AOI`) và tạo 2 bộ thẻ con dưới `Study_Eng`: `Oxford_3000_A1_A2` (`100` thẻ) và `SMT_AOI` (`15` thẻ). Bấm **Import** là học được ngay.

### Cách 2: Dùng miễn phí trên máy với `free-ai-models`
Bạn cũng có thể dùng trực tiếp [Start_Free_AI_Chat.bat](file:///c:/d/project/free-ai-models/Start_Free_AI_Chat.bat) (`http://localhost:8765`), dán nội dung `01_System_Instructions_English.txt` làm System Prompt đầu cuộc trò chuyện và gửi kèm nội dung từ `02_Knowledge_Base_English.md`.
