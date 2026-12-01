# topic-post-integration Specification

## Purpose
Topic 文章通过标准 Post 目录自动归属，原生参与首页、最近更新、归档、分类和标签列表；使用全站 Post URL，保留原始文章标题、列表专栏前缀和普通文章摘要规则。

## Requirements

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

### Requirement: Topic articles participate in categories

The system SHALL include topic articles in category indexes and category detail pages based on their `categories` front matter, while preserving Hexo-compatible category hierarchy metadata.

#### Scenario: Category index counts topic articles

- **WHEN** a topic article declares one or more categories
- **THEN** the `/categories/` index MUST include those categories and count the topic article in the displayed category counts

#### Scenario: Category detail page lists topic articles

- **WHEN** a user opens a category detail page matching a category declared by a topic article
- **THEN** the page MUST list that topic article together with ordinary posts for the same category

#### Scenario: Topic child category renders as child entry

- **WHEN** a topic article declares hierarchical categories such as `[一级分类, 二级分类]`
- **THEN** the `/categories/` index MUST render the second-level category with child category metadata rather than as a top-level category

#### Scenario: Topic-only child category links remain hierarchical

- **WHEN** a child category is created only by topic articles
- **THEN** its category index link MUST keep the hierarchical category path for the declared category chain

### Requirement: Topic articles participate in tags

The system SHALL include topic articles in tag indexes and tag detail pages based on their `tags` front matter.

#### Scenario: Tag index includes topic article tags

- **WHEN** a topic article declares one or more tags
- **THEN** the `/tags/` index MUST include those tags even if no ordinary post uses them

#### Scenario: Tag detail page lists topic articles

- **WHEN** a user opens a tag detail page matching a tag declared by a topic article
- **THEN** the page MUST list that topic article together with ordinary posts for the same tag

### Requirement: Existing non-topic content behavior remains compatible

The system SHALL preserve existing ordinary post, wiki, notebook, and topic detail rendering behavior while adding topic articles to ordinary post discovery surfaces.

#### Scenario: Ordinary posts are unchanged

- **WHEN** ordinary `_posts` articles render in home, category, tag, archive, or recent lists
- **THEN** their paths, titles, categories, tags, ordering, and pagination MUST remain compatible with the previous behavior

#### Scenario: Wiki and notebook pages are unchanged

- **WHEN** wiki or notebook pages render their own lists or sidebars
- **THEN** topic article injection MUST NOT change their existing page collections or navigation behavior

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
