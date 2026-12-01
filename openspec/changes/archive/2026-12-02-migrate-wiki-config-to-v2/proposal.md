# Wiki 配置迁移至 Stellar 2.0

## Why

本站 Wiki 项目仍依赖旧字段转换。将配置文件直接改写为 2.0 结构，同时保留各项目独立发布和排序入口。

## What Changes

- **BREAKING**：Wiki 项目 YAML 使用原生字段，不再转换旧项目字段；文章 Front Matter 的兼容不受影响。
- 保留项目 `published` 扩展，以 `listing.order` 替代 `sort`；展示墙从解析后的项目配置生成。
- 保留目录、首页、详情路由、搜索与上架顺序；不修改文章或图片。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `project-publication-config`：Wiki 排序字段变为 `listing.order`，继续独立发布。
- `content-source-compatibility`：Wiki 项目改为原生配置，页面和 Topic 兼容保留。

## Impact

涉及十份 Wiki YAML、主题内容 Schema、Wiki 配置解析与展示墙投影、相关测试和维护说明；不新增依赖，不提交或推送。
