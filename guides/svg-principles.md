# SVG 通用设计原则

## 坐标系与视口

### viewBox 基础
```
viewBox="minX minY width height"
```
- `minX`, `minY`：视口左上角坐标（通常为 0 0）
- `width`, `height`：视口内坐标空间的宽高
- 所有子元素坐标基于 viewBox 空间，而非实际像素

### 坐标系统
- 左上角为原点 (0, 0)
- X 轴正方向向右
- Y 轴正方向向下

## 基本图形元素

| 元素 | 用途 | 关键属性 |
|------|------|----------|
| `<rect>` | 矩形 | x, y, width, height, rx, ry |
| `<circle>` | 圆形 | cx, cy, r |
| `<ellipse>` | 椭圆 | cx, cy, rx, ry |
| `<line>` | 直线 | x1, y1, x2, y2 |
| `<polyline>` | 折线 | points |
| `<polygon>` | 多边形 | points |
| `<path>` | 任意路径 | d |
| `<text>` | 文本 | x, y, font-family, font-size |

## 路径命令 (Path Commands)

| 命令 | 名称 | 参数 | 说明 |
|------|------|------|------|
| M | moveto | x y | 移动到 |
| L | lineto | x y | 画线到 |
| H | horizontal lineto | x | 水平线到 |
| V | vertical lineto | y | 垂直线到 |
| C | curveto | x1 y1 x2 y2 x y | 三次贝塞尔曲线 |
| S | smooth curveto | x2 y2 x y | 平滑三次贝塞尔 |
| Q | quadratic curveto | x1 y1 x y | 二次贝塞尔曲线 |
| T | smooth quadratic curveto | x y | 平滑二次贝塞尔 |
| A | elliptical arc | rx ry x-axis-rotation large-arc sweep x y | 椭圆弧 |
| Z | closepath | 无 | 闭合路径 |

### 路径技巧
- 大写命令表示绝对坐标，小写表示相对坐标
- 路径合并：相邻路径可以合并为一个 `<path>` 减少标签数量
- 使用 `M` 命令在同一 path 中绘制多个不相连的形状

## 样式与属性

### 描边属性
- `stroke`：描边颜色
- `stroke-width`：描边宽度
- `stroke-linecap`：端点样式（butt / round / square）
- `stroke-linejoin`：连接样式（miter / round / bevel）
- `stroke-dasharray`：虚线数组
- `stroke-dashoffset`：虚线偏移
- `stroke-opacity`：描边透明度

### 填充属性
- `fill`：填充颜色（可设为 `none`）
- `fill-opacity`：填充透明度
- `fill-rule`：填充规则（nonzero / evenodd）

### 变换
- `transform="translate(x, y)"`：平移
- `transform="rotate(deg, cx, cy)"`：旋转
- `transform="scale(x, y)"`：缩放
- `transform="skewX(deg)"` / `transform="skewY(deg)"`：倾斜
- `transform="matrix(a, b, c, d, e, f)"`：矩阵变换

## 渐变

### 线性渐变
```svg
<defs>
  <linearGradient id="grad1" x1="0%" y1="0%" x2="100%" y2="0%">
    <stop offset="0%" stop-color="#ff0000" />
    <stop offset="100%" stop-color="#0000ff" />
  </linearGradient>
</defs>
```

### 径向渐变
```svg
<defs>
  <radialGradient id="grad2" cx="50%" cy="50%" r="50%">
    <stop offset="0%" stop-color="#ffffff" />
    <stop offset="100%" stop-color="#000000" />
  </radialGradient>
</defs>
```

## 滤镜效果

```svg
<defs>
  <!-- 阴影 -->
  <filter id="shadow">
    <feDropShadow dx="2" dy="2" stdDeviation="3" flood-opacity="0.3" />
  </filter>

  <!-- 模糊 -->
  <filter id="blur">
    <feGaussianBlur stdDeviation="3" />
  </filter>

  <!-- 毛玻璃 -->
  <filter id="glassmorphism">
    <feGaussianBlur in="SourceGraphic" stdDeviation="10" />
    <feColorMatrix type="matrix" values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 0.5 0" />
  </filter>
</defs>
```

## 声明复用

```svg
<defs>
  <!-- 定义可复用元素 -->
  <g id="icon-star">
    <path d="..." />
  </g>
</defs>

<!-- 使用 -->
<use href="#icon-star" x="0" y="0" />
<use href="#icon-star" x="24" y="0" fill="gold" />
```

## 性能优化

1. **路径合并**：将多个 `<path>` 合并为一个
2. **减少节点**：简化路径点数量
3. **复用元素**：对重复图形使用 `<defs>` + `<use>`
4. **避免过度嵌套**：不要超过 5 层 `<g>` 嵌套
5. **合理使用 viewBox**：确保坐标系匹配实际内容范围
6. **简化滤镜**：滤镜消耗性能，必要时才使用

## 颜色方案

### 常用配色组合

- **品牌主色 + 辅助色**：主色用于核心元素，辅助色用于次要元素
- **渐变色**：从主色到同色系浅色渐变，增加质感
- **深色模式适配**：使用 `currentColor` 或 CSS 变量实现

### 色彩模式

- `currentColor`：继承父元素颜色（图标通用）
- 十六进制：`#ff0000`
- RGB/RGBA：`rgb(255, 0, 0)` / `rgba(255, 0, 0, 0.5)`
- HSL/HSLA：`hsl(0, 100%, 50%)` / `hsla(0, 100%, 50%, 0.5)`

## 动画基础

```svg
<style>
  @keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }
  .animated { animation: spin 2s linear infinite; }
</style>
```

或使用 SMIL 动画：

```svg
<circle r="10">
  <animate attributeName="r" from="10" to="20" dur="1s" repeatCount="indefinite" />
</circle>
```
