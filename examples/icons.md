# 图标 Few-shot 示例

## 示例 1：线性风格 - 设置齿轮图标

**用户输入**：生成一个 24x24 的设置齿轮图标，线性风格

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"
     fill="none" stroke="currentColor" stroke-width="2"
     stroke-linecap="round" stroke-linejoin="round"
     role="img" aria-label="设置" focusable="false">
  <circle cx="12" cy="12" r="3"/>
  <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/>
</svg>
```

**设计要点**：
- 描边宽度统一 2px
- 端点和连接使用 round 样式
- 中心齿轮齿数适中，保持视觉平衡

---

## 示例 2：面性风格 - 首页图标

**用户输入**：生成一个 24x24 的首页图标，面性填充风格

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"
     fill="currentColor" role="img" aria-label="首页" focusable="false">
  <path d="M12 2L2 11v11h7v-7h6v7h7V11L12 2z"/>
</svg>
```

**设计要点**：
- 使用 `fill="currentColor"` 单色填充
- 简洁路径，减少节点数
- 保持屋顶和房屋的结构可识别性

---

## 示例 3：双色风格 - 通知图标

**用户输入**：生成一个 24x24 的通知铃铛图标，双色风格

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"
     role="img" aria-label="通知" focusable="false">
  <path fill="currentColor" fill-opacity="0.3" d="M12 22c1.1 0 2-.9 2-2h-4c0 1.1.9 2 2 2z"/>
  <path fill="currentColor" d="M18 16v-5c0-3.07-1.63-5.64-4.5-6.32V4c0-.83-.67-1.5-1.5-1.5s-1.5.67-1.5 1.5v.68C7.64 5.36 6 7.92 6 11v5l-2 2v1h16v-1l-2-2z"/>
</svg>
```

**设计要点**：
- 双色使用不同的透明度区分层次
- 铃铛主体用主色，声音波动用浅色

---

## 示例 4：加载动画图标

**用户输入**：生成一个 24x24 的加载旋转图标

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"
     fill="none" stroke="currentColor" stroke-width="2"
     stroke-linecap="round" stroke-linejoin="round"
     role="img" aria-label="加载中" focusable="false">
  <style>
    @keyframes spin { to { transform: rotate(360deg); } }
    .loader { animation: spin 1s linear infinite; transform-origin: center; }
  </style>
  <path class="loader" d="M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4M4.93 19.07l2.83-2.83M16.24 7.76l2.83-2.83"/>
</svg>
```

**设计要点**：
- 使用 CSS animation 实现旋转
- 线条均匀分布，旋转时视觉流畅
