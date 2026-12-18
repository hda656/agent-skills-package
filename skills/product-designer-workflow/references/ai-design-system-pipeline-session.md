# AI-Assisted Design System Pipeline — Session Context

> File này ghi lại context từ một phiên làm việc thực tế với user Product Designer (Hoàng Duy Anh, F2Tech Asia). Dùng làm tài liệu tham khảo khi gặp yêu cầu tương tự.

## User Profile
- **Tên:** Hoàng Duy Anh
- **Vai trò:** UX/UI Designer → Product Designer (non-coder)
- **Công ty:** F2Tech Asia (MindX)
- **Ngôn ngữ:** Tiếng Việt (thuật ngữ kỹ thuật giữ tiếng Anh)
- **Phong cách:** Trust-based, thích chủ động đề xuất, thích giải pháp nhanh thực tế, hay chuyển task
- **Gọi:** "bạn ơi"

## Yêu Cầu Cụ Thể
1. **Màu brand:** `#D80822` (đỏ) — Radix Colors custom palette
2. **UI Framework:** shadcn/ui v3 (Figma file 2026 Slot)
3. **Frontend:** Angular (dev team xài Angular)
4. **Angular UI Port:** spartan.ng (https://spartan.ng)
5. **Documentation:** GitBook (tiếng Việt)
6. **Portfolio:** Figma file + GitBook → cho Product Designer xem
7. **AI Agent:** Claude Code (Sonnet 4.6) làm toàn bộ pipeline
8. **Quy mô:** Đủ components của shadcn/ui file Figma (50+ components), ưu tiên ra sớm
9. **Hạn chế:** Làm gián đoạn (lúc rảnh), lo limit Claude Code

## Tech Stack Quyết Định
| Layer | Chọn | Lý do |
|-------|------|-------|
| Color | Radix UI Colors custom palette (#D80822) | OKLCH, accessible, shadcn/ui compatible |
| CSS | Tailwind CSS v4 (CSS variables mode) | spartan.ng yêu cầu |
| Tokens | `tokens.json` (DTCG/W3C) + CSS variables | Chuẩn mở, export được nhiều format |
| Angular UI | spartan.ng | Port chính thức của shadcn/ui sang Angular |
| Documentation | GitBook (Vietnamese) | Dễ dùng, cho Product Designer |
| AI | Claude Code + Figma MCP (plugin) | Đọc Figma thật, không screenshot |
| Orchestrator | Hermes Agent | Viết `claude.md` guardrail + project structure |

## Phương Án Tối Ưu (cho user muốn ít thao tác nhất)
- Hermes (tôi) viết hết `claude.md` + `token.json` + project structure
- Claude Code chỉ chạy code generation
- User không phải suy nghĩ hay quyết định kỹ thuật

## Claude Code Limit Strategy (cho user làm gián đoạn)
- Break work thành 5 sessions nhỏ (~30-40 messages/session)
- Mỗi session 15-30 phút
- Hết limit → để nguyên terminal → quay lại gõ "tiếp tục"
- Context không mất khi hết limit

## Pipeline 3 Layer
### Layer 1: Token First
- Radix Colors custom palette từ #D80822 (accent/gray 12-step light + dark)
- Semantic colors: success (Green/Jade), warning (Amber), error (Red/Ruby), info (Blue/Sky)
- Typography scale, spacing (4px base), radius, shadow
- claude.md: "ONLY USE PREDEFINE TOKEN VALUE, NO CREATE"

### Layer 2: Components
- spartan.ng components theme override with tokens từ Layer 1
- Priority: Core (12) → Compound (11) → Complex (10) → Polish (9)
- Figma MCP đọc shadcn/ui file → map FigmaID → code
- claude.md: "ONLY USE PREDEFINE MAP FIGMAID VS CODE COMPONENTS"

### Layer 3: Page
- Use case pages cho portfolio
- GitBook documentation import từ markdown
- claude.md: "USE CASE"

## Portfolio Output Checklist
- [ ] tokens.json + globals.css
- [ ] Figma file (components + tokens + pages)
- [ ] Angular project (GitHub repo)
- [ ] GitBook documentation (Vietnamese)
- [ ] Component showcase page (live demo)

## Lesson Learned
- shadcn/ui v3 dùng Tailwind CSS v4 + OKLCH color space + CSS variables mode
- Radix Colors v3 = 12-step scale (không phải 15 như v2)
- Angular designer muốn dùng shadcn/ui → spartan.ng là lựa chọn an toàn nhất
- User không biết Framer — không cần hỏi, chỉ cho hướng dẫn step-by-step
- User giao tiếp tiếng Việt, thích bảng so sánh, giải thích song ngữ
