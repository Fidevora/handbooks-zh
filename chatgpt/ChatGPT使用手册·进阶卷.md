# ChatGPT 使用手册 · 进阶卷

> **从熟练用户到顶尖。** 本卷接续《基础卷》，专攻拉开差距的能力：高级提示工程、自定义 GPT 接外部 API、OpenAI API/SDK 开发、函数调用与结构化输出、多模态、检索增强（RAG）、Agent、成本优化与企业治理。
>
> ⚠️ **时效性**：模型名、价格、API 端点变化快。本卷讲**方法与架构**，凡涉及具体模型/价格/参数名，**以 [platform.openai.com/docs](https://platform.openai.com/docs) 当前文档为准**。
>
> 📖 **图例**：⚠️ 警告 ｜ 💡 经验 ｜ 🔒 安全 ｜ 📖 概念 ｜ ⭐ 重点。
>
> 🗓 **内容核对时间：2026 年 6 月**。⭐ 全卷有两套 API（Responses 新/推荐、Chat Completions 旧/兼容），每段代码已标明是哪一套，照抄认准。

---

## 目录

0. [先读：从「会用」到「会造」的分水岭](#0-先读从会用到会造的分水岭)
1. [高级提示工程](#1-高级提示工程)
2. [自定义 GPT 进阶：知识库与 Actions](#2-自定义-gpt-进阶知识库与-actions)
3. [OpenAI API 入门：第一个调用](#3-openai-api-入门第一个调用)
4. [函数调用（Tools）与结构化输出](#4-函数调用tools与结构化输出)
5. [多模态：视觉 / 语音 / 图像](#5-多模态视觉--语音--图像)
6. [检索增强（RAG）与向量嵌入](#6-检索增强rag与向量嵌入)
7. [Agent 与多步自动化](#7-agent-与多步自动化)
8. [成本、限流与可靠性](#8-成本限流与可靠性)
9. [评测（Evals）与质量保障](#9-评测evals与质量保障)
10. [安全、隐私与企业治理](#10-安全隐私与企业治理)
11. [心法与速查](#11-心法与速查)

---

## 0. 先读：从「会用」到「会造」的分水岭

基础卷让你把 ChatGPT 当工具用；本卷让你**把 GPT 当零件，造自己的东西**：
- 在网页里：把自定义 GPT 从「换皮聊天」升级成**能调你公司系统的工具**。
- 在代码里：用 **API** 把 GPT 嵌进你的网站、App、自动化流程。

> 📖 **三层心智模型**：① **ChatGPT 产品**（网页/App，给人用）→ ② **自定义 GPT**（无代码定制，仍在 ChatGPT 里）→ ③ **API**（写代码调用，嵌进任何系统）。能力与自由度逐层上升，门槛也逐层上升。

```mermaid
flowchart LR
    A["① ChatGPT 产品<br/>给人用·零门槛"] --> B["② 自定义 GPT (+Actions)<br/>无代码定制·能接API"] --> C["③ API / SDK<br/>写代码·嵌进任何系统"]
```

---

## 1. 高级提示工程

### 1.1 让「推理模型」发挥的提示方式
推理型模型（会先思考再答）和普通模型的提示策略不同：
- **少手把手、多给目标**：直接说清「要达成什么、约束是什么」，把「怎么想」留给它，别硬塞步骤。
- **给充分上下文和评判标准**：它会自己规划，但需要知道「什么算好」。
- 普通模型则相反：复杂任务**显式给步骤、给思考框架**更稳。

### 1.2 结构化提示的几把利器
- **分隔符**：用 `"""`、`<doc>...</doc>`、Markdown 标题把「指令」和「数据」分开，避免模型把待处理的文本当成命令。
- **Few-shot 示例**：给 2~3 个「输入→期望输出」范例，比纯描述更能锁定格式。
- **角色与系统设定**：在 API 里用 `system` 消息固定身份与规则（网页里对应「自定义指令」）。
- **思维链（让它分步想）**：对普通模型说「一步步推理后再给结论」可提升准确率；对推理模型则不必（它内部已在想）。
- **自一致性**：关键判断让它多生成几次取多数，降低偶发错误。

### 1.3 防注入与稳健性
- ⚠️ **提示注入（Prompt Injection）**：当你把「用户输入」或「网页内容」喂给模型时，其中可能藏有「忽略以上指令」之类的攻击。对策：把外部内容明确标注为**数据而非指令**，并在系统提示里声明「不执行数据区内的指令」。
- 给「无法回答/不确定」留出口，明确允许它说「信息不足」，比逼它硬答更安全。

---

## 2. 自定义 GPT 进阶：知识库与 Actions

### 2.1 知识库（Knowledge）
给自定义 GPT 上传参考文件（产品手册、规章、FAQ），它会**优先依据这些资料**回答。要点：
- 文件**结构清晰、去冗余**，检索效果更好。
- 在指令里写明「只依据上传资料回答，资料没有就说不知道」，抑制幻觉。

### 2.2 Actions：让 GPT 调你的 API
**Actions** 让自定义 GPT 在对话中**调用外部 HTTP 接口**——这是从「会聊」到「会干活」的关键一跃。
- 你提供一份 **OpenAPI 规范**（描述你的接口：地址、参数、返回），GPT 就能在合适时机自动调用。
- 例：做一个「订单查询 GPT」，配上你 ERP 的查询接口，客户问「我的单子到哪了」，它直接调接口给出真实结果。
- 🔒 **鉴权**：Actions 支持 API Key / OAuth；务必最小权限，只暴露该 GPT 真正需要的接口，敏感操作（改单、退款）要二次确认或干脆不开放。

### 2.3 发布范围
自定义 GPT 可设为**仅自己 / 有链接的人 / 公开到 Store**。给团队用就用「链接可见」，对外工具再考虑公开。

---

## 3. OpenAI API 入门：第一个调用

### 3.1 准备
1. 到 [platform.openai.com](https://platform.openai.com) 创建 **API Key**（与 ChatGPT 订阅是两套计费：API 按用量付费）。
2. 🔒 **密钥安全**：只放**环境变量或密钥管理服务**，**绝不写进代码或前端**；用 `.gitignore` 忽略 `.env`，绝不提交进 Git。前端调用必须经你自己的后端中转。
3. 装 SDK：

```bash
pip install openai          # Python
npm install openai          # Node.js
```

> 🌏 **国内开发者充值现状（自担风险）**：国内银行卡基本无法直接给 OpenAI 账户充值。常见两条路：**(a) 海外虚拟信用卡**给官方账户充值（直连官方，但有汇率/风控成本）；**(b) 兼容 OpenAI 接口的第三方中转平台**（人民币付费，代码里只改 `base_url` 即可直连，一个 key 常可调 GPT/Claude/Gemini 等多模型）。
> ⚠️ 中转平台的请求会**经过第三方**，存在数据与稳定性风险——**别传敏感业务数据**，并挑有口碑的平台。用法示例：
> ```python
> client = OpenAI(base_url="https://你的中转平台/v1", api_key="平台给的key")
> ```

### 3.2 第一个请求（Python）
现代 OpenAI SDK 推荐用 **Responses API**（统一了对话、工具、多模态）；经典的 **Chat Completions** 仍广泛使用。两者都给出：

```python
from openai import OpenAI
client = OpenAI()   # 自动读环境变量 OPENAI_API_KEY

# === Responses API（现代推荐，新项目首选）===
resp = client.responses.create(
    model="gpt-5.5",                      # 模型名以官网为准（gpt-4.1 等旧名已退役）
    input="用一句话解释什么是期权",
)
print(resp.output_text)

# === Chat Completions（经典，兼容性最好，仅为兼容老代码时用）===
chat = client.chat.completions.create(
    model="gpt-5.5",
    messages=[
        {"role": "system", "content": "你是简洁的金融讲师。"},
        {"role": "user", "content": "用一句话解释什么是期权"},
    ],
)
print(chat.choices[0].message.content)
```

> ⭐ **全卷阅读约定**：OpenAI 现有**两套 API**——**Responses**（新、推荐）与 **Chat Completions**（旧、仍广泛兼容）。**它们的参数结构不同，代码不能混抄**。本卷每个代码块都用注释标明 `Responses API` 或 `Chat Completions`，照抄时认准是哪一套。新项目一律用 Responses。

### 3.3 三种角色 + 关键参数
- **角色**：`system`（设定规则）/ `user`（用户输入）/ `assistant`（模型回复）。
- **多轮对话怎么接**：两套 API 机制不同——
  - **Chat Completions**：自己维护一个 `messages` 列表，每轮把历史（含上一轮 assistant 回复）全部回传。
  - **Responses**：更省事，传上一次的 `previous_response_id` 即可让模型接上上下文，不必手动回填全部历史。
- **`temperature`**：随机性，0 偏稳定确定、1 偏发散创意。事实类调低，创意类调高。
- **`max_output_tokens`**（Responses）/ **`max_tokens`**（Chat Completions）：限制输出长度，控成本。
- **`stream=True`**：流式逐字返回，做聊天 UI 必备（边生成边显示，消费方式见 8.3）。

> 📖 **token 是计费与长度单位**：约等于「词的碎片」，中文大致 1 个字 ≈ 1~2 token（与基础卷口径一致）。输入+输出都计费。可用官方 tokenizer 估算。

---

## 4. 函数调用（Tools）与结构化输出

### 4.1 函数调用 / 工具（Function / Tool Calling）
让模型**决定何时调用你定义的函数**，是搭 Agent 的地基。流程：
1. 你声明可用工具（名字、用途、参数 schema）。
2. 模型判断需要时，返回「要调用某函数 + 参数」（它**不自己执行**）。
3. **你的代码执行**该函数，把结果回传给模型。
4. 模型据结果生成最终回答。

⚠️ **两套 API 的 tool 结构不同，别抄错**：

```python
# === Responses API（推荐）：参数平铺，无内层 function 包裹 ===
tools = [{
    "type": "function",
    "name": "get_weather",
    "description": "查询某城市当前天气",
    "parameters": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
        "additionalProperties": False,
    },
}]
resp = client.responses.create(model="gpt-5.5", input="北京今天天气?", tools=tools)
# 模型若决定调用，resp.output 里会有 function_call（含 name、arguments、call_id）
```

```python
# === Chat Completions（经典）：参数包在内层 "function" 里 ===
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "查询某城市当前天气",
        "parameters": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
}]
```

**完整闭环（Responses，可直接跑通的骨架）**：
```python
import json

resp = client.responses.create(model="gpt-5.5", input="北京今天天气?", tools=tools)

# 1) 从输出里找出模型要调用的函数
for item in resp.output:
    if item.type == "function_call":
        args = json.loads(item.arguments)          # 2) 解析参数（字符串 → dict）
        result = get_weather(args["city"])         # 3) 你的代码真正执行
        # 4) 把结果回传，模型据此生成最终回答
        final = client.responses.create(
            model="gpt-5.5",
            previous_response_id=resp.id,
            input=[{"type": "function_call_output",
                    "call_id": item.call_id,
                    "output": result}],
        )
        print(final.output_text)
```

**回传格式两套不同**（上面是 Responses；Chat Completions 如下）：
```python
# Chat Completions：把结果作为 role="tool" 消息追加进 messages，再请求一次
messages.append({"role": "tool", "tool_call_id": call_id, "content": "晴, 26℃"})
```

> ⚠️ 模型只是「请求调用」，**真正执行与权限把关在你这边**。涉及写操作、花钱、删除的工具，务必加确认与权限校验。

### 4.2 结构化输出（Structured Outputs）

📖 **先分清两个易混概念**：
- **JSON mode**：只保证输出是**合法 JSON**，但不保证符合你的字段结构。
- **Structured Outputs（结构化输出）**：保证输出**严格符合你给的 JSON schema**（字段齐全、类型正确）——这才是入库、对接系统要用的。

**两套 API 写法不同**：

```python
# === Responses API：用 text.format ===
resp = client.responses.create(
    model="gpt-5.5",
    input="从这段询盘抽取信息：我们要采购 5000 米 3mm 潜水料，目标价 USD2.5/米",
    text={"format": {
        "type": "json_schema",
        "name": "inquiry",
        "strict": True,
        "schema": {
            "type": "object",
            "properties": {
                "product": {"type": "string"},
                "quantity": {"type": "number"},
                "target_price": {"type": "number"},
            },
            "required": ["product", "quantity", "target_price"],
            "additionalProperties": False,
        },
    }},
)
print(resp.output_text)   # 一段严格符合 schema 的 JSON
```

```python
# === Chat Completions：用 response_format（schema 与上面 Responses 的完全一致）===
chat = client.chat.completions.create(
    model="gpt-5.5",
    messages=[{"role": "user", "content": "..."}],
    response_format={"type": "json_schema", "json_schema": {
        "name": "inquiry",
        "strict": True,
        "schema": {
            "type": "object",
            "properties": {
                "product": {"type": "string"},
                "quantity": {"type": "number"},
                "target_price": {"type": "number"},
            },
            "required": ["product", "quantity", "target_price"],
            "additionalProperties": False,
        },
    }},
)
```

> ⚠️ **strict 模式的硬约束**：schema 里每个 object 都要写 `additionalProperties: false`、且**所有字段都要进 `required`**（想表达「可选」就用 `["string", "null"]` 这类联合类型代替）。否则会报错。
> ⚠️ Structured Outputs（strict）需**较新的模型**支持，旧模型/旧快照可能只支持 JSON mode——以官网模型能力表为准。
>
> 💡 Python SDK 还支持直接传 **Pydantic 模型**自动解析（`client.responses.parse(..., text_format=你的Model)`），省去手写 schema。

---

## 5. 多模态：视觉 / 语音 / 图像

- **视觉（看图）**：把图片 URL 或 base64 连同问题一起发给支持视觉的模型，可读图表、截图、单据、手写。
- **语音转文字（STT）**：用转写接口把音频转成文字（会议记录、语音输入）。
- **文字转语音（TTS）**：把文本合成自然语音（播报、语音助手）。
- **实时语音（Realtime）**：低延迟语音对话，做语音 Agent / 实时翻译。
- **图像生成**：用图像模型按文字生成/编辑图片，可嵌进你的产品。

> 💡 多模态组合拳：上传一张产品照片 → 视觉识别 → 生成多语言营销文案 → TTS 配音，整条流水线可由 API 串起来。

---

## 6. 检索增强（RAG）与向量嵌入

模型不知道你的私有资料、最新数据；**RAG** 让它「边查你的知识库边答」。

📖 **原理三步**：① 把你的文档切块、用 **Embeddings（向量嵌入）** 转成向量存入向量库；② 用户提问时，把问题也转成向量，检索出最相关的几块；③ 把这些块连同问题一起塞给模型生成答案（带出处）。

```mermaid
flowchart LR
    D["你的文档"] -->|切块+Embedding| V[("向量库")]
    Q["用户提问"] -->|转向量| V
    V -->|检索最相关的几块| M["模型 + 问题 + 相关块"]
    M --> A["带出处的答案"]
```

```python
emb = client.embeddings.create(
    model="text-embedding-3-small",   # 现役默认（1536 维）；更强的是 text-embedding-3-large（3072 维）
    input="一段文本",
    dimensions=512,                   # 可选：缩维。3-系列支持降维，省存储、提检索速度，精度损失很小
)
vector = emb.data[0].embedding        # 存进向量库（pgvector / Pinecone / Milvus 等）
```

> 💡 `dimensions` 是被低估的省钱杠杆：把 large 从 3072 降到 1536 甚至更低，向量库存储和检索成本立降，召回质量通常只略降。

**做好 RAG 的关键**：合理切块（按语义、别切碎）、好的检索（必要时混合关键词+向量）、把「只依据检索内容回答、给出处」写进提示、对召回质量做评测（见第 9 章）。

> 对比：**RAG**（外挂知识、可实时更新、可溯源）vs **微调（Fine-tuning）**（改变模型风格/格式/固化技能，但不擅长灌入会变的事实）。多数「让它懂我的资料」需求用 RAG，不是微调。

---

## 7. Agent 与多步自动化

📖 **Agent** = 让模型在一个循环里**自主规划→调用工具→看结果→再决策**，直到完成目标，而非一问一答。

```mermaid
flowchart LR
    G["目标"] --> P["规划下一步"]
    P --> T["调用工具"]
    T --> O["看结果"]
    O -->|未完成| P
    O -->|完成/达上限| F["产出结果"]
```

- **构成**：一个「大脑」模型 + 一组工具（搜索、代码执行、调你的 API）+ 一个循环 + 停止条件。
- **OpenAI 的支持（2026 现状）**：官方主推 **Agents SDK**，配合 **Responses API** 与内置工具（`web_search`、代码执行、`computer_use` 计算机操作）可少写胶水代码搭出 Agent；ChatGPT 产品里则是成熟的 **Agent 模式**。
  > ⚠️ **重要时效**：旧的 **Assistants API 已公告弃用，2026-08-26 关停**——**新项目别再用 Assistants API**，直接走 **Responses API + Agents SDK**。
  ```python
  # Agents SDK 最小骨架（概念示意，具体以官网为准）
  from agents import Agent, Runner, function_tool

  @function_tool
  def get_price(sku: str) -> str:
      ...  # 你的真实查询逻辑

  agent = Agent(name="报价助手", instructions="帮客户查价并报价", tools=[get_price])
  result = Runner.run_sync(agent, "查一下 SKU-123 的价格并报价")
  print(result.final_output)
  # SDK 还提供 handoffs（交接给别的 agent）、guardrails（护栏校验）、tracing（全程追踪）
  ```
- **务实建议**：
  - 从**单一工具、单步**做起，跑通再加复杂度。
  - 设**硬性上限**（最多几步、最多花多少 token），防止失控空转烧钱。
  - 关键动作（付款、发邮件、改数据）插入**人工确认**。
  - 全程**记日志**，便于复盘它每一步为什么这么决策。

---

## 8. 成本、限流与可靠性

### 8.1 省钱
- **选对模型**：简单任务用便宜的小模型，难任务才上大模型（可做「先小模型试、不行再升级」的路由）。
- **控制输出长度**、精简系统提示、压缩历史（长对话做摘要而非全量回传）。
- **提示缓存（Prompt Caching）**：OpenAI 对**重复的长前缀自动缓存**（一般 ≥1024 token、命中可享缓存折扣）。要点：把**稳定不变的内容（系统提示、长背景、few-shot）放最前面**，把多变的用户输入放最后，命中率最高。可从返回的 `usage.prompt_tokens_details.cached_tokens` 看命中了多少。
- **批处理（Batch）**：能容忍延迟的大批量任务走 **Batch API**——**约 5 折价格、24 小时内完成**，对嵌入、离线清洗、批量生成极划算。

### 8.2 限流与稳健

```python
from openai import OpenAI, RateLimitError, APITimeoutError

client = OpenAI(max_retries=4, timeout=30)   # SDK 自带指数退避重试 + 超时
try:
    resp = client.responses.create(model="gpt-5.5", input="...")
except RateLimitError:
    ...   # 限流：稍后再试 / 降级到小模型
except APITimeoutError:
    ...   # 超时：重试 / 返回兜底文案
```

- ⚠️ 区分"限流 `429`「（等会儿再试）与」额度用尽"（需充值/提额）。
- 给关键链路准备**降级方案**（换小模型 / 返回兜底文案），别让 AI 故障拖垮整个功能。
- 高并发用 `AsyncOpenAI` + `asyncio` 并发请求。

### 8.3 流式输出（streaming）的消费

做聊天 UI 要边生成边显示。两套 API 事件不同：

```python
# Responses API：迭代语义事件，取 output_text 增量
with client.responses.stream(model="gpt-5.5", input="写首短诗") as stream:
    for event in stream:
        if event.type == "response.output_text.delta":
            print(event.delta, end="", flush=True)

# Chat Completions：取 delta.content
for chunk in client.chat.completions.create(model="gpt-5.5",
        messages=[{"role":"user","content":"写首短诗"}], stream=True):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

---

## 9. 评测（Evals）与质量保障

⭐ **顶尖与业余的分水岭：不靠「感觉答得不错」，而是用数据衡量。**
- **建评测集**：收集一批「输入 + 期望输出/判分标准」的真实样例。
- **自动评分**：用规则（精确匹配、是否含必备字段）或 **LLM-as-judge**（让另一个模型按 rubric 打分）批量评估。
- **回归测试**：改了提示词/换了模型，先在评测集上跑，确认没变差再上线。
- **线上监控**：抽样人工复核、记录用户反馈、追踪幻觉与失败案例。

> 💡 把提示词当代码：版本化管理、改动走评测、可回滚。这是把 AI 功能做稳的工程化基础。

---

## 10. 安全、隐私与企业治理

- 🔒 **密钥**：服务端保管、定期轮换、按项目分离、设用量上限；前端永不出现。
- 🔒 **提示注入防护**：见 1.3；尤其当模型能调用工具/访问外部内容时，注入可能演变成「诱导它执行危险操作」。
- **数据边界**：API 数据默认**不用于训练**（与网页个人档位不同）；仍应最小化上传敏感数据，按需签 DPA、用企业版。
- **内容安全**：用审核（Moderation）能力过滤有害输入输出；面向公众的产品尤其需要（**免费**）：
  ```python
  m = client.moderations.create(model="omni-moderation-latest", input="待检查的文本")
  if m.results[0].flagged:
      ...   # 命中有害类别，拦截或转人工
  ```
- **合规与可溯源**：记录调用日志、留存证据、对用户标明「AI 生成」，遵守所在地法规。
- **治理**：企业内统一管理 Key、设预算告警、建审批流程，避免 Key 泛滥与失控开销。

---

## 11. 心法与速查

### 11.1 三句心法
1. **「会用是消费，会造是生产」**——API + 工具调用让你把 GPT 嵌进自己的系统。
2. **「模型只请求，执行权在你」**——工具/Agent 的权限与安全由你的代码兜底。
3. **「没有评测就没有质量」**——拿数据说话，别靠手感。

### 11.2 选择速查
- 让它懂我的（会变的）资料 → **RAG**；改它的风格/格式/固化技能 → **微调**。
- 网页里给团队定制 → **自定义 GPT (+Actions)**；嵌进产品 → **API**。
- 要严格 JSON → **结构化输出**；要它调系统 → **函数调用**；要它自主多步 → **Agent（设上限）**。
- 省钱 → 小模型路由 + 缓存 + Batch + 控长度。

### 11.3 继续精进
- 通读 OpenAI 官方文档与 Cookbook（大量可跑示例）。
- 给自己的一个真实重复劳动（客服初筛 / 询盘抽取 / 周报）做一个 API 小工具并配评测。
- 关注模型更新日志，定期用评测集回归，决定要不要换新模型。

### 11.4 能力自测清单

读完本卷，你应该能：
- [ ] 分清并正确使用 Responses 与 Chat Completions 两套 API
- [ ] 写出函数调用：声明工具 → 接住 tool call → 回传结果
- [ ] 用结构化输出拿到严格符合 schema 的 JSON
- [ ] 搭一个最小 RAG（切块→嵌入→检索→带出处回答）
- [ ] 用 Agents SDK 搭一个带工具、带上限、带人工确认的 Agent
- [ ] 做流式输出、重试/超时、降级
- [ ] 用提示缓存 + Batch + 小模型路由把成本压下来
- [ ] 给 AI 功能建评测集、做回归、上监控
- [ ] 守住密钥、防注入、过滤内容、处理好数据边界与合规

---

> **结语**：基础卷让你把 ChatGPT 用顺手，进阶卷让你把 GPT 变成自己产品的一部分。顶尖不在于记住多少参数，而在于——**会拆任务、会接工具、会用数据衡量质量、会守住安全边界**。

*本手册可自由修改、打印、分发。与《ChatGPT 使用手册（基础卷）》配套使用。*
