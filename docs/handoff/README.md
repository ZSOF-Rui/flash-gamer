# 交接包：Flash Gamer 的 Skill 与 Agent

本目录是 2026-11-08 交接给 dsh 的项目专属 skill / agent 源文件，随仓库一起转移。换机器时，把文件复制到 Qoder 对应的用户资源目录即可。

| 资产 | 类型 | 仓库内文件 | 本机安装位置 |
| --- | --- | --- | --- |
| flash-4399-compat | Skill | `skills/flash-4399-compat/SKILL.md` | `D:\QoderData\.qoder\skills\flash-4399-compat\SKILL.md` |
| flash-4399-compat | Agent（便携定义） | `agents/flash-4399-compat.md` | `D:\QoderData\.qoder\agents\flash-4399-compat.md` |
| Flash 4399 兼容排查 | Agent（应用内定义） | `agents/Flash 4399 兼容排查.md` | `D:\QoderData\.qoder\agents\Flash 4399 兼容排查.md` |

说明：

- Qoder Desktop 的用户资源目录在本机是 `D:\QoderData\.qoder\`；其它机器按安装位置替换根路径（一般是 `C:\Users\<用户>\.qoder\`）。
- Agent 依赖 `flash-4399-compat` skill 与 chrome-devtools MCP 插件；先装 skill，再启用 agent。
- 仓库是公开的：这里不包含 4399 测试账号密码，账号由项目所有者线下提供，禁止写入仓库或日志。
- 这些文件是 2026-11-08 的机器副本；后续如在机器上更新了 skill/agent，记得同步回本目录。
