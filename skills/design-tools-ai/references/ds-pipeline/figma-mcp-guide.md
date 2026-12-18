# Figma MCP Integration Guide

## Setup

Claude Code uses the Figma MCP plugin (`figma@claude-plugins-official`) to interact with Figma.

### Authentication

Two authentication methods:

| Method | Token Type | Scope | Best For |
|--------|-----------|-------|----------|
| **OAuth** | MCP plugin auth | Full Figma permissions | Claude Code direct access |
| **PAT** | `figd_*` personal token | REST API only | Hermes/script automation |

### Required PAT Scopes

When creating a Figma Personal Access Token:
- `file_content:read` — Read file structure
- `file_variables:read` — Read Figma Variables
- `file_variables:write` — Write/update Figma Variables
- `file_dev_resources:write` — Link code to Figma components
- `file_metadata:read` — Read file metadata

## MCP Tool Call Limits

**Critical issue when using Claude Code with Figma MCP.**

| Seat Type | Plan | MCP Limits |
|-----------|------|------------|
| View | Free | Very limited calls |
| View | Professional | Limited calls per period |
| Full | Professional | Higher/uncapped |
| Full | Enterprise | Uncapped |

### Symptoms
- Claude Code reports: "Figma MCP tool call limit reached"
- Both read and write calls fail
- Error persists even after retrying

### Solutions

**Solution 1: Move files to a Full-seat team (fastest)**
1. In Figma, note which teams have "Full" seats
2. Move the relevant Figma files to a Full-seat team
3. File URLs stay the same — no link updates needed
4. Tell Claude Code: "I've moved the files, retry"

**Solution 2: Upgrade seat**
1. Go to Figma account settings
2. Upgrade the seat from View to Full
3. Tell Claude Code: "I've upgraded, retry"

**Solution 3: Wait for reset**
1. View-seat limits reset after a few hours
2. Tell Claude Code to "tiếp tục" after the reset

## API Endpoints (for Hermes scripts)

### Read file structure
```bash
curl -H "X-Figma-Token: $PAT" "https://api.figma.com/v1/files/$FILE_KEY?depth=1"
```

### Read file metadata
```bash
curl -H "X-Figma-Token: $PAT" "https://api.figma.com/v1/files/$FILE_KEY"
```
Returns: `name`, `role`, `lastModified`, `editorType`, `linkAccess`

### Get pages
```bash
curl -H "X-Figma-Token: $PAT" "https://api.figma.com/v1/files/$FILE_KEY?depth=1" | jq '.document.children[].name'
```

### Get components
```bash
curl -H "X-Figma-Token: $PAT" "https://api.figma.com/v1/files/$FILE_KEY/components"
```

### Get styles
```bash
curl -H "X-Figma-Token: $PAT" "https://api.figma.com/v1/files/$FILE_KEY/styles"
```

### Get user info
```bash
curl -H "X-Figma-Token: $PAT" "https://api.figma.com/v1/me"
```
Returns: `id`, `email`, `handle`

## Note on REST API Limitations

The Figma REST API is **read-only for file content**. You CANNOT:
- Create frames, pages, or components
- Create or update variables (without `file_variables:write` scope)
- Create or update styles

For write operations, you need:
- Claude Code + Figma MCP plugin (uses plugin API, not REST API)
- Or a custom Figma plugin

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `"File not exportable"` | File access restricted | Use OAuth-authenticated MCP instead of PAT |
| `"Invalid scope(s)"` | PAT missing required scopes | Regenerate PAT with correct scopes |
| `"MCP rate limit"` | View seat limits hit | Move file to Full-seat team |
| 403 CloudFront | Browser blocked by bot detection | Use API instead of browser |