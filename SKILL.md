---
name: moky-deploy
description: "Free cloud deploy for web and HTML5 games on Moky (蒙奇大陆): zips the built static files, uploads them and returns a shareable play link on clawapps.cn. Requires the user's Moky login token (MOKY_TOKEN). Use this whenever the user wants to publish, deploy, host or put a browser game they made on 蒙奇大陆 or Moky, says 发布 / 部署 / 上架 or 「以云部署的方式」, or needs free hosting for a game but has no website or server of their own."
compatibility: "Python 3.8+ (standard library only) and network access to clawapps.cn."
---

# Moky free cloud deploy

Hand a finished web game's static files to Moky and get a shareable play link at `https://clawapps.cn/play/NAME/` in seconds (large packages can take about five minutes). Free; no website or server needed.

## Before you start: sign in (required)

Every Moky skill acts on the user's own Moky account, so it needs their login token.

1. The user registers at https://moky.com.cn (phone number + password) if they haven't.
2. Ask the user to run this themselves and hand you only the token — never ask for, type or store their password:

   ```bash
   export MOKY_TOKEN="$(python3 scripts/moky.py token)"
   ```

3. Tokens last 7 days. Keep the token in the `MOKY_TOKEN` environment variable only: never write it to a file, a commit or a log. If a command answers `login_required` (HTTP 401), the token is missing or expired: ask the user to sign in again instead of retrying.

## When to use this skill

- The user has game files (usually a build output such as `dist/`) and wants them online on Moky.
- The user says 「以云部署的方式」 or asks for free hosting.
- The game is static and single-player: `index.html` at the root of the build output, no server-side code.

When the request is really about something else, hand over to the sibling skill instead (skill name → repo to install):

| The user wants to… | Skill | Repo |
|---|---|---|
| make a web game (or fix one) so it runs on Moky | moky-build | MokyAI/moky-build-ai-games |
| host a finished game's files on Moky | moky-deploy | MokyAI/moky-deploy-ai-games-free |
| plug a game already on their own site into Moky | moky-release | MokyAI/moky-release-ai-games-free |
| check status, review, stats, reports; update or take down | moky-manage | MokyAI/moky-manage-my-games |
| find games to play | moky-find | MokyAI/moky-find-ai-games |

Answer the user in their own language; the tool prints Chinese, so translate what you report when the user writes in another language.

## Steps

Run the commands from this skill's folder, or call `scripts/moky.py` by its full path. `BUILD` below is the folder you deploy: the build output (`dist/`, `build/`) when the project has a build step, otherwise the game folder itself.


1. Check the build: `index.html` at the root, relative paths only (with Vite set `base: './'`), every dependency bundled. The game runs sandboxed — `localStorage`, `sessionStorage`, cookies, `IndexedDB` and `window.open` are unavailable, so wrap storage access in `try / catch`. Zip ≤ 100 MB; unpacked ≤ 400 MB and 5,000 files.
2. Build if the project has a build step, then run the pre-flight check and fix every 必须改 (must fix) item — `deploy` runs the same check and refuses to continue while any remain. If the game was never built for Moky, use moky-build first.

   ```bash
   python3 scripts/moky.py preflight BUILD
   ```

   It checks the entry file, relative paths, size and file-count limits, external requests and sandbox-only APIs. Then play it from a sub-path locally (without a browser: serve it the same way, confirm every file loads with HTTP 200 and the JS parses — `node --input-type=module --check < main.js` for ES modules — and tell the user it still needs a real playtest):

   ```bash
   mkdir -p /tmp/moky-check/play && ln -sfn "$(cd BUILD && pwd)" /tmp/moky-check/play/my-game
   (cd /tmp/moky-check && python3 -m http.server 8765)   # open http://127.0.0.1:8765/play/my-game/
   ```

3. Deploy (zips, uploads the cover and package, waits until live):

   ```bash
   python3 scripts/moky.py deploy BUILD --name star-catch --title 接星星 \
       --intro '接住落下的星星，别碰到陨石。' --cat 休闲 --cover cover.png
   ```

4. Confirm the result with `python3 scripts/moky.py status` (status `live`) before reporting success. Requesting the play URL directly returns HTTP 302 to the sign-in page: players sign in to play, so that is normal, not a failure.

Fields: name = lowercase letter first, 3–31 chars of `a-z 0-9 -` (same name = update); title 1–30 chars; intro 2–200 chars; category one of 动作 射击 跑酷 治愈 休闲 策略 解谜 竞速; cover PNG/JPG/WebP ≤ 2 MB (portrait 900×1200 or landscape 1280×720). The full Chinese walk-through with raw `curl` calls is in `docs/deploy.md`.

When the user is not around to answer questions, choose sensible values yourself, finish the job, and list every value you chose in the report.

## Report back to the user

Always tell the user:

- the play URL `https://clawapps.cn/play/NAME/`;
- the name, title, intro and category you used, and anything you decided on their behalf;
- honestly, whether you actually played it in a browser;
- that the game is live now — share the play URL and anyone with a Moky account can play; after 20 players (the developer's own plays don't count) it is reviewed and featured in New Releases (新品推荐) on the home page and, once approved, goes public on both Moky sites; to update it later, deploy again with the same name.

## If something fails

Look up the error code in `references/errors.md` and follow its fix. Don't loop on the same failing call; if the fix needs the user (sign in again, change their website), stop and tell them exactly what to do. Platform-side errors mean "try again later" — don't resubmit repeatedly.

## Safety

- Never print, store or commit the token or password.
- Only upload what the user asked you to publish.
