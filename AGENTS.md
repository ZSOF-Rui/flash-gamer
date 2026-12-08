# Flash Gamer 项目准则（dsh 接手版）

本文件是 DeepSeek Harness 在本仓库工作时的第一入口；完整接手文档见
[`docs/HANDOFF-2026-11-08-dsh.md`](docs/HANDOFF-2026-11-08-dsh.md)，实现细节见
[`docs/FlashGamer-实现复现.md`](docs/FlashGamer-实现复现.md)。

## 项目是什么

Flash Gamer：Electron 桌面应用，把 4399 / 7k7k 的 Flash 游戏页面解析成本地 SWF 离线游玩；
「网页浏览」模式承载需要登录 / 存档 / 服务器数据的在线型游戏。不内置、不分发任何游戏文件。

- 仓库：<https://github.com/ZSOF-Rui/flash-gamer>（公开，`main`，CC BY-NC 4.0 仅限非商业）
- 本机路径：`F:\Program\4399`
- 官网：<https://flash.828696.xyz/>（GitHub Pages，Cloudflare 代理）

## 当前状态（2026-11-08）

- v0.4.1 已发布：Release 为 latest，8 个资产（Win x64/ia32、macOS arm64/x64）。
- 官网与四份更新清单均为 v0.4.1；Qoder Sites 镜像已下线（private，401）。
- 发布全自动：推 `v*` tag → Actions 四平台构建 → 建 Release → 清单回写 `main` → 触发 `pages.yml` 部署。
- 安装包未签名（SmartScreen / Gatekeeper 会提示），这是已知且接受的状态。

## 技术栈

- Electron 43.8.7 + Node.js（JavaScript），界面原生 HTML/CSS/JS，无框架。
- Flash 运行时 `@ruffle-rs/ruffle` nightly（Rust → WebAssembly），`postinstall` 时 vendor 到本地。
- 官网为纯静态站点，无构建步骤；打包用 electron-builder。

## 4399 兼容职责（skill：flash-4399-compat，已装入 ~/.dsh/skills）

- **两条路径**：离线单 SWF 走本地库（`localhost:<port>/play/:id`）；在线型（登录/存档/服务器数据）
  必须走网页浏览 webview，用真实 4399 origin 验证，**不能下载 SWF 判断**。
- **CORS**：上游已返回 `Access-Control-Allow-Origin` 时绝不追加 `*`（多值头会被浏览器拒绝 →
  卡在加载出错）；`server.js handleProxy` 用 `upstreamCors()` 保留上游头并缓存。
- **解析**：收集全部 `embed` / `object-movie`，跳过 `/objtest|checkflash|flashdetect/` 探针。
- **Ruffle AVM2 限制**：造梦西游等重 MMO 的完整玩法受 `#1065` / `#1009` / `#2032` 限制，
  能到标题屏但进不了玩法；如实报告，不在 Electron 壳层硬修，唯一杠杆是升级 Ruffle。
- 验证：`smoke.json` 的 guest 控制台 + `smoke-*.png` 截图；截图是唯一渲染证据。

## 开发与发布

```bash
npm ci
npm start                 # 开发运行
npm run dist:win          # 本机构建（CI 才是正式发布路径）
```

- 复现 harness、环境变量（`AP_DATA_DIR` / `AP_SMOKE*` / `AP_UPDATE_SOURCES`）见 HANDOFF 第 8 节。
- 发布步骤见 HANDOFF 第 6.3 节：`npm version X.Y.Z --no-git-tag-version` → 同步官网兜底版本与
  README → commit/push → `git tag` + push tag → 观察 Actions → 验证 8 资产与四通道清单。
- 关键坑：GitHub Pages 按提交 SHA 去重，清单必须经 `main` 部署；`GITHUB_TOKEN` 推送不触发
  工作流，所以发布任务显式 `gh workflow run pages.yml`。

## 硬约束

- 不打印、不提交令牌与 4399 测试密码；账号由项目所有者线下提供。
- 临时文件只放项目内 `.tmp*`；软件与缓存优先 D 盘。
- 国内 4399 不走代理；GitHub 走 `127.0.0.1:7890`；令牌用 `git credential fill` 获取，禁止回显。
- 不杀运行中的安装版（`D:\Flash Gamer\Flash Gamer.exe`），不删
  `%APPDATA%\Flash Gamer\FlashGamerData`；开发与安装版共享单实例锁。
- 不覆盖 `release/` 下的历史发布产物；不提交 `.qoder.site` 描述文件（含内部 ID）。
- 先 `git fetch` / rebase 再推送，保留远端手工修改；绝不 force push；未授权不 commit/push。
- 只把真实、最终、实际验证过的文件与截图当交付物。
