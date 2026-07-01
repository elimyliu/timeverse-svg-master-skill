# TimeVerse SVG Master Skill

生成高质量 SVG 图像的专家技能包。覆盖**图标、插画、图表、UI 组件、Logo、数据可视化**六大场景，提供场景化设计指南和 Few-shot 示例。

## 功能特性

| 场景 | 描述 | 典型用途 |
|------|------|----------|
| **图标 (Icons)** | 功能性图标、操作按钮、导航标识、状态指示 | 应用工具栏、导航菜单、状态提示、按钮图标 |
| **插画 (Illustrations)** | 装饰性插画、场景配图、角色插画、概念视觉 | 空状态页面、引导页、营销配图、品牌故事 |
| **图表 (Charts)** | 数据图表、流程图、思维导图、拓扑图 | 数据分析展示、流程说明、结构示意、报告 |
| **UI 组件 (UI Components)** | 界面元素、控件、卡片、布局组件 | 仪表盘、卡片组件、表单元素、弹窗面板 |
| **Logo (Logos)** | 品牌标识、徽标、徽章、文字标 | 品牌设计、产品 Logo、活动徽章、水印 |
| **数据可视化 (Data Visualization)** | 信息图、仪表盘可视化、地图可视化 | 数据大屏、业务报表、实时监控、统计展示 |

## 项目结构

```
timeverse-svg-master-skill/
├── SKILL.md                    # 核心定义、触发条件和执行流程
├── skill.json                  # 技能元数据配置
├── prompts/
│   └── system-prompt.md        # 系统提示词，加载为上下文指令
├── guides/                     # 六大场景设计指南
│   ├── svg-principles.md       # SVG 通用设计原则
│   ├── icon-design.md          # 图标设计指南
│   ├── illustration.md         # 插画设计指南
│   ├── chart-diagram.md        # 图表与流程图设计指南
│   ├── ui-components.md        # UI 组件设计指南
│   ├── logo-design.md          # Logo 设计指南
│   └── data-viz.md             # 数据可视化设计指南
└── examples/                   # 六大场景 Few-shot 示例
    ├── icons.md
    ├── illustrations.md
    ├── charts.md
    ├── ui-components.md
    ├── logos.md
    └── data-viz.md
```

## 快速使用

1. 描述你想要生成的 SVG 内容、风格和配色
2. 指定场景分类（可选）：icon / illustration / chart / ui-component / logo / data-viz
3. 指定尺寸、配色方案和风格偏好（可选）
4. 技能将输出完整可用的 SVG 代码 + HTML 预览代码

### 使用示例

**生成图标：**
> 用户：帮我生成一个设置齿轮图标，24x24，线性风格，蓝色
>
> 输出：带完整 SVG 代码的齿轮图标，附带 HTML 预览

**生成图表：**
> 用户：帮我做一个销售数据的柱状图，包含3个月的数据对比
>
> 输出：响应式柱状图 SVG，带图例和数值标签

**生成插画：**
> 用户：帮我画一幅"数据连接世界"的插画，800x600
>
> 输出：包含世界地图、数据节点、连接线条的插画 SVG

## SVG 质量标准

- **代码质量**：完整闭合标签、规范视口、语义化结构、可伸缩性、性能优化
- **设计质量**：视觉层次分明、色彩和谐、比例协调、响应式适配
- **无障碍**：`role="img"`、`aria-label`、`focusable="false"`

## 兼容性

- 所有现代浏览器（Chrome、Firefox、Safari、Edge）
- React / Vue / Svelte 等前端框架
- ShadCN UI / Tailwind CSS 等设计系统
- 可转换为图标组件

## 关于

- **作者**: TimeVerseStudio
- **版本**: 1.0.0
- **标签**: `svg` `icon` `illustration` `chart` `diagram` `ui-component` `logo` `data-visualization` `graphic-design`
