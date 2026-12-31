# Day 004 · 2026-12-31｜数据集、样本与标签质量：从证据到可靠训练

> 内容及互动练习由 ChatGPT（OpenAI）生成和整理。使用模拟数据。

阶段 01 · AI 基础认知｜难度 ★★☆☆☆（提高应用与迁移；学习量不变）｜建议 20–30 分钟｜10 个新知识点，10 道选择题（含 2 道隔时复习）｜首次发布。

**今日目标：** 能把模拟日志、截图、视频组织成可追溯的事件样本，区分样本数量、标注质量、抽样偏差与跨集合污染。连续 3 次首测 90%、80%、80%，保持 10+10，适当提升应用与迁移难度。

## 一、10 个知识点

### AI-K0031｜样本粒度（Unit of Observation）

先规定一个样本代表什么：请求、工单、还是整次故障事件。模拟故障 INC-A 有截图、一条日志和视频，可能是三份证据，却只代表一个事件；按事件计数才适合评估新故障定位能力。粒度取决于业务目标，不能把文件数量等同独立事件数。 [来源](https://developers.google.com/machine-learning/crash-course/overfitting/data-characteristics)

### AI-K0032｜抽样框与选择偏差（Sampling Frame & Selection Bias）

抽样框是实际有机会被选入数据集的对象范围。只从已升级给开发人员的工单采集日志，可能漏掉测试员自行解决的常见问题；在该数据学到的规律不一定代表全体工单。增加来自同一抽样框的记录不自动消除这种偏差。 [来源](https://developers.google.com/machine-learning/guides/data-traps/quality)

### AI-K0033｜类别比例与重采样（Class Prevalence & Resampling）

真实部署环境可能只有 2% 请求超时，为训练增加超时样本，使训练集中两类各半，并不意味着真实超时率变成 50%。训练比例可以按需要调整，但评估应说明目标分布，不把人为重采样比例解释为真实发生率。 [来源](https://developers.google.com/machine-learning/crash-course/overfitting/imbalanced-datasets)

### AI-K0034｜标注协议（Annotation Protocol）

为目标定义可操作的标注准则，例如仅在确认连接失败且有对应证据时标记数据库连接故障；只有异常截图不能直接判定根因。明确模糊样本的处置办法、证据要求和审查流程，避免不同标注者用不同标准。 [来源](https://arxiv.org/abs/1803.09010)

### AI-K0035｜标注者分歧（Annotator Disagreement）

同一条模拟工单由两人独立标注，甲判网络，乙判数据库。分歧可能来自信息不足或准则不明确。应保存原始分歧、检查依据、由复核者处理；并非简单选择资历最高者就能保证真实。 [来源](https://developers.google.com/machine-learning/crash-course/numerical-data/scrubbing)

### AI-K0036｜标签噪声（Label Noise）

标签与真实目标不符，如已核实为配置错误的模拟工单被错标成 SQL 错误。模型可能将错误标签当学习信号。检查原证据、纠正或排除无法核验的样本；增加更多同样误标的样本未必提升质量。 [来源](https://developers.google.com/machine-learning/crash-course/numerical-data/scrubbing)

### AI-K0037｜未知标签与明确负例（Unknown Label vs. Negative Example）

未调查某故障是否由数据库引起，与已通过核验排除数据库原因不同。可以分别记录 unknown 与 confirmed_false，避免把空值直接填成 false 后用作监督信号。标注缺失不证明该事件没有目标特征。 [来源](https://developers.google.com/machine-learning/crash-course/overfitting/data-characteristics)

### AI-K0038｜重复样本污染（Duplicate Contamination）

重复上传相同日志，可能使该事件在训练中被系统性加权；若相同记录同时出现于训练和测试，测试表现可能夸大对真正新样本的能力。按事件目标去重，并记录哪些重复是业务上有效的独立观察。 [来源](https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets)

### AI-K0039｜同事件分组隔离（Group-aware Split）

即使截图和日志字节完全不同，也可能来自同一故障。为检验未知事件，应把相同 incidentId 的所有证据放入同一集合，检查训练和测试的事件 ID 交集为空。与 Day 001 的一般独立评估不同，今天强调跨模态关联依赖。 [来源](https://scikit-learn.org/stable/modules/cross_validation.html#cross-validation-iterators-for-grouped-data)

### AI-K0040｜数据来源与版本（Data Provenance & Versioning）

记录来源、收集条件、标注规则版本、修改历史与适用范围。例如模拟测试集 v1 用旧标注规范，v2 经证据复核；记录版本使指标变化有据可查，避免把数据变更导致的差异全归因于模型。 [来源](https://arxiv.org/abs/1803.09010)

## 二、实战：给内部错误定位助手设计数据检查

假设要评估未知故障事件（全部为教学模拟）：

| 事件 | 材料 | 原分配 |
|---|---|---|
| INC-A | 截图 | 训练 |
| INC-A | 重试日志 | 测试 |
| INC-B | 截图 | 训练 |
| INC-B | 应用日志 | 训练 |
| INC-C | 截图 | 测试 |
| INC-C | 应用日志 | 测试 |

尝试用 Java Set 或纸笔检查训练/测试的事件 ID 交集，重新分配，使交集为空；再为只有 ORA 错误截图的一条事件写出“已观察症状、待核实根因、证据来源、标注规则版本”字段。不提供真实患者或生产数据。可用一个事件作为独立分组的思路检查数据；6 份材料只是教学演示，不足以证明模型泛化。

自检要点：交集是 {INC-A}；将 INC-A、INC-B 全部放训练，INC-C 全部放测试可使交集为空。这只是验证分配规则，不是实际模型评测。

## 三、10 道选择题（单选）

**原始题目**：[打开独立互动测验](quiz.html)，提交后查看解析；第 9、10 题为隔时复习。

### AI-Q0031｜理解（AI-K0031）

一个模拟故障有 4 张截图、2 条日志和 1 段视频。若目标是统计实际故障事件数量，这些材料应如何计数？

A. 7 次故障

B. 2 次故障

C. 1 次故障，7 份证据

D. 只能按截图数计数

### AI-Q0032｜理解（AI-K0032）

训练库只收集被上报给开发组的模拟故障。想用于所有测试故障，最应先检查什么？

A. 未上报故障是否被系统性遗漏

B. 每张截图分辨率是否一致

C. 是否把文件名改成英文

D. 训练样本是否都由同一人保存

### AI-Q0033｜理解（AI-K0033）

模拟生产故障率 2%，训练时人工抽样至故障与正常各 50%。哪项判断严谨？

A. 生产故障率也变为 50%

B. 训练数据中的故障一定都误标

C. 生产系统自动变得不平衡

D. 训练比例被人为调整，不能直接代替真实比例

### AI-Q0034｜理解（AI-K0034 / AI-K0035）

两个标注者对同一模拟截图给出不同根因，但都缺少验证日志。最合理的下一步？

A. 按标注者姓名决定

B. 保留分歧，用统一规则复核证据，暂不认定根因

C. 将两个根因都当作确认正确

D. 直接删掉所有截图

### AI-Q0035｜理解（AI-K0036）

经模拟复现确认根因是配置项错误，但数据里的根因标签记录为慢 SQL。最直接的问题属于哪类？

A. 标签噪声

B. 样本无任何输入

C. 簇编号置换

D. 训练集数量不足

### AI-Q0036｜理解（AI-K0037）

某工单尚未调查是否存在网络故障。数据表的 networkFault 字段为空，最合适的语义是什么？

A. 已确认有网络故障

B. 已确认没有网络故障

C. 未知，不能直接作为确认负例

D. 故障发生概率恰好 50%

### AI-Q0037｜应用（AI-K0038 / AI-K0039）

目标是评估未见过的新事件。训练集有事件 X 的日志及事件 Y 的截图；测试集有 X 的视频及事件 Z 的日志，文件都不相同。应怎样修正？

A. 保留现状，因为文件各不相同

B. 把 X 的视频复制到训练和测试两处

C. 只改变事件 X 的文件名

D. 让 X 的全部材料进入同一集合，再检查事件 ID 交集

### AI-Q0038｜应用（AI-K0040）

同一模型两次测评准确率不同，第二次使用经过标签复核的新版模拟测试集。要解释变化，最先查什么？

A. 仅检查模型名称是否改变

B. 记录并比较测试集版本、样本、标签变更，再做可比评估

C. 直接认定模型变聪明了

D. 删掉旧数据以免干扰

### AI-Q0039｜辨析｜隔时复习（AI-K0025 / AI-K0026）

每条批处理记录要预测下一次 CPU 使用率（%）和队列清空用时（秒）两个实际数值。输出任务是什么？

A. 二分类

B. 多标签分类

C. 多输出回归

D. 无监督聚类

### AI-Q0040｜辨析｜隔时复习（AI-K0027）

聚类甲把工单 R1、R4 分到簇 7，R2、R3 分到簇 9；聚类乙只交换 7 与 9，成员不变。两次结果在分组关系上如何？

A. 分组关系完全一致

B. 所有样本都换了分组关系

C. 需要根据编号较大判断哪个更准

D. 乙变成监督学习

## 四、答题与复习记录

本课真实作答状态见 [本月学习记录](../../../records/2026-12/learning-records.md)；网页访问者练习仅保存在本机浏览器。

## 五、延伸阅读

- [Google MLCC：数据特征](https://developers.google.com/machine-learning/crash-course/overfitting/data-characteristics)
- [Google MLCC：数据清理](https://developers.google.com/machine-learning/crash-course/numerical-data/scrubbing)
- [Google MLCC：类别不平衡](https://developers.google.com/machine-learning/crash-course/overfitting/imbalanced-datasets)
- [scikit-learn：分组数据评估](https://scikit-learn.org/stable/modules/cross_validation.html#cross-validation-iterators-for-grouped-data)
- [Gebru 等：Datasheets for Datasets](https://arxiv.org/abs/1803.09010)

[互动测验](quiz.html) · [本月目录](../README.md) · [返回学习中心](../../../README.md)
