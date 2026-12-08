# 交接包：Flash Gamer 的 Skill 与 Agent

本目录是 2026-11-08 交接给 dsh（DeepSeek Harness）的项目专属 skill / agent 源文件，随仓库一起转移。换机器（或换 AI 宿主）时，把文件复制到对应的用户资源目录即可。

| 资产 | 类型 | 仓库内文件 | dsh 安装位置（本机已装） | Qoder 安装位置（原宿主） |
| --- | --- | --- | --- | --- |
| flash-4399-compat | Skill | `skills/flash-4399-compat/SKILL.md` | `D:\dsh\skills\flash-4399-compat\SKILL.md`（经 `~/.dsh/skills` 符号链接生效） | `D:\QoderData\.qoder\skills\flash-4399-compat\SKILL.md` |
| flash-4399-compat | Agent（便携定义） | `agents/flash-4399-compat.md` | 无独立 agent 文件格式；职责已并入 skill + 项目根 `AGENTS.md`，此文件留作参考 | `D:\QoderData\.qoder\agents\flash-4399-compat.md` |
| Flash 4399 兼容排查 | Agent（应用内定义） | `agents/Flash 4399 兼容排查.md` | 同上 | `D:\QoderData\.qoder\agents\Flash 4399 兼容排查.md` |

说明：

- dsh 的用户资源目录：全局准则 `~/.dsh/AGENTS.md`（本机 `C:\Users\Administrator\.dsh\AGENTS.md`），skills 在 `~/.dsh/skills`（符号链接到 `D:\dsh\skills`），每个 skill 一个目录一个 `SKILL.md`。
- dsh 目前没有公开的自定义 agent 文件格式（agents ledger 为空）；项目准则写在仓库根 `AGENTS.md`，dsh 打开本项目时自动读取，且优先于全局准则。
- Agent 依赖 `flash-4399-compat` skill 与 chrome-devtools MCP 插件；先装 skill，再启用 agent。
- 仓库是公开的：这里不包含 4399 测试账号密码，账号由项目所有者线下提供，禁止写入仓库或日志。
- 这些文件是 2026-11-08 的机器副本；后续如在机器上更新了 skill/agent，记得同步回本目录。
