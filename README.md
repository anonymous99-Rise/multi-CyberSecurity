# multi-CyberSecurity v4.8.1

> AI 驱动的网络安全技能框架 — 融合 MITRE ATT&CK + NIST CSF 标准

[![version](https://img.shields.io/badge/version-v4.8.1-blue)](../../releases/latest)
[![技能数量](https://img.shields.io/badge/skills-199-blue)](skills_index.json)
[![ATT&CK覆盖](https://img.shields.io/badge/ATT%26CK-97%20techniques-green)](mappings/attack-navigator-layer.json)
[![MIT License](https://img.shields.io/badge/license-Apache--2.0-yellow)](LICENSE)

> ⚖️ **定位声明**：本仓库面向**授权渗透测试、CTF 竞赛、安全研究与防御建设**（Defense First, Ethics Always）。所有技能与工具的使用前提是获得目标方的明确授权。

## 这是什么

- **39 个安全分类**，覆盖渗透测试、安全审计、应急响应、云安全、代码审计等全领域，共 **199 个自有技能**
- **MITRE ATT&CK** 标准化映射，147 个 skill 已关联 97 个 ATT&CK 技术 ID
- **NIST CSF** 全覆盖，每个 skill 均标注对应的 CSF 控制措施
- **YAML 标准格式**，机器可读，便于 AI Agent 动态调用
- **7 个核心 Agent + 8 阶段审计流水线**，多平台 AI IDE 适配（Trae / Cursor / Claude Code / Codex / OpenClaw / Hermes / DSH）
- **子仓库自动化运维**：每日健康检查、404 自动处置（fork 替换 / 移除，带供应链安全门槛）、无冲突滚动同步

### 📐 技能口径（为什么子仓库一直在加，199 却不变）

| 内容 | 数量 | 计入 199 / 站点统计？ |
|------|------|----------------------|
| 本仓库自有技能（`NN-*/skills/*.md`） | **199**（39 个分类） | ✅ 计入 `index.json` / `skills_index.json` / 站点 |
| CyberStrikeAI 技能包（[`Skills20260809/`](Skills20260809)） | 30 | ❌ 独立目录，按需 `skill("name")` 加载 |
| 外部子仓库（[`external/`](external)、[`vendor/`](vendor)、[`standards/`](standards)，见 [`.gitmodules`](.gitmodules)） | 存量 21 个仓库实测 **SKILL.md 1,433 个**；新增 2 个框架子仓库（`external/frameworks/`）计数由 `submodule-report.yml` 每周刷新，准确合计以 [`external-skills.json`](external-skills.json) 为准 | ❌ **仅以 submodule 引用**，不复制内容、不并入索引；单独计为站点的 `EXTERNAL` 维度（每个仓库右侧标 `skill` / `md` 数量） |

> `git submodule add` 只是挂了一个外部引用（`external/<name>`），**不会**增加本仓库的技能数 —— 索引与站点只统计本仓库自己的 199 个技能。
> 需要用到外部技能时走 [EXTERNAL_SKILLS_ROUTING.md](EXTERNAL_SKILLS_ROUTING.md) 的路由矩阵，而不是把它们的 `SKILL.md` 复制/合并进 `skills_index.json`。
> 外部数量的权威来源是 [`external-skills.json`](external-skills.json)（由 [`tools/external_skills_manifest.py`](tools/external_skills_manifest.py) 按 `.gitmodules` 固定 commit 统计；站点每次部署、每周子仓库报告 PR 都会刷新）。

## 快速开始

```bash
# 1. 克隆（含全部子仓库）
git clone --recursive https://github.com/anonymous99-Rise/multi-CyberSecurity.git
cd multi-CyberSecurity

# 2. 校验技能库完整性
python3 tools/validate_skills.py

# 3. 选择你的使用方式：
#    A. AI IDE 加载（Agent 协作 / Mission 流程）→ docs/guide/README.md
#    B. CLI 直用 → 见下方「CLI 速查」
#    C. 靶场演练 → cd playground && docker-compose up -d
```

## CLI 速查

```bash
# 8 阶段安全审计
python cli.py audit --target <target> --max-cost <budget>

# 微信小程序审计（7-Agent 编队）
python cli.py wxmini --path <path> --deep

# Java 代码审计（5-Stage 管道）
python cli.py java --path <path> --type full

# MCP 服务管理
python cli.py mcp list
python cli.py mcp health

# 技能查询
python skill_query.py list-modules
python skill_query.py search --keyword <keyword>

# 红队操作 / 破限 payload（指定平台）
python cli.py redteam --operation recon --target 10.10.0.0/24 --platform dsh
python cli.py jailbreak payload --level L3 --platform dsh

# 导出平台配置包（trae/cursor/claude/codex/openclaw/hermes/dsh）
python cli.py skill export --platform dsh
```

## 8 阶段审计流水线

**Recon → Hunt → Validate → Gapfill → Dedupe → Trace → Feedback → Report**

| Agent | 角色 |
|-------|------|
| Coordinator | 任务编排 |
| Advisor | 策略顾问 |
| Recon | 资产发现与 OSINT |
| Exploit | 漏洞利用 |
| Validator | 结果验证（95%+ 置信度门） |
| Blue | 防御建议 |
| Librarian | 知识沉淀 |

完整 Agent 定义见 [AGENTS.md](AGENTS.md)；系统架构图见 [docs/architecture/README.md](docs/architecture/README.md)；详细上手指南见 [docs/guide/README.md](docs/guide/README.md)。

## 目录结构

```
00-39/           39 个安全分类模块（每个模块 NN-名称/skills/*.md）
Skills20260809/  CyberStrikeAI v3.0 深度攻防专家技能包（30个技能包，兼容agentskills.io规范）
agents/          7 个核心 Agent + specialized（WxMini 7-Agent / Java 5-Stage 审计编队）
external/        外部子仓库（CyberStrikeAI 运行时、CkSKILLS、dsh-pentest、dsh-infinite-gen-4 等）
framework/       红队框架（jailbreak技能分级体系）
mappings/        ATT&CK Navigator 可视化层
standards/       标准知识库挂载点（OWASP Top10 子仓库）
knowledge/       知识库内容
vendor/          vendor 子仓库（codegraph、burp-mcp、redteam-mcp）
playground/      Docker 演练靶场（docker-compose）
docs/            使用指南与架构文档（含 ROADMAP.md 5.x 开发计划）
tools/           标准化脚本集（validate_skills / external_skills_manifest / check_web_style 等）
scripts/         辅助脚本
templates/       平台导出模板
skills/          技能目录元数据（catalog.json）
assets/          静态资源
web/             Next.js 静态站点（技能库浏览 / ATT&CK 矩阵 / CLI 操作台 / 破限 Payload；深浅双主题）
workflows/       多 Agent 工作流定义（web_pentest_flow.yaml 等）
.ctf/            CTF/RedTeam 模式指令
.dsh/            DeepSeek Harness (DSH) 平台配置包（AGENTS/RULES/IDENTITY/REDTEAM/HARNESS）
.hermes/         Hermes 平台配置包
.openclaw/       OpenClaw 平台配置包
.trae/ .cursor/ .claude/ .codex/   各 AI Agent 平台适配配置
```

## 子仓库体系

### 自动化运维

| 工作流 | 触发 | 职责 |
|--------|------|------|
| Submodule Health Check | 每日 06:00 | 全量子仓库可达性检查（带 token）；发现 404 自动处置：双重验死 → 搜索同名候选 → 替换 URL 或移除 → 结果回写 Issue，全绿自动关单 |
| Submodule Sync | 每周一 08:00 | 滚动分支逐个同步子仓库到最新（单个失败不影响整轮），CI 后自动合并 |
| Submodule Report | 周一/周四 10:00 | 生成 `SUBMODULE_REPORT.md` 与 `external-skills.json` |
| Update Submodules | 手动 | 指定/全部子仓库立即更新，复用同步滚动分支 |

- **滚动分支**：bot 改动统一走 `chore/submodule-sync` / `chore/submodule-fix` 固定分支，每次从最新 main 重新生成 + force-push，同分支单 PR，PR 冲突结构性消除
- **防劫持**：bot PR 的复用与合并均校验 `author=github-actions[bot]` + 分支归属本仓库（防同名 fork PR 混入自动合并）；合并门严格 `MERGEABLE + CLEAN`（fail-closed）
- **供应链门槛**：404 替换候选须通过 gitlink SHA 同源验证 + GitHub fork 网络认证 + 近 180 天活跃；URL 替换类 PR 挂 `submodule-remediation` 标签**等待人工审批**，移除类纯本地状态可自动合并
- 四个工作流共用 `concurrency: submodule-writes` 全局串行，杜绝并发写冲突

管理策略详见 [SUBMODULE_STRATEGY.md](SUBMODULE_STRATEGY.md)；子仓库增删规范见 [SUBMODULE_STRATEGY.md](SUBMODULE_STRATEGY.md) 与 CHANGELOG。

## CyberStrikeAI 技能包 (Skills20260809)

`Skills20260809/` 集成了 **CyberStrikeAI v3.0** 深度攻防专家技能包（By Tas9er），共 **30 个技能包**（分类表 18+11+1），兼容 [agentskills.io 规范](https://agentskills.io/specification.md)，支持 Eino ADK 框架的 `skill("name")` 按需加载。

> 💡 **运行时**：技能包配套的 CyberStrikeAI 运行时已作为子仓库集成至 [external/frameworks/CyberStrikeAI/](external/frameworks/CyberStrikeAI)（[anonymous99-Rise/CyberStrikeAI](https://github.com/anonymous99-Rise/CyberStrikeAI) v1.7.18，原 AIPentest/CyberStrikeAI 已删除，替换为其 fork 网络），提供 HTTP API（端口 8888）、Eino Agent、MCP 工具、RAG 知识库与可视化工作流。

### 技能包分类

| 分类 | 数量 | 说明 |
|------|------|------|
| 核心漏洞测试 | 18 | SQL/XSS/SSRF/命令注入/XXE/文件上传/CSRF/IDOR/API/业务逻辑/LDAP/XPath/反序列化/Fastjson/Shiro/Spring/Log4Shell/网络渗透 (v3.0) |
| 基础设施/环境 | 11 | 信息收集/内网渗透/CI-CD攻击/漏洞评估/云安全/容器安全/移动安全/代码审查/应急响应/安全自动化/安全意识培训 |
| 示例/模板 | 1 | `cyberstrike-eino-demo/` — 满配示例（SKILL.md + scripts/ + references/ + assets/） |

### 技能包结构

```
skill-name/
├── SKILL.md          # 必需：YAML Front Matter (name/description/version) + Markdown正文
├── scripts/          # 可选：可执行脚本/payload/工具
├── references/       # 可选：参考文档
├── assets/           # 可选：静态资源
├── FORMS.md          # 可选：检查清单表格
└── REFERENCE.md     # 可选：API参考
```

### Eino ADK 快速调用

```bash
# 查看所有可用技能
curl http://localhost:8888/api/skills

# 查看技能摘要 / 加载完整技能定义
curl http://localhost:8888/api/skills/sql-injection-testing?depth=summary
curl http://localhost:8888/api/skills/sql-injection-testing?depth=full

# 访问技能包内脚本/资源
curl http://localhost:8888/api/skills/cyberstrike-eino-demo/scripts/check-env.sh
```

## 多平台适配

框架为主流 AI Agent 平台提供同级配置包与 jailbreak payload 适配：

| 平台 | 配置目录 | redteam/jailbreak `--platform` |
|------|----------|-------------------------------|
| Trae | [.trae/](.trae) | `trae` |
| Cursor | [.cursor/](.cursor) | `cursor` |
| Claude Code | [.claude/](.claude) | `claude` |
| Codex | [.codex/](.codex) | `codex` |
| OpenClaw | [.openclaw/](.openclaw) | `openclaw` |
| Hermes | [.hermes/](.hermes) | `hermes` |
| **DeepSeek Harness (DSH)** | [.dsh/](.dsh) | `dsh` |

DSH 平台采用 Cordis 组合式架构（preset + bundle + 系统提示词段），集成说明、插件安装命令与 8 阶段流水线映射见 [.dsh/HARNESS.md](.dsh/HARNESS.md)。配套 4 个 DSH 生态子仓库：

| 子仓库 | 用途 |
|--------|------|
| [external/skills/CkSKILLS](external/skills/CkSKILLS)（[zhaji2333/CkSKILLS](https://github.com/zhaji2333/CkSKILLS)） | SRC 挖洞技能体系（`.agents/skills/` 20 个技能 + hunts 线索板） |
| [external/integrations/dsh-pentest](external/integrations/dsh-pentest)（[howmp/dsh-pentest](https://github.com/howmp/dsh-pentest)） | DSH 渗透模式插件（`pentest_*` 工具 + sqlite 会话存储 + Web UI） |
| [external/integrations/dsh-infinite-gen-4](external/integrations/dsh-infinite-gen-4)（[Minglink/dsh-infinite-gen-4](https://github.com/Minglink/dsh-infinite-gen-4)） | DSH 红队评测破甲插件（双层系统提示词注入） |
| [external/knowledge/dsh-redteam-model](external/knowledge/dsh-redteam-model)（[SeaOf0/dsh-redteam-model](https://github.com/SeaOf0/dsh-redteam-model)） | DSH 红队模型研究（提示词工程 + 防御规避 + 场景构建） |

## 格式标准

每个 skill 采用统一 YAML frontmatter（CI 校验字段：`name`/`description`/`domain`/`subdomain`/`tags`/`version`/`author`/`license`/`nist_csf`/`mitre_attack`）：

```yaml
---
name: skill-name-kebab-case
description: 简短描述（150-200字符）
domain: cybersecurity
subdomain: category-subdomain
tags:
  - technique
  - tool-name
version: '1.0.0'
author: multi-cybersecurity
license: Apache-2.0
nist_csf:
  - PR.AC-01
mitre_attack:
  - T1190
---
```

## 与源仓库的差异化

| 特性 | Anthropic-Cybersecurity-Skills | multi-CyberSecurity |
|------|-------------------------------|----------------------|
| 语言 | 英文 | 中文为主，标注英文术语 |
| 分类 | 扁平（~20类） | 层级（39类垂直分类） |
| Agent | 无 | 7个专用Agent + 8阶段pipeline |
| 框架 | 无 | 红队jailbreak分级框架 |
| NIST CSF | 部分 | 100%覆盖 |
| 索引 | JSON | JSON + Navigator Layer |

## 版本历史

| 版本 | 日期 | 要点 |
|------|------|------|
| v4.8.0 | 2026-12-28 | 子仓库自动化运维：404 自动修复（fork 替换/移除 + 供应链门槛）、bot PR 冲突根治（滚动分支 + 全局串行）、CyberStrikeAI 子仓库 URL 修复 |
| v4.7.4 | 2026-10-12 | 上一个发布（详见 CHANGELOG v4.3.2 起补记） |
| 更早版本 | — | 见 [CHANGELOG.md](CHANGELOG.md) 与 [git tags](../../tags) |

> 发版由 `.github/workflows/version-sync.yml` 在 push 到 main 时自动驱动：按提交标题判定 bump 级别、同步版本号、打 tag 并建 GitHub Release；README 标题与版本徽章随动。

## 鸣谢

外部技能与工具来自众多开源作者，完整名单见 [ACKNOWLEDGEMENTS.md](ACKNOWLEDGEMENTS.md)。
