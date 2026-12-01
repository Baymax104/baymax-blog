# Stellar v2 迁移与维护

## 版本与安装

- 主题基底：官方最新稳定版 `2.0.0`，提交 `9d11978a24fe6610e3a7dbab741cf62634539d05`。
- 站点：Hexo `8.1.2`，Node.js 固定使用 `24.x`；本机验证环境为 Node.js `24.16.0`。
- 主题继续由 `Baymax104/hexo-theme-stellar` 的 Git submodule 提供，根项目不再安装 npm 主题副本。
- 博客与主题分别通过 `codex/stellar-v2-migration` 分支迁移，并合并到各自的本地 main；旧 fork 的提交历史保留。

首次检出时初始化子模块，再安装依赖：

```powershell
git submodule update --init --recursive
pnpm install --frozen-lockfile
pnpm build
pnpm server
```

根 postinstall 自动执行主题的 `npm ci --omit=dev`，按主题锁文件安装运行时依赖。Vercel 安装前同样需要完整检出子模块，运行环境固定为 Node.js 24.x。不要将 engines.node 改为无上限的 `>=22`：Vercel 会选择最新匹配主版本并覆盖项目设置，Node.js 26 会使相关文章插件的旧间接依赖在读取 SlowBuffer.prototype 时失败。生产发布继续使用 Vercel，不使用 hexo deploy。

修改主题源码并执行工程检查：

```powershell
npm --prefix themes/stellar ci
npm --prefix themes/stellar run check
npm --prefix themes/stellar run integration:check
```

本机 npm 镜像曾返回不存在的 Babel 子依赖，集成检查可单次改用官方 registry，无需修改全局配置：

```powershell
$env:npm_config_registry = 'https://registry.npmjs.org'
npm --prefix themes/stellar run integration:check
```

## 日常内容维护

文章、Front Matter 和图片由用户手动维护。Wiki 页面位于 `source/wiki/<id>/`，Topic 文章位于 `source/_posts/topic/<id>/`，均使用 2.0 原生目录推导归属，无需 `wiki`、`topic` 头字段。主题仍只读转换本站使用的 `banner`、`banner_info`、`menu_id` 和字符串侧栏等旧表现字段，不回写源文件。

Wiki 项目直接使用 2.0 字段，在 `source/_data/wiki/<id>.yml` 独立维护：

```yaml
published: true
listing:
  order: 400
route:
  path: /wiki/example/
navigation:
  tree:
    - first-page
    - second-page
```

- `published: true` 才在 Wiki 或 Topic 索引上架；省略或 false 不上架。
- Wiki 按 `listing.order` 降序上架；Topic 使用官方最新成员日期排序。不需要中央上架清单。
- Wiki 与 Topic 项目直接读取原生字段，不再转换旧项目字段；`published` 是本站保留的独立上架扩展，不等同于会向成员级联的 `visibility.listed`。
- Wiki 目录使用 `navigation.tree`；Topic 不维护 `tree` 或项目 `sort`，成员由文章目录决定，系列使用 `listing.sort: { field: date, direction: desc }`。
- Wiki 首页、许可证和分享分别使用 `hero.enabled`、`footer.license`、`footer.share`；标签使用数组，搜索入口使用 `leftbar.brand.search`，项目搜索范围由集合身份确定。
- 不上架不删除详情路由，也不自动禁止搜索。
- Topic 在博客列表中显示专栏前缀，详情与 giscus 标题不加前缀。
- Topic 使用全站 `permalink: posts/:title/` 规则，当前产生 `/posts/topic/<id>/<文章名>/`。旧 `/topic/<id>/<文章名>/` 链接不再生成，也不提供重定向。
- Topic 与普通文章共享 Hexo 原生首页、归档、分类、标签和 RSS 收录，不再生成虚拟文章或使用旧页面聚合包装。

诊断与构建：

```powershell
pnpm exec hexo stellar doctor
pnpm build
```

图片使用 v2 的只读增量处理：补充生成 HTML 的尺寸与颜色信息，元数据缓存位于 `source/_data/caches/`，已忽略提交。不会修改 Markdown 或原图。首次处理远程图片可能较慢；可查看待处理项：

```powershell
pnpm exec hexo stellar images --dry-run
```

## 站点功能

主题 `_config.yml`、`_data/widgets.yml` 和 `_data/icons.yml` 继续维护本站外观、组件和图标。保留 giscus 的仓库、分类及 title 匹配、Memos、GitHub、RSS、相关文章、复制链接、访问统计、运行时长、站点验证与 Vercel 统计。

全站固定注入脚本标注 `data-stellar-script="site"`，局部导航时保留且不重复执行。文章自带可执行脚本仍按 v2 原规则退回整页导航。

本地静态预览不提供 `/_vercel/insights/` 和 `/_vercel/speed-insights/`，这些入口由 Vercel 提供。访问统计服务可能拒绝 localhost，不能据本地预览判断生产计数。giscus 没有现成讨论时可能返回 404；验证重点是原仓库、分类和标题匹配，不执行发帖或评论写入。

## 变更记录与回退

迁移拆为四份独立 OpenSpec：

1. `capture-stellar-migration-baseline`：旧站与受保护内容基线。
2. `adopt-stellar-v2-foundation`：官方主题基底、依赖和配置。
3. `preserve-stellar-content-behavior`：内容、上架、Topic 聚合与分类层级。
4. `restore-stellar-site-integrations`：组件恢复与端到端验收。

旧基线为博客 `13871b0`、主题 `e2bbf78`。回退需要同时恢复主题指针、站点依赖锁文件和配置，不能只降级主题。后续发布时，先保存并推送主题 fork 的定制提交，再更新博客子模块指针；未推送的主题提交无法由部署环境检出。

本次迁移经验证后提交，并合并到博客与主题各自的本地 main 分支；未推送或部署。原有 AGENTS.md 修改和未跟踪草稿不纳入迁移提交。
