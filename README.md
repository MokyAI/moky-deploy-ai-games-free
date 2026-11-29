# moky-deploy-ai-games-free · 免费部署 AI 游戏

[English](README.en.md) | **中文**

把你用 AI 做的网页游戏**免费**部署到蒙奇大陆（https://moky.com.cn）：交给平台托管，几秒钟拿到一个能分享的游戏地址 `https://clawapps.cn/play/<网址名>/`，不需要自己的网站和服务器。

> **给 AI 编程助手：** 用户说「以云部署的方式发布到蒙奇大陆」时，按下面的步骤做。用户说的是「链接游戏的方式」（游戏已经在他自己的网站上），请改用 [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free/blob/main/README.md)。完整的接口、限制和出错对照见 [`docs/deploy.md`](docs/deploy.md)。

## 前提

- 纯静态的单机网页游戏：构建产物根目录有 `index.html`；不支持服务端程序。
- 全部使用相对路径（`./js/main.js`、`assets/a.png`）。用 Vite 构建的把 `base` 设成 `'./'`。
- 游戏运行在隔离环境里：`localStorage`、`sessionStorage`、`cookie`、`IndexedDB` 不可用（访问要包上 `try / catch`）；`window.open` 不可用；所有依赖打进包里，不连外部 CDN 和接口。
- zip 不超过 100 MB；解开后不超过 400 MB、5000 个文件。

## 账号和令牌（所有技能都要先登录）

1. 用户在 https://moky.com.cn 右上角用手机号注册并设置密码。
2. 用户自己运行下面这条命令换令牌（7 天有效），只把令牌交给 AI 助手，不要把密码告诉它：

```bash
export MOKY_TOKEN="$(python3 scripts/moky.py token)"
```

令牌只放在环境变量 `MOKY_TOKEN` 里，不要写进任何文件、不要提交到代码仓库、不要打印到日志。

> 目前账号相关的技能支持蒙奇大陆国内站（moky.com.cn）的账号；海外站（moky.ai）的令牌接口上线后会加上 `--region intl`。

## 步骤

```bash
# 1. 构建，部署的是产物目录（通常是 dist/）
npm run build

# 2. 本地自检：放在子路径下打开，确认能玩、控制台没有报错
mkdir -p /tmp/moky-check/play && ln -sfn "$PWD/dist" /tmp/moky-check/play/my-game
(cd /tmp/moky-check && python3 -m http.server 8765)   # 访问 http://127.0.0.1:8765/play/my-game/

# 3. 部署：打包、上传封面和游戏包，等到上线（大包可能要五分钟左右）
python3 scripts/moky.py deploy dist --name star-catch --title 接星星 \
    --intro '接住落下的星星，别碰到陨石。' --cat 休闲 --cover cover.png

# 4. 确认：status 是 live，url 就是游戏地址
python3 scripts/moky.py status
```

命令行工具 `scripts/moky.py` 同步自 [moky-cli](https://github.com/MokyAI/moky-cli)。不想用它，[`docs/deploy.md`](docs/deploy.md) 里每一步都有等价的 `curl` 命令。

**完成后告诉用户**：游戏地址、这次用的名称 / 介绍 / 分类 / 网址名；有没有在浏览器里实际玩过要如实说明。以后更新：用同一个网址名再部署一次。

## 上架规则

- 刚上架是**私有状态**：玩家登录后才能玩。有 **20 位玩家**玩过之后（开发者自己不算）进入**审核**，审核通过后在首页公开，国内外两个站同步上线。
- 每个账号最多 5 款游戏（云部署和链接合计）。
- 查看状态、玩家数、分享、删除：官网右上角「创作中心」，或用 [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games)。

## 上架需要提供的信息

| 字段 | 要求 |
|---|---|
| 网址名 | 小写字母开头，3–31 位，只含小写字母、数字、连字符 |
| 游戏名称 | 1–30 个字 |
| 一句话介绍 | 2–200 个字 |
| 分类 | 动作、射击、跑酷、治愈、休闲、策略、解谜、竞速 之一 |
| 封面图 | PNG / JPG / WebP，2 MB 以内；推荐竖版 900×1200 或横版 1280×720 |

## Moky 技能家族

| 仓库 | 做什么 | 要登录 |
|---|---|---|
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | 免费云部署：把游戏文件交给平台托管 | 是 |
| [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free) | 免费链接：游戏留在你自己的网站上，接入平台 | 是 |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | 管理我的游戏：状态、数据、更新、下架、官方接口 | 是 |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | 查找平台上的 AI 游戏 | 是 |
| [moky-create-ai-games](https://github.com/MokyAI/moky-create-ai-games) | 图片 / 小说 / 视频生成游戏（即将推出） | 是 |
| [moky-cli](https://github.com/MokyAI/moky-cli) | 所有技能共用的命令行工具 | — |
| [moky-skills](https://github.com/MokyAI/moky-skills) | 全部技能合集，一次安装 | — |

## 规则和条款

使用即表示同意 [用户协议](legal/terms.md) 和 [隐私政策](legal/privacy.md)。

## 联系我们

合作、投诉、账号问题：hi@moky.ai
