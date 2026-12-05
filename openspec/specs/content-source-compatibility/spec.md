# content-source-compatibility Specification

## Purpose

Wiki 与 Topic 使用原生项目字段和标准目录推导归属，独立维护项目发布状态。Topic 使用全站 Post 路由与收录机制；保留仍在使用的页面表现适配及文章、图片维护边界。

## Requirements

### Requirement: 项目上架不改变成员可访问性

系统 SHALL 按项目发布配置规范控制项目索引上架与排序；项目不上架不删除成员文章路由或禁止搜索，成员仍遵循自身可见性设置。

#### Scenario: 未上架项目

- **WHEN** 项目 `published` 为 `false` 或省略
- **THEN** 不出现在项目索引，成员文章仍可访问并遵循独立可见性设置

### Requirement: Wiki 项目直接使用原生配置

系统 SHALL 直接读取 Wiki 项目的 Stellar 2.0 字段与本站 `published` 扩展，不依赖旧项目字段转换，保留仍在使用的页面表现字段只读适配。

#### Scenario: 原生 Wiki 配置

- **WHEN** 项目声明 `route.path`、`navigation.tree`、`hero.enabled`、`footer`、数组 `tags` 与 `listing.order`
- **THEN** 生成原有目录、首页和路由，并通过项目独立发布状态控制展示墙

### Requirement: 原生 Topic 与页面表现适配

系统 SHALL 保留仍在使用的页面横幅、侧栏等只读适配；Wiki 与 Topic 项目直接使用 2.0 字段，Topic 文章使用标准 Post 目录自动归属，不再适配 source/topic 页面。

#### Scenario: Topic 原生归属

- **WHEN** 文章位于 `source/_posts/topic/<id>/` 且存在对应项目配置
- **THEN** 自动归属对应 Topic，按全站 Post permalink 生成 URL，无需 topic 或 collection 头字段

#### Scenario: 旧页面横幅与侧栏

- **WHEN** 页面声明 banner、banner_info 或字符串侧栏
- **THEN** 新版使用等价配置渲染，原文件字节不变

### Requirement: Topic 使用原生 Post 收录

系统 SHALL 通过 Hexo 原生 Post 集合将 Topic 文章收录至博客及分类标签列表，成员由目录决定；系列列表使用原生 `listing.sort`，默认按 `date` 降序排列，不使用手工 `tree`。

#### Scenario: Topic 成员自动收录

- **WHEN** 用户在标准 Topic Post 目录新增文章
- **THEN** 自动加入对应 Topic 与博客列表，无需维护成员清单
