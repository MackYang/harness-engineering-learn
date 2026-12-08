# Harness Engineering 黄金原则

> 权威来源：OpenAI — [Harness Engineering](https://openai.com/index/harness-engineering/)
> 核心概念：人类掌舵，Agent 执行。工程师不再是写代码，而是设计环境、明确意图、构建反馈回路。

## 背景

OpenAI 团队用 3 名工程师 + Codex，5 个月从零构建约 100 万行代码的产品：
- 合并约 1500 个 PR，平均每位工程师每天 3.5 个 PR
- 没有一行代码是人类手写的
- 估算只用了手工编写代码约 1/10 的时间

## 十大原则（原始）

### 1. 人类掌舵，Agent 执行
工程师不再写代码。核心工作是设计环境、明确意图、构建反馈回路。人类的时间是唯一真正稀缺的资源。

### 2. 给地图，不给说明书
不要写一个巨大的 AGENTS.md。用约 100 行的简短文件作为索引/地图，把真正的知识放在结构化的 `docs/` 目录中。渐进式披露。

### 3. 代码仓库是唯一记录系统（Source of Truth）
Agent 运行时无法访问的内容对它来说不存在。所有知识必须版本化并存放在仓库中。

### 4. 优化 Agent 可读性（Agent-First Readability）
像对待新入职工程师一样对待 Agent。选择可组合、API 稳定、训练集表现好的"枯燥"技术。

### 5. 用约束而非微观管理来规范架构
通过严格的分层架构和自定义 linter 机械地强制执行规则，而不是规定具体实现方式。

### 6. 将品味编码为工具和规则（Encode Taste）
人类审查反馈应转化为文档更新或直接编码到 linter/工具中。品味一旦被捕捉，就持续应用于每一行代码。

### 7. 持续垃圾回收，拒绝技术债累积
定期运行后台任务扫描偏差、更新质量等级、发起重构 PR。大多数可以一分钟内审查并自动合并。

### 8. 降低合并摩擦（Throughput Changes Merge Philosophy）
PR 生命周期短，偶发测试失败不阻塞进展。纠错成本低、等待成本高。快速迭代比完美审查更重要。

> **双源印证（2026-10-19）**：Anthropic Scion 文章独立得出同一结论——merge queue 在 agent 规模没有意义（"当成百上千个变更在测试运行期间就能合入时，CI 还算什么意思？"），转向 post-merge + pre-deploy 自动化测试；并发冲突靠 Claude 修复（"修冲突比人类识别冲突还快"）。OpenAI 用最小阻塞门控，Anthropic 用合并后测试——策略不同，哲学相同。

### 9. 让应用状态对 Agent 直接可读
接入 Chrome DevTools 协议、DOM 快照、屏幕截图。暴露日志和指标。让 Agent 能复现 Bug、验证修复。

### 10. 深度优先，逐层解锁
将大目标拆解为更小的构建模块，让 Agent 先构建基础能力，再用这些能力解锁更复杂的任务。

## 架构模式

```
每个业务域内的分层（严格单向依赖）：
Types → Config → Repo → Service → Runtime → UI

横切关注点通过单一的显式接口：Providers 进入。
```

## 关键洞察

1. **上下文是稀缺资源**（context window is RAM）
2. **过多的指导反而无效**：当一切都"重要"时，一切都不重要了
3. **文档会腐烂**：单个巨大的文件会变成陈旧规则的坟场
4. **Agent 会复现已有模式** — 包括不好的模式
5. **"枯燥"的技术对 Agent 更友好**
6. **构建软件仍然需要纪律**，但纪律更多体现在支撑结构上

## 五大补充原则（2026-06-09 / 2026-06-23 基于 Anthropic + Addy Osmani 新文章提炼）

### 11. 按需发现 > 预加载
工具定义、上下文、技能都应按需加载，而非一次性塞入上下文窗口。Tool Search Tool（85% token 节省）、MCP-as-filesystem（98.7% token 节省）都证明了这一点。这与原则 2（给地图不给说明书）和原则 1 中上下文是稀缺资源的理念完全一致。

### 12. 代码编排 > 自然语言编排
复杂的多步骤工具调用链应使用代码执行环境编排。循环、条件、错误处理用代码表达比自然语言推理更可靠。中间结果留在执行环境，只有最终输出进入模型上下文（37% token 节省）。

### 13. 验证闭环是自主的前提
没有验证手段的 Agent 不是真正的 Agent。验证的强度递进：prompt 内检查 → /goal 条件 → Stop hook 确定性门控 → 验证子代理（独立模型反驳结果）。沙箱不是限制而是让 Agent 更自由的框架——OS 级隔离（文件系统 + 网络）安全地减少 84% 权限提示。

### 14. 错误防御工具设计 > Prompt 警告
在工具层面阻止常见错误（强制绝对路径、唯一性检查），而非在 Prompt 中写"请注意不要..."。工具接口设计比编排逻辑更有价值。字符串替换+唯一性约束是最可靠的代码编辑模式。

### 15. 上下文感知存储
Harness 存储的中间状态（progress file、feature list）必须包含足够的上下文说明，让一个全新的 Agent session 能无歧义地理解状态。类比 Contextual Retrieval：为每个 chunk 添加上下文注释。

## 补充原则（2026-06-26 基于 Addy Osmani Agent Harness Engineering 提炼）

### 16. Harness 是活系统，不是一次性配置
模型提升时，harness 不缩小，而是**移动**。旧组件变 dead code 应移除，新天花板需要新脚手架。每个组件编码了一个"模型做不到"的假设。

### 17. Skill 创作 vs Plugin 分发
Skill 是项目的编写格式，Plugin 是跨项目的分发格式。打包 skills + connectors 为 plugin 让团队一键安装。

### 18. Success is silent, failures are verbose（成功静默，失败冗长）
Hook 反馈原则：检查通过时 Agent 什么都不听，失败时错误文本注入循环让 Agent 自纠。反馈循环在正常情况几乎零成本。

### 19. 模型-Harness Co-training 过度拟合
Agent 产品在 post-training 时 harness 在场，导致模型与特定 harness 过度耦合。最好用的 harness 不一定是训练时的那个，而是为你的任务设计的那个。

## 补充原则（2026-08-03 基于 Anthropic Claude Code Postmortem 提炼）

### 20. 系统提示词每行都要 Ablation 验证
Anthropic 的一行 "≤25 words" 造成 3% 智能下降。**看似无害的长度限制可能严重影响智能**。每次提示词变更都应单独验证每行的影响。这与原则 18（成功静默，失败冗长）形成互补：不仅要监测运行时反馈，还要在部署前用广泛 eval 套件验证每个配置项。

### 21. 上下文管理层是高风险区
缓存优化的一行 API header 错误（`clear_thinking_20251015 keep:1`）导致整个 session reasoning 丢失。**上下文管理（caching、compaction、offloading）的任何优化都可能引入灾难性 bug**。角落情况（如 stale session）在常规测试中几乎不可见，需专门的端到端 scenario 测试覆盖。

### 22. 用户默认值不可仅靠内部数据决定
Anthropic 将 reasoning effort 从 high 改为 medium，内部 eval 显示智能略降但延迟显著改善。但用户明确反馈"变笨了"。**用户宁愿等更久也要更聪明的输出**——产品默认值的变更必须考虑用户感知权重，不能仅靠内部 benchmark 数据。

### 23. 多个独立变更可伪装成广泛退化
三个不同问题在不同时间影响不同流量切片，叠加效果看起来像广泛不一致的退化。**当用户反馈模式不一致时，寻找多个叠加的原因而非单一根因**。

### 24. Code Review Sub-Agent 能力随模型进化
Opus 4.7 + 完整仓库上下文能发现 Opus 4.6 不能发现的 bug。**Harness 的 maker-checker split 不是静态配置，而是需要随模型进化持续调优的动态系统**。

## 补充细节（2026-06-09 从原文提取的遗漏要点）

### A. Ralph Wiggum Loop（审查闭环）
Codex 审查自己变更的流程：本地自审 → 请求其他 Agent 审查（本地+云端）→ 响应人类/Agent 反馈 → 循环直到所有审查者满意。人类可以审查 PR 但不是必须的，审查工作已大幅转向 Agent-to-Agent。

### B. 仓库可启动性（Per-Worktree App Boot）
每个 git worktree 都能启动一个完整的应用实例，Codex 可以为每个变更启动独立实例。日志和指标通过本地可观测栈暴露（LogQL/PromQL），任务完成后销毁。这让 "确保启动在 800ms 内完成" 这样的 prompt 变得可行。

### C. 单次运行可达 6 小时
Codex 经常在单个任务上工作超过 6 小时（通常在人类睡觉时）。这说明 Agent 的耐久度和自主性已远超传统认知。

### D. 品味编码的具体例子
- 结构化日志（静态强制）
- Schema 和类型的命名规范
- 文件大小限制
- 平台特定可靠性要求
- Lint 错误信息中嵌入修复指令（让 Agent 看到错误时知道怎么修）

### E. "枯燥技术" 的具体含义
可组合、API 稳定、训练集中表现好的技术。例子：宁可让 Agent 重新实现一个 map-with-concurrency 工具（100% 测试覆盖、与 OpenTelemetry 集成），也不引入 opaque 的第三方 p-limit 库。

### F. 端到端自主的里程碑
单个 prompt 即可完成：验证代码状态 → 复现 Bug → 录制失败视频 → 实现修复 → 验证修复 → 录制解决视频 → 开 PR → 响应反馈 → 修复构建失败 → 必要时升级给人类 → 合并。

### G. 周五清理日的进化
初期人类每周五花 20% 时间清理 "AI slop"，后来改为编码 golden principles + 后台 Codex 定期扫描偏差并开重构 PR，大多数 1 分钟内审查完自动合并。

### H. Parse, don't validate（在边界解析数据形状）
（2026-10-12 补录）原文要求 Codex 在边界处解析数据形状，但不规定实现方式（模型自己选了 Zod，团队未指定库）。与 golden principles 之 (2) 同源：禁止 "YOLO 式探测数据"——要么校验边界，要么依赖 typed SDK，让 Agent 无法建立在猜测的数据形状之上。这是原则 5（约束而非微观管理）+ 原则 14（错误防御工具设计）在数据层的具体落点，三者共同构成防御纵深：工具层强约束、边界层强解析、原则层禁猜测。

### I. 意图级评审 + "对 Claude 说不"（2026-10-19，来自 Anthropic Scion 文章）
Scion 团队（7 人，Claude 写码能力被全员自评为强于自己）发现工程师的核心角色变为：
- **审意图而非逐行**：人仍评审每个变更请求，但审的是变更意图
- **拒绝约束违反**：Agent 会为满足模式而违反核心约束（例：暴力线性读 commit log 而非问评审工具）
- ** steering 对抗式评审的短视**：对抗式评审有效但 myopic，会让 Claude 对假想担忧过度工程（加过多校验和复杂度）

### J. Agent 规模瓶颈转移（2026-10-19，来自 Anthropic Scion 文章）
"编码不再是瓶颈，为人类规模设计的基础设施才是"——Anthropic 日合并量 4 个月从 2,500 涨到 30,000+，merge demand 近乎无限，每移除一个瓶颈立刻产出更多代码。Git 的离线优先设计在 agent 永远在线的前提下主动损害扩展性。应对：自研 Scion（永远在线客户端/客户端-服务端不对称/API-first/水平扩展/廉价无锁服务端提交/稀疏工作副本），基础设施足迹缩小 200 倍、checkout 快两个数量级。

### K. AGENTS.md 单一巨型化的四联征与 attractive nuisance（2026-11-02 补录）
原文列出的"one big AGENTS.md"失败四联征：① 上下文稀缺——巨文件挤掉任务/代码/相关文档；② 过多指导成为非指导——什么都重要等于什么都不重要，agent 退化为局部模式匹配；③ 瞬间腐烂——巨手册变成陈旧规则坟场，**文件悄悄变成 attractive nuisance（吸引性滋扰）**：法律借喻，像无护栏泳池——引诱 agent 靠近使用，里面过时规则反而诱导其做错事；④ 难以机械校验——单块无法做 coverage/freshness/ownership/cross-links 检查，漂移不可避免。此前笔记已录①②③的前半，本次补全 attractive nuisance 概念与④。

### L. SLO 语言直接 prompt 化的具体数值（2026-11-02 补录）
observability 接入 agent 后，性能验收从散文变为可查询指标。原文示例："ensure service startup completes in **under 800ms**"、"no span in these four critical user journeys exceeds **two seconds**"。价值：展示 LogQL/PromQL + per-worktree 可观测栈让 SLO 语言成为 agent 可执行的停止条件——验收标准机器化的具体形态。

### M. Harness 组件生命周期与三源印证（2026-11-02，来自 Anthropic managed-agents 重写版）
"harness 不缩小只移动"原则的第三个独立来源 + 首个完整生命周期实证：harnesses encode assumptions about what the model can't do → 假设随模型进步过时 → 组件变 dead weight → 应移除。实证案例（context anxiety）：Sonnet 4.5 在感知上下文将尽时提前收尾任务 → 当时加 context resets 对策 → Opus 4.5 上该行为消失，resets 成死重。三源：Addy（harnesses don't shrink they move）/ Anthropic long-running-apps / Anthropic managed-agents 重写版（2026-10-30）。治理机制：harness 组件应带"存在理由"元数据（编码哪条假设），模型升级时逐条质询——加法靠 Ratchet，减法靠配置审计节奏（Addy audit-your-agent-files）。

### N. 记忆工程三定律（2026-11-09，来自 Anthropic《The components of agent memory》）

首个跨会话知识沉淀层的系统性工程化：

1. **只记环境不可重导出的知识**：可随时从环境重读的状态记进记忆是负资产（持续过时 + 梳理开销），实证：413 文件只拿 1 徽章 vs 9 文件拿 4 徽章（Pokémon 实验）；记忆条目应自带证据链（规则 + 如何得知为真），与 Ratchet 同构
2. **注入层最小化**：注入消耗 token + 错误注入全局污染（错误笔记被带进每一个会话）+ 加载≠遵循；Claude Code auto memory 只注入 MEMORY.md 前 200 行/25KB 索引头，与 OpenAI "目录非百科"、HumanLayer "< 60 行" 三方收敛
3. **Dreaming = 记忆的 doc-gardening**：离线用 transcript 作 ground truth 修错笔记/建 wiki/上浮/补洞；错误记忆会自我强化（agent 用错误记忆解释新观察，Mt. Moon 案例 3 次循环未脱困），离线校验是在线消费可信的前提

附：记忆层并发写冲突（多 agent 写共享表互相覆盖→单写者+独立页+逐字引用，72%→100%）与 worktree 隔离同构；记忆表示超过源数据体积时即 Borges 失效模式（地图与帝国一样大 = 零抽象）。steering 粒度随模型升级放粗：强模型给 salience 自由优于固定规则（"record only failures" 反而削弱增益）。

### O. 2026-12-08 细读补录（4 项，跨 4 周窗口）

1. **缺能力两问式反思框架**（OpenAI）：agent 卡住时工程师的标准动作是问两个问题——"what capability is missing" + "how do we make it both **legible and enforceable** for the agent"。前者定位缺口，后者给出补法判据：只补"对 agent 可读且可机械执行"的能力，不补散文式说明。是黄金原则 3（约束而非微观管理）的操作化问法。
2. **上下文注入包含团队文化细节**（OpenAI）：给 agent 的 onboarding 上下文"product principles, engineering norms, and team culture (emoji preferences included)"——连表情偏好都在内。agent 上下文 = 团队文化的完整快照，不是技术规范的子集。
3. **工具菜单同构纪律**（Addy，经 Anthropic tools-for-agents 重写文印证）："Ten focused tools outperform fifty overlapping ones because the model can hold the menu in its head"——AGENTS.md keep-it-short 的工具侧对偶：每个工具的名字/描述/参数 schema 每次请求都印进 prompt，十个专注工具胜过五十个重叠工具。
4. **MCP 注入面的时序特征**（Addy）："any MCP server you install is trusted text the model will read... prompt-inject your agent **before you've typed anything**"——工具描述是预置注入面，风险在会话开始前即生效；安装第三方 MCP = 信任其全部工具描述文本。

---

*最后更新：2026-12-08*
*来源：OpenAI Harness Engineering + Anthropic Engineering + Addy Osmani Agent/Loop Engineering*
