# Framer Portfolio — Reference

## Tổng quan
Framer là no-code web builder phổ biến cho designer portfolio. Không có public REST API — chỉ có thể thao tác qua browser GUI.

## Cấu trúc Framer Editor

### Pages / CMS
Framer có CMS collections nhưng thường được dùng dạng static pages:
- Home / Work / About / Contact
- Project detail pages (case studies)
- Global components (Navbar, Footer)

### Content types trên Framer
| Type | Cách edit qua Hermes |
|------|---------------------|
| Text (headings, body) | `browser_click` → `browser_type` |
| Images | Đổi URL trong properties panel |
| Links | Click link → sửa URL trong popup |
| Buttons | Sửa text + link riêng |
| Layout | Không nên đụng — chỉ fill content |

## Workflow chi tiết

### Khi user gửi link Framer
1. User share link dạng: `https://framer.com/projects/<slug>` hoặc `https://<subdomain>.framer.app/`
2. Yêu cầu user invite quyền **Editor** (xem quyền: Can Edit, không chỉ Can View)
3. Mở browser → navigate đến link → sign in nếu cần
4. Dùng browser_snapshot để xem layout + tìm ref IDs

### Khi user không gửi được ảnh
Hermes không có vision tool — user cần mô tả layout:
- Trang nào cần sửa?
- Section nào? (Hero, About, Project card...)
- Field nào? (Title, description, image URL...)
- Content mới là gì?

### Xử lý nhiều project
Nếu user có N project cần fill content:
1. Hỏi user có file data không (CSV/Excel/Notion)
2. Nếu có → parse từng dòng
3. Vào từng page trong Framer → fill
4. Nếu không → hỏi từng project một

## Phân tích Framer Site đã Publish

Khi user gửi link Framer đã publish (dạng `https://<subdomain>.framer.app/`), có thể phân tích cấu trúc mà không cần login:

### 1. Mở site + lấy snapshot

```bash
browser_navigate(url="https://<subdomain>.framer.app/")
browser_snapshot(full=true)  # Xem toàn bộ content
```

### 2. Phát hiện tất cả page URLs

Dùng browser_console với JavaScript để query tất cả link:

```js
// Lấy mọi link + text trên page
Array.from(document.querySelectorAll('a')).map(a => ({
  href: a.href,
  text: a.textContent.trim().substring(0, 60)
}))

// Lọc chỉ link nội bộ (cùng domain)
Array.from(document.querySelectorAll('a'))
  .filter(a => a.href.includes('framer.app'))
  .map(a => ({ href: a.href, text: a.textContent.trim() }))
```

Output mẫu:
```json
[
  {"href": "https://site.framer.app/",                      "text": "Home"},
  {"href": "https://site.framer.app/about",                 "text": "About"},
  {"href": "https://site.framer.app/case-study",            "text": "Case study"},
  {"href": "https://site.framer.app/case-study/design-system", "text": "View Project"},
  {"href": "https://site.framer.app/case-study/ecommerce",  "text": "View Project"},
  {"href": "https://site.framer.app/contact",               "text": "Contact"}
]
```

### 3. Xác định Navigation Pages

Từ danh sách link → phân loại:
- **Pages chính:** `/`, `/about`, `/case-study`, `/contact` (từ navigation bar)
- **Sub-pages:** `/case-study/design-system`, `/case-study/ecommerce` (từ card links)
- Các button/link footer: bỏ qua nếu trùng

### 4. Kiểm tra từng sub-page

```bash
browser_navigate(url="https://site.framer.app/case-study/design-system")
browser_snapshot()
# Quan sát structure: heading, image, paragraph blocks, sections
```

Ghi nhận các section có sẵn (vd: "The Real Problem", "Finding the Fix", "What Changed"...) để biết content nào cần thay thế.

## Quy trình fill content từ Figma → Framer

Khi user có CV/project trong Figma và muốn fill vào Framer portfolio:

### Bước 1: Đọc cấu trúc Figma

```bash
# Lấy tất cả canvas (pages) và frame con
FILE_KEY="..." TOKEN="..."
curl -s --max-time 15 -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY" | python -c "
import json,sys
d=json.load(sys.stdin)
doc=d['document']
def w(node,depth=0):
    if depth>2: return
    print('  '*depth+'['+node.get('type','?')+'] '+node.get('name','?'))
    for c in node.get('children',[]): w(c,depth+1)
w(doc)
" 2>&1 | head -40
```

### Bước 2: Map Figma → Framer

```
Figma Canvas "Management System" → Framer /case-study/management-system
Figma Canvas "Design System"     → Framer /case-study/design-system
Figma Canvas "Ecommerce"         → Framer /case-study/ecommerce
...
```

### Bước 3: Lấy text content từ Figma

Dùng nodes endpoint cho từng canvas, trích xuất `characters` từ các TEXT nodes.

## Lưu ý
- Framer autosave — không cần click nút Save
- Framer có thể require login → cần hỏi user credentials hoặc đã login sẵn
- Edit trên Framer có latency (1-3s mỗi lần click vào frame)
- Prefer fill từ project detail → home page (detail cần chính xác hơn)