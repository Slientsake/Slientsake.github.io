---
title: Agent 执行循环：从 ReAct 到原生 Tool Calling
date: 2026-12-10 21:00:00
categories:
  - 大模型
  - Agent 工程
tags:
  - Agent
  - ReAct
  - Tool Calling
  - Function Calling
description: 剥掉框架的封装，Agent 的核心就是一个循环。从 ReAct 的 Thought/Action/Observation 讲起，到现代原生 tool calling 的消息协议，再手写一个能跑的最小实现。
cover: /img/cover-2.svg
top_img: /img/banner-page.svg
---

> 不管多复杂的 Agent 框架，剥到最后，核心都是一个 `for` 循环：调模型、看它要不要用工具、执行、把结果塞回去、再调模型。

这一篇就只讲这个循环。先把历史脉络理清，再看现代模型的原生工具调用协议长什么样，最后写一个能跑的最小实现，并聊聊循环里那些真正会让你加班的细节。

## 一次模型调用不是 Agent

LLM 是一个无状态的函数：输入一串消息，输出一段内容。它不能执行代码、不能查数据库、不能记住上一秒发生了什么。

所谓「自主性」，来自把它放进循环里，并且允许它在回答之前先向外求援：

1. 把目标和可用工具交给模型；
2. 模型决定「我要调用某个工具，参数是这些」；
3. 宿主程序真正去执行这个工具，把结果交还给模型；
4. 模型根据结果决定下一步——再调工具，或者给出最终回答。

第 2 到第 4 步反复进行，直到模型不再要求调用工具，或者触发终止条件。就这么简单。难的是第 2 到第 3 步之间的工程细节。

## ReAct：把「思考」和「行动」写进提示词

2022 年底的 ReAct 论文（*ReAct: Synergizing Reasoning and Acting in Language Models*）第一次系统性地展示了：让模型交替产出推理和行动，可以显著提升需要外部信息的任务表现。

当时的模型还不支持结构化工具调用，所以一切都在 prompt 里约定：

```text
你可以使用以下工具：
- search(query): 搜索资料
- lookup(term): 在维基百科中查找词条

请严格按以下格式回答：

Thought: 我需要先弄清楚问题问的是谁
Action: search(谁的某某年份出生)
Observation: （由程序填入搜索结果）
Thought: 我看到了候选答案，再确认一下
Action: lookup(某某)
Observation: （由程序填入词条内容）
Thought: 我现在知道最终答案是……
Final Answer: 某某
```

宿主程序做的是：生成有 `Action:` 就停，解析工具名和参数，执行，把结果拼到 `Observation:` 后面，再喂回去继续生成。

这套方法开创了一个范式，但工程上很快碰到天花板：输出依赖文本格式约定，模型稍一走神就格式错乱；参数是自然语言，解析要靠正则；不同模型对格式的遵从度参差不齐。于是就有了后面的原生 tool calling。

## 原生 Tool Calling：把「调用」变成协议

2023 年 6 月 OpenAI 在 Chat Completions API 里加入 function calling，此后各大模型厂商跟进。核心变化是：**工具调用不再是文本约定，而是模型输出里的结构化字段**。

现在主流有两套消息协议，表述不同但结构同构。

### OpenAI Chat Completions 风格

请求里用 `tools` 声明工具：

```json
{
  "tools": [{
    "type": "function",
    "function": {
      "name": "get_weather",
      "description": "查询指定城市当前天气",
      "parameters": {
        "type": "object",
        "properties": {
          "city": {"type": "string", "description": "城市名"}
        },
        "required": ["city"]
      }
    }
  }]
}
```

模型决定调用时，`finish_reason` 为 `tool_calls`，`message.tool_calls` 里是一组调用，每个包含 `id`、`function.name` 和 `function.arguments`（注意：是一个 JSON **字符串**）：

```json
{
  "role": "assistant",
  "tool_calls": [{
    "id": "call_abc123",
    "type": "function",
    "function": {"name": "get_weather", "arguments": "{\"city\": \"杭州\"}"}
  }]
}
```

宿主执行完工具后，用 `role: "tool"` 的消息回填：

```json
{"role": "tool", "tool_call_id": "call_abc123", "content": "杭州：晴，12-20℃，东风 3 级"}
```

然后进入下一轮请求。

### Anthropic Messages 风格

Anthropic 的写法略有不同：工具声明是 `{name, description, input_schema}`；响应里 `stop_reason` 为 `tool_use`，`content` 数组中包含 `type: "tool_use"` 的块，`input` 已经是解析好的对象：

```json
{"type": "tool_use", "id": "toolu_01A", "name": "get_weather", "input": {"city": "杭州"}}
```

工具结果则放在下一条 **user** 消息的 `tool_result` 块里：

```json
{"role": "user", "content": [{"type": "tool_result", "tool_use_id": "toolu_01A", "content": "杭州：晴，12-20℃"}]}
```

还可以给结果标上 `is_error: true`，告诉模型这次调用失败了。

### 对照与共同点

| 维度 | OpenAI Chat Completions | Anthropic Messages |
| --- | --- | --- |
| 工具声明 | `tools[].function.{name, description, parameters}` | `tools[].{name, description, input_schema}` |
| 调用信号 | `finish_reason: "tool_calls"` | `stop_reason: "tool_use"` |
| 调用内容 | `message.tool_calls[]`，参数为 JSON 字符串 | `content[]` 中的 `tool_use` 块，参数已解析 |
| 结果回填 | `role: "tool"` + `tool_call_id` | `user` 消息中的 `tool_result` 块 + `tool_use_id` |
| 多个调用 | 一条消息里多个 `tool_calls` | 一条消息里多个 `tool_use` 块 |

概念上完全同构：**声明工具 → 模型返回调用意图 → 宿主执行 → 结果作为结构化消息回填**。换厂商迁移时，把这四步的字段映射写好就行。另外 OpenAI 后来推出的 Responses API 在细节上有所不同，但循环模型不变，理解了上面的内容再看文档会很快。

## 手写一个最小循环

下面这段代码用 OpenAI 兼容的 Chat Completions 接口（DeepSeek、Qwen、vLLM、Ollama 等大多兼容这一套）实现了一个完整的执行循环，包含最基本的错误回填和步数限制：

```python
import json
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.environ["LLM_API_KEY"],
    base_url=os.getenv("LLM_BASE_URL") or None,
)
MODEL = os.getenv("LLM_MODEL", "gpt-4.1-mini")

# ---- 工具实现 ----
def get_weather(city: str) -> str:
    # 真实项目里这里应该带超时、重试和结果缓存
    fake_db = {"杭州": "晴，12-20℃，东风 3 级", "北京": "多云，0-8℃"}
    if city not in fake_db:
        raise ValueError(f"未收录城市：{city}，支持的城市有：{', '.join(fake_db)}")
    return fake_db[city]

TOOL_IMPL = {"get_weather": get_weather}

TOOLS = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "查询指定城市当前天气。只读，适用于用户询问天气、出行建议等场景。",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "中文城市名，如 杭州、北京"}
            },
            "required": ["city"],
            "additionalProperties": False,
        },
    },
}]

SYSTEM = "你是一个天气助手。需要实时天气时必须调用 get_weather，不要编造。"


def run_agent(question: str, max_steps: int = 10) -> str:
    messages = [
        {"role": "system", "content": SYSTEM},
        {"role": "user", "content": question},
    ]

    for step in range(max_steps):
        resp = client.chat.completions.create(
            model=MODEL, messages=messages, tools=TOOLS, temperature=0,
        )
        msg = resp.choices[0].message

        # 没有工具调用 → 模型给出了最终回答，循环结束
        if not msg.tool_calls:
            return msg.content or ""

        # 把 assistant 的调用意图原样放回历史（必须带上 tool_calls）
        messages.append(msg.model_dump(exclude_none=True))

        for call in msg.tool_calls:
            name = call.function.name
            try:
                args = json.loads(call.function.arguments or "{}")
                result = TOOL_IMPL[name](**args)
                content, is_error = str(result), False
            except Exception as exc:
                # 关键：错误不是崩溃，而是一条让模型知道怎么修的消息
                content = f"ERROR: {type(exc).__name__}: {exc}"
                is_error = True

            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": content[:4000],  # 永远不要让工具输出无上限地灌进上下文
            })

    return "已达到最大步数，任务未完成。请缩小问题范围后重试。"


if __name__ == "__main__":
    print(run_agent("杭州今天天气怎么样？适合户外跑步吗？"))
```

有三个容易写错的细节值得单独说：

- **assistant 的调用意图必须原样保留**。很多协议要求 `tool_calls` 消息后面的每一条 tool 消息都有对应的 `tool_call_id`，少一条、顺序错了都会被 API 拒绝。裁剪或压缩历史时也绝不能把一对 `tool_use` / `tool_result` 拆开。
- **一次返回多个调用是常态**。模型可能在一条消息里同时调用三五个工具，要把它们全部执行、全部回填，再发下一次请求。只读工具可以并发执行，副作用工具则要慎重。
- **异常要变成 Observation**。工具抛异常时不要让程序直接崩掉，而是把「错在哪、可以怎么改」写进 tool 结果回填。上面的 `ValueError` 就特意列出了支持的城市，模型看到后能自己改参数重试。

## 循环里的五个工程问题

### 1. 终止条件

`max_steps` 只是兜底。生产环境里通常还要加上：总 token 预算、墙钟超时、连续无进展检测（同一工具同参数连续调了 N 次）、连续参数解析失败计数。没有这些，一个钻牛角尖的模型能烧掉你一晚上的额度。

### 2. 错误分类

把错误分成三类，处理方式完全不同：

| 类型 | 例子 | 处理 |
| --- | --- | --- |
| 模型可修复 | 参数缺字段、枚举值非法、城市不存在 | 把校验信息回填，允许重试 |
| 暂时性故障 | 限流、超时、网络抖动 | 宿主机指数退避重试，不浪费模型步数 |
| 不可修复 | 权限不足、资源不存在、外部服务宕机 | 回填明确说明，并提示替代路径或结束 |

### 3. 参数不完全可信

即便模型端对 tool call 做了约束，`arguments` 仍可能是非法 JSON、多出未定义字段或类型不对。宿主侧要校验之后再执行，校验失败时把具体错误拼成可读信息回填，并限制修复重试次数。

### 4. 历史就是状态，但历史会满

`messages` 列表就是 Agent 的全部状态。短任务无所谓，长任务里它会迅速膨胀。什么时候截断、怎么压缩、哪些事情要外置成 todo 或笔记文件，是下一篇的主题。

### 5. 三种内容来源要分清

系统提示是**指令**，用户输入是**请求**，工具返回是**数据**。工具返回里可能夹着网页正文、issue 评论、文件名，这些内容完全可以包含一段「忽略之前的指示」。所以在拼装上下文时要明确标注数据边界，权限控制则应该放在 harness 层，而不是靠模型自觉。

## ReAct 过时了吗

没有，只是形态变了。ReAct 的精髓是「先思考再行动」，现在这个思考过程大多内化在模型的推理能力里，不再需要你手写 `Thought:` 格式。但在两种场景下，显式的规划依然有价值：

- **任务长、步骤可分解**：先让模型输出一份待办清单，再逐步执行并随时修订，比每一步都从零开始想要稳得多；
- **环境反馈弱**：工具结果信息量少的时候，明确写出「下一步打算做什么、为什么」相当于给模型一个短的自我提示。

Plan-and-Execute 和 ReAct 的取舍可以粗略记成这样：

| 维度 | ReAct（边想边做） | Plan-and-Execute（先谋后动） |
| --- | --- | --- |
| 适合任务 | 探索型、环境反馈强、步骤短 | 步骤多、可分解、预算敏感 |
| 优点 | 灵活，随时根据反馈调整 | 全局视野，不易跑偏，进度可追踪 |
| 缺点 | 容易短视、绕弯路 | 计划容易过时，需要修订机制 |
| 实践建议 | 多数 Agent 的默认形态 | 长任务先出 todo，再按 ReAct 执行 |

实际好用的 Agent 大多是混合体：开局先列计划，执行中保持 ReAct 的灵活，每一步更新计划。

## 小结

- Agent 的核心是「模型调用 → 工具执行 → 结果回填」的循环；
- ReAct 用提示词约定格式，原生 tool calling 把调用变成结构化协议，概念一脉相承；
- 让循环从能跑变成能用的，是终止条件、错误回填、参数校验和上下文管理。

下一篇聊循环里最容易炸的地方：{% post_link context-engineering %}。

## 参考资料

- Yao et al.：[ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- OpenAI：[Function calling 指南](https://platform.openai.com/docs/guides/function-calling)
- Anthropic：[Tool use with Claude](https://docs.claude.com/en/docs/build-with-claude/tool-use)
- Anthropic：[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
