# 最终验收

## 安装与构建

- Node.js 24.16.0、Hexo 8.1.2；主题 fork 分支以官方最新稳定版 2.0.0 为基底，origin 仍是 Baymax104 的 fork。
- `pnpm install --frozen-lockfile` 成功。独立执行根 `postinstall` 重新安装主题生产依赖后，`pnpm clean`、`pnpm build` 成功，生成 526 个文件，无模板 ERROR 或 FATAL。
- 图片处理保持开启，188 张已缓存图片的增量处理通过，生成 HTML 获得尺寸与颜色信息；元数据缓存被 Git 忽略。
- `hexo stellar doctor`：14 个 Collection、124 个 Markdown，零错误、零警告。
- `npm --prefix themes/stellar run check`：250 个测试通过，依赖声明、复用检查和 25 个 Runtime descriptor 检查通过。
- `npm --prefix themes/stellar run integration:check`：post-topic/en、notebook/zh-CN、wiki/zh-TW、默认与空配置四类场景通过。修复 Windows npm 启动、路径归一化和 CRLF 比对；集成工具固定 Babel 7，使用官方 registry 避开本机镜像的缺包。
- 最终源码另打包安装到上述四个测试站点，核对安装文件与工作区一致，再逐一执行 Doctor、冷构建、HTML/CSS/JS 压缩、33 个 ESM 模块内容保留、关键路由及真实 Hexo server HTTP 200 检查，全部通过。

## 内容与功能

- 229 条旧 HTML 路由全部保留，新增官方 `/settings/` 页面，共 230 条 HTML 路由。
- 114 条搜索记录保留，路径统一为新版规范形式，未丢失旧搜索条目；Topic 同时属于博客与自身集合搜索域。
- 首页、分页、分类和标签列表成员对照通过。旧 Cpp、LLM 标签页曾重复显示 Topic，新实现去重。
- Wiki 9 个上架项目与 Topic 4 个上架项目按原 sort 降序排列；不上架 Linux 的详情与搜索仍存在。Topic tree 选择、标题前缀、摘要、分级分类与路径检查通过。
- Topic 索引采用 v2 官方展开列表，成员仍由本站 tree 组织；源文章及详情地址保持原样。
- giscus 仓库、分类和 title 匹配保留。Gradle 的真实 iframe term 为 `Gradle - Baymax小振`，没有列表标题前缀。
- 欢迎、Memos、GitHub、RSS、访问统计、运行时长、站点验证、Vercel 统计、相关文章及复制链接已恢复。
- 清理后构建暴露相关文章插件的路径初始化和 Topic 标签接口问题；推荐数据改为模板阶段读取，并适配标签 Query，冷构建及回归测试通过。

## 浏览器证据

使用 playwright-cli 在 1440px 桌面和 390px 移动视口完成 20 项检查：明暗切换、博客搜索 Topic、搜索跳转与章节锚点、giscus 标题、复制 canonical 链接、Wiki/Topic/分类/标签/文章/关于/设置页、真实 Memos API、同集合局部导航、移动抽屉及全站 Wiki 搜索。未发生页面脚本异常，受检页面无横向溢出。

同集合局部导航通过页面状态保留验证。修复官方 Shell 签名将已移除元数据留下的纯空白视为差异的问题，并补充回归测试。

生产依赖重装和冷构建后，再检查普通文章与 Topic 详情的桌面/移动布局、相关文章和复制链接入口。

本地测试只对 `/_vercel/insights/script.js`、`/_vercel/speed-insights/script.js` 提供 204 占位，未模拟 Memos、GitHub 或 giscus。Vercel 统计的生产可用性未在本次部署验证；访问统计服务在 localhost 返回域名/IP 限制，个别没有讨论的 giscus 查询返回 404。原文章中的外部 loading 图标也存在远端 404，未修改受保护内容。

## 边界与交付

- 335 个受保护文章及图片文件的 SHA-256 全部一致，source 没有迁移引入的文章或图片改动。
- 保留用户已有 AGENTS.md 修改与未跟踪草稿，不暂存任何文件。
- 四份独立 OpenSpec 分阶段完成。维护说明见 `docs/stellar-v2-migration.md`，代码地图见 `docs/theme-structure.md`。
- 经用户授权，将迁移提交并合并到博客与主题各自的本地 main，保留旧 main 的提交历史；不执行推送或生产部署。发布时需要先推送主题，再推送包含新子模块指针的博客提交。
- 仓库外日志与结果位于 `%TEMP%/baymax-stellar-migration/`，包括 baseline.json、comparison.json、doctor-final.json、browser-results.json、browser-final.log、final-package-results.json 和主题检查日志。
