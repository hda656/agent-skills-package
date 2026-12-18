# AI Narrative — Inventory dự án đã xác minh (2026-12)

Bối cảnh user: Product / UX Designer (Đang tìm job @ HCM), xây portfolio từ các case-study thật.
Dùng file này khi lặp lại task "kể AI đã dùng gì cho HR" — đối chiếu nhanh, không phải search lại từ đầu.

## Nguồn bằng chứng chính (nơi tìm ra claims thật)
- **Hermes session (state.db)**: `session_search(query=<tên dự án>, sort="newest")`. Các dự án như Portfolio/F2/MightyID được làm **trong Hermes**, KHÔNG có ở `~/.claude/projects/`.
- **Transcript Claude Code/Codex**: `~/.claude/projects/*/*.jsonl`. Với user này thư mục đó gần như chỉ chứa project `d:\CodexAnalysis` (17 session: "Sửa tài liệu UTM", "UAV traffic management platform", "UTM", ...).
- **Portfolio HTML + data**: `D:\ClaudeProjects\vibecode-ideas\13-portfolio-dem-day-sao\src\projects.json` — giàu số liệu (số màn, chức năng, GitBook `gb`/Figma `fg` links). Đọc trực tiếp.

## Kho claim đã xác minh (tầng "xác minh được")

| Dự án | Góc AI | Claim cụ thể (dùng được cho HR) | Độ chắc |
|---|---|---|---|
| **F2 Design System** | Design System | Xây **1.007 biến, 66 thành phần, mọi giá trị có nguồn gốc**; kiến trúc token 3 lớp (Raw→Semantic→Component, nguyên tắc NO CREATE) dựa Radix/IBM Carbon/shadcn; sinh **90+ trang tài liệu GitBook**; dùng **Figma API** export ảnh component chuẩn Carbon (Anatomy/Sizes/States); fix icon vỡ nét bằng **supersampling 4x**. | Cao (có session gốc 2026-09) |
| **UTM & khai báo định danh (drone)** | Luật/nghiệp vụ rủi ro cao | Đọc toàn văn luật + đối chiếu điều khoản (bịt 3 lỗi phân tích); đặc tả **115 chức năng + 399 tiêu chí nghiệm thu**; thiết kế >400 khung; mỗi quyết định gắn điều khoản; người dân chỉ trả lời **6 câu hỏi** (7 tầng thẩm quyền, 2 mốc hạn, 6 giấy tờ). | Cao (session "Sửa tài liệu UTM" trong CodexAnalysis) |
| **MightyHRM** (MightyID) | Quy mô lớn | 350+ màn (156 web / 195 mobile), 24 luồng; tách từ Maple Eduverse; chỉ ra tên/marketing/design lệch 3 điều. | Trung bình (suy luận từ case-study, chưa có session AI gốc minh chứng) |
| **Maple Eduverse / Timetable** (MightyID) | Governance/nợ legacy | 600+ màn, menu 30+→4 nhóm, gộp bản trùng lặp, giữ màn xếp TKB. | Trung bình |
| **Bot MightyID** | Quy mô lớn | 300+ màn, 14 luồng; tạo chatbot từ biểu mẫu kỹ thuật → trình hướng dẫn 2 lớp. | Trung bình |
| **Micol Management** | Domain regulated | 600+ màn admin, 11 góp ý KH, audit trail; khác ngành với giáo dục. | Trung bình |

## Khung HR (đã chốt với user)
- Positioning: **"tôi thiết kế quy trình AI, AI chạy khâu lặp lại/đối chiếu/quy mô — tôi giữ quyết định chiến lược."**
- Luôn đặt **F2 (Design System) kể trước** vì bằng chứng rõ nhất; UTM kể theo (nghiệp vụ + luật); MightyID nhóm sau (quy mô/governance).
- Ghi rõ độ chắc chắn cho từng claim; ưu tiên số liệu (số màn, tỷ lệ, tools) hơn mô tả chung.

## Thành phẩm hay chốt
- Xuất **dàn ý markdown kèm số liệu** để user đọc theo khi nói với HR.
- Hỏi trước giọng kể (STAR / tiếng Anh / 1-paragraph) trước khi viết dài.

## Bổ sung 11/12/2026 (từ memory Claude Code, xác minh được)
- **UTM:** AI đọc toàn văn luật (trích PDF Công báo bằng PyMuPDF); bộ tài liệu Markdown + AI_Huong_dan + du_lieu_mau.json làm nguồn chung; ChatGPT/Codex dựng/sửa Figma qua MCP, Claude soát và đo lại; đợt sửa 144 việc; file .md đầy đủ cho AI; xuất ảnh bằng Figma REST API.
- **F2 UI:** Claude Code đọc bảng biến Figma qua MCP (Plugin API) → script sinh tokens.css; QA tự động bằng puppeteer (tương phản, cây trợ năng, tràn ngang 375/768/1440, link); bản EN sinh từ từ điển; llms.txt.
- **Coffee Tree:** GPT sửa slide Behance trong Figma, Claude đo render qua REST.
- **Portfolio Đêm đầy sao / 47 bản vibecode / Kị sĩ:** dựng cùng Claude (Three.js, GSAP, MediaPipe); thử video AI (Gemini, prompt Seedance) rồi chọn hạt 3D; prompt mẫu dùng lại cho Gemini/ChatGPT, đo pixel khi sửa ảnh.
- **Maple:** có script đọc metadata Figma (D:\ClaudeTemp\parse_figma*.ps1, Student/School XML, 08/2026). **HRM, Bot, Micol:** chỉ chắc phần AI kiểm kê + viết tài liệu/case study; phần đối chiếu token Bot–HRM bằng AI là suy luận từ bản nháp 08/2026.
- **Coinbase:** chưa có bằng chứng dùng AI → không ghi.
- Đã đưa vào artifact "Nội dung portfolio" https://claude.ai/artifact/KPkytC333NZ8BYKFGPTBAQ (mỗi dự án có khối "Cách tôi dùng AI").
