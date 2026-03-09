---
name: knowledge-builder
description: 从当前对话中提取有价值的计算机科学与软件工程知识，整理到用户的个人知识库 ~/cs-knowledge/。当对话中涉及编程语言机制、系统架构、设计模式、数据库原理、操作系统、网络协议、算法、编译原理、部署运维、开发工具等通用CS知识的讨论、解释或对比时，应使用此 skill。当用户和 Claude 深入讨论了某个技术概念的原理（如"为什么 Go 的 map 不是并发安全的"）、对比了不同技术方案的优劣（如"Redis vs Memcached"）、解释了某个工具或框架的内部机制（如"Webpack 的 tree shaking 怎么实现的"）、讨论了架构决策的取舍（如"为什么选微服务而不是单体"）时，即使用户没有明确说"提取知识"，也应主动触发此 skill。当用户说"提取知识"、"整理知识"、"更新知识库"、"记录一下"时也应触发。
---

# Knowledge Builder

从当前对话中提取通用计算机科学与软件工程知识，去重后写入结构化知识库。

## 知识库位置

`~/cs-knowledge/`

## 工作流程

### 1. 提取

回顾当前对话全部内容，识别值得沉淀的通用 CS 知识。参见 [references/extraction-rules.md](references/extraction-rules.md) 了解提取范围和排除规则。

如果对话中没有值得提取的知识，告知用户"本次对话未发现需要沉淀的通用知识"，然后停止。

### 2. 标准化

- 概念名和文件名使用标准 CS 英文术语，小写加下划线（如 `context_switch.md`）
- 同义概念归并（如 goroutine 归入 coroutine 条目，保留各自特色说明）
- 一个概念一个文件，粒度适中

### 3. 分类

将知识归入 `~/cs-knowledge/concepts/` 下的子目录。参见 [references/category-guide.md](references/category-guide.md) 了解分类规则。如果子目录不存在，先创建。

### 4. 去重

1. 读取 `~/cs-knowledge/meta/concept_index.json`
2. 概念已存在 → 读取已有文件，按合并策略更新内容。参见 [references/merge-rules.md](references/merge-rules.md)
3. 概念不存在 → 创建新文件

### 5. 写入知识卡片

使用结构化格式写入。参见 [references/card-template.md](references/card-template.md) 了解卡片格式、difficulty/status 判断标准和内容质量要求。参见 [examples/coroutine.md](examples/coroutine.md) 了解示例卡片。

### 6. 更新索引

更新 `~/cs-knowledge/meta/concept_index.json`，先读取已有内容再合并，不覆盖已有数据。格式参见 [references/meta-format.md](references/meta-format.md)。

### 7. 更新知识图谱

更新 `~/cs-knowledge/graph/knowledge_graph.json`，先读取已有内容再合并。格式参见 [references/meta-format.md](references/meta-format.md)。

### 8. 输出报告

完成后向用户输出：

1. **本次提取的知识点**：概念名 + 分类
2. **操作类型**：新增 / 更新
3. **知识缺口**：related 中引用了知识库中不存在的概念，提示为学习方向
4. **分类覆盖统计**：按分类输出各状态的概念数量（如 `compilers: 1 seed / 2 growing / 1 mature`），帮助用户识别薄弱领域
5. **知识库统计**：当前总概念数

## 核心原则

- **准确性优先**：不确定的标注 status 为 seed，宁缺毋滥
- **实用导向**：内容对工程实践有帮助，不只是学术定义
- **渐进积累**：多次讨论同一概念时升级 status 并丰富内容
- **保持关联**：尽可能建立概念间联系
- **不要凑数**：只提取确实讨论过且有实质内容的知识
- **修正错误**：如果对话中有不准确的理解，在卡片中修正
- **水平适配**：根据用户在对话中展现的理解深度调整内容
