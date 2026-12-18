# F2Tech Design System — Session 2 Reference (2026-07-19)

## New Findings from Figma MCP Session

### Figma MCP View Seat Block
- designer@f2tech.asia has View seat on "F2" team → cannot write via MCP
- REST API showed `role: owner` on the target file, but MCP blocked writes
- User has Full seats on: Portfolio, MindX, Personal Project, MightyID, Untitled UI, Timetable
- **Solution:** Need to create file in Full-seat team or upgrade F2 team seat

### Background Claude Code Pattern
```python
# Start Claude Code in background with PTY
terminal(background=true, pty=true, 
         command="cd ~/project && claude 'create figma design system...'")

# Answer permission prompts
process(submit="2")  # "Yes, trust this folder"
process(submit="2")  # "Yes, don't ask again for get_metadata"
process(submit="2")  # "Yes, don't ask again for whoami"
```

### --allowedTools Pre-approval
```bash
claude -p "prompt" --allowedTools "mcp__claude_ai_Figma__get_metadata,mcp__claude_ai_Figma__whoami"
```

### New Figma File Keys
- Target: `fR4UU2pRvWVpEiz6fRi616` — F2 Design System Test AI (currently empty, View seat blocked)
- Source: `PvlUMA5V8lFZSCHHHoCUbX` — Shadcn/ui (2026 Slot) Test AI (99 pages, readable via designer@f2tech.asia)

### Claude Code Version
- v2.1.206 installed at `~/AppData/Roaming/npm/claude`
- Plugin: figma@claude-plugins-official v2.2.68, OAuth authenticated
- Team plan: Standard seat, Sonnet 4.6

### User Preferences (from this session)
- Language: Vietnamese (Tiếng Việt) for all communication
- Proactive: "sao bạn lại dừng rồi" — user wants AI to keep working, not stop to ask
- Figma-first: prioritize design system on Figma over code/docs
- Minimal questions: decide what you can, only ask for permission/input when truly blocked