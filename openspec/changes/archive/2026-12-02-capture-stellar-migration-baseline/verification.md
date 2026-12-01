# 基线记录

- 日期：2026-12-01。
- 博客：`13871b095e78c53d77df57ec76817783e701f35a`。
- 主题 fork：`e2bbf7859d2674ab536c5618f82b104e741b8784`。
- 官方最新稳定版：`2.0.0`，提交 `9d11978a24fe6610e3a7dbab741cf62634539d05`。官方 main 存在未发布改动，本次以最新稳定版本为基底。
- Node.js：24.16.0；pnpm：11.24.0；旧 Hexo：7.3.0。
- 仓库外证据：`%TEMP%/baymax-stellar-migration/`，其中 `stellar-v1.zip` 与 `stellar-v1/` 保存旧主题，`public-v1/` 保存页面与索引，`baseline.json` 保存路由、Front Matter、项目配置及 SHA-256。
- 受保护文件：335 个；Markdown：124 个（含草稿）；Topic：4 个；Wiki：10 个。
- 旧 Front Matter 实际字段包括 banner、banner_info、leftbar、rightbar、menu_id、wiki、topic、repo、robots，迁移需要统一只读转换。
- 评论匹配使用 giscus title；列表标题加前缀不能改变详情标题和评论 term。
- 项目上架仅控制索引，不能直接等同于 v2 成员可见性；Topic tree 是聚合成员的选择来源。
- 原工作区用户改动：AGENTS.md、未跟踪的 source/_drafts/gpu-intro.md，保持不动。

后续阶段分别创建独立 OpenSpec：v2 依赖与配置基底、只读内容及上架语义适配、站点组件与端到端验收。未执行提交、推送或生产部署。
