---
name: hermes-deployment
description: Deploy Hermes Agent for remote/production access — Tailscale, HTTPS, reverse proxies, and persistent services.
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [Hermes, Deployment, Remote Access, Tailscale, HTTPS, Production, Security]
    related_skills: [hermes-agent, webhook-subscriptions]
---

# Hermes Deployment & Remote Access

This skill covers deploying Hermes Agent for secure remote access — exposing the dashboard and gateway to your devices while maintaining security. Use this when setting up Hermes on headless servers, Raspberry Pis, or any machine you want to access from elsewhere.

## Quick Start: Tailscale (Recommended)

For personal/team use, **Tailscale Serve** is the easiest secure setup:

- ✅ Automatic HTTPS (no cert management)
- ✅ Authentication required (only your Tailscale devices)
- ✅ No port forwarding or firewall changes
- ✅ Free for personal use

```bash
# 1. Start Tailscale daemon (background process - required before any tailscale commands work)
sudo ~/bin/tailscaled --tun=userspace-networking &
sleep 3  # Wait for daemon to initialize

# 2. Authenticate (run once - opens browser URL)
~/bin/tailscale up

# 3. Set yourself as operator (avoid sudo for future commands)
sudo ~/bin/tailscale set --operator=$USER

# 4. Start Hermes dashboard (localhost only - separate from gateway!)
hermes dashboard --port 9119 --host 127.0.0.1 --no-open

# 5. Expose via Tailscale Serve (automatic HTTPS + auth)
~/bin/tailscale serve --bg http://127.0.0.1:9119

# 6. Get your URL
~/bin/tailscale serve status
# Output: https://<hostname>.tailnet-name.ts.net/
```

**Access from anywhere:** Open the URL on any device with Tailscale active. Only authenticated tailnet members can access.

### Important Notes

- **Daemon must run first** - All `tailscale` commands fail with "connection refused" if `tailscaled` daemon isn't running
- **Dashboard ≠ Gateway** - The web dashboard (`hermes dashboard`) is separate from the messaging gateway (`hermes gateway`). You need to start the dashboard explicitly.
- **Use full paths** - On Raspberry Pi/headless setups, Tailscale binaries are often at `~/bin/tailscale` and `~/bin/tailscaled`, not in system PATH
- **Userspace networking** - `--tun=userspace-networking` works without root TUN device (ideal for Raspberry Pi)

---

## Device Naming

Tailscale auto-names devices, but you can set a cleaner hostname:

```bash
# Set hostname (use in tailscale up, not a separate rename command)
tailscale up --hostname hermes

# Reset serve to pick up new hostname
tailscale serve reset
tailscale serve --bg http://127.0.0.1:9119

# New URL: https://hermes.tailnet-name.ts.net/
```

**Note:** There is no `tailscale rename` command — hostname is set via `tailscale up --hostname`.

---

## Making Services Persistent

### Option 1: Systemd Services (Recommended for Production)

```bash
# Install Hermes gateway as system service
hermes gateway install
sudo hermes gateway install --system

# For dashboard, create a systemd service:
sudo tee /etc/systemd/system/hermes-dashboard.service > /dev/null <<'EOF'
[Unit]
Description=Hermes Agent Dashboard
After=network.target

[Service]
Type=simple
User=vishnubv944
WorkingDirectory=/home/vishnubv944
ExecStart=/home/vishnubv944/.hermes/hermes-agent/venv/bin/hermes dashboard --port 9119 --host 127.0.0.1 --no-open
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable hermes-dashboard
sudo systemctl start hermes-dashboard
```

### Option 2: User Services (No Root Required)

```bash
# Create user systemd directory
mkdir -p ~/.config/systemd/user

# Create service file
cat > ~/.config/systemd/user/hermes-dashboard.service <<'EOF'
[Unit]
Description=Hermes Agent Dashboard
After=network.target

[Service]
Type=simple
WorkingDirectory=%h
ExecStart=%h/.hermes/hermes-agent/venv/bin/hermes dashboard --port 9119 --host 127.0.0.1 --no-open
Restart=always

[Install]
WantedBy=default.target
EOF

# Enable and start
systemctl --user daemon-reload
systemctl --user enable hermes-dashboard
systemctl --user start hermes-dashboard

# Enable linger (survives logout)
sudo loginctl enable-linger $USER
```

### Option 3: Screen/Tmux (Development)

```bash
# Start dashboard in detached tmux session
tmux new-session -d -s hermes-dashboard 'hermes dashboard --port 9119 --host 127.0.0.1 --no-open'

# Reattach later
tmux attach -t hermes-dashboard
```

---

## Alternative: Cloudflare Tunnel

For public access with Cloudflare protection:

```bash
# Install cloudflared
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64
chmod +x cloudflared-linux-amd64
sudo mv cloudflared-linux-amd64 /usr/local/bin/cloudflared

# Authenticate (one time)
cloudflared login

# Create tunnel
cloudflared tunnel create hermes-dashboard

# Configure (creates config file)
cloudflared tunnel route dns hermes-dashboard dashboard.yourdomain.com

# Run tunnel
cloudflared tunnel run hermes-dashboard
```

**Note:** Requires Cloudflare account and domain. Free tier available.

---

## Alternative: Reverse Proxy (Nginx/Caddy)

For self-hosted HTTPS with custom domain:

### Caddy (Automatic HTTPS)

```bash
# Install Caddy
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy

# Configure /etc/caddy/Caddyfile
hermes.yourdomain.com {
    reverse_proxy localhost:9119
}

# Start
sudo systemctl enable caddy
sudo systemctl start caddy
```

### Nginx + Let's Encrypt

```bash
# Install
sudo apt install nginx certbot python3-certbot-nginx

# Configure /etc/nginx/sites-available/hermes
server {
    listen 80;
    server_name hermes.yourdomain.com;
    
    location / {
        proxy_pass http://127.0.0.1:9119;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# Enable and get cert
sudo ln -s /etc/nginx/sites-available/hermes /etc/nginx/sites-enabled/
sudo nginx -t
sudo certbot --nginx -d hermes.yourdomain.com
```

---

## Security Considerations

| Method | Authentication | Encryption | Network Exposure | Best For |
|--------|---------------|------------|------------------|----------|
| **Tailscale Serve** | Tailscale auth | HTTPS (auto) | Tailnet only | Personal/team use |
| **Cloudflare Tunnel** | Cloudflare Access (optional) | HTTPS | Public (behind CF) | Public access |
| **Reverse Proxy** | Your choice | HTTPS (Let's Encrypt) | Public | Self-hosted |
| **SSH Tunnel** | SSH keys | SSH encryption | None (per-session) | Temporary access |

### Tailscale-Specific Security

- **Tailnet Only:** By default, only authenticated Tailscale users can access
- **No Public Exposure:** No ports opened on your firewall
- **Encrypted:** All traffic encrypted via WireGuard
- **ACLs:** Can restrict access further via Tailscale admin console

```bash
# Check current serve config (verify tailnet-only)
tailscale serve status

# Should show: (tailnet only)
# If not, reset and reconfigure
tailscale serve reset
tailscale serve --bg http://127.0.0.1:9119
```

---

## Troubleshooting

### Dashboard Not Accessible

```bash
# 1. Verify dashboard is running
hermes dashboard --status
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:9119
# Should return 200

# 2. Verify Tailscale serve is active
tailscale serve status
# Should show your URL with proxy to 127.0.0.1:9119

# 3. Check Tailscale connection
tailscale status
# Your device should show as active

# 4. Reset serve if hostname changed
tailscale serve reset
tailscale serve --bg http://127.0.0.1:9119
```

### Tailscale Commands Require Sudo

```bash
# Set yourself as operator (run once)
sudo tailscale set --operator=$USER

# Future tailscale commands won't need sudo
tailscale serve --bg http://127.0.0.1:9119  # Works without sudo
```

### Hostname Not Updating

```bash
# Hostname is set via 'tailscale up', not 'rename'
tailscale up --hostname hermes

# Wait a few seconds, then verify
tailscale status | grep hermes

# Reset serve to pick up new hostname
tailscale serve reset
tailscale serve --bg http://127.0.0.1:9119
```

### Service Dies on Reboot

```bash
# For user services, enable linger
sudo loginctl enable-linger $USER

# Verify service is enabled
systemctl --user list-unit-files | grep hermes
# Should show "enabled"

# For system services
sudo systemctl enable hermes-dashboard
sudo systemctl status hermes-dashboard
```

### Phone/Remote Device Can't Connect

1. **Verify Tailscale is active** on the remote device
2. **Check device list:** `tailscale status` — remote device should appear
3. **Try IP directly:** `https://100.x.y.z/` (your Tailscale IP)
4. **Clear browser cache** or try incognito mode
5. **Toggle Tailscale OFF/ON** on remote device

---

## Reference: Common Commands

```bash
# Tailscale basics
tailscale up                    # Connect/authenticate
tailscale status                # Show all devices
tailscale ip                    # Show this device's Tailscale IP
tailscale set --operator=$USER  # Allow non-sudo tailscale commands

# Tailscale Serve
tailscale serve --bg http://127.0.0.1:9119  # Expose dashboard
tailscale serve status          # Show current config
tailscale serve reset           # Clear serve config

# Hermes services
hermes gateway run              # Start gateway (foreground)
hermes gateway install          # Install as user service
hermes dashboard --port 9119 --host 127.0.0.1 --no-open  # Start dashboard
hermes dashboard --status       # Check dashboard status
hermes dashboard --stop         # Stop dashboard

# Systemd (user services)
systemctl --user start hermes-dashboard
systemctl --user stop hermes-dashboard
systemctl --user status hermes-dashboard
systemctl --user enable hermes-dashboard
journalctl --user -u hermes-dashboard  # View logs
```

---

## When to Use This Skill

- Setting up Hermes on a headless server or Raspberry Pi
- Wanting to access Hermes dashboard from phone/tablet/other devices
- Deploying Hermes for team use with secure access
- Moving from local testing to production deployment
- Need HTTPS without managing certificates manually

---

## Related Skills

- `hermes-agent` — General Hermes configuration and usage
- `webhook-subscriptions` — Event-driven agent runs
- `github-auth` — Setting up GitHub authentication for code workflows
