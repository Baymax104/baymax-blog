# 恢复品牌副标题悬停切换

## Why

Stellar v2 将旧 logo 组件替换为 brand 组件后，未保留按 `|` 分隔副标题及悬停切换的行为，本站两段副标题因此同时显示。恢复原有上下位移与淡入淡出效果，并按本次需求将触发范围限定在副标题。

## What Changes

- 沿用现有 tagline 字符串，以第一个 `|` 分隔默认文案和悬停文案，去掉两端空格。
- 默认显示前段，悬停副标题时向上切换到后段，移开后恢复；主标题不触发。
- 无分隔符或任一段为空时保留整段静态显示。
- 保持布局高度稳定、支持长文省略；无 hover 设备显示前段，减少动态效果模式取消位移动画。

## Capabilities

### New Capabilities

- `brand-tagline`: 品牌副标题的双文案解析、悬停切换与显示降级。

### Modified Capabilities

无。

## Impact

- 仅修改主题子模块的 `layout/_partial/sidebar/brand.ejs` 和 `source/css/_components/sidebar/brand.styl`。
- regular 与 compact 品牌布局共用实现；topbar 继续不显示副标题。
- 不新增依赖、配置字段或客户端脚本，不修改文章及图片。
- 本提案及验收任务保存在博客主仓库，不向主题仓库增加单次方案文档或永久视觉测试。
