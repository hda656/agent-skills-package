# Figma MCP Server — Setup & Workflow cho Designer

## Tổng quan

Figma MCP (Model Context Protocol) cho phép AI agent (Claude Code, Hermes, Cursor, VS Code) **đọc trực tiếp vào data source Figma** — không phải "nhìn ảnh rồi đoán" như Gen AI truyền thống.

### Lợi ích cho Designer
- ✅ Biết **layer tree** và **component structure** thật
- ✅ Biết **variant properties** và **naming convention**
- ✅ Biết **token values thật** (color, spacing, typography)
- ✅ Reasoning dựa trên dữ liệu thật, không visual approximation
- ✅ Có thể **search design system**, **lấy libraries**, **get variable defs**

---

## 2 Server Options

| Tiêu chí | Official Figma MCP ✅ (recommended) | figma-developer-mcp (community) |
|----------|-------------------------------------|--------------------------------|
| **Tác giả** | Figma (official) | GLips (15.4k ⭐) |
| **Transport** | HTTP (remote) | stdio (local) |
| **Node.js** | Không cần | Cần >= 20 |
| **Auth** | MCP Token (từ Figma Settings) | Personal Access Token (PAT) |
| **Hướng tới** | Designer + Developer | Developer |
| **Tools** | `get_design_context`, `get_libraries`, `get_variable_defs`, `search_design_system`, `get_screenshot`, `generate_figma_design` | Raw component data, layout info |
| **Plugin** | Có Claude Code plugin | No plugin, npm package |

---

## Setup Official Figma MCP

### Bước 1: Tạo MCP Token

1. Vào **Figma Settings → Dev Resources → Create MCP Token**
2. Copy token dạng `figd_mcp_...` (⚠️ **KHÔNG** phải PAT thường `figd_...`)

### Bước 2: Cấu hình trong Claude Code

Thêm vào `~/.claude.json` (project config) hoặc `.mcp.json`:

```json
{
  "mcpServers": {
    "figma": {
      "type": "http",
      "url": "https://mcp.figma.com/mcp",
      "headers": {
        "X-Figma-Token": "figd_mcp_your_token_here"
      }
    }
  }
}
```

**⚠️ Auth lưu ý:**
- Figma MCP server dùng header `X-Figma-Token`, **không phải** `Authorization: Bearer`
- Token `figd_...` (PAT thường) → **401 Unauthorized** với MCP server
- Cần token đặc biệt tạo từ Figma Settings → Dev Resources

### Bước 3: Cấu hình trong Hermes Agent

```bash
hermes mcp add figma --url https://mcp.figma.com/mcp
```

Sau đó thêm header `X-Figma-Token` vào config (Hermes lưu trong `config.yaml`).

### Bước 4: Verify

Trong Claude Code session:
```
/mcp
```
Kiểm tra server `figma` connected và tools available.

Hoặc gọi tool:
```
/get_design_context
```

---

## Setup figma-developer-mcp (Community)

Dùng khi official server không available hoặc cần low-level data.

### Yêu cầu
- Node.js >= 20 (nếu máy đang v18, cần upgrade)
- Figma Personal Access Token (PAT) dạng `figd_...`

### Cấu hình

```json
{
  "mcpServers": {
    "figma-developer-mcp": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "figma-developer-mcp"],
      "env": {
        "FIGMA_API_KEY": "figd_your_pat_token_here"
      }
    }
  }
}
```

### Lưu ý Node.js
- `figma-developer-mcp` yêu cầu Node.js >= 20.20.0
- Nếu đang dùng v18, nâng cấp qua `nvm-windows`
- Vẫn có thể chạy với v18 nhưng có npm warnings

---

## Claude Code Plugin (Alternative — Recommended)

Cài plugin chính thức từ Figma:

```bash
claude plugin install figma@claude-plugins-official
```

Nếu marketplace chưa có:
```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install figma@claude-plugins-official
```

Plugin bao gồm:
- MCP server config
- Agent Skills cho common workflows
- Rules cho proper asset handling

**⚠️ Pitfall:** Plugin marketplace cần `git` trong PATH. Trên Windows dùng Git Bash hoặc set `PATH` đúng.

---

## Tools có sẵn của Official Figma MCP

| Tool | Mô tả | Dành cho |
|------|-------|---------|
| `get_design_context` | Structured React + Tailwind rep của Figma selection | Designer + Dev |
| `get_libraries` | Lấy tất cả design system libraries | Designer |
| `get_variable_defs` | Variables và styles (color, spacing, typography) | Designer + Dev |
| `search_design_system` | Tìm kiếm trong design system | Designer |
| `get_screenshot` | Chụp ảnh frame | Designer |
| `get_figjam` | Lấy FigJam content | Designer |
| `get_metadata` | File metadata | Designer |
| `create_new_file` | Tạo file mới | Designer |
| `generate_figma_design` | Generate Figma design từ AI | Designer |
| `get_code_connect_map` | Code Connect mapping | Dev |
| `upload_assets` | Upload assets | Designer |

---

## Rate Limits

- **Starter plan / View or Collab seats:** 6 tool calls/tháng
- **Dev or Full seat (Professional/Organization/Enterprise):** Per-minute limits (giống Tier 1 REST API)
- **Write tools** (create, generate): Miễn rate limit (trong beta)

---

## Workflow Tips cho Designer

### Prompt mẫu

```markdown
"Lấy design context từ frame này và giúp tôi hiểu cấu trúc components."

"Search trong design system xem có button component nào không."

"Lấy variable definitions của selection này — tôi cần token values cho handoff."
```

### Best practices

1. **Name layers semantically** — `CardContainer` không phải `Group 5`
2. **Use Auto layout** — communicate responsive intent
3. **Use variables** — cho spacing, color, radius, typography
4. **Link components** — qua Code Connect để AI biết component mapping
5. **Use annotations** — convey design intent khó capture từ visuals

---

## File Config Structure

### `~/.claude.json` (user-level)

```json
{
  "projects": {
    "C:/Users/YourName": {
      "mcpServers": {
        "figma": {
          "type": "http",
          "url": "https://mcp.figma.com/mcp",
          "headers": {
            "X-Figma-Token": "figd_mcp_..."
          }
        },
        "figma-developer-mcp": {
          "type": "stdio",
          "command": "npx",
          "args": ["-y", "figma-developer-mcp"],
          "env": {
            "FIGMA_API_KEY": "figd_..."
          }
        }
      }
    }
  }
}
```

### `.mcp.json` (project-level)

```json
{
  "mcpServers": {
    "figma": {
      "type": "http",
      "url": "https://mcp.figma.com/mcp"
    }
  }
}
```