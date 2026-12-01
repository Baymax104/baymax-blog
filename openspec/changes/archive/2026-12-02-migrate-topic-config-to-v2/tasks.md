# 任务

- [x] 1. 保存 source 文件和当前生成行为基线，明确迁移边界。
- [x] 2. 改写 Topic 配置，移动文章并删除归属头字段。
- [x] 3. 清理旧聚合、字段转换和排序，更新适用测试与说明。
- [x] 4. 完成逐篇内容、路由、归属与列表核验，执行全仓检查和构建。

## 验收结果

- 20 篇文章逐字节核对，仅删除 topic 行；移动前后其它 source 文件哈希一致，保留此前 Wiki 迁移结果。
- 20 篇均由标准目录自动归属，原生 Post 从 23 篇增为 43 篇；系列按日期降序。
- 20 条旧详情路由删除，生成 20 条新 Post 路由；新增 6 条原生归档路由，总路由从 360 变为 366；普通文章 URL 不变。
- Topic 索引顺序为 ml、paper、builder-collection、site-build，符合最新成员日期降序。
- 每篇文章在搜索中出现一次，包含 blog 与对应 Topic 搜索域，分类和标签分页均可收录。
- 在内存中关闭 paper 发布后，项目不上架，5 篇成员仍保持可列出和可访问。
- `pnpm build`、`stellar doctor`、主题 `npm run check`（248 项测试）通过。
- `npm run integration:check` 的 Post/Topic、Notebook、Wiki、默认内容场景均通过，覆盖压缩、ESM、路由搜索及 HTTP 200。
- npm 镜像初次依赖安装失败，单次使用官方 registry 重试后通过，未修改全局配置。
- OpenSpec strict 校验和 Git diff 空白检查通过。未暂存、提交或推送。
