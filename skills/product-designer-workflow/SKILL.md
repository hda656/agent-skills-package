---
name: product-designer-workflow
description: "Workflow tổng hợp cho Product Designer: phân tích business → feature → UX flow → UI design → UX audit → design system. Tích hợp 6 skill Hermes khác (excalidraw, claude-design, sketch, popular-web-designs, design-md, architecture-diagram) vào một quy trình hoàn chỉnh."
version: 1.4.0
author: Hermes Agent
license: MIT
tags: [product-design, ux, ui, design-system, workflow, user-flow, wireframe, accessibility, product-discovery]
platforms: [linux, macos, windows]
triggers:
  - thiết kế sản phẩm
  - phân tích product
  - product designer workflow
  - quy trình thiết kế
  - design sprint
  - phát triển tính năng
  - phân tích UX
  - user flow
  - journey map
  - phác thảo UI
  - design system
  - UX audit
  - review UI
  - product discovery
  - ai design system
  - token first
  - claude.md guardrail
  - radix colors
  - shadcn/ui
  - spartan.ng
  - angular design system
  - ai design system pipeline
  - 3-layer design system
  - f2tech
  - brand color palette radix
  - interview prep
  - phỏng vấn
  - portfolio review
  - trình bày project
  - figma cleanup
  - sắp xếp file figma
  - tech product design
---
# Product Designer Workflow — Hermes Skill Tổng Hợp

Skill này là **workflow toàn diện** dành cho Product Designer, kết hợp 6 Hermes skill khác vào một quy trình có cấu trúc:

| Skill được gọi | Vai trò trong workflow |
|---------------|----------------------|
| `excalidraw` | User flow, journey map, wireframe, sitemap |
| `claude-design` | Design process & taste, component lab, prototype |
| `sketch` | Rapid mockup, so sánh 2-3 variant UI |
| `popular-web-designs` | 54 design systems mẫu (Stripe, Linear, Vercel...) |
| `design-md` | Design token spec, WCAG contrast validation |
| `architecture-diagram` | System architecture, product architecture |

---

## 🚨 Khi nào dùng skill này

### ✅ BẮT BUỘC dùng khi user yêu cầu:
- "Phân tích sản phẩm / tính năng / UX của cái này giúp tôi"
- "Tôi cần design một tính năng mới từ A-Z"
- "Thiết kế luồng người dùng cho chức năng X"
- "Làm UX audit / review UI"
- "Tạo design system cho dự án"
- "Thiết kế sản phẩm từ concept → prototype"

### ✅ KHUYẾN NGHỊ dùng khi:
- User đưa ra brief mơ hồ, cần được structured
- Cần kết hợp cả business logic + UX + visual
- Dự án có nhiều stakeholder (dev, PO, designer)
- Cần documentation cho design decision

### ❌ BỎ QUA khi:
- Chỉ cần một component đơn lẻ (dùng `claude-design` trực tiếp)
- Chỉ cần diagram (dùng `excalidraw` hoặc `architecture-diagram`)
- Chỉ cần mockup nhanh (dùng `sketch`)

---

## 🎯 Workflow 6 bước

```
B1: DISCOVERY ──── Phân tích business context, problem space
     │
B2: FEATURE ────── Feature requirements, user stories, acceptance criteria
     │
B3: UX FLOW ────── User journey, information architecture, wireframe
     │
B4: UI DESIGN ──── Visual design, mockup variants, design system mapping
     │
B5: UX AUDIT ───── Accessibility, consistency, heuristic evaluation
     │
B6: SYSTEM ─────── Design tokens, component spec, handoff documentation
```

Mỗi bước có thể skip nếu không cần. Luôn hỏi user trước khi skip.

---

## 🔄 Bước 1: DISCOVERY — Phân tích Business Context

### Mục tiêu
Hiểu rõ **bối cảnh kinh doanh**, **người dùng mục tiêu**, và **vấn đề cần giải quyết** trước khi thiết kế.

### Hỏi user 3 câu (nếu chưa có thông tin):
1. **Sản phẩm/tính năng này là gì?** — Mô tả 1 câu
2. **Ai là người dùng?** — Target audience, persona
3. **Goal kinh doanh là gì?** — Tăng conversion? Retention? User engagement?

### Nếu user có tài liệu / link / file:
- Đọc tài liệu, brand guidelines, business requirements
- Dùng `web_extract` hoặc `browser_navigate` nếu cần research thêm

### Output bước 1:
```
📋 DISCOVERY SUMMARY
Sản phẩm: <tên>
Vấn đề: <problem statement>
Người dùng: <persona>
Goal: <business objective>
Phạm vi: <scope / constraints>
```

---

## 🔄 Bước 2: FEATURE — Phân tích Tính năng

### Mục tiêu
Break down feature thành **user stories**, **acceptance criteria**, **feature map**.

### Áp dụng:
1. **User story mapping:** Ai làm gì, tại sao
2. **Acceptance criteria:** Điều kiện để feature "done"
3. **Feature dependency:** Tính năng này phụ thuộc gì?
4. **Edge cases:** Các trường hợp đặc biệt (empty state, error, loading)

### Output bước 2:
```
📋 FEATURE SPEC
User stories:
  - As a <user>, I want to <action> so that <value>

Acceptance criteria:
  - [ ] Có thể X
  - [ ] Khi Y thì Z xảy ra
  - [ ] Xử lý empty state

Flow diagram: → (gợi ý dùng excalidraw)
```

### Nếu cần vẽ feature map:
Dùng `excalidraw` để tạo sitemap / feature dependency diagram.

---

## 🔄 Bước 3: UX FLOW — Luồng & Kiến trúc

### Mục tiêu
Vẽ **user journey**, **information architecture**, **wireframe** trước khi động tới visual.

### Các loại diagram cần vẽ (tuỳ theo yêu cầu):

#### a) User Journey Map
```markdown
Stage: Awareness → Consideration → Decision → Retention
Touchpoints: [list]
Pain points: [list]
Opportunities: [list]
```
→ Dùng `excalidraw` nếu cần vẽ

#### b) User Flow / Task Flow
- Happy path
- Alternative path
- Error path
→ Dùng `excalidraw` — vẽ flow diagram với arrows + decision diamonds

#### c) Information Architecture / Sitemap
→ Dùng `excalidraw` — tree layout

#### d) Low-fidelity Wireframe
→ Dùng `excalidraw` hoặc `sketch` (nếu cần nhanh, so sánh layout)

### Prompt mẫu khi gọi excalidraw:
```
Vẽ user flow cho tính năng <tên>:
- Screen 1: <mô tả>
- Decision: <hành động>
- Screen 2: <kết quả>
Kèm arrows + labels.
```

---

## 🔄 Bước 4: UI DESIGN — Thiết kế Giao diện

### Mục tiêu
Chuyển wireframe → high-fidelity UI. Có thể làm 2-3 variant để so sánh.

### Quy trình:
1. **Chọn design direction** (dùng `popular-web-designs` nếu muốn style theo brand cụ thể)
2. **Tạo mockup variants** (dùng `sketch` cho rapid exploration)
3. **Build high-fidelity prototype** (dùng `claude-design` cho artifact hoàn chỉnh)

### Decision tree chọn skill:

| Tình huống | Skill dùng |
|------------|-----------|
| Cần 2-3 variant để so sánh nhanh | `sketch` |
| Cần prototype có interaction | `claude-design` |
| Muốn style theo Stripe/Linear/Vercel | `popular-web-designs` + `claude-design` |
| Cần HTML artifact hoàn chỉnh | `claude-design` |
| Cần component lab / design system preview | `claude-design` |

### Nguyên tắc thiết kế (từ claude-design):
- **Typography:** Chọn font có cá tính, tránh Inter/DM Sans mặc định
- **Color:** Palette nhỏ (4-6 màu), semantic tokens
- **Layout:** Có rhythm, whitespace, hierarchy
- **Motion:** Có chủ đích, không theater
- **Content:** Real content, không Lorem ipsum

---

## 🔄 Bước 5: UX AUDIT — Đánh giá UX

### Mục tiêu
Kiểm tra UI/UX quality trước khi bàn giao.

### Checklist audit (theo priority):

#### Priority 1 🔴 CRITICAL
- [ ] **Accessibility:** Contrast ratio ≥ 4.5:1 cho body text
- [ ] **Keyboard navigation:** Có thể tab qua các controls
- [ ] **Focus states:** Visible focus ring
- [ ] **Touch targets:** ≥ 44×44px trên mobile
- [ ] **Alt text:** Tất cả images có alt text

#### Priority 2 🟠 HIGH
- [ ] **Loading states:** UX khi data đang load
- [ ] **Empty states:** UX khi không có data
- [ ] **Error states:** Thông báo lỗi rõ ràng
- [ ] **Responsive:** Test breakpoints cơ bản
- [ ] **No horizontal scroll** trên mobile
- [ ] **Hover states:** Tất cả interactive elements

#### Priority 3 🟡 MEDIUM
- [ ] **Typography:** Base 16px, line-height ≥ 1.5
- [ ] **Spacing:** Consistent spacing system
- [ ] **Color consistency:** Semantic tokens, không hardcode hex
- [ ] **Iconography:** SVG, không emoji as icons
- [ ] **Animation:** prefers-reduced-motion respected

#### Priority 4 🔵 LOW (nice to have)
- [ ] **Micro-copy:** Active voice, consistent terminology
- [ ] **Performance:** Lazy loading, WebP/AVIF images
- [ ] **CLS:** Cumulative Layout Shift < 0.1

### Heuristic evaluation (10 Nielsen heuristics):
1. Visibility of system status
2. Match between system and real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognize, diagnose, and recover from errors
10. Help and documentation

### Nếu cần WCAG contrast check:
Dùng `design-md` — lint validation:
```bash
npx -y @google/design.md lint DESIGN.md
```

---

## 🔄 Bước 6: DESIGN SYSTEM — Chuẩn hoá

### Mục tiêu
Tạo **design tokens**, **component spec**, **handoff documentation**.

### Dùng `design-md` để tạo DESIGN.md:
```bash
# Tạo design token spec
# Lint + WCAG check
npx -y @google/design.md lint DESIGN.md

# Export ra Tailwind theme
npx -y @google/design.md export --format tailwind DESIGN.md > tailwind.theme.json

# Export ra W3C DTCG tokens
npx -y @google/design.md export --format dtcg DESIGN.md > tokens.json
```

### Component spec:
```markdown
## Components

### Button-Primary
- Background: {colors.accent}
- Text: #FFFFFF
- Typography: {typography.button}
- Rounded: {rounded.md}
- Padding: 12px 24px
- Hover: Opacity 90%
- Active: Scale 0.98
- Focus: 2px outline + 2px offset
- Disabled: Opacity 40%, cursor not-allowed
```

### Nếu cần system architecture diagram:
Dùng `architecture-diagram` — dark-themed SVG.

---

## 📋 TEMPLATE BÁO CÁO

Khi kết thúc (hoặc user yêu cầu summary), output theo format này:

```markdown
# 📐 Product Design Report: <Tên>

## 📊 Discovery
- **Problem:** ...
- **Users:** ...
- **Goal:** ...

## 🧩 Feature Spec
- **Stories:** ...
- **Criteria:** ...

## 🗺️ UX Flow
- **Diagrams:** (link to excalidraw/architecture files)
- **Key decisions:** ...

## 🎨 UI Design
- **Variants:** (link to sketch files)
- **Direction chosen:** ...
- **Rationale:** ...

## ✅ UX Audit
- **CRITICAL:** X/Y passed
- **HIGH:** X/Y passed
- **MEDIUM:** X/Y passed
- **Recommendations:** ...

## 📝 Design System
- **Tokens:** (link to DESIGN.md)
- **Components spec'd:** ...
```

---

## 📦 PACKAGING PROJECTS AS HERMES SKILLS

Khi cần tái sử dụng một loại dự án nhiều lần (e-menu, landing page, portfolio template...), có thể đóng thành Hermes skill riêng.

### Use case: E-Menu Variants

Công ty có thể làm e-menu (menu điện tử) với nhiều variant:
- **E-menu chuẩn** — có tên món + giá + ảnh
- **E-menu không giá** — chỉ tên món, ảnh, mô tả
- **E-menu custom** — layout đặc biệt theo yêu cầu khách hàng

### Cấu trúc skill cho e-menu

```
e-menu-generator/
├── SKILL.md                    # Định nghĩa skill + workflow
├── references/
│   ├── variants.md             # Các variant e-menu + khác biệt
│   └── client-examples.md      # Dữ liệu mẫu của khách hàng
├── templates/
│   ├── standard-menu.html      # Template HTML cho menu chuẩn
│   ├── no-price-menu.html      # Template không giá
│   └── custom-layout.json      # Config layout custom
└── scripts/
    └── generate-menu.sh        # Script build menu từ data
```

### Cách dùng

```bash
# Khi user nói "tạo e-menu cho quán ABC"
skill_view(name="e-menu-generator")
# Đọc variants → hỏi user variant nào → chạy generate với data
```

### Lưu ý khi tạo skill project-type

1. **Tên class-level** — không đặt tên theo 1 dự án cụ thể (vd: `e-menu-generator` ✓, `abc-restaurant-menu` ✗)
2. **Biến hoá tất cả** — content, màu sắc, logo phải là parameter, không hardcode
3. **Có verify step** — sau khi generate, tự động mở browser để preview/check
4. **Phiên bản** — version trong SKILL.md frontmatter, bump khi thêm variant mới

---

## 🧠 KINH NGHIỆM & PITFALLS

### Các lỗi thường gặp:
1. **Bỏ qua Discovery → thiết kế sai problem** — Luôn hỏi "tại sao" trước "làm gì"
2. **Nhảy thẳng vào visual** — Vẽ flow trước, UI sau
3. **Không có edge cases** — Check empty/loading/error states
4. **Design không consistent** — Dùng design tokens ngay từ variant đầu
5. **Quên accessibility** — Audit từ sớm, sửa cuối khó hơn
6. **Content giả** — Dùng Lorem ipsum = đánh mất cơ hội phát hiện layout issue
7. **Dừng lại chờ user quá nhiều** — User Product Designer muốn AI chủ động, không thích bị hỏi từng việc nhỏ. Tự quyết định những gì có thể (token, component priority, color palette), chỉ hỏi khi thực sự cần (brand color, framework choice, file permission).

### Khi nào nên hỏi user:
- Brief quá mơ hồ → hỏi target audience + goal
- Ngân sách/timeframe → ảnh hưởng đến fidelity level
- Có brand guideline không? → Nếu có, load trước
- Cần bao nhiêu variant? → Mặc định 2-3

### Khi nào tự quyết định:
- Chọn font pairing mặc định (trừ khi có brand font)
- Chọn color palette cơ bản
- Cấu trúc layout cơ bản
- Audit checklist mặc định

---

## 🔧 TỰ ĐỘNG HOÁ

Khi user nói "chạy workflow cho tôi", sequence mặc định:

1. **Hỏi 3 câu Discovery** (nếu thiếu info)
2. **Vẽ user flow** → gọi `excalidraw`
3. **Tạo 2-3 mockup variants** → gọi `sketch`
4. **Chọn direction + build high-fidelity** → gọi `claude-design`
5. **Chạy UX audit** → checklist ở bước 5
6. **Tạo DESIGN.md** → gọi `design-md`
7. **Báo cáo tổng hợp**

Nếu user nói "nhanh lên" → skip bước 1, giảm variant xuống 1-2.

---

---

## 🔄 Bước 7 (BỔ SUNG): FIGMA MCP — Kết nối Design System với AI Agent

### Mục tiêu
Thiết lập Figma MCP server để AI agent đọc trực tiếp vào data source của Figma — không phải "nhìn ảnh rồi đoán". Cho phép agent biết layer tree, component structure, variant properties, token values thật.

### Khi nào dùng
- Cần AI implement design từ Figma chính xác (đúng component, variant, token)
- Cần search trong design system
- Cần trích xuất variables và styles cho handoff
- Muốn AI generate code matching Figma design 1:1

### Có 2 lựa chọn

| Lựa chọn | Phù hợp với | Auth |
|-----------|-------------|------|
| **Official Figma MCP** (mcp.figma.com) | Designer → tools như get_design_context, get_libraries | **MCP Token** (từ Figma Settings → Dev Resources) |
| **figma-developer-mcp** (GLips, 15.4k⭐) | Developer → raw component data | **PAT thường** (figd_...) + Node.js >= 20 |

### ⚠️ Auth Pitfall
- Official server dùng header `X-Figma-Token`, **không phải** `Authorization: Bearer`
- PAT thường (figd_d90c...) → **401 Unauthorized** với official MCP server
- Cần MCP token đặc biệt tạo từ Figma → Settings → Dev Resources → Create MCP Token

### Hướng dẫn chi tiết
Xem `references/figma-mcp-setup.md` cho:
- Cấu hình trong Claude Code (.claude.json, .mcp.json)
- Cấu hình trong Hermes Agent
- Danh sách tools có sẵn
- Rate limits
- Workflow tips cho Designer

### Trade-off (trung thực)
- Cần **Claude Pro + Figma Pro**
- Setup phức tạp hơn Gen AI tools (Figma Make)
- Data risk cần cân nhắc với NDA project
- Không phải tool cho tất cả mọi người — nhưng khi cần chính xác, đây là sự khác biệt

---

## 🔄 Bước 8 (BỔ SUNG): FIGMA ANALYSIS — Phân tích dự án từ file Figma

### Mục tiêu
Đọc và phân tích file Figma để hiểu cấu trúc sản phẩm, design system, và tính năng — phục vụ viết case study, portfolio, hoặc documentation.

### Yêu cầu
- **Figma Personal Access Token**: Settings → Account → Personal Access Tokens
- **File key**: Lấy từ URL Figma (vd: `figma.com/file/`**NRc9257YXdrbly76YAVSNL**`/Timetable`)

### API endpoints chính

| Endpoint | Công dụng |
|----------|-----------|
| `GET /v1/files/{key}` | Toàn bộ file (có thể rất lớn) |
| `GET /v1/files/{key}/nodes?ids=...` | Chỉ node cụ thể |
| `GET /v1/images/{key}?ids=...&format=png` | Render ảnh của frame |
| `GET /v1/files/{key}/components` | Component library |

### Quy trình phân tích

```bash
# 1. Lấy file key từ URL
FILE_KEY="NRc9257YXdrbly76YAVSNL"
TOKEN="figd_xxxxx"

# 2. Render ảnh các màn hình chính
curl -s -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/images/$FILE_KEY?ids=FRAME_ID_1,FRAME_ID_2&format=png&scale=2"

# 3. Lấy metadata ngắn gọn (chỉ cấu trúc)
curl -s -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY?depth=1"

# 4. Nếu cần phân tích 1 canvas cụ thể (vd: "School" page)
curl -s -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY/nodes?ids=CANVAS_ID"
```

### 🔴 PITFALL: File Figma rất lớn

File Figma JSON có thể >300MB. **Không** load toàn bộ bằng Python `json.load()` — sẽ timeout.

**Cách xử lý đúng — dùng grep để extract structure:**

```bash
# Trích xuất tất cả tên frame/section
grep -o '"name":"[^"]*"' /tmp/figma_export.json | sort -u | head -60

# Lọc tên tính năng (theo từ khoá)
grep -o '"name":"[^"]*"' /tmp/figma_export.json | sort -u | \
  grep -i "dashboard\|timetable\|class\|subject\|exam\|profile\|setting"
```

**Phân tích bằng grep để hiểu project:**

```bash
# 1. Lấy tất cả tên frame → sort → unique → guess tính năng
grep -o '"name":"[^"]*"' /tmp/figma_export.json | sort -u

# 2. Lọc text content (nội dung UI)
grep -o '"characters":"[^"]*"' /tmp/figma_export.json | sort -u | head -40

# 3. Phát hiện font sử dụng
grep -o '"fontFamily":"[^"]*"' /tmp/figma_export.json | sort -u

# 4. Phát hiện màu sắc
grep -o '"color":{[^}]*}' /tmp/figma_export.json | sort -u | head -20
```

### Cấu trúc Figma JSON cần biết

```json
{
  "document": {
    "children": [                    // Pages (CANVAS)
      { "id": "...", "name": "🏫 School", "type": "CANVAS",
        "children": [                // Frames / Sections
          { "id": "...", "name": "Dashboard", "type": "FRAME",
            "children": [            // Sub-frames, components
              { "type": "TEXT", "characters": "Welcome back" },
              { "type": "INSTANCE", "componentId": "..." }
            ]
          }
        ]
      }
    ]
  }
}
```

### Output phân tích (cho case study)

```markdown
## 📊 Figma Analysis: <Project Name>

### Tổng quan
- **Tên dự án:** ...
- **Platform:** Mobile / Web / Tablet
- **Font:** ... (lấy từ fontFamily)
- **Pages:** Canvas 1, Canvas 2, ...

### Tính năng chính (từ frame names)
1. ...
2. ...

### Design System (từ component library)
- Số components: ...
- Màu sắc chủ đạo: ...
- Typography: ...

### Key screens (cần render ảnh)
- Screen 1: ...
- Screen 2: ...
```

---

## 🔄 Bước 9 (BỔ SUNG): FRAMER PORTFOLIO — Fill & Manage Content

### Mục tiêu
Điền nội dung vào Framer portfolio (text, ảnh, link, case study) bằng Hermes browser tools — vì Framer không có public API để automation.

### Giới hạn
- Hermes **không có vision/image analysis tool** — không thể đọc ảnh mô tả layout. Cần user mô tả hoặc share link Framer project.
- Thao tác qua **browser tools** (browser_navigate → click → type) — từng field một, không batch như Figma API.

### Quy trình

```
B1: User share link Framer project + quyền editor
B2: Mở Framer editor trong browser
B3: Đọc layout thực tế (sections, fields, images)
B4: Điền content theo data user cung cấp
B5: Verify kết quả
```

### Khi user có content sẵn

Yêu cầu user gửi content ở dạng:
- **Markdown / Google Docs / Notion** — mình copy-paste vào Framer
- **Excel / CSV** — mình parse từng dòng, vào từng field
- **Mô tả trực tiếp** — "page About: sửa bio thành X, ảnh đại diện link Y"

### Các thao tác browser

```bash
# 1. Mở Framer editor
browser_navigate(url="<link-framer-project>")

# 2. Click vào text field cần sửa
browser_click(ref="@e...")
browser_type(ref="@e...", text="Nội dung mới")

# 3. Click ra ngoài để save
browser_click(ref="@e...")
```

### Lưu ý
- Framer editor có thể chậm (full-page reload khi click vào frame)
- Cần user invite quyền editor trước
- Nội dung dài (case study) nên paste từng đoạn, không paste full cùng lúc

---

## 🔄 Bước 10 (BỔ SUNG): FIGMA → FRAMER — Portfolio Mapping & Fill

### Mục tiêu
Map cấu trúc dự án từ Figma sang Framer portfolio — đọc content từ Figma API và fill vào các page Framer tương ứng.

### Khi nào dùng
- User có sẵn project trong Figma và muốn chuyển lên Framer portfolio
- User có CV/Portfolio Figma và dùng Framer template (Nudge, Studio, v.v.)
- Cần đồng bộ nội dung giữa 2 platform

### Quy trình

```
B1: Đọc cấu trúc Figma → list canvases + frames
B2: Phân tích Framer site → list pages + sub-pages
B3: Map: Canvas Figma → Framer page nào?
B4: Đọc text content từ Figma nodes
B5: Fill content vào Framer (qua browser tools)
```

### B1: Đọc Figma

```bash
# Lấy cấu trúc top-level (canvases)
curl -s --max-time 15 -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY" | python -c "
import json,sys; d=json.load(sys.stdin)
for c in d['document'].get('children',[]):
    print('['+c.get('type','?')+'] '+c.get('name','?'))
    for f in c.get('children',[])[:20]:
        print('  -> '+f.get('name','?'))
" 2>&1 | head -30
```

### B2: Phân tích Framer

Dùng browser_console để query tất cả links:
```js
Array.from(document.querySelectorAll('a')).map(a => a.href)
```

### B3: Mapping convention

| Figma Canvas | Framer Page | Ghi chú |
|---|---|---|
| Management System | /case-study/management-system | 5 sub-projects |
| Design System | /case-study/design-system | 2 sub-projects |
| UX Case Study | /case-study/case-study-ux | 2 sub-projects |
| E-Menu | /case-study/e-menu | 3 sub-projects |
| Website | /case-study/website | 1 project |
| Ecommerce | /case-study/ecommerce | 1 project |

### B4: Trích xuất content từ Figma

```python
# Dùng nodes endpoint cho từng canvas để lấy text
curl -s --max-time 15 -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY/nodes?ids=CANVAS_ID" | \
  python -c "
import json,sys
d=json.load(sys.stdin)
for k,v in d.get('nodes',{}).items():
    doc=v.get('document',{})
    def extract_text(node, depth=0):
        if node.get('type')=='TEXT':
            print('  '*depth+'📝 '+node.get('characters','')[:120])
        for c in node.get('children',[]):
            extract_text(c, depth+1) if depth<5 else None
    extract_text(doc)
"
```

### B5: Fill vào Framer

Không fill tự động qua browser (Framer editor chậm + unpredictable). Thay vào đó:
1. Soạn content vào file markdown tạm
2. Đưa cho user dưới dạng "copy-paste guide" theo từng page
3. Hoặc user copy-paste trực tiếp từ output này vào Framer editor

### Output

```markdown
# 📋 Portfolio Content — [Tên]

## Management System
**Page:** /case-study/management-system
**Sub-projects:** ChatBot MightyID, HRM MightyID, Timetable, Micol Management, Micol Guidebook

**Content cần fill:**
- Hero title → "Management System"
- Section 1 → ChatBot MightyID: [description]
- Section 2 → HRM MightyID: [description]
...

## Design System
...
```

### Template case study

Dùng `skill_view(name="product-designer-workflow", file_path="templates/case-study.md")` để lấy template case study format cho mỗi dự án.

---

## 🔄 Bước 11 (BỔ SUNG): AI-ASSISTED DESIGN SYSTEM PIPELINE (3-Layer Method)

### Mục tiêu
Xây dựng design system hoàn chỉnh bằng AI (Claude Code + Figma MCP) theo pipeline 3 lớp: **Token First → Components → Page**, mỗi lớp có file `claude.md` làm guardrail.

### Khi nào dùng
- Muốn dùng AI để build design system từ đầu đến cuối
- Cần đồng bộ Figma design → token → component code
- Là Product Designer (non-coder) muốn test khả năng AI
- Cần design system cho Angular, React, Vue...
- Muốn tạo portfolio-grade design system documentation (GitBook + Figma)

### Pipeline 3 lớp

```
Layer 1: TOKEN FIRST ───── tokens.json + CSS variables + Figma Variables
         Guardrail: claude.md "ONLY USE PREDEFINE TOKEN VALUE, NO CREATE"
              │
Layer 2: COMPONENTS ────── Figma → Code mapping, component library
         Guardrail: claude.md "ONLY USE PREDEFINE MAP FIGMAID VS CODE COMPONENTS"
              │
Layer 3: PAGE ──────────── Use case pages, documentation, portfolio demo
         Guardrail: claude.md "USE CASE"
```

**Triết lý:** Pipeline *không bắt đầu từ Figma* — bắt đầu từ **Token (data) + claude.md (guardrail)**. Hướng chảy đúng: Token (data) → Figma (design) → Code (triển khai) → Page demo.

**Vai trò AI vs người:**
- **AI không quyết định design system nên như thế nào.** Việc định nghĩa (chọn màu gì, scale bao nhiêu, vì sao) là của designer.
- AI giỏi ở **thực thi và biên dịch** hệ thống đã có, không giỏi ở **định nghĩa** hệ thống.
- AI thay khâu code tay (đọc Figma và sinh code), giảm drift khi đồng bộ.
- **Cái AI generate ra là prototype chạy được, chưa phải production-ready library.** Để thành thư viện FE tin dùng vẫn cần dev bổ sung: versioning, test, edge cases, a11y.

---

### Layer 1: Token First 🎨

**Mục tiêu:** Tạo base tokens (màu, typography, spacing, radius) từ Radix UI Colors custom palette.

**Công cụ:**
- Radix Colors: https://www.radix-ui.com/colors
- Custom palette generator: https://www.radix-ui.com/colors/custom
- Radix 12-step scale — mỗi step có vai trò cụ thể:

| Step | Use case | Ví dụ |
|------|----------|-------|
| 1-2 | App backgrounds | `--bg-app`, `--bg-subtle` |
| 3-5 | Interactive component backgrounds | `--bg-card`, `--bg-hover` |
| 6-7 | Borders and separators | `--border-default`, `--border-hover` |
| 8-10 | Solid colors (buttons, badges) | `--bg-primary`, `--bg-primary-hover` |
| 11 | Low-contrast text | `--text-muted` |
| 12 | High-contrast text | `--text-default` |

- OKLCH color space (shadcn/ui default, Radix Colors v3)

**Quy trình:**
1. Xác định brand color (1 hex) → Radix custom palette → 12-step scale (cả light + dark)
2. Chọn gray scale: **Sand** (neutral), **Slate** (tech), **Mauve** (warm), **Olive** (nature), **Sage** (soft), **Gray** (pure)
3. Chọn semantic scales: success=Green/Jade, warning=Amber/Yellow, error=Red/Ruby/Tomato, info=Blue/Sky
4. Generate `tokens.json` (DTCG/W3C format) + CSS variables (light + dark mode)
5. Đồng bộ vào Figma Variables (nếu cần dùng trong design)

**claude.md mẫu (Layer 1):**
```markdown
# Design System — Token Layer Rules

## Rules
- ONLY USE PREDEFINE TOKEN VALUES. DO NOT CREATE new color values, spacing values,
  or typography values outside those defined in tokens.json.
- All colors MUST use CSS variables from the Radix 12-step scale.
- All spacing MUST use the predefined scale (4px base).
- DO NOT use raw hex values in component code — always reference CSS variables.

## Color Scale Reference
- Steps 1-2: Backgrounds
- Steps 3-5: Interactive components
- Steps 6-7: Borders
- Steps 8-10: Solid colors
- Step 11: Low-contrast text
- Step 12: High-contrast text
```

**Tokens cần tạo:**
- **Color:** accent scale (12 steps), gray scale (12 steps), semantic (success, warning, error, info) — mỗi cặp light + dark
- **Typography:** font family (heading, body, mono), font size scale, line height, font weight
- **Spacing:** 4px base scale (0, 1, 2, 3, 4, 5, 6, 8, 10, 12, 16, 20, 24...)
- **Radius:** xs (4px), sm (6px), md (8px), lg (12px), xl (16px), full (9999px)
- **Shadow:** xs, sm, md, lg, xl

---

### Layer 2: Components 🧱

**Mục tiêu:** Tạo UI component library từ Figma design → code, map FigmaID với component code.

**Framework mapping (shadcn/ui cho các framework):**

| Figma (shadcn/ui) | React (gốc) | Angular | Vue |
|---|---|---|---|
| shadcn/ui (official) | `npx shadcn@latest` | **spartan.ng** (spartan.ng) | shadcn-vue |
| Radix UI Primitives | @radix-ui/* | spartan/ng primitives | reka-ui |

**spartan.ng (Angular) — chi tiết:**
- **URL:** https://spartan.ng
- **Components:** ~50+ components (Button, Card, Dialog, Table, Sidebar, Data Table, Form, Tabs, Accordion, Sheet, Dropdown Menu, Command, Combobox, Calendar, Chart...)
- **Tech:** Angular signals, SSR compatible, zoneless ready, Tailwind CSS v4
- **Cài đặt:** `ng add spartan-ng` hoặc manual copy (Open Code approach)
- **Theme:** CSS variables (OKLCH) — tương thích Radix Colors
- **GitHub Stars:** 2.7k+
- **Lưu ý:** Spartan đang active development. Cần theo dõi shadcn/ui upstream để update.

**Quy trình:**
1. Init Angular project + cài spartan.ng
2. Custom theme với token từ Layer 1 (ghi đè CSS variables)
3. Claude Code đọc Figma shadcn/ui file qua Figma MCP
4. Map Figma component → code component (theo FigmaID → component name)
5. Generate/verify từng component (theo thứ tự ưu tiên: core → compound → complex)
6. Verify render đúng, đúng variants, responsive

**Thứ tự ưu tiên components cho MVP:**

| Phase | Components | Số lượng |
|-------|-----------|----------|
| **P1: Core** | Button, Badge, Avatar, Card, Input, Label, Select, Checkbox, Radio, Switch, Separator, Skeleton | ~12 |
| **P2: Compound** | Dialog, Sheet, Dropdown Menu, Tooltip, Popover, Tabs, Accordion, Alert, Breadcrumb, Pagination, Progress | ~11 |
| **P3: Complex** | Data Table, Form, Combobox, Command, Calendar, Date Picker, Menubar, Navigation Menu, Sidebar, Chart | ~10 |
| **P4: Polish** | Toast/Sonner, Carousel, Drawer, Resizable, Scroll Area, Hover Card, Context Menu, Collapsible, Input OTP | ~9 |

**claude.md mẫu (Layer 2):**
```markdown
# Design System — Component Layer Rules

## Rules
- ONLY USE PREDEFINED FIGMA-TO-CODE MAPPINGS. Every component must reference
  an existing FigmaID from the design system Figma file.
- DO NOT create new component variants not in the Figma file.
- All new components MUST be composed from existing tokens (no raw values).
- Verify each component renders correctly before moving to the next.
- Follow the priority order: Core → Compound → Complex → Polish.
```

### Layer 3: Page 📄

**Mục tiêu:** Dùng components đã xây để dựng page mẫu theo use case thực tế, phục vụ portfolio và documentation.

**Quy trình:**
1. Xác định use case (từ product requirements của F2Tech/MindX)
2. Chọn layout pattern (sidebar layout, dashboard, form page, settings page, authentication)
3. Ráp components vào page theo use case
4. Add loading, empty, error states cho data-driven components
5. Generate GitBook documentation (import markdown)
6. Update Figma file với use case pages

**claude.md mẫu (Layer 3):**
```markdown
# Design System — Page Layer Rules

## Rules
- Each component MUST have at least one USE CASE demonstration in the docs.
- All pages MUST use only components from the design system library.
- Include loading, empty, and error states for data-driven components.
- Document the use case alongside the component example.
- Pages serve as both documentation AND portfolio showcase.
```

### Tech Stack Khuyến Nghị

| Layer | Công nghệ | Ghi chú |
|-------|-----------|---------|
| **Color System** | Radix UI Colors v3 (OKLCH) | Custom palette từ brand color |
| **Tokens** | `tokens.json` (DTCG/W3C) | Export được nhiều format |
| **CSS Framework** | Tailwind CSS v4 | CSS variables mode (không utility classes) |
| **UI Library (Angular)** | spartan.ng | Port shadcn/ui sang Angular |
| **Documentation** | GitBook | Markdown, hỗ trợ Vietnamese |
| **Figma** | shadcn/ui Figma (2026 Slot) | Claude Code đọc qua Figma MCP |
| **AI Agent** | Claude Code + Figma MCP Plugin | Auth qua claude-plugins-official |
| **Orchestrator** | Hermes Agent (tuỳ chọn) | Viết claude.md, project structure |

### Claude Code Usage Strategy (cho workflow gián đoạn)

Khi làm design system bằng Claude Code với thời gian không liên tục — dành cho user làm lúc rảnh:

| Vấn đề | Giải pháp |
|--------|-----------|
| **Limit bị chặn giữa chừng** | Claude Code auto-save conversation. Khi limit hết → đợi → gõ "tiếp tục" để resume. Không mất dữ liệu. |
| **Làm ngắt quãng, không liên tục** | Mỗi lần mở lại, Claude Code đọc `claude.md` → biết context. Gõ "tiếp tục từ component Button" để resume. |
| **Giảm messages tiêu tốn** | Dùng Hermes Agent làm orchestrator: Hermes viết `claude.md` + project structure + token files → Claude Code chỉ việc chạy code. |
| **Claude Code Pro limit** | ~45 messages / 5h cho Sonnet. Break work thành session nhỏ (15-20 components/session = ~30 messages). |
| **Claude Max** | Higher limits. Nếu có Max, thoải mái hơn. |
| **Open Code approach** | Mỗi component là 1 file riêng → Claude Code generate từng file → dễ track progress. |
| **Figma MCP permission prompts** | Khi chạy Claude Code background + PTY, dùng `process(submit="2")` để trả lời "Yes, don't ask again" cho Figma MCP tools. Hoặc dùng `--allowedTools "mcp__claude_ai_Figma__*"` để pre-approve. |

**Workflow mẫu cho người dùng gián đoạn:**
```
Tối T7 (15 phút): Layer 1 — Token generation + claude.md
Sáng CN (30 phút): Layer 2 — Core components 1-12 (~25 messages)
Tối CN (30 phút): Layer 2 — Compound components 13-23 (~20 messages)
Tối T2 (30 phút): Layer 2 — Complex components 24-33 (~30 messages)
Tối T3 (30 phút): Layer 3 — Pages + GitBook docs (~25 messages)
```

**Khi hết limit giữa chừng:**
1. Claude Code dừng và báo "usage limit reached"
2. KHÔNG tắt terminal — để nguyên
3. Quay lại sau (khoảng 2-3h cho Pro)
4. Gõ "tiếp tục" — Claude Code đọc lại context và chạy tiếp

### Portfolio Output Checklist

| Mục | Format | Cho ai xem |
|-----|--------|-----------|
| Design tokens + CSS variables | `tokens.json` + `globals.css` | Dev + Designer |
| Figma design system file | Figma (components + tokens + pages) | **Product Designer** (chính) |
| Angular component library | GitHub repo (spartan.ng-based) | Dev |
| GitBook documentation | GitBook site (Vietnamese) | **Product Designer** (chính) |
| Component showcase pages | Live demo URL | **Product Designer** + Recruiter |

### ⚠️ Pitfalls

1. **Radix Colors không dùng cho custom step-by-step:** Radix không khuyến nghị tự custom từng step trong 12-step scale. Dùng custom palette tool (1 brand color → auto-generate). Nếu cần brand color ngoài Radix palette, thêm custom scale song song, không sửa Radix.
2. **Figma MCP auth pitfall:** MCP token (figd_mcp_*) khác PAT token (figd_*). Official MCP server dùng OAuth qua Claude plugin, không chấp nhận header `X-Figma-Token`. Cần 2 OAuth flows: 1 cho Claude Code login, 1 cho Figma MCP plugin.
3. **spartan.ng version tracking:** Spartan đang active development. Khi shadcn/ui update upstream, cần kiểm tra spartan.ng đã port chưa trước khi generate.
4. **Angular standalone vs NgModule:** spartan.ng hỗ trợ standalone components. Nếu project cũ dùng NgModule, cần cấu hình thêm hoặc wrap.
5. **shadcn/ui là React gốc:** Nếu user dùng Angular, luôn recommend spartan.ng. Nếu không có port sẵn, dùng Figma file làm design reference, code Angular từ đầu theo token.
6. **Claude Code không đọc Figma screenshot:** Dùng Figma MCP để đọc layer tree thật. Không dùng vision/screenshot — sai component và variant.
7. **AI output = prototype, không phải production:** Luôn nói rõ với user: AI generate ra code chạy được, nhưng cần dev review + test + edge cases + a11y trước khi production.
9. **Figma MCP View seat block:** Even when REST API shows `role: owner`, Figma MCP plugin checks team seat type (View vs Full/Editor). A View seat blocks ALL write operations via MCP. Duplicate file to a Full-seat team or upgrade seat. REST API role and MCP seat type are independent.
10. **Background Claude Code + PTY pattern:** Use `terminal(background=true, pty=true)` to run Claude Code, then `process(submit="2")` to answer "Yes, and don't ask again" for Figma MCP permission prompts. Multiple prompts may appear sequentially.
11. **Non-interactive Figma MCP pre-approval:** Use `claude -p "prompt" --allowedTools "mcp__claude_ai_Figma__get_metadata,mcp__claude_ai_Figma__create_page,mcp__claude_ai_Figma__create_frame,mcp__claude_ai_Figma__set_fill,mcp__claude_ai_Figma__create_text"` to skip permission prompts in automated scripts.
\n---\n\n## 🔄 Bước 12 (BỔ SUNG): FIGMA INTERVIEW PREP — Tổ chức file Figma cho phỏng vấn\n\n### Mục tiêu\nSắp xếp file Figma có sẵn thành **portfolio review-ready**: người phỏng vấn mở file là hiểu ngay project, không cần thuyết minh thêm.\n\n### Khi nào dùng\n- User có design hoàn chỉnh trong Figma, cần trình bày cho interviewer\n- User muốn gọn gàng, dễ hiểu — không tạo case study riêng, tổ chức ngay trong file Figma\n- Role: Tech Product Design, Product Designer, UX/UI Designer\n\n### Quy trình tóm tắt\n```\nB1: Phân tích cấu trúc hiện tại → list pages, frames, screenshots\nB2: Lên kế hoạch — page nào giữ, page nào rename, sections nào cần\nB3: Tạo Cover page (project name + role + overview)\nB4: Rename + sắp xếp pages theo process\nB5: Tạo Sections gom frame theo tính năng + rename frame theo convention\nB6: Thêm annotations (key design rationale, cạnh frame quan trọng)\nB7: Verify bằng screenshot\n```\n\n### Công cụ\n- **Claude Code + Figma MCP** — dùng `use_figma` (plugin API) + `get_metadata` + `get_screenshot`\n- Tất cả thao tác đều qua Figma Plugin API — không ảnh hưởng source file, atomic (fail thì không thay đổi gì)\n\n### Chi tiết\nXem `references/figma-interview-prep.md` cho:\n- Prompt mẫu copy-paste cho từng bước\n- Code snippet cho Cover page, Sections, Rename, Annotations\n- Pitfalls: không xoá restructure quá mạnh, hỏi user trước, chia nhỏ use_figma call\n\n### ⚠️ Lưu ý\n- **Đã có Design System?** Bỏ qua phần DS, chỉ tập trung tổ chức core project screens.\n- **Không làm trong 1 use_figma call** — chia nhỏ từng bước, verify sau mỗi step.\n- **Cover page optional** — hỏi user trước.\n\n---\n\n## 📋 TEMPLATE CASE STUDY CHO PORTFOLIO

Dùng template này khi viết case study cho từng dự án:

```markdown
# 📌 Case Study: [Tên dự án]

## Vai trò
Product Designer (solo / team X người)

## Timeline
2 tuần / 3 tháng / ...

## Công cụ
Figma, Miro, Notion, Claude Code, ...

## Problem
[Vấn đề kinh doanh/user gặp phải — 2-3 câu]
> "User không thể X một cách dễ dàng, dẫn đến Y"

## Process

### 1. Discovery & Research
- **User research:** [insights chính]
- **Competitor analysis:** [đối thủ, điểm khác biệt]
- **Key findings:** [điều quan trọng phát hiện được]

### 2. Define & Ideate
- **User stories:** "As a..., I want to... so that..."
- **Information architecture:** [sitemap / flow]
- **User flow:** [link excalidraw diagram]

### 3. Design & Iterate
- **Low-fi wireframe:** [phác thảo]
- **UI variants:** [so sánh 2-3 hướng, tại sao chọn hướng này]
- **Final design:** [ảnh mockup + rationale]

### 4. Design System
- **Color palette:** [tên màu + hex]
- **Typography:** [font + size scale]
- **Components:** [những component chính]
- **Accessibility:** [contrast check, keyboard nav]

## Key Decisions
- **Decision 1:** Chọn A không chọn B → vì ... trade-off là ...
- **Decision 2:** ...

## Impact / Result
- **Metrics:** Tăng X%, giảm Y% (nếu có)
- **Qualitative:** Feedback từ user / team

## Reflection
- **Học được gì?**
- **Làm gì khác nếu làm lại?**
```

---

## 🧠 RECOMMENDED CLAUDE CODE SKILLS (tham khảo)

Khi làm việc với Claude Code, có thể cài thêm:

### Design System Core

| Skill | Tác giả | Installs | Công dụng |
|-------|---------|----------|-----------|
| `extract-design-system` ⭐ | arvindrk | 126.8K | Reverse-engineer design tokens từ bất kỳ public website → token.json + CSS |
| `design-system` 🏛️ | anthropics (official) | 3K | Design system best practices từ Anthropic |
| `design-system-adoption` | owl-listener | 984 | Chiến lược adoption: awareness, education, enablement |
| `design-system-governance` | owl-listener | 631 | Quản trị DS: versioning, contribution, review process |
| `color-system` | owl-listener | 1.2K | Hệ thống màu: palette, scale, semantic tokens, WCAG |
| `spacing-system` | owl-listener | 1.1K | Spacing scale, rhythm, layout grid |
| `icon-system` | owl-listener | 1.1K | Icon grid, sizing, consistency rules |

### Design UI/UX

| Skill | Tác giả | Công dụng |
|-------|---------|-----------|
| `ui-ux-pro-max` | nextlevelbuilder | Design intelligence, UX audit, 161 palettes |
| `frontend-design` 🏛️ | anthropics (official) | Distinctive design, anti-AI-slop |
| `impeccable` | pbakaus | Chống generic design, buộc chọn style táo bạo |
| `web-design-guidelines` 🏛️ | vercel-labs | Web design best practices |
| `frontend-design-systems` | composio | Frontend design systems patterns |

### Figma Integration

| Skill | Tác giả | Công dụng |
|-------|---------|-----------|
| `figma-design-to-code` | figma (official) | Read Figma design → generate matching code |
| `figma-generate-design` | figma (official) | Generate design directly in Figma |
| `figma-generate-library` | figma (official) | Build component library / design system in Figma |
| `figma-code-connect` | figma (official) | Wire code ↔ Figma components (Code Connect) |
| `figma-use` | figma (official) | General Figma operations via MCP |

### Design Handoff & Interview Prep\n\n| Skill | Tác giả | Installs | Công dụng |\n|-------|---------|----------|-----------|\n| `handoff-to-claude-code` ⭐ | manalkaff | 64 | Tạo handoff folder + **spec README** (screens, components, tokens, interactions, state, assets) → zip gửi dev |\n| `figma-design-handoff` ⭐ | OrchestKit | — | Figma → code pipeline: Variables → W3C tokens, component specs, Dev Mode, Auto Layout → CSS, visual regression (5 rules) |\n| `design-context-extract` | OrchestKit | — | Extract design DNA từ screenshot/URL/video → tokens.json (Google Stitch) |\n| `design-system-tokens` | OrchestKit | — | Token management chuẩn W3C/OKLCH/Style Dictionary, dark mode |\n\n### Product Strategy & PM Workflow\n\n| Skill | Tác giả | Installs | Công dụng |\n|-------|---------|----------|-----------|\n| `information-architecture` 🔥 | aj-geddes | **609⭐** | Card sorting, sitemap, navigation, taxonomy — tổ chức thông tin cho rõ ràng, dễ tìm |\n| `claude-code-pm` | cyberelf | 15 | OpenSpec protocol: proposal → specs → design → tasks breakdown |\n| `agent-first-product-strategy` | hexbee | 23 | Product strategy reframing, positioning, roadmap |

### Tìm thêm từ marketplace

```bash
# Search trực tiếp trên skills.sh (chạy từ ~/Desktop để tránh "unsafe location" git error)
cd ~/Desktop && npx -y skills search "design handoff" --agent claude-code

# Hoặc browse trên web: https://skills.sh/?q=design+system
```

Cài đặt (syntax verified 2026-08 — cả 2 dạng đều hoạt động):
```bash
# Dạng URL + --skill (dùng trong session này, hoạt động tốt)
cd ~/Desktop && npx -y skills add https://github.com/<owner>/<repo> --skill <skill-name> -y -g

# Dạng rút gọn
cd ~/Desktop && npx -y skills add <owner>/<repo>@<skill> -y -g
```
> ⚠️ "✗ PromptScript does not support global skill installation" là **benign warning** — skill vẫn được cài đúng. Verify bằng `ls ~/.claude/skills/` (symlink → `~/.agents/skills/<skill>/`).
> 💡 Kết quả cài: skill vào `~/.agents/skills/` rồi **symlinked vào cả Claude Code lẫn Hermes Agent** — dùng chung 1 bản.

### Verify Figma MCP đã kết nối trong Claude Code

Trước khi tin rằng Claude Code đọc được file Figma, check 2 chỗ:
```bash
# 1. Plugin official Figma MCP đã bật chưa?
cat ~/.claude/settings.json | grep -A2 enabledPlugins
#   → phải có "figma@claude-plugins-official": true

# 2. Figma skills đã symlink chưa?
ls ~/.claude/skills/ | grep figma
```
Nếu `enabledPlugins` không có `figma@claude-plugins-official` → Figma MCP chưa kích hoạt, các skill figma-* chỉ là văn bản, không đọc/ghi được file.

---

## 📚 REFERENCE

- **Excalidraw skill:** `skill_view(name="excalidraw")` — vẽ diagram hand-drawn
- **Claude-design skill:** `skill_view(name="claude-design")` — design process & taste
- **Sketch skill:** `skill_view(name="sketch")` — rapid mockup variants
- **Popular web designs skill:** `skill_view(name="popular-web-designs")` — 54 real design systems
- **Design-md skill:** `skill_view(name="design-md")` — DESIGN.md token spec
- **Architecture-diagram skill:** `skill_view(name="architecture-diagram")` — dark-themed system diagrams
- **Figma MCP Setup:** `references/figma-mcp-setup.md` — Figma MCP server setup cho designer
- **AI Design System Pipeline:** `references/ai-design-system-pipeline-session.md` — Session context + stack decisions + Claude Code limit strategy
- **F2Tech DS Session (2026-07):** `references/f2tech-ds-session-2026-07.md` — Concrete 3-layer file structure, Figma file keys, Radix #D80822 palette, Figma API pitfalls, Angular + spartan.ng setup
- **F2Tech DS Session 2 (2026-07):** `references/f2tech-ds-session-2-2026-07.md` — Figma MCP View seat block, background PTY pattern, --allowedTools pre-approval, user preferences
- **Nielsen heuristics:** https://www.nngroup.com/articles/ten-usability-heuristics/
- **WCAG 2.1:** https://www.w3.org/TR/WCAG21/
- **Figma REST API docs:** https://www.figma.com/developers/api