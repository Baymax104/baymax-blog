## MODIFIED Requirements

### Requirement: Project publication order is local to project data

系统 SHALL 使用 Wiki 项目 listing.order 降序排列 Wiki，使用官方最新成员日期逻辑排列 Topic，不维护 Topic 项目 sort 或中央顺序清单。

#### Scenario: Topic index preserves migrated order

- **WHEN** 多个已发布 Topic 存在可列出成员
- **THEN** 项目按最新成员日期降序排列，日期相同时保留稳定顺序

#### Scenario: Wiki index preserves migrated order

- **WHEN** 生成 Wiki 索引
- **THEN** 仍按项目 listing.order 降序排列
