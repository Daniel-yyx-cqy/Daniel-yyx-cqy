![Daniel · Java Backend and AI Agents](./header.svg)

我是 Daniel，计算机科学与技术硕士在读，关注 **Java 后端与 AI Agent 应用开发**。最近在做两个项目，分别研究模型参与业务写入时的可靠性，以及存储引擎批量读取的开销。

## [PetClinic · 宠物登记与规则问答助手](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent)

`Java`　`Spring AI`　`Ollama`　`RAG`　`MCP`　`MySQL`

**两位前台分别起草了 Coco 和 COCO，会建两份档案吗？**

模型可以起草登记单，前台核对后才能提交。两份草稿各有自己的行锁，仍可能同时通过重名检查。我把同一主人的确认操作串行化，保留同一草稿重试时返回原编号的逻辑。H2 上复现了 10 轮并发冲突，修改后每轮只写入一条记录，另一份草稿收到 409。

**模型只能选候选编号，还会答错吗？**

规则查询用 BM25 和向量检索召回条款，按 RRF 合并排名。后端用候选编号构造 JSON Schema，允许模型选一条或拒答，再校验编号并回填原文。在 36 道自建题的开关对照中，未通过输出校验的请求从 23 次降到 0 次。24 道正例里，选对的从 10 道增加到 14 道，仍有 3 道选错、7 道拒答。

[本地演示](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent#本地演示) · [并发与选条实验](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent/blob/main/docs/registration-upgrade.md) · [逐题结果](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent/blob/main/docs/selection-cases.tsv) · [MCP 工具](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent/tree/main/tools/registration-mcp)

## [LSM-Tree · Java 嵌入式键值存储引擎](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine)

`Java`　`NIO`　`WAL`　`SSTable`　`JMH`

**一次查 128 个不同的键，能少解码多少次数据块？**

`multiGet` 先按键内容排序去重，从新到旧查找，只对还没找到的键读取下一层。同一数据块里的请求合并处理，再按输入顺序返回。用每块 8 条记录的单张 SSTable 测试，128 个键全部命中，读块与解码调用从 128 次减少到 16 次。键分散在不同块时，这部分收益就会消失。

对间距规则的块边界，先用插值估算位置，再比较完整键。分布偏斜或键长不一时回退二分。JMH 单线程测得，1,024 个等距块的内存索引定位平均耗时从标准二分的 26.87 ns 降至 9.72 ns，计时不含读盘和解码。

[批量查询实现](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine/blob/main/docs/multi-get.md) · [五组索引基准](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine/blob/main/docs/block-index.md) · [JMH 数据](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine/blob/main/docs/index-jmh.csv) · [千万条写入与重开测试](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine/blob/main/src/test/java/com/yumi/lsm/Tree10000000LargeValueTest.java)
