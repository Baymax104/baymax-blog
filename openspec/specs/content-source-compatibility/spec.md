# content-source-compatibility Specification

## Purpose

保持本站已有文章、图片和项目配置的维护入口，使官方新版主题能够读取既有内容结构，并保留路由、项目上架与文章聚合语义，避免主题升级迫使用户批量修改内容或维护重复配置。

## Requirements

### Requirement: 只读适配旧内容输入

系统 SHALL 在内存中转换本站旧内容字段，Doctor 与构建使用相同规则，不回写 Markdown 或图片。

#### Scenario: 保留 Topic 来源与地址

- **WHEN** source/topic 中的文章使用 topic 字段
- **THEN** 作为 v2 Topic 成员渲染，保留详情标题和原 URL，参与既有博客聚合

#### Scenario: 旧页面横幅与侧栏

- **WHEN** 页面声明 banner、banner_info 或字符串侧栏
- **THEN** 新版使用等价配置渲染，原文件字节不变

### Requirement: 项目上架不改变成员可访问性

系统 SHALL 从项目自身 published、sort 派生索引上架和降序排列，且不上架不会删除详情路由或自动禁止搜索。

#### Scenario: 未上架项目

- **WHEN** 项目 published 为 false 或省略
- **THEN** 不出现在项目索引，已有详情页仍可访问，搜索遵循原独立设置

### Requirement: Topic 聚合保持原选择规则

系统 SHALL 以项目 tree 选择加入首页、最近更新及分类标签的 Topic 文章，并保留分级分类、摘要和原始详情路径。

#### Scenario: 未选入聚合的文章

- **WHEN** Topic 文章不在对应项目 tree 中
- **THEN** 不增加到博客聚合列表，但保留详情路由

#### Scenario: 列表与详情标题

- **WHEN** Topic 文章进入博客列表
- **THEN** 列表显示专栏标题前缀，详情标题与 giscus 匹配标题不变
