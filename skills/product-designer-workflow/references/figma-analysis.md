# Figma File Analysis — Quick Reference

## API Setup
```bash
TOKEN="figd_your_token_here"
FILE_KEY="NRc9257YXdrbly76YAVSNL"  # From URL
```

## Common Endpoints

### File metadata (small)
```bash
curl -s -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY?depth=1"
```

### Specific nodes (targeted, medium size)
```bash
curl -s -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY/nodes?ids=CANVAS_ID"
```

### Render images
```bash
curl -s -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/images/$FILE_KEY?ids=FRAME_ID&format=png&scale=2"
```

### Components library
```bash
curl -s -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY/components"
```

### Styles
```bash
curl -s -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY/styles"
```

## Handling Large Files (>100MB)

### DON'T: Load full JSON in Python
```python
# ❌ Will timeout on files >100MB
with open('file.json') as f:
    data = json.load(f)
```

### DO: Use grep for structure extraction
```bash
# Extract all frame/section names
grep -o '"name":"[^"]*"' file.json | sort -u

# Extract text content
grep -o '"characters":"[^"]*"' file.json | sort -u

# Detect fonts
grep -o '"fontFamily":"[^"]*"' file.json | sort -u

# Detect colors
grep -o '"color":{[^}]*}' file.json | sort -u | head -20

# Find specific features
grep -o '"name":"[^"]*"' file.json | sort -u | \
  grep -i "dashboard\|timetable\|class\|profile\|setting"
```

## JSON Structure (Figma REST API v1)

```
document
  ├── children[]          ← Pages/Canvases
  │   ├── id
  │   ├── name            ← Page name (e.g. "🏫 School")
  │   ├── type: "CANVAS"
  │   └── children[]      ← Frames/Sections
  │       ├── id
  │       ├── name        ← Frame name (e.g. "Dashboard", "Subject")
  │       ├── type: "FRAME" | "SECTION" | "INSTANCE"
  │       ├── children[]  ← Sub-frames, components
  │       │   ├── type: "TEXT" → characters, style, fontFamily, fontSize
  │       │   ├── type: "INSTANCE" → componentId, componentProperties
  │       │   └── type: "VECTOR" → fills, strokes
  │       └── absoluteBoundingBox → x, y, width, height
  └── backgroundColor
```

## Key Properties to Extract

| Property | Description | Example |
|----------|-------------|---------|
| `name` | Frame/component name | `"Dashboard"` |
| `type` | Node type | `FRAME`, `TEXT`, `INSTANCE` |
| `characters` | Text content | `"Welcome back"` |
| `fontFamily` | Font used | `"Nunito Sans"` |
| `fontSize` | Font size | `16` |
| `color` | Fill/stroke color | `{"r":1, "g":0.5, "b":0, "a":1}` |
| `componentId` | Component reference | `"17:1727"` |
| `absoluteBoundingBox` | Position + size | `{x, y, width, height}` |

## Tree Traversal — Walking Document Structure

### Depth-limited Python walk (works for files <~50MB)

```bash
curl -s --max-time 15 -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY" | python -c "
import json,sys
d=json.load(sys.stdin)
doc=d['document']
def walk(node, depth=0):
    if depth>MAX_DEPTH: return
    print('  '*depth+'['+node.get('type','?')+'] '+node.get('name','?'))
    for c in node.get('children', []):
        walk(c, depth+1)
walk(doc)
" 2>&1 | head -60
```

- `depth=0` shows only pages/canvases
- `depth=1` shows pages → frames
- `depth=2` shows pages → frames → sub-frames
- Always set MAX_DEPTH + pipe to `head -N` to prevent timeout on large files

### Targeted node walk (best for large files)

```bash
# Get specific canvas by node ID from URL (?node-id=335-2964)
curl -s --max-time 15 -H "X-Figma-Token: $TOKEN" \
  "https://api.figma.com/v1/files/$FILE_KEY/nodes?ids=335-2964" | python -c "
import json,sys
d=json.load(sys.stdin)
for k,v in d.get('nodes',{}).items():
    doc=v.get('document',{})
    def w(node,depth=0):
        print('  '*depth+'['+node.get('type','?')+'] '+node.get('name','?'))
        for c in node.get('children',[]): w(c,depth+1)
    w(doc)
" 2>&1 | head -100
```

Uses `nodes?ids=` instead of full file — faster and more reliable on large files.

### Identify file key from URL

```
https://www.figma.com/design/R5MoPDoqis599471LBP3qk/Portfolio-Hoang-Duy-Anh
                                   └────── FILE KEY ──────┘
```

## Portfolio Output Pattern

After analysis, produce this for each project:

```markdown
## 📊 Figma Analysis: <Project Name>

### Tổng quan
- **Tên dự án:** ...
- **Platform:** Mobile / Web / Tablet
- **Font chính:** ...
- **Số pages (canvases):** ...

### Tính năng chính
1. ...
2. ...

### Design System
- Components: ...
- Colors: ...
- Typography: ...

### Key Screens
- Screen 1: [render image URL]
- Screen 2: [render image URL]
```
