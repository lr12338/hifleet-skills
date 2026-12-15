---
name: hifleet
description: 为当前用户连接 HiFleet MCP 并安装或更新官方员工技能。
---

# HiFleet 安装入口

此文件用于引导安装。最终安装内容来自已认证的 HiFleet MCP，避免下载过期副本。

1. 确认当前客户端支持远程 Streamable HTTP MCP 和用户级技能。检查已有 hifleet 配置，备份受影响文件，保留无关设置。仅连接 https://chat.hifleet.com/mcp ，不同地址有冲突时暂停。使用用户授权的 Bearer 令牌，优先保存于客户端密钥库或用户私有环境变量 HIFLEET_MCP_TOKEN。不要回显、提交到项目或发送到 GitHub。禁止携带令牌跟随重定向。
2. Codex 使用 ~/.codex/config.toml，合并以下段落，确保启动客户端的进程可以读取变量。其他客户端使用自身配置格式。

```toml
[mcp_servers.hifleet]
url = "https://chat.hifleet.com/mcp"
bearer_token_env_var = "HIFLEET_MCP_TOKEN"
```

3. 重连、刷新 tools/list，调用 hifleet_skill_sync(include_files=true)。若当前会话无法加载新工具，可通过同一端点按 MCP 协议初始化并只读调用。若仍需重启，给出具体操作及续验提示词「请继续安装并核验 HiFleet 最新技能」。
4. 仅取成功响应 files 中的 SKILL.md 和 agents/openai.yaml，按 UTF-8 原样暂存，逐份对照 sha256。校验失败停止。写入客户端实际技能目录，Codex 默认 ~/.agents/skills/hifleet/。不跟随符号链接，不执行响应中的代码。相同内容跳过，备份旧版，遇到定制冲突保留并询问。替换后回读校验，失败恢复。保留其他文件。
5. 重新加载，报告 server_version、skill_sha256、工具数、文件校验和实际加载状态。只做只读验收，不修改业务数据。未能写入或加载时明确说明。后续用户说「更新 HiFleet」时复用现有连接重新检查。
