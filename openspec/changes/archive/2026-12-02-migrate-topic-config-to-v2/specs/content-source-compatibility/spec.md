## ADDED Requirements

### Requirement: 原生 Topic 与页面表现适配

系统 SHALL 保留仍在使用的页面横幅、侧栏等只读适配；Wiki 与 Topic 项目直接使用 2.0 字段，Topic 文章使用标准 Post 目录自动归属，不再适配 source/topic 页面。

#### Scenario: Topic 原生归属

- **WHEN** 文章位于 `source/_posts/topic/<id>/` 且存在对应项目配置
- **THEN** 自动归属对应 Topic，按全站 Post permalink 生成 URL，无需 topic 或 collection 头字段

#### Scenario: 旧页面横幅与侧栏

- **WHEN** 页面声明 banner、banner_info 或字符串侧栏
- **THEN** 新版使用等价配置渲染，原文件字节不变

### Requirement: Topic 使用原生 Post 收录

系统 SHALL 通过 Hexo 原生 Post 集合将 Topic 文章收录至博客及分类标签列表，成员由目录决定，系列列表按原生日期排序，不使用手工 tree。

#### Scenario: Topic 成员自动收录

- **WHEN** 用户在标准 Topic Post 目录新增文章
- **THEN** 自动加入对应 Topic 与博客列表，无需维护成员清单

## MODIFIED Requirements

### Requirement: 项目上架不改变成员可访问性

系统 SHALL 从项目自身 published 派生索引上架；Wiki 按 listing.order，Topic 按最新成员日期排序；不上架不删除文章路由或禁止搜索。

#### Scenario: 未上架项目

- **WHEN** 项目 published 为 false 或省略
- **THEN** 不出现在项目索引，成员文章仍可访问并遵循独立可见性设置

## REMOVED Requirements

### Requirement: 只读适配旧内容输入

**Reason**: Topic 不再使用旧页面来源和归属字段。
**Migration**: 移入标准 Post 目录并删除 topic 字段；仍在使用的页面表现字段适配由新要求保留。

### Requirement: Topic 聚合保持原选择规则

**Reason**: 用户明确取消 tree 成员选择与手工顺序。
**Migration**: 使用标准目录归属、原生 Post 收录和日期排序；保留列表前缀行为。
