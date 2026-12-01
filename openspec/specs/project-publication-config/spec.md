# project-publication-config Specification

## Purpose

以各 Wiki 和 Topic 项目文件中的 published 独立控制索引上架；Wiki 使用 listing.order，Topic 使用官方最新成员日期排序，避免维护中央清单。

## Requirements

### Requirement: Project publication is configured per project

The system SHALL use each wiki or topic project's own data file as the source of truth for whether that project is listed on public index pages.

#### Scenario: Published topic appears on topic index

- **WHEN** a topic data file under `source/_data/topic/` declares `published: true`
- **THEN** the topic index MUST include that topic if it has matching topic pages

#### Scenario: Unpublished topic is omitted from topic index

- **WHEN** a topic data file omits `published` or declares `published: false`
- **THEN** the topic index MUST NOT include that topic

#### Scenario: Published wiki appears on wiki index

- **WHEN** a wiki data file under `source/_data/wiki/` declares `published: true`
- **THEN** the wiki index MUST include that wiki if it has matching wiki pages

#### Scenario: Unpublished wiki is omitted from wiki index and filters

- **WHEN** a wiki data file omits `published` or declares `published: false`
- **THEN** the wiki index and wiki tag filters MUST NOT include that wiki

### Requirement: Project publication order is local to project data

系统 SHALL 使用 Wiki 项目 listing.order 降序排列 Wiki，使用官方最新成员日期逻辑排列 Topic，不维护 Topic 项目 sort 或中央顺序清单。

#### Scenario: Topic index preserves migrated order

- **WHEN** 多个已发布 Topic 存在可列出成员
- **THEN** 项目按最新成员日期降序排列，日期相同时保留稳定顺序

#### Scenario: Wiki index preserves migrated order

- **WHEN** 生成 Wiki 索引
- **THEN** 仍按项目 listing.order 降序排列

### Requirement: Central publication list files are not required

The system SHALL render wiki and topic index pages without reading `source/_data/wikis.yml` or `source/_data/topics.yml`.

#### Scenario: Central list files are absent

- **WHEN** `source/_data/wikis.yml` and `source/_data/topics.yml` do not exist
- **THEN** the build MUST still render wiki and topic indexes from per-project data files
