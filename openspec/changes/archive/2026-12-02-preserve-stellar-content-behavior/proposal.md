# 保留内容与项目上架逻辑

## Why

v2 默认要求 Topic 来自 posts 且使用新字段。本站已有 source/topic 页面与 published、sort、tree 工作流，需要在不编辑文章的前提下接入新版模型。

## What Changes

- 在统一解析边界只读转换本站实际存在的旧 Front Matter 和项目字段。
- 支持 source/topic 作为 Topic 内容源，保留详情 URL 与标题。
- 从各项目 published、sort 派生索引上架与顺序，成员搜索和详情路由独立。
- 恢复 Topic 在首页、最近更新、分类、标签中的聚合及摘要，保留 tree 选择与分类层级。
- Doctor 与构建共用转换规则，继续执行 v2 校验。

## Capabilities

### New Capabilities

- `content-source-compatibility`: 不回写文章的内容输入适配与项目索引派生。

### Modified Capabilities

无。Topic 聚合已有规范，本阶段恢复既有行为而不改变要求。

## Impact

主题内容解析、归属和发现、项目索引、博客聚合与对应 helper。受保护内容保持原样，站点动态组件另行迁移。
