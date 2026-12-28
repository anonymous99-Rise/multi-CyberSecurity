# external/frameworks — AI 安全框架运行时及官方配套

本目录存放**自成体系的 AI 安全框架**：可独立部署运行的平台本体（HTTP API / Agent 运行时）及其官方配套套件。

| 子仓库 | 上游 | 定位 | 协议 |
|--------|------|------|------|
| [ARTEX-Ultra](./ARTEX-Ultra) | [markmini1234/ARTEX-Ultra](https://github.com/markmini1234/ARTEX-Ultra)（本地引用 anonymous99-Rise fork） | 自主渗透测试框架：Go 后端 + Next.js 前端，LLM 多智能体渗透 + 策略门控（每次工具调用可解释、可审计） | AGPL-3.0 |
| [artex-arsenal-kit](./artex-arsenal-kit) | [JoasASantos/artex-arsenal-kit](https://github.com/JoasASantos/artex-arsenal-kit) | ARTEX 官方升级套件：skills / custom-tools / MCP presets / hardening rules / stealth profiles / 跨平台安装器 | 见仓库 LICENSE |

> 与 `CyberStrikeAI`（存量，位于 `external/` 根，拟迁入本目录）同类：这类框架的技能包（如 `Skills20260809/`）按其 `skill("name")` 机制按需加载，不计入本仓库 199 技能口径（见根 README「技能口径」）。

## 约定

- 只引用不修改：不在子仓库内提交任何改动；定制需求走上游 PR 或本地补丁目录
- 上游 404 时由 `submodule-health-check.yml` 自动处置（fork 替换需人工审批；URL 替换后每周同步跟踪其默认分支 tip）
