---
title: 模型合并实战：SLERP、TIES 与 DARE
date: 2024-01-22 20:00:00
categories:
  - 大模型
  - 训练与微调
tags:
  - 模型合并
  - 微调
  - 开源模型
description: 同一基座微调出的多个专家模型，不做任何训练就能合体？从线性平均的问题讲到 SLERP、TIES 与 DARE 的原理和实操。
cover: /img/cover-2.svg
top_img: /img/banner-page.svg
---

> 2024 年初开源社区最火的开源模型，很多都不是从头训的，而是「合」出来的。模型合并（Model Merging）让同一基座上的多个微调模型互相取长补短，全程几乎零额外训练成本。

## 为什么不能直接平均

设基座权重为 θ_base，两个微调模型为 θ_A、θ_B。最朴素的做法是逐元素取平均 (θ_A + θ_B)/2，但结果往往既不如 A 也不如 B。原因在于：

- 两个模型学到的任务向量（task vector，τ = θ_ft − θ_base）可能在相同参数上往相反方向更新，平均后互相抵消；
- 幅度大的关键更新被大量小幅噪声稀释；
- 不同层的敏感度不同，等权处理会破坏基座已有能力。

## 三种主流方法

**1. SLERP（球面线性插值）**
在超球面上对两个模型权重做插值，保持向量长度变化更平滑，适合把同一谱系的两个模型按比例 t 混合。它一次只能处理两个模型，且需要人工搜索最优 t。

**2. TIES-Merging（Trim, Elect Sign, Disjoint Merge）**
专门解决任务向量冲突，分三步：

- **Trim**：只保留每个 task vector 中幅度最大的前 k% 参数，把噪声裁掉；
- **Elect Sign**：同一个位置若有正负冲突，按幅度总和选出主导符号，丢弃反向更新；
- **Disjoint Merge**：只对符号一致的参数取平均，再叠加回基座。

**3. DARE（Drop And REscale）**
发现 task vector 里存在大量冗余、几乎可以忽略的小改动。做法是随机丢弃大部分 delta，并把保留的部分按比例放大以补偿期望，显著减少参数冲突，常与 TIES 组合成 DARE-TIES 使用。

## 一次合并实验怎么做

```yaml
# mergekit 风格配置示意
merge_method: ties
base_model: base-model
models:
  - model: math-finetune
    parameters:
      weight: 0.5
      density: 0.3      # 只保留 30% 幅值最大的 delta
  - model: code-finetune
    parameters:
      weight: 0.5
      density: 0.3
parameters:
  normalize: true
```

步骤建议：

1. **确认同源基座**：权重结构、分词器必须一致，不同基座无法直接合并；
2. **先小范围扫参**：插值权重、density 用少量网格搜索，看通用能力与专项能力的平衡；
3. **多维评测**：各专长任务、通用对话、安全行为都要测，别只盯一个榜单；
4. **注意 tokenizer 与配置差异**：合并的是权重，config/special tokens 需要人工核对。

## 现实边界

模型合并特别适合**技能组合**：一个模型擅长数学、一个擅长代码、一个擅长角色扮演，合并后能在多个方向同时提升。但它无法凭空注入知识，也不适合合并架构不同的模型。另外，合并产物可能继承各模型的偏见甚至安全漏洞，上线前该做的安全评估一样不能少。

对没有大规模算力的团队来说，模型合并是性价比极高的后训练技巧：几十分钟的 CPU 或单卡时间，就可能得到一个更全面的专属模型。
