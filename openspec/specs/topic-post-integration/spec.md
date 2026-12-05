# topic-post-integration Specification

## Purpose

Topic 文章通过标准 Post 目录自动归属，原生参与首页、最近更新、归档、分类和标签列表；使用全站 Post URL，保留原始文章标题、列表专栏前缀和普通文章摘要规则。

## Requirements

### Requirement: Topic articles appear in recent post lists

系统 SHALL 使用 Hexo 原生 Post 集合收录标准目录中的 Topic 文章，不再生成虚拟 Post。

#### Scenario: 首页文章列表包含 Topic 文章

- **WHEN** 文章位于 `source/_posts/topic/<id>/` 并自动归属 Topic
- **THEN** 首页使用普通 Post 的日期与 sticky 排序收录文章

#### Scenario: 博客最近更新组件包含 Topic 文章

- **WHEN** 博客最近更新组件读取 Post 集合
- **THEN** Topic 文章与普通文章一起按更新时间排列

### Requirement: Topic article list entries preserve topic navigation

系统 SHALL 保留 Topic 归属和列表标题前缀，所有文章链接采用全站 Post permalink，不保留旧 Topic 详情地址。

#### Scenario: Topic 列表链接采用全站 Post 路由

- **WHEN** Topic 文章出现在首页、分类、标签或最近更新列表
- **THEN** 链接指向当前全站规则生成的 `/posts/topic/<id>/<文章名>/`，保留目录所表达的 Topic 身份

#### Scenario: Topic 文章卡片标题使用专栏前缀

- **WHEN** Topic 文章显示为普通文章卡片
- **THEN** 列表标题继续使用专栏展示标题与原文章标题的组合

#### Scenario: Topic 详情标题保持原值

- **WHEN** 渲染 Topic 文章详情
- **THEN** 正文标题保持原文章标题，不增加专栏前缀

### Requirement: Topic articles participate in categories

系统 SHALL 根据 Topic 文章的 `categories` front matter 将其收录到分类索引与分类详情页，并保留兼容 Hexo 的分类层级元数据。

#### Scenario: 分类索引统计 Topic 文章

- **WHEN** Topic 文章声明一个或多个分类
- **THEN** `/categories/` 索引 MUST 包含这些分类，并将该文章计入分类文章数

#### Scenario: 分类详情列出 Topic 文章

- **WHEN** 读者打开 Topic 文章所属分类的详情页
- **THEN** 页面 MUST 同时列出该分类的 Topic 文章与普通文章

#### Scenario: 子分类保留层级显示

- **WHEN** Topic 文章声明如 `[一级分类, 二级分类]` 的层级分类
- **THEN** `/categories/` 索引 MUST 使用子分类元数据渲染二级分类

#### Scenario: 仅有 Topic 文章的子分类保留层级链接

- **WHEN** 某个子分类仅由 Topic 文章创建
- **THEN** 分类索引链接 MUST 保留声明的完整分类层级路径

### Requirement: Topic articles participate in tags

系统 SHALL 根据 Topic 文章的 `tags` front matter 将其收录到标签索引与标签详情页。

#### Scenario: 标签索引包含 Topic 标签

- **WHEN** Topic 文章声明一个或多个标签
- **THEN** `/tags/` 索引 MUST 包含这些标签，即使没有普通文章使用它们

#### Scenario: 标签详情列出 Topic 文章

- **WHEN** 读者打开 Topic 文章所属标签的详情页
- **THEN** 页面 MUST 同时列出该标签的 Topic 文章与普通文章

### Requirement: Existing non-topic content behavior remains compatible

系统 SHALL 在通过原生 Post 集合收录 Topic 文章时，保持普通文章、Wiki、Notebook 与 Topic 详情的既有渲染行为。

#### Scenario: 普通文章行为保持兼容

- **WHEN** 普通 `_posts` 文章在首页、分类、标签、归档或最近更新列表中渲染
- **THEN** 路径、标题、分类、标签、排序与分页 MUST 保持原有行为

#### Scenario: Wiki 与 Notebook 保持独立集合

- **WHEN** Wiki 或 Notebook 页面渲染自身列表与侧栏
- **THEN** Topic 文章的博客收录 MUST NOT 改变其页面集合与导航行为

### Requirement: Topic article post cards render excerpts

系统 SHALL 为原生 Topic Post 使用普通文章的摘要规则，优先使用显式摘要信息。

#### Scenario: 首页卡片自动生成 Topic 摘要

- **WHEN** Topic 文章没有显式 excerpt 或 description
- **THEN** 卡片按主题普通文章规则从正文生成摘要

#### Scenario: 显式摘要优先

- **WHEN** Topic 文章提供 excerpt 或 description
- **THEN** 卡片优先使用显式内容

#### Scenario: 最近更新读取原生 Post 集合

- **WHEN** 最近更新组件列出 Topic 文章
- **THEN** 读取同一 Hexo 原生 Post 集合中的已渲染文章，无需虚拟条目
