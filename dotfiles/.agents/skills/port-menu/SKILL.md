---
name: port-menu
description: Port Menu (~/i/port-menu-web) is the permanent H5 debug relay on port 5173 that VoisChat debug builds open through their 调试 → web debug entry; its Open :<port> links forward the native entry params (cbts, token, page params) to any running dev/preview server, so a phone can reach any worktree. Use when a device debug entry shows 网页无法打开 at :5173, when connecting a physical device to a worktree DevServer, or whenever Port Menu needs a health check or restart.
---

# Port Menu relay

`~/i/port-menu-web` serves port 5173 permanently as the debug relay. Debug builds on every
platform open their H5 debug entry there, and each live dev/preview server gets an
`Open :<port>` link that forwards the entry params (cbts, token, page params) to that server,
so one phone can reach any worktree. Never kill it and never serve anything else on 5173.

## Health check

```sh
curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5173/   # expect 200
lsof -nP -iTCP:5173 -sTCP:LISTEN                                       # expect the vite process
```

Symptom of a dead relay: the app's WebView shows the error page titled 网页无法打开 for
`http://<mac-ip>:5173/`.

## Restart

```sh
cd ~/i/port-menu-web && nohup node_modules/.bin/vite > /tmp/port-menu.log 2>&1 &
```

`nohup` keeps it alive after the agent session ends. Check with the health curl, then reload
the phone's WebView page (`location.reload()` over CDP) — the error page does not recover on
its own.

## Driving a device through it

1. In the app: 个人 → 调试 → web debug. This opens Port Menu on the phone with a fresh native
   session; entry params (including a fresh access token) ride on every `Open :<port>` link.
2. Never screenshot or `uiautomator dump` the Port Menu page — its landing view renders the
   incoming params, including the access token, in plain text.
3. Click the link over CDP instead: enumerate first with
   `[...document.querySelectorAll("a")].map(a => a.protocol + "//" + a.host + a.pathname)`
   (origin+path only, never raw `href` — it can carry the token), then
   `document.querySelector("a[href*=':3022']").click()` for the target port.
4. Resume screenshots only after the relay lands on the worktree server.

## Session-account behavior

The relay's live-server probe connects to every DevServer seconds after it starts, and the
first authenticating client of a session mints that session's account. A probe that dies early
(cold server, lazy-chunk race) leaves the session unminted; the next authenticating page wins.
Entry tokens come from the native shell, so a page that loaded before a token expiry keeps
showing 会话已过期 across reloads — the fix is the app entry walk above, not a page reload.
