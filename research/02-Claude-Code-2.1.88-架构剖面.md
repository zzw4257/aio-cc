# 02. Claude Code 2.1.88 架构剖面

## 2.1 总体判断

- `代码证据`：Claude Code `2.1.88` 恢复版至少包含 184 个工具文件、207 个命令文件、4 个工具服务编排文件、24 个权限文件、2 个沙箱文件、20 个技能文件、2 个插件文件。
- `基于证据的推断`：这不是一个“几个 prompt 加几个 shell 命令”的轻脚本，而是一个分层明显的 agent CLI 平台。
- `基于证据的推断`：其主干可以概括为“入口层 -> 命令层 -> 工具体系 -> 服务编排层 -> 权限与沙箱层 -> 传输/结构化 IO -> 会话/压缩/成本控制层”。

```mermaid
flowchart LR
    A["entrypoints/cli.tsx"] --> B["commands.ts 与 slash command 入口"]
    B --> C["Tool 定义层"]
    C --> D["services/tools/toolExecution.ts"]
    D --> E["services/tools/toolOrchestration.ts"]
    E --> F["permissions + sandbox"]
    E --> G["hooks + telemetry + storage"]
    B --> H["structuredIO / remoteIO"]
    B --> I["session/history/cost/compaction"]
    B --> J["skills / plugins / MCP"]
```

## 2.2 入口层与 CLI 组织方式

- `代码证据`：`src-extracted/src/entrypoints/cli.tsx` 是主要 CLI 入口。
- `代码证据`：入口层大量使用动态 `import()`。
- `基于证据的推断`：动态加载不是单纯代码风格选择，而是明显服务于 fast path、按需加载、模式切换与能力门控。

这里可以看到三个产品判断：

1. 启动路径尽量短。
2. 非主路径能力按需装载。
3. CLI 不是一个单模式入口，而是承载交互式、结构化输出、远程控制等多条运行路径。

## 2.3 命令层

- `代码证据`：`src-extracted/src/commands.ts` 是命令注册与分发的重要汇聚点。
- `代码证据`：`commands/` 目录达到 207 个文件，说明 slash command 与相关命令能力已经形成独立子系统，而不是零散散落在 UI 里。
- `基于证据的推断`：命令层承担的不是简单字符串分发，而是把“用户交互面”与“底层工具、会话、配置、权限、模式切换”连接起来的 orchestration 入口。

命令层的工程意义在于：

- 把可见的用户动作标准化。
- 让工具调用不直接暴露给顶层 UI。
- 为权限模式、plan mode、会话持久化与远程 IO 提供统一接入点。

## 2.4 工具体系不是平铺列表，而是双层结构

### 2.4.1 第一层：工具定义层

- `代码证据`：`src-extracted/src/Tool.ts` 定义了工具的统一抽象。
- `代码证据`：`tools/` 目录下存在 184 个文件，覆盖 Bash、PowerShell 及其它多类工具。
- `基于证据的推断`：Claude Code 把“工具是什么”与“工具怎么被调度、审批、并发、记账”拆开了。

### 2.4.2 第二层：工具服务与编排层

- `代码证据`：`src-extracted/src/services/tools/toolExecution.ts` 与 `toolOrchestration.ts` 是工具执行与编排的核心服务。
- `代码证据`：`runTools()` 会基于并发安全性对工具调用做批处理分组，读类工具可并发，写类工具倾向串行。
- `基于证据的推断`：这是一个典型的“产品化 agent runtime”特征。系统并不相信所有工具调用都能无脑并发，而是把副作用、顺序性与审批放进调度器语义。

### 2.4.3 这套双层结构的意义

- `基于证据的推断`：如果只有工具定义层，系统容易退化成“LLM 直接调用一堆 function”。
- `基于证据的推断`：引入服务编排层后，Claude Code 才能统一处理以下横切关注点：
  - 权限审批
  - Hook
  - 并发批次
  - telemetry
  - 存储与 transcript
  - 错误恢复
  - 会话一致性

## 2.5 权限层

- `代码证据`：`utils/permissions/` 共有 24 个文件，核心文件包括 `permissions.ts`、`PermissionMode.ts`、`dangerousPatterns.ts`。
- `代码证据`：已确认的权限模式至少包括 `default`、`plan`、`acceptEdits`、`bypassPermissions`、`dontAsk`，并存在 ant-only 的 `auto` 语义。
- `代码证据`：`sdk-tools.d.ts` 暴露了与 permission、plan、worktree、sandbox 相关的接口边界。
- `基于证据的推断`：权限不是“提示模型谨慎一点”的软约束，而是工具运行栈中的正式策略层。

这层设计有两个明显特征：

1. 权限模式本身就是产品模式。
2. 工具审批逻辑和路径/命令分类器深度耦合。

## 2.6 沙箱层

- `代码证据`：`utils/sandbox/sandbox-adapter.ts` 把 Claude Code 配置转换为 `@anthropic-ai/sandbox-runtime` 需要的规则。
- `代码证据`：其处理范围不只是“是否启用沙箱”，还包括 path 规则、read/write 目录、network/domain、managed policy、worktree 主仓库写权限等。
- `基于证据的推断`：这说明沙箱在 Claude Code 里是适配层，而不是一个布尔开关。

换句话说，Claude Code 的“安全运行面”至少由三层共同组成：

- 权限模式决定原则上允许到什么程度。
- 命令分类器决定当前调用的风险画像。
- 沙箱适配器决定实际在 OS 或执行环境里施加什么隔离。

## 2.7 MCP、skills、plugins 的位置

- `代码证据`：恢复树中存在 `skills/`、`plugins/` 以及与 MCP 相关的代码路径。
- `代码证据`：`skills/loadSkillsDir.ts` 负责技能目录加载，`plugins/builtinPlugins.ts` 与 `services/plugins/pluginOperations.ts` 负责内建插件与插件操作。
- `基于证据的推断`：这些能力不是“后面随便接了几个扩展点”，而是被纳入了系统 prompt、工具权限、命令面与会话行为的正式体系。

它们的关系可以简单理解为：

- skills 偏本地任务知识与流程模板。
- plugins 偏宿主能力扩展与生命周期接入。
- MCP 偏外部能力接入协议。

## 2.8 远程与结构化 IO

- `代码证据`：`cli/structuredIO.ts` 与 `cli/remoteIO.ts` 明确存在。
- `基于证据的推断`：Claude Code 并不把自己限定为“只在一个交互式终端里工作”的工具，而是从架构上预留了结构化输入输出和远程 transport 的接口面。

这对后续产品化非常关键，因为它意味着：

- 可以把 CLI 与 UI 解耦。
- 可以把 agent runtime 嵌到别的宿主。
- 可以把结果序列化为程序可消费格式，而不只是文本。

## 2.9 Session、history、cost、compaction

- `代码证据`：`utils/sessionStorage.ts`、`utils/planModeV2.ts`、prompt 常量相关文件、缓存文件都指向独立的会话与上下文管理体系。
- `代码证据`：`sessionStorage.ts` 处理 transcript、session、worktree 等持久化信息。
- `基于证据的推断`：Claude Code 已经把“上下文是稀缺资源”当成第一类工程问题来处理，而不是到 token 爆了才补救。

这里至少有四个子主题：

1. transcript 如何持久化。
2. 历史如何压缩或总结。
3. worktree / session 如何关联。
4. 成本与统计如何进入产品反馈回路。

## 2.10 提示词工程不是一份 prompt

- `代码证据`：`constants/prompts.ts` 与 `constants/systemPromptSections.ts` 共同构成系统提示词主骨架。
- `代码证据`：存在 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`。
- `代码证据`：section 具备缓存与 cache break 机制。
- `代码证据`：`planModeV2.ts` 参与模式切换。
- `基于证据的推断`：Claude Code 的 prompt engineering 是“分段常量 + section builder + 模式切换 + 工具提示 + 计划模式”共同组成的系统，而不是一整段写死的 system prompt。

这很重要，因为它解释了为什么 Claude Code 的行为稳定性并不只来自模型本身：

- 一部分来自模式化提示词装配。
- 一部分来自工具权限与服务编排。
- 一部分来自 session/history/compaction 管理。

## 2.11 特色实现

### 2.11.1 工具与服务编排分层

- `基于证据的推断`：最值得强调的特色不是“工具数量多”，而是工具层上方还有一个服务编排层，负责把工具变成可控 runtime。

### 2.11.2 权限、审批、沙箱、worktree、subagent 一体化

- `代码证据`：`sdk-tools.d.ts` 中已能看到子 agent 模式、`worktree` 隔离与沙箱相关接口。
- `代码证据`：该类型边界还能看到子 agent 可显式指定 `mode`，隔离方式可声明 `isolation?: "worktree"`，Bash 相关调用还暴露了 `dangerouslyDisableSandbox` 之类高风险开关。
- `基于证据的推断`：Claude Code 不是先做 agent、再事后补安全；它更像把“受限代理执行”当成最初设计中心之一。

### 2.11.3 Prompt 是系统的一层，不只是文字资源

- `代码证据`：系统 prompt 的分段、动态边界、缓存、plan mode 配合，都说明 prompt 被工程化了。
- `基于证据的推断`：这也是它比简单 shell agent 更稳定的关键原因之一。

## 2.12 效率、缓存与成本控制

### 2.12.1 启动与读取效率

- `代码证据`：CLI 入口的大量动态 `import()` 有助于降低冷启动路径负担。
- `代码证据`：`utils/fileReadCache.ts` 使用基于 `mtime` 的文件读取缓存。
- `代码证据`：`utils/completionCache.ts` 提供 shell completion 缓存。

### 2.12.2 工具执行效率

- `代码证据`：`toolOrchestration.ts` 通过按副作用与并发安全性分批执行工具，避免所有调用都串行。
- `基于证据的推断`：这种 orchestration 既提升吞吐，也降低了因乱序写入带来的副作用风险。

### 2.12.3 上下文与 token 效率

- `代码证据`：sessionStorage、plan mode、prompt sections、compaction/summarization 相关路径共同出现。
- `基于证据的推断`：Claude Code 在成本控制上的思路不是单点优化，而是“缓存 + 分层 prompt + 会话压缩 + 模式切换”的组合拳。

## 2.13 可以怎么理解它的整体项目框架

如果把 Claude Code `2.1.88` 还原为一个高层项目框架，它大致是这样：

1. CLI 入口负责选择运行模式与加载路径。
2. 命令层把用户意图变成可调度动作。
3. 工具定义层提供能力单元。
4. 服务编排层负责执行、并发、审批、Hook 与记录。
5. 权限与沙箱层限制副作用边界。
6. prompt 与 plan mode 层塑造代理行为框架。
7. session/history/cost/compaction 层控制长期运行质量。
8. skills/plugins/MCP/remote IO 负责扩展与对外连接。

- `基于证据的推断`：它本质上是一个“受策略保护的多工具代理 runtime”，而不是一个把聊天模型塞进终端的薄包装。
