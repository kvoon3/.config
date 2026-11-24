---
name: screen-relay
description: Control the user's Windows PC (SSH alias `work` / vois-kvoon) desktop remotely via screen-relay — take screenshots and send clicks, keys, and text. Trigger on "连 Windows", "帮我连上那台 Windows", any request to see, screenshot, or operate the Windows GUI desktop, or to run GUI apps there. Also covers restoring the SSH tunnel and the remote session.
---

# screen-relay — remote-control the Windows desktop

The Windows machine runs a screen-relay session (windows backend, Desktop
Duplication) that mirrors its **real signed-in desktop**. The Mac reaches it
through an SSH tunnel; a pi agent drives it with the `screen-relay` CLI.

## Connect (the routine)

Run these checks in order; each prints the fix if it fails.

```sh
# 1. Tunnel (long-running; keep it alive for the whole session)
nc -z -G 2 127.0.0.1 8081 2>/dev/null || { nohup ssh -N -L 8081:127.0.0.1:8081 \
  -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 work \
  > /tmp/win-relay-tunnel.log 2>&1 & echo $! > /tmp/win-relay-tunnel.pid; }

# 2. Remote session alive? (`status` works over SSH; `up` does NOT)
ssh work "screen-relay status"

# 3. Local control check
screen-relay status --url http://127.0.0.1:8081 --token-file ~/win-relay.token
```

- If step 2 says not running: `screen-relay up -d --port 8081` must be run **in
  the signed-in desktop session on the PC** (SSH gives `No display is attached`).
  A helper agent on that machine can run it; or wait until someone is at the PC.
- Every `up` rotates the token. Refresh the local copy with:
  `ssh work "Get-Content C:\Users\a1176\.local\state\screen-relay\default\token"`
  then `printf '%s' '<token>' > ~/win-relay.token && chmod 600 ~/win-relay.token`.

## Control loop

Full workflow: `screen-relay skills get core` (ships with the CLI). Short form —
screenshot, decide, act, screenshot again to verify:

```sh
SR="--url http://127.0.0.1:8081 --token-file $HOME/win-relay.token"
screen-relay screenshot /tmp/win.png $SR      # then Read the PNG
screen-relay click 0.5 0.5 $SR                # fractional coordinates
screen-relay type "echo hi" $SR
screen-relay key ctrl+l $SR                   # combos: alt+Tab, Enter, win+d
screen-relay run -- notepad.exe $SR           # start a GUI app on the desktop
```

## Rules

- **One controller**: while the user's browser viewer has taken control, CLI
  input returns `busy` (HTTP 409) — never retry in a loop; tell the user and
  wait. Screenshots/status always work, even when busy.
- The user may say "我来" (they take over in the viewer) / "你来" (CLI is free
  again). Viewer link: `http://127.0.0.1:8081/#token=<token>`.
- The desktop is the user's real, signed-in session on their work PC: prefer
  the least destructive action, and confirm before closing windows or quitting
  apps.
