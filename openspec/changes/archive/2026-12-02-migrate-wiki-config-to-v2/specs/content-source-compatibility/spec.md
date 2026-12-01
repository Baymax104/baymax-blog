## MODIFIED Requirements

### Requirement: 项目上架不改变成员可访问性

系统 SHALL 从项目自身 `published` 派生索引上架，Wiki 按 `listing.order`、Topic 按 `sort` 降序排列；不上架不会删除详情路由或自动禁止搜索。

#### Scenario: 未上架项目

- **WHEN** 项目 `published` 为 false 或省略
- **THEN** 不出现在项目索引，已有详情页仍可访问，搜索遵循独立设置

## ADDED Requirements

### Requirement: Wiki 项目直接使用原生配置

系统 SHALL 直接读取 Wiki 项目的 Stellar 2.0 字段与本站 `published` 扩展，不依赖旧项目字段转换，保留已有页面和 Topic 的只读兼容。

#### Scenario: 原生 Wiki 配置

- **WHEN** 项目声明 `route.path`、`navigation.tree`、`hero.enabled`、`footer`、数组 `tags` 与 `listing.order`
- **THEN** 生成原有目录、首页和路由，并通过项目独立发布状态控制展示墙
