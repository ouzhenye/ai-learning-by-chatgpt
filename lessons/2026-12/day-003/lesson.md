# Day 003 · 2026-12-30｜分类、回归、聚类与生成：从输出定义任务

> 内容及互动练习由 ChatGPT（OpenAI）生成和整理。使用模拟数据。

阶段 01 · AI 基础认知｜难度 ★☆☆☆☆｜建议 20–30 分钟｜10 个新知识点，10 道选择题（含 2 道隔时复习）｜首次发布。

**今日目标：** 根据业务要求先确定输出类型，再选择任务，而不是看到日志就默认使用大模型；能区分二分类、多类别、多标签、数值预测、簇分组与条件生成，并说明结构约束的边界。

## 一、10 个知识点

### AI-K0021｜二分类（Binary Classification）

目标只允许两种互斥结果，例如模拟日志是否需要升级人工排查：是/否。即便系统内部计算出一个小数分值，业务目标仍是两类之一。两个类别可以不平衡；不能仅因多数是正常就忽略少数异常。 [来源](https://developers.google.com/machine-learning/crash-course/classification/thresholding)

### AI-K0022｜多类别分类（Multiclass Classification）

预定类别超过两个，但每条样本只允许一个类别。假设测试工单只能派给数据库组、网络组或应用组其中一个，模型应输出一个派单类别。这里的“唯一”来自业务约束，并非所有故障只有一个原因。 [来源](https://scikit-learn.org/stable/modules/multiclass.html)

### AI-K0023｜多标签分类（Multilabel Classification）

同一个样本可以同时拥有多个预定标签，可用每个标签一个是/否值表示。例如模拟事件可同时带有“连接超时”和“重试激增”标签，不能强行选一。标签集合不是无监督发现的簇。 [来源](https://scikit-learn.org/stable/modules/multiclass.html)

### AI-K0024｜分类阈值（Classification Threshold）

将模型给出的分值转成类别的决策规则。例如规定分值 ≥0.7 则交人工，0.65 不交；把阈值降到 0.6，同样的分值就会交人工。可以只改变阈值而不重新训练；阈值的优劣需要结合错误代价和验证数据。 [来源](https://developers.google.com/machine-learning/crash-course/classification/thresholding)

### AI-K0025｜数值回归（Numerical Regression）

预测的目标是有数量意义的数值，例如估计一次模拟 SQL 请求耗时 132.5 毫秒。数值之间的距离有含义，100 与 110 的差值是 10 毫秒。若只是用 0、1、2 编码数据库、网络和应用类别，它仍是分类，不是回归。 [来源](https://developers.google.com/machine-learning/crash-course/linear-regression)

### AI-K0026｜多输出回归（Multioutput Regression）

一个样本可预测多个数值目标，例如同一模拟请求预计耗时 120 毫秒、内存增量 8 MB；返回两个数值而非一个标量。各目标的单位、误差容忍度需分别定义。相比多标签分类，这些不是是/否指示值，而是数值。 [来源](https://scikit-learn.org/stable/modules/multiclass.html)

### AI-K0027｜簇标识置换（Cluster ID Permutation）

簇 ID 是分组标识，不具有固定业务语义或大小顺序。若两次聚类都把日志 A、C 分在一起，把 B、D 分在一起，第一次分别叫簇 0、1，第二次叫 1、0，则分组关系相同。比较聚类时应比较样本归属关系，不只比较编号。 [来源](https://developers.google.com/machine-learning/clustering/overview)

### AI-K0028｜软聚类（Soft Clustering）

有些聚类方法（如高斯混合模型）可返回样本属于各成分的概率，而不是仅给一个编号。模拟日志 X 的归属概率可为 0.55、0.45，说明模型在两个成分之间较不确定。成分概率并非某业务根因已被证实的概率。 [来源](https://scikit-learn.org/stable/modules/mixture.html)

### AI-K0029｜条件式生成（Conditional Generation）

生成结果可以依赖一个明确的输入条件，例如把模拟堆栈和错误码转成中文摘要。输出是由条件约束的新文本，不必是预定义类别；同一个输入可以有多种语义合理的表述。摘要须保留关键事实，而不是随意编造缺失信息。 [来源](https://huggingface.co/docs/transformers/tasks/summarization)

### AI-K0030｜输出结构约束（Output Schema Constraint）

需求不是只能输出一段文字，也可以要求生成符合约定字段和类型的对象，例如 {"category":"database","evidence":[]}。这是已讨论过的结构化输出概念的具体新边界：结构合规只表示字段、类型等满足约定，不表示分类正确、证据真实；业务语义还需独立校验。 [来源](https://developers.openai.com/api/docs/guides/structured-outputs)

## 二、概念关系与实战思考

同样的模拟 Oracle/Java 错误事件，若需要判断是否升级人工排查，是二分类；预测预计排查时间是回归；发现未知日志模式是聚类；根据已有证据整理说明是条件生成。学习范式描述模型如何学习，任务类型描述需要什么输出，两者是不同视角。

实战小任务：设计模拟诊断工具的四种接口，分别写出输入、输出 Java 类型（例如 boolean、double、簇 ID、报告对象）、输出含义和一项核验要求。无需接入真实业务系统。记录实践是否完成，暂不认定阶段已通过。

学习调整：Day 001 首测 9/10，Day 002 首测 8/10，合计 17/20（85%），仅 2 次完整首次测验，未满足三次 ≥80% 的提难规则，也不触发降量。维持 10+10；第 8、10 题是新情境复习，分别复核发现无标签结构与上下文/权重区别，不计为新知识。

## 三、10 道选择题（单选）

**原始题目**：[打开独立互动测验](quiz.html)，提交后可查看解析。1–6 理解，7–8 应用，9–10 辨析；第 8、10 题为隔时复习。

**AI-Q0021｜原理理解（AI-K0021）** 只需要判定模拟调用是否超时（超时/未超时），且每条调用只能选一个，属于哪种任务？

A. 数值回归　B. 二分类　C. 多标签分类　D. 条件式生成

**AI-Q0022｜原理理解（AI-K0022）** 工单必须在三个预定支持组中恰选一组。最贴切的输出是什么？

A. 一个三选一类别　B. 任意多组标签　C. 各组自由文本　D. 一个无单位的连续数值

**AI-Q0023｜原理理解（AI-K0023）** 一条模拟服务事件可同时标记“缓存失效”和“慢查询”。哪种输出更合适？

A. 只选一个标签　B. 仅预测耗时　C. 聚类的一个编号　D. 多个预定标签组成的集合

**AI-Q0024｜原理理解（AI-K0025 / AI-K0026）** 目标输出为某模拟接口的预计延迟（ms）及预计内存占用（MB），哪一种任务直接匹配？

A. 二分类　B. 多标签分类　C. 多输出回归　D. 无监督聚类

**AI-Q0025｜原理理解（AI-K0027）** 聚类结果甲：A、C 属于簇 0，B、D 属于簇 1；乙：A、C 属于簇 1，B、D 属于簇 0。两次分组关系如何？

A. 相同，仅簇编号互换　B. 一定不同，因为 0 和 1 大小不同　C. 甲一定更准确　D. 乙变成有监督分类

**AI-Q0026｜原理理解（AI-K0028）** 某软聚类模型输出模拟日志属于成分甲的概率 0.55，属于乙的概率 0.45。能直接读出什么？

A. 故障一定由甲引起　B. 模型对成分归属存在不确定性　C. 该日志等于两条日志　D. 乙的真实根因已经排除

**AI-Q0027｜场景应用（AI-K0024）** 人工升级规则明确为分值 ≥ 阈值时触发。分值固定为 0.65，阈值由 0.70 调至 0.60。结果如何？

A. 两次都不触发　B. 两次都触发　C. 从触发变成不触发　D. 从不触发变成触发

**AI-Q0028｜场景应用·隔时复习（AI-K0013）** 测试员取得 120 条从未标注的模拟 Java 日志，没有约定任何故障类别，希望先发现重复出现的模式再命名。应优先做什么？

A. 监督预测已知故障标签　B. 预测每条处理时长　C. 按样本相似性发现分组　D. 生成一篇摘要

**AI-Q0029｜误区辨析（AI-K0029 / AI-K0030）** 模型依据模拟异常片段生成符合字段约束的 JSON 摘要。程序验证字段类型均正确。哪项结论最严谨？

A. 输出结构合规，事实与证据真实性还需核对　B. 已经证明故障根因正确　C. 所有原始日志必然已入训练参数　D. 它只能是监督分类

**AI-Q0030｜误区辨析·隔时复习（AI-K0008 / AI-K0009）** 两套相同的固定权重诊断模型接收同一模拟错误；仅乙的本次请求附有术语表，乙产生不同解释。服务明确没有在线训练。可以得出什么结论？

A. 乙完成了微调　B. 乙永久记住术语表　C. 乙的根因已验证　D. 乙可以利用当次上下文而不修改权重

## 四、答题与复习记录

本课真实作答状态见 [本月学习记录](../../../records/2026-12/learning-records.md)；网页访问者练习仅保存在本机浏览器。

## 五、延伸阅读

- [Google · ML 任务概览](https://developers.google.com/machine-learning/intro-to-ml/what-is-ml)

- [scikit-learn · 多类别、多标签与多输出](https://scikit-learn.org/stable/modules/multiclass.html)

- [Google · 分类阈值](https://developers.google.com/machine-learning/crash-course/classification/thresholding)

- [Google · 线性回归](https://developers.google.com/machine-learning/crash-course/linear-regression)

- [Google · 聚类概览](https://developers.google.com/machine-learning/clustering/overview)

- [scikit-learn · 高斯混合模型](https://scikit-learn.org/stable/modules/mixture.html)

- [Hugging Face · 摘要任务](https://huggingface.co/docs/transformers/tasks/summarization)

- [OpenAI · Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)

[互动测验](quiz.html) · [本月目录](../README.md) · [返回学习中心](../../../README.md)
