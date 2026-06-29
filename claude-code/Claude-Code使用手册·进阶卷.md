# Claude Code 使用手册 · 进阶卷

> **从熟练用户到顶尖。** 本卷接续 [《基础卷》](./Claude-Code使用手册.md)，专攻拉开差距的高阶能力：CLAUDE.md 工程、Skills、Subagents、Hooks、MCP 接入、**Agent SDK 开发**、无人值守自动化、成本与可靠性、团队 Plugins 治理与安全。
>
> ⚠️ **时效性**：Claude Code 发版极快（命令、SDK、配置格式变动频繁）。本卷讲**方法与架构**为主，凡涉及具体包名/命令/接口，**以 [code.claude.com/docs](https://code.claude.com/docs) 当前文档为准**。本卷数据核对于 2026 年 6 月。
>
> 📖 **图例**：⚠️ 警告 ｜ 💡 经验 ｜ 🔒 安全 ｜ 📖 概念 ｜ ⭐ 重点 ｜ ⌨️ 命令 ｜ 🌏 国内提示 ｜ 🗓 时效要点。（本卷沿用基础卷图例，新增 🔒/🗓，去掉 ✅ 成功演示——本卷不涉及。）

---

## 目录

0. [先读：顶尖 Claude Code 用户做对了什么](#0-先读顶尖-claude-code-用户做对了什么)
1. [CLAUDE.md 工程：把家规做成系统](#1-claudemd-工程把家规做成系统)
2. [Skills：把私货变成它的本能](#2-skills把私货变成它的本能)
3. [Subagents：分身，各干各的](#3-subagents分身各干各的)
4. [Hooks：把规矩变成它绕不过去的护栏](#4-hooks把规矩变成它绕不过去的护栏)
5. [MCP：接外部工具与真实数据](#5-mcp接外部工具与真实数据)
6. [Agent SDK：把 Claude Code 当零件造智能体](#6-agent-sdk把-claude-code-当零件造智能体)
7. [无人值守：Headless、自动化与 CI](#7-无人值守headless自动化与-ci)
8. [成本、速度与可靠性](#8-成本速度与可靠性)
9. [质量保障：评审、测试、回退](#9-质量保障评审测试回退)
10. [团队 Plugins 治理与安全](#10-团队-plugins-治理与安全)
11. [心法、命令速查与术语表](#11-心法命令速查与术语表)

---

## 0. 先读：顶尖 Claude Code 用户做对了什么

基础卷让你会用 Plan Mode、权限三档（每步都问 / `acceptEdits` / Auto Mode，见基础卷 §4）和 CLAUDE.md；本卷让你把 Claude Code 从「随手帮你改两个文件」升级成「**长期、可控、可规模化、能进团队与流水线地替你干活**」。顶尖用户的差别集中在五点：

1. **把规矩做成系统**：CLAUDE.md 分层 + Skills 沉淀 + Hooks 护栏，而不是每次对话重复交代。
2. **管好上下文与分工**：Subagents 隔离苦力，主对话保持干净。
3. **接上真实系统**：用 MCP 让它读真实数据干活，而非凭空编。
4. **会写代码驱动它**：用 **Agent SDK** 把它的循环嵌进自己的程序，造真正的智能体。
5. **有兜底机制**：Git + 测试 + 评审 + 备份通道，不靠「AI 写的应该没问题」。

> 📖 **一句话心智**：**AI 是放大器**——好流程被放大成高效，烂流程被放大成灾难。本卷讲的就是「好流程」。

---

## 1. CLAUDE.md 工程：把家规做成系统

📖 基础卷讲了「在项目根目录写一份 CLAUDE.md」。顶尖用法是**分层**：

| 层 | 位置 | 管什么 |
|---|---|---|
| **用户级** | `~/.claude/CLAUDE.md` | 你个人的全局偏好（跨所有项目，如「注释用中文、先解释再改」） |
| **项目级** | 项目根 `CLAUDE.md` | 本项目技术栈、改动规矩、风格、口径（**进 Git、团队共享**） |
| **子目录级** | 子目录里的 `CLAUDE.md` | 某模块的局部约定（前端/后端各一份） |

**写好的原则**：

- **短、具体、可执行**：一条一个意图，像给新同事的 checklist。
- **给反例**：贴一小段「❌ 不要这样」比一堆抽象规矩管用。
- **引用别堆砌**：可用 `@路径` 把外部文档/规范引进来（如 `@docs/api-conventions.md`），别把长文糊进正文。
- **当代码维护**：进 Git、可 review、可回滚。它哪次跑偏，先想「是不是家规没写清」，补一条比骂它有用。

⌨️ **排查家规没生效？** 用 **`/memory`** 直接**打开/编辑各层 CLAUDE.md、管理自动记忆**，核对到底写了什么；想看「这次上下文实际加载了什么」用 **`/context`**。两者配合，哪条家规没生效、被谁盖掉，便能定位。

> 💡 **最大杠杆**：把「踩过的坑、统一的约定」沉淀进项目 CLAUDE.md，新人和 AI 一进项目就守规矩，不必口口相传。

---

## 2. Skills：把私货变成它的本能

📖 **Skill** 是一个 `.claude/skills/<名字>/SKILL.md`（可附脚本和资源），描述「**某类活该怎么干**」。和 CLAUDE.md 始终在线不同，**Skill 平时不占上下文，它判断需要时才加载**（渐进式披露），更省 token、能承载更复杂的流程。

一个 Skill 长这样：

```markdown
---
name: api-endpoint
description: 在本项目新增一个接口时的标准流程（涉及加 API/路由时用）
---

# 新增接口的标准步骤
1. 在 routes 注册路由，入参用统一校验。
2. 业务逻辑放 service 层，不要写在控制器里。
3. 统一 JSON 返回格式 { code, msg, data }。
4. 加一个最小单元测试覆盖正常 + 异常路径。
5. 更新 docs/api.md。
```

- **CLAUDE.md vs Skill 怎么分**：**CLAUDE.md 管「红线与风格」**（始终生效的硬约束）；**Skill 管「某类活怎么干」**（按需调用的操作手册/SOP）。
- **可带脚本**：Skill 目录里可放 `.py`/`.sh` 等，让它执行固定流程的工具，而不是每次重写。
- **可分发**：Skill 随项目进 Git，或通过 Plugin 在团队内分发（§10）。

> 💡 **判断标准**：一条规则**每次都该守** → CLAUDE.md；**只有干某类活时才需要的一套步骤** → Skill。

---

## 3. Subagents：分身，各干各的

📖 **Subagent（子代理）** 开**自己独立的上下文窗口**，替主对话分担一块活，干完把结果交回来。好处是**主对话不被脏活淹掉**。

- **怎么用**：`/agents` 创建/管理；或在对话里直接说「派一个子代理去做 X」。
- **一个子代理定义长这样**（`.claude/agents/<名字>.md`，frontmatter + 系统提示，以官方为准）：

```markdown
---
name: test-runner
description: 把测试全跑一遍并汇总失败，只读不改源码
tools: [Read, Bash, Grep]
model: haiku
---

你是测试执行助手。跑项目测试套件，把失败用例按「文件 : 用例 : 失败原因」列清单。
不要修改任何源码——发现问题只报告，交回主代理处理。
```

- **典型场景**：让一个子代理专门去啃「清洗一大批脏数据」「把测试全跑一遍并汇总失败」，它在自己的窗口里折腾，主线保持干净。
- **可定制**：给子代理固定的系统提示、可用 `tools`、`model` 档（如审查用只读 + 便宜模型，既安全又省钱）。

> 💡 **何时用**：任务**可并行、职责清晰、会产生大量中间上下文**时最划算。一个主对话里串太多苦力，迟早上下文污染（基础卷第 6 章）。

---

## 4. Hooks：把规矩变成它绕不过去的护栏

📖 **Hooks** 是在 Claude Code 生命周期的关键节点挂你自己的脚本——把「我每次都得记得做」变成「它绕不过去」。

常见事件（以官方文档为准）：

| 事件 | 时机 | 典型用途 |
|---|---|---|
| **PreToolUse** | 它用某个工具**之前** | 拦截危险操作（碰生产库/删文件直接 block） |
| **PostToolUse** | 它用完某个工具**之后** | 改完自动跑格式化/测试 |
| **Stop** | 一轮任务结束 | 自动提交、写审计日志、发通知 |

**例一 · PostToolUse 改完自动跑 lint**（放 `settings.json`）：

```json
{
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write", "hooks": [{ "type": "command", "command": "npm run lint --silent" }] }
    ]
  }
}
```

**例二 · PreToolUse 焊死「绝不碰生产目录」**（兑现全书反复承诺的红线）。挂一个脚本，命中就**拦截**：

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash|Edit|Write", "hooks": [{ "type": "command", "command": ".claude/guard.sh" }] }
    ]
  }
}
```

```bash
#!/usr/bin/env bash
# .claude/guard.sh —— 读取 stdin 的工具调用 JSON，碰 production/ 就拦下
input=$(cat)
if echo "$input" | grep -q "production/"; then
  echo "禁止改动 production/ 目录" >&2
  exit 2          # 退出码 2 = 阻断这次工具调用（stderr 会回传给模型）
fi
exit 0            # 0 = 放行
```

> 📖 **Hook 的拦截协议**：脚本从 **stdin 读到工具调用的 JSON**；**`exit 2` 阻断**（stderr 内容反馈给模型让它换路），`exit 0` 放行；也可返回 JSON 做更细的决策（以官方 Hooks 文档为准）。

> 🔒 Hooks 是**团队治理利器**：用 PreToolUse 焊死「绝不碰生产目录」，比口头叮嘱可靠一万倍——它是机制，不是自觉。

---

## 5. MCP：接外部工具与真实数据

📖 **MCP（Model Context Protocol）** 让 Claude Code 连上**外部工具与数据源**——数据库、GitHub/Linear、内部 API、文档系统、浏览器——从「只会改代码」变成「能查能动你的真实系统」。

- **怎么配**：在 `.mcp.json`（项目级）或全局配置里声明 MCP 服务器，鉴权用环境变量引用，**别把密钥写进会进 Git 的文件**。下面接一个本地 stdio 服务器（如文件系统），密钥走 `${ENV}`：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/docs"]
    },
    "company-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com/mcp",
      "headers": { "Authorization": "Bearer ${COMPANY_MCP_KEY}" }
    }
  }
}
```

- ⌨️ 用 `/mcp` 看已接入的服务器与状态。
- **传输方式**：本地进程用 **stdio**；远程优先用 **HTTP（streamable HTTP）**——旧的 **SSE 已被官方标注弃用**。像 GitHub 这类官方服务现在多走**远程 HTTP + OAuth**，按官方文档接即可，别再用早期那些已 deprecated 的 npx 包。
- **例**：接数据库 MCP，它能查真实表结构来写正确的查询；接 GitHub MCP，能读 issue、开 PR。
- 🔒 **安全**：MCP 能力很大，**只接可信的、给最小权限**；鉴权走环境变量；敏感操作要确认。

> 🌏 **数据出境红线（回扣基础卷 §11.3）**：**用 MCP 接生产库 = 把真实订单/客户数据直接喂给境外模型**，这是最隐蔽的出境口。国内/企业读者接 MCP 前先问：这条连接会不会让境外模型读到客户名单/报价/合同？会，就别接，或换境内方案。

> 💡 先从一个**只读** MCP（查文档/查数据库 schema）起步，把它从「瞎编」变成「读真实数据干活」。

---

## 6. Agent SDK：把 Claude Code 当零件造智能体

⭐ 这是「实战项目」四个字最重的地方：前面 Claude Code 是你**手里的工具**；这一章你用 **Agent SDK** 把它的循环**嵌进你自己的程序**，造一个会自己干活的智能体。

📖 区别讲死：
- **编程助手** = 你派一个任务，它干完，停。
- **自主代理** = 你定一套规则和触发条件，它**自己判断什么时候该干、干什么**，长期跑。

**最小例子 · Python**（包 `claude-agent-sdk`，`pip install claude-agent-sdk`，以官方文档为准）：

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    options = ClaudeAgentOptions(
        system_prompt="你是一个严谨的代码审查助手，只读不改。",
        permission_mode="default",          # 标准权限模式：危险动作走你配置的权限关口/回调
        allowed_tools=["Read", "Grep"],     # 只给读权限，造一个真正改不动代码的审查 Agent
        cwd="/path/to/project",
    )
    async for message in query(
        prompt="审查 src/ 下有没有 SQL 注入和越权问题，列清单。",
        options=options,
    ):
        print(message)

asyncio.run(main())
```

**最小例子 · TypeScript**（包 `@anthropic-ai/claude-agent-sdk`）：

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "审查 src/ 下有没有 SQL 注入和越权问题，列清单。",
  options: {
    systemPrompt: "你是严谨的代码审查助手，只读不改。",
    allowedTools: ["Read", "Grep"],
    cwd: "/path/to/project",
  },
})) {
  console.log(message);
}
```

> 📖 `query()` 返回的是**异步消息流**——它把 agentic loop 一步步吐给你，你边收边处理（写日志、推到 UI、判断是否中止）。

**关键 options（决定它能干多狠，按需配）**：

| 字段 | 作用 |
|---|---|
| `system_prompt` / `systemPrompt` | 给这个 Agent 的角色与底线 |
| `allowed_tools` / `allowedTools` | **白名单**：只给它需要的工具（如只读 Agent 给 `Read`/`Grep`）——最关键的安全收口 |
| `permission_mode` / `permissionMode` | `default` / `acceptEdits` / `plan` / `bypassPermissions`（另有 `dontAsk`：只允许预批工具、其余一律拒，CI 锁权常用），控制它多大胆（⚠️ `bypassPermissions` = 跳过所有确认，等同裸跑，**只在隔离沙盒用**，见 §7） |
| `mcp_servers` / `mcpServers` | 接你的真实系统（数据库、内部 API），见 §5 |
| `max_turns` / `maxTurns` | 限制循环步数，防它无限跑 |
| `hooks` | 在工具调用前后插护栏（见 §4） |

**端到端的真 Agent 长什么样**（如「每天扫一遍仓库、发现安全问题就提 PR」）：把上面的 `query()` 放进一个**定时触发的脚本**里 → 用 `allowed_tools` 收口权限 → 接 MCP 读真实代码与 issue → 跑完**停在「生成 PR 草稿」**这一步，留人审最后一关。三样拼起来：

- **Agent SDK**（嵌入循环）+ **MCP**（接真实系统）+ **定时/事件触发**（跑在服务器上，不用你电脑开着）。

> 🌏 **国内合规造 Agent**：Anthropic 的 Agent SDK 对中资企业基本用不上（见基础卷 §11.1）。需要在境内合规造 Agent 的，国产侧 **CodeBuddy 等也提供 Agent SDK**，形态相近，可走国产链路。

> ⚠️ **一句狠话**：多数人把「自动化」做成了「自动闯祸」。代理能力越大，越要**给它划死边界、留人审的关口**——凡涉及对外承诺、责任边界、改真实数据，**停在初稿、人审最后一步**，这条线焊死。

---

## 7. 无人值守：Headless、自动化与 CI

让 Claude Code 跳出交互窗口，进脚本与流水线：

- **Headless / 无头**：`claude -p "<指令>"`（`--print` 非交互输出），适合管道与脚本；可指定 `--model`、限定权限。
- **接进 CI**：在 CI 里跑「自动修 lint 并提 PR」「依赖升级后跑测试」这类重复劳动。
- **定时/事件触发**：用定时任务或事件驱动让它周期性自动跑（如每天跑一遍安全扫描提 PR）。

```bash
# CI 里非交互跑一遍并打印结果；用 --allowedTools 把权限收死（模型名以官网为准）
claude -p "修复 lint 报错并提交，不要改业务逻辑" \
  --allowedTools "Edit,Bash(git commit:*)" \
  --model sonnet
```

> 💡 CI/脚本里建议加 **`--bare`**：跳过 hooks/skills/plugins/MCP/CLAUDE.md 的自动发现，保证「每台机器跑出同一结果」（官方说未来会成为 `-p` 的默认）。

> ⚠️ 无人值守地让 AI 改代码、跑命令，**风险也无人值守**：无头场景**必须用 `--allowedTools` 给最小授权**（别图省事用 `--dangerously-skip-permissions` 裸跑，那正是「自动闯祸」）；务必跑在**隔离环境、产出走 PR 评审**，绝不直接上生产或主分支。

---

## 8. 成本、速度与可靠性

- **模型分工**：顶配干硬活（架构、复杂重构），均衡干日常，轻量干杂活（格式化、简单查改）。别什么活都顶配。
- **管好上下文**：`/compact`、换会话、给路径别贴全文——上下文越干净，token 越省、答得越准。
- **拆任务**：大任务拆小、用 Subagent 分担，错了好回退、好定位。
- **可靠性**：Git 当安全网（频繁小提交）+ checkpoint 步级回退；关键流程让它跑测试再交付；无头任务跑隔离环境。
- **用量监控**：`/usage` 看消耗，撞上限先换档而非硬扛。
- 🌏 **备份通道**：封号/KYC/限流是真实风险（见基础卷 §11.1）。命脉别攥在一根线上——国内最实在的兜底不是「再接个平台」，而是**换一套同形态的国产终端 Agent**：**CodeBuddy Code / Qwen Code** 走的也是「终端 Agent + Skills + MCP + Agent SDK」这套，**形态相近、迁移成本低**（Skills/Hook 配置格式未必 100% 兼容，但心智一致），命脉断了能快速接上，且多支持自定义模型（接 DeepSeek/Kimi 等），进一步降单点依赖。

---

## 9. 质量保障：评审、测试、回退

⭐ **顶尖与业余的分水岭：不靠「AI 写的应该没问题」，而是有兜底机制。**

- **Git 兜底**：改前提交、改后 diff review、出问题 `git restore` / `revert`。
- **checkpoint / `/rewind`**：步级回退，比手动撤一堆干净。
- **测试当裁判**：让它改业务代码前先补/跑测试；用测试当「AI 改对了没」的客观裁判。
- **`/review` 与 `/security-review`**：让它先自审一遍代码与安全问题，但**人最终拍板**。
- **小步提交**：一次任务 = 一个可独立 review、可回退的提交。

> 💡 把 CLAUDE.md / Skills / 提示当代码：进 Git、可 review、可回滚。这是把 AI 编程做稳的工程化基础。

---

## 10. 团队 Plugins 治理与安全

- **Plugins 分发**：把调好的 **Skill + Slash 命令 + Hook + MCP 配置**打成 **Plugin**，团队从内部 marketplace 装上就开箱即用——把「我会用」变成「全公司会用」。
- **两道护栏**（给团队用的关键）：
  - 一份**AI 使用规范**——什么能交给 AI、什么必须人审、生产数据谁能碰。
  - **Hooks 强制**——用 PreToolUse 把「碰生产库」「删文件」焊死，不靠自觉。
- 🔒 **密钥与敏感数据**：忽略规则排除 `.env`/密钥/客户数据；MCP 鉴权走环境变量别硬编码；Agent 权限最小化。
- 🌏 **数据出境红线**：代码与业务数据（客户名单、报价、合同）发境外模型有数据出境与 PIPL 风险；敏感仓库严格排除，或评估境内/自建方案。
- **治理**：团队层面统一模型策略、用量预算、CLAUDE.md/Skills 基线、敏感数据红线。

> ⚠️ **反模式目录（踩过的坑，持续补）**：撒手让它干大活还不审 diff → 代码库烂掉；一个会话用到死不换 → 上下文污染；生产开 Auto Mode → 早晚出事；一次清全量脏数据不验样本 → 错误规模化；把「自动化」做成「自动闯祸」——代理没划边界。

---

## 11. 心法、命令速查与术语表

### 11.1 三句心法
1. **「把规矩做成系统，别每次重说」**——CLAUDE.md 分层 + Skills 沉淀 + Hooks 护栏。
2. **「管好上下文与分工，胜过堆上下文」**——Subagent 隔离苦力，`/compact` 勤换会话。
3. **「AI 是放大器，Git + 评审是安全网」**——好流程被放大，崩了能秒回。

### 11.2 命令 / 入口速查

| 命令 | 干什么 |
|---|---|
| `/init` | 扫项目、生成 CLAUDE.md 草稿 |
| `/memory` | 编辑各层 CLAUDE.md / 管理自动记忆（排查家规先看它）｜`/context` 看实际加载 |
| `/agents` | 管理 Subagents |
| `/mcp` | 管理 MCP 服务器 |
| `/review` · `/security-review` | 自审代码 / 查安全 |
| `/context` · `/compact` | 看 / 压缩上下文 |
| `/usage` · `/model` | 看用量 / 换模型 |
| `/rewind` | 撤一段 |
| `claude -p "…"` | 无头跑（脚本/CI），`--model` 指定模型 |

### 11.3 选择速查
- 立长期红线/风格 → **CLAUDE.md（分层）**；某类活的 SOP → **Skill**。
- 隔离苦力、保主线干净 → **Subagent**。
- 强制护栏/审计 → **Hooks**（PreToolUse 拦截、PostToolUse 跑测试）。
- 接真实系统/数据 → **MCP**（最小权限、鉴权走环境变量）。
- 把它嵌进自己的程序造 Agent → **Agent SDK**。
- 进脚本/CI/定时 → **Headless `claude -p`**。

### 11.4 能力自测清单
- [ ] 会分层写 CLAUDE.md（用户/项目/子目录），并把坑沉淀成家规
- [ ] 会写一个带流程的 Skill，并分得清它与 CLAUDE.md 的边界
- [ ] 会用 Subagent 隔离苦力、保主对话干净
- [ ] 会用 Hooks 做 PreToolUse 拦截 / PostToolUse 跑测试
- [ ] 会配一个 MCP 服务器并最小权限接入
- [ ] 会用 Agent SDK（Python 或 TS）把 Claude Code 嵌进自己的程序
- [ ] 会用 `claude -p` 把任务接进脚本/CI，并跑在隔离环境
- [ ] 会用 Git + checkpoint + 测试 + `/review` 兜住 AI 改动
- [ ] 懂团队 Plugins 分发、使用规范、数据出境红线、备份通道

### 11.5 术语表

| 术语 | 一句话 |
|---|---|
| **CLAUDE.md 分层** | 用户级/项目级/子目录级三层家规 |
| **Skill** | 按需加载的能力包（`SKILL.md`），可带脚本 |
| **Subagent** | 子代理，开独立上下文分担苦力 |
| **Hooks** | 生命周期钩子（PreToolUse/PostToolUse/Stop），挂脚本做护栏 |
| **MCP** | 让它连外部工具/真实数据的协议 |
| **Agent SDK** | 把 Claude Code 循环当零件嵌进你程序的开发包 |
| **Headless** | `claude -p` 无头非交互，进脚本/CI |
| **Plugin** | 打包 skill+命令+hook+MCP 给团队复用 |

### 11.6 继续精进
- 通读官方文档（Skills / Hooks / MCP / Agent SDK 各有专章，更新快）：[code.claude.com/docs](https://code.claude.com/docs)。
- 给一个真实项目写一套分层 CLAUDE.md + 一个 Skill，接一个只读 MCP 试水。
- 把一个重复劳动（lint 修复 / 依赖升级 / 文档同步）用 `claude -p` + CI 自动化，配 Hooks 护栏与 PR 评审兜底。

---

> **结语**：基础卷让你会用 Claude Code，进阶卷让你把它变成**可控、可规模化、能进团队与流水线**的研发放大器。顶尖不在于记住多少命令，而在于——**会把规矩做成系统、会管上下文与分工、会用 SDK 驱动它、会用 Git 和评审兜住它**。命令年年变，这些判断不变。

*本手册可自由修改、打印、分发。与 [《Claude Code 使用手册（基础卷）》](./Claude-Code使用手册.md) 配套使用。内容核对：2026 年 6 月。*
