# Claude Desktop ↔ n8n MCP Connection Fix

## Root Cause
`nvm` sets the Node PATH per-shell session. Claude Desktop launches as a
system process and does not inherit the nvm shell PATH, so it cannot find
`node` when it tries to start the MCP server.

## Fix: Use the Absolute Path to node.exe

### Step 1 — Regenerate the n8n API key
The old key was exposed in chat. Go to:
`http://localhost:5678` → Settings → API → Revoke old key → Create new key

### Step 2 — Find your exact Node path (run in PowerShell)
```powershell
nvm use 22
where.exe node
```
Output will be something like:
`C:\Users\rober\AppData\Roaming\nvm\v22.22.2\node.exe`

### Step 3 — Update claude_desktop_config.json
File location: `%APPDATA%\Claude\claude_desktop_config.json`

Use forward slashes in JSON (backslashes require escaping):
```json
{
  "mcpServers": {
    "n8n": {
      "command": "C:/Users/rober/AppData/Roaming/nvm/v22.22.2/node.exe",
      "args": [
        "C:/Users/rober/n8n-mcp/dist/mcp/index.js"
      ],
      "env": {
        "N8N_API_URL": "http://localhost:5678/api/v1",
        "N8N_API_KEY": "YOUR_NEW_KEY_HERE"
      }
    }
  }
}
```

Replace `v22.22.2` with whatever `where.exe node` returned.

### Step 4 — Fully quit and relaunch Claude Desktop
Right-click the system tray icon → Quit (not just close the window).
Then reopen.

### Step 5 — Verify MCP log was created
```powershell
dir "$env:LOCALAPPDATA\AnthropicClaude\logs\mcp*"
```
If a log file appears, the server launched. If it's empty or shows errors,
open the log file to read the exact failure message.

### Common follow-on errors after the path fix

| Log message | Cause | Fix |
|---|---|---|
| `Cannot find module '...index.js'` | Wrong path in `args` | Verify with `dir C:\Users\rober\n8n-mcp\dist\mcp\index.js` |
| `ECONNREFUSED 5678` | n8n not running | Start n8n: open PowerShell, `nvm use 22`, `n8n start` |
| `401 Unauthorized` | Wrong/old API key | Regenerate key in n8n UI, update config |
| No log file created at all | Still a PATH issue | Double-check the full path to node.exe with no typos |

---

## Alternative: npx approach (avoids the PATH problem entirely)

Instead of calling `node` directly, use `npx` with the full npx path:
```json
{
  "mcpServers": {
    "n8n": {
      "command": "C:/Users/rober/AppData/Roaming/nvm/v22.22.2/npx.cmd",
      "args": ["n8n-mcp"],
      "env": {
        "N8N_API_URL": "http://localhost:5678/api/v1",
        "N8N_API_KEY": "YOUR_NEW_KEY_HERE"
      }
    }
  }
}
```
Find the npx path: `where.exe npx` (after `nvm use 22`).
