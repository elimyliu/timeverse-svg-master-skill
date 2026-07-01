---
name: "timeverse-svg-master-skill"
version: "1.0.0"
description: "Generate high-quality SVG images categorized by usage scenarios including icons, illustrations, charts, UI components, logos, and data visualization. Invoke when user asks to create/generate/design SVG graphics, icons, illustrations, charts, diagrams, UI components, logos, or data visualizations."
author: "TimeVerseStudio"
tags:
  - svg
  - icon
  - illustration
  - chart
  - diagram
  - ui-component
  - logo
  - data-visualization
  - graphic-design
---

# TimeVerse SVG Master Skill

生成高质量 SVG 图像的专家技能。按使用场景分类，覆盖图标、插画、图表、UI 组件、Logo 和数据可视化六大场景。

## SVG 场景分类体系

本技能覆盖六大 SVG 应用场景：

| 场景 | 描述 | 典型用途 |
|------|------|----------|
| **图标 (Icons)** | 功能性图标、操作按钮、导航标识、状态指示 | 应用工具栏、导航菜单、状态提示、按钮图标 |
| **插画 (Illustrations)** | 装饰性插画、场景配图、角色插画、概念视觉 | 空状态页面、引导页、营销配图、品牌故事 |
| **图表 (Charts)** | 数据图表、流程图、思维导图、拓扑图 | 数据分析展示、流程说明、结构示意、报告 |
| **UI 组件 (UI Components)** | 界面元素、控件、卡片、布局组件 | 仪表盘、卡片组件、表单元素、弹窗面板 |
| **Logo (Logos)** | 品牌标识、徽标、徽章、文字标 | 品牌设计、产品 Logo、活动徽章、水印 |
| **数据可视化 (Data Visualization)** | 信息图、仪表盘可视化、地图可视化 | 数据大屏、业务报表、实时监控、统计展示 |

## Auto Trigger 自动触发条件

- 用户要求"生成/创建/设计 SVG 图像"
- 用户要求"画一个图标/插画/图表/Logo"
- 用户要求"帮我做一个数据可视化图表"
- 用户要求"设计一个 UI 组件（卡片/按钮/弹窗等）"
- 用户要求"SVG 代码"

## 输入 (Input)

用户提供以下信息：
1. **SVG 内容描述**：想要生成的图像内容、风格、配色
2. **场景分类**（可选）：icon / illustration / chart / ui-component / logo / data-viz
3. **尺寸要求**（可选）：默认 24x24（图标）、800x600（插画），可按需指定
4. **配色方案**（可选）：指定主色、渐变色或色板
5. **风格偏好**（可选）：简约/扁平/拟物/手绘/毛玻璃/霓虹/极简/像素风等
6. **参考示例**（可选）：提供参考图描述或类似风格

## 输出 (Output)

本技能始终产出：
1. **完整可用的 SVG 代码**：可直接在浏览器/应用中渲染
2. **代码说明**：解释 SVG 结构、关键属性和自定义方法
3. **使用建议**：适用场景、尺寸建议、颜色自定义指引
4. **预览方式**：提供直接可用的 HTML 预览代码片段

## SVG 生成质量要求

### 1. 代码质量
- **完整闭合**：所有标签必须正确闭合，属性值必须用双引号
- **视口规范**：始终设置 `viewBox` 和 `xmlns` 属性
- **语义化结构**：使用 `<defs>`、`<g>` 等标签进行分组，添加 `id`/`class` 标识
- **可伸缩性**：使用相对坐标和百分比，避免硬编码像素值
- **性能优化**：路径合并、减少节点、合理使用 `<use>` 复用元素

### 2. 设计质量
- **视觉层次**：主次分明，符合用户描述的视觉风格
- **色彩和谐**：使用协调的配色方案，支持深色/浅色模式适配
- **比例协调**：元素间距、大小比例符合视觉美学
- **响应式**：SVG 应能自适应不同的显示尺寸

### 3. 无障碍
- 添加 `role="img"` 和 `aria-label` 属性
- 图标类 SVG 应设置 `focusable="false"`

## 通用 SVG 最佳实践

```svg
<!-- 标准模板 -->
<svg
  xmlns="http://www.w3.org/2000/svg"
  viewBox="0 0 24 24"
  width="24"
  height="24"
  fill="none"
  stroke="currentColor"
  stroke-width="2"
  stroke-linecap="round"
  stroke-linejoin="round"
  role="img"
  aria-label="description"
>
  <!-- SVG 内容 -->
</svg>
```

## 执行流程 (Execution Flow)

### 1. 需求理解
- 确认用户的 SVG 场景分类
- 确认尺寸、配色、风格等关键参数
- 如有歧义，主动列出选项向用户提问澄清

### 2. 方案设计
- 根据场景分类选择对应的指南（guides/ 目录）
- 参考对应的示例（examples/ 目录）
- 确定 SVG 结构和实现方案

### 3. SVG 生成
- 生成完整的 SVG 代码
- 遵循该场景的指南规范
- 确保代码质量要求全部满足

### 4. 输出交付
- 提供完整 SVG 代码
- 提供 HTML 预览代码
- 说明自定义和使用方法

## 目录结构

本技能包包含以下内容：
- `SKILL.md`: 核心定义、触发条件和执行流程
- `prompts/system-prompt.md`: 系统提示词，加载为上下文指令
- `guides/svg-principles.md`: SVG 通用设计原则
- `guides/icon-design.md`: 图标设计指南
- `guides/illustration.md`: 插画设计指南
- `guides/chart-diagram.md`: 图表与流程图设计指南
- `guides/ui-components.md`: UI 组件设计指南
- `guides/logo-design.md`: Logo 设计指南
- `guides/data-viz.md`: 数据可视化设计指南
- `examples/icons.md`: 图标 Few-shot 示例
- `examples/illustrations.md`: 插画 Few-shot 示例
- `examples/charts.md`: 图表 Few-shot 示例
- `examples/ui-components.md`: UI 组件 Few-shot 示例
- `examples/logos.md`: Logo Few-shot 示例
- `examples/data-viz.md`: 数据可视化 Few-shot 示例

## 使用示例

### 示例 1：生成一个设置图标
```
用户：帮我生成一个设置齿轮图标，24x24，线性风格，蓝色
技能输出：带完整 SVG 代码的齿轮图标，附带 HTML 预览
```

### 示例 2：生成一个柱状图
```
用户：帮我做一个销售数据的柱状图，包含3个月的数据对比
技能输出：响应式柱状图 SVG，带图例和数值标签
```

### 示例 3：生成一个插画
```
用户：帮我画一幅"数据连接世界"的插画，800x600
技能输出：包含世界地图、数据节点、连接线条的插画 SVG
```

## 约束 (Constraints)

1. **必须生成可直接运行的 SVG 代码**，不能使用外部图片资源
2. **必须遵循对应场景的设计指南**（guides/ 目录下的规范）
3. **必须提供 HTML 预览代码片段**，方便用户即时查看效果
4. **复杂 SVG 必须添加注释**，说明各组成部分
5. **优先使用纯 SVG 实现**，不依赖外部 CSS 或 JavaScript
6. **禁止生成含有敏感内容的 SVG**（暴力、色情、政治敏感等）

## 兼容性

- 所有现代浏览器（Chrome、Firefox、Safari、Edge）
- React / Vue / Svelte 等前端框架（通过 `<img src>` 或内联 SVG）
- ShadCN UI / Tailwind CSS 等设计系统
- Icon 库工具（SVG 可直接转换为图标组件）
