---
name: ai-impact-narrative
description: "Kể AI dùng gì ở từng dự án cho HR, có bằng chứng thật."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [windows, linux, macos]
metadata:
  hermes:
    tags: [interview, portfolio, ai-narrative, hr, product-designer, evidence]
    category: creative
tags: [interview, portfolio, ai-narrative, hr, product-designer, evidence]
triggers:
  - nói cho HR nghe về AI
  - tôi đã làm gì với AI
  - ứng dụng AI của từng dự án
  - kể về AI trong phỏng vấn
  - ai impact portfolio
  - ai narrative interview
  - chuẩn bị nói chuyện AI
---

# AI Impact Narrative — Kể "tôi đã dùng AI gì" cho HR / phỏng vấn

## When to Use
- User cần trình bày **mình đã thực sự dùng AI thế nào** trong từng dự án portfolio (cho HR, nhà tuyển dụng, phỏng vấn).
- Yêu cầu "ứng dụng AI của từng dự án", "tôi đã làm được gì với AI", "nói cho HR nghe".
- Người dùng điển hình: Product / UX Designer đang tìm việc, xây portfolio case-study.

## Nguyên tắc cốt lõi
**Mọi claim AI phải được chứng minh bằng bằng chứng làm việc thật — không bao giờ bịa hoặc nói khả năng AI chung chung.** Nếu HR hỏi sâu, user phải trả lời được "chính xác tôi làm gì với công cụ nào". Suy đoán thì ghi rõ là suy đoán.

## Workflow

### ① Ground claims vào lịch sử làm việc thật (bắt buộc, trước khi viết)
1. `session_search(query=<tên dự án>, sort="newest")` — tìm session Hermes gốc.
2. Transcript Claude Code/Codex: `~/.claude/projects/*/*.jsonl` (mỗi project 1 thư mục).
3. Chia mỗi dự án thành 2 tầng độ chắc chắn và báo rõ cho user:
   - **Xác minh được** — có transcript/session → kể chi tiết: số liệu, công cụ, hành động cụ thể.
   - **Suy luận từ portfolio** — chỉ có case-study, không có session gốc → gắn nhãn "cần xác nhận" trước khi dùng.

### ② PITFALL về nơi tìm bằng chứng
Với Product Designer nhiều dự án: các session làm dự án thường nằm **trong Hermes (state.db)**, KHÔNG nằm ở `~/.claude/projects/` (thư mục đó có thể chỉ chứa 1 project khác như CodexAnalysis). Vì vậy:
- **Đừng kết luận "dự án không có AI" chỉ vì `~/.claude/projects/` trống** — search Hermes bằng `session_search` trước.
- **Đừng quét toàn đĩa** (find/grep trên đĩa lớn → timeout). Dùng `session_search` + `search_files (target='files')` trên thư mục mục tiêu.
- Nhiều dự án thiết kế lưu dưới dạng `projects.json` / GitBook (có link `gb`/`fg`) trong portfolio HTML — đọc được trực tiếp, rất giàu số liệu.

### ③ Khung kể cho HR (positioning)
Nhấn mạnh: **"tôi thiết kế quy trình/hệ thống AI — AI không tự làm"**. User là người ra quyết định chiến lược; AI chạy khâu lặp lại / đối chiếu / quy mô lớn.

| Loại dự án | Góc AI nên nói |
|---|---|
| Design System | Token 3 lớp có nguồn gốc, sinh tài liệu GitBook hàng loạt, export ảnh component chuẩn qua API, tối ưu render. |
| Dự án luật / nghiệp vụ rủi ro cao | AI đọc toàn văn luật + đối chiếu điều khoản, đặc tả chức năng + tiêu chí nghiệm thu, người dân khỏi học luật. |
| Quy mô lớn & governance | AI soi trùng lặp, phân loại nợ thiết kế, gom theo module/vai trò, sinh tài liệu sản phẩm hàng loạt. |

### ④ Cấu trúc output (mỗi dự án 1 mục)
```markdown
### <Tên dự án> — <góc AI chính>
> "Tôi dùng AI agent để <việc cụ thể>; AI đẩy nhanh khâu <lặp lại/đối chiếu>,
>   tôi quyết định <quyết định chiến lược>."
- Bằng chứng (số liệu/tools thật): <màn hình, chức năng, công cụ>
- Độ chắc chắn: [xác minh được / cần xác nhận]
```

### ⑤ Khi user cần thành phẩm
- Đề xuất xuất thành **file markdown dàn ý kể + số liệu kèm sẵn** để đọc theo.
- Hỏi trước giọng kể: ngắn gọn / tiếng Anh / cấu trúc STAR — trước khi viết dài.

## References
- `references/ai-narrative-projects.md` — inventory dự án + góc AI đã xác minh cho từng project.
