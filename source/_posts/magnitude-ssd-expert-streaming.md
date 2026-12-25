---
title: Magnitude：把 SSD 当第三层显存，3060 也能跑 552B MoE
date: 2026-12-25 09:35:00
categories:
  - 大模型
  - 推理与部署
tags:
  - 推理引擎
  - MoE
  - 推理优化
  - 专家流式
  - Rust
description: Magnitude 把 552B 的 DeepSeek V4.1 Flash 放进 12GB 显卡加 32GB 内存的机器：专家分显存、内存、SSD 三层，按 token 预取，再按芯片现场调 kernel。24,989 Star，Apache-2.0，Rust 写的。
cover: /img/cover-2.svg
top_img: /img/banner-page.svg
---

> 249 GB 的 DeepSeek V4.1 Flash，跑在 128 GB 的 DGX Spark 上，decode 46 tok/s；44 GB 的 Qwen 4 35B A3B，跑在 32 GB 显存的 RTX 5090 上，710 tok/s。magnitudedev/magnitude 在 2026 年 12 月 25 日拿到 24,989 Star，靠的是把 SSD 当成显存与内存之后的第三层。

## 一、账要重算

先看官网基准页上的数字。口径写得清楚：4k token 的 BigCodeBench 编程提示，单流，关闭提示缓存，开启每个模型的默认草稿器，取多轮测量的中位数并取整。机器是消费级和准消费级，模型全是 MoE。页面头标注 Latest v0.3.40 · Dec 18, 2026，表里每行还带着自己测量时的版本号。

| 模型（总参 / 激活） | 量化与磁盘占用 | 机器（显存 + 内存） | prefill tok/s | decode tok/s |
| --- | --- | --- | --- | --- |
| DeepSeek V4.1 Flash（552B / 16B） | IQ2_XXS，249 GB | DGX Spark，128 GB | 451 | 46 |
| DeepSeek V4.1 Flash（552B / 16B） | IQ2_XXS，249 GB | RTX 3060 12 GB + 32 GB | 132 | 6 |
| Qwen 4 35B A3B（35B / 3B） | NVFP4，44 GB | RTX 5090 32 GB + 64 GB | 14,696 | 710 |
| Qwen 4 35B A3B（35B / 3B） | NVFP4，44 GB | RTX 3090 24 GB + 64 GB | 4,294 | 277 |
| Qwen 4 35B A3B（35B / 3B） | NVFP4，44 GB | Mac mini M5 Pro，48 GB | 2,176 | 99 |
| Qwen 3.8 Flash Next（180B / 6B） | Q2_0，66 GB | RTX 5090 32 GB + 64 GB | 3,605 | 179 |
| Inkling 2 Mini（26.4B / 5.4B） | IQ3_S，11 GB | RTX 3060 12 GB + 32 GB | 451 | 73 |
| Inkling 2 Mini（26.4B / 5.4B） | NVFP4，19 GB | RTX 3060 12 GB + 32 GB | 701 | 28 |

基准页列出的七个模型全是超稀疏 MoE。V4.1 Flash 的 552B 里每个 token 只动 16B，384 个专家选 6 个；Qwen 4 35B A3B 是 256 个专家选 8 个；Inkling 2 Mini 的 128 个专家选 8 个，层还循环三遍。README 把这类模型概括成每个 token 激活约 5%。稀疏度是这件事成立的前提，一份 249 GB 的权重，任意时刻真正参与计算的只有十几 GB。

表里最值得看的是同一台机器上跨过显存线之后的那一段。RTX 3060 12 GB 跑 Inkling 2 Mini，11 GB 的 IQ3_S 量化基本装得下，decode 73 tok/s；换成 19 GB 的 NVFP4，多出来的 7 GB 要经内存和 SSD 倒腾，速度掉到 28 tok/s。到了 5090 与 DGX Spark，显存加系统内存都到了 96 GB 和 128 GB，249 GB 的 V4.1 Flash 才能在 Spark 上跑到 46 tok/s。

再看仓库本身。magnitudedev/magnitude 创建于 2026-06-12，Apache-2.0，主语言 Rust；仓库数据截至 2026-12-25，有 4,548 次提交、45 位贡献者，前两位 anerli（2,190 次）和 thrgreenwald（2,098 次）占了绝大多数，146 个 Release、66 个分支，未关闭的 issue 与 PR 共 185 个。12 月 21 日到 24 日，四天发了六个版本，最新的 @magnitudedev/cli@0.3.52 出在 12 月 24 日晚。默认分支 5,860 个文件、约 153 MB，其中 1,604 个 .rs 文件，1,043 个 .seismic 文件。

对外形态有三层。桌面 App 与 CLI 管下载、配置和连接；`magnitude serve` 起一个本地服务，127.0.0.1:10100，同时说 OpenAI 与 Anthropic 两套协议；浏览器打开这个端口看到的是管理 App，推理接口挂在 /inference/v1 与 /inference/anthropic 下面。连接列表里列了八种 Agent：Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi、Cline，别的前端走 OpenAI 兼容接口。

## 二、三层与一本账

### 2.1 显存、内存、SSD

README 的 FAQ 把做法写成了三句话：GPU 显存放共享层和最常用的专家，系统内存放下一批常用专家，NVMe SSD 放剩下的；每个 token 到来时预测并提前搬运接下来要用的专家。显存至少要装得下激活专家，之后显存与内存里能缓存的专家越多，速度越快，溢出到盘上的部分由 NVMe 的速度决定。

两处细节容易被跳过。权重从 SSD 流式读取是严格只读的，不产生闪存写入；读的时候走不带操作系统缓存的直接读，不依赖交换分区。会话空闲后 KV 内存会动态收缩，把内存让给系统。这两条决定了它敢在你的日常机器上常驻，同时也是它和「把 SSD 当慢速 swap 用」划清界限的地方。

### 2.2 一个排名：Expected { n, s }

三层里什么该留在显存、什么该降到内存、什么该踢回文件，引擎只用同一个序来回答。`inference/engine/executor/src/experts/reuse.rs` 的文件头把排名说完整了：算一个专家在周转期 τ 内的期望使用次数，记为 `Expected { n, s }`。前 16 个位置用这一步路由选中的专家做精确的第一落点分解，再往远处用校准出的历史命中率 p∞ 外推；n 是期望次数，s 是各短窗口次数之和，在 n 相同时偏向更早会用上的专家。

这个序最后按占用的字节归一，函数只有几行：

```rust
pub fn normalized(self, footprint: u64) -> Self {
    assert!(footprint > 0, "record footprint must be positive");
    if footprint == 1 {
        return self;
    }
    let inv = 1.0 / footprint as f64;
    Self::new(self.n * inv, self.s * inv)
}
```

被谁调用比函数本身重要。存储驱逐的受害者、保底区的回收、bank 收缩时的淘汰、提示组的种子、从内存提升进显存的名单，全按这个序比较。预测准不准还有一组影子在盯：影子在真实日志后面固定步数跟随，记录实际用量与影子预测之间的差 Δ_j 以及这个差存在了多久，用来反过来校准预测。

### 2.3 一次 miss 的旅程

一步 decode 的路由结果出来之后，每个被选中的专家有三条路。在显存 bank 里的直接参与计算。不在 bank 但在主机内存层里的，由主机侧的 CPU 站点就地从这一层的记录里算出整条 miss 路由，和 GPU 上命中的部分并排跑。两层都没有的，decode 请求把缺的专家读进暂存区、转换、映射、放进落地记录，再由传输队列或异步 DMA 搬给 GPU；CUDA 和支持独立传输队列的 Vulkan 默认走异步 DMA 落地，源码里留了 `MAGNITUDE_DECODE_DMA=0` 用来单独测预读路径。提示词那边走的则是另一套：一个提示组按波前推进，前面没被路过的冷专家先被读进传送带，按轮次转换，一轮处理一半暂存区。

失败处理也写在这套结构里。读某个记录时发生 I/O 错误，只让点名这个记录的那一个请求失败，它读过的东西不提交，同一步里其他序列不受影响；没有任何请求点名的预读失败，则什么也不影响。这种隔离是好测的，也是流式读盘必须有的。

### 2.4 每个字节都记账

引擎的调度文档里，内存账本管着进程持有的每一个字节，已提交的和缓存的分开列：序列状态、bank 保底、暂存行、空闲图槽、保留的前缀、闲置的草稿器、bank 高于保底的那部分全在账上。容量不够时的让出顺序固定为：先放掉最近最少用、又不在当前对话检查点里的保留前缀，再按每字节收益从低到高让出缓存，然后丢批次尾部成员、压 token 配额、驱逐受害者，最后才报错，把需要的容量与可用的容量一起给出。

这套账本解释了一个容易被误认为泄漏的现象：几个 Agent 并发时，之前聊过的长上下文前缀会被让出去，重新 prefill 变慢。它本来就是缓存，排位高于空闲图槽，但并不保底。

## 三、预取能看多远，取决于验证能验多宽

三层驻留决定了速度的上限，预取的提前量决定能不能摸到上限。要提前知道接下来会用哪些专家，就得知道接下来会出哪些 token；在投机解码里，这件事一次给出 16 行。

### 3.1 16 行，一个常量管两头

`inference/engine/kernels/kernels/verify_rows.seismic` 只有两个常量，注释把边界写得很死：

```text
# The rows of the widest draft verification step (the anchor and the most
# drafts; the executor's `MAX_DRAFT_PROPOSALS` is this minus one), and so the
# row count every decode form serves.
const VERIFY_ROWS = 16

# The widest row count served by the Metal, Vulkan, and ordered-projection GEMV
# classes (`M <= 8`). Beyond `PROJECTION_GEMV_MAX_M`, Metal routes 9..=16 rows
# through its batched matrix-unit launch (`batch`) and Vulkan/ordered-projection
# route through GEMM, keeping `M = 1..=8` bit-identical with zero register-array
# growth.
const PROJECTION_GEMV_MAX_M = 8
```

一次验证最宽 16 行，也就是 1 个锚点加 15 个草稿，执行器里的 `MAX_DRAFT_PROPOSALS` 就是 16 减 1。预测那一侧直接引用了同一个常量，`inference/engine/executor/src/experts/watcher/passes.rs` 里一行：

```rust
pub(crate) const DEPTHS: usize = magnitude_kernels::constants::VERIFY_ROWS as usize;
```

预取看多远，等于验证能验多宽。这一处复用把两个原本各调各的参数焊在一起：草稿器越准，一次验证的 16 行里真实会出现的专家越多，路由结果对未来 16 个位置的预测就越有信息量。投机解码在这里不只省解码步数，还是预取的信息源。

### 3.2 验证为什么只花一步

`inference/docs/kernels/drafting-and-verification.md` 给了三条保证：prefill 不为草稿多付钱；验证一轮的开销等于一次 decode 步，不管验多少 token；草稿一步只花草稿器自己的读取。三条成立，一轮的成本就是一次目标模型步加草稿器读取，产出被接受的草稿加一个目标 token。

验证能压成一步，靠的是 decode 的瓶颈在带宽而不在算力：多验几行，用的还是同一份权重和同一段历史，多出来的行只增加算术，而算术是闲的。要让它真闲，多行 kernel 必须把权重和历史只读一遍，这是每种形式都遵守的性质，调优只在同样共享的形式里挑；当行数多到标量形式装不下，kernel 才切到矩阵单元，切换点写死在 `VERIFY_ROWS + 1`，由声明决定，不靠实测。更细的一条是批不变：分到同一行类的 kernel 共享归约顺序，单行解码和验证行里同一位置算出的位必须一致，所以 16 行里的任何一行，都和它单独解码时算得一模一样。

草稿器不用用户配。每个模型自动选已知能用的那个：模型同仓库的独立草稿器、推荐模型训练好的草稿器、模型内置的 MTP 头、最后才是没有草稿。方法上按 LiLiCorr、DFlash2、DSpark、DFlash、独立 MTP、内置 MTP 的顺序取。`inference/catalog/models.json` 里，V4.1 Flash 配的是 DSpark，Qwen 4 35B A3B 与 Inkling 2 Mini 配的是 DFlash2，Mistral 5 Nano 95B 用内置 MTP。文档也写明这套顺序是经验，不是保证，实际收益取决于模型、草稿接受率、上下文与并发。

## 四、Seismic：不在每颗芯片上手写 kernel

支持列表里有 Apple Silicon、NVIDIA、AMD、Intel 和纯 CPU 五种落脚点，后端代码里对应 cpu、metal、cuda、vulkan 四个目录。模型家族 10 家、推荐模型 18 个，再乘上量化格式、上下文长度、草稿器组合，靠人手为每种搭配写特化 kernel 不现实。README 的说法是下载模型时在你实际的芯片上编译并优化 kernel；支撑这句话的是 inference/seismic 下的那套东西。

Seismic 是一门语言，加编译器、评估器与运行时。它给自己写的目标是：给定一个计算、允许的行为与精度、一个硬件与后端、一个目标函数，选出可达到的最优实现。文档专门解释这里的 100% 指的是这个计算与这个契约下的可达到最优，不是同时打满标称算力、带宽和所有硬件资源。语言层面允许多个同名 body，编译器枚举候选、实测或估算、全局选择，选中后才生成原生代码。

仓库里手写的 .seismic 文件只有 72 个，编译器语料倒有 971 个（inference/seismic/corpus/scenarios），后者是拿来考编译器的。标准库里最基础的那个矩阵乘，把「多 body」演示得最干净：

```text
fn matmul[M, N, K](a: &tensor[M, K] T, b: &tensor[N, K] U,
                   into: tensor[M, N] f32) -> tensor[M, N] f32:
    let mut result = into
    for i in 0..M:
        for j in 0..N:
            let mut s = result[i, j]
            for k in 0..K:
                s = fma(f32(a[i, k]), f32(b[j, k]), s)
            result[i, j] = s
    return result

# The association of the sum is unspecified: this body lets a backend combine partial products
# (tiles, lanes, partitions). Selection of this second body requires numerical evidence accepted
# by the compilation policy, exactly like the reassociating bodies of `linear` and `sum_any_order`.
```

第一个 body 规定沿 K 的升序 FMA 链，分窗调用把累加器传下去，结果逐位不变。第二个 body 允许后端合并部分积，用上 tile、lane、分区，速度与寄存器都好看，代价是求和结合律变了，要被编译策略选中必须过数值证据这一关。性能候选可以多，进入服务的路径要过数值准入，这个分工贯穿整套语言。

编译期选不完的，留给首次加载。`inference/docs/tuning.md` 写的原生调优器只做一件事：在首次加载的时限内，为每个被服务的 kernel 单元挑出被证据支持的最快合法配置。它按真实负载计时，包括 4k 与 64k 提示的 prefill、4k 与 64k 历史下的 decode，草稿器的发射与目标模型的验证都算；目标函数是按默认配置归一后的加权平均时间。数值覆盖范围不许因为搜索而缩水，没有性能需求的形状也要保留。找出来的配置持久化，下次直接用。

## 五、从 Agent 退回引擎

把 README 的提交历史翻出来看，这条曲线比 Star 数有意思。2026-07-29 换的新 README 配了本地演示动图；2026-08-07 的「Overhaul docs + README for fully local agent」把它写成一个跑在本地模型上的开源 Agent，安装方式是 `npm install -g @magnitudedev/cli`，支持 macOS 与 Linux、Windows 走 WSL，引擎那句原话是「写于 Rust、基于 llama.cpp」。2026-11-21 的提交恢复了 CLI only 的文档与 README 改动；11-24 的提交换成 SSD 专家流式加载版本，第一句已经是「把模型分散到你的 GPU、内存和 SSD 上」，当时还写着「比 Ollama 快 2 倍以上」；12-01 的提交把与 Ollama 的对比链接删掉了。

Star 的走势和这次改版对得上。GitStock 12 月 10 日的周榜快照里它单周新增 4,609 star；12 月 13 日 GitHub 页面显示 18,476 star、1,573 fork、4,031 次提交、60 个分支；12 月 25 日是 24,989 star、2,119 fork。两周不到涨了六千多。

改版的逻辑不复杂。自己做一个本地 Agent，要和 Claude Code、Codex 这些自带分发的产品抢入口；退到引擎，同时说 OpenAI 与 Anthropic 两套协议，就坐到了所有 Agent 的后面。接入 Claude Code 的路径写在文档里：`magnitude connections connect claude-code` 会把网关写进 ~/.claude/settings.json，本地模型 ID 带 anthropic-local/ 前缀，启动用 `claude --model anthropic-local/MODEL_ID`。模型得够用才行，仓库的 models.json 给每个模型算了一个 ECI 智力评分并附来源，V4.1 Flash 是 161.0，同期目录里登记的前沿模型 GPT-6.3 Astra 是 174.7，Qwen 4 35B A3B 是 151.28。本地模型到了这个水位，缺的正是一个不改 Agent 代码就能把它接上的引擎。

同一个月，GitHub 周榜上还有 Strata 与 Basalt。Strata 的做法是热专家在显存、冷专家在内存加 SSD 查表，6 GiB 显存起步；Basalt 从 Strata 分叉，面向 NVIDIA Blackwell 优化，也支持多卡。Magnitude 的差别是把 SSD 正式写进第三层，顺带把 Agent 接入做成了产品的一部分。

## 六、装一遍，边界在哪

### 6.1 两条命令起服务

CLI 的安装文档给了不需要 root 的装法，macOS 与 Linux 一条命令：

```bash
curl -fsSL https://magnitude.dev/install.sh | sh
```

Windows 在 PowerShell 里一条：

```powershell
irm https://magnitude.dev/install.ps1 | iex
```

装完在 ~/.magnitude/cli/<版本>/，命令链到 ~/.magnitude/bin/magnitude，写进 shell 启动文件，新开一个 shell 生效。服务在前台跑，默认只绑 127.0.0.1:10100，换端口用 MAGNITUDE_PORT 环境变量或 config.json 里的 network.port：

```bash
magnitude serve
```

模型用 CLI 管。`magnitude models recommend` 按这台机器给推荐，`models show <model-id>` 列出每个量化的位宽、体积、预估速度、上下文、显存与内存各放多少以及判定结论，`models pull <model-id>` 取推荐版本并连带草稿器一起下载，`models drafter <model-id> auto|none|built-in|<引用>` 换或关草稿器。服务跑着的时候另开一个 shell 执行这些命令，它们会找正在跑的服务，不会另起进程。

### 6.2 一个最小请求

模型列表从 `/inference/v1/models` 拿，请求里要写返回的精确 id。Anthropic 格式的那条接口长这样，字段来自 docs.magnitude.dev/api/endpoints：

```bash
curl http://127.0.0.1:10100/inference/anthropic/v1/messages \
  -H 'Content-Type: application/json' \
  -H 'anthropic-version: 2023-06-01' \
  -d '{
    "model": "MODEL_ID",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "Explain prompt caching in one paragraph."}]
  }'
```

回答在 content[0].text 里，max_tokens 必填。换成 /inference/v1/chat/completions 就是 OpenAI 格式，内容在 choices[0].message.content；请求体加 "stream": true 走 SSE，curl 要加 -N 才能看到逐条事件。第一次请求才加载模型，比后面慢。

### 6.3 容器与远程

官方镜像叫 magnitudedev/magnitude，x64 与 ARM64 共用一个，里面同时有 CPU、CUDA 与 Vulkan 三套后端：

```bash
docker run -d --name magnitude --restart unless-stopped --gpus all \
  -p 10100:10100 -v magnitude:/data \
  magnitudedev/magnitude
```

CUDA 需要 Ampere 或更新的卡，Turing 会自动走 Vulkan；容器以 uid 1000 运行，AMD 与 Intel 要传 /dev/dri 设备和 renderD128 所在的组，漏了组，容器打不开 GPU 就退回 CPU。macOS 上的容器用不到 GPU。远程访问在 config.json 里打开 network.enabled，同时设 network.bind 与 network.apiKey，另一台机器的请求头带 `Authorization: Bearer KEY` 或 `x-api-key: KEY`。

### 6.4 边界

- 249 GB 在 12 GB 显卡上是 6 tok/s，能跑和拿来干活是两回事。
- 全部基准由厂商自测，单流、4k 提示、关前缀缓存、开草稿；多个 Agent 并发与长上下文的数字没公开。
- 家族表只覆盖 10 家、18 个推荐模型，其他架构直接判 Unsupported 并写原因；能用不代表被支持。
- 显存与内存决定命中率，盘速决定 miss 的代价，机械硬盘或慢 SSD 上会明显掉速。
- 模型闲置一小时无请求会被卸载，modelIdleTimeoutMinutes 可改成 1 到 65535 分钟或 null。
- 联合创始人 Tom Greenwald 对媒体说过，新版本在独立 GPU 上把 SSD 读取次数降了 58%，团队在做一个能再压 25% 到 35% 的自有格式；这两条在仓库里还没有对应实现。
- 四天六个版本的发布节奏，意味着配置项、默认值和命令行参数都在变。

## 七、这套东西改了什么

显存容量决定模型上限，这个十来年的假设被这批引擎松动了。Magnitude 给出的替换指标很具体：命中率，以及 miss 发生时那块盘能多快把专家送上来。249 GB 的模型能在一台 128 GB 的机器上跑出 46 tok/s，原因跟模型体积无关：任意时刻只有 16B 参数参与计算，剩下的从三层存储里按需调。能跑的门槛降下来之后，好用的门槛换了样子，落在显存加内存的缓存量、预取的提前量、盘的带宽上。

16 行验证与 16 步预取共用一个常量，是仓库里最值得抄的一处设计。它让投机解码的收益不止是省步数：草稿越准，预取越远；验证宽度对预测精度的贡献和对吞吐的贡献被同一个数一起定价。代价是那 16 行必须和单行解码逐位一致，批不变的约束直接写进了 kernel 的归约顺序里。

真正的护城河在 inference/seismic。72 个手写内核配 971 个编译器语料，多 body 的矩阵乘、数值证据准入、首次加载按真实负载调优，这套东西的价值是让 4 种后端乘 10 个家族的长尾组合有人管。只盯着 README 里的「比 Ollama 快」去理解它，会把最重的一块看轻。

风险同样清楚。速度依赖盘和内存容量，12 GB 显卡上的 552B 是演示而非工作负载；基准是自测；模型家族有限；媒体提到的压缩格式与读取优化还没进仓库。短期内它更适合手里已有空闲显存、内存与 NVMe 的个人和小团队，拿它当离线或私有 Agent 的后端，先在自己的上下文长度上量一遍。

接下来要看的不是模型支持列表变多长。列表是最容易追平的部分。该看的是三层驻留在并发与长上下文下的命中率曲线，是 Seismic 在 AMD、Intel 与老卡上的调优覆盖，是那 16 行之外的预取还剩下多少空间。

## 参考资料

- magnitudedev/magnitude 仓库：README、inference/AGENTS.md、inference/docs/（engine/overview.md、engine/scheduling.md、tuning.md、kernels/drafting-and-verification.md、seismic/overview.md）
- 源码文件：inference/engine/executor/src/experts/reuse.rs、mod.rs、watcher/mod.rs、watcher/passes.rs，inference/engine/kernels/kernels/verify_rows.seismic，inference/seismic-std/lib/constructs/matmul.seismic，inference/catalog/models.json
- 官方文档：docs.magnitude.dev（installation/cli-only、installation/docker、api/overview、api/endpoints、api/network-access、integrations/claude-code）；命令行参考在 cli/src/agent-docs/topics/
- 基准与模型页：magnitude.dev/benchmarks（Latest v0.3.40 · Dec 18, 2026）
- GitHub API：仓库元数据、releases、contributors、branches、commits，取数时间 2026-12-25
- 社区与媒体：CyberQ GitHub 趨勢周報 Vol.46（引用 GitStock 12 月 10 日周榜快照）、gate.com 转述 Tom Greenwald 采访、腾讯云开发者社区关于 Strata 与 Basalt 的报道

## 延伸阅读

- {% post_link deepinfer-inference-framework-anatomy %}
- {% post_link jepa-world-model-evolution %}
- {% post_link deepseek-harness-plugin-architecture %}
