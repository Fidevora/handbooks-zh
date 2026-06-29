# Cursor 使用手册 · 进阶卷

> **从熟练用户到顶尖。** 本卷接续 [《基础卷》](./Cursor使用手册.md)，专攻拉开差距的高阶能力：Rules 工程与 Skills、Agent/Composer 精通、Plan Mode、Subagents、代码库索引调优、MCP 接入、Cloud Agents、Cursor CLI/无头模式、Automations/Hooks、自带 API Key（BYOK）、成本与计费、团队规范与安全治理。
>
> ⚠️ **时效性**：Cursor 迭代极快（功能、模型、配置格式变动频繁）。本卷基于 **Cursor 3.x（成稿时约 3.9，2026 年 6 月）**，讲**方法与架构**为主；凡涉及具体功能名/路径/价格，**以 [cursor.com/docs](https://cursor.com/docs) 当前文档为准**。
>
> 📖 **图例**：⚠️ 警告 ｜ 💡 经验 ｜ 🔒 安全 ｜ 📖 概念 ｜ ⭐ 重点 ｜ 🌏 国内提示 ｜ 🗓 时效要点。（本卷沿用基础卷图例，新增 🔒/🗓，去掉基础卷的 ⌨️ 快捷键、✅ 成功演示——本卷不涉及。）

---

## 目录

0. [先读：顶尖 Cursor 用户做对了什么](#0-先读顶尖-cursor-用户做对了什么)
1. [Rules 工程与 Skills：让 AI 长期守规矩](#1-rules-工程与-skills让-ai-长期守规矩)
2. [Agent / Composer / Plan Mode / Subagents 精通](#2-agent--composer--plan-mode--subagents-精通)
3. [代码库索引与上下文调优](#3-代码库索引与上下文调优)
4. [MCP：给 Cursor 接外部工具与数据](#4-mcp给-cursor-接外部工具与数据)
5. [Cloud Agents、Cursor CLI、Automations 与 Hooks](#5-cloud-agentscursor-cliautomations-与-hooks)
6. [模型策略、自研 Composer 与 BYOK](#6-模型策略自研-composer-与-byok)
7. [成本、计费与可靠性](#7-成本计费与可靠性)
8. [质量保障：评审、测试、回退、Bugbot](#8-质量保障评审测试回退bugbot)
9. [团队规范、Plugins 治理与安全](#9-团队规范plugins-治理与安全)
10. [心法、斜杠命令速查与术语表](#10-心法斜杠命令速查与术语表)

---

## 0. 先读：顶尖 Cursor 用户做对了什么

基础卷让你会用 Tab/⌘K/Agent；本卷让你把 Cursor 从「随手帮你写两行」升级成「**长期、可控、可规模化地替你干活**」。顶尖用户的差别集中在五点：

1. **把规矩写进 Rules / Skills**，而不是每次对话重复交代。
2. **管好上下文**（索引、`@`、ignore），让 AI 看对的代码、别看错的。
3. **把 Agent 当工程实践用**：先 Plan、拆任务、Git 兜底、审 diff、跑测试，而非「一句话甩给它然后祈祷」。
4. **接 MCP、用 CLI、跑 Cloud Agents、配 Automations/Hooks**，把 Cursor 嵌进真实工作流与团队。
5. **懂计费与模型策略**：知道额度池怎么扣、什么时候上旗舰、什么时候用自研 Composer 省钱。

> 📖 **一句话心智**：**AI 是放大器**——好流程被放大成高效，烂流程被放大成灾难。本卷讲的就是「好流程」。

---

## 1. Rules 工程与 Skills：让 AI 长期守规矩

📖 **Rules** 是给 AI 的持久化指令，比每次在对话里交代靠谱得多。Cursor 3.x 在 Rules 之外还引入了 **Skills**（按需加载的能力包），两者配合是顶尖用法。

### 1.1 四类 Rules

- **项目 Rules（Project Rules）**：放在 `.cursor/rules/` 目录、用 `.mdc` 文件写，**随项目进 Git、团队共享**。这是主力。
- **用户 Rules（User Rules）**：你个人的全局偏好（在设置里写），跨所有项目生效（如「注释用中文」「先解释再改」）。
- **团队 Rules（Team Rules）**：Teams/Enterprise 可在团队层面下发统一规则，全员项目自动生效——把组织规范一处维护、处处落地。
- **`AGENTS.md`**：跨工具通用的「给 AI 的项目说明」标准，Cursor 也读，适合写项目总览、架构、约定。

> ⚠️ **`.cursorrules`（旧版单文件）已是遗留格式**：仍被读取，但**新功能、分层、按文件生效都靠 `.cursor/rules/*.mdc`**。新项目一律用 `.cursor/rules/`，别再用根目录 `.cursorrules`。

### 1.2 `.mdc` 的四种生效方式（附可抄骨架）

每个 `.mdc` 规则文件靠 frontmatter 控制**何时被附加**，对应 Cursor 设置里的四个选项：

**① Always Apply（始终生效）**——全局风格、技术栈红线。
```markdown
---
description: 全局技术栈与红线
alwaysApply: true
---
- 原生 PHP 8 + MySQL，数据库一律 PDO 预处理（防注入）。
- 输出到页面前必须 htmlspecialchars 转义（防 XSS）。
- 密钥/密码从配置读，禁止写死在代码里。
```

**② Apply Intelligently（智能判断）**——给一句 `description`，由 Agent 自己判断这次要不要拉取。**不写 globs、不 alwaysApply**。
```markdown
---
description: 写小程序云函数时的约定（涉及 wx 云开发时参考）
alwaysApply: false
---
- 云函数用 async/await，统一 try/catch 返回 { code, msg, data }。
- 不在云函数里硬编码 AppID/Secret，从环境变量取。
```

**③ Apply to Specific Files（按文件匹配）**——`globs` 命中某类文件时才附加。
```markdown
---
description: 后端接口约定
globs: ["api/**/*.php", "server/**/*.php"]
alwaysApply: false
---
- 每个接口先校验入参再处理；错误统一 JSON 返回。
- 分页参数有上限，避免全表扫描。
```

**④ Apply Manually（手动）**——只在你 `@规则名` 引用时才用。frontmatter 不写 `alwaysApply`、不写 `globs`、`description` 可省，靠手动召唤。适合不常用的专项规则（如「发版检查清单」）。

> 💡 **早期文档把这四种叫 Always / Auto Attached / Agent Requested / Manual**——和现在的 Always Apply / Apply to Specific Files / Apply Intelligently / Apply Manually 是同一套东西，换了说法而已，看到旧名别懵。

### 1.3 写好 Rules 的原则

- **短、具体、可执行**：一条一个意图，像给新同事的 checklist。
- **按目录分**：前端规则归前端、后端归后端，用 glob 精准附加，别一股脑全局。
- **给正例**：贴一小段「就要这样写」的范例，比一堆「不要」管用。
- **别和代码现状打架**：Rules 是约定，配合 lint/格式化工具一起用。

> 💡 团队最大杠杆：把「踩过的坑、统一的约定」沉淀进项目 Rules，新人和 AI 一进项目就守规矩，不必口口相传。

### 1.4 Skills：按需加载的能力包

📖 **Skills**（Cursor 3.x）是比 Rules 更进一步的机制：每个 Skill 是一个 `SKILL.md`（可附脚本/资源），描述「**在什么情况下、怎么做某类任务**」。和 Always Rules 不同，Skill **平时不占上下文，Agent 判断需要时才加载**（渐进式披露），更省 token、可承载更复杂的流程。

- **Rules vs Skills 怎么分**：**Rules 管「红线与风格」**（始终或按文件生效的硬约束）；**Skills 管「某类活怎么干」**（按需调用的操作手册，如「生成询盘邮件模板」「按我们的规范建一个新接口」）。
- **迁移**：把臃肿的、很少用却一直 Always 的 Rules，用 `/migrate-to-skills` 转成按需 Skill，给常驻上下文减负。
- **团队复用**：Skills 可随项目进 Git、或通过 Plugins/Marketplace 在团队内分发（见 §9）。

> 💡 **判断标准**：一条规则**每次都该守** → Rules（Always）；**只有干某类活时才需要的一套步骤** → Skill。把 Skill 当「可调用的 SOP」，Rules 当「时刻在线的底线」。

---

## 2. Agent / Composer / Plan Mode / Subagents 精通

Agent（多文件自主改）是 Cursor 的核心。Cursor 2.0 起还支持**多 Agent 并行**与**内置浏览器**，3.x 加了 **Plan Mode** 和 **Subagents**。把它们用到顶尖：

### 2.1 先 Plan 再动手（Plan Mode）

复杂任务别让 Agent 一头扎进去改。用 **Plan Mode**（命令面板 `/plan` 或模式切换）：Agent 先**调研代码、产出一份结构化计划**（要改哪些文件、分几步、风险点），你**审阅/修改计划**后再让它执行。

- **适合**：跨多文件的功能、重构、迁移——「先对方案，再动手」能挡掉一大半跑偏。
- **配合**：计划里逐条确认，删掉你不想要的步骤，再批准执行。

### 2.2 任务怎么派

- **一次一个清晰目标**：「加 phone 字段并更新 CRUD 与接口」好过「把用户模块重构一下」。
- **给足上下文**：`@` 相关文件/目录，贴报错、贴设计要求。
- **善用内置浏览器**：让 Agent 自己打开本地页面、看渲染结果/控制台报错来自查（前端任务尤其有用）。

### 2.3 审查、Checkpoint 与控制

- **逐个看 diff**：接受/打回，别无脑全收。
- **🔄 Checkpoint（还原点）**：Agent 每执行一步，Cursor 自动存还原点。改歪了在对话里点 **Restore** 退回某一步**之前**——比手动撤一堆干净，是 Git 之外的第二层保险。
- **跑测试验证**：让它改完跑测试；没有测试的，先让它补测试再改。
- **危险动作把关**：删除、迁移、`git push`、改数据库、装依赖——看清再批准。可在设置里配**命令白名单/确认策略**（Allowlist/Denylist）。

### 2.4 Subagents 与多 Agent 并行

- **Subagents**：把一个大任务拆给**子代理**分头处理（如「一个查文档、一个写代码、一个写测试」），主 Agent 汇总——适合可并行、职责清晰的活。
- **多 Agent 并行**：Cursor 2.0 起可**同时跑多个 Agent**（在 git worktree 或隔离环境里），互不踩脚，比串行快。⚠️ 并行越多越要靠**分支隔离 + 逐个审 PR/diff** 收口。

### 2.5 自定义模式（Custom Modes）

可按场景建专用模式（如「只读审查模式」「重构模式」「写测试模式」），固定模型、工具、提示风格，常用流程一键切。

> ⚠️ **Agent 的两大翻车点**：① **没 Git 兜底**——改前必提交干净状态，崩了 `git restore` 秒回（Checkpoint 也能退）；② **任务太大太糊**——它会过度发挥、改一堆你没要的东西。**先 Plan、拆小、给约束、审 diff**，是把 Agent 用稳的组合拳。

---

## 3. 代码库索引与上下文调优

📖 Cursor 会把你的代码库**建索引**（语义检索），让 `@Codebase` 和 Agent 能找到相关代码。两个 ignore 文件作用**不一样，别搞混**：

| 文件 | 作用 | `@` 还能引用吗？ | 典型用途 |
|---|---|---|---|
| **`.cursorignore`** | **全面阻断**：不索引，也尽量不让 **语义搜索 / Tab / ⌘K / Agent / @ 引用** 读取或发送该文件 | **不能**（连 `@文件`、Tab、⌘K 都读不到）🔒 | `.env`、密钥、客户名单、合同等**敏感/隐私**文件 |
| **`.cursorindexingignore`** | **只是不建索引**（省索引开销），文件照常存在 | **能**（仍可手动 `@` 引用、Agent 也能按需读） | 超大目录、生成物、第三方源码——不想进语义检索但偶尔要用 |

🔒 **安全关键**：要「**别让 AI 碰**」用 `.cursorignore`；要「**只是别浪费索引**但还想手动调用」用 `.cursorindexingignore`。**两者别用反**——把敏感文件错放进 `.cursorindexingignore`，它照样能被 `@` 出来发给模型。

> ⚠️ **`.cursorignore` 是「尽力而为」的护栏，不是铁壁**：它能挡住索引和 AI 的常规读取，但**终端命令、某些 MCP 工具仍可能读到磁盘上的文件**。真正的密钥治理要靠：不把密钥写进代码库（用环境变量/密钥管理）+ `.cursorignore` + 隐私模式三管齐下，别只指望它。

- **索引设置**：可在设置里看索引状态、重建索引；大仓库首次索引需要时间。
- **给准上下文 > 给多上下文**：`@` 精确文件比让它全库瞎找更快更准、更省 token。

> 💡 上下文管理是高阶用户和新手的分水岭：**让模型看对的 20 个文件，胜过把 2000 个文件糊给它**。`@` + ignore + 合理拆任务，就是在管这件事。

---

## 4. MCP：给 Cursor 接外部工具与数据

📖 **MCP（Model Context Protocol）** 让 Cursor 的 Agent 连上**外部工具与数据源**——数据库、GitHub/Linear、内部 API、文档系统、浏览器等，从「只会改代码」变成「能查能动你的系统」。

- **怎么配**：在 `.cursor/mcp.json`（项目级）或全局设置里声明 MCP 服务器。格式用 `mcpServers` 键，鉴权用 `${env:VAR}` 引用环境变量，**别把密钥写死进会进 Git 的文件**：

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "${env:GITHUB_TOKEN}" }
    },
    "company-api": {
      "url": "https://mcp.internal.example.com/sse",
      "headers": { "Authorization": "Bearer ${env:COMPANY_MCP_KEY}" }
    }
  }
}
```

- **例**：接一个数据库 MCP，Agent 就能查表结构来写正确的查询；接 GitHub MCP，能读 issue、开 PR。
- 🔒 **安全**：MCP 服务器能力很大，**只接可信的、给最小权限**；`${env:}` 把密钥留在环境变量里；敏感操作要确认。

> 💡 MCP 是把 Cursor 从「代码编辑器」变「能操作你整套研发系统的 Agent」的关键一跃。先从一个只读 MCP（如查文档/查数据库 schema）起步。

---

## 5. Cloud Agents、Cursor CLI、Automations 与 Hooks

> 🗓 **更名提示**：早期的 **Background Agent（后台代理）** 现已发展为 **Cloud Agents（云端代理）**——看到旧名指的是同一类「不盯着、异步跑」的能力。

### 5.1 Cloud Agents（云端代理）

让 Agent 在**隔离的云端环境**跑较长任务（如「修这个 issue 并开 PR」），你不必盯着，跑完回来 review。

- **从哪发起**（官方入口）：桌面端 Agent 输入框的 **Cloud 下拉**、网页 **`cursor.com/agents`**、**Slack / GitHub / Linear 里 `@cursor`**；CLI 里在消息前加 **`&`** 前缀把会话推到云端。`/in-cloud`（3.7+）则用于**生成云端子代理 / 本地↔云端切换**，不是把主任务整体甩出去。
- **从哪查看**：网页、桌面端、**手机端**都能看进度、收 PR——出门也能派活。
- **隔离**：跑在独立云 VM/分支，不动你本地工作区。⚠️ 同样要**人工审 PR**，别让它直接合主分支。

### 5.2 Cursor CLI / 无头模式

Cursor 提供**命令行 Agent**，让你在终端或脚本里驱动它——可接进 **CI、定时任务、自动化流水线**。

- **安装**：`curl https://cursor.com/install -fsSL | bash`
- **交互用**：装好后用 `cursor-agent`（命令行 Agent，部分环境也提供 `cursor` / `agent` 简写，官方验证步骤用 `agent --version`）直接对话派活；支持 **Plan / Ask 模式**（Ask = 只答不改，见基础卷 §7）、Rules、MCP、斜杠命令。
- **无头/脚本用**：`-p` / `--print` 非交互输出（适合管道与 CI），`--model` 指定具体模型名。例：

```bash
# 在 CI 里让它跑一遍并打印结果（非交互）
cursor-agent -p "修复 lint 报错并提交，不要改业务逻辑" --model "gpt-5"
```

> ⚠️ 无人值守地让 AI 改代码、跑命令，**风险也无人值守**：务必跑在隔离环境、限定权限、产出走 PR 评审，绝不直接上生产或主分支。

### 5.3 Automations 与 Hooks

- **Automations（`/automate`）**：把重复劳动**定时/按触发自动跑**（如「每天跑一遍依赖安全扫描并提 PR」「每周整理一次 TODO」），让 Agent 主动干活而非每次手动召唤。
- **Hooks（生命周期钩子）**：在 Agent 的关键节点（如执行命令前、改文件后）挂自己的脚本，做**护栏与审计**——例如「禁止 Agent 碰 `production/` 目录」「每次改动写一条审计日志」。团队治理利器。

> 💡 **进阶自动化心法**：Cloud Agent 解决「异步跑」，CLI 解决「进脚本/CI」，Automations 解决「定时重复」，Hooks 解决「全程护栏」。四者拼起来，Cursor 就从编辑器变成**团队的研发流水线节点**。

---

## 6. 模型策略、自研 Composer 与 BYOK

### 6.1 Cursor 既聚合各家、也有自研模型

📖 **纠正一个旧认知**：「Cursor 只是个壳、不训练模型」**已经过时**。现在它两条腿走路：

- **聚合各家旗舰**：Claude（Opus/Sonnet）、GPT、Gemini 等，顶部选择器随时切。
- **自研 Composer 系列**：Cursor 自己训练的编码模型，随 Cursor 2.0（2025-10）推出 Composer 1，一路迭代到 **Composer 2（2026-03）、2.5（2026-05，当前最新）**，已是 frontier 级，主打「**快 + 便宜 + 够强**」，越来越多在 Agent、Bugbot 等场景默认使用。（注：早期社区见过的 **Sonic** 是 Composer 正式发布前的 stealth 测试代号，非当前在售型号。）

### 6.2 模型策略

- **Auto** 让 Cursor 按任务自动选（默认推荐）；要可控就手动指定。
- **难任务用最强模型**（复杂重构、跨文件推理，如 Claude Opus），**日常用均衡档或自研 Composer** 省钱省时。
- **Tab 补全用专门的快模型**，单独优化、**不占额度池**。
- 不同模型脾性不同：严谨改代码偏 Claude 一类、要某家特定能力就切对应模型——Cursor 的好处就是随时换。

### 6.3 BYOK（Bring Your Own Key）——务必看清边界

可在设置里填**自己的 Anthropic / OpenAI / Google 等 API Key**。但**作用范围有限**，别误用：

> ⚠️ **BYOK 只对 Chat 里的标准模型生效**。**Agent、Edit（⌘K）、Tab 都不走你的 Key**——它们用 Cursor 托管/自研模型，照常扣订阅额度池（官方原话：*Agent and Edit rely on custom models that cannot be billed to an API key*）。所以「用自己的 Key 跑 Agent 省额度」这条路基本走不通。

- **BYOK 的真实用途**：在 Chat 里想用**特定模型/自己的厂商额度**做问答时。指望它给 Agent 省钱会落空。
- 🔒 Key 放进 Cursor 设置即可，**别写进项目文件**。

> 🌏 **国内用 BYOK**：自带 Key 仍要连各家**境外接口**；国内可走**第三方中转**（改各家 base URL，人民币付费，自担风险）——⚠️ 代码上下文会经过中转第三方，**敏感仓库别这么用**，用 `.cursorignore` 严格排除敏感文件。区域封锁与三条可行路径见基础卷 §13。

---

## 7. 成本、计费与可靠性

> 🗓 **计费已变（重要）**：Cursor 从「每月请求次数」改成了 **「美元额度池」**。每个订阅档含一笔月度**用量额度**，按你**所选模型的 token 消耗**扣减，**用越强的模型扣得越快**，超出走 **on-demand 按量付费**。**Tab 补全不占池、无限**。注意**含的额度 ≠ 月费**：Pro 约 $20（1:1），但 **Pro+ 约含 $70、Ultra 约含 $400**（高于月费，重度越用越值）。「用了多少次请求」是旧说法。

- **省钱/省额度**：日常用 **Auto / 均衡档 / 自研 Composer**，只在攻坚时上最强模型；Tab 放心用（不占池）。
- **给准上下文**：`@` 精确文件、`.cursorignore` 排除无关大文件——既省 token 又提质量。
- **拆任务**：大任务拆小，Agent 一次干一件，错了好回退、好定位。
- **可靠性**：把 Git 当安全网（频繁小提交）+ Checkpoint 当步级后悔药；关键流程让 Agent 跑测试再交付；Cloud/CLI 无头任务跑隔离环境。
- **额度监控**：在设置里实时看额度消耗，撞额度先换便宜模型而非硬扛或盲目升档。

---

## 8. 质量保障：评审、测试、回退、Bugbot

⭐ **顶尖与业余的分水岭：不靠「AI 写的应该没问题」，而是有兜底机制。**

- **Git 兜底**：改前提交、改后 diff review、出问题 `git restore` / `revert`。
- **Checkpoint**：Agent 步级还原点，改歪了点 **Restore** 退回某一步之前（见 §2.3）。
- **测试**：让 Agent 改业务代码前先补/跑测试；用测试当「AI 改对了没」的客观裁判。
- **小步提交**：一次 Agent 任务 = 一个可独立 review、可回退的提交。
- **Bugbot（AI 代码审查）**：Cursor 的 **Bugbot** 能在 **PR 上自动挑 bug、安全与边界问题**；编辑器里也可用 `/review`（审当前改动）、`/review-bugbot`、`/review-security` 在本地预先审查。它是「多一双眼睛」，但**人最终拍板**。
- **Code Review 不放松**：AI 写的代码照样过人/过 CI 评审，尤其安全、并发、边界。

> 💡 把提示/Rules/Skills 当代码：进 Git、可 review、可回滚。这是把 AI 编程做稳的工程化基础。

---

## 9. 团队规范、Plugins 治理与安全

- **共享 Rules / Team Rules**：项目 Rules 进 Git，全队 + AI 统一约定；Teams/Enterprise 用**团队 Rules** 一处下发、处处生效。
- **Plugins / Marketplace / Customize**：Cursor 3.x 提供集中的**定制中心**，可在 **用户 / 团队 / 工作区** 三级管理并分发 Rules、Skills、斜杠命令、MCP 配置，还能装社区 **Plugins**——团队规范不再靠口口相传，而是「装一个插件就齐了」。
- **Hooks 护栏**：用 Hooks 在 Agent 关键节点强制审计/拦截危险操作（见 §5.3）。
- **Privacy Mode / 企业版**：团队/企业版可强制隐私模式、集中管理、SSO、用量与计费管控、合规（数据不留存/不训练，以官网为准）。
- 🔒 **密钥与敏感数据**：`.cursorignore` 排除 `.env`/密钥/客户数据；BYOK 的 Key 别进库；MCP 鉴权用 `${env:}` 别硬编码。
- 🔒 **Agent 权限**：限定可跑命令、危险操作要确认；Cloud/CLI 跑隔离环境、产出走 PR。
- 🌏 **国内合规**：代码与业务数据（客户名单、报价、合同）发境外模型有数据出境与 PIPL 风险；敏感仓库严格 ignore、开隐私模式，或评估境内/自建方案。
- **治理**：团队层面统一模型策略、用量预算、Rules/Skills 基线、敏感数据红线。

---

## 10. 心法、斜杠命令速查与术语表

### 10.1 三句心法
1. **「把规矩写进 Rules / Skills，别每次重说」**——一次沉淀，长期生效，团队共享。
2. **「管好上下文，胜过堆上下文」**——`@` 准、ignore 分清、先 Plan 后改。
3. **「AI 是放大器，Git + Checkpoint 是安全网」**——好流程被放大，崩了能秒回。

### 10.2 斜杠命令 / CLI 速查

| 命令 | 干什么 |
|---|---|
| `/plan` | 进 Plan Mode，先出计划再动手 |
| `/review` | 让 Bugbot 审查当前改动 |
| `/automate` | 配一个定时/触发的自动化任务 |
| `/in-cloud` | 生成云端子代理 / 本地↔云端切换（发起 Cloud Agent 用输入框 Cloud 下拉或网页 `cursor.com/agents`） |
| `/migrate-to-skills` | 把臃肿 Rules 转成按需 Skill |
| `cursor-agent -p "…"` | CLI 无头跑（CI/脚本），`--model` 指定模型 |

### 10.3 选择速查
- 立长期规矩 → **Rules（`.cursor/rules/*.mdc`，按 glob 分层）**；某类活的 SOP → **Skill**。
- 复杂任务 → **先 `/plan` 出计划**，再 Agent 动手、审 diff、跑测试。
- 接外部工具/数据 → **MCP**（`mcpServers` + `${env:}`，可信、最小权限）。
- 长任务/异步 → **Cloud Agent**（隔离 + PR，可从 Slack/手机发起）。
- 接进 CI/脚本 → **Cursor CLI**（`cursor-agent -p`）；定时重复 → **Automations**；全程护栏 → **Hooks**。
- 选模型 → 日常 **Auto / Composer**，攻坚 **旗舰**；Chat 想用自己额度 → **BYOK**（注意不覆盖 Agent/Tab）。
- **别让 AI 碰** → `.cursorignore`；**只是不索引但还能 `@`** → `.cursorindexingignore`。

### 10.4 能力自测清单
- [ ] 会写四种生效方式的 `.cursor/rules/*.mdc`，并能把臃肿 Rules 迁成 Skill
- [ ] 会用 Plan Mode 先出计划，再让 Agent 拆任务、审 diff、跑测试、把关危险命令
- [ ] 分得清 `.cursorignore`（全面阻断）与 `.cursorindexingignore`（只是不索引）
- [ ] 会配一个 MCP 服务器（`mcpServers` + `${env:}`）并最小权限接入
- [ ] 会用 Cloud Agent / Cursor CLI / Automations / Hooks 把任务接进异步/CI/护栏
- [ ] 懂额度池计费、自研 Composer 与各家旗舰的取舍，知道 BYOK 不覆盖 Agent/Tab
- [ ] 会用 Git + Checkpoint + 测试 + Bugbot/PR 评审兜住 AI 改动
- [ ] 懂团队 Rules / Plugins 治理、隐私模式、数据出境红线

### 10.5 术语表

| 术语 | 一句话 |
|---|---|
| **Composer** | Cursor 自研的编码模型系列（当前最新 Composer 2.5，2026-05），快且便宜 |
| **Plan Mode** | Agent 先出结构化计划、你确认后再执行的模式（`/plan`） |
| **Subagents** | 把大任务拆给子代理分头处理、主代理汇总 |
| **Checkpoint** | Agent 每步的自动还原点，可一键 Restore 回退 |
| **Skill** | 按需加载的能力包（`SKILL.md`），平时不占上下文 |
| **Cloud Agent** | 云端隔离环境异步跑的 Agent（旧称 Background Agent） |
| **Automations** | 定时/触发自动跑 Agent 任务（`/automate`） |
| **Hooks** | Agent 生命周期钩子，挂脚本做护栏/审计 |
| **Bugbot** | Cursor 的 AI 代码审查，PR 上自动挑问题 |
| **BYOK** | 自带 API Key，仅作用于 Chat 标准模型 |
| **MCP** | 让 Agent 连外部工具/数据的协议 |
| **额度池** | 按美元额度 + token 消耗计费（替代旧的「请求数」） |

### 10.6 继续精进
- 通读 Cursor 官方文档（Rules / Skills / Agent / MCP / CLI / Cloud 各有专章，更新快）。
- 给你的一个真实项目写一套分层 Rules + 一个 Skill，并接一个只读 MCP 试水。
- 把一个重复劳动（lint 修复 / 依赖升级 / 文档同步）用 **Automations + Cloud Agent / CLI** 自动化，配 Hooks 护栏与 PR 评审兜底。

---

> **结语**：基础卷让你会用 Cursor，进阶卷让你把它变成**可控、可规模化、能进团队与流水线**的研发放大器。顶尖不在于记住多少功能，而在于——**会立规矩（Rules/Skills）、会管上下文、会先 Plan 再拆任务、会用 Git/Checkpoint 和评审兜住 AI**。

*本手册可自由修改、打印、分发。与 [《Cursor 使用手册（基础卷）》](./Cursor使用手册.md) 配套使用。基于 Cursor 3.x，内容核对：2026 年 6 月。*
