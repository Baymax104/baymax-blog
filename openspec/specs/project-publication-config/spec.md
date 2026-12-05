# project-publication-config Specification

## Purpose

以各 Wiki 和 Topic 项目文件中的 `published` 独立控制索引上架；Wiki 使用 `listing.order`，Topic 按默认日期降序系列的首篇成员日期排列，无需维护中央清单。

## Requirements

### Requirement: Project publication is configured per project

系统 SHALL 以各 Wiki 或 Topic 项目自身的数据文件作为项目是否出现在公开索引中的唯一配置来源。

#### Scenario: 已发布 Topic 显示在索引中

- **WHEN** `source/_data/topic/` 下的项目声明 `published: true`，且有可列出的成员文章
- **THEN** Topic 索引 MUST 包含该项目

#### Scenario: 未发布 Topic 不显示在索引中

- **WHEN** Topic 项目省略 `published` 或声明 `published: false`
- **THEN** Topic 索引 MUST NOT 包含该项目

#### Scenario: 已发布 Wiki 显示在索引中

- **WHEN** `source/_data/wiki/` 下的项目声明 `published: true`，且有对应 Wiki 页面
- **THEN** Wiki 索引 MUST 包含该项目

#### Scenario: 未发布 Wiki 不显示在索引及筛选中

- **WHEN** Wiki 项目省略 `published` 或声明 `published: false`
- **THEN** Wiki 索引与 Wiki 标签筛选 MUST NOT 包含该项目

### Requirement: Project publication order is local to project data

系统 SHALL 使用 Wiki 项目 `listing.order` 降序排列 Wiki，以 Topic 原生系列首篇成员的日期降序排列 Topic；本站系列默认按 `date` 降序排列，因此索引按最新成员日期排序。不维护旧的 Topic 顶层 `sort` 或中央顺序清单。

#### Scenario: Topic 索引按成员日期稳定排序

- **WHEN** 多个已发布 Topic 存在可列出成员，且系列使用默认的 `date` 降序排列
- **THEN** 项目按最新成员日期降序排列，日期相同时保留稳定顺序

#### Scenario: Wiki 索引按项目顺序排序

- **WHEN** 生成 Wiki 索引
- **THEN** 按项目 `listing.order` 降序排列

### Requirement: Central publication list files are not required

系统 SHALL 从各项目文件生成 Wiki 和 Topic 索引，不读取 `source/_data/wikis.yml` 或 `source/_data/topics.yml` 中央清单。

#### Scenario: 无中央清单仍可生成索引

- **WHEN** `source/_data/wikis.yml` 和 `source/_data/topics.yml` 不存在
- **THEN** 构建 MUST 仍可根据各项目数据文件生成 Wiki 和 Topic 索引
