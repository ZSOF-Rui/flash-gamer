---
name: flash-4399-compat
description: Diagnose and improve 4399 Flash game compatibility in Flash Gamer (Electron + Ruffle). Use when a 4399/7k7k Flash game fails to load, stalls at 加载出错, or online save/login data exchange fails. Covers repro harness, CORS rules, inspector pitfalls, and Ruffle AVM2 limits.
---

# Flash Gamer × 4399 兼容排查

Project: `F:\Program\4399` (Electron main `src/main.js`, local server `src/lib/server.js`,
inspector `src/lib/inspector.js`, player `src/renderer/player.html`, webview injection in
`main.js buildBrowserInjection`). Ruffle = `@ruffle-rs/ruffle` nightly WASM.

## Two play paths — pick the right one first
- **Offline / single-SWF games** → library path: `inspectPage` downloads the SWF, plays at
  `http://localhost:<port>/play/:id`. Good for AVM1/AVM2 self-contained games.
- **Online games (login / save / server data)** → **网页浏览 webview path**. The game needs the
  real 4399 page origin, `document.domain`, login SDK and cookies. The library path cannot
  reproduce these. Always test online games via the webview, not by downloading the SWF.

## Repro harness (no UI clicking needed)
Run from repo root; use a throwaway data dir; never kill a running installed app
(`D:\Flash Gamer\Flash Gamer.exe`) — dev uses the same single-instance lock, so ensure it is closed.
```
AP_DATA_DIR=F:/Program/4399/.tmp-compat/data AP_SMOKE=full \
  AP_SMOKE_URL="<game page>" AP_SMOKE_WAIT=12000 AP_UPDATE_DISABLE=1 npx electron .
# webview (online games):
AP_DATA_DIR=... AP_SMOKE=full AP_SMOKE_BROWSER_FLASH=1 \
  AP_SMOKE_BROWSER_FLASH_URL="<page>" AP_SMOKE_FLASH_WAIT=28000 AP_UPDATE_DISABLE=1 npx electron .
# click a Flash-rendered button inside a cross-origin iframe (fraction of iframe rect):
... AP_SMOKE_FLASH_CLICK=1 AP_SMOKE_FLASH_CDP=1 AP_SMOKE_FLASH_CLICK_IFRAME="0.5,0.73"
```
Results: `<AP_DATA_DIR>/smoke.json` (guest console in `flashConsole`, geometry, meta) and
`smoke-*.png` screenshots. Read the screenshots — they are the ground truth for "did it render".
Domestic 4399 is reachable **without** the 7890 proxy; GitHub/foreign needs `-x http://127.0.0.1:7890`.

## Known root causes & fixes (verified 2026-11-08)
1. **Duplicate CORS header (the big one).** `main.js onHeadersReceived` used to add
   `Access-Control-Allow-Origin: *` unconditionally. 4399 online APIs (`save.api.4399.com`,
   `stat.api`) already return their own `ACAO: <origin>` + `Allow-Credentials: true`; appending `*`
   yields `"<origin>, *"` which browsers reject → game stalls at 加载出错.
   **Fix:** skip injection when upstream already has ACAO; only add permissive CORS when absent.
   Same rule in `server.js handleProxy` via `upstreamCors()` (preserve upstream ACAO/credentials,
   cache them in `.meta.json` as `cors`). Symptom signature in console:
   `The 'Access-Control-Allow-Origin' header contains multiple values`.
2. **Inspector grabs the Flash probe.** Pages embed a 1×1 `objtest.swf` before the real game
   embed; reading only `document.querySelector('embed')` returns the probe. **Fix:** collect all
   embeds/object-movies, skip `/objtest|checkflash|flashdetect/`, push every good candidate.
3. **localhost hostname gate.** 4399 shells read `location.hostname` via ExternalInterface and
   skip `start_remote()` only on `localhost`; the local player therefore must stay on `localhost`
   (see server.js comment). Online games that need remote services run in the webview (real host),
   not the localhost player.
4. **stat.api is intentionally blocklisted** (`blocklist.js`). `stat.api.4399.com` fetch errors in
   console are expected and harmless — do not "fix" them.

## Ruffle AVM2 limits (NOT shell-fixable)
Heavy modular MMOs (造梦西游 online, `v4790.swf` in an `sda.4399.com` iframe) load module SWFs into
child ApplicationDomains. Ruffle 0.8 nightly throws `#1065 Variable mainPanel is not defined`
(`ApplicationDomain.getDefinition`) and `#1009` in module mediators; some module SWFs fail with
Stream Error #2032. After the CORS fix these games render the title screen and sync platform time
but cannot fully enter gameplay. This is a Ruffle VM limitation — report honestly, don't chase it
in the Electron shell. Upgrading Ruffle nightly is the only lever.

## Verification checklist
- [ ] Screenshot shows the game's own title/login screen (not a blank or 加载出错).
- [ ] Console shows platform time sync (`平台时间…平台时间戳`) for online games.
- [ ] No `multiple values` CORS error.
- [ ] Offline regression (e.g. `40779_3.htm`) still resolves the real SWF and plays.
- Never print the 4399 test password in logs/output.
