# 分类指南

所有知识卡片存放在 `~/cs-knowledge/concepts/` 下的子目录中。

## 分类目录

| 目录 | 内容范围 | 典型概念举例 |
|------|---------|------------|
| `programming_languages/` | 语言特性、类型系统、运行时、标准库、内存模型 | closure, generics, garbage_collection, async_await |
| `software_architecture/` | 设计模式、架构模式、系统设计、DDD | singleton, mvc, event_sourcing, clean_architecture |
| `distributed_systems/` | 分布式理论、一致性、消息队列、RPC、分布式事务 | cap_theorem, raft_consensus, message_queue, idempotency |
| `database/` | 数据库原理、索引、事务、存储引擎、SQL/NoSQL | b_tree_index, mvcc, transaction_isolation, sharding |
| `operating_system/` | 进程线程、内存、文件系统、调度器、并发 | process, thread, virtual_memory, context_switch, mutex |
| `networking/` | 协议、网络模型、TLS、DNS、HTTP | tcp_handshake, http2, tls, dns_resolution, websocket |
| `algorithms/` | 算法、数据结构、复杂度分析 | binary_search, hash_table, dynamic_programming, graph_traversal |
| `compilers/` | 编译原理、解释器、AST、字节码 | lexer, parser, ast, code_generation, jit_compilation |
| `infrastructure/` | 容器、编排、CI/CD、云、监控 | docker, kubernetes, cicd_pipeline, load_balancer, observability |
| `dev_tools/` | Git、构建工具、编辑器、CLI 工具 | git_rebase, webpack, makefile, debugger |
| `coding_practices/` | 编码规范、重构、测试、代码审查 | solid_principles, unit_testing, code_review, refactoring |

## 分类原则

- 如果一个概念跨多个领域，放入**最核心**的分类
- 在知识卡片的 `related` 字段中关联其他分类下的相关概念
- 不确定时，优先选择概念**起源**的那个领域
- 如果某个子目录不存在，先创建再写入
