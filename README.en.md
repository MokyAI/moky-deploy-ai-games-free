# moky-deploy-ai-games-free · deploy AI games for free

**English** | [中文](README.md)

Deploy the web game you made with AI to Moky (https://moky.com.cn) **for free**: Moky hosts the files and you get a shareable URL `https://clawapps.cn/play/<name>/` in seconds. No website or server of your own needed.

> **For AI coding agents:** when the user asks to publish to 蒙奇大陆 / Moky 「以云部署的方式」 (cloud deploy), follow the steps below. If they said 「链接游戏的方式」 (the game already lives on their own site), use [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free/blob/main/README.en.md) instead. Every API call, limit and error code is in [`docs/deploy.md`](docs/deploy.md) (Chinese).

## Requirements

- A static, single-player web game: `index.html` at the root of the build output; no server-side code.
- Relative paths only (`./js/main.js`, `assets/a.png`). With Vite set `base: './'`.
- Sandboxed: `localStorage`, `sessionStorage`, cookies and `IndexedDB` are unavailable (wrap access in `try / catch`); no `window.open`; bundle every dependency — no external CDNs or APIs.
- Zip ≤ 100 MB; unpacked ≤ 400 MB and 5,000 files.

## Account and token (same for every skill that needs sign-in)

1. The user registers at https://moky.com.cn with a phone number and sets a password.
2. The user runs this themselves to get a token (valid 7 days) and gives only the token to the AI agent — never the password:

```bash
export MOKY_TOKEN="$(python3 scripts/moky.py token)"
```

Keep the token in the `MOKY_TOKEN` environment variable only — never in files, commits or logs.

> Account skills currently work with Moky China (moky.com.cn) accounts. `--region intl` for moky.ai accounts will be added once its token API is live.

## Steps

```bash
npm run build                                   # deploy the build output (usually dist/)
mkdir -p /tmp/moky-check/play && ln -sfn "$PWD/dist" /tmp/moky-check/play/my-game
(cd /tmp/moky-check && python3 -m http.server 8765)   # check http://127.0.0.1:8765/play/my-game/
python3 scripts/moky.py deploy dist --name star-catch --title "Star Catch" \
    --intro 'Catch the falling stars, dodge the meteors.' --cat 休闲 --cover cover.png
python3 scripts/moky.py status                  # status should be live
```

`scripts/moky.py` is synced from [moky-cli](https://github.com/MokyAI/moky-cli).

**Tell the user** the URL and the fields you used, and honestly whether you actually played it in a browser. To update later, deploy again with the same name.

## Rules

- A new game starts **private**: players must sign in to play. After **20 players** (not counting you) it goes to **review**; once approved it goes public on the home page of both Moky sites (China and international).
- Up to 5 games per account (deploy + link combined).

## The Moky skill family

| Repo | What it does | Sign-in |
|---|---|---|
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | Free cloud deploy — hand your game files to Moky | Yes |
| [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free) | Free link — keep the game on your own site, plug it into Moky | Yes |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | Manage your games — status, stats, updates, take-down, API | Yes |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | Find AI games to play | No |
| [moky-create-ai-games](https://github.com/MokyAI/moky-create-ai-games) | Image / novel / video → game (coming soon) | Yes |
| [moky-cli](https://github.com/MokyAI/moky-cli) | The command-line tool every skill uses | — |
| [moky-skills](https://github.com/MokyAI/moky-skills) | All skills in one install | — |

## Terms

By using this you agree to the [Terms](legal/terms.md) and [Privacy Policy](legal/privacy.md) (Chinese).

## Contact

Partnerships, complaints, account issues: hi@moky.ai
