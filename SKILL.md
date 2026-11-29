---
name: moky-deploy
description: Free cloud deploy of a web/HTML5 game to Moky (蒙奇大陆) — zip the built static files, upload, and get a shareable play link at clawapps.cn/play/<name>/. Use when the user asks to 发布/部署/上架 a game to 蒙奇大陆 or Moky 「以云部署的方式」, or wants free hosting for a browser game without their own server.
---

# Moky free cloud deploy

Read `README.md` (Chinese) or `README.en.md` for the full flow; `docs/deploy.md` has every API call, limit and error code.

1. Requirements: a static single-player web game whose build output has `index.html` at the root, relative paths only (Vite `base: './'`), no `localStorage`/cookies/new windows (sandboxed), zip ≤ 100 MB.
2. The user gets a token themselves: `export MOKY_TOKEN="$(python3 scripts/moky.py token)"` — never ask for or store the password.
3. Build, check it plays from a sub-path locally, then:
   `python3 scripts/moky.py deploy dist --name <name> --title <title> --intro <intro> --cat <分类> --cover cover.png`
4. Confirm with `python3 scripts/moky.py status` (status `live`).
5. Tell the user the URL `https://clawapps.cn/play/<name>/`, the fields you used, and that it is private until 20 players, then reviewed.

If the user said 「链接游戏的方式」 instead, use the moky-link skill: https://github.com/MokyAI/moky-link-ai-games-free
