---
title: 结构化输出工程：JSON Mode、Schema 约束与校验
date: 2023-11-22 20:00:00
categories:
  - 大模型
  - 应用实践
tags:
  - 结构化输出
  - JSON Schema
  - 工程实践
description: 让模型稳定吐出能直接喂给程序的 JSON，光靠「请输出 JSON」远远不够。从 JSON Mode 到 Schema 校验与自动修复，梳理一套靠谱的工程做法。
cover: /img/cover-1.svg
top_img: /img/banner-page.svg
---

> 应用要调下游接口、要入库、要展示，就必须把模型的自由文本变成结构化数据。2023 年 11 月 OpenAI 推出 JSON Mode 后，「输出合法 JSON」有了第一层保障，但离生产可用还差好几步。

## 三代方案的能力边界

| 方案 | 保证合法 JSON | 保证符合 Schema | 说明 |
| --- | --- | --- | --- |
| 提示词要求 + 正则提取 | 否 | 否 | 会出现多余解释、缺括号、字段名漂移 |
| JSON Mode | 是 | 否 | 能输出语法正确的 JSON 对象，但字段和类型要自己校验 |
| Schema 约束 / 工具调用格式 | 是 | 基本是 | 把字段、类型、枚举写进声明式 schema |

很多人用了 JSON Mode 就以为万事大吉，结果下游仍会因为缺字段、数字变成字符串、枚举拼错而报错——因为「语法合法」和「业务合法」是两回事。

## 设计好 Schema

让 Schema 既约束模型、又服务业务：

- **字段少而精**：一次只让模型填必要字段，推断得出的字段交给代码算；
- **类型与枚举收窄**：`status` 用 `enum: ["approved", "rejected", "pending"]`，不要留给模型自由发挥；
- **必填项明确**，可选字段在描述里说明何时为空；
- **用 description 写清判定标准**：例如「confidence 为 0 到 1 之间的浮点数，表示结论置信度」；
- **避免深层嵌套**：层级越深，模型漏字段的概率越高。

## 校验与重试循环

无论用哪种模型能力，程序侧校验都不能省。以 Pydantic 为例：

```python
from pydantic import BaseModel, ValidationError

class Verdict(BaseModel):
    category: str
    confidence: float
    reason: str

def parse_with_retry(raw: str, attempts=2):
    for _ in range(attempts + 1):
        try:
            return Verdict.model_validate_json(raw)
        except ValidationError as e:
            # 把结构化错误回填给模型，要求只修正错误、不改其余内容
            raw = ask_model_to_fix(raw, str(e))
    raise RuntimeError("structured output failed")
```

回填错误信息时附上具体报错字段和约束（「confidence 必须是 0-1 的数字，你输出了 'high'」），修复准确率远高于简单重试一次。

## 其他容易踩的坑

- **流式解析**：边生成边解析 JSON 需要增量解析器，字段未闭合时先缓存，别对半截字符串直接 `json.loads`；
- **模型喜欢加 Markdown 代码块**：即使要求只输出 JSON，仍可能包在 ```json 里，解析前要剥离；
- **拒绝与空值**：模型拒答时无法满足 schema，schema 里应显式包含「无法判断」的合法取值或错误分支；
- **中文与转义**：字段值里出现引号、换行时依赖模型自行转义不可靠，靠解析库兜底；
- **版本兼容**：Schema 变更要向前兼容，新旧字段并存一段时间，避免上游调用方大面积失败。

结构化输出是大模型应用里最值得投资的工程细节之一：Schema 设计清晰、校验分层、失败可修复，整条数据管道的稳定性会立刻上一个台阶。
