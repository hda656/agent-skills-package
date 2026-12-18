# Figma Interview Prep — Tổ chức file Figma cho phỏng vấn

## Khi nào dùng

Product Designer có sẵn project trong Figma, cần **sắp xếp lại file** để người phỏng vấn / reviewer mở lên là hiểu ngay — không cần thuyết minh, không cần tách ra làm case study riêng.

## Nguyên tắc: Interview-ready Figma

| Nguyên tắc | Ý nghĩa |
|------------|---------|
| **Pages theo process** | Cover → Research → UX Flow → UI Design → Prototype |
| **Frame name có số thứ tự** | `01_Dashboard_Default`, `02_Dashboard_Empty`, `03_Dashboard_Error` |
| **Sections gom theo tính năng** | Dùng Section node (Figma 2026) để gom frame cùng module |
| **Cover page đầu tiên** | Project name, role, overview — như slide mở đầu |
| **Annotation / description** | Text frame ngắn: rationale, decision, trade-off |
| **Prototype flow nếu có** | Kết nối các key screen để interviewer click qua được |

## Quy trình (dùng Claude Code + Figma MCP)

### Step 1: Phân tích cấu trúc hiện tại

Mở Claude Code trong thư mục dự án và nói:

```
Tôi có file Figma key: <FILE_KEY>

Phân tích file Figma cho tôi:
1. List tất cả pages (tên + số frame mỗi page)
2. List tất cả frame names
3. Cấu trúc hiện tại — canvas nào đang chứa gì?
4. Screenshots các key screens
5. Component library overview
```

Claude dùng `get_metadata` + `get_screenshot` + `get_design_context` của Figma MCP.

### Step 2: Lên kế hoạch tổ chức lại

Dựa vào phân tích, quyết định:
- **Page nào giữ nguyên?** (thường là Design System, Components)
- **Page nào cần rename?** (theo convention: `01_Cover`, `02_Research`, `03_UX_Flow`...)
- **Frame nào cần gom vào Section?** (cùng tính năng)
- **Có cần Cover page mới không?**
- **Cần annotation cho screen nào?** (key screens, critical decisions)

### Step 3: Tạo Cover page

Dùng `use_figma` trong Claude Code để tạo frame Cover ở đầu file:

```js
// Create Cover page frame
const cover = figma.createFrame();
cover.name = "Project: [Tên]";
cover.resize(1440, 900);
cover.fills = [{type: 'SOLID', color: {r: 0.1, g: 0.1, b: 0.15}}];

// Add title text
await figma.loadFontAsync({family: "Inter", style: "Bold"});
const title = figma.createText();
title.characters = "[Tên Project]";
title.fontSize = 64;
title.fills = [{type: 'SOLID', color: {r: 1, g: 1, b: 1}}];

// Add role text
await figma.loadFontAsync({family: "Inter", style: "Regular"});
const role = figma.createText();
role.characters = "Product Designer | [Công ty] | [Timeline]";
role.fontSize = 24;
role.fills = [{type: 'SOLID', color: {r: 0.7, g: 0.7, b: 0.8}}];

// Actually — dùng prompt thay vì code tay
```

**Dễ hơn:** Nói Claude Code làm bằng prompt:

```
Trong file Figma key <FILE_KEY>:
1. Tạo page mới "00_Cover" và đưa lên đầu
2. Trong page đó tạo frame 1440x900, nền dark (#1A1A2E)
3. Thêm title: "[Tên Project]" — font Inter Bold, 64px, trắng
4. Thêm subtitle: "Product Designer | [Công ty]" — 24px, #B0B0C0
5. Thêm 1 dòng overview ngắn: "Designed [số tính năng] features for [target user]..."
6. Set placeholder = true trong khi build, false khi done
```

### Step 4: Rename và sắp xếp pages

```
Trong file Figma <FILE_KEY>:
1. Rename các pages theo thứ tự:
   - "00_Cover" (hoặc giữ nguyên nếu đã tạo)
   - "01_Research" (user research, competitor analysis)
   - "02_UX_Flow" (user flows, IA, wireframes)
   - "03_UI_Design" (high-fidelity screens)
   - "04_Prototype" (interactive prototype)
   - "05_Design_System" (nếu có, giữ nguyên)
2. Sắp xếp theo thứ tự trên
```

### Step 5: Tạo Sections và rename frames trong page UI Design

```
Trong page "03_UI_Design" của file <FILE_KEY>:
1. Gom các frame theo tính năng — tạo Section node cho mỗi nhóm
2. Section "Dashboard" → chứa các frame dashboard
3. Section "Onboarding" → chứa các frame onboarding
4. Rename frames theo convention: "01_Dashboard_Default",
   "02_Dashboard_Empty_State", "03_Dashboard_Error"

🐛 Lưu ý: chia làm nhiều use_figma call nhỏ,
mỗi call xử lý 1 section. Verify bằng get_screenshot sau mỗi bước.
```

### Step 6: Thêm annotations (key design rationale)

```
Trong page "03_UI_Design" của file <FILE_KEY>:
Thêm text frame annotation bên cạnh các key screens:

1. Bên cạnh Dashboard frame → annotation:
   "Ưu tiên thông tin quan trọng nhất lên đầu (schedule summary),
    dùng card layout để phân tách modules. Empty state có CTA để
    add dữ liệu đầu tiên."

2. Bên cạnh Onboarding frame → annotation:
   "3-step onboarding, progress indicator để user biết đang ở đâu.
    Skip button luôn visible — không force user xem hết."

3. Bên cạnh frame có edge case → annotation:
   "Error state: toast notification ở top-right,
    dùng icon + message rõ ràng + action button."
```

### Step 7: Verify

```
Cuối cùng: verify toàn bộ file Figma <FILE_KEY>:
1. Screenshot trang Cover
2. Screenshot page Research
3. Screenshot page UX Flow
4. Screenshot page UI Design (toàn bộ sections)
5. Kiểm tra: đã rename tất cả frame theo convention chưa?
6. Kiểm tra: annotation có che khuất frame không?
```

## Interviewer sẽ thấy gì

Khi interviewer mở file Figma, flow họ sẽ thấy tự nhiên:

```
Page 00_Cover → "À, project này về XYZ"
Page 01_Research → "Có research, có persona..."
Page 02_UX_Flow → "Hiểu flow rồi, có sitemap"
Page 03_UI_Design → Sections: Dashboard → Onboarding → Settings
    + "Frame name rõ ràng: Default, Empty, Error state..."
    + "Có annotation: rationale cho decision quan trọng"
Page 04_Prototype → "Click được, test được flow"
```

## ⚠️ Pitfalls

1. **Đừng làm toàn bộ trong 1 use_figma call** — chia nhỏ. Mỗi lần 1 page / 1 section.
2. **Không xoá / restructure quá mạnh tay** — designer có thể có lý do cho layout hiện tại. Luôn hỏi trước: "Tôi đổi section này thành ABC được không?"
3. **Không hardcode font name** — dùng `await figma.listAvailableFontsAsync()` trước khi `loadFontAsync`.
4. **Annotation không nên dài quá 2 dòng** — ngắn, đúng trọng tâm, ai cũng hiểu.
5. **Cover page là optional** — hỏi user trước khi tạo. Một số designer muốn tự tay làm.
6. **Không đưa Design System vào case study nếu user nói "đã có rồi"** — tránh redundant content.
7. **Auto-layout bảo vệ annotation** — dùng auto-layout group cho annotation text + frame để khi text dài ra, container giãn theo, không overlap.