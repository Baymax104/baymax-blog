# 设计

## Context

十份 Wiki YAML 使用旧字段。主题共享转换还服务于 Topic 与受保护文章，不能整体移除。

## Goals / Non-Goals

目标为直接维护 2.0 项目字段，保持独立发布。文章、图片、Topic、用户已有主题配置改动不在本次范围内。

## Decisions

- 项目 YAML 是唯一人工入口；`published` 保留为本站发布扩展，排序采用 `listing.order`。
- Wiki 项目解析跳过旧输入转换，Schema 声明发布字段；展示墙读取解析后的项目。保留页面与 Topic 的兼容来源。
- 不使用 `visibility.listed` 替代发布状态，避免影响成员目录；不增加中央清单。
- 旧搜索对象已仅起到开启入口的作用，改为 `leftbar.brand.search: true`；集合搜索范围使用 2.0 现有机制。

## Risks / Trade-offs

字段移动可能改变级联或排序 → 比较迁移前后 Wiki 索引、目录、首页、路由，并检查受保护文件哈希；运行内容 Schema 测试和站点构建。

## Migration Plan

配置和主题支持一起交付。回退时一起恢复两者，本次不执行 Git 回退操作。
