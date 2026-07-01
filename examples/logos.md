# Logo Few-shot 示例

## 示例 1：科技公司 Logo（图形标）

**用户输入**：设计一个科技公司的 Logo，使用几何图形，蓝色系

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200" role="img"
     aria-label="科技公司 Logo" style="max-width: 100%; height: auto;">
  <defs>
    <linearGradient id="logoGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#4f46e5"/>
      <stop offset="100%" stop-color="#06b6d4"/>
    </linearGradient>
  </defs>

  <!-- 背景六边形 -->
  <polygon points="100,10 172,55 172,145 100,190 28,145 28,55"
           fill="url(#logoGrad)" opacity="0.1"/>

  <!-- 主图形 - 抽象 "N" 或连接节点 -->
  <g fill="none" stroke="url(#logoGrad)" stroke-width="4" stroke-linecap="round" stroke-linejoin="round">
    <circle cx="100" cy="60" r="20" fill="white" stroke-width="4"/>
    <circle cx="60" cy="130" r="15" fill="white" stroke-width="4"/>
    <circle cx="140" cy="130" r="15" fill="white" stroke-width="4"/>

    <line x1="100" y1="80" x2="70" y2="118"/>
    <line x1="100" y1="80" x2="130" y2="118"/>
    <line x1="75" y1="130" x2="125" y2="130"/>
  </g>
</svg>
```

---

## 示例 2：文字标 Logo

**用户输入**：设计一个 "NovaTech" 的文字标 Logo

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 150" role="img"
     aria-label="NovaTech Logo" style="max-width: 100%; height: auto;">
  <defs>
    <linearGradient id="textGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#4f46e5"/>
      <stop offset="100%" stop-color="#7c3aed"/>
    </linearGradient>
  </defs>

  <!-- 装饰标记 -->
  <g transform="translate(30, 20)">
    <rect width="8" height="60" rx="4" fill="url(#textGrad)"/>
    <rect x="14" y="20" width="8" height="40" rx="4" fill="#a78bfa"/>
  </g>

  <!-- 主文字 -->
  <text x="80" y="75" font-family="system-ui, -apple-system, sans-serif"
        font-size="48" font-weight="800" fill="url(#textGrad)" letter-spacing="-1">
    Nova
  </text>
  <text x="80" y="75" font-family="system-ui, -apple-system, sans-serif"
        font-size="48" font-weight="300" fill="#6b7280" letter-spacing="-1">
    <tspan dx="100">Tech</tspan>
  </text>

  <!-- 标语 -->
  <text x="80" y="100" font-family="system-ui, -apple-system, sans-serif"
        font-size="11" fill="#9ca3af" letter-spacing="4">INNOVATION FORWARD</text>
</svg>
```

---

## 示例 3：徽章标 Logo

**用户输入**：设计一个咖啡店的圆形徽章 Logo

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200" role="img"
     aria-label="咖啡店 Logo" style="max-width: 100%; height: auto;">
  <!-- 外圈 -->
  <circle cx="100" cy="100" r="95" fill="#fef3c7" stroke="#92400e" stroke-width="3"/>
  <circle cx="100" cy="100" r="88" fill="none" stroke="#d97706" stroke-width="2" stroke-dasharray="6,4"/>

  <!-- 咖啡杯 -->
  <g transform="translate(70, 60)">
    <!-- 杯身 -->
    <rect x="10" y="15" width="40" height="35" rx="3" fill="#92400e"/>
    <!-- 杯把 -->
    <path d="M50,22 Q65,22 65,35 Q65,47 50,47" fill="none" stroke="#92400e" stroke-width="4" stroke-linecap="round"/>
    <!-- 咖啡液 -->
    <rect x="13" y="25" width="34" height="22" rx="2" fill="#fef3c7"/>
    <!-- 热气 -->
    <path d="M20,12 Q22,5 20,0" fill="none" stroke="#d97706" stroke-width="2" stroke-linecap="round"/>
    <path d="M30,10 Q32,3 30,-2" fill="none" stroke="#d97706" stroke-width="2" stroke-linecap="round"/>
    <path d="M40,12 Q42,5 40,0" fill="none" stroke="#d97706" stroke-width="2" stroke-linecap="round"/>
  </g>

  <!-- 顶部文字 -->
  <text x="100" y="153" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="14" font-weight="700" fill="#92400e" letter-spacing="2">BREW</text>

  <!-- 底部文字 -->
  <text x="100" y="172" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="11" fill="#d97706" letter-spacing="3">EST. 2024</text>
</svg>
```
