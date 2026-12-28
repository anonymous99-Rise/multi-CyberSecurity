# multi-CyberSecurity 开发计划（Roadmap）

> 状态标注：📌 规划中 · 🚧 进行中 · ✅ 已完成 · 🤔 待决策
> 本文档记录 5.x 方向性规划；4.x 线的功能与修复见 [CHANGELOG.md](../CHANGELOG.md)。

## 5.x 方向

### 1. CLI 统一规划 📌（优先级高 —— 涉及本职工作）

- **现状**：入口分散——`cli.py`（audit / wxmini / java / mcp / redteam / jailbreak / skill export）与 `skill_query.py`（list-modules / search）各自为政，日常渗透工作流在 CLI 上没有一条贯通路径
- **目标**：统一命令树与输出风格，把本职高频动作（信息收集 → 漏洞验证 → 报告）沉进 CLI 一条链
- **待决策**：命令分组/别名策略；是否引入子命令插件机制；与 8 阶段流水线状态（SQLite）打通的深度

### 2. 记忆与知识库体系（claude-mem + Obsidian）📌（优先级高 —— 涉及本职工作）

- **claude-mem** 作为记忆规划体：会话记忆、工作状态、观察沉淀的统一入口
- **Obsidian 驱动**的项目级知识库 + 主知识库体系：衔接既有 vault（`00-INDEX` → 用户画像 / 项目库 / 流程规范 / 每日记录 / 每周复盘）
- **目标**：本职工作与框架演进共用一套「记忆 → 沉淀 → 检索 → 复用」闭环；框架不再各自为政地攒知识
- **待决策**：项目级 vault 与主 vault 的分工边界；哪些沉淀自动写入、哪些人工确认

### 3. Framework 瘦身 🤔（待决策）

- **现状**：`external/frameworks/` 已引入 ARTEX-Ultra（~17MB）与 artex-arsenal-kit（~9.6MB），`external/` 根还有 CyberStrikeAI 等大体积框架
- **顾虑**：对渗透本职而言，大而全的框架 submodule 是累赘（clone 体积 / CI checkout 时长 / 注意力分散）
- **备选方案**（5.x 前评估对 CI 时长与 clone 体验的影响）：
  - a. 保留但冻结：submodule 固定 pin 不跟随上游（sync 排除 `frameworks/`）
  - b. 降级为文档引用：移出 `.gitmodules`，README / EXTERNAL_SKILLS_ROUTING 留链接
  - c. 按需挂载：保留登记但默认不 init（`git submodule update --init` 按需拉取）
- **待决策**：每个框架单独拍板去留

### 4. 存量子仓库分类迁移 🚧（4.8 收尾项）

- frameworks / skills / knowledge / integrations 四类归档，方案见 [SUBMODULE_STRATEGY.md](../SUBMODULE_STRATEGY.md)「分类规划」表；发版后单独 PR 执行

## 已完成里程碑

- **v4.8.0**（2026-12-28）：子仓库自动化运维（404 自动修复 + 供应链门槛 / 滚动分支 / 防劫持）、`external/frameworks/` 新分类、README 重构 —— 详见 [CHANGELOG.md](../CHANGELOG.md)
