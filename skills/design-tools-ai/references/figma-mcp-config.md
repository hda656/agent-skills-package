# Figma MCP Config Reference

## Claude Code `.claude.json` config (user-level)

Installed at `~/.claude.json` under `projects."C:/Users/<user>".mcpServers`:

```json
{
  "figma-developer-mcp": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "figma-developer-mcp"],
    "env": {
      "FIGMA_API_KEY": "figd_YOUR_PAT_TOKEN"
    }
  }
}
```

**⚠️ Official Figma MCP server (mcp.figma.com) uses OAuth only — DO NOT add header auth.** The `X-Figma-Token` and `Authorization: Bearer` headers are NOT accepted. The server returns 401 even with valid MCP tokens passed as headers. Use the Claude Code plugin to handle OAuth instead.

## Official `.mcp.json` from Figma (OAuth-only, no headers)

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

**The official Figma MCP server does NOT accept auth headers.** Do NOT add `headers` with `X-Figma-Token` or `Authorization`. Authentication is handled by the Claude Code plugin's OAuth flow. If you add a header, the server returns 401 Unauthorized.

## Claude Code Plugin Marketplace Fix (Windows)

If `claude plugin marketplace add anthropics/claude-plugins-official` fails with "Command 'git' not found":

```bash
# Check git location
which git  # Often at /mingw64/bin/git on git-bash

# Set git as safe
git config --global --add safe.directory "*"

# Best fix: ensure git is in system PATH before launching Claude Code
# Or use .mcp.json config directly (skip plugin)
```

## figma-developer-mcp Node.js Fix (Windows)

If `ReferenceError: File is not defined` — Node.js < 20:

```bash
# Download portable Node 20
curl -sL https://nodejs.org/dist/v20.20.2/node-v20.20.2-win-x64.zip -o /tmp/node20.zip

# Extract
mkdir -p ~/node20
unzip -qo /tmp/node20.zip -d ~/node20/

# Use it
export PATH="$HOME/node20/node-v20.20.2-win-x64:$PATH"

# Clear npx cache
npx clear-cache
rm -rf ~/AppData/Local/npm-cache/_npx/*/

# Now test
FIGMA_API_KEY="figd_..." npx -y figma-developer-mcp
```

## Figma REST API Quick Reference

### Get File Structure
```
GET https://api.figma.com/v1/files/{file_key}
Headers: X-Figma-Token: {pat_token}
```

### Get Nodes
```
GET https://api.figma.com/v1/files/{file_key}/nodes?ids={node_id}
Headers: X-Figma-Token: {pat_token}
```

### Get Variables (Design Tokens)
```
GET https://api.figma.com/v1/files/{file_key}/variables/local
Headers: X-Figma-Token: {pat_token}
```

### Get Components
```
GET https://api.figma.com/v1/files/{file_key}/components
Headers: X-Figma-Token: {pat_token}
```