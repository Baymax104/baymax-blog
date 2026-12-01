# 引入 Stellar v2 基底

## Why

旧主题基于 Hexo 7，无法直接使用官方 v2 的配置和依赖。需要先固定官方最新稳定基底与可重复安装方式，为后续内容适配提供真实运行环境。

## What Changes

- 子模块迁移分支以官方 2.0.0 标签为基底，保留 fork 远端。
- 升级 Hexo 8，删除重复的 npm 主题依赖，安装主题自身依赖。
- 主题 _config.yml 转为合法 v2 配置，保留站点身份、导航路径、评论和注入意图。
- 本阶段不迁移文章，也不宣称 Topic 与旧字段已经兼容。

## Capabilities

### New Capabilities

- `theme-installation`: 子模块主题依赖可重复安装，使用 v2 与 Hexo 8。

### Modified Capabilities

无。

## Impact

主仓库 package.json、锁文件与主题配置。内容及组件适配由后续独立提案实现。
