# 图表与流程图设计指南

## 概述

SVG 图表和流程图用于数据展示和流程说明。利用 SVG 的矢量特性，可以实现高精度、可交互的图表。

## 图表类型

### 1. 柱状图 (Bar Chart)
**关键元素**：
- X 轴（分类轴）和 Y 轴（数值轴）
- 柱子（`<rect>`）：宽度和高度代表数值
- 轴标签和数据标签

```svg
<!-- 柱状图结构 -->
<g class="bars">
  <rect x="40" y="150" width="40" height="100" fill="#4f46e5" rx="4" />
  <rect x="100" y="100" width="40" height="150" fill="#7c3aed" rx="4" />
  <rect x="160" y="50" width="40" height="200" fill="#a855f7" rx="4" />
</g>
```

### 2. 折线图 (Line Chart)
**关键元素**：
- 折线（`<polyline>` 或 `<path>`）
- 数据点（`<circle>`）
- 坐标轴和网格线

```svg
<g class="line-chart">
  <!-- 网格线 -->
  <line x1="40" y1="50" x2="40" y2="250" stroke="#e5e7eb" />
  <line x1="40" y1="250" x2="360" y2="250" stroke="#e5e7eb" />

  <!-- 折线 -->
  <polyline points="60,200 120,150 180,100 240,130 300,80"
    fill="none" stroke="#4f46e5" stroke-width="2.5" />

  <!-- 数据点 -->
  <circle cx="60" cy="200" r="4" fill="#4f46e5" />
  <circle cx="120" cy="150" r="4" fill="#4f46e5" />
</g>
```

### 3. 饼图/环形图 (Pie / Donut Chart)
**关键元素**：
- 扇形（使用 `<path>` 的弧形命令 A）
- 中心孔（环形图）
- 图例

```svg
<!-- 环形图 -->
<g transform="translate(200, 200)">
  <!-- 各扇形通过 path 绘制 -->
  <path d="M0,0 L100,0 A100,100 0 0,1 50,86.6 Z" fill="#4f46e5" />
  <path d="..." fill="#7c3aed" />
  <!-- 中心孔 -->
  <circle cx="0" cy="0" r="50" fill="white" />
</g>
```

### 4. 流程图 (Flowchart)
**关键元素**：
- 节点：圆角矩形（开始/结束）、矩形（过程）、菱形（判断）
- 连线：带箭头线段
- 标签文字

```svg
<g class="flowchart">
  <!-- 开始节点 -->
  <rect x="200" y="20" width="120" height="40" rx="20" fill="#dbeafe" stroke="#3b82f6" />
  <text x="260" y="45" text-anchor="middle" fill="#1e40af" font-size="14">开始</text>

  <!-- 连线 -->
  <line x1="260" y1="60" x2="260" y2="90" stroke="#94a3b8" stroke-width="2" />
  <polygon points="256,85 260,95 264,85" fill="#94a3b8" />

  <!-- 过程节点 -->
  <rect x="180" y="90" width="160" height="40" rx="4" fill="#f0fdf4" stroke="#22c55e" />
</g>
```

### 5. 雷达图 (Radar Chart)
- 使用 `<polygon>` 绘制背景网格
- 使用 `<polygon>` 绘制数据区域
- 使用 `<text>` 标注各维度标签

### 6. 思维导图 (Mind Map)
- 中心节点 + 发散分支
- 使用 `<path>` 绘制连接线
- 使用 `<rect>` 或 `<text>` 作为节点

## 图表设计规范

### 配色原则
- 使用品牌色或色盲友好的配色方案
- 同一图表系列使用同色系渐变
- 对比数据使用互补色

### 推荐色板
```
#4f46e5 (靛蓝)    #7c3aed (紫色)
#06b6d4 (青色)    #10b981 (翠绿)
#f59e0b (琥珀)    #ef4444 (红色)
#ec4899 (粉色)    #8b5cf6 (紫罗兰)
```

### 字体规范
- 数字使用等宽字体 `font-variant-numeric: tabular-nums`
- 标签字体 11-13px，标题字体 14-16px
- 使用系统字体栈：`system-ui, -apple-system, sans-serif`

### 标注规范
- **标题**：图表上方居中
- **图例**：右上角或底部居中
- **数据标签**：柱状图在柱子上方，折线图在点附近
- **坐标轴标签**：X 轴下方，Y 轴左侧（旋转或水平）
- **网格线**：浅色虚线，不干扰数据展示

## 最佳实践

1. **零值处理**：图表应正确处理零值和空值
2. **自适应范围**：Y 轴范围应合理包含所有数据点
3. **数据标签**：关键数据点添加数值标签
4. **交互提示**：可考虑添加 hover 效果（需要配合 CSS）
5. **动画**：加载动画可增强体验（使用 CSS animation）
6. **可缩放**：使用 viewBox 确保图表在不同尺寸下清晰

## 响应式图表模板

```svg
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 400 300"
     role="img"
     aria-label="图表描述"
     style="max-width: 100%; height: auto;">
  <!-- 图表内容 -->
  <style>
    .grid-line { stroke: #e5e7eb; stroke-width: 1; stroke-dasharray: 4,4; }
    .bar { transition: opacity 0.3s; }
    .bar:hover { opacity: 0.8; }
    .label { font-family: system-ui, sans-serif; font-size: 12px; fill: #6b7280; }
  </style>
</svg>
```
