# Topic 原生配置迁移

## Why

Topic 仍依赖旧项目字段和页面聚合适配。改为原生 Post 来源与自动归属，减少独立实现。

## What Changes

- 将 20 篇文章移动到 `source/_posts/topic/<id>/`，仅删除 `topic:` 字段。
- **BREAKING**：接受全站 Post URL，不保留旧链接或重定向；删除项目 `tree`、`sort`。
- 项目直接使用 2.0 字段，仅保留独立 `published`；项目及文章均按官方日期逻辑排序。
- 清理旧页面归属、虚拟文章聚合与手工排序；保留列表标题前缀及其它站点功能。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `content-source-compatibility`：Topic 采用原生配置和 Post 来源。
- `project-publication-config`：独立发布，Topic 使用官方索引日期排序。
- `topic-post-integration`：原生 Post 路由与收录替代旧页面虚拟聚合。

## Impact

涉及文章移动、四份 YAML、主题 Collection 接入与聚合代码、测试及维护文档。不提交或推送，不改图片。
