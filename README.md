# Token Pet

Token Pet is a compact Tauri desktop widget for cc-switch usage stats. It stays
on top, hides to the tray, remembers its position, and shows today's token usage
with a small mascot UI.

## Run

```powershell
npm install
npm run dev
```

## Build

Use a clean Cargo home if your global Cargo registry points to an unavailable
mirror:

```powershell
npm run build
```

The portable executable is produced at:

```text
src-tauri\target\release\Token Pet.exe
```

The release exe uses the system WebView2 runtime and is much smaller than the
Electron build. On current Windows 10/11 systems, WebView2 is usually already
installed.

## Data Sources

Token Pet supports three sources (switch from the tray or right-click menu):

### Local Codex/Claude

Reads local session JSONL logs:

```text
%USERPROFILE%\.codex\sessions\
%USERPROFILE%\.claude\projects\
```

### cc-switch

Reads the current user's cc-switch database:

```text
%USERPROFILE%\.cc-switch\cc-switch.db
```

You can override it with:

```powershell
$env:CC_SWITCH_DB = "D:\path\to\cc-switch.db"
```

### Grok Build

Reads Grok Build session update logs and estimates usage per model inference
stream (`streamStartMs`): each stream contributes `max(totalTokens)` for that
call (agent loops re-send context, so this is closer to real consumption than
prompt-level growth). Not official billing.

```text
%USERPROFILE%\.grok\sessions\**\updates.jsonl
```

You can override the Grok home directory with:

```powershell
$env:GROK_HOME = "D:\path\to\.grok"
```
