# AGENTS.md

## 仓库定位

- 这是一个 **Hexo 8** 博客仓库，使用 **pnpm** 管理依赖；优先使用 `package.json` 里的脚本作为入口，尤其是 `build`。`pnpm build` = `hexo generate`，`pnpm server` = 本地预览；`postinstall` 安装主题子模块的运行时依赖。
- 主题不是普通目录拷贝：`themes/stellar` 由 `.gitmodules` 声明为 **git submodule**，远端是 `Baymax104/hexo-theme-stellar`。主题定制直接改 submodule 内的代码与配置，**不要**把主题配置堆进主仓库根 `_config.yml`；submodule 改动单独提交推送后，再在主仓库更新指针。主题代码结构见 `docs/theme-structure.md`。

## 最有用的命令

- 安装依赖：`pnpm install`
- 生成静态站点：`pnpm build`
- 本地预览：`pnpm server`
- 清理生成物：`pnpm clean`
- 不要把 `pnpm test` 当验证命令：它会执行 `hexo clean && hexo generate && hexo server`，最后启动服务并常驻，不适合作为一次性检查。

## 验证约定

- 这个仓库没有 lint / typecheck / CI workflow 可依赖；做完代码或配置改动后，默认验证方式是运行 `package.json` 中的 **`build`** 脚本（当前即 `pnpm build`）。仅修改说明文档时，可检查文档差异，无需构建。
- `public/`、`node_modules/`、`db.json` 都在 `.gitignore` 中；`public/` 是构建产物，不应作为源码修改目标。

## 内容与信息架构

- 站点主配置在根目录 `_config.yml`，当前启用主题为 `stellar`，部署备注明确写着 **已使用 Vercel**，不要把 `hexo deploy` 当常规发布流程。
- `source/_posts/` 放博客文章；Wiki 与 Topic 使用 2.0 原生目录推导归属：
  - `source/wiki/<id>/` 对应 `source/_data/wiki/<id>.yml`，无需 `wiki:` 头字段。
  - `source/_posts/topic/<id>/` 对应 `source/_data/topic/<id>.yml`，无需 `topic:` 头字段。
- Wiki 使用 `navigation.tree`、`published`、`listing.order`；Topic 使用 `published` 和原生 `listing.sort`，不维护 `tree` 或项目 `sort`，总索引按最新成员日期排序。两者项目均直接使用 2.0 字段并独立发布，不使用中央上架清单。agent 只可在任务范围内调整配置清单，页面 Markdown 由用户手动维护。

## 写作与 Hexo 约束

- 根 `_config.yml` 开启了 `post_asset_folder: true`；若任务涉及文章配套资源，按 Hexo 文章资源目录约定处理，不要假设所有图片都应直接散放到 `source/`。
- `render_drafts: false`，`source/_drafts/` 默认不会进入构建结果；验证发布内容时不要误以为草稿缺失是构建问题。
- 站点语言是 `zh-CN`，现有内容与主题配置也以中文为主；agent 新增仓库说明文档时优先保持中文，文章内容遵守下述禁止修改约束。

## 改动边界

- **agent 不允许修改文章内容**：文章完全由用户手动维护。禁止新增、编辑、删除、重命名或移动文章文件，包括正文、标题、front matter、链接、图片引用及格式；不得以修复构建、批量格式化或同步配置为由改写文章。保护范围包括 `source/_posts/`、`source/_drafts/`、`source/topic/`、`source/wiki/`、`source/about/` 等内容目录中的 Markdown 文件。
- **严禁修改图片资源**：包括 `source/assets/`、文章资源目录等位置的所有图片，不得新增、替换、删除、重命名或移动。
- **禁止通过工具间接改写受保护内容**：运行脚本、构建或格式化工具前，应确认不会回写文章或图片；需要改动受保护内容时，只报告问题和建议，由用户手动处理。
- **禁止暂存或提交文章与图片**：即使它们已有用户改动，也不得 stage/commit。提交时只能用精确的 `git add <file>` 暂存指定文件，禁止 `git add .` / `git add -A`。`source/_data/` 属于配置清单，不在文章禁令内，但调整配置不得连带改写文章文件。
- 主题定制优先直接改 `themes/stellar/`（submodule 内的 `_config.yml`、`layout/`、`scripts/`、`source/` 等），接受 submodule 单独提交；不要为图省事把主题配置塞进主仓库根 `_config.yml`。
- 仓库根 `README` 目前为空；不要指望它提供项目说明，优先以 `package.json`、`_config.yml`、`source/_data/` 和主题配置作为事实来源。
