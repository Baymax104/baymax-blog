## MODIFIED Requirements

### Requirement: Topic articles appear in recent post lists

系统 SHALL 使用 Hexo 原生 Post 集合收录标准目录中的 Topic 文章，不再生成虚拟 Post。

#### Scenario: Home recent list includes topic article

- **WHEN** 文章位于 `source/_posts/topic/<id>/` 并自动归属 Topic
- **THEN** 首页使用普通 Post 的日期与 sticky 排序收录文章

#### Scenario: Sidebar recent widget includes topic article

- **WHEN** 最近更新组件读取 Post 集合
- **THEN** Topic 文章与普通文章一起按更新时间排列

### Requirement: Topic article list entries preserve topic navigation

系统 SHALL 保留 Topic 归属和列表标题前缀，所有文章链接采用全站 Post permalink，不保留旧 Topic 详情地址。

#### Scenario: Topic article link remains in topic path

- **WHEN** Topic 文章出现在首页、分类、标签或最近更新列表
- **THEN** 链接指向当前全站规则生成的 `/posts/topic/<id>/<文章名>/`，保留目录所表达的 Topic 身份

#### Scenario: Topic article list title uses topic prefix

- **WHEN** Topic 文章显示为普通文章卡片
- **THEN** 列表标题继续使用专栏展示标题与原文章标题的组合

#### Scenario: Topic detail page title remains unchanged

- **WHEN** 渲染 Topic 文章详情
- **THEN** 正文标题保持原文章标题，不增加专栏前缀

### Requirement: Topic article post cards render excerpts

系统 SHALL 为原生 Topic Post 使用普通文章的摘要规则，优先使用显式摘要信息。

#### Scenario: Home post card auto-generates topic excerpt

- **WHEN** Topic 文章没有显式 excerpt 或 description
- **THEN** 卡片按主题普通文章规则从正文生成摘要

#### Scenario: Explicit topic excerpt metadata remains preferred

- **WHEN** Topic 文章提供 excerpt 或 description
- **THEN** 卡片优先使用显式内容

#### Scenario: Sidebar recent uses the hydrated topic post collection

- **WHEN** 最近更新组件列出 Topic 文章
- **THEN** 读取同一 Hexo 原生 Post 集合中的已渲染文章，无需虚拟条目
