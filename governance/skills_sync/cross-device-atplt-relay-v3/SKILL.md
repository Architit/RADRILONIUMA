---
name: cross-device-atplt-relay-v3
description: Single-block ATPLT v3 cross-device relay for native Linux/Wayland (wl-copy) and WSL2 (Set-Clipboard) with secret redaction and zero placeholders.
---

# Cross-Device ATPLT Relay v3
- One self-contained command block per turn, zero placeholders, no follow-up chips before real output returns.
- Native Linux: bash + wl-copy (fallback /tmp/atplt_out.txt), never /mnt/c/powershell.exe.
- WSL2: /mnt/c/Users/Public/atplt_out.txt + Set-Clipboard + echo "🟢 $(date +%H:%M:%S)".
- Redact sk-, gho_, ghp_, Bearer, master_key, api_key, password, token before printing/clipboard; cap <= 120 lines.
- Check/remove dangling symlinks before writing to ~/.local/bin/. No shutdown/diskpart, raw SQLite WAL cp, git add -A, or force-push.
