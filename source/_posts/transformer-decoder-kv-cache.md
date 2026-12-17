---
title: Transformer 解码器精讲：KV Cache 是怎么来的
date: 2023-01-22 20:00:00
categories:
  - 大模型
  - 基础原理
tags:
  - Transformer
  - 注意力机制
  - KV Cache
description: 自回归生成为什么慢、KV Cache 缓存了什么、显存到底占多少，一篇把账算清楚。
cover: /img/cover-2.svg
top_img: /img/banner-page.svg
---

> 几乎所有推理加速技术，都绕不开对 KV Cache 的处理：要么省它（GQA、量化、驱逐），要么复用它（前缀缓存），要么绕开它（线性注意力）。先把原理和显存账算明白。

## 解码器的一层里发生了什么

Decoder-only Transformer 每一层包含两个子块：因果自注意力（Causal Self-Attention）和前馈网络（FFN），中间用残差和 LayerNorm/RMSNorm 连接。

注意力里，每个 token 的隐状态分别投影出查询 Q、键 K、值 V，输出的本质是「用 Q 和所有历史 K 算相似度，再按权重加权求和 V」：

```text
Attention(Q, K, V) = softmax( Q · Kᵀ / √d_k + M ) · V
```

其中 M 是上三角为负无穷的因果掩码，保证第 t 个位置只能看到 1..t。很多初学者会误以为掩码遮住了「未来」，所以历史不需要保留——恰恰相反，历史 token 的 K、V 在之后的每一步计算里都要被反复使用。

## KV Cache：用显存换计算

生成第 t 个 token 时，只有第 t 个位置的 q、k、v 是新的；前 t-1 个位置的 K、V 与上一步完全相同。如果没有缓存，每一步都要重算整段前缀的投影，总计算量随序列长度平方增长。

KV Cache 的做法很直接：**每层为每个历史位置存下 K 和 V**。解码到第 t 步时只需：

1. 对新 token 算 q、k、v；
2. 把新的 k、v 追加进缓存；
3. 用 q 与完整的 K(1..t) 做注意力，得到输出。

复杂度从「每步重算前缀」变成「每步只算一个新 token + 一次注意力」，解码吞吐因此提升一个数量级。

## 显存账：一个公式

每 token 的 KV Cache 字节数：

```text
bytes / token = 2 × 层数 L × KV 头数 H_kv × 头维度 d_head × 每个数的字节数
```

以 7B 级模型为例：L=32 层，H_kv=32，d_head=128，FP16 每个数占 2 字节：

```text
2 × 32 × 32 × 128 × 2 = 524288 字节 ≈ 512 KB / token
```

4K 上下文的单条请求就要约 2 GB 显存，已经是不小的开销。这就是为什么长上下文和高并发本质上都在和 KV Cache 抢显存。

## 几个直接推论

- **批处理受限**：权重只存一份，KV 按请求副本增长，显存先被 KV 吃满；
- **首 token 慢**：预填充阶段要串行处理整段提示，计算密集；
- **解码慢**：自回归逐步生成，访存密集，GPU 利用率反而上不去；
- **后续优化**：MQA/GQA 减少 KV 头数 H_kv、KV 量化降低精度、PagedAttention 消除碎片——都是针对这个公式里的某一项做文章。

理解了这一层，后面看 FlashAttention、PagedAttention、投机解码会顺畅很多。
