# BHIL AI-First Development Toolkit

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh.md) | [Nederlands](README.nl.md) | [Русский](README.ru.md) | [한국어](README.ko.md)

**人类主导。AI 赋能。商业验证。**

> *"AI 辅助开发的瓶颈不是代码生成，而是规格说明的质量。"*

一个生产级方法论仓库，用于通过迭代冲刺构建 AI 原生应用，其中 AI 编码代理是主要实现者，人类是架构师、审查者和决策者。

**优化适用于：** Claude Code · RuFlo (Agentics Foundation) · RuVector · 构建 LLM 驱动应用的个人开发者

---

## 这个工具包是什么

这不是一组零散的模板。它是一个**内聚的方法论系统**，每个工件都被设计为在可追溯、机器可处理的链条中传递给下一个：

```
PRD (what) → SPEC (how) → ADR (why) → TASK (steps) → CODE → REVIEW → DEPLOY
     ↑                                                                      |
     └──────────────────── Sprint Retrospective ────────────────────────────┘
```

每个冲刺产生所有工件。每个工件携带可追溯 ID，将其链接到父级和子级。Claude Code 读取整条链。RuFlo 在链上编排代理。RuVector 在会话间维护持久记忆。

---

## 仓库结构

```
/
├── README.md                          ← 你在这里
├── CLAUDE.md                          ← Claude Code 项目配置
├── AGENTS.md                          ← 跨工具代理上下文（符号链接）
│
├── guides/                            ← 如何以及为什么 — 叙述性文档
│   ├── 00-getting-started.md          ← 5 分钟设置
│   ├── 01-methodology-overview.md     ← 核心理念与原则
│   ├── 02-artifact-chain.md           ← 工件如何连接和流动
│   ├── 03-sprint-workflow.md          ← 冲刺执行步骤
│   ├── 04-context-management.md       ← 防止上下文碎片化
│   ├── 05-ai-native-patterns.md       ← LLM 专属文档模式
│   ├── 06-solo-practitioner.md        ← 审查节奏和日常工作流
│   └── 07-ruflo-ruvector-setup.md     ← Agentics Foundation 集成
│
├── templates/                         ← 可复制填写的生产模板
│   ├── prd/PRD-TEMPLATE.md            ← 产品需求（按功能）
│   ├── spec/SPEC-TEMPLATE.md          ← 技术规格
│   ├── adr/
│   │   ├── ADR-TEMPLATE.md            ← 核心 ADR 模板（MADR 风格）
│   │   ├── ADR-MODEL-SELECTION.md     ← LLM 模型选择模板
│   │   ├── ADR-PROMPT-STRATEGY.md     ← 提示工程决策模板
│   │   └── ADR-AGENT-ORCHESTRATION.md ← 代理架构决策模板
│   ├── task/TASK-TEMPLATE.md          ← 可实现的任务单元
│   ├── sprint/SPRINT-PLAN-TEMPLATE.md ← 冲刺计划文档
│   ├── eval/EVAL-SUITE-TEMPLATE.yaml  ← LLM 评估配置
│   └── guardrails/GUARDRAILS-SPEC-TEMPLATE.md ← 安全规格
│
├── examples/                          ← 包含真实内容的已完成模板
├── .claude/                           ← Claude Code 配置
├── tools/                             ← 自动化脚本
└── .github/                           ← CI/CD 和 PR 模板
```

---

## 快速开始（5 分钟）

**步骤 1 — 用作 GitHub 模板**

```bash
git clone https://github.com/barryhurd/ai-first-toolkit.git my-project
cd my-project
```

**步骤 2 — 为你的项目初始化**

```bash
chmod +x tools/scripts/*.sh
./tools/scripts/init.sh "My Project Name" "TypeScript" "RAG chatbot for enterprise knowledge management"
```

**步骤 3 — 加载到 Claude Code**

```bash
claude
```

**步骤 4 — 开始你的第一个冲刺**

在 Claude Code 中输入：`Use the new-sprint skill to start Sprint 1`

---

## 工件可追溯系统

每个工件在其 YAML frontmatter 中携带一个**可追溯 ID**：

| 工件 | ID 格式 | 示例 |
|------|---------|------|
| 产品需求 | `PRD-NNN` | `PRD-001` |
| 规格说明 | `SPEC-NNN` | `SPEC-001` |
| 架构决策 | `ADR-NNN` | `ADR-003` |
| 任务 | `TASK-NNN` | `TASK-007` |
| 冲刺 | `S-NN` | `S-01` |
| 提示版本 | `PV-NNN` | `PV-002` |

链接是**非对称的** — 子级引用父级，父级列出子级。

---

## AI 原生 ADR 类别

**模型选择 ADR** — 记录 LLM 选择，包含基准分数、成本预测、延迟目标和重新评估触发器。参见 `templates/adr/ADR-MODEL-SELECTION.md`。

**提示策略 ADR** — 捕获提示方法（zero-shot、few-shot、CoT、RAG）、版本方案、评估数据集和质量阈值。参见 `templates/adr/ADR-PROMPT-STRATEGY.md`。

**代理编排 ADR** — 记录选择的编排模式（编排器-工作者、管道、集群、网格、分层）及其理由。参见 `templates/adr/ADR-AGENT-ORCHESTRATION.md`。

---

## 与 ADR 模块的关系

本工具包扩展了 [BHIL ADR Blueprint](../adr-ai-toolkit/)，增加了四个额外的流程模块。

---

## 关于

**作者：** Barry Hurd
**组织：** Barry Hurd Intelligence Lab (BHIL)
**标语：** 人类主导。AI 赋能。商业验证。

---

## 许可证

MIT License

Copyright (c) [2026] [BarryHurd.com]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

署名格式：*BHIL AI-First Development Toolkit by Barry Hurd (barryhurd.com)*
