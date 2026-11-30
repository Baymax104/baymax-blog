# Stellar 主题代码结构

本站使用基于官方 Stellar 2.0.0 的 fork，通过 `themes/stellar` Git submodule 引入，远端为 `Baymax104/hexo-theme-stellar`。站点使用 Hexo 8，安装与运行见 [迁移与维护说明](stellar-v2-migration.md)。

## 配置与内容入口

| 内容 | 维护位置 |
| --- | --- |
| 域名、语言、固定链接、Hexo 插件 | 根 `_config.yml` |
| 布局、外观、搜索、评论、统计注入 | `themes/stellar/_config.yml` |
| 菜单图标、侧栏组件 | 主题 `_data/icons.yml`、`_data/widgets.yml` |
| Wiki、Topic 项目配置 | `source/_data/wiki/`、`source/_data/topic/` |
| 用户手动维护的文章 | `source/_posts/`、`source/wiki/`、`source/topic/`、`source/about/` |

主题配置保留在子模块内。文章与图片只由用户维护，agent 不得编辑、移动或提交这些文件。

## 服务端渲染

```text
主题配置 Schema
    → Collection Pipeline
    → 内容发现与归属
    → Post / Topic / Wiki / Notebook 模型
    → PageViewModel
    → EJS 页面与 Runtime Manifest
```

- `scripts/events/index.js`：构建生命周期、配置解析、内容管线和图片元数据处理。
- `scripts/schema/`：主题配置、内容字段、枚举与校验规则。
- `scripts/lib/collection-pipeline/`：内容发现、归属和各 profile adapter。
- `scripts/lib/models/`：页面、列表、导航、评论和 SEO 的模型投影。
- `scripts/lib/page-view-model-registry.js`：同一构建中共享页面配置与模型。
- `scripts/filters/lib/page-view-model.js`：渲染内容与模板 locals 的模型装配。
- `scripts/lib/doctor.js`：CLI 配置及内容诊断。
- `scripts/generators/`：Wiki、Topic、分类标签索引、搜索等路由。
- `scripts/tags/`：Markdown 标签插件。

## 本站内容逻辑

| 功能 | 主要代码 |
| --- | --- |
| 旧 Front Matter 与项目字段的只读转换 | `scripts/lib/site-content-input.js` |
| Topic page 接入新版内容模型 | `scripts/lib/content-membership.js`、`collection-pipeline/shared.js` |
| Topic 博客聚合、分类层级与标签 | `scripts/lib/site-topic-posts.js` |
| 聚合列表及最近更新的数据入口 | `scripts/helpers/site_blog.js` |
| 列表标题的专栏前缀 | `scripts/helpers/post_view_model.js` |
| published、sort 派生项目索引顺序 | `site-content-input.js`、`events/lib/doc_tree.js`、Topic adapter |
| Topic tree 成员选择与顺序 | `site-topic-posts.js`、Topic adapter、`models/topic.js` |
| Topic 同时进入博客与集合搜索域 | `scripts/lib/search-domain.js` |

`published` 只决定项目索引上架，不删除成员详情或禁止搜索。上架清单从各项目文件派生，无需维护第二份清单。Topic 列表标题带专栏前缀，详情标题与评论匹配标题保持原值。

## 页面与组件

- `layout/layout.ejs`：页面外壳，装配 Topbar、Leftbar、Rightbar 与正文。
- `layout/page.ejs`：Post、Topic、Wiki、Notebook 与普通页面正文。
- `layout/index.ejs`：首页、分类和标签详情中的文章列表。
- `layout/_partial/components/`：共享组件。
- `layout/_partial/regions/`：Region 与 Widget 装配。
- `layout/_partial/widgets/`：recent、timeline、ghuser、markdown 等组件。
- `layout/_partial/main/article/`：文章横幅、分享、相关文章。
- `scripts/lib/share-services.js`：分享动作；本站额外保留 link 复制功能。

新增控件优先使用 `ui_classes` 与现有组件，主题工程规则以子模块 `AGENTS.md` 为准。

## 浏览器运行时与样式

- `source/js/runtime/`：原生 ES Modules、资源加载、请求缓存与 Extension 生命周期。
- `source/js/runtime/extensions/`：搜索、评论、局部导航、明暗切换等增强。
- `source/js/services/`：Memos、GitHub、时间线等数据服务。
- `scripts/lib/contribution-registry.js`：客户端贡献声明与 Manifest 投影。
- `source/js/site.js`：本站运行时长、复制链接和局部导航后的更新。
- `source/css/main.styl`：样式入口。
- `source/css/_appearances/`：官方外观预设。
- `source/css/_custom/site.styl`：本站样式覆盖，在外观预设之后加载。
- `source/css/_custom/pace-theme-flash.styl`：保留的加载条样式。

构建后处理必须保留 `public/js/runtime/` 的 ESM、相对 import 和 JavaScript MIME 类型。图片尺寸与颜色元数据只写缓存及生成 HTML，不回写 Markdown 或原图；缓存不提交。
