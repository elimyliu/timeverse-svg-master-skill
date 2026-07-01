# 插画 Few-shot 示例

## 示例 1：空状态插画

**用户输入**：帮我画一个"暂无数据"的空状态插画，400x300，扁平风格，蓝色系

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300" width="100%" height="100%"
     role="img" aria-label="暂无数据">
  <!-- 背景 -->
  <rect width="400" height="300" fill="#f0f4ff" rx="16"/>

  <!-- 放大镜图形 -->
  <g transform="translate(170, 90)">
    <circle cx="30" cy="30" r="28" fill="none" stroke="#93c5fd" stroke-width="6"/>
    <line x1="50" y1="50" x2="70" y2="70" stroke="#93c5fd" stroke-width="6" stroke-linecap="round"/>
  </g>

  <!-- 文件图形（放大镜下方） -->
  <g transform="translate(157, 140)">
    <rect x="0" y="5" width="70" height="55" rx="4" fill="#bfdbfe"/>
    <rect x="5" y="10" width="60" height="4" rx="2" fill="#93c5fd"/>
    <rect x="5" y="20" width="40" height="4" rx="2" fill="#93c5fd"/>
    <rect x="5" y="30" width="50" height="4" rx="2" fill="#93c5fd"/>
  </g>

  <!-- 提示文字 -->
  <text x="200" y="235" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="16" fill="#6b7280" font-weight="500">暂无数据</text>
  <text x="200" y="260" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="13" fill="#9ca3af">还没有任何数据，稍后再来看看</text>
</svg>
```

---

## 示例 2：科技感渐变插画

**用户输入**：画一幅科技感插画，800x600，深蓝紫色渐变背景，包含数据节点和连接线

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600" role="img"
     aria-label="科技数据插画" style="max-width: 100%; height: auto;">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#1e1b4b"/>
      <stop offset="100%" stop-color="#312e81"/>
    </linearGradient>
    <linearGradient id="glowGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#818cf8" stop-opacity="0.6"/>
      <stop offset="100%" stop-color="#6366f1" stop-opacity="0"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="4" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <filter id="nodeGlow">
      <feGaussianBlur stdDeviation="8" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>

  <!-- 背景 -->
  <rect width="800" height="600" fill="url(#bgGrad)"/>

  <!-- 网格线 -->
  <g stroke="#4338ca" stroke-opacity="0.3" stroke-width="1">
    <line x1="0" y1="100" x2="800" y2="100"/>
    <line x1="0" y1="200" x2="800" y2="200"/>
    <line x1="0" y1="300" x2="800" y2="300"/>
    <line x1="0" y1="400" x2="800" y2="400"/>
    <line x1="0" y1="500" x2="800" y2="500"/>
    <line x1="100" y1="0" x2="100" y2="600"/>
    <line x1="200" y1="0" x2="200" y2="600"/>
    <line x1="300" y1="0" x2="300" y2="600"/>
    <line x1="400" y1="0" x2="400" y2="600"/>
    <line x1="500" y1="0" x2="500" y2="600"/>
    <line x1="600" y1="0" x2="600" y2="600"/>
    <line x1="700" y1="0" x2="700" y2="600"/>
  </g>

  <!-- 数据连接线 -->
  <g stroke="#818cf8" stroke-opacity="0.5" stroke-width="1.5" fill="none">
    <path d="M200,200 Q300,150 400,250 T550,180"/>
    <path d="M400,250 Q450,350 600,280"/>
    <path d="M200,400 Q350,380 400,250"/>
    <path d="M550,180 Q600,100 650,120"/>
  </g>

  <!-- 数据节点 -->
  <g filter="url(#nodeGlow)">
    <circle cx="200" cy="200" r="6" fill="#818cf8"/>
    <circle cx="400" cy="250" r="8" fill="#a78bfa"/>
    <circle cx="550" cy="180" r="6" fill="#818cf8"/>
    <circle cx="200" cy="400" r="5" fill="#6366f1"/>
    <circle cx="600" cy="280" r="5" fill="#6366f1"/>
    <circle cx="650" cy="120" r="4" fill="#818cf8"/>
  </g>

  <!-- 中心标题 -->
  <g filter="url(#glow)">
    <text x="400" y="480" text-anchor="middle"
          font-family="system-ui, sans-serif"
          font-size="28" font-weight="700" fill="#e0e7ff" letter-spacing="2">
      智能数据平台
    </text>
  </g>
  <text x="400" y="510" text-anchor="middle"
        font-family="system-ui, sans-serif"
        font-size="14" fill="#818cf8">
    实时数据分析 · 智能决策 · 云端部署
  </text>
</svg>
```

---

## 示例 3：手绘风格插画

**用户输入**：画一个手绘风格的团队协作场景插画

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 400" role="img"
     aria-label="团队协作" style="max-width: 100%; height: auto;">
  <!-- 背景 -->
  <rect width="600" height="400" fill="#fffbeb" rx="20"/>

  <!-- 三个人物（简化手绘风格） -->
  <g stroke="#292524" stroke-width="2.5" stroke-linecap="round" fill="none">
    <!-- 人物1 -->
    <g transform="translate(120, 160)">
      <circle cx="40" cy="30" r="20"/>
      <path d="M40,50 L40,100 M20,70 L40,65 L60,70 M20,120 L40,100 L60,120"/>
    </g>
    <!-- 人物2 -->
    <g transform="translate(260, 140)">
      <circle cx="40" cy="30" r="22"/>
      <path d="M40,52 L40,105 M18,75 L40,68 L62,75 M18,130 L40,105 L62,130"/>
    </g>
    <!-- 人物3 -->
    <g transform="translate(400, 160)">
      <circle cx="40" cy="30" r="20"/>
      <path d="M40,50 L40,100 M22,72 L40,67 L58,72 M22,122 L40,100 L58,122"/>
    </g>
  </g>

  <!-- 连接线（协作关系） -->
  <g stroke="#fbbf24" stroke-width="3" stroke-dasharray="8,4" fill="none">
    <path d="M170,200 Q220,180 260,190"/>
    <path d="M300,200 Q350,180 400,190"/>
  </g>

  <!-- 标题 -->
  <text x="300" y="350" text-anchor="middle"
        font-family="system-ui, sans-serif"
        font-size="20" fill="#292524">一起协作, 创造更多</text>
</svg>
```
