# theme-installation Specification

## Purpose

保证博客在本机和部署环境使用同一份 Git 子模块主题，并能够根据锁文件安装主题及站点依赖，使升级后的构建入口明确且可重复，避免 npm 主题副本掩盖定制代码。

## Requirements

### Requirement: 使用锁定的 fork 主题

系统 SHALL 使用基于 Stellar 2.0.0 的 fork，并由主仓库的 Git 子模块指针锁定具体版本，保留 `Baymax104/hexo-theme-stellar` 远端地址。

#### Scenario: 使用本地子模块

- **WHEN** 站点安装依赖并加载主题
- **THEN** 使用 `themes/stellar`，主项目不依赖第二份 npm 主题

### Requirement: 可重复安装主题依赖

系统 SHALL 将 Node.js 主版本限定为 `24.x`，使用 Hexo 8 和 pnpm，并在站点安装流程中安装主题锁文件规定的运行时依赖。

#### Scenario: 干净安装

- **WHEN** 已初始化子模块的 Node.js 24.x 环境运行 `pnpm install`
- **THEN** 安装站点依赖，并通过 `postinstall` 执行主题的 `npm ci --omit=dev --no-audit --no-fund`，主题运行模块能够解析

#### Scenario: 部署运行时版本一致

- **WHEN** Vercel 根据根 `package.json` 选择 Node.js 版本
- **THEN** 使用 `24.x`，不因无上限的版本范围而自动选择更高主版本
