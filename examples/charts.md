# 图表 Few-shot 示例

## 示例 1：柱状图

**用户输入**：生成一个展示近6个月销售数据的柱状图，包含图例和数据标签

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 350" role="img"
     aria-label="近6个月销售数据柱状图" style="max-width: 100%; height: auto;">
  <style>
    .label { font-family: system-ui, sans-serif; font-size: 12px; fill: #6b7280; }
    .value { font-family: system-ui, sans-serif; font-size: 11px; fill: #374151; font-weight: 600; }
  </style>

  <!-- 标题 -->
  <text x="250" y="30" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="16" font-weight="700" fill="#111827">近6个月销售数据</text>

  <!-- Y 轴 -->
  <line x1="60" y1="50" x2="60" y2="280" stroke="#e5e7eb" stroke-width="1"/>
  <!-- X 轴 -->
  <line x1="60" y1="280" x2="460" y2="280" stroke="#e5e7eb" stroke-width="1"/>

  <!-- 网格线 -->
  <g stroke="#f3f4f6" stroke-width="1">
    <line x1="60" y1="100" x2="460" y2="100"/>
    <line x1="60" y1="150" x2="460" y2="150"/>
    <line x1="60" y1="200" x2="460" y2="200"/>
    <line x1="60" y1="250" x2="460" y2="250"/>
  </g>

  <!-- Y 轴标签 -->
  <text x="50" y="104" text-anchor="end" class="label">100</text>
  <text x="50" y="154" text-anchor="end" class="label">75</text>
  <text x="50" y="204" text-anchor="end" class="label">50</text>
  <text x="50" y="254" text-anchor="end" class="label">25</text>
  <text x="50" y="284" text-anchor="end" class="label">0</text>

  <!-- 柱子 - 1月 -->
  <rect x="85" y="180" width="45" height="100" rx="3" fill="#4f46e5" class="bar">
    <animate attributeName="height" from="0" to="100" dur="0.8s" fill="freeze"/>
    <animate attributeName="y" from="280" to="180" dur="0.8s" fill="freeze"/>
  </rect>
  <text x="107" y="173" text-anchor="middle" class="value">25</text>
  <text x="107" y="300" text-anchor="middle" class="label">1月</text>

  <!-- 柱子 - 2月 -->
  <rect x="150" y="140" width="45" height="140" rx="3" fill="#6366f1" class="bar"/>
  <text x="172" y="133" text-anchor="middle" class="value">35</text>
  <text x="172" y="300" text-anchor="middle" class="label">2月</text>

  <!-- 柱子 - 3月 -->
  <rect x="215" y="100" width="45" height="180" rx="3" fill="#818cf8" class="bar"/>
  <text x="237" y="93" text-anchor="middle" class="value">45</text>
  <text x="237" y="300" text-anchor="middle" class="label">3月</text>

  <!-- 柱子 - 4月 -->
  <rect x="280" y="80" width="45" height="200" rx="3" fill="#a78bfa" class="bar"/>
  <text x="302" y="73" text-anchor="middle" class="value">50</text>
  <text x="302" y="300" text-anchor="middle" class="label">4月</text>

  <!-- 柱子 - 5月 -->
  <rect x="345" y="120" width="45" height="160" rx="3" fill="#c4b5fd" class="bar"/>
  <text x="367" y="113" text-anchor="middle" class="value">40</text>
  <text x="367" y="300" text-anchor="middle" class="label">5月</text>

  <!-- 柱子 - 6月 -->
  <rect x="410" y="60" width="45" height="220" rx="3" fill="#ddd6fe" class="bar"/>
  <text x="432" y="53" text-anchor="middle" class="value">55</text>
  <text x="432" y="300" text-anchor="middle" class="label">6月</text>

  <!-- 图例 -->
  <g transform="translate(180, 325)">
    <rect x="0" y="0" width="12" height="12" rx="2" fill="#4f46e5"/>
    <text x="18" y="10" class="label">月销售额（万元）</text>
  </g>
</svg>
```

---

## 示例 2：流程图

**用户输入**：生成一个简单的用户登录流程图

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 600" role="img"
     aria-label="用户登录流程图" style="max-width: 100%; height: auto;">
  <defs>
    <marker id="arrowhead" markerWidth="10" markerHeight="7" refX="10" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#9ca3af"/>
    </marker>
  </defs>

  <!-- 开始 -->
  <rect x="175" y="20" width="150" height="45" rx="22" fill="#dbeafe" stroke="#3b82f6" stroke-width="2"/>
  <text x="250" y="48" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="14" font-weight="600" fill="#1e40af">开始</text>

  <!-- 箭头 -->
  <line x1="250" y1="65" x2="250" y2="95" stroke="#9ca3af" stroke-width="2" marker-end="url(#arrowhead)"/>

  <!-- 输入账号密码 -->
  <rect x="160" y="100" width="180" height="45" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="2"/>
  <text x="250" y="127" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="14" fill="#374151">输入账号和密码</text>

  <!-- 箭头 -->
  <line x1="250" y1="145" x2="250" y2="175" stroke="#9ca3af" stroke-width="2" marker-end="url(#arrowhead)"/>

  <!-- 验证 -->
  <polygon points="250,180 330,220 250,260 170,220" fill="#fef3c7" stroke="#f59e0b" stroke-width="2"/>
  <text x="250" y="225" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="14" fill="#92400e">验证账号</text>

  <!-- 验证失败分支 -->
  <line x1="330" y1="220" x2="390" y2="220" stroke="#ef4444" stroke-width="2" marker-end="url(#arrowhead)"/>
  <rect x="390" y="200" width="100" height="40" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.5"/>
  <text x="440" y="225" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="12" fill="#dc2626">提示错误</text>

  <!-- 验证成功箭头 -->
  <line x1="250" y1="260" x2="250" y2="300" stroke="#9ca3af" stroke-width="2" marker-end="url(#arrowhead)"/>

  <!-- 登录成功 -->
  <rect x="160" y="305" width="180" height="45" rx="6" fill="#f0fdf4" stroke="#22c55e" stroke-width="2"/>
  <text x="250" y="332" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="14" font-weight="600" fill="#15803d">登录成功</text>

  <!-- 箭头 -->
  <line x1="250" y1="350" x2="250" y2="380" stroke="#9ca3af" stroke-width="2" marker-end="url(#arrowhead)"/>

  <!-- 结束 -->
  <rect x="175" y="385" width="150" height="45" rx="22" fill="#fce7f3" stroke="#ec4899" stroke-width="2"/>
  <text x="250" y="413" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="14" font-weight="600" fill="#be185d">结束</text>
</svg>
```

---

## 示例 3：饼图

**用户输入**：生成一个市场份额饼图，4个品类

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 450 320" role="img"
     aria-label="市场份额饼图" style="max-width: 100%; height: auto;">
  <!-- 标题 -->
  <text x="225" y="25" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="16" font-weight="700" fill="#111827">市场份额分布</text>

  <!-- 饼图 -->
  <g transform="translate(170, 175)">
    <!-- 品类 A - 40% -->
    <path d="M0,0 L0,-120 A120,120 0 0,1 114.2,-37.1 Z" fill="#4f46e5"/>
    <!-- 品类 B - 30% -->
    <path d="M0,0 L114.2,-37.1 A120,120 0 0,1 37.1,114.2 Z" fill="#7c3aed"/>
    <!-- 品类 C - 20% -->
    <path d="M0,0 L37.1,114.2 A120,120 0 0,1 -96,72 Z" fill="#a855f7"/>
    <!-- 品类 D - 10% -->
    <path d="M0,0 L-96,72 A120,120 0 0,1 0,-120 Z" fill="#c4b5fd"/>
  </g>

  <!-- 图例 -->
  <g transform="translate(320, 80)" font-family="system-ui, sans-serif" font-size="13">
    <rect x="0" y="0" width="14" height="14" rx="3" fill="#4f46e5"/>
    <text x="22" y="11" fill="#374151">品类 A 40%</text>

    <rect x="0" y="30" width="14" height="14" rx="3" fill="#7c3aed"/>
    <text x="22" y="41" fill="#374151">品类 B 30%</text>

    <rect x="0" y="60" width="14" height="14" rx="3" fill="#a855f7"/>
    <text x="22" y="71" fill="#374151">品类 C 20%</text>

    <rect x="0" y="90" width="14" height="14" rx="3" fill="#c4b5fd"/>
    <text x="22" y="101" fill="#374151">品类 D 10%</text>
  </g>
</svg>
```
