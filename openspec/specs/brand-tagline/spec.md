# brand-tagline Specification

## Purpose

规定博客品牌区域副标题的双文案展示与悬停切换行为，使站点能够继续使用现有字符串配置表达默认文案和交互文案，并在静态文案、触屏设备及减少动态效果模式下提供稳定、可读的展示。

## Requirements

### Requirement: 双文案解析与静态降级

系统 SHALL 将 tagline 第一个 `|` 两侧的非空内容作为默认和悬停文案，去掉首尾空格；无分隔符或任一段为空时按原字符串静态显示。所有文案 SHALL 按文本安全输出。

#### Scenario: 有效双文案
- **WHEN** tagline 为 `●—● 碰个拳~ | Balalalala~`
- **THEN** 默认文案为 `●—● 碰个拳~`，悬停文案为 `Balalalala~`

#### Scenario: 后段包含额外分隔符
- **WHEN** tagline 为 `前段 | 后段 | 补充`
- **THEN** 后段保留 `后段 | 补充`

#### Scenario: 无法形成两个非空文案
- **WHEN** tagline 无分隔符，或分隔后任一侧只有空白
- **THEN** 整段原字符串静态显示，不启用切换

#### Scenario: 文案包含 HTML 特殊字符
- **WHEN** 任一段包含 HTML 标记或引号
- **THEN** 字符按文本展示，不被解释为标签或属性

### Requirement: 副标题悬停切换

系统 SHALL 默认显示前段，仅在鼠标悬停副标题时向上切换到后段，并在移出后恢复；切换 SHALL 保持布局高度稳定，长文案 SHALL 保持单行并省略溢出。该行为 SHALL 适用于 regular 和 compact 品牌布局，顶部品牌继续不显示副标题。

#### Scenario: 进入并移出副标题
- **WHEN** 支持 hover 的设备将鼠标移入有效双文案副标题，再移出
- **THEN** 前段向上淡出，后段从下方淡入，移出后反向恢复，周围内容不移动

#### Scenario: 仅悬停主标题
- **WHEN** 鼠标悬停主标题而未进入副标题
- **THEN** 副标题继续显示前段

#### Scenario: 长文案和不同品牌布局
- **WHEN** regular 或 compact 副标题的任一段超过可用宽度
- **THEN** 文字不换行、溢出省略，切换不改变副标题区域高度

### Requirement: 设备与动态效果适配

系统 SHALL 在无 hover 能力的设备上显示前段，在减少动态效果模式下取消位移动画并保留文案切换能力。

#### Scenario: 触屏设备
- **WHEN** 设备不支持 hover
- **THEN** 显示前段，触摸不触发悬停切换

#### Scenario: 减少动态效果
- **WHEN** 系统启用减少动态效果且鼠标悬停副标题
- **THEN** 切换后段时不播放位移动画
