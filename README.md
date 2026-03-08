# Excalidraw with Cloudflare Tunnel

Run [Excalidraw](https://github.com/excalidraw/excalidraw) in Docker and expose it at your domain via Cloudflare Tunnel (no port forwarding).

## 1. Run Excalidraw in Docker

From this directory:

```bash
# Clone the official repo (once)
git clone https://github.com/excalidraw/excalidraw.git excalidraw-src

# Build and start (port 3001 on host)
docker compose up -d --build
```

Check: open **http://localhost:3001** on this machine.

## 2. Expose via Cloudflare Tunnel

### Install cloudflared (once)

- **Linux**: [Cloudflare Tunnel releases](https://github.com/cloudflare/cloudflared/releases) — download `cloudflared-linux-amd64`, make executable, place on PATH.

### Create and route the tunnel

```bash
# Authenticate (opens browser; pick your domain)
cloudflared tunnel login

# Create tunnel named "excalidraw"
cloudflared tunnel create excalidraw

# Route a hostname (replace with your subdomain)
cloudflared tunnel route dns excalidraw draw.yourdomain.com
```

### Config file

Copy the example and edit with your tunnel ID and paths:

```bash
cp cloudflared-config.example.yml ~/.cloudflared/config.yml
```

Edit `~/.cloudflared/config.yml`:

- Set `tunnel` to the tunnel ID from `cloudflared tunnel create` (or use tunnel name `excalidraw` if your cloudflared supports it).
- Set `credentials-file` to the path of the `.json` file in `~/.cloudflared/` (e.g. `~/.cloudflared/<tunnel-id>.json`).
- Set `hostname` to your chosen subdomain (e.g. `draw.yourdomain.com`).

The example forwards that hostname to `http://localhost:3001` (Excalidraw container).

### Run the tunnel

```bash
cloudflared tunnel run excalidraw
```

Or with explicit config:

```bash
cloudflared tunnel --config ~/.cloudflared/config.yml run
```

To keep it running across reboots, run `cloudflared` as a **systemd user service** (or system service) using the same command.

## 3. Optional: Cloudflare Access

In Cloudflare Zero Trust, add an Access policy for the hostname so only you (or allowed emails/IdPs) can open it.

## Summary

| Step              | Action                                              |
|-------------------|-----------------------------------------------------|
| Excalidraw        | `docker compose up -d --build` in this directory     |
| Tunnel config     | `~/.cloudflared/config.yml` (see example in this dir) |
| Credentials       | Stay in `~/.cloudflared/*.json`; do not commit       |
