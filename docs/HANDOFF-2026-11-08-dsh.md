# Flash Gamer 项目交接（2026-11-08，致 dsh）

> 本文件是完整接手入口。项目专属的 skill 与 agent 源文件在 [`docs/handoff/`](handoff/README.md)；
> 深度实现细节见 [`docs/FlashGamer-实现复现.md`](FlashGamer-实现复现.md)；旧交接文档
> [`docs/HANDOFF-2026-11-01.md`](HANDOFF-2026-11-01.md) 的架构章节仍有效，但版本、更新源、
> Qoder 镜像等信息已过期，以本文件为准。

## 0. 30 秒摘要

- **是什么**：Flash Gamer，一个 Electron 桌面应用，把 4399 / 7k7k 的 Flash 游戏页面解析成本地 SWF 离线游玩；另有「网页浏览」模式承载需要登录 / 存档 / 服务器数据的在线型游戏。
- **当前版本**：v0.4.1（2026-11-08 发布），GitHub Release 为 latest，四平台 8 个资产。
- **官网**：<https://flash.828696.xyz/>（Cloudflare → GitHub Pages），线上四份更新清单均为 v0.4.1。
- **仓库**：<https://github.com/ZSOF-Rui/flash-gamer>，`main` 分支，公开，CC BY-NC 4.0（仅限非商业）。
- **发布方式**：GitHub Actions 全自动——推 `v*` tag → 四平台构建 → 建 Release → 清单回写 `main` → 触发站点部署。
- **原 Qoder Sites 镜像**：已设为 private（访问 401），项目保留，可恢复或删除；站点唯一入口是上面的自定义域名。
- **接手身份**：dsh（DeepSeek Harness，本机 `D:\DeepSeek Harness`）。需要仓库写权限与 GitHub Actions 使用权限；4399 测试账号由项目所有者**线下**提供，仓库里没有。dsh 打开本项目时会自动读取仓库根 `AGENTS.md`（项目准则），`flash-4399-compat` skill 已装进 `D:\dsh\skills\`。

## 1. 使命与边界

**使命**：让 4399 / 7k7k 的 Flash 游戏在本地可玩，尤其是带登录 / 存档 / 在线数据的游戏；不破坏已有的离线游戏体验。验证以真实截图和 guest 控制台为准，不靠猜。

**刻意不做**：
- 不内置、不分发任何游戏文件；不提供游戏下载站。
- 不破解账号体系，不绕过付费 / 防沉迷；只做播放与页面兼容。
- 不内置 Adobe Flash Player；运行时是 Ruffle（Rust → WASM）。

## 2. 现状快照（2026-11-08 实测）

| 项目 | 状态 |
| --- | --- |
| 版本 | v0.4.1（`package.json`、`package-lock.json`） |
| Release | `v0.4.1` 为 latest，8 个资产（见下） |
| 线上清单 | `win-x64` / `win-ia32` / `mac-arm64` / `mac-x64` 四份均 `version: 0.4.1` |
| 官网 | 200；首页与下载页显示 v0.4.1 |
| Qoder Sites 镜像 | private，401（可恢复） |
| git | `main` HEAD 为交接提交；tag `v0.4.1` 指向 `3bb2da4` |

Release 资产（`FlashGamer-0.4.1-<platform>-<arch>[-setup].<ext>`）：

| 资产 | 大小（字节） |
| --- | --- |
| win-x64-setup.exe | 128,036,227 |
| win-x64.zip | 166,566,109 |
| win-ia32-setup.exe | 114,301,232 |
| win-ia32.zip | 146,926,313 |
| mac-arm64.dmg | 145,405,479 |
| mac-arm64.zip | 140,087,457 |
| mac-x64.dmg | 149,276,098 |
| mac-x64.zip | 143,966,833 |

v0.4.1 的内容：在线型游戏 CORS 兼容修复、解析跳过 1×1 探针 SWF、官网与更新源迁至 GitHub Pages。安装包**未签名**（Windows SmartScreen / macOS Gatekeeper 会提示未知发布者），这是当前已知且接受的状态。

## 3. 技术栈

- 桌面端：**JavaScript**。Electron 43.8.7（Node.js 主进程 + Chromium 渲染层），界面为原生 HTML / CSS / JS，无前端框架。
- Flash 运行时：`@ruffle-rs/ruffle` `0.8.0-nightly.2026.10.29`（**Rust** 编译为 WebAssembly），由 `scripts/vendor-ruffle.js` 在 `postinstall` 时落到本地。
- 官网：纯静态 HTML / CSS / JS，无构建步骤。
- 打包：electron-builder 26；CI 用 GitHub Actions YAML。
- Electron 固定在 43.x：官方从 44 起不再提供 Windows 32 位二进制，43.x 是仍覆盖四平台的最后分支。

## 4. 仓库地图

```
AGENTS.md            # dsh 项目准则入口（打开本目录时自动读取，优先于全局准则）
src/
  main.js            # 主进程：窗口、单实例锁、CORS(onHeadersReceived)、webview 注入、smoke harness
  preload.js / browser-preload.js
  lib/
    server.js        # 本地 HTTP 服务、代理、upstreamCors()、.meta.json 缓存
    inspector.js     # 页面解析：收集全部 embed/object-movie，跳过探针
    updater.js       # 更新检查/下载/校验/安装；四平台清单源
    fetcher.js       # 网络抓取
    library.js       # 本地游戏库（下载目录、索引）
    settings.js      # 设置与数据目录解析
    blocklist.js     # 故意屏蔽 stat.api.4399.com 等
    swf-embed.js     # SWF 包装页
    util.js
  renderer/
    index.html/app.js      # 主界面（游戏库）
    browser.html/browser.js# 网页浏览（在线型游戏）
    player.html            # 本地播放器（localhost）
    styles.css
site/
  index.html, download.html, assets/, updates/    # 官网与四份更新清单
scripts/
  make-update-manifests.js  # CI 生成清单；--require-all 校验 8 个产物
  vendor-ruffle.js, make-icns.js, probe-inspect.js
build/                      # NSIS 配置与图标（installer.nsh 写入 installed.marker）
docs/                       # 交接、复现、Release Notes、截图
.github/workflows/
  build.yml                 # tag v* → 四平台构建 + Release + 清单回写 + 触发部署
  pages.yml                 # main 的 site/** 变更 或手动触发 → 部署 Pages
```

数据目录规则：安装版通过 `installed.marker` 判断，数据放用户目录（`%APPDATA%\Flash Gamer\FlashGamerData`），卸载不删；开发时用 `AP_DATA_DIR` 指向项目内 `.tmp*` 目录，避免污染用户库。

## 5. 更新系统

- 通道：`win-x64`、`win-ia32`、`mac-arm64`、`mac-x64`，对应站点 `updates/<channel>.json`。
- 源（按顺序，取最高版本；同版本按源顺序回退）：
  1. `https://flash.828696.xyz/updates/<channel>.json`
  2. `https://zsof-rui.github.io/flash-gamer/updates/<channel>.json`
- 清单格式（Windows 用 `setup`/`portable`，macOS 用 `dmg`/`zip`）：

```json
{
  "version": "0.4.1",
  "publishedAt": "2026-11-08",
  "notes": "更新说明（来自 docs/release-notes-v0.4.1.md）",
  "assets": {
    "setup": { "url": "...setup.exe", "size": 128036227, "sha256": "..." },
    "portable": { "url": "...zip", "size": 166566109, "sha256": "..." }
  }
}
```

- 检查与下载在独立 Electron session 中，跟随系统代理；下载流式落盘并校验大小与 SHA-256，通过后才允许安装。Windows 启动安装器后退出；macOS 打开 DMG / 在 Finder 定位 zip。
- 调试用环境变量：`AP_UPDATE_SOURCES`（空格/逗号分隔覆盖清单地址）、`AP_UPDATE_DISABLE=1`（关闭启动自动检查）。
- 注意：GitHub Pages 响应 `Cache-Control: max-age=600`，发布后验证清单时加 `?t=<时间戳>` 绕过缓存。

## 6. 构建与发布（现行流程，重要）

### 6.1 工作流

`build.yml`（`Push tag v*` 或手动 `workflow_dispatch` 填 tag）：

1. `windows-latest`：`npm run dist:win` → NSIS + zip，x64 / ia32；
2. `macos-latest`：`npm run dist:mac` → DMG + zip，x64 / arm64；
3. `ubuntu-latest`：下载全部工件 → `scripts/make-update-manifests.js --version <ver> --tag <tag> --out site/updates --notes-file docs/release-notes-<tag>.md --require-all`（notes 文件不存在会自动生成占位）→ `gh release create/upload --clobber`（4 次重试）→ `gh release edit --latest` → **把四份清单提交回 `main`** → **`gh workflow run pages.yml --ref main`**。

`pages.yml`（`push main` 且路径命中 `site/**` 或 `.github/workflows/pages.yml`，或手动）：

1. 组装 `_site`（`index.html`、`download.html`、`assets/`、`updates/`）；
2. `configure-pages` → `upload-pages-artifact` → `deploy-pages`（环境 `github-pages`）。

### 6.2 为什么清单要回写 main（两个已踩的坑）

- **环境规则**：`github-pages` 环境的部署分支策略原本只允许 `main`，tag 触发的发布任务被整体拒绝（连 Job 都不启动）。已给环境补了 `v*` tag 策略，但新流程已不依赖它。
- **SHA 去重**：GitHub Pages 以**提交 SHA** 作为构建版本（`pages_build_version`）并据此去重。同一个 SHA 先从 `main` 部署过之后，tag 任务再用同一个 SHA 部署会“成功”但不更新站点（日志 5 秒即 `Reported success`，线上仍是旧内容）。因此 tag 上不再直接部署 Pages。
- **GITHUB_TOKEN 限制**：用 `GITHUB_TOKEN` 推 `main` 不会触发其它工作流，所以清单提交后必须显式 `gh workflow run pages.yml`（需要 `actions: write`，已在 `build.yml` 声明）。

### 6.3 发布新版本的标准步骤

1. 改代码；补 `docs/release-notes-vX.Y.Z.md`（否则 Release 只有占位说明）。
2. `npm version X.Y.Z --no-git-tag-version`（只改 `package.json` / `package-lock.json`）。
3. 更新官网里写死的兜底版本与下载链接：`site/index.html` 的 `data-latest-version`；`site/download.html` 的 `FlashGamer-<版本>-*` 文件名、`data-version`、`data-latest-version`、历史记录行。运行时 `site/assets/site.js` 会用清单覆盖版本、大小、SHA-256 与下载地址，但无 JS 时的兜底必须同步。
4. 更新 `README.md` 版本表。
5. `git commit` → `git push origin main`（会触发一次站点部署，确认页面正常）。
6. `git tag vX.Y.Z && git push origin vX.Y.Z`。**tag 必须打在包含新 `build.yml` 的提交上**（即当前 main HEAD 之后）。
7. 观察 Actions `Build and release`：四平台构建约 5–10 分钟；发布任务成功标准 = Release 8 资产 + 清单提交到 main + 成功触发 `Deploy site`。
8. 验证：
   - Release：`releases/latest` 为 `vX.Y.Z`，8 个资产大小非 0；
   - 线上清单：四通道 `version` 为新版本（加缓存参数）；
   - 官网：首页/下载页显示新版本，下载链接可解析（`/releases/latest/download/<文件名>`）。

> 注意：清单自动回写 + 触发部署这条链路是 2026-11-08 引入的，**尚未在真实 tag 上跑过**（v0.4.1 的清单是人工提交补齐的）。下一个版本发布时请重点检查 `Commit update manifests to main` 与 `Trigger site deployment` 两步的日志；如果 `gh workflow run` 因权限失败，检查 workflow 顶层 `permissions.actions: write`。

### 6.4 本机工具注意

- 本机 **没有安装 gh CLI**；发布由 CI 完成，本地只需 `git`。
- GitHub 走系统代理 `http://127.0.0.1:7890`；git 推送时如 DNS 失败，先 `export HTTPS_PROXY=http://127.0.0.1:7890`。
- GitHub API 令牌可从 `git credential fill` 取得，**绝不打印、绝不入库**。
- `release/` 目录下的历史产物是证据，不要覆盖或清理。

## 7. 官网

- `site/index.html`（首页 + FAQ）、`site/download.html`（四平台下载 + SHA-256 校验）、`site/assets/style.css` / `site.js`、`site/updates/*.json`。
- `site.js` 的 `hydrate()` 会拉取四份清单，填充版本号、文件名、大小、SHA-256 和下载按钮；清单缺失时保留页面里写死的兜底值。
- 域名：`flash.828696.xyz` 在 Cloudflare 以 CNAME 指向 `zsof-rui.github.io`，GitHub Pages 里设置 Custom domain；默认域名 `zsof-rui.github.io/flash-gamer` 会 301 到自定义域名。
- 配色：logo 的深蓝 + 青柠；改版时保持。
- 原 Qoder Sites 镜像 `flash-gamer-ch09cuq83vg.qoder.website` 已 private（401）。如需恢复/删除，用 Qoder Sites 管理；根目录与 `site/` 下的 `.Flash Gamer.qoder.site` 描述文件含内部 ID，**已被 .gitignore 忽略，绝不提交**。

## 8. 4399 兼容知识（摘要，完整版见交接的 skill）

**两条游玩路径**：
- 离线单 SWF → 本地库路径（`inspectPage` 下载 SWF，`http://localhost:<port>/play/:id`）。
- 在线型（登录/存档/服务器数据，如造梦西游）→ **网页浏览 webview**（真实 4399 origin、`document.domain`、登录 SDK、cookie）。不能用下载 SWF 的方式判断在线游戏。

**已验证根因（2026-11-08）**：
1. **重复 CORS 头（核心）**：`main.js onHeadersReceived` 曾无条件追加 `Access-Control-Allow-Origin: *`；4399 的 `save.api` / `stat.api` 已返回自己的 ACAO + `Allow-Credentials: true`，叠加后变成 `"<origin>, *"`，浏览器判为非法多值 → 卡在加载出错。修复：上游已有 ACAO 时不再注入；`server.js handleProxy` 用 `upstreamCors()` 保留上游头并缓存进 `.meta.json` 的 `cors`。
2. **解析抓到探针**：页面会先嵌 1×1 的 `objtest.swf`；只取第一个 `embed` 会拿到探针。修复：收集全部 `embed` / `object-movie`，跳过 `/objtest|checkflash|flashdetect/`。
3. **localhost 主机名门控**：4399 的壳只在 `localhost` 下跳过 `start_remote()`，本地播放器必须留在 localhost；在线型走 webview 的真实主机。
4. **`stat.api.4399.com` 被 `blocklist.js` 故意屏蔽**：控制台报错正常无害，不要“修”。

**Ruffle AVM2 限制（壳层不可修）**：重型模块化 MMO（造梦西游在线，`sda.4399.com` iframe 里的 `v4790.swf`）会把模块 SWF 加载进子 ApplicationDomain；Ruffle 0.8 nightly 抛 `#1065 mainPanel is not defined`、`#1009`、部分模块 `Stream Error #2032`。CORS 修复后能渲染标题屏并同步平台时间，但无法完整进入玩法。如实报告，唯一杠杆是升级 Ruffle nightly。

**验收清单**：截图显示游戏自身标题/登录屏；在线型出现平台时间同步；guest 控制台无 `multiple values` CORS 错误；离线回归（如 `40779_3.htm`）仍可解析并游玩。

**复现 harness**（读 `<AP_DATA_DIR>/smoke.json` 与 `smoke-*.png`，截图是唯一真相）：

```bash
AP_DATA_DIR=F:/Program/4399/.tmp-compat/data AP_SMOKE=full \
  AP_SMOKE_URL="<game page>" AP_SMOKE_WAIT=12000 AP_UPDATE_DISABLE=1 npx electron .
# 在线 webview：
AP_DATA_DIR=... AP_SMOKE=full AP_SMOKE_BROWSER_FLASH=1 \
  AP_SMOKE_BROWSER_FLASH_URL="<page>" AP_SMOKE_FLASH_WAIT=28000 AP_UPDATE_DISABLE=1 npx electron .
# 跨域 iframe 内点击 Flash 按钮（iframe 矩形比例坐标）：
... AP_SMOKE_FLASH_CLICK=1 AP_SMOKE_FLASH_CDP=1 AP_SMOKE_FLASH_CLICK_IFRAME="0.5,0.73"
```

## 9. 交接的 Skill 与 Agent

| 名称 | 类型 | 仓库文件 | dsh 安装位置（本机已装） | Qoder 安装位置（原宿主） |
| --- | --- | --- | --- | --- |
| flash-4399-compat | Skill | [`docs/handoff/skills/flash-4399-compat/SKILL.md`](handoff/skills/flash-4399-compat/SKILL.md) | `D:\dsh\skills\flash-4399-compat\SKILL.md`（`~/.dsh/skills` 符号链接指向 `D:\dsh\skills`，打开 dsh 即可用） | `D:\QoderData\.qoder\skills\flash-4399-compat\SKILL.md` |
| flash-4399-compat | Agent（便携） | [`docs/handoff/agents/flash-4399-compat.md`](handoff/agents/flash-4399-compat.md) | dsh 无公开的自定义 agent 文件格式（agents ledger 为空）；职责已并入 skill + 仓库根 `AGENTS.md`，此文件留作参考 | `D:\QoderData\.qoder\agents\flash-4399-compat.md` |
| Flash 4399 兼容排查 | Agent（应用内） | [`docs/handoff/agents/Flash 4399 兼容排查.md`](handoff/agents/Flash%204399%20兼容排查.md) | 同上 | `D:\QoderData\.qoder\agents\Flash 4399 兼容排查.md` |

- dsh 入口：全局准则 `~/.dsh/AGENTS.md`（本机 `C:\Users\Administrator\.dsh\AGENTS.md`）的「项目入口」已登记本项目；打开 `F:\Program\4399` 时优先读仓库根 `AGENTS.md`。
- Qoder 用户资源目录本机为 `D:\QoderData\.qoder\`；换机器按实际根目录放置。
- Agent 依赖 `flash-4399-compat` skill 与 chrome-devtools MCP 插件。
- 除这三个项目专属资产外，机器上其它 skill（latex、docx、remotion 等）是用户级通用技能，与本项目无关，不随项目交接。

## 10. 硬约束与安全规则

- **绝不打印** GitHub token、4399 测试密码；账号由项目所有者线下提供。
- GitHub / 外网操作走系统代理 `http://127.0.0.1:7890`；国内 4399 不需要代理。
- **绝不 force push**；用户可能直接在网页或 Qoder Desktop 改远端文件——先 `git fetch`，再 `rebase`/快进，保留其提交。
- 未获明确授权不 commit / push；本项目的交接提交已获授权。
- 不杀正在运行的安装版（`D:\Flash Gamer\Flash Gamer.exe`），不删 `%APPDATA%\Flash Gamer\FlashGamerData`；开发与安装版共享单实例锁。
- 临时文件只放项目内 `.tmp*`（C 盘空间紧张，软件/数据/缓存优先 D 盘）。
- 只把真实、最终、实际验证过的文件与截图当交付物。
- 不覆盖 `release/` 下的历史发布产物。
- 不提交任何 `.qoder.site` 描述文件（含内部 ID，已 gitignore）。
- 仓库公开：任何凭据、内部 ID、用户数据都不得入库。

## 11. 已知限制与后续路线

1. **Ruffle AVM2 兼容**：造梦西游等重型网游无法完整进入玩法，只能等 Ruffle 上游改进；定期评估升级 nightly 并跑回归。
2. **安装包未签名**：SmartScreen / Gatekeeper 会拦截；若将来购买证书，需在 `package.json` 的 `build` 配置补签名，并在 CI 加 Secrets。
3. **Qoder Sites 镜像**：private 状态保留；确认不再需要后可删除项目，或保持现状。
4. **清单自动回写链路**：下次发版验证（见 6.3 的注意）。
5. 可选增强：增量更新、更多小游戏站点的解析适配、下载目录迁移体验。

## 12. 接手第一天 checklist

- [ ] `git clone https://github.com/ZSOF-Rui/flash-gamer && cd flash-gamer && npm ci`
- [ ] `npm start` 确认应用可运行；用一次性 `AP_DATA_DIR` 跑一次 smoke（见第 8 节），截图确认渲染。
- [ ] 确认 `D:\dsh\skills\flash-4399-compat\SKILL.md` 存在（skill 已随交接装好）；重装参考 [docs/handoff/skills/flash-4399-compat/SKILL.md](handoff/skills/flash-4399-compat/SKILL.md) 与 [docs/handoff/README.md](handoff/README.md)。
- [ ] 确认 GitHub 仓库写权限、Actions 可运行；本地配好代理。
- [ ] 向项目所有者获取 4399 测试账号（线下，勿入库）。
- [ ] 打开官网与 Release，按第 6.3 节做一次只读验证。
- [ ] 记住第 10 节硬约束，再动手改代码。

## 13. 参考文档

| 文档 | 用途 |
| --- | --- |
| [README.md](../README.md) | 项目说明、构建命令、更新清单说明 |
| [docs/FlashGamer-实现复现.md](FlashGamer-实现复现.md) | 实现细节与复现思路（深，但部分内容早于 v0.4.0） |
| [docs/HANDOFF-2026-11-01.md](HANDOFF-2026-11-01.md) | 旧交接：架构、解析流程、构建细节（版本/Qoder/更新源信息已过期） |
| [docs/release-notes-v0.4.1.md](release-notes-v0.4.1.md) | v0.4.1 Release 说明（本次发布内容） |
| [docs/release-notes-v0.4.0.md](release-notes-v0.4.0.md) | v0.4.0 Release 说明（四平台构建由来） |
| [docs/handoff/README.md](handoff/README.md) | skill / agent 交接包说明 |
| [.github/workflows/build.yml](../.github/workflows/build.yml) | 发布流程实现（含 SHA 去重注释） |
| [.github/workflows/pages.yml](../.github/workflows/pages.yml) | 站点部署实现 |
