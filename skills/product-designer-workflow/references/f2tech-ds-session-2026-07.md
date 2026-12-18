# F2Tech Design System — Session Reference (2026-07-19)

## Context
Built a design system for F2Tech using the 3-layer AI pipeline (Token First → Components → Page).
User: Product Designer (Vietnamese, non-coder), wants Figma-first, minimal manual work.

## Stack Decisions
| Layer | Choice | Why |
|-------|--------|-----|
| Color | Radix Colors custom palette from `#D80822` | 12-step accessible scale, OKLCH |
| Gray | Slate scale | Neutral tech feel, pairs well with red accent |
| Figma Source | shadcn/ui (2026 Slot) — Community file | User created a Test AI copy |
| Figma Target | F2 Design System Test AI (empty file) | User provided file key `fR4UU2pRvWVpEiz6fRi616` |
| Code Framework | Angular + spartan.ng | shadcn/ui port for Angular |
| Documentation | GitBook (Vietnamese) | For Product Designer audience |
| Storage | GitHub + Figma | User doesn't want code on local machine |
| AI Agent | Claude Code + Figma MCP (OAuth) | User has Team plan, Sonnet 4.6 |

## 3-Layer File Structure (concrete)

```
project-root/
├── CLAUDE.md                          # Root guardrail — project overview
├── tokens/
│   ├── CLAUDE.md                      # Layer 1: "ONLY USE PREDEFINE TOKEN VALUE, NO CREATE"
│   ├── token.json                     # DTCG format — Radix Colors 12-step + spacing + typography
│   └── variables.css                  # CSS custom properties (light + dark)
├── components/
│   └── CLAUDE.md                      # Layer 2: "ONLY USE PREDEFINE MAP FIGMAID VS CODE COMPONENTS"
├── pages/
│   └── CLAUDE.md                      # Layer 3: "USE CASE"
├── figma/
│   └── instructions.md                # Figma-specific instructions for Claude Code
└── CLAUDE-CODE-INSTRUCTIONS.md        # Exact prompt to give Claude Code
```

### CLAUDE.md Layer 1 (Token) — Key Rules
- ✅ Chỉ dùng giá trị token đã định nghĩa trong `token.json` + `variables.css`
- ❌ Không tự ý tạo giá trị mới
- Token types: color (12-step light+dark), typography (Inter + JetBrains Mono), spacing (4px grid), radius, shadow
- Color mapping: 1-2=backgrounds, 3-5=interactive, 6-7=borders, 8-10=solid, 11-12=text

### CLAUDE.md Layer 2 (Component) — Key Rules
- ✅ Chỉ dùng FigmaID → code component mapping có sẵn
- ❌ Không tạo component ngoài danh sách shadcn/ui
- 40+ components grouped: Core → Forms → Overlay → Navigation → Data → Feedback → Chart
- Priority order: P1a (9 core) → P1b (10 forms) → P1c (10 overlay+feedback) → P1d (7 nav) → P1e (6 data)
- Naming: `f2/[Component]/[Variant]/[State]`

### CLAUDE.md Layer 3 (Page) — Key Rules
- ✅ Mỗi component có ít nhất 1 use case page demo
- ❌ Không dùng component ngoài danh sách Layer 2
- Pages: Button Showcase, Form Elements, Card Grid, Navigation, Overlay Demo, Data Display, Feedback
- Phase 2: Dashboard, Settings, Profile, Authentication, Search

## Figma API Pitfalls (from this session)
- **shadcn/ui Community file → 403 "File not exportable"** via REST API even with valid PAT
- **MCP token (figd_mcp_*) also returned 403** for the same file
- **Target file PAT role = "viewer"** — cannot write via REST API
- **Variables API** requires `file_variables:read` scope not present in default PAT
- **Claude Code Figma MCP (OAuth)** is the reliable path for Community files

## Claude Code Limit Strategy (non-continuous user)
- User works in spare time, not continuously
- Claude Code auto-saves conversation; hitting limit → wait → "tiếp tục" to resume
- Each `claude.md` file acts as context anchor for resume
- Break work into session-sized chunks (15-20 components max per session)
- Standard seat: ~45 messages/5h for Sonnet

## Key References
- Radix Colors custom palette: https://www.radix-ui.com/colors/custom
- shadcn/ui v3: https://v3.shadcn.com/docs
- spartan.ng (Angular shadcn/ui): https://spartan.ng
- GitBook: https://www.gitbook.com