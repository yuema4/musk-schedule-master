<div align="center">

# 马斯克日程管理专家 · Musk Schedule Master

> 你写周计划，我追着你执行。每天早上三个字：「今天干嘛？」
>
> *You write the weekly plan. I chase you to execute. Every morning, just ask: "What's up today?"*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Standard-green)](https://agentskills.io)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-blue)](https://skills.sh)
[![Multi-Runtime](https://img.shields.io/badge/Runtime-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20Hermes-blueviolet)](#安装--installation)

</div>

---

## 这是什么 / What is this

一个跨平台的 AI 每日督促系统，基于开放 [Agent Skills](https://agentskills.io) 协议，支持 Claude Code、Codex、Cursor、Hermes 等 50+ runtime。把 Obsidian 里的周计划变成一个追着你打卡的监工。

A cross-platform AI-powered daily accountability system built on the open [Agent Skills](https://agentskills.io) standard. Turns your Obsidian weekly plan into a supervisor that chases you to get things done. Supports 50+ runtimes including Claude Code, Codex, Cursor, and Hermes.

每天早上你问「今天干嘛」，它：
- 自动读你的 Obsidian 周计划
- 告诉你今天该做什么
- 回顾昨天完成了什么
- 在你拖延时给你马斯克式的直拳提醒

*Every morning when you ask "What's up today?", it:*
- *Reads your Obsidian weekly plan automatically*
- *Tells you what needs to be done today*
- *Reviews what you completed yesterday*
- *Gives you Musk-style tough love when you're procrastinating*

**不是日程管理工具——是让你动起来的工具。**
*Not a calendar app — a tool to get you moving.*

---

## 效果示例 / Demo

### 每日早报 / Daily Morning Briefing

```
用户：今天干嘛？
User: What's up today?

【马斯克日程管理专家】25周 · 6/24 周三
[Musk Schedule Master] Week 25 · Wed 6/24

📅 昨天（周二）/ Yesterday (Tue)：
- ✅ 项目B扫尾+杂活 / Project B wrap-up

📋 今天（周三）/ Today (Wed)：
| 下午 | 项目C剪辑+发布 / Project C edit+publish |

🎯 本周进度 / Weekly Progress：
| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
| ✅ | ✅ | ← You | ⬜ | ⬜ | ⬜ | ⬜ |

💡 行动指南 / Action Guide：
项目C你已经知道怎么做了。先把时间线拉出来，看看有多少条素材。
You know what to do with Project C. Just pull up the timeline and check your footage.
```

### 烂开始 / "Rotten Start"

```
用户：我有点执行无力，不想做这件事，想拖延。
User: I have zero motivation. I just want to procrastinate.

马斯克日程管理专家 / Musk Schedule Master：
好，上烂开始。
Alright, time for a "Rotten Start."

打开剪辑软件，找到项目文件夹，让缩略图出现在屏幕上。
就这一步。打开它，看到那些素材。就这么多。
Open your editing software. Find the project folder. 
Let the thumbnail appear on screen. 
Just this one step. Open it. See the footage. That's it.
```

### 启动困难 / Startup Paralysis

```
用户：我最近启动困难，不想动。
User: I can't seem to start anything lately.

马斯克日程管理专家 / Musk Schedule Master：
你当然不想动。项目在你脑子里已经变成了恐怖故事——
越大越不想碰。但你缺的不是能力，是第一个动作。
现在打开剪辑软件。就这一个动作。打开就行。别想别的。

Of course you don't want to. The project has become a horror story in your head —
the bigger it gets, the less you want to touch it. 
But you're not lacking ability — you're lacking the first move.
Now open your editing software. Just that one action. Open it. Don't think about anything else.
```

---

## 六大核心能力 / Six Core Capabilities

| # | 能力 / Capability | 怎么用 / How to use |
|---|---|---|
| 1 | **每日早报**<br>*Daily Briefing* | 早上问「今天干嘛」→ 回顾昨天 + 今日任务 + 进度条 + 行动指南<br>*Ask "What's up today?" → yesterday review + today's tasks + progress bar + action guide* |
| 2 | **目标拆解**<br>*Goal Decomposition* | 「这个拆一下」→ 大任务拆小步骤，马斯克第一性原理追问<br>*"Break this down" → decompose big tasks, Musk first-principles questioning* |
| 3 | **日程排期**<br>*Schedule Planning* | 「帮我排下周」→ 口述排期，自动填入周计划表格<br>*"Plan next week" → dictate your schedule, auto-fill the weekly calendar* |
| 4 | **启动困难**<br>*Startup Mode* | 「不想动」→ 马斯克直拳模式，不哄，直接指问题<br>*"Don't feel like it" → Musk-style straight talk, no sugar-coating* |
| 5 | **日程提醒**<br>*Schedule Reminders* | 「明天下午3点看牙医」→ 第二天早报自动出现<br>*"Dentist tomorrow at 3pm" → auto-appears in tomorrow's briefing* |
| 6 | **烂开始**<br>*Rotten Start* | 「卡住了」→ 只给30秒能完成的最小动作，先动起来<br>*"I'm stuck" → gives you one 30-second micro-action to break the freeze* |

---

## 安装 / Installation

本 skill 基于开放的 [Agent Skills](https://agentskills.io) 协议，可在任何 skills-compatible 的 AI agent runtime 中运行（Claude Code、Codex、Cursor、Hermes、OpenClaw、CodeBuddy、Gemini CLI 等 50+ runtime）。

*Built on the open [Agent Skills](https://agentskills.io) standard. Works with any skills-compatible runtime (Claude Code, Codex, Cursor, Hermes, OpenClaw, CodeBuddy, Gemini CLI, and 50+ more).*

### 方式一：一行命令 / Method 1: One-Line Install（推荐 / Recommended）

```bash
npx skills add <你的GitHub用户名>/musk-schedule-master
```

通用 CLI 安装器（[vercel-labs/skills](https://github.com/vercel-labs/skills)，支持 55+ runtime）会自动识别当前 runtime 并把 skill 放到正确目录。需要指定 runtime 时加参数：

*The universal CLI installer auto-detects your runtime. Specify a runtime if needed:*

```bash
npx skills add <username>/musk-schedule-master -a claude-code
npx skills add <username>/musk-schedule-master -a codex
npx skills add <username>/musk-schedule-master -a cursor
```

### 方式二：手动安装 / Method 2: Manual Install

| Runtime | 安装路径 / Install Path |
|---|---|
| Claude Code | `~/.claude/skills/musk-schedule-master/` |
| Codex | `~/.codex/skills/musk-schedule-master/` |
| Cursor | `~/.cursor/skills/musk-schedule-master/` |
| Hermes Agent | 把 SKILL.md 放到其 skills 目录 / *Place SKILL.md in its skills directory* |

### 三步上手 / 3-Step Quick Start

**Step 1：安装 Skill**（选上面任一方式）/*Install the skill (choose any method above)*

**Step 2：在 Obsidian 建周计划** / *Create a weekly plan in Obsidian*

在 `5-日程管理/2-每周计划/` 下创建周计划文件，包含日历表格：

*Create a weekly plan file under `5-日程管理/2-每周计划/` with a calendar table:*

```markdown
## 📅 本周日历 / Weekly Calendar（6/8 - 6/14）

|        | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
| ------ |:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Morning** |      |      |      |      |      |      |      |
| **Afternoon** | Task A |      | Task B |      |      |      |      |
| **Evening** |      |      |      |      |      |      | Rest |
```

文件命名 / *File naming*：`[周数] 每周PLAN.md`（如 / *e.g.* `2625 每周PLAN.md`）

**Step 3：每天早上说** / *Every morning, just say:*

> **「今天干嘛？」/ "What's up today?"**

---

### 搭配 elon-musk-skill / With elon-musk-skill（推荐 / Recommended）

```bash
npx skills add alchaincyf/elon-musk-skill
```

装上后自动获得 / *Automatically unlocks:*：
- 目标拆解时：第一性原理 + 五步算法追问 / *First principles + 5-step algorithm during goal decomposition*
- 启动困难时：马斯克直拳人格 / *Musk-style straight talk during startup paralysis*
- 排期时：批量处理 + 白痴指数检查 / *Batch processing + idiot index checks during scheduling*

**不装也能用，装了更强。** / *Works without it. Works better with it.*

---

## 文件结构 / File Structure

```
musk-schedule-master/
├── README.md          # 你正在看的 / You're reading it
├── SKILL.md           # 核心技能文件 / Core skill file
├── LICENSE            # MIT
└── examples/
    └── demo-conversation.md  # 更多对话示例 / More conversation examples
```

---

## 技术依赖 / Tech Dependencies

**零。** / *Zero.*

马斯克日程管理专家用 AI agent 原生的文件读写能力直接操作 Obsidian 的 `.md` 文件，不绑定任何特定平台。不需要插件、不需要 API、不需要数据库。

*Uses the AI agent's native file read/write capabilities to directly work with Obsidian `.md` files. Platform-agnostic. No plugins, no APIs, no databases required.*

```
Obsidian 仓库 = 一个文件夹 / Obsidian vault = a folder
周计划 = 文件夹里的 .md 文件 / Weekly plan = .md files in that folder
马斯克日程管理专家 = 读那个文件 → 解析表格 → 报给你
Musk Schedule Master = read file → parse table → report to you
```

---

## 谁适合用 / Who Is This For

- 内容创作者，需要被追着打卡 / *Content creators who need accountability*
- 知道自己要做什么但总是拖延的人 / *People who know what to do but always procrastinate*
- 有 Obsidian 周计划习惯，需要执行层助力的创作者 / *Obsidian weekly planners who need execution-layer support*
- 想体验最简单 AI 日程管理方案的用户 / *Anyone who wants the simplest AI schedule management experience*

---

## 与 elon-musk-skill 的关系 / Relationship with elon-musk-skill

| Skill | 角色 / Role | 关系 / Relationship |
|---|---|---|
| musk-schedule-master | 监工 / 执行层<br>*Supervisor / Execution Layer* | 每天追你打卡<br>*Chases you daily* |
| elon-musk-skill | 军师 / 战略层<br>*Strategist / Strategy Layer* | 目标拆解 + 启动困难时介入<br>*Goal decomposition + startup intervention* |

**监工 + 军师 = 完整执行系统。** / *Supervisor + Strategist = Complete Execution System.*

---

## License

MIT © 2026 夏哥研究室

---

<div align="center">

**你写周计划，我追着你执行。**

*You write the plan. I chase you to execute.*

</div>
