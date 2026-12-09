# 副标题悬停切换设计

## Context

动机见 proposal.md。当前 brand 模板将 tagline 整段转义输出，regular 侧栏和 compact 移动端共用此模板，topbar 不输出副标题。旧版 logo 模板在提交 `f3cb565e` 中被替换，原有 `|` 分隔与上下位移逻辑随之删除。

## Goals / Non-Goals

目标：在现有模板与 Stylus 内恢复效果，使用现有 `trans2` 过渡 mixin，兼容居中与紧凑布局并保持 HTML 转义。

边界：不新增配置所有者、helper、依赖或运行时脚本；不改根配置、文章、图片和顶部品牌行为；不加入永久视觉测试。

## Decisions

1. 在 `layoutBrandTitle` 内按第一个 `|` 拆分，两个 trim 后的字符串均非空才启用切换。相比新增数组配置或独立 helper，这一实现沿用现有唯一编辑入口，也与旧版分隔语义一致。
2. 双文案使用带修饰类的 `.brand-tagline` 容器和两个文本层，CSS Grid 将两层叠在同一格内，共同提供稳定高度和内在宽度。相比将第二层绝对定位，可避免 compact 布局只按第一段计算宽度。
3. 文本层各自处理单行省略，过渡复用 `trans2 opacity transform`，默认时第二层向下 8px 且透明，hover 时第一层向上 8px 且透明、第二层归位。hover 选择器仅挂在副标题容器上，并限制于 `(hover: hover)`。
4. 第二层使用 `aria-hidden="true"`，读屏保留默认文案，避免把装饰性的双文案一起读出。减少动态效果时关闭 transition 并清除位移，保留即时切换。

## Risks / Trade-offs

- 长文本及两层共同占位可能受侧栏宽度影响 → 在实际构建产物中验证 regular、compact 的长文省略和高度。
- 纯 hover 文案在触屏无法切换 → 按已确定方案固定显示默认文案，避免触摸产生粘滞 hover。
- 样式检查无法证明完整交互 → 使用临时 Playwright 验收实际页面的透明度、位移、触发范围和媒体查询；临时文件在验收后清理。

## Migration Plan

现有配置无需迁移。只修改主题的 EJS 与 Stylus；验证通过后保留工作区供用户审阅，不提交或推送。撤回这两个文件的本次改动即可恢复原行为。
