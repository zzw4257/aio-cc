# 04. Claw Code 重构与演进

## 4.1 先给结论

- `代码证据`：`claw-code-main/` 同时保留 Python 目录树与 Rust workspace。
- `仓库文档自述`：顶层 `README.md` 仍然强调 Python-first、clean-room 与可读性叙事。
- `仓库文档自述`：`rust/README.md` 已把 Rust workspace 写成当前主产品面。
- `仓库文档自述`：`PARITY.md` 仍把 Rust 描述为存在大量缺口的状态。
- `代码证据`：Rust 代码里已经存在 `PluginManager`、hook 执行、slash command 处理、`GlobalToolRegistry`、prompt builder、permission policy 等关键实现。
- `基于证据的推断`：Claw Code 的变化不是简单“把 Python 改写成 Rust”，而是经历了“镜像/移植工作台 -> 兼容抽象 -> Rust 主实现产品化”的边界重构。

## 4.2 Python-first 叙事层

### 4.2.1 README 说了什么

- `仓库文档自述`：顶层 `README.md` 仍然把项目描述为面向 Claude Code 的 clean-room、Python-first、可研究可重组版本。
- `基于证据的推断`：这个叙事在项目早期很合理，因为 Python 更适合快速把泄漏后的结构、清单、命令镜像、工具镜像和查询层先搭出来。

### 4.2.2 Python 快照面实际是什么

- `代码证据`：`src/` 下面有 30 个一级子目录与 66 个 `.py` 文件。
- `代码证据`：存在 `src/reference_data/commands_snapshot.json` 与 `src/reference_data/tools_snapshot.json`，分别记录 207 个命令条目与 184 个工具条目。
- `代码证据`：`src/tools.py` 与 `src/commands.py` 的核心职责是围绕 snapshot JSON 构建镜像模块、索引与 shim。
- `代码证据`：`src/port_manifest.py` 与相关测试表明，这里有明显的 porting workspace/manifest 思维。
- `代码证据`：`src/query_engine.py` 更像摘要、查询和模拟性 runtime 层，而不是完整的 Claude Code 等价执行时。
- `基于证据的推断`：Python 面的核心价值不在“完整复刻原产品运行时”，而在“把泄漏出来的结构整理成一个可搜索、可移植、可验证的工作台”。

### 4.2.3 为什么这一步很关键

- `基于证据的推断`：如果没有 Python 叙事层，项目很容易直接坠入“大而杂的 Rust 重写”。
- `基于证据的推断`：Python 层实际起到三个作用：
  - 把恢复版结构标准化
  - 提供面向研究与 porting 的索引面
  - 为后续 Rust 抽象边界提供基线数据

## 4.3 Rust 主产品层

### 4.3.1 workspace 不是单 crate，而是产品边界重切

- `代码证据`：`rust/Cargo.toml` 定义了 9 个 crate：`api`、`claw-cli`、`commands`、`compat-harness`、`lsp`、`plugins`、`runtime`、`server`、`tools`。
- `基于证据的推断`：这说明 Rust 不是“把 Python 目录原样搬过去”，而是先重新决定产品边界，再围绕这些边界落 crate。

可以把它们理解成下面这套职责切分：

| crate | 主要角色 |
| --- | --- |
| `claw-cli` | 命令行入口、交互循环、用户可见行为面 |
| `runtime` | 对话、prompt、permission、hooks、session、sandbox、usage 等运行时核心 |
| `tools` | 工具规范、工具注册、执行器、子 agent 工具执行 |
| `commands` | slash command 注册与具体处理逻辑 |
| `plugins` | plugin manifest、permissions、hooks、tools、commands、lifecycle |
| `api` | provider/API 客户端与对外接口抽象 |
| `server` | 服务端/远程承载面 |
| `lsp` | 编辑器与语言服务承载面 |
| `compat-harness` | 与既有 harness 语义对齐的兼容层 |

### 4.3.2 Rust 代码现状已经超过“纯占位”

- `代码证据`：`claw-cli/src/main.rs` 已直接引用并调用 `handle_agents_slash_command`、`handle_plugins_slash_command`、`handle_skills_slash_command`、`PluginManager`、`PermissionPolicy`。
- `代码证据`：`commands/src/lib.rs` 中明确存在这些 slash command handler，并带测试覆盖。
- `代码证据`：`runtime/src/lib.rs` 暴露 `config`、`conversation`、`hooks`、`mcp`、`oauth`、`permissions`、`prompt`、`remote`、`session`、`sandbox`、`usage` 等模块。
- `代码证据`：`runtime/src/conversation.rs` 中实际调用 `run_pre_tool_use` 与 `run_post_tool_use`。
- `代码证据`：`plugins/src/lib.rs` 同时包含 `permissions`、`hooks`、`tools`、`commands`、`PluginManager`、生命周期与聚合逻辑。
- `代码证据`：`tools/src/lib.rs` 里存在 `GlobalToolRegistry`、`mvp_tool_specs()`、plugin tool 聚合、`SubagentToolExecutor`。
- `基于证据的推断`：就当前快照而言，Rust 已经不是“未来计划”，而是带核心执行骨架的主实现。

### 4.3.3 这不是简单换技术栈

真正发生变化的是职责重分配：

1. Python 的“镜像/查询/porting workspace”职责，被 Rust 里的“运行时、工具注册、插件、命令、兼容 harness”重新拆分。
2. Claude Code 原有的跨层语义，被 Rust 抽成更稳定的 crate 边界。
3. 原本可能散落在文档或镜像层的能力，被收束成可运行的 CLI 与 runtime 主体。

- `基于证据的推断`：从工程角度看，这更像一次产品内核重写与架构重组，而不是语言替换。

## 4.4 权限、hook、插件三条主线的再组织

### 4.4.1 权限模型被收束

- `代码证据`：`runtime/src/permissions.rs` 采用较收束的 `PermissionMode`，包括 `ReadOnly`、`WorkspaceWrite`、`DangerFullAccess`、`Prompt`、`Allow`。
- `基于证据的推断`：相比 Claude Code TS 侧更细碎的多模式体系，Rust 版看起来在做“保留核心语义、压缩产品模式数量”的收束。

### 4.4.2 hook 从“解析”走向“执行”

- `代码证据`：`runtime/src/hooks.rs` 提供 `run_pre_tool_use` 与 `run_post_tool_use`。
- `代码证据`：`runtime/src/conversation.rs` 在真实工具执行链里调用了这些 hook。
- `基于证据的推断`：这说明 hook 不再只是配置占位，而是进入 runtime 主循环。

### 4.4.3 plugin 从“缺失面”走向“产品面”

- `代码证据`：`plugins/src/lib.rs` 有聚合 hooks、聚合 tools、校验 hook/tool 路径、生命周期执行与 `PluginManager`。
- `基于证据的推断`：至少在当前快照里，plugin 已不该再被描述成“几乎不存在”。

## 4.5 为什么 `PARITY.md` 与 `rust/README.md` 会口径冲突

- `仓库文档自述`：`PARITY.md` 仍然强调 Rust 存在大量能力缺口。
- `仓库文档自述`：`rust/README.md` 则把 Rust workspace 描述成更靠近当前主产品面的实现。
- `代码证据`：Rust 代码现状已经包含 plugin、hook 执行、slash commands、tool registry、prompt builder、permission policy 等能力。
- `基于证据的推断`：最合理的解释不是“谁写错了”，而是这两份文档对应的是不同时间切片。

更具体地说：

1. `PARITY.md` 更像是 Rust 还处于追平阶段时写下的差距清单。
2. `rust/README.md` 更像是 Rust 主实现已经成形后，用来对外说明当前产品面。
3. 当前本地快照处在二者之间更靠后的位置，所以会看到文档口径滞后。

## 4.6 用远端元数据补足演进链

### 4.6.1 `2026-04-01` 的 release 合流

- `代码证据`：远端 `main` 当前指向提交 `95e1290d23d4edd8a9b5ceeccee98f539b3ecb63`，提交信息为 `merge: release/0.1.0`。
- `基于证据的推断`：这说明 Rust 主产品线至少已经进入一次正式发布叙事，而不是纯实验分支阶段。

### 4.6.2 `dev/rust` 无共同祖先

- `代码证据`：`main...dev/rust` 比较返回 `No common ancestor between main and dev/rust.`
- `基于证据的推断`：这是一个异常但很有信息量的事实，通常意味着历史上发生过仓库重置、迁移、拆仓再并、或不同演进线后期接合的情况。
- `基于证据的推断`：因此不能把“顶层 README 的 Python-first 叙事”线性理解成“main 从头一路演化到当前 Rust”；中间很可能有仓库层面的重组织。

### 4.6.3 `rcc/*` 系列分支体现的是按能力面推进

- `代码证据`：已知分支包含 `rcc/api`、`rcc/cache-tracking`、`rcc/cli`、`rcc/cost`、`rcc/doctor`、`rcc/git`、`rcc/grok`、`rcc/hook-pipeline`、`rcc/hooks`、`rcc/image` 等。
- `基于证据的推断`：这类命名方式说明 Rust 重构并不是一次“大爆炸式重写”，而是沿着 API、缓存、CLI、成本统计、hook pipeline 等能力面拆分推进。

## 4.7 当前快照下最值得强调的变化

### 4.7.1 从“结构镜像”转向“运行时内核”

- `基于证据的推断`：Python 层强在镜像、索引、清单与查询；Rust 层强在 runtime、tool executor、plugin lifecycle 与 CLI 承载。

### 4.7.2 从“按原目录理解”转向“按产品边界理解”

- `基于证据的推断`：Rust crate 切分意味着研究者不该再只盯着 Claude Code 原本的目录影子，而要理解新的运行时边界是如何被重新定义的。

### 4.7.3 从“追平 Claude Code”转向“建立自己的产品骨架”

- `基于证据的推断`：`compat-harness`、`server`、`lsp`、plugin manager、hook pipeline 这些名字表明，Claw Code 不只是想复写 Claude Code，而是在搭自己的可扩展产品骨架。

## 4.8 小结

- `基于证据的推断`：Claw Code 的重构史更像三段式：
  - 先把泄漏恢复后的结构变成 Python 工作台与 clean-room 叙事。
  - 再把 Claude Code 的核心语义抽成 Rust crate 边界。
  - 最后沿能力面分支推进，再通过 release 合流把 Rust 推到主产品面。
- `基于证据的推断`：因此研究 Claw Code 时，最该避免的误读就是“只是换了技术栈”。真正变化的是产品骨架、策略层位置、兼容层设计与未来扩展面。
