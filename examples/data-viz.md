# 数据可视化 Few-shot 示例

## 示例 1：信息图 - 年度数据概览

**用户输入**：生成一个年度数据概览信息图，包含3个核心KPI和趋势

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 500" role="img"
     aria-label="2024年度数据概览" style="max-width: 100%; height: auto;">
  <!-- 背景 -->
  <rect width="800" height="500" fill="#f8fafc" rx="20"/>

  <!-- 标题 -->
  <text x="400" y="45" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="22" font-weight="700" fill="#0f172a">2024 年度数据概览</text>

  <!-- KPI 卡片 1 -->
  <g transform="translate(30, 70)">
    <rect width="230" height="120" rx="10" fill="#ffffff" stroke="#e2e8f0" stroke-width="1"/>
    <rect width="4" height="40" rx="2" x="16" y="20" fill="#4f46e5"/>
    <text x="28" y="34" font-family="system-ui, sans-serif" font-size="12" fill="#64748b">总用户数</text>
    <text x="28" y="65" font-family="system-ui, sans-serif" font-size="28" font-weight="700" fill="#0f172a">1,234,567</text>
    <text x="28" y="90" font-family="system-ui, sans-serif" font-size="12" fill="#10b981">↑ 12.5% 同比增长</text>
  </g>

  <!-- KPI 卡片 2 -->
  <g transform="translate(285, 70)">
    <rect width="230" height="120" rx="10" fill="#ffffff" stroke="#e2e8f0" stroke-width="1"/>
    <rect width="4" height="40" rx="2" x="16" y="20" fill="#06b6d4"/>
    <text x="28" y="34" font-family="system-ui, sans-serif" font-size="12" fill="#64748b">总收入</text>
    <text x="28" y="65" font-family="system-ui, sans-serif" font-size="28" font-weight="700" fill="#0f172a">$89.2M</text>
    <text x="28" y="90" font-family="system-ui, sans-serif" font-size="12" fill="#10b981">↑ 8.3% 同比增长</text>
  </g>

  <!-- KPI 卡片 3 -->
  <g transform="translate(540, 70)">
    <rect width="230" height="120" rx="10" fill="#ffffff" stroke="#e2e8f0" stroke-width="1"/>
    <rect width="4" height="40" rx="2" x="16" y="20" fill="#f59e0b"/>
    <text x="28" y="34" font-family="system-ui, sans-serif" font-size="12" fill="#64748b">活跃率</text>
    <text x="28" y="65" font-family="system-ui, sans-serif" font-size="28" font-weight="700" fill="#0f172a">76.8%</text>
    <text x="28" y="90" font-family="system-ui, sans-serif" font-size="12" fill="#10b981">↑ 3.2% 同比提升</text>
  </g>

  <!-- 趋势图区域 -->
  <g transform="translate(30, 210)">
    <rect width="740" height="260" rx="10" fill="#ffffff" stroke="#e2e8f0" stroke-width="1"/>

    <!-- 内部标题 -->
    <text x="20" y="30" font-family="system-ui, sans-serif" font-size="14" font-weight="600" fill="#0f172a">月度活跃用户趋势</text>

    <!-- 网格 -->
    <g stroke="#f1f5f9" stroke-width="1">
      <line x1="50" y1="60" x2="700" y2="60"/>
      <line x1="50" y1="110" x2="700" y2="110"/>
      <line x1="50" y1="160" x2="700" y2="160"/>
      <line x1="50" y1="210" x2="700" y2="210"/>
    </g>

    <!-- Y 轴标签 -->
    <g font-family="system-ui, sans-serif" font-size="10" fill="#94a3b8" text-anchor="end">
      <text x="42" y="64">100K</text>
      <text x="42" y="114">75K</text>
      <text x="42" y="164">50K</text>
      <text x="42" y="214">25K</text>
    </g>

    <!-- 面积图填充 -->
    <path d="M60,200 L60,200 Q130,200 160,180 Q200,155 230,165 Q270,145 300,150 Q340,130 370,140 Q410,120 440,125 Q480,105 510,115 Q550,95 580,105 Q620,85 650,90 Q680,80 700,85 L700,220 L60,220 Z"
          fill="#4f46e5" fill-opacity="0.1"/>

    <!-- 折线 -->
    <polyline points="60,200 160,180 230,165 300,150 370,140 440,125 510,115 580,105 650,90 700,85"
              fill="none" stroke="#4f46e5" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>

    <!-- 数据点 -->
    <g fill="#4f46e5">
      <circle cx="60" cy="200" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="160" cy="180" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="230" cy="165" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="300" cy="150" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="370" cy="140" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="440" cy="125" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="510" cy="115" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="580" cy="105" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="650" cy="90" r="4" fill="white" stroke="#4f46e5" stroke-width="2"/>
      <circle cx="700" cy="85" r="5" fill="#4f46e5" stroke="white" stroke-width="2"/>
    </g>

    <!-- X 轴标签 -->
    <g font-family="system-ui, sans-serif" font-size="10" fill="#94a3b8" text-anchor="middle">
      <text x="60" y="240">1月</text>
      <text x="160" y="240">3月</text>
      <text x="300" y="240">5月</text>
      <text x="440" y="240">7月</text>
      <text x="580" y="240">9月</text>
      <text x="700" y="240">12月</text>
    </g>
  </g>
</svg>
```

---

## 示例 2：仪表盘

**用户输入**：生成一个简洁的监控仪表盘布局 SVG

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 700" role="img"
     aria-label="监控仪表盘" style="max-width: 100%; height: auto;">
  <!-- 背景 -->
  <rect width="1200" height="700" fill="#f1f5f9"/>

  <!-- 顶部导航栏 -->
  <rect width="1200" height="60" fill="#1e293b"/>
  <text x="24" y="38" font-family="system-ui, sans-serif" font-size="18" font-weight="600" fill="#ffffff">监控中心</text>
  <text x="1176" y="38" text-anchor="end" font-family="system-ui, sans-serif" font-size="12" fill="#94a3b8">最后更新: 15:30:22</text>

  <!-- KPI 行 -->
  <g transform="translate(20, 80)">
    <rect x="0" y="0" width="270" height="80" rx="8" fill="#ffffff"/>
    <rect x="0" y="0" width="4" height="80" rx="2" fill="#10b981"/>
    <text x="24" y="28" font-family="system-ui, sans-serif" font-size="12" fill="#64748b">CPU 使用率</text>
    <text x="24" y="55" font-family="system-ui, sans-serif" font-size="24" font-weight="700" fill="#0f172a">45.2%</text>
  </g>

  <g transform="translate(310, 80)">
    <rect x="0" y="0" width="270" height="80" rx="8" fill="#ffffff"/>
    <rect x="0" y="0" width="4" height="80" rx="2" fill="#3b82f6"/>
    <text x="24" y="28" font-family="system-ui, sans-serif" font-size="12" fill="#64748b">内存使用</text>
    <text x="24" y="55" font-family="system-ui, sans-serif" font-size="24" font-weight="700" fill="#0f172a">6.2 GB / 16 GB</text>
  </g>

  <g transform="translate(600, 80)">
    <rect x="0" y="0" width="270" height="80" rx="8" fill="#ffffff"/>
    <rect x="0" y="0" width="4" height="80" rx="2" fill="#f59e0b"/>
    <text x="24" y="28" font-family="system-ui, sans-serif" font-size="12" fill="#64748b">磁盘 I/O</text>
    <text x="24" y="55" font-family="system-ui, sans-serif" font-size="24" font-weight="700" fill="#0f172a">156 MB/s</text>
  </g>

  <g transform="translate(890, 80)">
    <rect x="0" y="0" width="270" height="80" rx="8" fill="#ffffff"/>
    <rect x="0" y="0" width="4" height="80" rx="2" fill="#ef4444"/>
    <text x="24" y="28" font-family="system-ui, sans-serif" font-size="12" fill="#64748b">网络流量</text>
    <text x="24" y="55" font-family="system-ui, sans-serif" font-size="24" font-weight="700" fill="#0f172a">2.3 Gbps</text>
  </g>

  <!-- 主图表区 -->
  <g transform="translate(20, 180)">
    <rect width="740" height="240" rx="8" fill="#ffffff"/>
    <text x="20" y="28" font-family="system-ui, sans-serif" font-size="14" font-weight="600" fill="#0f172a">实时流量</text>
  </g>

  <!-- 右侧面板 -->
  <g transform="translate(780, 180)">
    <rect width="390" height="240" rx="8" fill="#ffffff"/>
    <text x="20" y="28" font-family="system-ui, sans-serif" font-size="14" font-weight="600" fill="#0f172a">最近告警</text>
  </g>

  <!-- 底部区域 -->
  <g transform="translate(20, 440)">
    <rect width="360" height="230" rx="8" fill="#ffffff"/>
    <text x="20" y="28" font-family="system-ui, sans-serif" font-size="14" font-weight="600" fill="#0f172a">服务状态</text>
  </g>

  <g transform="translate(400, 440)">
    <rect width="360" height="230" rx="8" fill="#ffffff"/>
    <text x="20" y="28" font-family="system-ui, sans-serif" font-size="14" font-weight="600" fill="#0f172a">请求分布</text>
  </g>

  <g transform="translate(780, 440)">
    <rect width="390" height="230" rx="8" fill="#ffffff"/>
    <text x="20" y="28" font-family="system-ui, sans-serif" font-size="14" font-weight="600" fill="#0f172a">性能指标</text>
  </g>
</svg>
```
