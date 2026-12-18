# Figma MCP Permissions & Seat Types

## REST API Role vs MCP Seat Type

These are **independent** — knowing one does not tell you the other.

| Source | Checks | Returns |
|--------|--------|---------|
| REST API `GET /v1/me` | PAT token owner | Always identifies the user |
| REST API `GET /v1/files/{key}` | File-level access | `role: owner`, `role: viewer`, etc. |
| Figma MCP `whoami` | Team seat type | Lists all teams + seat types (View, Full, Dev) |
| Figma MCP file access | Team seat type | Blocks writes if View seat, even if file role is owner |

## Seat Types & Capabilities

| Seat | Read via API | Read via MCP | Write via MCP | Write via REST API |
|------|-------------|-------------|---------------|-------------------|
| **View** | ✅ | ✅ (limited rate: 6 calls/mo) | ❌ | ❌ (no write endpoints exist) |
| **Collab** | ✅ | ✅ | ❌ | ❌ |
| **Dev** | ✅ | ✅ | ✅ | ❌ |
| **Full (Editor)** | ✅ | ✅ | ✅ | ❌ |

**Key insight:** REST API has NO write endpoints for creating pages/frames/components. Only Figma MCP can write. So team seat type matters more than REST API role.

## Symptoms of View Seat Block

When Figma MCP cannot write due to View seat, you'll see:
```
"You've reached the Figma MCP tool call limit for your View seat on the Professional plan."
```
or
```
The target file needs Editor access to write pages/tokens, but your seat on that team is View-only.
```

## Solutions

1. **Upgrade seat:** Ask team admin to change seat from View to Full (Editor)
2. **Duplicate to Full-seat team:** Move/copy the file to a team where user already has Full access
3. **Create new file in Full-seat team:** Start fresh where user can write
4. **Use a different account:** If another Figma account has Full seat on the target team

## Pre-approving Figma MCP Tools

When running Claude Code non-interactively (`-p` flag):

```bash
claude -p "prompt" --allowedTools "mcp__claude_ai_Figma__get_metadata,mcp__claude_ai_Figma__create_page,mcp__claude_ai_Figma__create_frame,mcp__claude_ai_Figma__set_fill,mcp__claude_ai_Figma__create_text"
```

When running in background PTY mode:

```bash
# Start
terminal(background=true, pty=true, command="claude 'prompt'")

# Answer permission prompts
process(submit="2")  # "Yes, and don't ask again"
process(submit="2")  # Repeat for each new tool type
```

Tools typically needing approval:
- `mcp__claude_ai_Figma__get_metadata`
- `mcp__claude_ai_Figma__whoami`
- `mcp__claude_ai_Figma__get_file_components`
- `mcp__claude_ai_Figma__create_page`
- `mcp__claude_ai_Figma__create_frame`
- `mcp__claude_ai_Figma__set_fill`
- `mcp__claude_ai_Figma__create_text`