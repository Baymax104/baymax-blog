# v2 基底设计

## Context

已完成旧站基线。官方 2.0.0 为最新稳定发布，main 尚有未发布提交。子模块原 main 保留旧提交，迁移分支起于官方标签。

## Goals / Non-Goals

本阶段建立可安装的依赖和合法 v2 主题配置；旧内容字段、Topic page 接入及组件恢复由后续独立变更负责。

## Decisions

- 固定官方标签，不复制源码目录，从而保留上游历史；fork origin 不变。
- 根项目使用 pnpm，主题沿用官方 package-lock.json；根 postinstall 调用 npm ci 安装主题运行时依赖。开发检查另行安装主题 devDependencies。
- 直接迁移子模块 _config.yml，站点主题配置不堆入根 _config.yml。
- 配置优先保留身份、路径、语言、giscus 参数及已有导航与注入，使用 v2 Schema 验证。性能及图片元数据先保持可控，最终内容验证后再确定开启范围。

## Risks / Trade-offs

- 主题安装需要子模块存在，部署需要递归初始化子模块。
- 当前文章仍是旧输入，本阶段只验证依赖和主题配置；后续内容变更完成才验证全站。
