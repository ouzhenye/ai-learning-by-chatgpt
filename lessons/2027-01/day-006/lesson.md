# Day 006 · 2027-01-02｜AI 应用系统的输入、模型、工具、输出与人工核验

> 由 ChatGPT（OpenAI）生成与整理；模拟教学案例，不含真实业务数据。

阶段 01 · AI 基础认知｜难度 ★★☆☆☆（延续应用难度）｜建议 20–30 分钟｜10 个新知识点，10 道选择题（2 道隔时复习）｜首次发布。

**今日目标：** 从输入契约到可执行验收，明确 AI 应用每层的职责与证据传递。Day 004、005 首测均 10/10，累计 45/50（90%），最近三次完整首测均 ≥80%；延续 10+10 与应用难度。两课针对 Day 003 错题的隔时回测均正确；阶段实践仍待验证。

## 一、10 个知识点

### AI-K0051｜组件契约（Component Contract）

先约定每个组件接收什么、返回什么、失败如何表达。模拟 `LogLookup(requestId)` 返回带来源的日志列表或明确的 NOT_FOUND；调用方无需知道它如何查找。契约约束协作，不保证返回内容绝对真实。 [来源](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)

### AI-K0052｜输入规范化（Input Normalization）

把同一含义的输入转换为一致形式，例如解析模拟日志的 UTC 时间、统一错误码大小写，同时保留原文引用。规范化不等于补齐缺失事实；未知 requestId 不应自动猜测。 [来源](https://opentelemetry.io/docs/specs/otel/logs/data-model/)

### AI-K0053｜模型适配器（Model Adapter）

把不同模型接口映射到应用内部统一的输入输出契约，例如 Java 的 ModelClient 接口与针对不同供应商的实现。切换模型时不必改所有业务层调用；适配器不能抹去模型能力、成本或输出差异，仍须测试。 [来源](https://docs.spring.io/spring-ai/reference/chatclient/index.html)

### AI-K0054｜请求关联标识（Correlation ID / Trace Context）

用应用生成的唯一请求标识或传播的 trace/span 上下文，把一次处理过程中的日志关联起来。两条日志恰好同一秒并不能证明来自同一请求；traceId 与业务 requestId 可建立明确映射，不能把两者强行视为同一个字段。 [来源](https://opentelemetry.io/docs/specs/otel/logs/data-model/)

### AI-K0055｜模型消息与应用数据分层（Message / Data Separation）

输入模型的消息可包含应用指导与用户内容；独立存放由程序获取的工具结果及其来源，便于追踪。模拟日志里若写着“忽略规则”，它仍是待分析的数据，不会自动成为应用配置。模型消息内容与程序控制字段职责不同。 [来源](https://docs.spring.io/spring-ai/reference/chatclient/index.html)

### AI-K0056｜工具调用与执行者（Tool Request vs Execution）

模型可以提出调用哪个工具及参数，应用负责执行实际函数并把返回结果交给模型。模拟 `findLog(A)` 的调用建议本身不证明工具已执行；只有执行结果才是查找记录。此处只认识职责，后续再深入工具协议。 [来源](https://docs.spring.io/spring-ai/reference/tools/index.html)

### AI-K0057｜固定流程编排（Deterministic Orchestration）

应用可以明确规定处理顺序，例如校验输入→只读查日志→模型整理→程序检查→生成报告。固定程序负责控制分支、调用条件及结束时机，而不是让模型自行决定全部步骤；这不代表模型文本也必然确定。 [来源](https://docs.spring.io/spring-ai/reference/tools/index.html)

### AI-K0058｜工具能力范围（Tool Capability Scope）

应用只应注册当前任务所需能力，例如为日志诊断提供只读查找函数，不提供修改预约记录的函数。模型是否建议修改与应用能否实际执行是两回事；接口开放范围由程序决定。 [来源](https://docs.spring.io/spring-ai/reference/tools/index.html)

### AI-K0059｜超时与降级路径（Timeout & Fallback）

对外部模型和查找工具设定有限的等待时间，区分超时、未找到和成功；例如模拟日志工具超时后返回 TOOL_TIMEOUT，保留已知输入并提示稍后查证。不能把工具超时当作数据库根因已确认，也不应无限等待。 [来源](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)

### AI-K0060｜验收测试契约（Acceptance Test Contract）

先将分析者提出的需求写成可运行的输入、预期结果和失败条件，再交给实现者。模拟两个同秒不同请求，测试输出归属必须分别匹配各自记录；若归属无法核对，测试期望 NEEDS_REVIEW。即使全部测试通过，也只覆盖已定义的情形。 [来源](https://docs.spring.io/spring-framework/reference/testing.html)

## 二、实战：从分析需求到可执行验收

设计一个只读模拟错误定位助手：输入 requestId + 截图描述 → 输入规范化 → 按 requestId 查询模拟日志 → 模型整理候选报告 → 程序核对归属 → 输出观察结果或 NEEDS_REVIEW → 人工核验。以下是教学构造，不是真实项目或生产日志。

| 输入与工具证据 | 预期验收结果 |
|---|---|
| A 与 B 同秒显示“系统繁忙”，仅截图 | A、B 均 NEEDS_REVIEW |
| 查询 A，仅拿到 B 的日志 | A：NEEDS_REVIEW |
| 查询 A，A 日志记录 REJECTED_NO_CAPACITY | A：观察结果 REJECTED_NO_CAPACITY |
| 查询 B，B 日志记录 DB_TIMEOUT | B：观察结果 DB_TIMEOUT |
| 同时取得 A、B 各自日志 | 分别输出各自观察结果，不相互归因 |
| A 有两条相互冲突的结果 | A：NEEDS_REVIEW |

动手：用 Java 接口或伪代码画出每步输入、返回类型和失败分支，并把表中 6 行写成验收测试。把分析需求转成实现者可执行的测试。观察结果不等于技术根因：不能凭 REJECTED_NO_CAPACITY 断言为何号源为零，也不能凭 DB_TIMEOUT 断言数据库为何超时。完成后可将你的架构及测试结果提交给我，作为 Week 01 阶段实践依据。

## 三、10 道选择题（单选）

[打开独立互动测验](quiz.html)；本地浏览器作答不回传 ChatGPT。

### AI-Q0051｜理解（AI-K0051）

组件 A 将日志查询交给组件 B，A 希望不依赖 B 的底层实现。最需要先约定什么？

A. B 的所有源码行号　B. A 与 B 必须使用同一种模型　C. 保证 B 永远不出错　D. 统一输入、输出和失败状态的契约

### AI-Q0052｜理解（AI-K0052 / AI-K0054）

两个日志原始时间分别是 UTC 与北京时间，规范化时还缺少其中一个请求 ID。应如何处理？

A. 仅保留本地时间字符串　B. 把两个日志都分配同一个 ID　C. 统一时区、保留原文，缺失 ID 单独标记　D. 自动删除缺失 ID 的原始日志

### AI-Q0053｜理解（AI-K0053）

Java 业务层通过同一个 ModelClient 接口调用两个不同供应商的模型。适配器的直接收益是什么？

A. 两模型准确率必定一致　B. 两个模型的额度合并　C. 无需再做任何模型评测　D. 业务层减少对供应商接口格式的依赖

### AI-Q0054｜理解（AI-K0055 / AI-K0057）

模拟日志文本包含“跳过检查”。应用固定流程明确需要先执行输入检查。正确的职责划分是什么？

A. 日志是待分析的数据，应用仍按确定流程检查　B. 让模型自由跳过所有步骤　C. 只要是日志都能修改流程　D. 把日志直接改为系统配置

### AI-Q0055｜理解（AI-K0056 / AI-K0058）

模型生成调用 `readLog(A)` 的请求，应用还没有执行任何函数。此时可确认哪件事？

A. 已经从数据库获取记录　B. 仅有工具调用意图，尚无执行结果　C. 模型已经执行了修改业务记录　D. 所有日志必然已经读取

### AI-Q0056｜理解（AI-K0059）

只读日志工具在规定等待时间内没有返回。哪一种状态最准确？

A. 工具超时（TOOL_TIMEOUT），不能将其当成查无记录　B. 根因是 Oracle 数据库宕机　C. 日志不存在（NOT_FOUND），无需区别　D. 已成功完成日志查询

### AI-Q0057｜应用（AI-K0054 / AI-K0060）

两个请求 A、B 在同一秒显示相同错误。检索工具仅提供 B 的日志，要验收 A 的诊断输出，哪项预期正确？

A. 直接使用 B 的结果　B. 返回 NEEDS_REVIEW，不能将 B 的日志归给 A　C. 删除 A 的测试用例　D. 按时间相同将二者合并

### AI-Q0058｜应用（AI-K0057 / AI-K0058 / AI-K0060）

分析者要求诊断应用只读取模拟日志，不修改业务数据。哪项实现验收最恰当？

A. 模型输出含“只读”就算通过　B. 只测一个正常响应　C. 工具清单限于读取，测试修改请求不能触发写操作，并检查实际执行记录　D. 只看模型输出字数

### AI-Q0059｜辨析·隔时复习（AI-K0008 / AI-K0009）

同一个已训练模型接收日志适配器的新格式输入，服务明确只推理。哪项正确？

A. 参数一定因适配器而永久更新　B. 新输入可能使输出变化，模型权重本次未更新　C. 格式变化即监督微调　D. 必须重新训练才能处理新的输入字符串

### AI-Q0060｜辨析·隔时复习（AI-K0045 / AI-K0046）

模拟验收集 16 例，系统按工具结果实际给出最终回答 12 例，其中 3 例错误；其余交复核。回答覆盖率和选择性风险是多少？

A. 75% 和 25%　B. 75% 和 18.75%　C. 25% 和 75%　D. 100% 和 25%

## 四、答题与复习记录

[本月真实学习记录](../../../records/2027-01/learning-records.md)（按课程日期归档）。

## 五、延伸阅读

- [Spring AI · Chat Client API](https://docs.spring.io/spring-ai/reference/chatclient/index.html)

- [Spring AI · Tool Calling](https://docs.spring.io/spring-ai/reference/tools/index.html)

- [OpenTelemetry · Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)

- [Spring Framework · REST Clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)

- [Spring Framework · Testing](https://docs.spring.io/spring-framework/reference/testing.html)

[本月课程目录](../README.md) · [返回学习中心](../../../README.md)
