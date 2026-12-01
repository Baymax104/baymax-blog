# site-integrations Specification

## Purpose

维持博客已有评论讨论、动态信息、统计及个性化组件，让读者在使用新版主题的搜索、导航和明暗模式时仍能访问原站功能，避免仅静态构建成功而丢失客户端行为。

## Requirements

### Requirement: 保留评论与动态组件

系统 SHALL 保留 giscus 仓库、分类和 title 映射，以及 Memos、GitHub、欢迎和统计组件；局部导航后可重新挂载所需内容。

#### Scenario: 访问文章评论

- **WHEN** 打开迁移前已有文章
- **THEN** giscus 使用原讨论参数与原文章标题，不使用带专栏前缀的列表标题

#### Scenario: 页面切换后的组件

- **WHEN** 读者打开关于页或在新版页面间切换
- **THEN** Memos、GitHub 和站点运行时长显示在配置的位置，不出现重复挂载

### Requirement: 保留站点统计与外观功能

系统 SHALL 保留站点验证、Vercel 统计、访问统计、加载提示及外观切换能力。

#### Scenario: 桌面和移动导航

- **WHEN** 读者使用桌面或移动页面导航与搜索
- **THEN** 页面无模板或脚本异常，搜索能定位已有内容，明暗模式可切换
