---
title: Function Calling 从概念到实现：让模型学会调工具
date: 2023-07-08 10:00:00
categories:
  - 大模型
  - Agent 工程
tags:
  - Function Calling
  - 工具调用
  - Agent
description: 模型不执行函数，它只输出「想调哪个函数、传什么参数」。把 schema 定义、调用、执行、结果回填四步走通，就是今天所有 Agent 的起点。
cover: /img/cover-2.svg
top_img: /img/banner-page.svg
---

> 2023 年 6 月 OpenAI 在接口里加入 function calling 能力后，让模型调用工具从「用正则从自由文本里抠 JSON」进化成了标准的协议交互。理解这一层，是后面所有 Agent 框架的地基。

## 职责边界：模型只提议，应用才执行

一个常见的误解是「模型自己调用了函数」。实际上模型做的事情只有一件：根据工具定义和用户问题，生成一段结构化的调用意图，例如：

```json
{
  "name": "get_weather",
  "arguments": { "city": "Shanghai", "unit": "celsius" }
}
```

真正的校验、执行、权限检查、超时重试全部发生在应用侧。模型是「提议者」，应用是「执行者」，这条边界也是安全设计的第一原则。

## 工具如何定义

经典格式是一个 JSON Schema 对象：

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "查询指定城市当前天气",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "城市名称，如 北京"},
                "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
            },
            "required": ["city"]
        }
    }
}]
```

三个要点：函数名与描述要让模型明白**何时该用**；参数尽量用 `enum`、`required`、类型约束收窄；描述里写清格式而不是靠模型猜。

## 最小调用循环

```python
messages = [{"role": "user", "content": "上海今天多少度？"}]

while True:
    resp = chat(messages, tools=tools)
    msg = resp["choices"][0]["message"]
    messages.append(msg)
    if not msg.get("tool_calls"):
        print(msg["content"])       # 模型给出最终回答
        break
    for call in msg["tool_calls"]:
        fn = call["function"]["name"]
        args = json.loads(call["function"]["arguments"] or "{}")
        try:
            result = registry[fn](**args)
        except Exception as e:
            result = {"error": str(e)}   # 错误也回填，让模型尝试修正
        messages.append({
            "role": "tool",
            "tool_call_id": call["id"],
            "content": json.dumps(result, ensure_ascii=False)
        })
```

循环里不要忘记三件事：**最大步数限制**（防止死循环）、**参数校验**（模型可能编造字段或类型）、**超时与重试**（工具调用的真实世界很脆弱）。

## 工程实践要点

- **错误信息要可行动**：「city 参数不能为空，请询问用户」比「invalid request」更能帮模型恢复；
- **工具数量控制**：一次给几十个工具会让选择准确率明显下降，按意图分组或先做工具检索；
- **结果别太长**：返回值截断或摘要，避免一次工具输出挤爆上下文；
- **写操作需二次确认**：模型参数再合理，发邮件、删数据、付款也要有人类审批或幂等保护；
- **幂等设计**：模型重试同一调用很常见，服务端要能安全去重。

## 与 ReAct 文本范式的区别

ReAct 靠提示词让模型输出 `Action: xxx` 文本，再靠正则解析；function calling 把工具定义与调用格式交给模型原生能力，参数是合法 JSON，调用带唯一 ID，可并行发起多个调用。代价是绑定具体模型接口——但思想一致：**声明工具 → 模型提出调用 → 应用执行 → 结果回填**。这四步后来被 MCP 等协议标准化，成为 Agent 生态的共同语言。
