# 实施任务

## 1. 双文案模板

- [x] 1.1 修改 brand.ejs，拆分有效双文案并保留安全转义与静态降级；用临时渲染检查验证额外分隔符、空文案、HTML 字符及 topbar。

## 2. 悬停样式

- [x] 2.1 修改 brand.styl，恢复副标题范围内的位移与淡入淡出，加入长文省略、触屏及减少动态效果适配；通过浏览器检查 regular、compact 的状态与布局。

## 3. 集成验证

- [x] 3.1 运行 pnpm build、主题 npm run reuse:check 和 OpenSpec 严格校验，确认构建和规范有效。
- [x] 3.2 检查最终差异及受保护文件状态，清理临时验收文件，并记录验收结果。

## 验收记录

- `pnpm build` 通过；浏览器发现增量构建复用了旧 CSS，随后 `pnpm build --force` 通过并生成包含新样式的产物。
- 主题目录执行 `npm run reuse:check` 通过；主仓库执行 `openspec validate restore-brand-tagline-hover --strict` 通过。
- 临时 `node render.cjs` 检查通过：regular/compact 渲染、第一个分隔符、空文案静态降级、HTML 转义、空副标题和 topbar。
- 临时 `playwright-cli -s=brand-tagline run-code --filename=browser.js` 检查通过：默认状态、仅副标题触发、上下 8px 位移及透明度、移出恢复、稳定高度、两种布局的长文省略、触屏点击保留前段、减少动态效果时即时切换。另检查了默认与 hover 截图。
- 实际副标题切换前后高度均为 15.59375px；hover 时前段透明度为 0、位移为 -8px，后段透明度为 1、位移为 0。
- 本地静态预览的 Vercel insights、speed-insights 脚本返回 404，未涉及线上部署验证。
- 最终源码差异仅包含主题两个目标文件；用户原有未跟踪文章保持不变，无暂存、提交或推送。
- 临时浏览器、静态预览服务已关闭，临时验收目录已清理。
