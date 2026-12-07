# FDE AI 落地实战 Skill

一个跨平台通用的 Agent Skill，把《FDE：AI落地实战指南》（樊中恺，2026）的方法论封装成可复用工作流。遵循 [Agent Skills 开放规范](https://agentskills.io/specification)：目录名 = `name`，frontmatter 只用 `name` + `description` 两个必填字段，不含任何平台私有字段，因此同一份文件可被多个 Agent 平台直接加载。

## 它做什么

帮 AI 以资深 FDE（前置部署工程师）视角，指导企业 AI 项目从业务洞察 → 问题定义 → Demo 验证 → 技术方案 → 生产交付 → 组织采用的全流程。核心信条：**不接受需求，重新生产需求**。

## 目录结构

```
fde-landing/
├── SKILL.md                    # 主指令：触发路由 + 六阶段落地 SOP
├── references/
│   ├── methods.md              # 六阶段方法论详解（业务洞察/问题定义/Demo/生产/采用）
│   ├── tech.md                 # 技术选型：模型/RAG/提示词/智能体/成本三角
│   ├── communication.md        # 五类沟通：客户/业务方/技术方/组织
│   ├── industries.md           # 六大行业落地要点 + 完整案例复盘
│   ├── career.md               # 认知篇 + 成长路线 + 面试（CPDR）
│   └── insights.md             # 20 条高赞金句 + 五种死法 + 自检清单
└── assets/templates/
    ├── onepager.md             # 一页纸方案书
    ├── interview.md            # 客户访谈模板
    ├── demo.md                 # Demo 设计模板
    └── checklist.md            # 企业 AI 落地检查清单
```

采用**渐进式披露**：平台启动时只加载 `name`+`description`（约百来 token），命中任务时才加载 SKILL.md 正文，读 references/assets 是按需的——省上下文。

## 安装（选一个平台）

所有平台都是"把 `fde-landing` 这个文件夹放进对应 skills 目录"。**文件夹名必须保持 `fde-landing`**（与 frontmatter 的 `name` 一致）。

### Claude Code
- 项目级：`<项目根>/.claude/skills/fde-landing/`
- 个人级：`~/.claude/skills/fde-landing/`
- 调用：输入 `/fde-landing`，或直接描述任务（模型按 description 自动匹配）

### OpenAI Codex
- 项目级：`<项目根>/.agents/skills/fde-landing/`
- 个人级：`~/.agents/skills/fde-landing/`
- 调用：输入 `$fde-landing`，或 `/skills` 选择，或在对话中直接说"用 fde-landing 帮我..."
- 注意：官方 `skill-installer` 装到 `$CODEX_HOME/skills/`，手动放置以 `~/.agents/skills/` 为准；装完若没出现，重启 Codex

### DeepSeek Harness (dsh)
- 项目级：`<项目根>/.dsh/skills/fde-landing/`
- 共享级：`~/.agents/skills/fde-landing/`（dsh 会扫描此目录；也可用 dsh-agent-skills 插件接管）
- 调用：`/fde-landing`，或对话中说"用 fde-landing skill ..."
- 单文件上限 48 KiB —— 本 skill 的 SKILL.md 远低于此限

### Cursor / GitHub Copilot / Gemini CLI / OpenCode
这些平台都兼容 `.agents/skills/` 通用路径：
- Cursor：`.agents/skills/` 或 `~/.agents/skills/`
- Copilot (VS Code)：`.github/skills/` 或 `~/.copilot/skills/`
- Gemini CLI：`.gemini/skills/` 或 `~/.gemini/skills/`
- OpenCode：`.opencode/skills/` 或 `~/.config/opencode/skills/`

## 验证是否装好

1. 查看平台的 skill 列表（Claude Code `/skills`、Codex `/skills`），确认出现 `fde-landing`
2. 显式调用一次：`/fde-landing 我要落地一个企业 AI 项目，客户说想要聊天机器人`
3. 再用自然语言描述同类任务，确认模型会自动加载

如果没出现：确认文件名是 `SKILL.md`（Windows 注意别存成 `SKILL.md.txt`）、frontmatter 完整、`name` 与文件夹名一致，然后重启平台。

## 校验

```bash
skills-ref validate ./fde-landing
```

## 来源与许可

内容提炼自《FDE：AI落地实战指南》（樊中恺，2026）。方法论与金句版权归原作者所有，本 Skill 仅作个人学习与方法复用，请尊重原著版权。涉及具体工具/模型参数时以最新资料为准。
