# 内容验证结果

- v2 构建未出现模板 ERROR；Doctor 检查通过：14 个项目配置、124 个 Markdown，组件尚未恢复的警告由下一阶段处理。
- 229 条旧 HTML 路由全部保留，仅新增官方设置页；原搜索条目无缺失、无额外收录。
- 26 篇普通文章与 20 篇 Topic 合并为 46 个不重复博客条目。首页、分页、分类与标签列表成员和顺序对比通过；旧 Cpp、LLM 标签页曾重复 Topic 条目，新实现去重。
- Topic 列表标题保留专栏前缀，详情标题保持原值；渲染后的摘要已恢复；分类 parent 元数据及层级路径存在。
- Wiki 上架顺序：kotlin、vue3、android、rust、jekyll-cli、javascript、key-vault、python、react。未上架 linux 详情与搜索仍保留。
- Topic 上架顺序：builder-collection、ml、paper、site-build，与 sort 降序一致。tree 空列表、未上架与省略 published 的边界检查通过。
- 335 个受保护文件 SHA-256 完全一致。
- 主题 npm run check 通过：245 个测试，含只读输入转换、普通文章 Topic 标记与可见性边界验证。修复官方校验器 Windows 路径归一化；调整测试使用有效菜单配置和实际继承值，避免冻结官方站点展示默认值。
- 仓库外详细证据：%TEMP%/baymax-stellar-migration/content-verification.json、comparison.json、theme-check.log。
