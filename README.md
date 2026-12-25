# hanserstep · AI 应用开发与 Python 后端

我用 Python 开发工单和知识库工具，关注模型误判后的人工复核、检索效果评估，以及自动化操作前的审批。

## [工单分流台](https://github.com/hanserstep/lora-intent)

输入「JVM 元空间溢出」，模型可能误判为磁盘故障。值班人员可以把分类改成内存，系统会同时保存模型建议和人工结论，方便回看错例。

[![工单分流台运行截图，展示慢查询识别和 JVM 故障改判记录](https://raw.githubusercontent.com/hanserstep/lora-intent/master/docs/triage.png)](https://github.com/hanserstep/lora-intent#本地运行)

使用 Qwen2.5-0.5B-Instruct 和 LoRA 做六分类。140 条合成工单用于训练，另用 61 条来自不同模板的工单测试。微调前答对 24 条，微调后答对 51 条。

[本地运行](https://github.com/hanserstep/lora-intent#本地运行) · [复核逻辑](https://github.com/hanserstep/lora-intent/blob/master/desk/server.py) · [评测与错例](https://github.com/hanserstep/lora-intent#模型评测)

## 其他项目

| 项目 | 解决的问题 | 验证方式 |
| --- | --- | --- |
| [知识库检索与问答](https://github.com/hanserstep/rag-production) | 如何比较向量、BM25、融合和重排的效果？ | [50 条问题的检索对照](https://github.com/hanserstep/rag-production/blob/master/eval/EVAL_REPORT.md) |
| [运维排障 Agent](https://github.com/hanserstep/ops-agent) | 审批时进程中断，能否恢复并避免重复操作？ | [离线审批演示](https://github.com/hanserstep/ops-agent#先跑一次审批) |
| [资产工单 API](https://github.com/hanserstep/workorder-api) | 两个人同时领取工单时，怎样保证只有一人成功？ | [并发与事务测试](https://github.com/hanserstep/workorder-api/blob/main/tests/test_workflow.py) |

也做过[日志异常检测](https://github.com/hanserstep/llm-log-analyzer)和[多角色代码审查](https://github.com/hanserstep/multi-agent-code-review)。
