![Daniel · Java Backend and AI Agents](./header.svg)

我是 Daniel，计算机科学与技术硕士在读，专注 **Java 后端与 AI Agent 应用开发**。我喜欢从一个具体故障出发，沿着代码找到原因，再用测试验证修改。

## 近期项目

### [PetClinic · 宠物登记与规则问答助手](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent)

`Java`　`Spring AI`　`Ollama`　`RAG`　`MCP`

**如果模型提取错了字段，怎样避免直接写入档案？** 模型只负责起草，前台核对后再提交。两个请求同时确认同一张草稿时，后端在事务中锁定草稿并复用已生成的宠物编号。

规则查询结合 BM25 和向量检索。12 道留出正例中，正确条款进入前三的题数从 7 道增至 9 道，排在首位的题数却从 6 道降到 5 道。评测记录保留了逐题排名和选错条款的案例。

[本地运行](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent#本地演示) · [检索评测](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent/blob/main/docs/registration-evaluation.md) · [只读 MCP 工具](https://github.com/Daniel-yyx-cqy/petclinic-registration-agent/tree/main/tools/registration-mcp)

### [LSM Tree · 嵌入式键值存储引擎](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine)

`Java`　`NIO`　`WAL`　`SSTable`　`Concurrency`

**磁盘仍在工作，为什么写线程停住了？** 前台持锁等队列空位，后台需要同一把锁才能完成清理。将容量检查移到追加 WAL 之前，队列积压时通过 `Condition` 释放写锁等待。

归并时，每份文件只保留一个当前候选，同键按版本优先级取值。持续写入用例覆盖 1,000 万次写入，正常关闭并重新打开引擎后，按固定随机种子抽查 1,000 次并比对完整值。

[读写路径](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine/blob/main/src/main/java/com/yumi/lsm/Tree.java) · [归并回归测试](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine/blob/main/src/test/java/com/yumi/lsm/CompactionVersionTest.java) · [持续写入测试](https://github.com/Daniel-yyx-cqy/lsm-tree-storage-engine/blob/main/src/test/java/com/yumi/lsm/Tree10000000LargeValueTest.java)
