# 上下文工程原则

> 来源：Anthropic — "Effective Context Engineering for AI Agents" + OpenAI Harness Engineering
> 核心思想：Context window is RAM — 每个 token 花在基础设施噪音上，就是少了一个用于推理的 token

## 什么是上下文工程

上下文工程是 Prompt Engineering 的自然演进，关注的是：
- 系统指令的设计
- 工具的定义和优化
- 消息历史的管理
- 外部数据的检索策略
- 长时间运行任务的上下文维护

> "Context engineering is the art and science of curating what will go into the limited context window from that constantly evolving universe of possible information."

## 核心原则

### 1. 上下文是稀缺资源
- 每个 token 花在噪音上就少了推理空间
- 不要预加载全部知识，按需检索
- 精简工具定义、精简 prompt

### 2. Just-in-Time 检索
- 维护文件路径引用，运行时按需加载
- 不要把整个 docs/ 塞进上下文
- 用索引文件（如 AGENTS.md）指向更深层信息

### 3. Progressive Disclosure（渐进式披露）
- Agent 从小而稳定的切入点开始
- 被指导下一步该去哪里查看
- 不是一开始就被淹没

### 4. 给地图不给说明书
- AGENTS.md 应该是目录，不是百科全书
- 经验证"一个大文件"方案是失败的：
  - 巨大的指令文件挤掉任务和代码
  - 当一切都"重要"时，一切都不重要了
  - 单个 blob 会变成陈旧规则的坟场

### 5. 代码仓库是记录系统
- Agent 运行时无法访问的内容不存在
- Google Docs、Slack 讨论、人脑中的知识 — 不在仓库里就不算数
- 所有知识必须版本化并放在仓库中

### 6. 记忆分层与 Dreaming（2026-11-09，来自 Anthropic《The components of agent memory》）

Anthropic 2026-11-06 发布的 agent 记忆系统文章，为上下文工程补上了"跨会话知识沉淀"层：

- **记忆的边界**：memory = 从经验获得、跨会话保留、存为可读上下文的知识；排除权重变更 / in-context learning / compaction
- **只记环境不可重导出的知识**：屏幕每回合可读的状态记进记忆是冗余且持续过时；策略、计划、已测试规则不写下就消失。Pokémon 实证：无差别记录（413 文件）只拿 1 枚徽章，选择性记录（9 文件 + global.md 仪表盘）拿 4 枚；minimal state + 持续重写可通关
- **记忆即预测**：写下规则 = 预测模式再现；成熟记忆条目自带证据链（规则 + 如何得知规则为真），与 Ratchet 原则同构
- **Dreaming（离线整理）**：利用交互间空闲算力反思 session transcript，修错笔记、构建表示（wiki）、上浮高价值笔记、跨会话补洞。transcript 是记忆校验的 ground truth；错误记忆不仅传播还会自我强化
- **注入层纪律**：注入消耗 token、错误注入全局污染、加载≠遵循（指令越长遵循度越低）。Claude Code auto memory 每会话只注入 MEMORY.md 前 200 行 / 25KB 作索引头——与 "AGENTS.md < 60 行"、"目录非百科" 三方收敛
- **记忆并发写冲突**：多 agent 写同一共享表互相覆盖 → 信息销毁（72%→100% 的修复：单写者 + 每对象独立页 + 逐字引用）；与 worktree 隔离同构
- **Borges 失效模式**：wiki 比源文档还大 = "抽象了个寂寞"——记忆表示的价值在压缩比不在覆盖度
- **Steering 粒度随模型升级放粗**：对强模型说"记忆为什么存在"比规定"记什么"更有效（"record only failures" 反而削弱表现）

> 详读：`sources/anthropic-agent-memory-components-2026-11-09.md`

## 实践建议

- 使用 JSON 而非 Markdown 存储结构化状态（模型更不容易篡改）
- 使用绝对路径避免 Agent 在子目录中迷路
- 设计工具时考虑 Agent 可读性（可组合、API 稳定、训练集友好）
- 定期运行 doc-gardening 检查知识库健康度

---

*最后更新：2026-11-09*
