# 恢复站点组件与页面体验

## Why

内容迁移已保留旧路由、项目上架及 Topic 聚合。新版默认配置尚未包含本站欢迎、统计、Memos 和图标等定制，需要恢复完整页面并验证真实交互。

## What Changes

- 恢复欢迎、访问统计、运行时长、Memos、GitHub 与 RSS 组件。
- 保留 giscus 旧讨论匹配、相关文章、站点验证与 Vercel 统计。
- 移植仍有意义的自定义样式、加载提示与菜单图标，沿用新版组件生命周期。
- 验证静态构建、Doctor、主题检查和浏览器桌面/移动端页面；提供运行和回退说明。

## Capabilities

### New Capabilities

- `site-integrations`: 站点动态组件、评论关联与统计在新版导航中正常运行。

### Modified Capabilities

无。

## Impact

主题 widgets、图标、配置、少量样式与客户端集成。保留文章和图片，保持 Vercel 发布方式；不提交、推送或生产部署。
