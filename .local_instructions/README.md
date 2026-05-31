# .local_instructions

Local-only Docker assets for running OCP on Proxmox LXC 100 alongside the openclaw stack.

These files live in this folder so they never collide with upstream changes when we `git pull upstream main`.

## Files

- `Dockerfile` — minimal Node 24 image with Claude Code CLI + OCP source baked in
- `compose.yaml` — Docker Compose stack: port 3456, three volumes for persistent auth/state, attached to `openclaw-network` so openclaw can reach OCP at `http://ocp:3456`
- `README.md` (this file)

## First-time install

On Proxmox host:

```bash
# Clone fork onto LXC 100
ssh proxmox1 'pct exec 100 -- git clone https://github.com/jwhite/ocp.git /opt/ocp'

# Build the image
ssh proxmox1 'pct exec 100 -- bash -c "cd /opt/ocp/.local_instructions && docker compose build"'
```

## Initial Claude auth (interactive — one-time)

The Claude CLI's `auth login` is a device-code OAuth flow. Run it interactively, paste the URL into a browser, sign into your Anthropic account, paste the code back.

```bash
ssh -t proxmox1 'pct exec 100 -- docker run --rm -it \
  -v ocp_ocp-claude-home:/home/ocp/.anthropic \
  -v ocp_ocp-claude-config:/home/ocp/.claude \
  --user ocp \
  10.0.0.50:5077/ocp:latest \
  claude auth login'
```

(Volume names use the `<project>_<volume>` form Docker Compose creates.)

## Start the proxy

```bash
ssh proxmox1 'pct exec 100 -- bash -c "cd /opt/ocp/.local_instructions && docker compose up -d"'
```

Verify:
```bash
curl http://10.0.0.12:3456/v1/models
```

## Pointing openclaw at OCP

In openclaw config, add an OpenAI-compat provider pointing at `http://ocp:3456/v1` (since both containers share `openclaw-network`).

## Staying in sync with upstream

```bash
cd c:/dev/ocp
git fetch upstream
git merge upstream/main
git push origin main
```

If upstream renames `server.mjs` or changes the bind env var name, update `Dockerfile` and `compose.yaml` here. Everything else stays drop-in.

## Updating OCP

```bash
ssh proxmox1 'pct exec 100 -- bash -c "cd /opt/ocp && git pull && cd .local_instructions && docker compose build && docker compose up -d"'
```
