---
name: bushmaster-ops
description: Native Ubuntu 26.04 LTS runbook for bushmaster (SUDO_NOPASSWD=NO, HTTPS-only APT, Wayland wl-clipboard, ~/.local/bin lam/atplt, T7 DATA_BASE, PM2 ports, Gemma 4 E2B, Architit SSH).
---

# Bushmaster Native Linux Operations
- OS/HW: Lenovo IdeaPad 300-15ISK (8 GiB RAM, 128 GB ext4), Ubuntu 26.04.1 LTS, GNOME 50 Wayland.
- Constraints: SUDO_NOPASSWD=NO (install CLIs to ~/.local/bin), TCP/80 blocked (use HTTPS), never hardcode /root/ (use /home/architit/).
- Storage: ~/projects/ (PROJECTS_MANIFEST.md), T7 /run/media/architit/DATA_BASE; always prune .git, .tmp.driveupload, node_modules, .venv* in find.
- PM2/Ports: 3000 core-gateway, 4000 litellm-gateway, 4001 litert-bridge (gemma4-e2b, max_tokens >= 256), 4002 mesh-ram-orchestrator (/health), 4005 atplt-remote-proxy (CF-Connecting-IP: 1.1.1.1 -> 401), 7681/17681 ttyd, 3389 GNOME RDP. Port 4006 is retired Windows backend.
- Tools: ~/.local/bin/{agy,cloudflared,gh,tmux,ttyd,lam,atplt}. GitHub gh active account: Architit (SSH ed25519).
- Hygiene: Never print or commit master_key, tokens, passwords, or OAuth URLs.
