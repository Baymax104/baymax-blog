# 内容兼容设计

## Context

旧 fork e2bbf78 的 topic_tree.js、wiki_tree.js 与现有 OpenSpec 是明确维护契约。v2 2.0.0 仅从 posts 发现 Topic，直接从源文件重新读取配置，Doctor 另行扫描。因此只改 Hexo 内存 Front Matter 无法覆盖完整链路。

## Goals / Non-Goals

保留实际内容字节、目录和 URL、项目独立配置、Topic 聚合与层级分类。动态组件与外观由下一阶段处理。

## Decisions

- 在 parsePageConfig / parseCollectionConfig 的输入边界统一只读转换已有旧字段，保留新字段优先级；继续走标准 Schema。
- 仅 source/topic 下已声明 Topic 归属的 page 按逻辑 posts 进入内容发现和归属。既有普通 page、wiki、notebook 不改变分类。
- published 与 sort 从原项目文件派生运行时 Wiki shelf 和 Topic publish_list，不新增手工清单，成员 visibility 单独控制。
- Topic 博客聚合使用派生条目和局部 generator 包装，不向 Warehouse 持久 posts 写入、不让 RSS/归档无意扩大范围。
- 列表标题只改 ViewModel.render.listing，不改源文章 title；最近更新、分类、标签使用同一派生集合。
- Doctor 读取实际子模块默认配置，并跳过默认不渲染的草稿，避免检查结果与构建不一致。

## Risks / Trade-offs

- source/topic 的长期支持增加小范围 fork 差异，但满足用户不移动文章的明确契约。
- 原分类层级、去重、排序、刷新后幂等性用真实站点输出与针对边界的任务级验证核验。
