# theme-installation Specification

## Purpose

保证博客在本机和部署环境使用同一份 Git 子模块主题，并能够根据锁文件安装主题及站点依赖，使升级后的构建入口明确且可重复，避免 npm 主题副本掩盖定制代码。

## Requirements

### Requirement: 使用锁定的 fork 主题

系统 SHALL 使用基于官方最新稳定发布的 Git 子模块主题，并保留 fork 的远端地址。

#### Scenario: 使用本地子模块

- **WHEN** 站点安装依赖并加载主题
- **THEN** 使用 themes/stellar，主项目不依赖第二份 npm 主题

### Requirement: 可重复安装主题依赖

系统 SHALL 声明 Node.js 22 以上和 Hexo 8，并在站点安装流程中安装主题锁文件规定的运行时依赖。

#### Scenario: 干净安装

- **WHEN** 已初始化子模块的环境运行 pnpm install
- **THEN** 安装 Hexo 8 和主题所需依赖，主题运行模块能够解析
