# e2e 的 MCP 服务：机制，以及它和 skill、CLI 的分工

写给想让编码 agent（Claude Code、Cursor 这类）用 e2e 操作真实应用的人。内容取自 fork 的源码（`packages/e2e/src/mcp/`、`packages/e2e/src/agent/interactive-step.ts`、`packages/e2e/src/session-tools/`、`packages/e2e/src/cli/`）、官方文档 `docs/reference/mcp.mdx` 和 `docs/coding-agents.mdx`，以及 skill 里的 `skills/e2e/references/mcp.md`。机制部分的源码是 2026-12-11 读的，当时是 0.27.0 之前的上游代码，项目里装的 0.26.1 核对过是同一套机制。例子来自抖音"暂存草稿"那个项目，背景见 [douyin-draft-e2e-plan.md](douyin-draft-e2e-plan.md)。

三个问题各一节。第 1 节讲这台服务的机制，以及它是不是专门为"先探索、后写代码"准备的。第 2 节讲项目里已经有 skill 了，为什么还需要它。第 3 节讲它和 CLI 怎么分工，为什么不做成一条条 CLI 命令。第 4 节是 2026-12-12 合并上游之后，主分支和 0.26.1 的差别。

## 1. 机制

它的主用途就是这个场景。只有一点和"先探索、后写代码"的说法不同：它设计的工作流是"边走边写"，不是"先探索完、回来再写"。它底下的机制本身是通用的。

### 一张图

```
Claude Code 这类编码 agent（大脑在外面）
  │  MCP，走 stdio
  ▼
e2e mcp：固定 4 个工具 open_session / tools / call / close_session
  │  call {tool: "tap", args: {target: "n42"}}
  ▼  排队，一次执行一个
一步特殊的 agent.act：执行器不是模型，而是 session-host
  │  和模型走同一个动作接口
  ▼
attempt → 引擎 → 浏览器
```

1. **对外只有 4 个工具。** 能做的动作（`observe`、`tap`、`type`、`locate`、`run_code`、`screenshot` 等）放在一个"目录"里，通过 `call` 调用。原因是这套动作取决于会话打开的引擎和配置，web 和手机的动作不一样，固定的工具列表不用跟着变。

2. **一个会话就是一次 attempt，外加一步"大脑被换掉"的 `agent.act`。** `open_session` 读项目的配置、启动引擎，然后开一步 act，执行器换成 `session-host`。源码注释的原话是："only the brain is the host instead of a model"（`packages/e2e/src/agent/interactive-step.ts:8`）。

3. **每次 `call` 排队进这一步执行**，按顺序，一次一个。所以每个动作都受测试的规则约束：节点 id 只认最新一次观察，密钥只能经 `type_secret` 填且值不回传，截图打码，动作失败返回和测试一样的错误码。

4. **目录就是模型在 `agent.act` 里拿到的那套工具**，描述和参数定义是同一份，只是这次由编码 agent 来读。

### 为"写测试"加的部分

这几样模型用不到，是专门给编码 agent 的：

- 每个动作返回一行 `Test line:`，也就是重复这个动作的测试代码。`locate` 返回该写的 `screen.*` 调用，或者测试会报的错。
- `run_code` 直接在会话里跑测试代码，和测试体拿到同样的对象，通过的行进入草稿。
- `test_lines` 把这些行按顺序拼成一份草稿测试体。
- `open_session {test: "tests/x.e2e.ts:12"}` 先把测试跑到失败的地方停下，让人在那个画面上找对的控件。
- 服务器自带写测试的指南（`e2e://guide/...`），并在给 agent 的说明里要求它写测试前先读。

它的工作流规定在 `skills/e2e/references/mcp.md` 里："Do not walk the whole flow first and write the test from memory afterwards"，每走完一屏就把这一屏的步骤写进文件。

### 和缓存、模型的关系

会话本身不调模型，也不走回放缓存，做的事不算测试结果。只有它替人跑的那个测试会读写缓存。缓存的机制见 [cache.md](cache.md)。

### 通用机制的一种用法

同一个执行器接口上还有三种"大脑"：内置的模型循环、决策模型执行器、ACP 执行器。MCP 会话是其中一种，所以它也能只用来操作应用，比如录一段 bug 的视频，不写任何测试。

### 对照抖音项目的阶段 3

那个项目只用了它"探索"的那一半：逐屏 `observe`，记下控件名字，测试是事后照笔记写的。设计里的用法是每走一步就抄一行 `Test line:` 进文件。

## 2. 已经有 skill 了，为什么还需要 MCP 服务

因为两个东西管的事不同：skill 是说明书，MCP 服务是手和眼。skill 告诉 agent 怎么写 e2e 的测试，但它是一段文字，agent 读完之后既看不到真实页面，也点不了任何东西。MCP 服务才是 agent 真正碰到应用的通道。

**没有 MCP 服务，agent 也能写测试，只是慢。** 它只能读应用源码，猜控件叫什么名字，把测试写出来，跑一遍，失败了读 trace，再改。官方文档 `docs/coding-agents.mdx` 有一张表对比：

| 任务 | 没有 `e2e mcp` | 有 `e2e mcp` |
|---|---|---|
| 写测试 | 猜定位器，跑，失败，再猜 | 走一遍流程，边走边写，每一行都在会话里试过 |
| 修失败的测试 | 把流程重新点一遍 | 把测试跑到失败的地方停下，在那一屏上改 |
| 复现一个 bug | 从代码里猜 | 在应用里照着步骤走 |
| 给 PR 展示改动 | 用文字描述 | 录一段视频 |

**为什么不用别的浏览器工具代替。** 别的浏览器工具也能看页面、操作页面。但它们读到的是各自的那一份页面快照，匹配规则也和 e2e 的定位器不是一套。e2e 的测试用的是引擎自己的语义树，按角色、名字、文字找控件。MCP 会话给 agent 看的就是测试将看到的那棵树，`locate` 跑的也是测试用的同一套匹配。

抖音项目里有一件事可以说明这个差别。测试按合集名用 `getByText` 找选中的合集，下拉列表收起之前它匹配到 2 个节点，测试写好之后跑了一遍才报 `LOCATOR_AMBIGUOUS`。按 `locate` 的行为，在会话里先试一次，写进文件之前就能看到它匹配了 2 个节点。不过那一屏当时没有用 `locate` 试过，这一句是按文档说的。

**两者是配套的。**

- skill 里有一个专题 `references/mcp.md`，就是这台服务器的用法说明。
- 服务器反过来把 skill 当资源提供（`e2e://guide/...`），只有服务器、没装 skill 的客户端也能读到。
- `e2e init` 两样一起装。抖音项目里，skill 在 `.claude/skills/e2e/` 和 `.agents/skills/e2e/`，服务器的注册在 `.mcp.json`。

**它不是必需的。** skill 自己就规定了失败的测试先看终端输出和 trace，不要动不动回到 MCP 里把流程重走一遍。MCP 适合四种情况：

- 第一次接触一个不熟悉的页面或流程。抖音项目的阶段 3 侦察就是这种。
- 写之前想确认某个定位器或某行代码。
- 想直接跳到失败的那一屏。
- 不写测试，只想操作应用，比如复现 bug、录视频。

## 3. 和 CLI 怎么分工，为什么不做成一条条 CLI 命令

它已经在 CLI 里了。`e2e mcp` 就是 CLI 的一个子命令，和 `e2e run`、`e2e list` 写在同一张命令表里（`packages/e2e/src/cli/index.ts:635`），同一个包，同一个可执行文件。

所以真正的问题是：为什么不做成 `e2e observe`、`e2e tap n42` 这样执行完就退出的命令。因为这两类东西的形态不同。CLI 命令执行完就退出，结果留在磁盘上；MCP 服务是一个一直开着的进程，手里握着一个活着的页面。

### 分工

| 事情 | 谁做 |
|---|---|
| 跑测试套件，出报告和退出码，给 CI 用 | `e2e run` |
| 建项目、列测试、管缓存、体检、登录 | `init`、`list`、`cache`、`doctor`、`login` |
| 给一个目标，让模型自己探索应用 | `e2e explore` |
| 让编码 agent 在真实页面上一步一步操作 | `e2e mcp` |
| 调试时单步控制一个运行 | 两者都能，见下文 |

前两行是"一次做完就退出"的事，用不着保持页面。后三行都要操作活的应用，区别在大脑是谁：

- **`e2e run` 里的 `agent.act`**：模型在运行器里面，动作会被录制和回放。
- **`e2e explore`**：也是模型在运行器里面，但不写测试文件，只给目标。它用的是和 `agent.act` 相同的模型、工具和规则（`docs/explore.mdx`）。
- **`e2e mcp`**：大脑是外面的编码 agent，不需要模型。

### 为什么不做成一条条 CLI 命令

这三条是从代码结构里读出来的，作者没有在文档里逐条解释。

**会话必须有一个一直开着的进程来保存它。** 一个会话里，页面是开着的，节点编号只对最新一次观察有效，动作排着队，草稿测试行一条条攒着，这些都在内存里。一条命令一个进程的话，每点一下都要重新启动浏览器、重新打开页面、重新观察一遍，`#n42` 这样的编号没法跨命令使用。

**编码 agent 说的是 MCP，不是 shell。** 走 MCP，agent 拿到的是带参数定义的工具列表、结构化的返回结果和截图，还能取消一次调用。走 CLI，agent 只能执行 shell 命令再解析文字输出，在很多客户端里每一条都要过一次权限确认。

**工具列表取决于会话。** web 和手机的动作不一样，项目还能加自己的工具。agent 要等 `open_session` 之后，才拿到这次会话的工具目录。

### 两者交接的地方

需要跨进程的地方，框架用的正是 CLI 的做法。`e2e run --step` 把测试放在后台进程里跑，之后用 `e2e run --step next` 这样的命令去驱动它，命令和进程之间走一个套接字（`packages/e2e/src/cli/step-control.ts:1`）。MCP 的 `open_session {attach}` 连的是同一个套接字。

反过来，MCP 不负责跑测试。skill 规定测试用 `npx e2e run` 跑，MCP 只在需要停到某一屏去看的时候才出手。

## 4. 上游主分支和 0.26.1 的差别

2026-12-12 fork 合并了上游 129 个提交（到 `55085b7f8`，e2e 的版本号还是 0.26.1，下面这些要等 0.27.0 发布）。机制没有变：还是 4 个固定工具，会话还是一步由 `session-host` 执行的 act，每个调用排队执行，会话不调模型也不走缓存。变的是三处周边。每一条都是对着上游的改动读出来的，没有在主分支上实测。

- **`run_code` 里多了一个 `context`。** 引擎的成员平铺在它上面，比如 `context.cookies()`、`context.setLocale()`。`browser`、`device`、`desktop`、`electron` 这些名字还能用，已经标成弃用。
- **服务器自己的说明里多了"操作桌面应用"。** 没有项目也能开会话：`open_session {engine: "@e2e-dev/desktop", app: {bundleId: "…"}}`，另配了一个 `desktop-computer-use` 技能。第 1 节说它是通用机制的一种用法，上游自己把它往这个方向用了。
- **`--headless` 正式弃用。** 它现在什么都不做，只打一条警告。会话默认就是无界面的。

## 5. 源码索引

| 文件 | 管什么 |
|---|---|
| `packages/e2e/src/mcp/server.ts` | MCP 服务器本体：4 个固定工具，把 skill 当资源提供，客户端断开时关掉所有会话 |
| `packages/e2e/src/mcp/session.ts` | 会话：打开一次 attempt，在它上面开一步由外部驱动的 act，`call` 排队进去执行 |
| `packages/e2e/src/mcp/sessions.ts` | 同时开着的会话，数量上限 |
| `packages/e2e/src/mcp/default-engine.ts` | 没有配置文件时，按包名找引擎 |
| `packages/e2e/src/mcp/step-attachment.ts` | 附着到一个暂停中的测试 |
| `packages/e2e/src/agent/interactive-step.ts` | 那一步特殊的 act：执行器是 `session-host`，排队执行提交进来的每个调用 |
| `packages/e2e/src/session-tools/tools.ts` | 从模型的 AI SDK 工具到 MCP 的 `call` 之间的桥 |
| `packages/e2e/src/session-tools/run-code.ts` | `run_code`：在会话里跑测试代码 |
| `packages/e2e/src/session-tools/code-recorder.ts` | 把 `run_code` 里跑过的每个调用记成测试行 |
| `packages/e2e/src/cli/index.ts` | CLI 的入口，`mcp` 是其中一个子命令 |
| `packages/e2e/src/cli/step-control.ts` | `e2e run --step`：测试在后台进程里跑，命令通过套接字驱动它，MCP 附着时连的也是它 |

文档方面，完整的行为在 `docs/reference/mcp.mdx`，给 agent 的工作流在 `skills/e2e/references/mcp.md`，"没有它和有它"的对比在 `docs/coding-agents.mdx` 的 "Let the agent use the app" 一节。
