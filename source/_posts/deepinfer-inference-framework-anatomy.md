---
title: DeepInfer：日跑 155 万亿 token 的推理框架开源了哪一半
date: 2026-12-23 09:30:00
categories:
  - 大模型
  - 推理与部署
tags:
  - DeepSeek
  - MoE
  - 推理优化
  - 专家并行
  - 投机解码
  - 推理服务
description: DeepSeek 把 V4.1 Flash 的线上推理框架 DeepInfer 开源了：单集群日处理 155 万亿 token，Wide-EP、EPLB、DSpark 变长验证、SWA 有界重放与零开销调度都在；KV Cache 系统、E/P/D 分离和 DP 负载均衡没开源。
cover: /img/cover-1.svg
top_img: /img/banner-page.svg
---

> 2026 年 12 月，DeepSeek 把 V4.1 Flash 线上推理框架的一部分以 Apache-2.0 放上了 GitHub，仓库叫 DeepInfer。官方给的数字是单集群日处理 155 万亿 token，闲时每加速器小时收入 17.6 美元（昇腾 950DT-PC16 UBL128）和 47.5 美元（SM100）。README 底下同时写着三样没开源的东西：KV Cache 系统、VE/Prefill/Decode 分离编排、DP 副本的负载均衡。

## 一、先看账本

`doc/inference_deployment_qa.md` 是整套仓库里信息密度最高的文件，374 行问答，把生产配置、并行度、缓存、限流和容错都答了一遍。它没给 benchmark 总表，数字散在各条回答里。

| 项目 | 官方口径 |
| --- | --- |
| 单集群日处理量 | 155 万亿 token |
| 闲时每加速器小时收入 | 17.6 美元（950DT-PC16 UBL128）、47.5 美元（SM100） |
| 最小高效部署单元 | 64 卡 prefill + 64 卡 decode，P 与 D 的 GPU 比例约 1:1 |
| Prefill 并行 | EP2–8 / DP2–8，HBM 放得下就取最小 |
| Decode 并行 | EP64–128 / DP64–128（Wide-EP），有多少卡取多大 |
| 负载均衡实测 | moe_lb 预填充 1.074（EP4DP4）、1.045（EP2DP2），解码 1.090 |
| 整体均衡水位 | 约等于完美均衡离线基准的 80% |
| KV Cache 存储 | 3FS 约 100 PiB SSD；每 GPU 约 14.4 TB 逻辑容量 |

两个数字放在一起看更有意思。同一套框架跑在两种芯片上，官方给出的闲时每加速器小时收入差了 2.7 倍（47.5 对 17.6），这是按 API 闲时价格折算的收入，不是硬件成本。另一端，单集群 155 万亿 token 一天相当于每秒约 17.9 亿 token，这个量级下每省 1% 的重复 prefill 都是钱。

并行度的选择写成了一条很直白的规则：prefill 用 HBM 容得下的最小 EP/DP，decode 用卡数允许的最大 EP/DP。原因在负载形状。prefill 每个专家分到的 batch 已经够大，小组的 DP 和 EP 都更好均衡，NVLink 流量也小；decode 每步只算几个 token，MoE 专家部分吃的是权重搬运带宽，Wide-EP 把专家摊到更多卡上，每卡每步要搬的专家权重就少了。

TP 和 CP 都没用。官方给的理由是 CP 把长序列切开能降尾延迟，但实测端到端比 DP 慢最多 5%，还会让 EP 均衡变差，kernel、通信和 CPU 开销都要另付。TP 的通信开销更高，模型放得下、延迟又达标时就没有理由开。这套取舍在站内旧文 {% post_link prefill-decode-disaggregation %} 和 {% post_link moe-inference-engineering %} 里都讨论过，DeepInfer 把它落成了具体的部署表。

## 二、开源的是半个系统

仓库的边界写得很清楚。README 的「Required for a complete inference service (not included in this release)」下面列了三项：

1. KV cache 系统
2. VE / Prefill / Decode 分离（大部分引擎功能已经实现）
3. Prefill 与 decode 的 DP 副本负载均衡

再加上支持的模型只有 `DeepSeek-V4.1-Flash` 一个，支持硬件只有 NVIDIA SM100 与昇腾 950（aarch64 主机），这个仓库的实际形态就明确了：一个针对单一模型深度特化的单实例引擎，加上一份写得很细的部署问答，离开箱即用的 155 万亿 token 集群还差着集群那一半。

截至 2026-12-23 抓取的 GitHub API 数据，DeepInfer 有 28,204 Star、3,546 Fork、340 个未关闭 issue、74 个订阅者；仓库 2026-10-16 创建，最近一次推送在 2026-12-16。主分支一共 12 次提交，5 位贡献者，没有 release 也没有 tag。初始提交 `d585e654` 在 10 月 20 日，一次大更新 `70081482` 在 12 月 1 日，最后一次是 12 月 16 日修采样器的 `cdd32f0c`。12 月 10 日的文档提交 `fb8c0ad6` 改了部署问答里异步调度的顺序，把 CPU 和 GPU 谁先谁后写对了。

把 tarball 解开数一遍，不含 vendor 子模块，仓库有 381 个文本文件、约 7.2 万行。`deepinfer/` 下 241 个 Python 文件 51,948 行，`csrc/` 下 43 个 C++ 与头文件 7,498 行，剩下是脚本、文档和示例。`vendor/` 是六个 git 子模块：DeepSelect、FlashMLA、DeepEP、DeepGEMM 以及两个昇腾版本，前四个在 GitHub 上都是 MIT 许可。

README 里一起提到的还有 `deepseek-ai/deepseek-recipe`（仓库 2026-09-10 创建，MIT 许可），Rust 写的多协议编解码层，把 Chat Completions、Responses、Messages 三种 API 请求转成同一套对话格式再编码成 token 序列。它在构造 prompt 时记下显式插入的特殊 token 位置，用户输入里的 `<｜User｜>` 之类字符串只能编码成普通 token，防住特殊 token 注入；流式解析用增量 KMP 匹配分隔符，跨 chunk 的半个 UTF-8 字符先缓冲。这个组件不在 DeepInfer 仓库里，是独立仓库。

## 三、三本 KV Cache 的账

V4.1 Flash 的缓存落在三种介质上，生命周期也各管各的。部署问答里那张表把边界划得很清楚：

| 内容 | 介质 | 副本 | 管理者 |
| --- | --- | --- | --- |
| 在途 block KV + state KV | 推理 GPU 显存 | 无 | Prefill / Decode 实例 |
| SWA KV | 本地主机内存 | 单副本，不进 3FS | 实例；跨机命中走 400G VLAN 拉取 |
| 分页 block KV | 专用 3FS 存储集群 | 不做应用层副本，靠 3FS 自身冗余 | kvcache-store |

Block KV 放在独立 3FS 集群而不是本地内存，理由有三条：任何一台 prefill 都能命中任意前缀，前缀亲和性就不会和负载均衡路由打架；存储扩容和计算扩容解耦；计算节点故障率比存储节点高一个数量级以上，缓存放在存储集群里不受计算节点故障影响。数据用 10+2 纠删码存，一组能扛两台存储节点同时挂掉，读取时同时向组内 11 个节点发请求，任意 10 个返回就能解码。3FS 给 KV Cache 提供约 100 PiB SSD，TTL 按流量类型分：agent 流量 3 天，chatbot 流量 7 天。官方实测 chatbot 用 3 天 TTL 会丢 0.5% 到 1% 的命中率，72 小时刚好跨过一个周末，让下周一的请求还能复用上周五的缓存。

检索和搬运是分开的。Entrypoint 用哈希链做纯元数据的前缀匹配，命中长度必须在路由前算出来，这块藏不掉。取 KV 由单独进程异步把数据从 3FS 搬到主机共享内存，换入 HBM 则靠引擎进程里的线程按层做 H2D，和 forward 重叠。换入没用 CUDA copy engine，因为它在 KV block 这种细粒度拷贝上表现差，改走 GDR，让 RDMA 网卡在不占 SM 的情况下打满 PCIe 带宽。写入是 write-back，写失败不报给引擎，读的时候严格校验。缓存兼容性由 `(部署配置, 模型权重, 用户组)` 三元组决定，生产上还没做过缓存格式迁移。

第二本是 SWA 状态缓存。每个序列占一个固定大小的 `StateBlock`，分成两段：`[stored region: SWA] [dropped region: YOCO consumer SWA]`。dropped 段放的是可以靠 prefill 重算恢复的 YOCO 消费层 SWA，以及压缩窗口边界累加器 `ca_state` / `ica_state`，这些边界天然对齐到 128 token 的存储粒度。V4.1 存的是前 20 层。

落盘位置只在 128 token 的整数倍上。prefill 结束后先在序列末尾留一个 token 再向下取整到 128 的倍数，凑不满一个 128 单元这轮就不存；chunked prefill 中间不存，只在最后一个 chunk 存。decode 阶段在显存里另开一块副本区，每次请求跨过 128 token 边界就把当前窗口拷一份，请求结束时取最近一次完整拷贝，挂载点向下取整到 128 边界。拷贝位置最多越过边界 5 个 token，由槽位环形缓冲区多出来的 6 个位置吸收。

每条序列真正写到磁盘的量在 `deepinfer/worker/cache_engine.py` 里有注释和常量：`20 层 × 134 token × 528 B = 1,415,040 B`。528 B/token 是 MXFP8 的 SWA KV 格式；同一段注释里还记了 per-16 FP4 是 288 B/token。低精度在部署问答里也给了具体口径：主 KV 用 per-16 的 e4m3，像 NVFP4 但不带全局 scale；Indexer KV 用 per-32 的 ue8m0，也就是 MXFP4；MoE 路由专家权重也是 per-32 的 ue8m0 MXFP4。

第三本是重算。SWA 缓存丢了或者对不上时，SWA bounded replay 只重算最近 128 个 token，把注意力窗口截在重放段内：从位置 s 开始重放时，位置 i 的 query 只和 `max(s, i-127)` 到 `i` 的 key 计算，得到的是一份近似 SWA KV。重算代价变成常数，和上下文长度、层数都无关。

两个地方用到它。Encoder 侧的 bounded replay 让前缀命中长度只由 block KV 决定：SWA 缺失时，把命中前缀的最后 128 个 token 和非缓存后缀一起跑一遍，重放段只重建 SWA KV，block KV 原样复用，不重算也不覆盖。Decoder 侧更狠，CED 架构里 decoder 层的 block KV 是从最后一层 encoder 的隐状态投影出来的，只有 decoder 的 SWA KV 需要逐层算，精确重建要把最后 2,560 个 token 过 20 层 decoder。DeepInfer 只重算 prompt 的最后 128 个 token，结果只给 decode 用，不进前缀缓存，官方说这样把总 prefill 计算量几乎砍半。命中策略则是：输入长度 L 最多命中 L−134（128 窗口加 6 个投机回溯位置），先查 block KV 得到 128 整数倍的 L1，再查 `L1−128` 到 `L1` 之间有没有 SWA，有就命中 L1，没有就退 128。

## 四、EPLB 和 DSpark：把不均匀变成吞吐

MoE 推理最怕两件事：专家负载不均和投机解码的验证浪费。DeepInfer 各给了一个组件。

EPLB 的术语在 `deepinfer/model_executor/eplb/policy.py` 开头两句注释里说清了：logical expert 是模型定义的专家，physical expert 是 GPU 上实际放置的专家副本，数量等于逻辑专家数加冗余副本数。机制是每张卡在自己负责的专家之外再背几个冗余专家，放热点专家的副本；统计最近 N 步各专家负载，每 M 步重排一次，权重在组内通过 NVLink 的 `symm_mem` 搬运。

参数按阶段分开。Prefill 每卡从 4 个冗余专家起步，向上取整到总专家数能被 `ep_size` 整除；统计窗口 100 步，每 1,000 步重排一次，实测 `moe_lb`（最慢 rank 负载除以均值）在 EP4DP4 下 1.074，EP2DP2 下 1.045。Decode 每卡从 1 个冗余专家起步，EP64 取整后每卡 7 个，不含共享专家；统计窗口拉长到 1,000 步，每 10,000 步才重排，实测 `moe_lb` 1.090。Decode 窗口长、重排稀，是因为它每步的 token 太少，统计噪声大，频繁搬专家的收益抵不过搬运成本。

放置算法在 `policy.py` 里是两步。先调 `eplb_replicate` 给热点逻辑专家加副本，再调 `_batch_greedy_indices` 把所有物理副本贪心分到各 rank，目标是让「每一步里最忙 rank 的负载」在历史窗口上的总和最小。分布式执行时每个 rank 只算自己负责的层（`rank, rank+size, ...`），再把正向映射、逆映射、副本数三张表 `all_gather` 合并。有个很具体的工程细节：重建逆映射时排序用 float32 再做 argsort，注释写着「避免 int64 argsort 落到 NPU AI CPU」。

DSpark 解决的是固定长度验证的浪费。草稿模型一次吐 5 个 token，每个请求、每个位置的接受概率都不一样，固定验证 5 个等于把算力花在低概率 token 上。DSpark 训练了一个 Confidence Head 预测每个草稿 token 的接受率，调度时按期望接受率排序，在给定的硬件吞吐曲线下选一个使「有效产出除以耗时」最大的前缀子集送给验证。

官方在 Open-PerfectBlend 上给的对比表如下，数据由 EP64/DP64 的基准算出：

| 并发（序列/rank） | 固定 5 验证长度 | 动态验证长度 | 固定 5 接受长度 | 动态接受长度 | 动态相对固定增益 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 16 | 5 | 4.44 | 3.32 | 3.24 | −1.5% |
| 32 | 5 | 3.65 | 3.25 | 3.17 | +1.6% |
| 48 | 5 | 3.94 | 3.30 | 3.26 | +3.6% |
| 60 | 5 | 3.58 | 3.30 | 3.21 | +5.4% |
| 72 | 5 | 3.24 | 3.29 | 3.12 | +6.7% |
| 96 | 5 | 3.24 | 3.30 | 3.15 | +11.0% |

平均每步验证的草稿 token 少了约 30%（5.00 降到 3.2–4.4），接受的 token 数基本没变（3.29 对 3.20）。并发 16 时动态策略反而慢 1.5%，到生产工作点约 60 并发时收益 4%–7%，96 并发时到 11%。这张表的形状说明收益来自「并发越高、验证预算越紧」的场景，低并发时省下的验证算力不值钱。

和异步调度一起工作时还有个时序问题：`schedule(N+1)` 跑的时候第 N 步的置信度还没从 GPU 回来，CPU 只能先把总预算定下来，每个请求分多少长度由 GPU 上的 TileLang kernel 再算一遍（累乘、全局排序取 top-k、融合 remap scatter），结果写回 pinned buffer。投机解码的基础概念可以看站内旧文 {% post_link speculative-decoding-intro %}。

## 五、源码里的三处取舍

### 5.1 NPU 适配层：让 CUDA 语气的代码跑在昇腾上

```python
# deepinfer/platform.py  PlatformNPU.__init__（节选）
os.environ["TASK_QUEUE_ENABLE"] = "0"
os.environ.setdefault("PYTORCH_NPU_ALLOC_CONF", "expandable_segments:True")
npu_alloc_conf = os.environ["PYTORCH_NPU_ALLOC_CONF"]
assert "pinned_mem_register:False" not in npu_alloc_conf
if "pinned_mem_register:True" not in npu_alloc_conf:
    os.environ["PYTORCH_NPU_ALLOC_CONF"] = f"{npu_alloc_conf},pinned_mem_register:True".lstrip(",")
os.environ["HCCL_BUFFSIZE"] = "16"
# TODO(NPU): Waiting for torch_npu bug fix, hack it temporarily.
os.environ.setdefault("TORCH_NPU_DEVICE_CAPABILITY", "9.0")
from torch_npu.contrib import transfer_to_npu  # noqa: F401
os.environ.setdefault("TILELANG_DEFAULT_TARGET", "ascend")
torch.npu.Stream.cuda_stream = property(lambda self: self.npu_stream)
```

这是 `PlatformNPU` 的初始化。DeepInfer 对昇腾的处理是把 CUDA 语气的代码直接映射过去：导入 `torch_npu` 之前先把环境变量、allocator 配置、HCCL 参数钉死，再用 `transfer_to_npu` 把 `torch.cuda.*` 映射到 `torch.npu.*`。映射的副作用是 `torch.cuda.is_available()` 在纯 NPU 机器上会返回 True，TileLang 的自动探测会据此按 CUDA 编译，于是代码显式设置 `TILELANG_DEFAULT_TARGET=ascend`；`.cuda_stream` 则用 property 接到 `npu_stream` 上。`TORCH_NPU_DEVICE_CAPABILITY` 那行带着一句 `TODO(NPU): Waiting for torch_npu bug fix, hack it temporarily`，代码别处还有对 `int64 argsort` 掉 AI CPU 的规避。这些痕迹比任何「支持昇腾」的公告都实在。

### 5.2 零开销调度：只重填新出现的那几行

```cpp
// csrc/engine/zos.cpp  prepare_zos_inputs（节选）
std::vector<int32_t> remap_indices(seq_metadata_list.size(), -1);
bool same_order = seq_metadata_list.size() == prev_seq_metadata_list.size();
if (same_order) {
    for (int32_t i = 0; i < static_cast<int32_t>(seq_metadata_list.size()); ++i) {
        if (prev_seq_metadata_list[i]->is_placeholder || seq_metadata_list[i]->seq_id != prev_seq_metadata_list[i]->seq_id) {
            same_order = false;
            break;
        }
        remap_indices[i] = i;
    }
}
bool has_overlap = same_order && !seq_metadata_list.empty();
if (!same_order) {
    std::unordered_map<int64_t, int32_t> prev_indices;
    prev_indices.reserve(prev_seq_metadata_list.size());
    for (int32_t i = 0; i < static_cast<int32_t>(prev_seq_metadata_list.size()); ++i) {
        if (!prev_seq_metadata_list[i]->is_placeholder) {
            prev_indices.insert_or_assign(prev_seq_metadata_list[i]->seq_id, i);
        }
    }
    for (int32_t i = 0; i < static_cast<int32_t>(seq_metadata_list.size()); ++i) {
        auto prev = prev_indices.find(seq_metadata_list[i]->seq_id);
        remap_indices[i] = prev == prev_indices.end() ? -1 : prev->second;
        has_overlap |= remap_indices[i] >= 0;
    }
}
```

这是零开销调度（ZOS）在 CPU 侧准备输入的第一步。常规一步是 `schedule(N) → forward(N) → sample(N) → post-process(N)`，`post-process(N)` 要等 GPU 采样结果，同步期间 GPU 空转；ZOS 把 CPU 的 `post-process(N−1) → launch_sample(N) → schedule(N+1) → launch_forward(N+1)` 和 GPU 的 `forward(N) → sample(N)` 重叠起来。

重叠之后，连续两步的请求集合大多相同，输入张量没必要整块重填。这段代码对比上一步和这一步的 `seq_id`：顺序完全一致就直接令 `remap_indices[i] = i`，否则建 `unordered_map` 找每个请求上一步在哪个位置，找不到就填 -1 表示新来的行。后续只把新行写进 pinned 内存，其余行由 kernel 直接复用上一步留在 GPU 上的输出。如果完全没有重叠，函数返回空，走整包 H2D 的老路。

### 5.3 变长验证的跨 rank 同步：三档策略

```cpp
// csrc/engine/mtp_varlen.hpp  MTPVarlen::schedule（节选，simple 策略）
if (_dp_sync_algorithm == "simple") {
    const auto gathered = allgather(std::vector<int>{local_best_q, num_seqs});
    std::vector<int> choices;
    choices.reserve(gathered.size() / 2);
    int max_num_seqs = 0;
    for (size_t i = 0; i < gathered.size(); i += 2) {
        choices.push_back(gathered[i]);
        max_num_seqs = std::max(max_num_seqs, gathered[i + 1]);
    }
    // Reserve one verified token per request on every rank, then round up to a graph bucket.
    const auto middle = choices.begin() + choices.size() / 2;
    std::nth_element(choices.begin(), middle, choices.end());
    const int minimum_q = std::max(*middle, max_num_seqs);
    const auto graph = std::lower_bound(
        _decode_perf_curve.begin(), _decode_perf_curve.end(), minimum_q, [](const auto &point, int q) { return point.first < q; });
    target_q = graph->first;
}
```

每个 rank 先用自己的接受率曲线和硬件曲线算出本地的 `local_best_q`，再决定要不要和其他 DP rank 对齐。`disable` 各算各的，`simple` 取各 rank 最优 Q 的上中位数并对齐到 CUDA graph 档位，`complex` 则在各 rank 最优 Q 围出的区间里对 `expected` 做 SUM allreduce、对 `time` 做 MAX allreduce，再按吞吐重选。三档对应的是同步开销和木桶效应的权衡：验证长度是跨 rank 同步执行的，一个 rank 多验证几个 token，整组都要等它。

### 5.4 串起来：一步 decode 怎么走完

调度器先选出一批序列，decode 阶段每步 `schedule(N+1)` 与上一步的 forward 重叠，EPLB 每 10,000 步在统计窗口上重排一次专家；ZOS 的 `prepare_zos_inputs` 把这一步的输入按 `remap` 分成新行和复用行，pinned buffer 只写新行；GPU 上 Mega MoE 做融合专家计算，DeepEP 做 EP 通信，FlashMLA 跑注意力，Engram 的预取 kernel 在 forward 开头用单边 RDMA 把词表分片从主机内存拉到显存；采样后 confidence head 给出每个草稿 token 的接受率，下一个 `schedule` 的总预算由 CPU 定，逐请求的 `seqlens_q` 由 GPU kernel 算完写回；最后 `post-process` 的结果和下一步的 forward 重叠。

## 六、部署、开关与真实门槛

构建入口有两个脚本。`scripts/build_vendor.sh` 按环境变量 `DEEPINFER_ACCELERATOR`（默认 `nvidia`，可设 `ascend`）初始化子模块、构建 DeepSelect、FlashMLA、DeepEP、DeepGEMM 四个 wheel 并安装，昇腾路径还会先跑 `scripts/build_shmem.sh`。`scripts/build.sh build` 调 `setup.py build` 编译 `csrc/` 并把 `.so` 链接到 `deepinfer/_so/<platform>-<arch>/`。仓库里没有 release、没有 tag，只能从源码构建。

跑最小示例的命令在 `examples/README.md`：

```bash
python examples/offline_inference.py --ep 8
python examples/offline_inference.py --ep 2 --dp 8
python examples/offline_inference.py --ep 2 --cp 8
```

默认模型是 `deepseek-ai/DeepSeek-V4.1-Flash-1017`。国内网络可以在 `pip install modelscope` 之后设 `DEEPINFER_USE_MODELSCOPE=1`，或者用 `DEEPINFER_MODEL_DIR` 指向本地 checkpoint 目录。每个样本的输出格式由测试正则解析，`offline_inference.py` 会打印 `DP rank; INPUT; OUTPUT; output_tokens; accept_rate; decode_ppl`，其中 `decode_ppl` 是生成 token 对数概率均值的负指数。回归基线存在 `tests/models/offline_decode_ppl.json`，按平台、负载长度、DP rank 分键：NVIDIA 用 EP4/CP2，昇腾用 EP16/CP8，都是 DP2、nextn=5。

几个开关在 README 里列着。`DEEPINFER_ENABLE_MTP_VARLEN=1` 打开动态变长验证，`DEEPINFER_USE_NEXTN_DECODE` 控制草稿长度，默认 5，设 0 关闭投机解码。`DEEPINFER_YOCO_PREFILL_TRUNCATION_MODE=compact` 与 `DEEPINFER_YOCO_PREFILL_KEEP_TOKENS=140` 打开 decoder 侧有界重放，保留后缀要盖住 SWA 窗口加最大回溯长度。`DEEPINFER_BATCH_INVARIANT=1` 让不同 batch 组成下模型结果一致，再叠 `DEEPINFER_ENABLE_MTP_VARLEN=0` 和传给 `SamplingParams` 的固定 `seq_seed` 得到确定性采样。结构化输出走 `SamplingParams` 的 `so_args`，支持 regex、JSON schema 和 EBNF，编译在专用机器上异步完成，运行时每步推进语法自动机生成 mask 盖在采样上，思路和 {% post_link structured-output-json-mode %} 里写的一样。

门槛也写在同一份文档里。只支持 V4.1-Flash，仓库里没有任何其他模型的适配代码；硬件只列了 NVIDIA SM100 与昇腾 950（aarch64），H100、H800、消费卡都不在支持列表里；昇腾平台首次运行可能要花 20 分钟以上编译模型和图像算子，短测的进程超时给到 60 分钟；昇腾上 Engram 还不支持 CPU offload，词表分片只能全放 NPU 显存，GPU 上则是放主机内存、注册 RDMA、forward 开头用单边读拉进显存。官方也没公布 V4.1 Flash 的参数量和显存占用，只给了不同并行配置下的 PPL 回归基线。

## 七、这半套框架说明了什么

kernel 层面的差距已经很小。官方自己说内部版 FlashMLA 少一条手调 SASS，decode kernel 慢 5%–10%，端到端最多差 5%；DeepGEMM 内部版和开源版大体一致。剩下的吞吐来自调度和缓存：EPLB 让 `moe_lb` 压在 1.09 以内，DSpark 在生产工作点再拿 4%–7%，ZOS 把 CPU 调度藏进 GPU 执行里，SWA bounded replay 把 decoder 重算从 2,560 个 token 砍到 128 个，3FS 用 100 PiB SSD 把前缀命中率顶到接近理论上限。单个数字都不惊人，叠起来就是 155 万亿 token 一天和 17.6 美元一卡时的差别。

昇腾这条线也不是挂名。平台抽象、HCCL 环境、TileLang 的 `asc` 后端、`vendor/DeepEP-Ascend`、`vendor/DeepGEMM-Ascend`、`csrc/eplb/asc/udma_copy.asc`，再到回归基线里单独的 Ascend 条目（EP16/CP8），这是同一条工程链路里跑出来的第二后端。那些绕 `torch_npu` bug 的 hack 是最难造假的部分。

开源边界同样清楚。拿到 DeepInfer 能学到一个极致的单实例引擎怎么写，学不到 155 万亿 token 一天的系统怎么编排，因为 KV Cache 存储、EPD 分离、DP 负载均衡都不在仓库里，官方说它们和内部基础设施强耦合。仓库里真正稀有的反而是那份部署问答：它把 3FS 的纠删码、SWA 的 128 token 对齐、EPLB 的统计窗口、CE 下线的 1 分钟宽限、利用率超过 0.8 不许缩容这些线上约束都写出来了，别的推理框架很少把失败和取舍写到这个粒度。

下次再看到一个推理引擎说支持 Wide-EP，可以先翻它的 EPLB 设置：预填充 100 步窗口、1000 步重排，解码 1000 步窗口、10000 步重排。这两个数字是从线上流量里量出来的。
