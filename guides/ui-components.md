# UI 组件 SVG 设计指南

## 概述

UI 组件 SVG 用于设计系统中的界面元素。区别于图标，UI 组件 SVG 描绘的是完整的界面控件或容器。

## 组件类型

### 1. 卡片 (Cards)
**包含元素**：
- 容器（圆角矩形）
- 图像占位
- 标题文字
- 描述文字
- 操作按钮

```svg
<svg viewBox="0 0 320 400" xmlns="http://www.w3.org/2000/svg">
  <!-- 卡片背景 -->
  <rect width="320" height="400" rx="12" fill="#ffffff" stroke="#e5e7eb" stroke-width="1" />

  <!-- 图片区域 -->
  <rect x="16" y="16" width="288" height="180" rx="8" fill="#f3f4f6" />

  <!-- 图标占位 -->
  <rect x="140" y="90" width="40" height="40" rx="8" fill="#d1d5db" />

  <!-- 标题 -->
  <text x="24" y="224" font-size="18" font-weight="600" fill="#111827">卡片标题</text>

  <!-- 描述 -->
  <text x="24" y="250" font-size="14" fill="#6b7280">
    <tspan x="24" dy="0">这是一段卡片描述文字，</tspan>
    <tspan x="24" dy="20">展示卡片的内容概况。</tspan>
  </text>

  <!-- 按钮 -->
  <rect x="24" y="340" width="120" height="36" rx="6" fill="#4f46e5" />
  <text x="84" y="362" text-anchor="middle" font-size="14" fill="#ffffff" font-weight="500">了解详情</text>
</svg>
```

### 2. 按钮 (Buttons)
**包含元素**：
- 按钮背景（圆角矩形）
- 图标（可选）
- 文字标签

```svg
<!-- 主要按钮 -->
<g>
  <rect width="140" height="40" rx="8" fill="#4f46e5" />
  <text x="70" y="25" text-anchor="middle" font-size="14" fill="white" font-weight="500">提交</text>
</g>

<!-- 次要按钮 -->
<g transform="translate(160, 0)">
  <rect width="140" height="40" rx="8" fill="none" stroke="#d1d5db" stroke-width="1.5" />
  <text x="70" y="25" text-anchor="middle" font-size="14" fill="#374151" font-weight="500">取消</text>
</g>

<!-- 图标按钮 -->
<g transform="translate(320, 0)">
  <rect width="40" height="40" rx="8" fill="#f3f4f6" />
  <text x="20" y="25" text-anchor="middle" font-size="18" fill="#374151">+</text>
</g>
```

### 3. 输入框 (Input Fields)
**包含元素**：
- 容器（底部边框或圆角矩形）
- 标签文字
- 占位符文字
- 前缀/后缀图标（可选）

```svg
<!-- 输入框 -->
<g>
  <rect width="300" height="44" rx="8" fill="#ffffff" stroke="#d1d5db" stroke-width="1.5" />
  <text x="16" y="27" font-size="14" fill="#9ca3af">请输入内容...</text>
</g>
```

### 4. 弹窗/对话框 (Modals)
**包含元素**：
- 遮罩层
- 对话框容器（圆角矩形）
- 标题栏
- 内容区
- 操作按钮区

### 5. 标签页 (Tabs)
**包含元素**：
- 标签导航栏
- 激活指示器（下划线或背景色块）
- 标签文字

### 6. 导航栏 (Navigation)
**包含元素**：
- 容器背景
- Logo / 品牌文字
- 导航链接
- 操作按钮

### 7. 列表 (Lists)
**包含元素**：
- 列表项容器
- 图标/头像
- 标题文字
- 辅助文字
- 右箭头/操作

### 8. 表单 (Forms)
**包含元素**：
- 表单容器
- 多个输入框
- 标签
- 验证提示
- 提交按钮

## 设计规范

### 圆角规范
| 层级 | 圆角值 | 适用元素 |
|------|--------|----------|
| sm | 4px (rx="4") | 按钮、输入框 |
| md | 8px (rx="8") | 卡片、弹窗 |
| lg | 12px (rx="12") | 大卡片、面板 |
| xl | 16px+ (rx="16") | 弹窗、抽屉 |

### 阴影层级
```svg
<!-- shadow-sm -->
<filter id="shadow-sm">
  <feDropShadow dx="0" dy="1" stdDeviation="2" flood-opacity="0.05" />
</filter>

<!-- shadow-md -->
<filter id="shadow-md">
  <feDropShadow dx="0" dy="4" stdDeviation="6" flood-opacity="0.1" />
</filter>

<!-- shadow-lg -->
<filter id="shadow-lg">
  <feDropShadow dx="0" dy="8" stdDeviation="15" flood-opacity="0.1" />
</filter>
```

### 间距规范
- 卡片内边距：16px-24px
- 组件间距：8px-16px
- 元素间距：4px-8px
- 文字行高：1.5 倍字号

### 交互状态
- **default**：默认外观
- **hover**：轻微背景色变化或阴影加深
- **active/pressed**：略微缩放或颜色加深
- **disabled**：降低不透明度至 0.4-0.5
- **focus**：添加 `outline` 或 `ring` 效果

## 最佳实践

1. **原子化**：从最小 UI 单元开始，组合成复杂组件
2. **状态覆盖**：所有交互组件需包含 default/hover/active/disabled 状态
3. **一致性**：同一设计系统保持统一的圆角、间距、阴影层级
4. **无障碍**：添加适当的 `aria-label` 和 `role` 属性
5. **响应式**：组件应能适应不同容器尺寸
