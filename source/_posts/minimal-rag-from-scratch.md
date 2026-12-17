---
title: 从零实现一个最小 RAG 系统
date: 2023-03-08 10:00:00
categories:
  - 大模型
  - 应用实践
tags:
  - RAG
  - 检索增强
  - Python
description: 不依赖任何框架，用一百行不到的 Python 搭一个能回答私有文档问题的 RAG，把每个环节的细节讲透。
cover: /img/cover-3.svg
top_img: /img/banner-page.svg
---

> RAG（Retrieval-Augmented Generation）的骨架只有四步：切块、编码、检索、拼进提示词。先手写一遍最小版本，比直接上框架更容易知道问题出在哪。

## 整体流程

```text
文档 → 文本抽取 → 切块(chunk) → Embedding → 向量库
问题 → Embedding → Top-K 检索 → 组装提示词 → LLM 生成回答（附来源）
```

下面用伪代码风格写出核心实现，替换成任意厂商的 Embedding 与 Chat 接口都能跑。

## 第一步：切块

```python
def split_text(text, size=500, overlap=80):
    chunks, start = [], 0
    while start < len(text):
        chunks.append(text[start:start + size])
        start += size - overlap
    return chunks
```

按字符数切最简单，真实场景更好的是按段落、标题、句子边界切分，再控制块大小。`overlap` 的作用是让被切断的语义在相邻块里保留尾巴，避免答案卡在边界上丢失。经验值：中文块 300–800 字，重叠 10%–20%。

## 第二步：向量化与检索

```python
import numpy as np

def embed_batch(texts):
    # 调用 Embedding API，返回 shape: [n, d] 的矩阵
    ...

docs = [c for page in pages for c in split_text(page)]
vecs = embed_batch(docs)
vecs = vecs / np.linalg.norm(vecs, axis=1, keepdims=True)

def search(question, k=4):
    q = embed_batch([question])[0]
    q = q / np.linalg.norm(q)
    scores = vecs @ q
    idx = np.argsort(-scores)[:k]
    return [(docs[i], float(scores[i])) for i in idx]
```

小规模数据用矩阵乘就够了，不需要向量数据库。关键是记住要对向量做归一化，点积才等价于余弦相似度。

## 第三步：组装提示词

```python
def answer(question):
    hits = search(question, k=4)
    if hits[0][1] < 0.35:          # 相似度过低，宁可拒答
        return "文档里没有找到相关信息。"
    ctx = "\n\n".join(f"[{i+1}] {c}" for i, (c, _) in enumerate(hits))
    prompt = f"""根据下面的资料回答问题，资料不足时明确说不知道，并标注引用编号。

资料：
{ctx}

问题：{question}"""
    return chat(prompt)
```

这段提示词做了两件事：限定只能依据资料回答，以及要求标注来源。前者抑制自由发挥，后者方便人工核对。

## 常见问题与改进方向

- **割裂的上下文**：可让相邻块带上一级标题或前一块的摘要；
- **检索不准**：用更强的 Embedding 模型、加 BM25 混合检索与重排；
- **答非所问**：检查是检索没召回，还是召回后被模型忽略了——前者调检索，后者调提示词和阈值；
- **没有评估**：准备 30 个带标准答案的问题，分别测有无 RAG 的正确率。

最小系统最大的价值是「可控」：每个变量都能单独替换、单独验证。后续所有高级 RAG 技巧，都是在这四步上做加法。
