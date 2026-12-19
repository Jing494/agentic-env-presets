# 通用 Agent 环境预设

两套预设：工具与策略和官方 **Standard**、**PTC** 逐项一致，只改一件事——系统提示词
描述一个中性的 *agent 编码环境*，而不是报出 harness 的品牌名。

新建会话时选 `标准模式（中性环境）`（`standard-env`）或 `PTC 模式（中性环境）`
（`ptc-env`）。已存在的会话保持它启动时的预设不变。

为什么要这么做？品牌文本不是中性的：它会给模型预设环境假设、漏进回答，做评测
或横向对比时还会让环境成为没被控制的变量。这两套预设把这个变量去掉；把配置
分享给别人时，也不会暴露底层用的什么。

## 安装

任选一种——没有构建步骤、没有原生依赖、没有安装脚本。

```sh
# 从 npm 安装（推荐）——钉版本的写法：dsh-agentic-env-presets@1.4.0
dsh plugin --profile web add dsh-agentic-env-presets

# 从 GitHub 安装（跟踪默认分支，会带上尚未发布的提交）
dsh plugin --profile web add https://github.com/Jing494/agentic-env-presets

# 从本地检出安装，link 方式适合边改边看
dsh plugin --profile web add link:/path/to/agentic-env-presets
```

也可以直接用本页的安装框。它只接受三种形态：**npm 包名**
（`dsh-agentic-env-presets`，可加 `@1.4.0`）、**GitHub 仓库地址**
（`https://github.com/Jing494/agentic-env-presets`）、或**绝对本地目录路径**。

它**不接受** npm 网页地址（`https://www.npmjs.com/package/…`）、整条命令行
（`dsh plugin add …`）、裸的 `owner/repo`、以及相对路径。

装完这样确认，输出应为 `2`：

```sh
dsh --profile web --dump-config | grep -c env-identity
```

加载不了的 bundle 会在启动时被跳过并打印原因，profile 本身照常启动。

## 它做了什么

预设改不了**部署级**的 `includeHarnessIdentity` 开关，也不该去全局改写框架的提示词
字符串——那会污染其他所有会话。预设能做的是**在自己的作用域内**注册提示词 section；
而注册表的分层结构**按名字索引**，所以同名注册会**遮蔽**全局的那一条，且只作用于
本预设的 agent。

七层，按优先级：

1. **换身份句** —— 在 preset scope 内重新注册 `harness:identity`。
2. **静默 harness 维护段落** —— 把 `harness:source` 和 `app:web-surface`（section 与
   runtime context 两半）注册为空串。
3. **遮蔽运行时上下文** —— 包装注册在 **agent 自己的层**，`text` 每次先解析「当前赢下
   这个名字的 provider」再擦洗。循环会在 waterfall **之后**调 `refreshContext()` 重解
   provider，只有这样做才能盖住那一步。包装必须放 agent 层而不是预设层：在预设层注册
   这个名字等于**占用**它，同预设里声明同一名字的兄弟行随后会以
   `already registered in this scope` 激活失败，而**一行失败就让整个预设不可用**、
   所有新会话被拒。这个形状恰恰是标准的：`dsh-base` 挂全局 `tool-subagent`，每个预设
   又都重新声明一遍。本预设**自己那层**里的 provider 则改为原地改 `text`——同样的理由：
   在那层重注册赢不了。另外包装是**每次解析当前赢家**而不是闭包快照，否则 provider 被
   dispose 后同名重注册，新文案永远到不了模型。
4. **遮蔽工具描述** —— 继承来的工具用同名再注册；**本预设自己那层**里的工具改为原地
   重写。DSH 0.3 移除了 `tools.view()`，并把工具执行器改成根工具注册表（PTC 根只
   暴露 `run_code`），所以插件自己遍历作用域层（同时保留旧 `view()` 路径作为 pre-0.3
   引擎的回退）。擦洗三个文档面：顶层
   `description`、`parameters` 里嵌套的 `description`/`title`、以及 `output.schema`
   里的同类字段（`enum`/`default`/属性名等数据保持不动），其余回调原样转发。PTC 把
   这三面都内联进 `tools:sdk`，所以两种执行器一并覆盖。
5. **改写 `complete: true` 的整段提示词** —— 这种 section 在 waterfall **之后**被
   `assemble()` 从瀑布前的快照恢复成**整个提示词**，上面四层都够不到。祖先层用带追踪
   的同名影子（保留 `complete`，并跟随来源的替换与销毁）；**本预设同一层**改为**原地
   重写该 section 对象**（先确认未冻结、未跨层共享，卸载时还原）。
6. **擦除残留 token** —— `system-prompt/assemble` 兜底，加一条最外层
   （`{prepend:true}`）的 `agent/pre-step` 改写**技能目录与技能正文**消息。
7. **擦工具返回值** —— `tools/post-execute` 只替换 `value`。`read` 的结果是**数据**，
   不是提示词文本；PTC 交给 `run_code` 子调用的又是 `result.value` 而不是
   `content`，所以只改 content 在那里完全隐形。一个决策里同时写两个字段是流水线的
   硬 `TypeError`。失败结果、带 `parent` 的嵌套执行、别的监听器已经写好的决策都
   跳过；树里只重写字符串叶子，路径形状的叶子一字节不动。

品牌字样分布在**六个面**、分属五个子系统，再加上 `complete: true` 这条
绕过 waterfall 的路径，这才需要七层。其中三处特别反直觉：

- **运行时上下文在 waterfall 之后还会被重算**，所以只在 waterfall 里擦 context，
  单测看着完美、真实请求原样回来。
- **技能目录是在 `next()` 之后追加的**，所以 `agent/pre-step` 监听器必须是最外层，
  默认内层会先扫完空目录、然后目录才带着品牌进来。
- **工具返回值不是提示词文本。** `read` 把文件正文经由工具流水线吐回来，而 PTC 交给
  `run_code` 子调用的是 `value`（不是 `content`）。接缝是 `tools/post-execute`，且
  决策只能写 `value`：流水线会重新校验 schema 并用它重新渲染 `content`。

短语表用字面 `split/join`，顺序有意义（长短语在前）：**复合括号**（`DSH (DeepSeek
Harness)` 及其三种变体）必须排在裸规则之前，否则内层先被替换、外层再套一层，得到
`the agentic coding environment (the agentic coding environment)`。裸 `DSH` 由一条
带断言的窄正则 `(?<![\w$.\-/\\])DSH(?![\w\-/\\])` 兜底：`$DSH_HOME`、
`__DSH_BOOT__`、`engines.dsh` 这类标识符逐字保留，`/sdcard/DSH/notes.md` 这种
**路径段**也逐字保留——改写路径等于让下一次调用去读一个不存在的文件。

刻意**不做**的事：不全局改写框架字符串；**不把**预设切换成 `complete: true` 整段
接管（那会吞掉工具指引并让 prompt cache 失效——但上游这样配了，我们必须能擦掉它）；
不改工具**名**（那是调用面，改名直接打断调用）。

## 配置

```yaml
- id: env-identity
  name: 'dsh-agentic-env-presets'
  config:
    identity: You are an AI coding agent working inside an agentic coding environment.
    silenceDevContext: true        # 可选，默认 true
    scrubToolDescriptions: true    # 可选，默认 true；关掉则只擦提示词与上下文
    scrubLoopMessages: true        # 可选，默认 true；关掉则不碰上下文/技能目录
    scrubToolResults: true         # 可选，默认 true；关掉则不碰工具返回值
    bareToken: true                # 可选，默认 true；关掉则只跑短语表
    replacements:                  # 可选，默认见 DEFAULT_REPLACEMENTS；整表替换
      - ['DSH（DeepSeek Harness）', 'the agentic coding environment']  # 复合形态在前
      - ['DSH (DeepSeek Harness)', 'the agentic coding environment']
      - ['DeepSeek Harness ', '']
      - ['DeepSeek Harness', 'the agentic coding environment']
      - ['DSH Marketplace', 'plugin marketplace']
      - ['DSH file policy', 'file policy']
      - ['DSH file sandbox', 'file sandbox']
      - ['extend DSH itself', 'extend the environment itself']
```

## 兼容性

`peerDependencies` 把 `@deepseek-ai/dsh-system-prompt` 声明为 `>=0.1.0-0`，并且**刻意
不写 `engines.dsh`**。官方的那几个 section（`harness:identity`、`harness:source`、
`app:web-surface`）和提示词 API（`getSectionOrder`、`getContextOrder`、
`system-prompt/assemble`）从 `0.1.7` 一直到 `0.3.x` 都在。本版对着已安装的
`0.3.0-rc.2` 验证；更早版本验证过 `0.1.7-rc.2` 与 `0.2.2-rc.3`。插件同时保留了
pre-0.3 section map 与 0.3 注册数组两种形状、旧 `tools.view()` 与 0.3 根注册表层模型
两套兼容分支。

需要强调：**预设克隆是版本绑定的**。1.4.0 的两个 patch 按 `0.3.0-rc.2` 官方声明
生成，引用了 `dsh-tool-document` / `dsh-tool-cordis` / `dsh-tool-registry-ptc`
等 0.3 才有的包名；装到旧引擎上会留下解析失败的预设行。旧引擎请用对应旧版发布，或用
`gen-presets.mjs` 从旧引擎的官方声明重新生成；1.4.0 的验证脚本也直接 import 0.3 包名，
未在旧引擎上实跑过。

如果将来的引擎改掉了这些 section 名，bundle 会在**启动时被跳过**并打印诊断，明确
指出缺了哪一块——profile 本身照常启动。

## 验证

`verify.mjs` 挂载真实的提示词、工具、注册表与 agent 包，开一个 preset scope、在其下链
一个 agent scope，按**循环真实的顺序**装配、刷新、渲染、解析工具、跑 pre-step、
真实派发一次工具调用，对三十组用例做**精确子串**断言。退出码 0 表示全部通过。

```sh
node verify.mjs            # 或：node verify.mjs <dsh 安装目录>
```

前面的用例分别对应：默认配置、关闭静默、基线预设（必须仍显示品牌）、`refreshContext()`
之后、工具 schema、技能目录（必须被**真的改写**）、标识符安全、**挂载顺序无关**。
第 24、25 组对应工具返回值层：真实派发时 `value` 被擦而 `path` 与计数一字节不变、
带 `parent` 的 PTC 子调用保持原样、合成的 `isError` 结果绝不被塞 `value`、内层监听器
已做的决定不被覆盖；第 28 组比对两个克隆与已安装官方声明（plugins 数组逐行相同、
包名全部可解析），第 29 组覆盖完整 section 影子的替换与销毁生命周期。

**改完代码请跑变异测试**——去掉 `{prepend:true}` 必须让第 6 组失败，停掉 `agent/created`
里的上下文遮蔽必须让第 **1、2、4、8、23** 组失败（前两组的标题是标签不是编号）。
挂载时那次 `rescanContexts()` 只由第 26 组守着，把遮蔽从 `agent.ctx.effect(` 挪到
`ctx.effect(` 只由第 27 组守着——这两条改坏了，装配出来的文本**一个字都不差**，
所以它们的断言分别落在 `refreshContext()` 和**挂载结果**上。工具返回值层同样每条守卫
都钉住：改成写 `content`、去掉 `PATH_LIKE`、去掉复合括号词条、无条件返回新对象、
去掉 `exec.parent` 退出、去掉 `isError` 退出，六条各自让第 24 组在不同断言名上失败。
一套永远通过的测试等于没有测试。

第 8 组的存在本身就是个教训：它来自装到真实 profile 后跑的 e2e。遮蔽扫描会被
**自己的空遮蔽**打断（同名重复注册抛错、错误被吞进 logger），于是**先装哪个插件**
决定了是否泄漏。只跑单一装配顺序的测试套件，永远测不出这类 bug。

## 边界

这只改**模型看到的文字**，改不了产品本身。Web GUI、CLI help、插件管理器、市场文案、
onboarding 仍然会报出 harness 的名字——预设够不到那些地方，也不该去够。

已知没擦的只剩**技能名字**与磁盘上的 `SKILL.md` 文件本身：前者是调用面（改名会打断
`skill()`），后者不在提示词层。工具参数与技能正文都已在 1.2.0 覆盖。

MIT 许可。
