# Anthropic《Writing effective tools for agents — with agents》重写深读笔记 (2026-12-08)

> 来源：https://www.anthropic.com/engineering/writing-tools-for-agents
> 原发布 2025-09-11，**重写于 2026-11-29**（_updatedAt 2026-11-29T20:26:12Z），标题由 "Writing effective tools for agents" 变为 "Writing effective tools for agents **— with agents**"
> 学习日期：2026-12-08（连续 4 周 cron 缺跑后的补学）
> 定位：**标题新增的"— with agents"正是重写的重心：从"人写工具给 agent 用"升级为"agent 参与评估并改进自己使用的工具"的闭环方法论**

## 一、重写信号与定位

- 本次重写是 Anthropic 索引 v2 监控（含 _updatedAt）捕获的**第二个系统性重写事件**（第一个：managed-agents 10-30）。只 diff 标题列表会漏掉旧文的这种深层变化——v2 方法的价值再次实证
- 与 OpenAI harness-engineering 的"observability 接入 agent"（应用日志/指标对 agent 可读）形成跨公司呼应：Anthropic 把这一思想推进到**工具层**——工具的评估与改进本身也交给 agent

## 二、核心框架：工具是"确定性系统与非确定性 agent 之间的契约"

- 传统软件：函数是确定性系统间的契约（`getWeather("NYC")` 每次行为一致）
- 工具新定义：agent 面对同一请求可能调工具、凭通识回答、先反问澄清，偶尔幻觉或不会用——**为 agent 写工具 ≠ 为开发者写 API，需要重新思考设计**
- 目标：扩大 agent 能有效完成任务的策略面；经验上对 agent 最"符合人体工学"的工具对人也更直观

## 三、与 agent 协作的方法论（重写新增主线）

三步闭环：**原型 → 评估 → 与 agent 协作改进**，迭代直到 agent 在真实任务上表现达标

1. **原型**：给 Claude 提供依赖库/SDK 的 llms.txt 等扁平文档；用本地 MCP server / DXT 包装接入 Claude Code 测试
2. **评估任务生成**：Claude Code 快速探索工具生成几十组 prompt/response 对；任务必须基于真实场景与真实数据源（内部知识库、微服务），**拒绝过于简单的 sandbox 环境**；强任务需要多次乃至几十次工具调用
   - 强任务示例：结合上下文安排会议并附会议纪要、跨日志排查"扣三次费"波及面、综合三个子问题的挽留套餐制定
   - 弱任务示例：裸参数查会议、裸条件搜日志——没有真实歧义与综合判断
   - 每个 prompt 配可验证结果（精确串匹配→LLM judge）；**避免过严 verifier**（因格式/标点/等价表述拒绝正确答案）；可选标注期望工具调用但**避免过拟合策略**（正解路径不止一条）
3. **运行评估**：直接 LLM API 的简单 while-loop agent（每任务一个）；系统提示要求输出**推理与反馈块**（CoT 提升有效智能），或直接开 interleaved thinking
   - 除准确率外采集：单工具/任务耗时、工具调用次数、token 消耗、工具错误率——调用模式揭示可合并的工作流
4. **结果分析（读言外之意）**：**"LLMs don't always say what they mean"**——agent 没说出来的往往比说了的更重要；读原始 transcript（含工具调用与响应）抓 CoT 未提及的行为
   - 实例：web search 工具上线时 Claude 在 query 里无用追加 "2025" 偏置了结果——改工具描述纠偏
5. **与 agent 协作改进**：把评估 transcript 拼接喂给 Claude Code 批量重构工具；本文大部分建议来自这一流程；**held-out 测试集防止对"训练"评估过拟合**——测试集证明改进效果能超过专家手写工具

## 四、五条设计原则

1. **选对工具（和不做的工具）**：
   - 工具不是 API 端点的包装——agent 的 affordance 与传统软件不同（context 有限 vs 内存廉价）
   - 地址簿类比：让 agent 逐条读全部联系人 = 暴力搜索浪费 context；正确做法是先跳到相关页
   - 反例→正例：list_users+list_events+create_event → **schedule_event**（找空位+建会一步）；read_logs → **search_logs**（只返回相关行+上下文）；get_customer_by_id+list_transactions+list_notes → **get_customer_context**（一次汇编客户全貌）
   - 工具过多/功能重叠会分散 agent 精力——选择性规划"不建什么"同样重要
2. **命名空间**：相关工具用公共前缀分组（asana_search / asana_projects_search / asana_users_search）；前缀 vs 后缀的选择对评估有非平凡影响、因 LLM 而异，按自己的评估定
   - 本质收益：工具名反映任务的自然划分 = **把 agent 的计算从 context 卸载回工具调用本身**
3. **返回有意义的 context**：只回高信号信息；name/image_url/file_type > uuid/256px_image_url/mime_type；**把任意字母数字 UUID 解析为语义化名称能显著减少检索幻觉**；可用 `response_format` 枚举（concise/detailed，类似 GraphQL 字段选择）让 agent 控制详细度；响应结构（XML/JSON/Markdown）也影响表现——无普适解，按评估选
4. **token 效率**：分页/范围选择/过滤/截断 + 合理默认值；**Claude Code 默认把工具响应限制在 25,000 tokens**；截断时引导 agent 用更省的策略（多次小而准的搜索优于一次大搜）；错误信息要写成"具体可行动的改进建议"而非错误码/堆栈
5. **Prompt-engineering 工具描述**：像给新同事介绍工具——把隐含上下文（特殊查询格式、术语定义、资源间关系）显式化；参数名无歧义（`user_id` 而非 `user`）
   - 里程碑实证：**对工具描述的精细打磨让 Claude Sonnet 3.5 在 SWE-bench Verified 上拿到当时 SOTA**——描述工程是最高杠杆的改进手段之一

## 五、与本知识库的映射

| 本文概念 | 既有概念 |
|---------|---------|
| 工具描述进 prompt，MCP 是受信任文本 | Addy agent-harness-engineering 的 MCP 注入风险（本文从"风险面"转向"杠杆面"） |
| 响应 token 上限/分页/截断 | Context Rot 三技术（tool-call offloading 的产品化参数） |
| 评估任务配 verifier、防过拟合 | eval-patterns 的 Generator ≠ Evaluator + sprint contract 的"done 定义" |
| transcript 回喂 agent 改工具 | 三层验证循环的 memory loop（Rust 迁移文的教训固化）|
| 十个专注工具胜过五十个重叠工具 | Addy "Ten focused tools outperform fifty overlapping ones"——同源表述（Addy 现为 Anthropic MTS，同源性注记） |

## 六、可落地清单（转入 FEAT-087）

- 新工具上线前：真实场景任务集 + verifier + CoT/interleaved thinking + 工具调用指标
- 工具响应默认限制 + `response_format` 简繁开关
- 工具描述改动 = 一次可测量的评估实验（描述工程即 prompt 工程）
- transcript 批量回喂 agent 重构工具 + held-out 集防过拟合

---

*学习记录：2026-12-08*
