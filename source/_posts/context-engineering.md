---
title: 上下文工程：让长任务里的 Agent 不失忆
date: 2026-12-11 21:00:00
categories:
  - 大模型
  - Agent 工程
tags:
  - 上下文工程
  - Agent
  - Prompt Caching
  - 上下文压缩
description: 模型没有记忆，上下文窗口就是 Agent 的全部工作记忆。讲清楚上下文为什么会退化、该如何分层装配、什么时候压缩、压缩时不能丢什么，以及怎样让提示缓存稳稳命中。
cover: /img/cover-3.svg
top_img: /img/banner-page.svg
---

> Agent 跑上几十步之后开始「失忆」「跑偏」「复读」，很多人第一反应是模型不行。其实更常见的原因是：上下文已经被撑坏了。

工具输出洪水般灌进来，早期的任务约束被挤出窗口，压缩摘要写得含糊其辞……模型不是变笨了，是它的工作记忆被污染了。这一篇专门聊**上下文工程（context engineering）**——把有限的上下文窗口当作最稀缺的资源来经营。

## 上下文窗口是工作记忆，不是仓库

两个被反复验证的现象：

- **Lost in the middle**：Liu 等人的研究发现，关键信息放在长文本的开头或结尾时模型利用得最好，夹在中间时明显变差。也就是说上下文不是越长越好，中段内容会被系统性地忽略。
- **Context rot**：随着输入变长，模型对细节的召回和指令遵从都会下降。可以理解为注意力被稀释了——每多塞一段无关内容，重要信息的「权重」就少一分。

结论很直接：**每往上下文里放一段内容，都要问一句「它值得占这个位置吗」**。预加载整个代码库、把所有工具输出原样重放，是最常见的反模式。

## 上下文的分层结构

把上下文想象成操作系统的存储层次：越靠上的越稳定、越靠下的越新鲜。一个比较实用的分层是这样的：

| 层 | 内容 | 生命周期 | 放在哪 |
| --- | --- | --- | --- |
| 静态前缀 | 系统提示、工具 schema、行为准则 | 整个会话不变 | 最前，缓存友好 |
| 项目记忆 | `AGENTS.md`、项目约定、目录说明 | 会话级 | 按需注入 |
| 会话状态 | 目标、约束、待办、关键决策 | 持续更新 | 独立的短状态块或文件 |
| 近端轨迹 | 最近几轮调用与结果 | 滚动窗口 | 原始保留 |
| 远端历史 | 更早的步骤 | 被压缩 | 摘要替换原文 |
| 外部知识 | 代码、文档、日志 | 用时再取 | 检索工具按需读取 |

关键在于：**稳定的放前面，易变的放后面；重要的放固定位置，琐碎的外置出去**。

## 五个核心手法

### 1. 工具输出整形

工具输出是上下文膨胀的头号元凶。一个 `cat` 可能就是几万 token，一次测试跑完的日志能到几十万字符。有一个很好用的原则：**让模型看结构，把细节留在磁盘上**。

```python
def truncate_tool_output(text: str, head: int = 60, tail: int = 40, max_chars: int = 8000) -> str:
    """保留头尾，中间用提示替代；超长时同时落盘，把路径告诉模型。"""
    if len(text) <= max_chars:
        return text
    lines = text.splitlines()
    if len(lines) > head + tail:
        kept = lines[:head] + [f"...（省略 {len(lines) - head - tail} 行）..."] + lines[-tail:]
    else:
        kept = [text[: max_chars // 2], "...（中间省略）...", text[-max_chars // 2 :]]
    return "\n".join(kept) + "\n（输出过长已截断，可用 grep/head 查看完整内容）"
```

对不同的工具做不同的整形：搜索结果保留标题与摘要、大结果分页并返回游标、表格数据给 schema 加前几行样例、日志保留错误行及其上下文。**截断时永远要告诉模型「还有更多」以及「怎么拿」**，否则它会以为这就是全部。

### 2. 在阈值处压缩（compaction）

压缩不是等到爆窗才做的抢救，而应该是常规操作。常见做法是当上下文使用量达到预算的 60%–75% 时触发：

1. 先**外置**：把目标、约束、已做的决策、改过的文件、未解决的错误追加到 `notes.md` 或 todo 状态里；
2. 再**摘要**：让模型把较早的对话压成一份结构化摘要（目标 / 已完成 / 进行中 / 关键约束 / 文件与命令 / 未解决问题）；
3. 最后**替换**：用「摘要 + 最近几轮原始消息」重建消息历史。

```python
def compact_if_needed(messages, budget_tokens, threshold=0.7):
    if count_tokens(messages) < budget_tokens * threshold:
        return messages
    cut = len(messages) - KEEP_RECENT   # 保留最近若干条原始消息
    cut = align_to_turn_boundary(messages, cut)  # 绝不在 tool_call / tool_result 之间切
    older, recent = messages[:cut], messages[cut:]
    summary = summarize_with_llm(older)  # 输出结构化摘要，并要求保留路径、ID、错误信息
    rebuilt = [messages[0], {"role": "system", "content": f"<summary>\n{summary}\n</summary>"}] + recent
    return rebuilt
```

两个实战细节：

- **压缩点必须对齐完整轮次**。如果把一条带 `tool_calls` 的 assistant 消息留在外面、对应的 tool 结果留在里面（或反过来），下一次请求会被 API 直接拒绝。
- **摘要要具体**。写成「用户想查询一些资料」是没用的；要写成「用户要对比 A 与 B，已确认 B 延迟更低，但 A 支持批量；已修改 `src/sync.py` 第 42 行，测试 `test_sync_retry` 仍失败，报错为 …」。模糊的摘要等于把记忆洗掉了。

### 3. 把状态外置到文件

让 Agent 把待办和进展写进 `todo.md`、`plan.md`、`scratchpad.md` 这类文件，好处是三重的：上下文里只需要一个很短的索引；崩溃或换会话后可以凭文件续跑；人也能直接看懂它打算干什么。

Anthropic 在谈上下文工程时反复强调一个词：**just-in-time**。不要把可能用到的信息提前塞进上下文，而是保留轻量的引用（路径、ID、查询语句），需要时再读。

### 4. 用子代理隔离噪声

有一类子任务天然「噪声大、结论短」：翻三十个文件找调用链、跑五组实验对比结果。让主代理自己做，上下文立刻被过程材料塞满。交给子代理去做，它在自己的窗口里折腾，结束时只回一份结论和证据指针（文件路径、行号、URL）。

这就是子代理最重要的价值——不是「多个模型更聪明」，而是**上下文隔离**。第六篇会展开。

### 5. 缓存友好的布局

Prompt caching 的机制并不神秘：模型服务端把前缀的 KV 缓存下来，下一次请求如果**开头逐字节一致**，就可以跳过重算，成本大幅下降（命中读取通常只有正常输入价的十分之一左右），首 token 延迟也显著变低。

想让缓存命中，记住几条规矩：

- **稳定内容放最前，动态内容放最后**：系统提示、工具定义这类不变的部分放最前；时间戳、随机 ID、用户输入、工具结果放后面；
- **别在会话中途改前缀**：改一个字的系统提示、增删一个工具、调整一下工具列表的顺序，都会让前缀失效，整段重算；
- **序列化要稳定**：自己拼 JSON 的地方固定 key 的顺序与工具排序，否则「看起来一样」的两个请求字节层面并不一样；
- **压缩与缓存是一对矛盾**：每次压缩都会让系统提示之后的历史全部失效。所以压缩不要过于频繁，触发阈值要选得合理。

不同厂商的开启方式不一样：Anthropic 需要在消息块上显式标记 `cache_control`，支持 5 分钟和 1 小时两种 TTL；OpenAI 对超过一定长度的请求自动生效，无需改代码；Gemini 同时提供隐式与显式缓存。机制细节常变，设计消息布局的原则是通用的。

## 一个预算分配的例子

假设窗口 200k token，给了 Agent 一个较长的任务，可以这样分配（数字只是示意）：

| 分区 | 预算 | 说明 |
| --- | --- | --- |
| 系统提示 + 工具定义 | 8k | 稳定前缀，吃缓存 |
| 项目记忆 | 4k | `AGENTS.md` 摘要 |
| 任务状态 | 2k | todo、约束、关键决策 |
| 近期轨迹 | 80k | 原始消息滚动窗口 |
| 检索结果与工具输出 | 50k | 经整形后进入 |
| 输出预留 | 20k | 给模型回答的余量 |
| 触发压缩的余量 | 36k | 到 120k–140k 左右就压缩 |

有了这张表，「上下文用了多少、该压缩了没有」就变成了一个可以监控和测试的工程指标，而不是拍脑袋。

## 反模式清单

- 每轮都把全部历史和完整工具输出重新发给模型；
- 把当前时间精确到秒写进系统提示，导致缓存永远不命中；
- 压缩摘要写成泛泛而谈的概述，丢掉了文件路径、错误信息、ID 和已做的决定；
- 上下文里塞了几十个工具定义，光 schema 就占了上万 token；
- 只在爆窗时才手忙脚乱地截断，而且不告诉模型内容被截了。

上下文工程没有一招制胜的魔法，靠的是把「放什么、何时放、放多久」当成一等公民来设计。下一篇聊放进上下文的另一半：{% post_link tool-design %}。

## 参考资料

- Liu et al.：[Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- Anthropic：[Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Anthropic：[Prompt caching 文档](https://docs.claude.com/en/docs/build-with-claude/prompt-caching)
- OpenAI：[Prompt caching 指南](https://platform.openai.com/docs/guides/prompt-caching)
