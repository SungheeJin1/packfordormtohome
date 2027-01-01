# 기숙사 짐싸기 — notes for Claude

Korean packing-list game: write a checklist, then type packed items to drop 3D models into a suitcase. The user talks in Korean; answer in Korean.

## Files
- `index.html` — the whole app (HTML + CSS + JS, three.js r128). No build step.
- `sw.js` — service worker for offline use. `CACHE` name must match `APP_VERSION` in `index.html`.
- `vendor/` (three.js + OrbitControls, RoundedBoxGeometry, RoomEnvironment), `fonts/jua/` (Jua font), `icons/`, `manifest.webmanifest`.

## Where it lives
- Live app (GitHub Pages, deployed from branch `claude/pack-bag-3d-game`): https://sungheejin1.github.io/packfordormtohome/
- Same app as a claude.ai artifact: https://claude.ai/artifact/D1RoC8LskPkijLjReHHniQ (the user often sends requests as comments on it).

## Every change
1. Bump `APP_VERSION` in `index.html` and `CACHE` (`pack-dorm-home-vN`) in `sw.js` to the same N. The installed home-screen app shows an update bar when they differ from the live page.
2. Commit, then push to both: `git push origin main` and `git push origin main:claude/pack-bag-3d-game` (Pages builds from the branch).
3. Republish the artifact: copy the page with the `<title>`…`</head>` and `<body>` contents only, swap `vendor/*.js` back to CDN URLs (cdnjs three r128, jsdelivr three@0.128.0 examples/js), swap `fonts/jua/jua.css` for the Google Fonts Jua link, drop the manifest/icon links, and set `const ONLINE_HOST = false;` (no service worker there). Publish to the URL above.
4. If the request came from an artifact comment, reply in Korean and resolve the thread.

## Data (localStorage, per device)
- Lists per tab: `pack-dorm-home-v1` (기숙사 → 집), `pack-home-dorm-v1` (집 → 기숙사), `pack-jinju-trip-v1` (진주 여행, default list `JINJU_SAMPLE`); last tab `pack-trip`.
- Typed-item history `pack-dorm-home-history-v1`; suggestions hidden with × `pack-hidden-suggest-v1`; completed-trip log `pack-trip-log-v1`.
- Default list `SAMPLE` and suggestions `SUGGEST` near the top of the script. Never rename storage keys (users would lose data).

## Testing
Playwright is installed globally (`$(npm root -g)/playwright`, Chromium at /opt/pw-browsers). Open `file:///…/index.html`; for WebGL launch with `--use-gl=swiftshader --enable-webgl --ignore-gpu-blocklist`. Test at 390px width and check `document.documentElement.scrollWidth` stays 390. Offline/service-worker tests need a local `python3 -m http.server`.
