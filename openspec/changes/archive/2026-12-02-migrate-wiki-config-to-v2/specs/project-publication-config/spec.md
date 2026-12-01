## MODIFIED Requirements

### Requirement: Project publication order is local to project data

系统 SHALL 按各项目配置降序排列已发布项目：Wiki 使用 `listing.order`，Topic 继续使用 `sort`；缺省排序值为 0。

#### Scenario: Wiki index preserves migrated order

- **WHEN** 已发布 Wiki 配置了 `listing.order`
- **THEN** 展示墙按该值降序排列，无需中央清单

#### Scenario: Topic index preserves migrated order

- **WHEN** 已发布 Topic 配置了 `sort`
- **THEN** Topic 索引继续按 `sort` 降序排列
