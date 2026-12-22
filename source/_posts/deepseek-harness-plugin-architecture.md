---
title: DeepSeek Harness 架构拆解：一切皆插件，没有特权内核的 Agent 框架
date: 2026-12-22 10:00:00
categories:
  - 大模型
  - Agent 工程
tags:
  - DeepSeek Harness
  - Cordis
  - 插件架构
  - Agent 框架
  - 会话日志
description: 大多数 Agent 框架是「内核 + 插件」，DeepSeek Harness 把内核也拆了：模型适配器、工具注册表、会话日志、甚至 Agent 循环本身都是 Cordis 插件，靠 profile 与 bundle 分层组合起来。本文按官方架构文档与 core/tools、core/agent-loop 源码，拆它的组合方式、一次 turn 的真实执行序、会话日志的版本迁移，以及 capability seam 怎么让一次替换搬走整条工具链。
cover: /img/cover-2.svg
top_img: /img/banner-page.svg
---

> 2026 年 8 月 13 日创建仓库，到 12 月 22 日约 29.85 万 Star；`packages/` 下 61 个条目、54 个包分组，`docs/` 74 篇文档每篇都有中英对照，65 种持久会话事件类型。它不是模型，也不是 IDE 插件，而是一套把「模型 + 工具 + 会话 + 沙箱 + 审批」装进同一棵插件树里的运行时。这篇文章按 `docs/architecture.md`、`docs/glossary.md`、`docs/tool-execution-pipeline.md` 和 `packages/core/tools/src/registry.ts`、`packages/core/agent-loop/src/agent.ts` 的源码，回答四个问题：没有特权内核的框架怎么组合、一次 turn 里到底发生了什么、会话日志为什么是唯一事实来源、以及 capability seam 怎么做到「换一个 provider 就搬走整条工具链」。所有数字标注截至 2026-12-22，抄自仓库原文的地方会给出文件路径；我没在本机跑过的命令会直说没跑过。

## 一、坐标：这个仓库有多大

先上硬数据，全部核对自 GitHub 仓库页面、release 页面与仓库文件列表，时间截至 2026-12-22。

| 维度 | 值 |
| --- | --- |
| 仓库 | deepseek-ai/deepseek-harness（MIT） |
| 主语言 | TypeScript |
| 创建 / 最近推送 | 2026-08-13 / 2026-12-17 |
| Star / Fork | 约 298,500 / 约 37,600 |
| 最新发布 | dsh-v0.3.0-rc.4（2026-12-17，预发布） |
| 仓库简介 | DeepSeek Harness: Everything is a Plugin. |
| 顶层目录 | `apps` `packages` `vendor` `docs` `native` `python` `website` `benchmarks` 等 |
| `packages/` | 61 个条目，分成 54 个能力分组 |
| `docs/` | 74 个条目，每篇都有 `.zh.md` 对照 |
| 命令行入口 | 9 个（`dsh` `plugin` `acp` `cua-mcp` `headless` `sdk` `sdk-minimal` `sdk-preset` `web`） |

第一眼值得注意的是 `vendor/`：`cordis`、`cosmokit`、`schemastery`、`loader`、`hmr`、`http`、`timer` 都在里面。整套插件框架被 vendor 进仓库，跟着主仓一起走版本，而不是在 `package.json` 里写一个浮动版本号。

## 二、Cordis：把「内核」从架构里拿掉

官方架构文档对 Cordis 的描述只有两句，但信息量很大：

- **插件贡献三样东西**：services、typed events、reversible effects，全部挂在一个共享 context 上。
- **产品的每一部分都是插件**：模型适配器、工具注册表、会话日志，甚至 Agent 循环本身，所以每一层都能从配置上被替换。

第二句的关键词是「reversible」。注册是 effect，插件卸载时注册会自动回滚——`register()` 返回的不是句柄而是精确的 disposer，卸载不是靠「记得反注册」，而是靠 effect 作用域回收。这也是为什么它能做到「没有特权内核可打补丁」：你不是去改内核，而是把另一个插件挂到旁边；文档原话是 `There is no privileged core to patch`。

**Profile 与 Bundle** 是组合机制的两层：

| 概念 | 是什么 | 声明在哪 |
| --- | --- | --- |
| Profile | 一个有名字的组合，存在 Harness home 里：叠了哪些 bundle、装了哪些树外插件、用户自己的 `cordis.patch.yml` | `package.json` 的 `dsh.profile` |
| Bundle | 一种分发格式：一组 Cordis 配置行 + 它们挂载的代码，插进去之后仍可被上层 patch | `package.json` 的 `dsh.bundle` |
| 层 | 启动时按固定顺序叠在空条目列表上；有 `dsh-hmr` 才会监听配置变化，否则改完要重启 | `dsh --profile <name> --patch <path>` |

大多数官方 profile 是「一个 app-mode bundle 叠在 `dsh-base` 上」：`dsh-base` 提供模型适配器、工具、持久化、沙箱与审批策略、设置、凭据、遥测和插件管理器；少数独立 profile 不要 `dsh-base`，自己写完整显式树。想知道本机启动的到底是哪棵树，一条命令打印出来：

```bash
# 打印本机 web profile 组合出来的完整插件树（任何一行都能用 patch 替换）
dsh --profile web --dump-config
```

把「组合」做成可从外部打印、可逐行 patch 的数据，而不是藏在代码里的启动分支，是这套架构最舒服的地方：排障时不必猜，直接把树打出来看。

## 三、包布局：61 个目录，54 个分组

`packages/README.md` 把「每个包只属于一个分组」写成了硬规则，分组表有 54 行。几个跟内核直接相关的包和它们的 `ctx` 键：

| 包 | 负责什么 | `ctx` 键 |
| --- | --- | --- |
| `core/session`、`core/session-store`、`core/session-data` | `SessionEvent` 定义、只追加日志与内存存储、会话数据 seam | `ctx.sessions`、`ctx.sessionData` |
| `core/system-prompt` | 提示词分段与工具 schema 的拼装 | `ctx.systemPrompt` |
| `core/tools` | 带作用域的工具注册表 + 带守卫的执行管道 | `ctx.tools` |
| `core/agent` | `Agent` 接口、实时注册表、`agent/*` 事件 | `ctx.agents` |
| `core/agent-loop` | 实现该接口的默认驱动 | `ctx.agentLoop` |
| `core/scope` | 按 Agent 划分作用域的注册原语（纯库，无 `ctx` 键） | —— |
| `llm/llm` | 消息与流式词汇表 + 适配器 seam | `ctx.llm` |

再往外，是 54 个分组里那些「能力族」：`llm`、`shell`、`fs`、`subprocess`、`sandbox`、`web`、`lsp`、`mcp`、`skill`、`subagent`、`team`、`jobs`、`compaction`、`context`、`preset`、`bundle`、`extensions`、`session-query`、`sdk`、`acp`、`computer-use`、`browser-use`、`ptc-runtime`、`deliverables`、`interaction`、`credentials`、`settings`、`account`、`storage`、`workspace`、`host`、`client`……基本一个能力族一个目录，目录里的 README 就是这一族的权威地图。`apps/` 里则是 6 个应用壳：`cli`、`desktop`、`desktop-host`、`desktop-publisher`、`web`、`plugin-market-generator`。

## 四、一次 turn 里发生了什么

先分清两个词。术语表写得很干净：**step** 是「一次模型请求 + 它引发的工具执行」；**turn** 是「零个或多个 step」，在第一条输入被 claim 之前打开，在没有欠账时关闭。官方架构文档给的时序长这样：

```text
turn/start
  claim next-step input plus one queued message
  snapshot model selection; capture ToolStep; assemble sections + ToolStep schemas
  -> agent/pre-step; project runtime context at fallback
     step/start
     agent/request -> prepareCall
     commit system/message updates; rebuild the system head after compaction
     append entered messages as user/message; reconcile retained runtime context
     log request/header and request/context as needed
     derive and freeze model history from the log
     stream the bound prepared call -> llm/stream -> agent/assistant-stream start
       agent/assistant-stream chunk*
       assistant/message | assistant/attempt -> agent/assistant-stream end
     tool/call* -> tools/pre-execute -> tools/execute -> tools/post-execute -> tool/result*
     step/end
     tools owe another request, or next-step input arrived -> claim -> next step
  -> agent/turn-stopping
turn/end
```

事件分三个域，用途完全不同：

| 域 | 例子 | 性质 |
| --- | --- | --- |
| Session events | `turn/start`、`step/start`、`user/message`、`assistant/message`、`assistant/attempt`、`tool/call`、`tool/result`、`turn/end` | 追加进日志的事实，经 `session/event` 广播；要活过重载就用它 |
| Agent events | `agent/*`：inbox、step、status、request、validation、continuation | 携带一个活的 `Agent`，用来观察或拦截在途工作 |
| Capability events | `fs/*`、`tools/*`、`telemetry/*` | 把策略和适配器挂到 seam 上，不需要 import 循环 |

其中有六个是 **waterfall**：`agent/pre-step`、`agent/request`、`llm/stream`，以及 `tools/pre-execute`、`tools/execute`、`tools/post-execute`。waterfall 的监听者必须调用 `next()` 才会把控制权交给下一个；`agent/turn-stopping` 是串行的，没有 `next()`。这解释了为什么一个审批插件能拦住工具调用、但不会把循环改坏——它只是 waterfall 上的一环。

还有一句值得单独抄下来：**Model-visible means logged**。凡是模型能看见的东西，必须能从日志重建；要新增模型可见输入，就必须新增会话事件。

## 五、会话日志：唯一事实来源，以及它的版本迁移

模型看到的历史不是内存里攒出来的，而是 `deriveMessages()` 从只追加日志里**投影**出来的。`assistant/message` 内嵌了产出这段内容的完整流式记录；`assistant/attempt` 记录失败、重试、取消、流错误的尝试，但**不进入**模型历史。fork、resume、转录、遥测、持久化全部从这些已落定的记录派生；唯一例外是 Web UI 的实时增量，它走进程内的 `agent/assistant-stream`——所以进程在落定前硬挂，不会留下持久化的尝试流。

| 版本 | 文件布局 | 规则 |
| --- | --- | --- |
| JSONL v0 | `session.jsonl[.zstd]` | 只读兼容，按迁移链逐级解码 |
| JSONL v1+ | `session.vN.jsonl[.zstd]` | 每个相邻迁移包只负责一步 `vN -> vN+1` |
| 已提交的 generation | 永不重命名、替换、删除 | 写打开时先编码校验，再独占发布新版本文件到旧文件旁边 |

遇到未来版本会**拒绝**打开，而不是猜着读。同理，`KNOWN_SESSION_EVENT_TYPES`（当前 65 个）之外的持久事件，除非事件自带 `ignorable` 标记，否则读取路径拒绝解释——注释里写得很直白：静默跳过必需事件会重建出一个错误的会话。

## 六、Capability seam：换一个 provider，搬走整条工具链

**seam** 被定义成一个可替换能力的三件套：**Service Definition**（声明接口、持有 `ctx.<key>` 与类型词汇的 Cordis Service）、一个或多个 **Service Provider**（实现）、一个或多个 **Consumer**（注入该服务，通常就是模型可见的工具）。官方举的规范例子是 shell：`dsh-shell`（Definition）、`dsh-bash-local` / `dsh-bash-sandbox`（Provider）、`dsh-tool-bash`（Consumer）。

seam 的威力在文件系统和子进程这一对上看得很清楚：两者共享同一个「执行世界」，所以把它们的 provider 指向远端沙箱，Bash、PTY、LSP 会一起搬过去，**不需要给每个 provider 分叉一份代码**。也正因为扩展点全部登记在册，官方能维护一张「新行为该挂哪」的对照表：

| 想做的事 | 挂在哪 |
| --- | --- |
| 加模型供应商 | 在 `ctx.llm` 注册适配器 |
| 加模型可见能力 | 在 `ctx.tools` 注册，schema 自动进入提示词拼装 |
| 加 shell / 终端执行 | 注册 `ctx.shell` / `ctx.terminals` 后端 |
| 拦截请求、工具或回合 | 用对应的 `agent/*`、`tools/*` 事件；`agent/turn-stopping` 停回合 |
| 加文件系统访问或策略 | 注册 `ctx.fs` provider 或监听 `fs/*` |
| 限制子进程 | 用 `ctx.sandbox` 后端，Consumer 在 spawn 前包 argv |
| 给单个会话换能力集 | 组合 agent preset（服务行需要 `isolate` realm） |
| 新增持久会话状态 | 扩展 `SessionEventMap`，从日志渲染与重放 |
| 换会话存储后端 | 实现 `SessionPersistence`（`create`/`open`/`stat`/`list`/`export`） |

## 七、把源码摊开：三个真实片段

**片段一：注册表只借出，不接管。** `packages/core/tools/src/registry.ts` 里 `ToolRegistry` 只有四个方法，每个都返回精确的 disposer：

```ts
export interface ToolRegistry {
  register(tool: ToolDefinition): () => void
  include(registry: Pick<ToolRegistry, 'get' | 'getAll'>): () => void
  get(name: string, scope?: ScopeKey): ToolDefinition | undefined
  getAll(scope?: ScopeKey): readonly ToolDefinition[]
}
```

注释里有一句设计说明：`ctx.tools.execute()` 运行的是选中根的条目，注册表自己不做批量执行。执行与登记分离，注册表就可以被 `include` 成树，而不用变成执行器。

**片段二：execution pipeline 的闸门。** `packages/core/tools/src/pipeline.ts` 的 `prepare()` 里，先过 `tools/pre-execute` waterfall（默认 `allow`），再处理 `ask`（走一次性审批，缺失或无法回答即拒绝），然后跑注册的单调守卫 `checkGuards`：

```ts
const gate = await this.ctx.waterfall(
  carrier, 'tools/pre-execute', exec,
  () => Promise.resolve<PreToolDecision>({ kind: 'allow' }),
)
const askResolution = gate.kind === 'ask'
  ? await this.serviceAsk(exec, gate)
  : { decision: gate, approvalCancelled: false }
const denial = decision.kind === 'allow' ? this.tools.checkGuards(exec) : decision
```

文档里给的完整链路是：`tool/call` 落日志 → `tools/pre-execute` → 单调守卫 → 审批 → `tools/execute`（超时、重试、指标在「around dispatch」这一层包）→ 工具体 → `fs/write-intent` / `fs/edit-intent` 文件守卫 → `projectContent` → `tools/post-execute`（accept / block / replace / 追加 context）→ `finalizeContent` → `tools/result`。每一步都可能抛，抛了就归一到 `isError`，由统一的快照逻辑兜底。

**片段三：一个 step 怎么被拼出来。** `packages/core/agent-loop/src/agent.ts` 的 `preStep()`：claim 输入、快照模型选择、捕获 `ToolStep`、组装系统提示词，然后把控制权交给 `agent/pre-step` waterfall，默认实现把运行时上下文投影进去：

```ts
const claimed = this.inbox.claim(target, position.turn)
const selection = this.model.current()
const toolStep = ToolStep.capture(this.loopCtx.tools, this)
const assembly = await this.loopCtx.systemPrompt.assemble({ ...assembleContextFor(this, signal), modelSelection: selection, toolStep })
const decision = await this.dispatch.waterfall(
  'agent/pre-step', { messages: claimed, ...position, signal, modelSelection: selection },
  (): Promise<PreStepDecision> => {
    const sections = renderContextSections(assembly)
    const context = this.runtimeContext.project(sections)
    return Promise.resolve<PreStepDecision>({
      kind: 'enter',
      messages: context === undefined ? claimed : [...claimed, context],
    })
  },
)
```

三段代码连起来其实是一条线：注册表按作用域提供条目（片段一）→ 执行管道在每个环节给出可拦截的闸门（片段二）→ 循环在开 step 前把「消息 + 系统提示词 + 工具快照」一次性固定下来（片段三）。所以模型选择在 step 预热后就不能在 `agent/request` 里改，改要提前调 `agent.model.select()`——源码里直接抛错，而不是默默生效。

## 八、可复算：四组数字

把仓库里三份生成文件读进来，四组数字都能算出来（脚本对 `packages/README.md`、`known-event-types.ts`、`docs/architecture.md`、`docs/cli-help.md` 做解析，文件取自 master 分支 2026-12-17 的状态）：

```python
import re
from collections import Counter
from pathlib import Path

R = Path("deepseek-harness")   # 仓库根目录

# 1) 包分组：packages/README.md 的分组表
groups = [l.split("|")[1] for l in (R / "packages/README.md").read_text(encoding="utf-8").splitlines()
          if l.startswith("| [`")]
print(f"包分组：{len(groups)} 个")

# 2) 持久会话事件：known-event-types.ts
txt = (R / "packages/core/session/src/known-event-types.ts").read_text(encoding="utf-8")
body = txt.split("KNOWN_SESSION_EVENT_TYPES")[1].split("new Set([")[1].split("])")[0]
events = re.findall(r"'([^']+)'", body)
prefix = Counter(e.split("/")[0] for e in events)
print(f"持久会话事件：{len(events)} 个")
print("前缀最多的五组：", "  ".join(f"{k}={v}" for k, v in prefix.most_common(5)))

# 3) turn flow 伪时序图里出现的事件名
arch = (R / "docs/architecture.md").read_text(encoding="utf-8")
flow = arch.split("## Turn flow")[1].split("```")[1]
print(f"turn flow 去重事件名：{len(set(re.findall(r'[a-z][a-z0-9-]*(?:/[a-z][a-z0-9-]*)+(?:\*)?', flow)))} 个")

# 4) CLI 入口
cli = (R / "docs/cli-help.md").read_text(encoding="utf-8")
print("CLI 入口：", ", ".join("dsh" + e for e in re.findall(r"^## `dsh([^`]*)`", cli, re.M)))
```

```text
包分组：54 个
持久会话事件：65 个
前缀最多的五组： team=5  compaction=4  tool-workflow=4  tool=4  approval=3
turn flow 去重事件名：20 个
CLI 入口： dsh, dsh plugin, dsh acp, dsh cua-mcp, dsh headless, dsh sdk, dsh sdk-minimal, dsh sdk-preset, dsh web
```

四行输出，四件可以下判断的事：

- **54 个包分组、61 个 `packages/` 条目**：说明它不是「一个包解决所有事」的单体，而是按能力族切的模块集合。分组多意味着你要找的扩展点大概率已经有现成目录，而不是只能改核心。
- **65 个持久事件里，`team`（5）和 `compaction`（4）、`tool`（4）是最重的三块**：一个 Agent 框架要落盘的东西，除了对话，还有协作、压缩与工具调用，和「聊天记录 + 工具日志」的朴素想象差得很远。
- **伪时序图里 20 个去重事件名，而持久事件有 65 个**：图里画的只是主链路，真正被日志记住的事实比主线宽得多（审批、压缩、目标、计划、作业、团队都在里面）。读文档时别拿图当全集。
- **9 个 CLI 入口，覆盖 5 种形态**：浏览器 UI（`web`）、单任务无头（`headless`）、编辑器/自动化协议（`acp`）、给 MCP 客户端的 computer use（`cua-mcp`）、以及三种 SDK JSON-RPC 形态（`sdk` / `sdk-minimal` / `sdk-preset`）。同一套插件树被不同壳复用，这也是「一切皆插件」落到接口上的样子。

## 九、怎么跑起来，以及别忽略的边界

仓库 README 给的启动方式就一条 `npx` 命令（默认 `127.0.0.1:3080`，`--no-open` 可以不弹浏览器）；从源码跑则是先装依赖、构建，再走同一个 CLI。下面这些命令抄自 README 与 `docs/cli-help.md`，**我没有在本机跑过**，所以不贴任何「预期输出」：

```bash
# 1) 直接起 Web UI（README 给的方式）
npx @deepseek-ai/dsh web

# 2) 单任务无头执行：答完就退，答案走 stdout，诊断走 stderr
dsh --profile headless "run the tests"

# 3) 往某个 profile 里装插件（转发给 pnpm，首次使用会初始化 profile）
dsh plugin --profile tui add <package>

# 4) 把插件直接拿来当 MCP 服务用：computer use
dsh --profile cua-mcp
```

边界也要说清楚。`SAFETY.md` 的原话是：这是实验性的 developer preview，没有做过安全审计，不能当成安全或可上生产；它能执行模型生成的代码和命令、加载第三方插件、访问网络与凭据。建议用最小权限、尽量放在一次性虚拟机或容器里、给能碰到的文件留备份、插件与配置在放行前先审查。沙箱、审批、权限控制能降低风险，但不保证隔离。仓库自己的 `BENCHMARK.md` 只有一行，指向 Python SDK 的入门文档，**没有公布任何性能或资源数字**——所以这里也没有数据可引用。另外 release 页上 51 个 tag、最新几个全是 rc 预发布（`dsh-v0.3.0-rc.4`，2026-12-17），README 亦明说会有破坏性变更。

## 常见坑

1. **想「改内核」而不是挂插件。** 现象：翻遍 `packages/core` 找入口想加一个钩子。原因：架构里没有特权内核，注册是 effect、卸载即回滚，所谓「内核」只是 `dsh-base` 这一层 bundle。处理：先查文档里「新行为该挂哪」那张表，能注册就不改核心；真要改循环本身，改完得同步更新那张映射表（文档明确说「Changing the loop itself updates this map」）。
2. **把 `plugin` 当普通 profile 名启动。** 现象：`dsh plugin` 没有进到某个 profile，而是进了管理命令。原因：`plugin` 被占用作管理子命令，文档写明「名为 plugin 的 profile 必须写 `--profile plugin`」。处理：启动时显式 `--profile <name>`，管理插件用 `dsh plugin --profile <name> <pnpm 参数>`。
3. **把 UI 的实时事件当成持久记录。** 现象：以为流式片段已经落盘，进程中断后会话里却找不到。原因：`agent/assistant-stream` 是进程内事件，只有 `assistant/message` / `assistant/attempt` 在落定后成为持久事实；进程在落定前硬挂，不留持久尝试流。处理：要活过重载的事实一律落成 session event，UI 增量只当显示用。
4. **手改会话文件名或指望迁移生成新文件。** 现象：把 `session.v1.jsonl` 改名回 `session.jsonl`，或删除旧 generation。原因：v0 是 `session.jsonl[.zstd]`，v1+ 是 `session.vN.jsonl[.zstd]`，已提交的 generation 路径永不重命名、替换、删除；读打开才走内存迁移，写打开才会独占发布新版本文件。处理：交给存储层，不要动文件名。
5. **加了模型可见输入但没定义会话事件。** 现象：重放出来的历史与当次请求不一致。原因：`Model-visible means logged`——模型请求必须能从日志重建，改已有消息内容要注册纯消息投影（`image/offload` 就是唯一需要显式解释器的那个）。处理：先在 `SessionEventMap` 里加事件，再改渲染与重放。
6. **把 rc 当稳定版接生产。** 现象：升级一个 rc 之后插件 API 变了。原因：README 自己写了 developer preview 会有破坏性变更，最新发布是 `dsh-v0.3.0-rc.4`。处理：锁版本、在一次性环境里先试，别把核心工作流绑在未定型的插件 API 上。

## 小结

- 没有特权内核：模型适配器、工具注册表、会话日志、Agent 循环全是 Cordis 插件，注册是 effect，卸载即回滚；`vendor/` 把 Cordis 整棵框架一起锁版本。
- 组合靠 Profile 与 Bundle 两层：`package.json` 的 `dsh.profile` / `dsh.bundle` 声明，`dsh --profile web --dump-config` 把整棵树打印出来，任何一行都能被 patch。
- 一次 turn 的主链路：claim 输入 → 捕获 `ToolStep` 与系统提示词 → `agent/pre-step` → `step/start` → `agent/request` → 冻结模型历史 → 流式请求 → 工具管道 → `step/end`；六个 waterfall 必须 `next()` 才委派，`agent/turn-stopping` 串行无 `next()`。
- 会话日志是唯一事实来源：`deriveMessages()` 从只追加日志投影模型历史，`assistant/attempt` 记失败但不进历史；65 种持久事件，未知类型拒绝解释，版本迁移按 `vN -> vN+1` 逐级组合。
- 扩展点全部登记：9 个 CLI 入口、54 个包分组、一张「新行为挂哪」的映射表；换 fs / subprocess 的 provider，Bash、PTY、LSP 一起搬到远端沙箱。
- 边界：developer preview、无安全审计、无公开性能数据、release 全是 rc —— 这些和架构同样值得记住。

## 延伸阅读

- {% post_link harness-overview %}
- {% post_link agent-loop %}
- {% post_link self-improving-agents-skills %}
- {% post_link agent-sandbox-permissions %}

## 参考资料

- [deepseek-ai/deepseek-harness（GitHub 仓库）](https://github.com/deepseek-ai/deepseek-harness)
- [docs/architecture.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md)
- [docs/agent-lifecycle.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/agent-lifecycle.md)
- [docs/tool-execution-pipeline.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/tool-execution-pipeline.md)
- [docs/glossary.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/glossary.md)
- [packages/README.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/README.md)
- [docs/cli-help.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cli-help.md)
- [SAFETY.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md)

一句话：DeepSeek Harness 的价值不在于又写了一个 Agent 循环，而在于它把循环周围的每一层——适配器、工具、日志、沙箱、审批——都做成了可从配置替换的插件，并且用一张公开的扩展点地图和一份只追加的日志，把「改哪里」和「信什么」这两件事同时讲清楚了。
