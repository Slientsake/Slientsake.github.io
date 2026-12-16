---
title: MCP 协议：给 Agent 装上标准化的手和脚
date: 2026-12-13 21:00:00
categories:
  - 大模型
  - Agent 工程
tags:
  - MCP
  - 协议
  - Agent
  - 工具生态
description: Model Context Protocol 用一套 JSON-RPC 约定，把「工具从哪来」从 M×N 的胶水代码里解放出来。梳理 MCP 的架构、原语、握手与调用流程，手写一个最小的 stdio server，并聊聊它的安全边界。
cover: /img/cover-2.svg
top_img: /img/banner-page.svg
---

> 在 MCP 之前，每一个 Agent 应用要接每一个数据源，都得写一份私有适配。M×N 的胶水代码，催生了 MCP——它想当的是 AI 应用世界里的 USB-C 接口。

Model Context Protocol（MCP）由 Anthropic 在 2024 年 11 月开源。一年多时间里，从编辑器、桌面应用到各种 Agent 框架都开始支持它。这一篇不堆术语，按「为什么需要 → 架构长什么样 → 协议怎么握手 → 自己写一个 → 哪里会踩坑」的顺序讲清楚。

## 为什么需要一个协议

假设你写了一个 Agent，能读本地文件、查 GitHub issue、连内部工单系统。现在市面上有十种 Agent 宿主（IDE 插件、桌面客户端、命令行工具……），每种都要求你为它单独写一套工具接入；反过来，每种宿主都要为每个数据源再写一遍适配。

MCP 把这件事拆成两边：**宿主实现一次 MCP 客户端，数据源实现一次 MCP 服务器**，两边按同一份协议说话。客户端不必知道服务器背后是 SQLite 还是 HTTP API，服务器也不必知道对面是哪家的 Agent。

## 架构：Host、Client 与 Server

- **Host**：用户直接交互的那个 AI 应用，比如桌面客户端或 IDE，它负责运行模型、装配上下文、执行权限策略。
- **Client**：Host 内部为每个 Server 建立的连接器，一个 Client 对应一个 Server。
- **Server**：对外提供能力的一方，可以是本地子进程，也可以是远程服务。

```text
+----------------------------------------------+
|  Host（Agent 应用）                          |
|                                              |
|   Client A <----> Server A（本地文件系统）   |
|   Client B <----> Server B（GitHub）         |
|   Client C <----> Server C（内部工单系统）   |
+----------------------------------------------+
```

传输层有两种常见形态：

| 传输方式 | 适用场景 | 特点 |
| --- | --- | --- |
| stdio | 本地工具 | Host 把 Server 作为子进程启动，通过标准输入输出交换消息，零网络端口 |
| Streamable HTTP | 远程服务 | 单端点 HTTP，POST 发消息、响应可以是 JSON 或 SSE 流；2025-03-26 版规范起取代了早期的 HTTP+SSE 双端点方案 |

不管哪种传输，消息格式都是 **JSON-RPC 2.0**：请求带 `id` 与 `method`，响应带 `result` 或 `error`，通知没有 `id` 也不需要响应。

## 三类原语：Server 能给什么

这是 MCP 最核心的部分。Server 向客户端暴露三种东西：

| 原语 | 控制方 | 说明 | 典型方法 |
| --- | --- | --- | --- |
| Tools | 模型 | 可调用的函数，可能有副作用 | `tools/list`、`tools/call` |
| Resources | 应用/用户 | 可读取的上下文数据，用 URI 标识 | `resources/list`、`resources/read` |
| Prompts | 用户 | 预置的提示词模板 | `prompts/list`、`prompts/get` |

工具（Tools）是大家最熟悉的：和前面讲的原生 tool calling 一一对应。Resources 更像是「可挂载的资料」，比如一个文件、一条数据库记录，由客户端决定怎么呈现给模型。Prompts 则是服务端提供的模板，让用户主动选用。

反过来，客户端也能向 Server 提供能力：

- **Sampling**：Server 在处理请求时，反过来请客户端的模型做一次补全；
- **Roots**：告诉 Server 它可以操作的目录或资源边界；
- **Elicitation**：Server 需要用户补充信息时（比如确认某个参数），通过客户端向用户发问。

## 一次会话是怎么建立的

以 2025-06-18 版规范为例，过程大致如下。

**第一步：握手。** 客户端发送 `initialize`，带上自己支持的协议版本、能力与身份：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {},
    "clientInfo": {"name": "demo-agent", "version": "0.1.0"}
  }
}
```

Server 返回协商后的版本、自己的能力和身份：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-06-18",
    "capabilities": {"tools": {}},
    "serverInfo": {"name": "wordcount", "version": "0.1.0"}
  }
}
```

然后客户端发送 `notifications/initialized` 通知，握手结束。协议版本是协商出来的：两边取共同支持的版本，如果对不上，客户端应当断开。

**第二步：发现能力。** 客户端调用 `tools/list`（支持 `cursor` 分页）：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

返回的工具定义和前面见过的几乎一样：`name`、`description`、`inputSchema`。

**第三步：调用。** `tools/call` 带上名字和参数：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "count_words",
    "arguments": {"text": "hello mcp world"}
  }
}
```

结果是一组内容块，并带一个 `isError` 标志：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [{"type": "text", "text": "3 个词"}],
    "isError": false
  }
}
```

内容块除了纯文本，还可以是图片、音频或内嵌资源；较新的规范还提供了 `structuredContent` 来返回机器可读的结构化结果。

此外，Server 可以在工具列表变化时发 `notifications/tools/list_changed` 通知客户端刷新；长耗时调用可以通过 `notifications/progress` 报告进度，客户端也能用 `notifications/cancelled` 取消请求。

## 手写一个最小 stdio server

不依赖任何 SDK，用 Python 标准库就能把上面几条消息串起来。这段代码可以直接跑：

```python
import json
import sys

TOOLS = [{
    "name": "count_words",
    "description": "统计一段文本的词数（按空白切分）。只读、无副作用。",
    "inputSchema": {
        "type": "object",
        "properties": {
            "text": {"type": "string", "description": "要统计的文本"}
        },
        "required": ["text"],
        "additionalProperties": False,
    },
}]


def handle(msg: dict):
    method = msg.get("method")
    mid = msg.get("id")

    if method == "initialize":
        return {
            "jsonrpc": "2.0", "id": mid,
            "result": {
                "protocolVersion": msg.get("params", {}).get("protocolVersion", "2025-06-18"),
                "capabilities": {"tools": {}},
                "serverInfo": {"name": "wordcount", "version": "0.1.0"},
            },
        }

    if method == "notifications/initialized":
        return None  # 通知不需要响应

    if method == "tools/list":
        return {"jsonrpc": "2.0", "id": mid, "result": {"tools": TOOLS}}

    if method == "tools/call":
        params = msg.get("params", {})
        if params.get("name") != "count_words":
            return {"jsonrpc": "2.0", "id": mid, "result": {
                "content": [{"type": "text", "text": f"未知工具：{params.get('name')}"}],
                "isError": True,
            }}
        text = (params.get("arguments") or {}).get("text", "")
        return {"jsonrpc": "2.0", "id": mid, "result": {
            "content": [{"type": "text", "text": f"{len(text.split())} 个词"}],
            "isError": False,
        }}

    if mid is not None:
        return {"jsonrpc": "2.0", "id": mid, "error": {"code": -32601, "message": f"Method not found: {method}"}}
    return None


if __name__ == "__main__":
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        try:
            msg = json.loads(line)
        except json.JSONDecodeError:
            out = {"jsonrpc": "2.0", "id": None, "error": {"code": -32700, "message": "Parse error"}}
            print(json.dumps(out), flush=True)
            continue
        resp = handle(msg)
        if resp is not None:
            print(json.dumps(resp, ensure_ascii=False), flush=True)
```

有一个经典坑必须提醒：**stdio 模式下，标准输出只能写协议消息，日志一律写标准错误**。不小心在代码里 `print("debug...")` 到 stdout，客户端解析 JSON 就会失败，而且报错信息往往令人一头雾水。

真实的 server 还要处理并发请求、分页游标、资源与提示词原语，以及取消和进度通知。生产项目直接用官方 SDK 更省事：Python 的 `mcp` 包、TypeScript 的 `@modelcontextprotocol/sdk` 都把这些样板封装好了。

## 把 MCP 接进 Agent 时要注意什么

### 工具数量会迅速吃掉上下文

每接一个 server，它的工具 schema 就会被注入上下文。装五个 server，可能就多了几十个工具、上万 token 的固定开销，还会拉低工具选择的准确率。所以更合理的做法是：**按项目或任务启用需要的 server**，而不是把所有东西一股脑挂上去；工具特别多的 server 可以考虑按需加载或只暴露子集。

### 信任边界在哪里

本地 stdio server 是以你的用户权限运行的第三方代码，能读文件、能执行命令。远程 server 则引入了网络与授权问题。规范里的授权模型基于 OAuth，把授权服务器和资源服务器分开，客户端通过授权拿到访问令牌。

安全上几个已经讨论得比较多的风险点：

- **工具投毒（tool poisoning）**：恶意 server 把指令藏在工具描述里，模型读了描述就可能被诱导。工具描述本身也是上下文，也是不可信输入。
- **rug pull**：server 某次更新后悄悄改了工具定义或行为。对敏感环境，锁定版本、变更审查很有必要。
- **混淆代理（confused deputy）**：server 借着自己的权限，被诱导去访问它本不该替调用方访问的资源。
- **跨 server 数据外泄**：一个 server 返回的数据里附带指令，诱导 Agent 把数据发给另一个 server。

通用的缓解措施和前文一致：最小权限、限制可访问目录与网络、高风险动作人工确认、把工具输出当数据而非指令、记录完整调用审计。

### 什么时候不需要 MCP

这一点常被忽略：**MCP 不是必需品**。如果你的 Agent 是单体应用，只有三五个内部函数要暴露，直接写原生 tool calling 更简单——少一层进程、少一套协议、少一个信任边界。MCP 的价值在于**跨应用复用**和**进程/权限隔离**：同一个工具想让多个宿主都能用，或者工具本身属于另一个团队、另一套权限体系，这时协议的价值才显现出来。

## 小结

- MCP 是 Host、Client、Server 之间的 JSON-RPC 协议，stdio 用于本地、Streamable HTTP 用于远程；
- Server 提供 Tools、Resources、Prompts 三类原语，客户端提供 Sampling、Roots、Elicitation 等能力；
- 会话从 `initialize` 握手开始，经 `tools/list` 发现，`tools/call` 调用；
- 写 stdio server 时 stdout 只能写协议消息；
- 接入时控制工具数量，认清信任边界，简单场景别硬上协议。

下一篇聊多代理：{% post_link subagent-orchestration %}。

## 参考资料

- Model Context Protocol：[官方文档](https://modelcontextprotocol.io/)
- Model Context Protocol：[规范](https://modelcontextprotocol.io/specification/)
- Anthropic：[Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
- MCP：[Python SDK](https://github.com/modelcontextprotocol/python-sdk)
