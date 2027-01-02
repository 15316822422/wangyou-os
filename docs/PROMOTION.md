# 推广手册 · 忘忧 OS

> 目标：让「0 浏览」变成「有人点开在线体验」。本文件里的文案**可直接复制粘贴**。

## 一、基线（2027-01-01 查 GitHub Traffic）

| 指标 | 数值 | 说明 |
|---|---|---|
| 仓库浏览 views（近 14 天） | **0 / 0 独立访客** | 确实是 0，你猜对了 |
| 克隆 clones（近 14 天） | 11 次 / 10 独立 | 多为自动化或零散抓取，不等于真人使用 |
| Star | 1 | 自己点的 |
| Fork / Issue | 0 / 0 | |
| Release 下载 | v3.0.0 HTML 1 次、ZIP 3 次 | 累计，非近 14 天 |

GitHub Traffic 只保留 14 天，所以**从今天起每次推广都要记日期**，否则下周就看不到效果。

## 二、为什么是 0（诊断）

1. 仓库创建于 2026-10-18，最后一次推送 2026-10-20，之后两个多月没有任何提交 → GitHub 不会主动把冷仓库推给任何人。
2. 没有外部入口：README 写得不错，但**只有进到仓库的人才会看到**；搜索引擎、社交分享、社区都没有入口。
3. 站点没有 `description`、Open Graph 卡片、`robots.txt`、`sitemap.xml` → 微信/微博/Telegram/Discord 分享只显示裸链，搜索引擎也不好收录。
4. 项目名偏诗意，「忘忧 OS」单独出现时看不出是「浏览器里跑的桌面系统」，缺少一句功能钩子。

**本次已做的可发现性改造**（不用你动手）：
- 站点补 `description` + Open Graph / Twitter 大图卡片 + canonical；分享到任何平台会自动出标题、简介、封面
- 生成 `docs/screenshots/og-cover.png`（1200×630 分享封面），并补 `robots.txt` / `sitemap.xml`
- README 加徽章、目录、Star 引导、参与与推广入口，合并重复下载表格
- 仓库 topics 扩到 10 个英文关键词，描述里明确「在线体验」与单文件零依赖

**需要你手动做一次**：GitHub 仓库 → Settings → General → Social preview → 上传 `docs/screenshots/og-cover.png`。这样 GitHub 自己分享链接时也有封面。

## 三、渠道与优先级

| 顺序 | 渠道 | 为什么先发 | 形式 |
|---|---|---|---|
| 1 | 朋友圈 / 微信群 / 即刻 | 零成本、最快拿到第一批真人访问 | 短文案 + 在线体验链接 + 桌面截图 |
| 2 | V2EX「分享创造」 | 单文件 HTML、伪系统这类项目接受度高 | 中等篇幅，讲清怎么做到的 |
| 3 | 掘金 / 少数派 / 知乎想法 | 中文长尾搜索流量 | 图文教程向 |
| 4 | Reddit r/webdev、r/opensource、r/JavaScript | 英文曝光，容易带来 Star | 英文短帖 + Demo 链接 |
| 5 | Hacker News（Show HN） | 爆发力最强，但对标题和时效挑剔 | 英文、简洁、别营销腔 |
| 6 | Product Hunt | 需要封面图和英文介绍，可放到第二步之后 | 用现成 og 封面 |

⚠️ 别做的事：不要刷 Star / 刷 clone、不要在同一社区连发多版、不要写「求 Star」式标题。GitHub 与社区对刷量很敏感，冷启动慢慢来更稳。

## 四、可直接复制的文案

### 1）朋友圈 / 微信群 / 即刻（短）

```
做了个小东西：忘忧 OS，把任意网页变成桌面应用 🖥️

一个 HTML 文件，零依赖、不用装、断网也能跑。
打开就是个桌面：能拖拽开窗、换肤、装插件，
还能把整个桌面导出成一个新的单文件 HTML。

在线点开就能玩（不用下载）：
https://15316822422.github.io/wangyou-os/

源码 MIT：github.com/15316822422/wangyou-os
```

配图：`docs/screenshots/desktop.png`，或 `og-cover.png`。

### 2）小红书 / 即刻（轻量种草）

```
标题：我在浏览器里做了一台「电脑」

不是模拟器，也不是 PWA，就是一个 300KB 的 HTML 文件。
双击打开 → 桌面、图标、任务栏、开始菜单全都有。
拖个网页进去，它就变成桌面上的一个 App；
写个插件能改界面，写个皮肤能换整套配色。

· 单文件 / 零依赖 / 离线可用
· 数据只在 localStorage，不联网不上传
· 插件默认跑在沙箱 iframe 里，安全试用
· Ctrl+Shift+E 把当前桌面打包带走

在线版在评论区👇 源码 MIT 可随便改
#独立开发 #前端 #HTML #开源 #浏览器
```

### 3）V2EX 分享创造（标题 + 正文）

```
标题：[分享创造] 用单文件 HTML 写了个浏览器里的桌面系统，能把网页变成 App

正文：
忘忧 OS，一个 index.html，原生 JS + CSS，没有构建、没有依赖、没有后端。

核心能力：
- 窗口管理：拖拽、八向缩放、最小化/最大化、贴边吸附、Alt+Tab
- 导入任意 HTML：自动读标题/图标/主题色，生成窗口、桌面图标、开始菜单项
- 插件系统：放进 plugins/ 自动发现，默认沙箱 iframe + postMessage RPC；
  高级模式是手动开的总开关，7 项权限逐项确认，授权和源码指纹绑定
- 皮肤：一个 HTML 覆盖整套设计令牌
- 导出：Ctrl+Shift+E 把当前桌面连应用带插件打包成新的单文件 HTML
- 数据全在 localStorage，离线可用

在线：https://15316822422.github.io/wangyou-os/
源码：https://github.com/15316822422/wangyou-os
文档：docs/PLUGIN-SPEC.md / ADVANCED-PLUGIN-SPEC.md / UI-SKIN-SPEC.md

踩过的坑：file:// 下浏览器禁止读目录，插件得靠本地 http server 才能自动发现；
沙箱 iframe 不给 allow-same-origin 才能真正隔离；导出时要把插件的 mode 和权限一起写进去，
否则高级插件会退化成沙箱插件。

MIT，欢迎提插件和皮肤。
```

### 4）Reddit（英文）

```
Title: I built a desktop environment that runs inside a single HTML file (no build, no backend)

Wangyou OS is one index.html, vanilla JS/CSS, ~300 KB. Open it and you get a
desktop with draggable/resizable windows, a taskbar, a start menu, wallpapers
and skins.

The fun part: drop any HTML file into it and it becomes a standalone app
(window + desktop icon + start menu entry, title/icon/theme color auto-detected).
Plugins are HTML files too — discovered from plugins.json, isolated in a
sandboxed iframe by default, communicating over postMessage RPC. There's an
opt-in "advanced mode" with explicit permissions for plugins that need full
access. Ctrl+Shift+E exports the whole current desktop back into a new single
HTML file. Everything lives in localStorage; it works offline, no account,
no network calls.

Demo: https://15316822422.github.io/wangyou-os/
Source (MIT): https://github.com/15316822422/wangyou-os

Happy to answer questions about the sandbox / export design.
```

### 5）Show HN（英文，克制版）

```
Title: Show HN: A desktop environment in one HTML file, offline, with sandboxed plugins

Text:
One index.html, vanilla JS, no build step and no server. Windows, taskbar,
start menu, skins and wallpapers; import an HTML file and it becomes an app;
plugins are HTML files loaded from a manifest into a sandboxed iframe with a
postMessage RPC bridge. Advanced plugins require an opt-in switch and explicit
permissions bound to a source fingerprint. Ctrl+Shift+E exports the desktop as
a new self-contained HTML file. State is localStorage only.

Demo: https://15316822422.github.io/wangyou-os/ | Code (MIT): https://github.com/15316822422/wangyou-os

I'd especially appreciate feedback on the plugin permission model and the
export/import round-trip.
```

发 Show HN 建议选工作日上午（美西时间早上），第一小时自己守着回复评论。

## 五、7 天节奏（照着做就行）

| 天 | 动作 | 记什么 |
|---|---|---|
| D1 | 上传社交封面图；发朋友圈 + 2 个群；README 徽章已就位 | 当天 views |
| D2 | 发 V2EX 分享创造，认真回前 10 条评论 | views / 首个非自己 Star |
| D3 | 掘金或知乎想法发「怎么做到的」图文 | 搜索引擎是否收录站点 |
| D4 | Reddit r/webdev 或 r/opensource（错开时区） | clones / 来源讨论 |
| D5 | 整理反馈，开 1~2 个「good first issue」或补一个示例插件 | 活跃度（有提交就会刷新 pushed_at） |
| D6 | Show HN 或 Product Hunt 二选一 | 峰值 views |
| D7 | 回看 Traffic、Star、Release 下载，把数据记到本文件末尾 | 对比基线 0 |

## 六、怎么算「有效」

- 短期：14 天 views 从 0 到 ≥100、独立访客 ≥50、Star ≥10
- 中期：有人提 Issue / PR / 提交插件皮肤，在线版被引用到别的文章里
- 长期：搜索引擎搜「单文件 HTML 桌面系统」「browser OS single file」能找到它

> 维护提示：GitHub Traffic 只有 14 天窗口，每周记一次数，别等月底回看。

## 七、新增素材与交叉入口（2027-01-02）

| 素材 / 入口 | 位置 | 用途 |
|---|---|---|
| 操作演示动图 | `docs/screenshots/demo.gif` | README 首屏直接展示真实操作 |
| 3 分 18 秒宣传片 | https://15316822422.github.io/ | 在线播放 / 下载 MP4，含 4 个开源单文件游戏游玩 |
| 作品集门户 | https://15316822422.github.io/ | 两个项目统一入口、SEO 与社交卡片 |
| 推广文案包 | https://15316822422.github.io/promote.html | 朋友圈 / 小红书 / V2EX / Reddit / Show HN 一键复制 |
| 姊妹项目 | https://github.com/15316822422/pixel-avatar-tools | 图片隐写术四模式工具箱，互相引流 |

发布时优先发**门户首页**而不是仓库深链：一个链接能同时带到两个项目和宣传片。

## 八、效果记录

| 日期 | views / uniques | clones | Star | 备注 |
|---|---|---|---|---|
| 2027-01-01 | 0 / 0 | 11 / 10 | 1 | 首次整理完成 |
| 2027-01-02 | 0 / 0 | 11 / 10 | 1 | 门户 / 动图 / 宣传片 / 文案包上线，开始推广 |
