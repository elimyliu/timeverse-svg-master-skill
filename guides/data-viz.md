# 数据可视化设计指南

## 概述

数据可视化通过 SVG 将复杂数据转化为直观的视觉形式。本指南覆盖信息图、仪表盘和高级可视化图表。

## 可视化类型

### 1. 信息图 (Infographic)
- 数据 + 插画的组合呈现
- 叙事性布局，引导读者自上而下阅读
- **包含元素**：数字、图标、简短说明、连接线

```svg
<svg viewBox="0 0 800 1000" xmlns="http://www.w3.org/2000/svg">
  <!-- 标题 -->
  <text x="400" y="60" text-anchor="middle" font-size="28" font-weight="700" fill="#111827">
    2024 年度数据概览
  </text>

  <!-- 统计卡片 -->
  <g transform="translate(80, 100)">
    <rect width="200" height="120" rx="12" fill="#f0fdf4" />
    <text x="100" y="40" text-anchor="middle" font-size="14" fill="#16a34a">总用户数</text>
    <text x="100" y="80" text-anchor="middle" font-size="32" font-weight="700" fill="#15803d">125K</text>
  </g>
</svg>
```

### 2. 仪表盘 (Dashboard)
- 多图表组合，网格化布局
- **包含元素**：各种图表类型、KPI 卡片、筛选区

```svg
<svg viewBox="0 0 1200 800" xmlns="http://www.w3.org/2000/svg">
  <!-- 仪表盘网格布局 -->
  <g class="kpi-row">
    <!-- KPI 卡片 -->
    <rect x="20" y="20" width="270" height="120" rx="8" fill="#ffffff" stroke="#e5e7eb" />
    <rect x="40" y="40" width="240" height="80" rx="8" fill="#ffffff" />
  </g>
  <g class="chart-row">
    <!-- 主图表区域 -->
    <rect x="20" y="160" width="580" height="300" rx="8" fill="#ffffff" stroke="#e5e7eb" />
    <rect x="620" y="160" width="560" height="300" rx="8" fill="#ffffff" stroke="#e5e7eb" />
  </g>
</svg>
```

### 3. 热力图 (Heatmap)
- 颜色编码的数据矩阵
- **关键参数**：色阶范围、单元格大小

```svg
<g class="heatmap">
  <!-- 色阶定义 -->
  <defs>
    <linearGradient id="heatGrad">
      <stop offset="0%" stop-color="#fef3c7" />
      <stop offset="50%" stop-color="#f97316" />
      <stop offset="100%" stop-color="#dc2626" />
    </linearGradient>
  </defs>

  <!-- 数据单元格 -->
  <rect x="0" y="0" width="30" height="30" fill="#fef3c7" rx="2" />
  <rect x="35" y="0" width="30" height="30" fill="#fed7aa" rx="2" />
  <rect x="70" y="0" width="30" height="30" fill="#f97316" rx="2" />
</g>
```

### 4. 网络关系图 (Network Graph)
- 节点 + 边的关系网络
- **关键元素**：节点（圆形）、连接线、标签

```svg
<g class="network">
  <!-- 连接线 -->
  <line x1="200" y1="200" x2="350" y2="150" stroke="#d1d5db" stroke-width="1.5" />
  <line x1="200" y1="200" x2="300" y2="300" stroke="#d1d5db" stroke-width="1.5" />
  <line x1="200" y1="200" x2="150" y2="300" stroke="#d1d5db" stroke-width="1.5" />

  <!-- 节点 -->
  <circle cx="200" cy="200" r="20" fill="#4f46e5" />
  <circle cx="350" cy="150" r="12" fill="#7c3aed" />
  <circle cx="300" cy="300" r="12" fill="#a855f7" />
  <circle cx="150" cy="300" r="12" fill="#8b5cf6" />
</g>
```

### 5. 桑基图 (Sankey Diagram)
- 流量/能量流动可视化
- 使用 `<path>` 绘制流动带

### 6. 地图可视化 (Map Visualization)
- 地理数据可视化
- 使用 `<path>` 绘制区域边界

## 设计规范

### 配色原则
- 使用色盲友好的配色方案
- 数据系列使用同色系渐变
- 对比数据使用色相差异明显的颜色

### 色盲友好色板
```
#4f46e5 (靛蓝)    #06b6d4 (青色)
#f59e0b (琥珀)    #10b981 (翠绿)
#ef4444 (红色)    #8b5cf6 (紫罗兰)
```

### 字体规范
- 数字：等宽字体优先，方便对比
- 标签：12-14px，清晰可读
- 标题：18-28px，突出层级

### 布局规范
- **信息图**：Z 字形或 F 形排版
- **仪表盘**：网格化布局，卡片式结构
- **数据故事**：从左到右、从上到下的叙事流

## 交互与动画

### CSS 动画
```svg
<style>
  @keyframes grow {
    from { transform: scaleY(0); }
    to { transform: scaleY(1); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }
  @keyframes countUp {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .bar-grow { animation: grow 0.8s ease-out; transform-origin: bottom; }
  .fade-in { animation: fadeIn 0.5s ease-out; }
  .count-up { animation: countUp 0.6s ease-out; }
</style>
```

### SMIL 动画
```svg
<rect x="40" y="250" width="40" height="0">
  <animate attributeName="height" from="0" to="100" dur="1s" fill="freeze" />
  <animate attributeName="y" from="250" to="150" dur="1s" fill="freeze" />
</rect>
```

## 最佳实践

1. **数据-墨水比**：去除所有非数据墨水，保持简洁
2. **直接标注**：尽量直接在图表上标注，减少图例依赖
3. **排序**：数据默认按数值排序（特殊需求除外）
4. **零基线**：柱状图必须从零开始
5. **比例一致**：同一图表中保持比例一致
6. **可读性**：确保文字旋转 45° 以内，避免倒置文字
7. **响应式**：使用 viewBox 确保在所有屏幕上都清晰

## 常见可视化模板

### KPI 卡片
```svg
<g class="kpi-card">
  <rect width="240" height="100" rx="8" fill="#ffffff" stroke="#e5e7eb" />
  <text x="16" y="30" font-size="12" fill="#6b7280">指标名称</text>
  <text x="16" y="60" font-size="28" font-weight="700" fill="#111827">123,456</text>
  <text x="16" y="80" font-size="12" fill="#10b981">↑ 12.5% 较上月</text>
</g>
```

### 仪表盘容器
```svg
<g class="dashboard-layout">
  <!-- 标题栏 -->
  <rect width="100%" height="60" fill="#ffffff" />
  <text x="24" y="38" font-size="20" font-weight="600" fill="#111827">仪表盘标题</text>

  <!-- 内容区 -->
  <g transform="translate(0, 60)">
    <!-- 网格背景 -->
    <rect width="100%" height="100%" fill="#f9fafb" />
  </g>
</g>
```
