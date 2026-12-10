# 📦 Cài đặt toàn bộ Agent Skills (Hermes + Claude Code)

File zip này chứa **77 skill** hoàn chỉnh cho AI agents — **Claude Code** và **Hermes Agent** (UX/UI, Figma, Design System, Product Manager, deep-research, tài liệu...). Gồm cả **7 skill Product Manager mới**: roadmap/backlog, competitive analysis, user research, metrics/analytics, OKR, experimentation, teardown — có trigger tiếng Việt sẵn.

## Cách cài (2 phút)

1. **Giải nén** file zip.
2. Copy **toàn bộ thư mục bên trong `skills/`** vào:
   - **Claude Code — cài toàn cục:** `~/.claude/skills/`
     - Windows: `C:\Users\<TênUser>\.claude\skills\`
     - Mac/Linux: `~/.claude/skills/`
   - **Hermes Agent:** `~/AppData/Local/hermes/skills/` (Windows) hoặc thư mục skills tương ứng.
   - **Hoặc chỉ 1 project:** tạo `.claude/skills/` ngay trong project.
3. **Đóng & mở lại Claude Code**, đánh `/skills` để xác nhận.

> ⚠️ Nếu đã có `~/.claude/skills/` thì **copy đè (merge)**, đừng xóa bản cũ.
> 💡 Skills Figma/ComfyUI cần bật MCP/plugin tương ứng mới chạy đầy đủ.

## Danh sách 77 skill
Xem trong file `danh-sach-skill.txt`.

## Gỡ cài đặt
Xóa thư mục skill khỏi `~/.claude/skills/`.

---
*Repo được đồng bộ từ bộ gốc `~/.agents/skills` + `~/.claude/skills`. Skill dùng chung cả Hermes lẫn Claude Code.*
