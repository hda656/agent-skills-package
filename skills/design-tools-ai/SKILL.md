---
name: design-tools-ai
description: "Connect AI agents (Claude Code, Hermes) to design tools (Figma) via MCP servers and direct API access. Covers setup, auth, Windows pitfalls, and trade-offs for designers vs developers."
version: 1.1.0
author: Hermes Agent
license: MIT
platforms: [windows, macos, linux]
metadata:
  hermes:
    tags: [figma, mcp, design-systems, claude-code, design-tools, api]
    related_skills: [hermes-agent, product-designer-workflow]
---

# Design Tools AI Integration

Use this skill when setting up AI agents (Claude Code, Hermes, Cursor) to access design tool data — Figma files, design systems, component libraries, tokens, and variables — via MCP servers or direct REST APIs.

## Overview

AI agents can read Figma design data through three main pathways:

| Pathway | Auth Method | Setup | Best For |
|---------|------------|-------|----------|
| **Official Figma MCP** (HTTP) | OAuth via plugin | `claude plugin install figma@claude-plugins-official` | Designers, non-coders |
| **Community MCP** (stdio) | PAT token (`FIGMA_API_KEY`) | `npx -y figma-developer-mcp` | Developers, coders |
| **Direct REST API** | PAT token (`X-Figma-Token`) | curl/HTTP calls | Quick queries, Hermes Agent |
| **Figma Dev Plugin** (local) | None (local manifest) | Import manifest.json in Figma Desktop | Designers injecting color tokens without CLI |
| **Claude Code Skills** (marketplace) | OAuth via Figma MCP (skills wrap MCP tools) | `npx -y skills add <owner>/<repo>@<skill> -y -g` | Prompt-level Figma workflows: design-to-code, generate design/library, Code Connect |

## Claude Code Skills Marketplace (skills.sh) — Figma Skills

The `npx skills` CLI (`skills.sh` ecosystem) installs prompt-level skills that wrap Figma MCP tools into named workflows. These are a **third pathway** — complementary to MCP servers (they need Figma MCP connected to be useful) but they encode the workflow/prompt so Claude Code doesn't have to be told how to approach each task.

### Install command (current syntax, verified 2026-08)

```bash
# Run from ~/Desktop on Windows (avoids "unsafe location" git error)
cd ~/Desktop && npx -y skills add <owner>/<repo>@<skill> -y -g
```

- `<owner>/<repo>@<skill>` — the `@skill` suffix selects one skill from the repo (NOT `--skill <name>` — old syntax is gone)
- `-y -g` — non-interactive + global install; skips the 72-agent multi-select prompt
- Installs to `~/.agents/skills/` (universal) and **symlinks to Claude Code + Hermes Agent** automatically
- Verify: `ls ~/.claude/skills/` and `ls ~/.agents/skills/` should both show the new skill

### Official Figma skills (repo `figma/mcp-server-guide`, 12 skills)

| Skill | Purpose |
|-------|---------|
| `figma-design-to-code` | Read Figma design → generate matching code |
| `figma-generate-design` | Generate design directly in Figma |
| `figma-generate-library` | Build component library / design system in Figma |
| `figma-code-connect` | Wire code ↔ Figma components (Code Connect) |
| `figma-use` | General Figma operations via MCP |
| `figma-create-new-file` / `figma-use-figjam` / `figma-use-motion` / `figma-use-slides` | Specific surface workflows |
| `figma-generate-diagram` / `figma-implement-motion` / `figma-swiftui` | Diagrams, motion, SwiftUI |

Also worth knowing: `composio-community/opencode-skills@frontend-design-systems` (27 skills in repo), `fusengine/agents@agent-design`, `cyberelf/agent_skills@claude-code-pm`.

### Pitfalls

- **CLI has no `view`/`info` subcommand** — only `add`, `use`, `remove`, `list`, `find`/`search`, `update`, `init`. To preview a skill, run `npx skills use <owner>/<repo>@<skill>` (use-without-installing).
- **Wrong skill name → exit 1 and prints the full available-skill list** for that repo. Read the list and re-run with the exact name (e.g. `figma-create-design-system-rules` is NOT in the repo; the real names are `figma-design-to-code`, `figma-generate-*`, etc.).
- **`npx skills add` can exceed a 30s foreground timeout** while cloning large repos, yet still complete. If it times out, verify with `ls ~/.claude/skills/` before retrying — don't blindly re-run.
- **"✗ <skill> → PromptScript: PromptScript does not support global skill installation"** appears at the end even on success — it's a benign warning about one unsupported agent target (PromptScript), NOT a failure of the Claude Code/Hermes install. Check the "✓ Installed 1 skill" summary above it.
- **Marketplace skills need Figma MCP connected** to actually work — they're workflow prompts on top of the MCP tools, not standalone. Pair with the official Figma MCP server setup below.

## Official Figma MCP Server

- **Endpoint**: `https://mcp.figma.com/mcp`
- **Transport**: `streamable-http` (alias: `http`)
- **Config**: Add via `claude mcp add --transport http figma https://mcp.figma.com/mcp` or in `.mcp.json`
- **Tools**: `get_design_context`, `get_libraries`, `get_variable_defs`, `search_design_system`, `get_screenshot`, `generate_figma_design`, `get_figjam`, `get_metadata`, `get_code_connect_map`, `upload_assets`
- **Designed for**: Designers, product teams, non-coders

### Auth — OAuth only (not header-based)

The official Figma MCP server **does not accept** `X-Figma-Token` or `Authorization: Bearer` headers. It uses **OAuth** handled by the Claude Code plugin infrastructure.

**For VS Code / Cursor / other editors:** See the [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) README for editor-specific instructions.

### Pitfalls

- **MCP token ≠ PAT token.** Creating a token at Figma Settings → Dev Resources → MCP gives a `figd_mcp_*` token. This also requires the OAuth flow — you cannot use it as a header.
- **MCP token as header returns 401.** Even with a valid MCP token, passing it as `X-Figma-Token` or `Authorization: Bearer` header returns Unauthorized. The official server ONLY accepts OAuth tokens from the plugin.
- **"File not exportable" (403)** occurs when the API PAT token lacks sufficient permissions on the file. Common causes:
  - The file is a **Community library** or was duplicated from Community — the PAT may not have export rights
  - The file's **link sharing** is restricted (e.g., "Only invited people can access")
  - The PAT was created with **insufficient scopes** (the `file_content:read` scope is the minimum; some Community files also need `library_content:read`)
  - **Fix:** Ensure the file is duplicated to your own Drafts, set link sharing to "Anyone with the link", or use the file's **duplicate** feature to make an editable version
  - **Claude Code Figma MCP (OAuth)** may still work when REST API returns 403 — OAuth permissions are independent of PAT scopes
- **PAT token scope limitations:** The REST API returns `403 Invalid scope(s): requires file_variables:read scope` when the PAT lacks variable scopes. To access variables, create a PAT with **all four file scopes**:
  - `file_content:read` — read file content (minimum)
  - `file_variables:read` — read Figma variables/tokens
  - `file_dev_resources:read` — read dev resources/code connect
  - `library_content:read` — read team library components
  - **Note:** PAT tokens cannot create variables — only read. To create/edit variables in Figma, use Figma MCP or the Plugin API.
- **Rate limits apply.** Starter/View/Collab seats: 6 calls/month. Dev/Full seats: per-minute limits (same as Figma REST API Tier 1).
- **View seat = cannot write via MCP even if file owner.** A critical distinction: the Figma REST API may show `role: owner` on a file, but the Figma MCP plugin checks the **team seat type** (View vs Full/Editor). A View seat blocks ALL write operations (create pages, frames, components, variables) via MCP, even on files you own. The REST API role and MCP seat type are independent. **Fix:** Upgrade seat to Full (Editor) on the team, OR duplicate the file to a team where the user already has a Full seat.
- **`--allowedTools` flag for pre-approving Figma MCP tools.** When running Claude Code in non-interactive mode (`-p`), use `--allowedTools "mcp__claude_ai_Figma__get_metadata,mcp__claude_ai_Figma__get_file_components,mcp__claude_ai_Figma__create_page,mcp__claude_ai_Figma__create_frame,mcp__claude_ai_Figma__set_fill,mcp__claude_ai_Figma__create_text,mcp__claude_ai_Figma__whoami"` to pre-approve the tools and avoid permission prompts. In background PTY mode, use `process(submit="2")` to answer "Yes, and don't ask again" for each prompt.

### Claude Code Plugin Walkthrough (Step-by-Step)

Full walkthrough for setting up the official Figma MCP server via Claude Code's plugin system.

#### Step 1: Prerequisites

- Claude Code CLI installed and in PATH (`claude --version`)
- Node.js installed
- Figma account with development access
- **Git in Windows PATH** — on Windows, verify with `cmd.exe //c "where git"`. If missing, add Git's `bin/` and `cmd/` directories to the system PATH before launching Claude Code.

#### Step 2: Add Plugin Marketplace

```bash
cd ~/Desktop                           # Windows: avoids "unsafe location" git error
claude plugin marketplace add anthropics/claude-plugins-official
```

> **Windows git fix:** If `command 'git' not found`, ensure git is in the system PATH (not just bash PATH). On git-bash, `which git` often shows `/mingw64/bin/git`; add `C:\Program Files\Git\cmd` to the Windows `PATH` environment variable.

#### Step 3: Install Figma Plugin

```bash
claude plugin install figma@claude-plugins-official
```

#### Step 4: Authenticate in Claude Code

Start Claude Code:
```bash
claude
```

Follow these prompts:
1. **Theme selection** → Press Enter for "Auto (match terminal)"
2. **Security notice** → Press Enter again
3. **Claude account login** → OAuth opens in browser → Authorize
4. If "Request sent" for team email → click **"Continue with personal account"** instead of waiting for admin approval

Then connect Figma:
5. Run `/mcp` to check server status
6. Find `plugin:figma:figma` — if it shows "needs authentication", select it → Enter
7. OAuth flow opens in browser → Authorize Figma access
8. Verify: `/mcp` should show `plugin:figma:figma` as connected

> **Two separate OAuth flows are needed** — one for Claude Code login, one for Figma MCP plugin. Both are browser-based. Complete both.

#### Step 5: Verification

```bash
# Check MCP servers (inside Claude Code)
/mcp

# Or from CLI:
claude mcp list
```

Should show `plugin:figma:figma` with connected status.

#### Common Pitfalls

- **"Invalid code" during OAuth** — Press Enter to retry. Don't type anything in the hidden input field.
- **"Paste code here" prompt** — The `*` characters are hidden input (like a password field). Press Enter to retry. If it persists, copy the full browser URL after authorization and paste it into the terminal.
- **"Request sent" for team account** — Always use "Continue with personal account" to proceed with a personal Claude subscription.
- **OAuth browser doesn't open** — Ensure your terminal has permission to open URLs. On headless machines, you may need to use a `.mcp.json` config approach instead.

## Community MCP Server (figma-developer-mcp)

The [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) (15k+ ⭐) is the most popular community Figma MCP server.

- **npm package**: `figma-developer-mcp`
- **Config**: stdio server via npx
- **Auth**: Figma PAT token (`figd_...`) passed as `FIGMA_API_KEY` env var
- **Best For**: Developers who need raw component data for code generation

### Setup

```json
{
  "mcpServers": {
    "figma-developer-mcp": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "figma-developer-mcp"],
      "env": {
        "FIGMA_API_KEY": "figd_YOUR_PAT_TOKEN_HERE"
      }
    }
  }
}
```

### Pitfalls

- **Requires Node.js >= 20.** On Windows with Node 18, the `undici` dependency crashes (`ReferenceError: File is not defined`).
- **Upgrade Node.js on Windows without admin:** Download the portable zip (`node-v20-win-x64.zip`), extract anywhere, and either update PATH or use the full path to the extracted `node.exe`.
- **npx caches the package.** If you upgrade Node.js, run `npx clear-cache` first to avoid stale cached installs.

## Direct REST API (Hermes Agent / Universal Fallback)

The Figma REST API works with a standard PAT token (`X-Figma-Token` header) and is accessible from any tool (curl, Python, Hermes Agent).

**Key endpoints for design system queries:**
```bash
# Get user info
curl -H "X-Figma-Token: $TOKEN" https://api.figma.com/v1/me

# Get file metadata + all pages (depth=2 lists every canvas/page name+id without the full tree)
curl -H "X-Figma-Token: $TOKEN" "https://api.figma.com/v1/files/$FILE_KEY?depth=2"

# Get specific node details, incl. children (depth=1..3) and absoluteBoundingBox per child —
# use this to enumerate a COMPONENT_SET's variant children and their names/ids before exporting
curl -H "X-Figma-Token: $TOKEN" "https://api.figma.com/v1/files/$FILE_KEY/nodes?ids=$NODE_ID&depth=3"

# Export one or MANY nodes as images in a single call (comma-separate ids; batches, doesn't rate-limit per-id)
curl -H "X-Figma-Token: $TOKEN" "https://api.figma.com/v1/images/$FILE_KEY?ids=$ID1,$ID2,$ID3&format=png&scale=3"
# → {"images": {"$ID1": "https://figma-alpha-api.s3...png", ...}} — URLs expire, download immediately

# Get local variables (design tokens)
curl -H "X-Figma-Token: $TOKEN" https://api.figma.com/v1/files/$FILE_KEY/variables/local

# Get file components
curl -H "X-Figma-Token: $TOKEN" https://api.figma.com/v1/files/$FILE_KEY/components

# Get team libraries / design systems
curl -H "X-Figma-Token: $TOKEN" "https://api.figma.com/v1/teams/$TEAM_ID/styles"
```

### Building clean component-reference images for docs (variants/sizes/states grids)

When the task is "add Carbon/Storybook-style visual reference images to a design-system doc page" (a variant matrix, a size comparison row, a states row), **never** export one big screenshot of the whole `COMPONENT_SET` frame and then crop it by pixel percentages — the crop lands mid-row almost every time (component rows aren't equal height in Figma auto-layout), and if the exported region includes the parent Figma `SECTION` wrapper, its dashed accent-color border comes along uninvited and shows up in the final doc image.

**Reliable procedure instead:**
1. `GET /v1/files/{key}?depth=2` to find the page (CANVAS) matching the component's doc page name, then `GET /v1/files/{key}/nodes?ids={pageId}&depth=3` to list every `COMPONENT` child of the `COMPONENT_SET` with its full variant name (e.g. `"Icon=False, Variant=Default, Size=Default, State=Hover"`) and id.
2. Parse those variant-name strings (they're a comma-separated `Prop=Value` list) to pick exactly the ids you need for each grid — e.g. one id per (Variant × State) cell at a fixed Size, or one id per Size at a fixed Variant/State.
3. `GET /v1/images` with all the picked ids **in one comma-separated call** (`scale=3` for crisp docs) — each comes back as its own tightly-cropped PNG with no Section chrome.
4. Download each image, then assemble the grid programmatically (Python + Pillow): fixed cell width/height, center each button image in its cell, draw row/column text labels (variant names as row headers, state/size names as column headers) and thin `(230,230,230)` separator lines, save one final PNG. This gives full control over alignment and labeling that no crop-and-hope approach can match.
5. Verify the assembled PNG with `vision_analyze` before committing/pushing — ask it to confirm no cut-off cells and no stray borders.

**Pillow + unicode glyphs**: don't draw ✓/✕/★ or other symbol characters directly with `ImageDraw.text()` using a plain system font (e.g. `segoeui.ttf`) — many Windows UI fonts don't have those glyphs and render an empty box/tofu instead, which is easy to miss until a user points it out on the rendered page. Draw check/cross marks as actual geometry instead (`draw.line()` for a checkmark polyline or an X, `draw.ellipse()` for a badge circle behind it) — this renders identically everywhere and needs no font/glyph guessing.

This produces documentation images indistinguishable in cleanliness from Carbon/Material's own reference grids, sourced from the real file instead of hand-drawn mockups.

### Anatomy / Layout diagrams: prefer a Figma "Specs" plugin over hand-drawn callouts

For a Carbon-style **Anatomy diagram** (numbered circles pointing at Icon/Label/Container) or a **Layout & spacing diagram** (padding/gap values annotated on the component), don't hand-draw callout lines with Pillow by reading `absoluteBoundingBox` coordinates and guessing scale — it's fiddly (off-by-one scale errors misalign the line endpoints) and the output looks visibly amateur next to Figma-native output. Instead:

1. Ask the user to run a Figma "Specs"-style annotation plugin (e.g. search Community for "Specs Classic" or similar) on the target component in their own Figma session — the user does this manually in the Figma UI, you cannot trigger a plugin via the REST API.
2. The plugin drops a new `Specs` FRAME into the same page, containing labeled sub-frames — typically `Anatomy`, `Properties`, `Layout and spacing` — each already laid out with numbered circle callouts, dependency notes, and exact padding/gap/typography values pulled live from the component.
3. Re-fetch the page: `GET /v1/files/{key}/nodes?ids={pageId}&depth=2` to find the new `Specs` frame id, then `depth=3` on that frame's id to list its named children (`Anatomy`, `Layout and spacing`, etc.) and grab just the sub-frame ids you want — skip `Properties` if it's a giant multi-thousand-px listing of every variant (not useful as a single doc image).
4. Export those specific sub-frame ids via `/v1/images` (scale=3), download, and use directly — no compositing needed, they're already publication-ready.
5. This can produce a merge conflict when pushed: GitBook's Git Sync sometimes reacts to a large asset/path change by pushing its own restructuring commit back to the repo before you can push yours. See the `gitbook-git-sync` skill's force-push pitfall if that happens.

Reserve the manual Pillow-compositing approach (previous section) for grids Figma has no built-in annotation for — variant×state matrices, size comparisons, Do's-and-Don'ts pairs — where you're composing multiple *separate* component instances into one custom layout, not annotating a single one.

### When to use direct API vs MCP

| Situation | Recommended |
|-----------|-------------|
| Interactive design queries ("what's in this frame?") | MCP (Claude Code) |
| Design file analysis via Hermes chat | Direct API (Hermes) |
| Code generation from designs | MCP (official or community) |
| Quick token/variable lookup | Direct API |
| User is a non-coding designer | Direct API via Hermes OR official MCP via plugin |

## Claude Code Skills from Marketplace (skills.sh)

Ngoài MCP servers, có thể cài Figma skills trực tiếp từ skills.sh marketplace:

```bash
cd ~/Desktop && npx -y skills add figma/mcp-server-guide@figma-design-to-code -y -g
cd ~/Desktop && npx -y skills add figma/mcp-server-guide@figma-generate-design -y -g
cd ~/Desktop && npx -y skills add figma/mcp-server-guide@figma-generate-library -y -g
cd ~/Desktop && npx -y skills add figma/mcp-server-guide@figma-code-connect -y -g
cd ~/Desktop && npx -y skills add figma/mcp-server-guide@figma-use -y -g
```

Các skill này được symlink vào `~/.claude/skills/` và `~/.agents/skills/` (Hermes). "✗ PromptScript does not support global skill installation" là benign warning — verify bằng `ls ~/.claude/skills/`.

## Design-to-Code Workflow (Designer → Developer)

When a designer asks to create a page from a design system:

1. **Read the Design System file** to discover available components (buttons, tables, inputs, cards, avatars, badges, tags, pagination, checkboxes, dropdowns, nav, icons)
2. **Read variables/tokens** (colors, spacing, typography)
3. **Read the target file** to understand existing structure
4. **Plan the page layout** — header, main content areas, footer
5. **Use `use_figma` tool** to create the page with proper components from the design system
6. **Verify** — open the file in Figma to check the result

The `use_figma` tool (MCP) can create, edit, generate, or sync any design in Figma including UIs, screens, mockups, components, frames, variables, styles, text, images, layouts, and design systems. It uses the Figma Plugin API under the hood.

### Design System Pipeline (Token → Component → Page)

When the user asks to **build a design system** (design tokens, shadcn/ui-style component libraries, or porting tokens between frameworks), follow this three-layer pipeline. Full detail lives in `references/ds-pipeline/` (see References section below).

### The Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    DESIGN SYSTEM PIPELINE                    │
├──────────────┬──────────────────┬───────────────────────────┤
│  LAYER 1     │   LAYER 2        │   LAYER 3                 │
│  TOKEN FIRST │   COMPONENTS     │   PAGE                     │
│  token.json  │   Button/Input   │   Use Case Pages          │
│  CSS vars    │   Card/Form      │   Button Showcase         │
│  Figma Vars  │   Figma↔Code map │   Form Elements           │
├──────────────┴──────────────────┴───────────────────────────┤
│              claude.md guardrails at each layer              │
└─────────────────────────────────────────────────────────────┘
```

1. **Layer 1 — Token First:** Define design tokens FIRST (DTCG `token.json` + CSS variables). Colors from a Radix Colors 12-step custom palette derived from the brand hex (steps 1-2 backgrounds, 3-5 interactive, 6-7 borders, 8-10 solid with step 9 = brand, 11-12 text). Typography: Inter body + JetBrains Mono code. Spacing 4px grid.
2. **Layer 2 — Components:** Map Figma components ↔ code components (e.g., spartan.ng for Angular). Each component: variants (default/hover/focus/disabled), sizes (sm/default/lg), light+dark mode. Use Auto Layout + Figma Variables for all tokens.
3. **Layer 3 — Page:** Each component gets ≥1 use case demo page (Header → Content → Footer, Auto Layout, responsive).

Each layer needs a `CLAUDE.md` guardrail: Layer 1 "ONLY USE PREDEFINED TOKEN VALUES, NO CREATE"; Layer 2 "NEVER create components outside defined list, FigmaID ↔ code mapping required"; Layer 3 "Each component needs ≥1 use case page, never use components outside Layer 2's list."

### shadcn/ui → Other Frameworks

shadcn/ui is React-based. The Angular equivalent is **spartan.ng** (https://spartan.ng). Naming convention:

```
Figma: f2/[Component]/[Variant]/[State]
Code:  <ui-component> [variant] [size]
Example: Figma f2/Button/Primary/Default → <ui-button variant="primary"> → @spartan-ng/ui-button-helm
```

### Claude Code Prompt Pattern

When building the DS in Figma via Claude Code + Figma MCP, write a copy-paste prompt containing: source + target Figma file URLs, brand hex + Radix Colors instructions, prioritized component list, phase order (Pages → Variables → Components → Use Cases), and Figma rules (Auto Layout, Variables binding, variants, light+dark).

### Design System Pitfalls

- **Figma MCP rate limit hit** → move file to a Full-seat team (file URL stays the same)
- **PAT missing variable scopes** → regenerate with `file_variables:read` + `file_variables:write`
- **Source file "not exportable"** → may be a Community copy; duplicate to Drafts
- **View seat on Professional plan has limited MCP calls** — both read and write fail once limit reached. Detection: "reached Figma MCP tool call limit for View seat"; `whoami` shows team seat types. Fixes in priority order: move files to Full-seat team (free, immediate), upgrade seat View → Editor, or wait for reset
- **REST API is read-only for writes** → must use Claude Code + Figma MCP plugin for creating pages/frames/components

## Gen AI vs AI Agent comparison (from designer presentation)

| Aspect | Gen AI (e.g. Figma Make) | AI Agent + Figma MCP ✅ |
|--------|--------------------------|------------------------|
| **Input** | Image/visual reference | Direct data source from Figma |
| **Mechanism** | Visual approximation | Reads layer tree, component structure, variant properties, naming conventions, real token values |
| **Result** | Almost correct but inaccurate — wrong components, wrong variants, sometimes creates things not in the design system | Reasoning based on real data, not visual approximation |
| **Trade-off** | Easy setup | Needs Claude Pro + Figma Pro, more complex setup, data risk with NDA projects |

## References

- `references/figma-dev-plugin-tokens.md` — Inject color tokens via local Figma Dev Plugin (no CLI/API needed)
- `references/figma-mcp-config.md` — MCP server config examples (official + community)
- `references/figma-mcp-permissions.md` — Seat types, rate limits, and OAuth vs PAT
- `references/ds-pipeline/figma-mcp-guide.md` — Full Figma MCP setup, auth, REST API endpoints
- `references/ds-pipeline/radix-colors-guide.md` — How Radix Colors 12-step scales work
- `references/ds-pipeline/radix-colors-palette.md` — Generated palette for brand hex colors
- `references/ds-pipeline/shadcn-ui-component-list.md` — All 44+ shadcn/ui components with Figma-to-code mappings
- `templates/ds-pipeline/token.json` — DTCG format token template
- [Figma MCP Server Guide](https://github.com/figma/mcp-server-guide) — Official Figma setup docs
- [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) — Community MCP server (15k+ ⭐)
- [Figma REST API Docs](https://www.figma.com/developers/api) — For direct API fallback