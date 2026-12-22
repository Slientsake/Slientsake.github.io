---
title: JEPA 全景拆解：LeCun 的世界模型路线，如何用 SIGReg 拆掉防坍缩启发式
date: 2026-12-22 11:00:00
categories:
  - 大模型
  - 世界模型
tags:
  - JEPA
  - LeJEPA
  - SIGReg
  - V-JEPA 2
  - 世界模型
  - 自监督学习
description: JEPA 不是单个模型，而是 LeCun 押了四年的架构家族：I-JEPA 在图像里预测表示，V-JEPA 2 把它做成能零样本规划机器人的世界模型，LeJEPA 用约 50 行 SIGReg 把 stop-gradient 与 EMA 换成了可证的正则。本文按 16 篇论文与 7 个官方仓库，拆它的蓝图、防坍缩演进、规划账本、评测口径，以及 2026 年底那篇「最优解也会失败」的反例。
cover: /img/cover-3.svg
top_img: /img/banner-page.svg
---

> 2022 年 6 月，LeCun 在《A Path Towards Autonomous Machine Intelligence》里提出在表征空间而不是像素空间做预测；四年后，这条路线长成了一个 16 篇论文、7 个官方仓库的家族：I-JEPA 证明图像里可以不用手工增强，V-JEPA 2 用 100 万小时视频把零样本机器人规划做到 16 秒一个动作，LeJEPA 用 SIGReg 把防坍缩的启发式换成了一条可证的正则，V-JEPA 2.1、LeWM、LeVJEPA、VL-JEPA、INTACT、H-JEPA 把它推到密集特征、端到端像素、视觉语言、免搜索规划与层级规划。这篇文章回答四个问题：JEPA 到底预测什么、防坍缩怎么从 stop-gradient 走到 SIGReg、家族树每一代加了什么、以及为什么到 2026 年底还有一篇单作者预印本证明它「在每一个全局最优解上都会失败」。所有数字标注截至 2026-12-22，来自 arXiv 摘要与正文、官方 README 和 GitHub API；我没在本机跑过的命令会直说没跑过。

## 一、坐标：一个家族，七组论文与仓库

JEPA 不是一个仓库，而是一个家族。下面七组是这条路线的主干，Star、Fork、许可、最近推送时间抓取自 2026-12-22 的 GitHub API。

| 项目 | 论文（arXiv） | 官方仓库 | Star | Fork | 许可 | 最近推送 |
| --- | --- | --- | --- | --- | --- | --- |
| I-JEPA | 2301.08243（2023-01-19） | facebookresearch/ijepa | 3,495 | 545 | 自定义 | 2024-05-08 |
| V-JEPA | 2404.08471（2024-02-15） | facebookresearch/jepa | 4,326 | 438 | 自定义 | 2025-02-27 |
| V-JEPA 2 / 2.1 / 2-AC | 2506.09985（2025-06-11） | facebookresearch/vjepa2 | 5,048 | 615 | MIT | 2026-10-29 |
| LeJEPA | 2511.08544（2025-11-11） | galilai-group/lejepa | 1,447 | 137 | 自定义 | 2026-01-25 |
| EB-JEPA | 2602.03604（2026-02-03） | facebookresearch/eb_jepa | 839 | 120 | Apache-2.0 | 2026-07-17 |
| JEPA-WMs | 2512.24497（2025-12-30） | facebookresearch/jepa-wms | 541 | 70 | 自定义 | 2026-04-11 |
| INTACT | 2607.26056（2026-07-28） | zju3dv/INTACT-JEPA | 1,446 | 246 | MIT | 2026-12-19 |

两个细节：**Star 最多的两个仓库早就不动了**——I-JEPA 停在 2024-05-08，V-JEPA 停在 2025-02-27，现在还在推的官方仓库是 V-JEPA 2 那个 MIT 仓库；**最活跃的反而不是最出名的**——INTACT 七月底建仓，12 月 19 日还在推，已经 1,446 Star。许可一栏写「自定义」是因为 GitHub API 没识别出标准 SPDX 许可，用之前自己看 LICENSE。

把时间线摊开，四年的节奏很清楚：

| 时间 | 事件 | 一句话 |
| --- | --- | --- |
| 2022-06 | LeCun 蓝图 | 提出在表征空间预测，点名两种坍缩 |
| 2023-01 | I-JEPA | 单 context 块预测同图多 target 块，不用手工增强，ViT-H/14 用 16 块 A100 不到 72 小时 |
| 2024-02 | V-JEPA | 纯特征预测从 200 万视频里学，ViT-H/16 仅视频 SSv2 72.2 |
| 2025-06 | V-JEPA 2 / 2-AC | 100 万小时视频；零样本跨实验室机器人规划，16 秒对 Cosmos 4 分钟 |
| 2025-11 | LeJEPA | SIGReg 正则，各向同性高斯，不要 stop-gradient 与 EMA |
| 2025-12 | VL-JEPA、JEPA-WMs | 视觉语言改成预测文本嵌入；世界模型规划要素研究 |
| 2026-02 | EB-JEPA | 教学级开源库，三个例子单卡几小时 |
| 2026-03 | V-JEPA 2.1、LeWM | 密集特征改进；端到端约 1500 万参数世界模型 |
| 2026-07 | INTACT | 免在线搜索的潜意图到动作，95.61%，延迟降约 300 倍 |
| 2026-08 | LeVJEPA | 用 LeJEPA 目标训视频编码器，预训练算力省 5.6 到 20.8 倍 |
| 2026-10 | H-JEPA、Platonic 定理 | 三层层级规划 18% 到 73%；JEPA 在好视图下只差一个旋转 |
| 2026-11 | 反事实世界模型 | 不用反事实数据，R² 从 38–46% 提到 86–96% |
| 2026-12 | 缩放律与反例论文 | 5.5M 到 1.01B 参数的缩放律；单作者预印本给出最优解失败构造 |

需要提前说明：2026 年下半年的若干论文（H-JEPA、LeVJEPA、缩放律、反例论文）我读的是 arXiv 摘要与官方仓库元数据，没有逐页核对附录，引用按摘要口径写；文中的「二手」会明确标注。

## 二、蓝图：预测表征，不预测像素

JEPA（Joint-Embedding Predictive Architecture，联合嵌入预测架构）用一句话说就是「看着一块，猜另一块的向量」：

```text
x ─▶ Encoder ─┐
              ├─▶ s_x ─┐
y ─▶ Target ──┘        │
                       ▼
            Predictor(s_x) ──▶ s_y_hat
                       │
                       ▼
             loss = MSE(s_y_hat, s_y)
```

- **编码器（Encoder）**：把观测（图像块、视频片段）编成表示向量 `s_x`；
- **预测器（Predictor）**：拿上下文表示，去预测目标位置的表示；
- **目标（Target）**：被预测的那块表示 `s_y`，可以来自另一路编码器、共享权重的副本，或 EMA 副本。

写成损失就是一条均方误差。它和生成式模型的区别在于**预测的对象**：自回归大模型预测下一个 token，视频扩散模型重建像素，JEPA 预测编码器给出的抽象表示——把不可预测的细节直接丢掉，只学可预测的结构。LeCun 在蓝图里给它的定位是「世界模型」：先能预测「我这么做，世界会变成什么样」，再在这个模块的潜空间里做规划。这解释了为什么 JEPA 家族后来一定会走到动作条件编码器和机器人规划。

但 JEPA 有两个天生的失效模式：

| 失效模式 | 表现 | 直觉 |
| --- | --- | --- |
| 完全坍缩 | 编码器对所有输入输出几乎相同的向量 | 模型找到了「零误差」的偷懒解 |
| 维度坍缩 | 输出向量只用到很低维的子空间 | 表达力被悄悄压扁 |

三个必须先分清的词：**I-JEPA** 是 2023 年的图像版；**V-JEPA / V-JEPA 2 / V-JEPA 2.1** 是 2024 到 2026 年的视频版三代；**LeJEPA** 不是模型而是一套损失函数框架（SIGReg），和具体编码器无关，装 ResNet 可以，装 ViT 也可以。

## 三、防坍缩的演进：从 stop-gradient 到 SIGReg

### 3.1 不对称结构：能跑，但讲不清

I-JEPA 与 V-JEPA 的防坍缩全靠「不对称」：目标分支停梯度（stop-gradient）、用 EMA 慢慢跟、或者让 predictor 容量受限。代价在 6.2 那张表里写得很清楚：多份权重、多套超参、难证明——换个骨干还成不成立，只能靠实验撞。

### 3.2 SIGReg：把启发式换成分布约束

LeJEPA（2511.08544）先定目标再给工具。目标：JEPA 的嵌入应该服从**各向同性高斯**，因为这是下游预测风险最小的分布（论文对线性与非线性探针都给了论证，摘要口径）。工具：**SIGReg（Sketched Isotropic Gaussian Regularization）**——把嵌入随机投影到若干一维方向，在每条投影上做 Epps-Pulley 特征函数检验，把「经验特征函数与标准高斯特征函数之差」的加权平方作为正则项。

它的五个「不要」：不要 stop-gradient、不要 teacher-student、不要超参调度器、不要大堆超参、不要复杂实现——核心约 50 行，一个权衡超参，线性时间与内存，分布式训练友好。实验覆盖 10 多个数据集、60 多种架构，ImageNet-1K 线性探针 ViT-H/14 做到 79%。

### 3.3 四种思路对照

| 思路 | 代表 | 防坍缩靠什么 | 代价 |
| --- | --- | --- | --- |
| 不对称结构 | I-JEPA、V-JEPA | stop-gradient、EMA 目标编码器、非对称 predictor | 多份权重、多套超参、难证明 |
| 重建兜底 | MAE 式做法 | 重建被掩像素，信息不会全丢 | 像素细节吃算力，表征偏像素 |
| 分布约束 | LeJEPA（SIGReg） | 把嵌入推向各向同性高斯 | 一个 λ、需要足够大的 batch |
| 免启发式工程 | LeWM、LeVJEPA | SIGReg 加端到端两项损失 | 还新，规模验证还在补 |

前两种在「给模型加限制」，后两种在「给分布定目标」。

### 3.4 一次 LeJEPA 训练长什么样

按官方 README 的 GOTO 配置：每张图做多裁剪增强，2 个 global view（224×224，裁剪覆盖 30% 到 100%）加 6 个 local view（98×98，覆盖 5% 到 30%），两边用同一套颜色与几何变换；视图都过共享编码器；优化器 AdamW，学习率 5e-4，权重衰减 ViT 用 5e-2、ResNet 用 5e-4，bf16 混合精度，线性 warmup 加余弦退火，最终学习率为初始值的 1/1000。

```text
图像 x
  ├─ 2 个 global view（224×224，裁剪 30%–100%）
  └─ 6 个 local view（98×98，裁剪 5%–30%）
        │ 共享编码器 f_θ
        ▼
  z_v（每个视图一个嵌入）与 z_global（global 视图均值）
        │
        ├─ 不变性项：拉近 z_v 与 z_global
        └─ SIGReg(z)：把整批嵌入推向各向同性高斯
        ▼
  L = (1-λ)·||z_v-z_global||^2 + λ·SIGReg(z)
```

没有 stop-gradient、没有 EMA、没有 teacher。损失只干两件事：让同图不同视角的嵌入靠近，让整体分布别塌。

## 四、家族树：每一代加了什么

### 4.1 I-JEPA：图像，第一刀

I-JEPA（2301.08243）从同一张图里取一个 context 块，再用同一编码器取若干 target 块，让预测器用 context 的表示预测 target 块的表示。掩码策略有两条设计：target 块要采样得足够大（才有语义），context 块要空间上足够分散（才有信息量）。好处是不依赖手工增强。ViT-H/14 在 ImageNet 上用 16 块 A100 不到 72 小时训完；ImageNet-1K 线性探针：ViT-H/14 300 epoch 79.3，ViT-H/16@448 300 epoch 81.1，ViT-L/16 600 epoch 77.5，ViT-B/16 600 epoch 72.9。

### 4.2 V-JEPA：视频，纯特征预测

V-JEPA（2404.08471）只用特征预测这一个目标，不用预训练图像编码器、不用文本、不用负样本、不做重建，喂 200 万视频。最大的 ViT-H/16 仅视频预训练：K400 81.9、SSv2 72.2、ImageNet-1K 77.9，冻结骨干直接评测。

### 4.3 V-JEPA 2 / 2-AC：从视频到机器人

V-JEPA 2（2506.09985）把规模拉到超过 100 万小时互联网视频与图像，动作无关预训练，然后分两条路：

- **对齐语言模型做视频问答**：80 亿参数规模下 PerceptionTest 84.0、TempCompass 76.9；官方 README 的对比表还有 EK100 39.7（前最好 27.6）、SSv2 probe 77.3（前最好 69.7）、Diving48 90.2（前最好 86.4）、MVP 44.5（前最好 39.9）、TempCompass 76.9（前最好 75.3）。
- **后训练出动作条件世界模型 V-JEPA 2-AC**：用不到 62 小时无标注 DROID 机器人视频，零样本部署到两个不同实验室的 Franka 机械臂上做图像目标规划，不采集当地数据、没有任务奖励。

官方仓库同时放出三档权重：ViT-L 300M、ViT-H 600M、ViT-g 1B（含 384 分辨率版）。

### 4.4 V-JEPA 2.1：密集特征

V-JEPA 2.1（2603.14482，仓库 2026-03-16 更新）是密集特征版本，论文列了四个改动：**dense predictive loss**（被掩 token 与可见 token 都进损失）、**deep self-supervision**（多个中间层接自监督目标）、**多模态 tokenizer**（图像视频统一训）、**容量与数据一起放大**。数字：Ego4D 短期物体交互预期 7.71 mAP、EPIC-KITCHENS 40.8 R@5、真机抓取成功率比 V-JEPA 2-AC 高 20 个点、TartanDrive 导航 5.687 ATE、NYUv2 深度线性探针 0.307 RMSE、SSv2 77.7；仓库给了 ViT-B 80M、ViT-L 300M、ViT-g 1B、ViT-G 2B 四档 384 版本。

### 4.5 一张表看完

| 方法 | 定位 | 最该记住的数字 |
| --- | --- | --- |
| I-JEPA | 图像，单 context 预测多 target | IN1K 线性探针 79.3（ViT-H/14 300 epoch） |
| V-JEPA | 视频，纯特征预测 | SSv2 72.2（ViT-H/16 仅视频） |
| V-JEPA 2 / 2-AC | 视频到机器人规划 | SSv2 77.3，动作规划 16 秒，抓杯 60% |
| V-JEPA 2.1 | 密集特征版 | Ego4D 7.71 mAP，真机抓取 +20 点 |
| LeJEPA | 损失函数框架（SIGReg） | 约 50 行，1 个超参，IN1K 79% |
| LeWM | 端到端像素世界模型 | 约 15M 参数，单卡数小时，快 48 倍 |
| LeVJEPA | 视频版 LeJEPA 目标 | 预训练算力省 5.6 到 20.8 倍 |
| VL-JEPA | 视觉语言，预测文本嵌入 | 可训练参数少 50%，解码操作少 2.85 倍 |
| INTACT | 免搜索潜意图规划 | 95.61%，延迟降约 300 倍 |
| H-JEPA | 层级规划 | Visual AntMaze 18% 到 73% |

## 五、2026 年的新分支

### 5.1 LeWM：端到端像素世界模型

LeWM（LeWorldModel，2603.19312）要解决「端到端」：此前 JEPA 世界模型要么依赖多项损失、EMA、预训练编码器或辅助监督，要么不稳。LeWM 只用两项损失——下一嵌入预测损失加一个把潜变量推向高斯的正则项，可调损失超参从 6 个降到 1 个；约 15M 参数，单卡几小时训完；规划比基于基础模型的世界模型快最多 48 倍，在 2D 与 3D 控制任务上有竞争力；潜空间能探出物理量，并能用「意外度」识别物理上不合理的事件。

### 5.2 LeVJEPA：把 LeJEPA 目标装到视频上

LeVJEPA（2608.27395）把 EMA、stop-gradient、受限 predictor 这些不对称结构全删掉，只剩「编码器 + 投影器」和一个超参：全局/局部视图的不变性损失加 SIGReg。论文报了两个性质：预训练成本由编码器看到的 token 数决定，所以均匀随机丢 token 既省钱又涨点；没有了分支不对称，编码器可以上 block-causal 注意力而不掉精度。同轮次同数据下，ViT-S/B/L 与 V-JEPA 2 持平或更好，预训练算力少 5.6 到 20.8 倍；同总 FLOPs 下 ImageNet-1K 超最强视频基线 7.6 个点。

它的缩放律研究（2612.06223）覆盖 5.49M 到 1.011B 六档编码器、约 17 万小时视频，给出两条经验规律（多轮收敛、单轮新数据）；测试损失与图像识别、视频理解、机器人操作的下游表现强相关；算力最优分配把更多增量算力给模型而不是数据，新数据下最优数据量随模型规模近似平方根增长（摘要口径）。

### 5.3 VL-JEPA 与 Platonic 定理：跨模态

VL-JEPA（2512.10942）把「预测下一个 token」换成「预测目标文本的连续嵌入」：不再自回归出词，轻量文本解码器只在需要时调用。严格控制变量下（同一视觉编码器、同一训练数据），比 token 空间基线可训练参数少 50% 且更强；选择性解码把解码次数减少 2.85 倍；1.6B 参数，在 8 个视频分类与 8 个视频检索数据集上平均超过 CLIP、SigLIP2、Perception Encoder，在 GQA、TallyQA、POPE、POPEv2 四个 VQA 数据集上与 InstructBLIP、QwenVL 相当。

Platonic 定理那篇（2610.39302）把「不同模态收敛到同一个世界表示」变成定理：只要正样本对是同一场景的两次观测（good views），分别在任何模态上训练的 JEPA 学到的表示只差一个旋转；next-token prediction 是「bad views」的 JEPA。验证从 14.5 万条 caption 到 9.4 亿张网络图像的文本：

| 维度 | 自回归下一 token（NTP） | JEPA（good views） |
| --- | --- | --- |
| 正样本对来自哪 | 同一篇文档的不同片段 | 同一场景的两次观测 |
| 达到同等跨模态对齐所需样本 | 基准 | 少 42 倍 |
| 对齐程度 | 被评估到 72B 的语言模型仍低于 109M 文本 JEPA | 一个旋转即可变成图像描述器（COCO CIDEr 0.838） |

另外，在没有成对数据的基准上，文本 JEPA 在 ImageNet-100 上零样本 top-5 64%，高于所报语言模型的最高 56%。

### 5.4 规划与控制：JEPA-WMs、INTACT、H-JEPA、反事实

- **JEPA-WMs（2512.24497）**：要素研究。把这类方法统称为 JEPA-WMs，系统测架构、训练目标、规划算法如何影响规划成功率，组合出的模型在导航与操作上超过 DINO-WM 和 V-JEPA-2-AC。
- **INTACT（2607.26056）**：免在线搜索。从无奖励、有动作标注的轨迹里学可执行的潜意图空间，每个动作配两个互补意图（局部转移意图与动作前未来目标意图），共享一个「意图到动作」算子；Direct 模式拿视觉目标直接映射到动作计划。四个视觉控制任务，端到端训练 1 个 epoch 后免搜索 macro 成功率 95.61%，规划侧延迟比 CEM 降约 300 倍；可选局部验证用 384 个候选（而非 9,000）到 96.58%。
- **H-JEPA（2610.06805）**：层级。端到端训一组动作条件 JEPA，每层在自己潜空间里往更远处预测，规划自顶向下——顶层优化「离目标多远」，每层预测成为下层子目标。Visual AntMaze 上三层把成功率从 18% 拉到 73%，规划算力更少；加逆动力学监督后能扩到 DROID 真机视频。
- **反事实世界模型（2611.24778）**：先证明只用事实转移训练的世界模型无法独自回答反事实问题；再给一阶近似——动作与扰动是两股独立的力、相互作用只是时间二阶量时，反事实结果约等于「观测结果 + 模型对替代动作与事实动作的预测之差」，不需要反事实数据、不加参数、不重训。四个渲染仿真器反事实 R² 从 38–46% 提到 86–96%，第五个水下航行器场景用 16 倍事实数据到 90–94%；换成 DINOv3、SigLIP2、CLIP、EVA-02 等冻结编码器仍有 81–95%；事后规划找到「本来能到目标的动作」占 35–69%，高于神谕规划器的 14–23%。

## 六、规划账本：16 秒对 4 分钟是怎么算出来的

V-JEPA 2-AC 的规划循环（论文表格设置）：编码当前帧与目标帧得到 context 与 goal 嵌入 → 采样 800 条候选动作序列（horizon 1，10 步迭代精修）→ 动作条件预测器把每条候选推进一步 → 以「预测嵌入到 goal 嵌入的距离」为能量取最低动作 → 执行，进入下一帧。

论文与官方 README 给的是同一组数字（Franka 机械臂、单目 RGB 相机、图像目标规划，成功率取实验室平均）：

| 任务 | Octo | Cosmos | V-JEPA 2-AC |
| --- | --- | --- | --- |
| 到达 Reach | 100% | 80% | 100% |
| 抓杯 Grasp Cup | 10% | 0% | 60% |
| 抓盒 Grasp Box | 0% | 20% | 20% |
| 放杯 P&P Cup | 10% | 0% | 80% |
| 放盒 P&P Box | 10% | 0% | 50% |
| 每动作耗时 | 未列 | 4 分钟 | 16 秒 |
| 候选数 / 精修步数 / horizon | 未列 | 80 / 10 / 1 | 800 / 10 / 1 |

同一张表里，Cosmos（动作无关版为隐扩散 7B）用 80 个候选、10 步精修、horizon 1，耗时 4 分钟；V-JEPA 2-AC 用 800 个候选，反而只要 16 秒——因为它在潜空间里比较，不用把每条候选解码成视频。这是整条路线最硬的卖点：**规划侧的开销差距是同一实验设置内的对照**，不是跨论文拼出来的。

## 七、把 SIGReg 摊开：公式、代码与官方 API

### 7.1 按论文公式整理的示意实现

SIGReg 的步骤：随机采单位方向把嵌入投影成一维 → 每条投影做 Epps-Pulley 检验，看经验特征函数离标准高斯多远 → 距离平方加权求和当损失。下面这段是**按论文公式整理的示意实现，不是官方仓库文件**：

```python
import torch
import torch.nn.functional as F

def sigreg(z, num_slices=1024, num_points=17, t_max=5.0):
    """随机方向投影 + Epps-Pulley 特征函数检验。z: [N, D]。"""
    N, D = z.shape
    # 1) 随机单位方向，把 D 维嵌入切成 num_slices 条一维投影
    dirs = F.normalize(
        torch.randn(num_slices, D, device=z.device, dtype=z.dtype), dim=1)
    proj = z @ dirs.T                                   # [N, S]
    # 2) 每条投影做 Epps-Pulley 检验：经验特征函数 vs 标准高斯
    t = torch.linspace(-t_max, t_max, num_points, device=z.device, dtype=z.dtype)
    exp_f = torch.exp(-0.5 * t ** 2)                    # 标准高斯的特征函数
    ecf = torch.cos(proj.unsqueeze(-1) * t).mean(0)     # 经验特征函数（实部）
    err = (ecf - exp_f) ** 2 * exp_f                    # 用高斯权重加权
    stat = torch.trapz(err, t, dim=-1) * N              # Epps-Pulley 统计量
    return stat.mean()
```

`num_points=17` 与 `num_slices=1024` 来自官方 README 的推荐写法，采样区间 `linspace(-5, 5, 17)` 对应论文实现。投影让多维检验变成多条一维检验，特征函数检验让「像不像标准高斯」变成一个光滑、可回传梯度的标量。

### 7.2 官方 API：三行算损失

```python
import lejepa

# 选一个一维检验（这里用 Epps-Pulley，17 个采样点）
univariate_test = lejepa.univariate.EppsPulley(num_points=17)

# 包成多变量切片检验：随机切 1024 个方向
loss_fn = lejepa.multivariate.SlicingUnivariateTest(
    univariate_test=univariate_test,
    num_slices=1024,
)

# embeddings: [num_samples, num_dims]，算完直接反传
loss = loss_fn(embeddings)
loss.backward()
```

（这段来自官方 README 的 Quick Start，语义未改。）它说明 SIGReg 是即插即用的：把原训练脚本里的 EMA、stop-gradient 删掉，把损失换成「不变性项 + λ × 这三行」，就是 LeJEPA 的最小形态。论文能覆盖 60 多种架构，靠的就是这个接口足够薄。

### 7.3 加载 V-JEPA 2 与 V-JEPA 2.1

PyTorch Hub 路线（README 要求安装 PyTorch、timm、einops，且建议用带 CUDA 的 PyTorch）：

```python
import torch

# V-JEPA 2：ViT-L / ViT-H / ViT-g / ViT-g@384
vjepa2_vit_giant = torch.hub.load('facebookresearch/vjepa2', 'vjepa2_vit_giant')
# V-JEPA 2.1：ViT-B / ViT-L / ViT-g / ViT-G，全部 384 分辨率入口
vjepa2_1_vit_gigantic_384 = torch.hub.load('facebookresearch/vjepa2', 'vjepa2_1_vit_gigantic_384')
processor = torch.hub.load('facebookresearch/vjepa2', 'vjepa2_preprocessor')
```

Hugging Face 的 `transformers` 路线，权重仓库是 `facebook/vjepa2-vitg-fpc64-256` 这一组（还有 `vitl`、`vith`、`vitg-384`）：

```python
from transformers import AutoVideoProcessor, AutoModel

hf_repo = "facebook/vjepa2-vitg-fpc64-256"
model = AutoModel.from_pretrained(hf_repo)
processor = AutoVideoProcessor.from_pretrained(hf_repo)
```

动作条件权重一次加载拿到编码器与预测器两个对象：

```python
import torch

vjepa2_encoder, vjepa2_ac_predictor = torch.hub.load('facebookresearch/vjepa2', 'vjepa2_ac_vit_giant')
```

README 还附了 `notebooks/energy_landscape_example.ipynb`，用他们实验室采的一条机器人轨迹算能量地形（需额外装 Jupyter 与 SciPy）。

## 八、怎么跑：EB-JEPA、官方仓库与规划环境

下面命令抄自各仓库 README，**我没有在本机跑过**，所以不贴「预期输出」。

```bash
# 1) 装 LeJEPA（官方 README 的安装方式；要求 Python >= 3.8、PyTorch >= 1.10、NumPy）
pip install lejepa

# 2) 教学库 EB-JEPA：单卡几小时跑通三个例子
git clone https://github.com/facebookresearch/eb_jepa
cd eb_jepa
uv sync
python main.py                                      # 或激活虚拟环境后直接跑

# 3) 三个例子各自的训练入口
python -m examples.image_jepa.main                  # CIFAR-10 线性探针 91%
python -m examples.video_jepa.main                  # Moving MNIST 多步预测
python -m examples.ac_video_jepa.main               # Two Rooms 规划 97%
```

官方 V-JEPA 2 仓库：

```bash
conda create -n vjepa2-312 python=3.12
conda activate vjepa2-312
pip install .
# 本地训 SSv2 探针（路径按本机改）
python -m evals.main --fname configs/eval/vitl16/ssv2.yaml --devices cuda:0 cuda:1
```

三个部署边界：

1. **macOS 装不上 `decord`**：README 明说 `decord` 不支持 macOS 且已停止维护，社区方案是 `eva-decord` 或 `decord2`；只拿 HF 权重抽特征的话走 `transformers` 路线通常更省事。
2. **规划环境更重**：JEPA-WMs 的 README 要装 `uv`、建带 ffmpeg 的 conda 环境、`uv pip install -e .`，部分仿真还要 MuJoCo 或 RoboSuite。
3. **别拿错权重入口**：`vjepa2_` 前缀是 V-JEPA 2，`vjepa2_1_` 前缀且带 `_384` 是 V-JEPA 2.1，动作条件是 `vjepa2_ac_vit_giant`；仓库 MIT，但预训练数据与权重的商用限制要看数据卡。

## 九、评测口径：不能横比的数字

把论文里能查到的规模、算力、耗时摆在一起（不同论文的硬件、数据、口径不同，**不能横比**，只当量级参考）：

| 研究 | 规模与数据 | 算力 / 耗时（论文口径） | 关键数字 |
| --- | --- | --- | --- |
| I-JEPA ViT-H/14 | 约 632M；ImageNet-1K | 16 块 A100，不到 72 小时 | IN1K 线性探针 79.3 |
| V-JEPA ViT-H/16 | 200 万视频 | 论文未给 GPU 时长 | 仅视频，SSv2 72.2 |
| V-JEPA 2 | ViT-L 300M、ViT-H 600M、ViT-g 1B（含 384 版）；超过 100 万小时视频与图像 | 论文未给单一数字 | SSv2 77.3，EK100 39.7 R@5 |
| V-JEPA 2-AC | 基于 ViT-g；不到 62 小时无标注 DROID 视频 | 规划每个动作 16 秒（800 候选、10 步）；Cosmos 4 分钟（80 候选） | 抓杯 60%，放杯 80% |
| V-JEPA 2.1 | ViT-B 80M 到 ViT-G 2B（均 384）；视频与图像统一 tokenizer | 仓库给预训练与冷却两阶段配置 | Ego4D 7.71 mAP，真机抓取 +20 点 |
| LeWM | 约 15M | 单卡数小时 | 规划快最多 48 倍 |
| LeVJEPA | ViT-S、B、L；视频 | 预训练算力省 5.6 到 20.8 倍 | 同 FLOPs 下 IN1K 超最强视频基线 7.6 点 |
| LeVJEPA 缩放律 | 5.49M 到 1.011B（六档）；约 17 万小时视频 | 多轮收敛、单轮新数据两条规律 | 测试损失与下游强相关 |
| INTACT | 无奖励动作标注轨迹 | 规划侧 3.9 到 4.8 毫秒，CEM 约 1650 毫秒 | 延迟降约 300 倍，95.61% 成功率 |

评测口径上最容易踩的三个坑：

- **不要把 I-JEPA 的 79.3 和 V-JEPA 2 的 77.3 放一起比**：前者是 ImageNet-1K 线性探针 ViT-H/14 300 epoch，后者是 SSv2 attentive probe。比较时把「数据集 + 探针类型 + 骨干 + 轮次」四件套写全。
- **不要跨论文比规划耗时**：16 秒对 4 分钟是同一论文同一硬件同一 horizon 的对照；INTACT 的 4 毫秒对 1650 毫秒是它自己论文里的 CEM 对照。看相对倍数，别看绝对秒数。
- **不要只看训练损失**：见下一节的反例。

## 十、反例与风险边界

### 10.1 反例论文：每一个全局最优解都可能失败

2026 年 12 月 16 日，Tianhao Chen 的单作者预印本《Why JEPA and LeJEPA Can Fail at Every Global Optimum: A Mathematical Impossibility Result for Predictive Representation Learning》（arXiv 2612.26987，28 页，Lean 4 证明与数值检查在 GitHub）构造了一个平稳过程与固定任务：输入本身能支撑 99% 准确率，但标量自预测 JEPA 与两视图 LeJEPA（固定 batch 下的期望 SIGReg 惩罚）的**每一个全局最优解**都只保留背景，任务准确率 1%；这些最优解不是恒定解；在任意足够小的正超额损失下，同一个损失值可以对应 990,001 种不同准确率（含 1% 与 99% 两个极端）；论文还给了 readout 噪声的影响、Lipschitz 解码器的风险界，并构造了两个额外例子分别指向 LeWorldModel（动作条件损失可以选出对控制无用的编码）与 SADL（供给惩罚可以只传背景）。作者自己说明，这不针对已训练的图像视频系统的一般行为。

**结论不是「JEPA 不行」，而是「损失函数最优 ≠ 任务最优」。** 反例的设定刻意（平稳过程、保留概率 199/200 的背景），但它击中的软肋是真的：训练损失与下游能力之间没有自动的等号，所以永远要有独立的探针与评测。

### 10.2 社区热度不是工程证据

2026 年 12 月中旬，一条「I've Completely Solved JEPA」的帖文拿到 860 万以上浏览、LeCun 本人回了一个表情，但截至 12 月 16 日没有配套论文或代码公开；随后出现 891 Star 的第三方复现仓库 `vanwayplus/open_solved_jepa`，以及自称单卡 5090 训 2 小时、40 个 LIBERO 联合任务 96.7% 的 `teee000/Roll-JEPA`（573 Star）。这些数字我一个都不写进「已证实」栏——没有论文、没有官方代码、没有复现的，先当社区动态看。

### 10.3 LeWM 的默认配方不稳（二手）

社区审计提到过 LeWM 的默认配方（加 SIGReg 与 Flash 注意力）十个种子里五个坍缩、五个退化——这是二手信息，我没复现，但它符合「端到端 JEPA 的稳定性还在补」的现状。

### 10.4 产业侧：AMI Labs 的 10.3 亿美元

据报道，LeCun 于 2025 年底离开 Meta；2026 年 3 月 10 日，他任执行董事长的 AMI Labs 宣布 10.3 亿美元种子轮、投前估值 35 亿美元，被多家媒体称为欧洲有史以来最大的种子轮之一；原 FAIR 工程负责人 Alex LeBrun 任 CEO；团队 12 到 20 人，在巴黎、纽约、蒙特利尔、新加坡设点；目标行业列了工业过程控制、自动化、可穿戴、机器人、医疗、汽车、航空航天、生物医药。这个估值不是为「再发几篇论文」买单，而是为「规划比大模型便宜、比大模型准」买单。

## 常见坑

1. **训练一开始就坍缩。** 现象：损失很快掉到接近零，线性探针和随机初始化一样。原因：没有不对称结构时模型找到「所有输入输出同一向量」的偷懒解，或者只用了低维子空间。处理：先看 embedding 的协方差谱与各维度方差；用 SIGReg 时确认 λ 与 batch，视角数量是否够。
2. **换了种子就崩。** 现象：同一份配方，换几个随机种子就不行。原因：端到端 JEPA 的稳定性还在补（见 10.3）。处理：多跑几个种子，先把损失分项与协方差谱的监控挂上。
3. **把「损失更低」当成「下游更好」。** 反例论文证明同一损失值可以对应 990,001 种准确率。处理：评测集 + 线性或 attentive 探针，一个都不能省。
4. **评测口径混着比。** IN1K 线性探针、SSv2 attentive probe、K400 冻结骨干不是一回事。处理：写全「数据集 + 探针 + 骨干 + 轮次」。
5. **拿第三方仓库当官方。** 官方仓库以第一节七个为准；`open_solved_jepa`、`Roll-JEPA` 等都是社区项目。
6. **在 macOS 上装 V-JEPA 2。** `decord` 不支持 macOS。处理：换 `eva-decord`/`decord2`，或者只用 `transformers` 抽特征。

## 小结

- **蓝图**：在表征空间预测，不预测像素；两大失效模式是完全坍缩与维度坍缩。
- **防坍缩**：不对称结构（stop-gradient、EMA）→ 重建兜底（MAE）→ 分布约束（LeJEPA 的 SIGReg，各向同性高斯，单超参、线性复杂度、约 50 行、无 stop-gradient/EMA/调度器）→ 免启发式工程（LeWM、LeVJEPA）。
- **家族**：I-JEPA（图像）→ V-JEPA（视频）→ V-JEPA 2 / 2-AC（100 万小时视频，零样本跨实验室机器人，16 秒对 Cosmos 4 分钟，抓杯 60%）→ V-JEPA 2.1（密集特征，Ego4D 7.71 mAP，真机抓取 +20 点）。
- **2026 新分支**：LeWM（约 15M 参数、48 倍）、LeVJEPA（算力省 5.6–20.8 倍、缩放律到 1.01B/17 万小时）、VL-JEPA（预测文本嵌入，参数少 50%）、Platonic 定理（好视图少 42 倍样本）、INTACT（95.61%、延迟降 300 倍）、H-JEPA（18%→73%）、反事实世界模型（R² 38–46%→86–96%）。
- **边界**：评测口径不可横比；单作者反例论文（2612.26987）证明损失最优 ≠ 任务最优；社区热度不等于工程成熟；AMI Labs 的 10.3 亿美元是倒计时。

## 延伸阅读

- {% post_link vla-embodied-models %}
- {% post_link vision-language-models-architecture %}
- {% post_link multimodal-grounding-reasoning %}
- {% post_link llm-2026-year-review %}

## 参考资料

- [A Path Towards Autonomous Machine Intelligence（LeCun，2022，OpenReview）](https://openreview.net/forum?id=BZ5a1r-kVsf)
- [I-JEPA（arXiv:2301.08243）](https://arxiv.org/abs/2301.08243) / [facebookresearch/ijepa](https://github.com/facebookresearch/ijepa)
- [V-JEPA（arXiv:2404.08471）](https://arxiv.org/abs/2404.08471) / [facebookresearch/jepa](https://github.com/facebookresearch/jepa)
- [V-JEPA 2（arXiv:2506.09985）](https://arxiv.org/abs/2506.09985) / [facebookresearch/vjepa2](https://github.com/facebookresearch/vjepa2)
- [V-JEPA 2.1（arXiv:2603.14482）](https://arxiv.org/abs/2603.14482)
- [LeJEPA（arXiv:2511.08544）](https://arxiv.org/abs/2511.08544) / [galilai-group/lejepa](https://github.com/galilai-group/lejepa)
- [VL-JEPA（arXiv:2512.10942）](https://arxiv.org/abs/2512.10942)
- [LeWorldModel（arXiv:2603.19312）](https://arxiv.org/abs/2603.19312)
- [LeVJEPA（arXiv:2608.27395）](https://arxiv.org/abs/2608.27395)
- [LeVJEPA Scaling Laws（arXiv:2612.06223）](https://arxiv.org/abs/2612.06223)
- [What Drives Success in Physical Planning with JEPA World Models?（arXiv:2512.24497）](https://arxiv.org/abs/2512.24497) / [facebookresearch/jepa-wms](https://github.com/facebookresearch/jepa-wms)
- [EB-JEPA（arXiv:2602.03604）](https://arxiv.org/abs/2602.03604) / [facebookresearch/eb_jepa](https://github.com/facebookresearch/eb_jepa)
- [INTACT（arXiv:2607.26056）](https://arxiv.org/abs/2607.26056) / [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA)
- [H-JEPA（arXiv:2610.06805）](https://arxiv.org/abs/2610.06805)
- [Proving and Improving the Platonic Representation Hypothesis with JEPAs（arXiv:2610.39302）](https://arxiv.org/abs/2610.39302)
- [Counterfactual World Models（arXiv:2611.24778）](https://arxiv.org/abs/2611.24778)
- [Why JEPA and LeJEPA Can Fail at Every Global Optimum（arXiv:2612.26987）](https://arxiv.org/abs/2612.26987)

一句话：JEPA 的四年，是把「在表征空间预测」这个漂亮想法，从一堆防坍缩的土办法里解放出来的过程——SIGReg 让防坍缩第一次可以被证明、被复用、被写成 50 行；而 2026 年的反例又在提醒，损失函数最优从来不等任务最优。这两件事同时成立，才是这条路线现在最真实的样子。
