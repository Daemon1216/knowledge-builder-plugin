# 元数据格式

## concept_index.json

位置：`~/cs-knowledge/meta/concept_index.json`

用于去重检查和知识库统计。

```json
{
  "concepts": {
    "coroutine": {
      "category": "operating_system",
      "file": "concepts/operating_system/coroutine.md",
      "difficulty": "intermediate",
      "status": "growing",
      "related": ["thread", "scheduler", "context_switch"],
      "updated": "2025-01-15"
    },
    "tcp_handshake": {
      "category": "networking",
      "file": "concepts/networking/tcp_handshake.md",
      "difficulty": "beginner",
      "status": "mature",
      "related": ["tcp", "syn_flood"],
      "updated": "2025-01-20"
    }
  }
}
```

## knowledge_graph.json

位置：`~/cs-knowledge/graph/knowledge_graph.json`

维护概念之间的关系网络，用于发现知识缺口。

```json
{
  "nodes": [
    { "id": "coroutine", "category": "operating_system" },
    { "id": "thread", "category": "operating_system" },
    { "id": "scheduler", "category": "operating_system" }
  ],
  "edges": [
    { "from": "coroutine", "to": "thread", "relation": "对比" },
    { "from": "coroutine", "to": "scheduler", "relation": "依赖" }
  ]
}
```

### relation 类型

| 类型 | 含义 | 方向约定 | 示例 |
|------|------|---------|------|
| `依赖` | A 的理解需要先理解 B | from=依赖方, to=被依赖方 | coroutine → scheduler |
| `对比` | A 和 B 经常被对比 | 只建一条边，from 取字母序靠前者 | coroutine → thread |
| `组成` | A 是 B 的组成部分 | from=部分, to=整体 | jit_compilation → compilation_pipeline |
| `实现` | A 是 B 的一种实现 | from=具体实现, to=抽象概念 | goroutine → coroutine |
| `扩展` | A 在 B 基础上扩展 | from=扩展者, to=基础 | http2 → http |
| `应用` | A 使用了 B | from=使用方, to=被使用方 | connection_pool → thread |

**重要**：同一对概念之间同一类型的 relation 只建一条边，避免循环。如果 A → B 是"组成"，不要再建 B → A "组成"。"对比"关系是对称的，只需建一条边。

### 更新规则

- 先读取已有 JSON 内容
- 合并新数据，不覆盖已有条目
- nodes 按 id 去重
- edges 按 from+to+relation 去重
