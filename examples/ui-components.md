# UI 组件 Few-shot 示例

## 示例 1：用户资料卡片

**用户输入**：生成一个用户资料卡片组件 SVG，包含头像、姓名、简介和操作按钮

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 380" role="img"
     aria-label="用户资料卡片" style="max-width: 100%; height: auto;">
  <defs>
    <clipPath id="avatarClip">
      <circle cx="150" cy="80" r="40"/>
    </clipPath>
    <linearGradient id="headerGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#4f46e5"/>
      <stop offset="100%" stop-color="#7c3aed"/>
    </linearGradient>
  </defs>

  <!-- 卡片背景 -->
  <rect width="300" height="380" rx="16" fill="#ffffff" stroke="#e5e7eb" stroke-width="1"/>

  <!-- 顶部渐变区域 -->
  <path d="M0,16 Q0,0 16,0 L284,0 Q300,0 300,16 L300,120 L0,120 Z" fill="url(#headerGrad)"/>

  <!-- 头像圆圈 -->
  <circle cx="150" cy="80" r="42" fill="#ffffff" stroke="#ffffff" stroke-width="4"/>
  <g clip-path="url(#avatarClip)">
    <circle cx="150" cy="80" r="40" fill="#e0e7ff"/>
    <!-- 简化的头像 -->
    <circle cx="150" cy="70" r="15" fill="#6366f1"/>
    <ellipse cx="150" cy="105" rx="25" ry="20" fill="#6366f1"/>
  </g>

  <!-- 用户名 -->
  <text x="150" y="145" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="16" font-weight="700" fill="#111827">张三</text>

  <!-- 职位 -->
  <text x="150" y="165" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="13" fill="#6b7280">高级前端工程师</text>

  <!-- 分割线 -->
  <line x1="24" y1="185" x2="276" y2="185" stroke="#f3f4f6" stroke-width="1"/>

  <!-- 统计信息 -->
  <g font-family="system-ui, sans-serif">
    <text x="75" y="210" text-anchor="middle" font-size="18" font-weight="700" fill="#111827">128</text>
    <text x="75" y="228" text-anchor="middle" font-size="12" fill="#9ca3af">项目</text>

    <text x="150" y="210" text-anchor="middle" font-size="18" font-weight="700" fill="#111827">56</text>
    <text x="150" y="228" text-anchor="middle" font-size="12" fill="#9ca3af">粉丝</text>

    <text x="225" y="210" text-anchor="middle" font-size="18" font-weight="700" fill="#111827">1.2K</text>
    <text x="225" y="228" text-anchor="middle" font-size="12" fill="#9ca3af">点赞</text>
  </g>

  <!-- 描述 -->
  <text x="150" y="260" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="12" fill="#9ca3af">热爱技术，专注前端开发与用户体验</text>

  <!-- 操作按钮 -->
  <rect x="50" y="285" width="200" height="40" rx="20" fill="#4f46e5"/>
  <text x="150" y="310" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="14" font-weight="600" fill="#ffffff">关注</text>

  <!-- 次要按钮 -->
  <rect x="50" y="335" width="200" height="36" rx="18" fill="none" stroke="#d1d5db" stroke-width="1.5"/>
  <text x="150" y="357" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="13" font-weight="500" fill="#6b7280">发消息</text>
</svg>
```

---

## 示例 2：表单登录界面

**用户输入**：生成一个登录表单 SVG，包含账号、密码输入框和登录按钮

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 400" role="img"
     aria-label="登录表单" style="max-width: 100%; height: auto;">
  <!-- 背景 -->
  <rect width="360" height="400" fill="#f9fafb" rx="16"/>

  <!-- 标题 -->
  <text x="180" y="50" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="24" font-weight="700" fill="#111827">欢迎回来</text>
  <text x="180" y="75" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="13" fill="#9ca3af">请登录您的账号</text>

  <!-- 账号输入框 -->
  <text x="40" y="115" font-family="system-ui, sans-serif" font-size="13" font-weight="500" fill="#374151">账号</text>
  <rect x="40" y="125" width="280" height="44" rx="8" fill="#ffffff" stroke="#d1d5db" stroke-width="1.5"/>
  <text x="52" y="152" font-family="system-ui, sans-serif" font-size="14" fill="#9ca3af">请输入邮箱或手机号</text>

  <!-- 密码输入框 -->
  <text x="40" y="195" font-family="system-ui, sans-serif" font-size="13" font-weight="500" fill="#374151">密码</text>
  <rect x="40" y="205" width="280" height="44" rx="8" fill="#ffffff" stroke="#d1d5db" stroke-width="1.5"/>
  <text x="52" y="232" font-family="system-ui, sans-serif" font-size="14" fill="#9ca3af">请输入密码</text>

  <!-- 忘记密码 -->
  <text x="282" y="270" text-anchor="end" font-family="system-ui, sans-serif"
        font-size="12" fill="#4f46e5" text-decoration="underline">忘记密码？</text>

  <!-- 登录按钮 -->
  <rect x="40" y="285" width="280" height="44" rx="22" fill="#4f46e5"/>
  <text x="180" y="312" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="15" font-weight="600" fill="#ffffff">登录</text>

  <!-- 注册入口 -->
  <text x="180" y="355" text-anchor="middle" font-family="system-ui, sans-serif"
        font-size="13" fill="#9ca3af">
    还没有账号？<tspan fill="#4f46e5" text-decoration="underline">立即注册</tspan>
  </text>
</svg>
```

---

## 示例 3：弹窗对话框

**用户输入**：生成一个确认删除的弹窗对话框 SVG

**输出**：
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 280" role="img"
     aria-label="删除确认弹窗" style="max-width: 100%; height: auto;">
  <!-- 遮罩 -->
  <rect width="400" height="280" fill="#111827" fill-opacity="0.5"/>

  <!-- 对话框 -->
  <g transform="translate(30, 40)">
    <rect width="340" height="200" rx="16" fill="#ffffff"/>

    <!-- 警告图标 -->
    <circle cx="170" cy="30" r="20" fill="#fef2f2"/>
    <text x="170" y="37" text-anchor="middle" font-family="system-ui, sans-serif"
          font-size="22" fill="#ef4444" font-weight="bold">!</text>

    <!-- 标题 -->
    <text x="170" y="80" text-anchor="middle" font-family="system-ui, sans-serif"
          font-size="16" font-weight="700" fill="#111827">确认删除</text>

    <!-- 描述 -->
    <text x="170" y="105" text-anchor="middle" font-family="system-ui, sans-serif"
          font-size="13" fill="#6b7280">此操作不可撤销，确定要删除吗？</text>
    <text x="170" y="125" text-anchor="middle" font-family="system-ui, sans-serif"
          font-size="13" fill="#6b7280">所有数据将被永久移除。</text>

    <!-- 按钮 -->
    <rect x="40" y="150" width="120" height="36" rx="8" fill="none" stroke="#d1d5db" stroke-width="1.5"/>
    <text x="100" y="173" text-anchor="middle" font-family="system-ui, sans-serif"
          font-size="14" font-weight="500" fill="#374151">取消</text>

    <rect x="180" y="150" width="120" height="36" rx="8" fill="#ef4444"/>
    <text x="240" y="173" text-anchor="middle" font-family="system-ui, sans-serif"
          font-size="14" font-weight="600" fill="#ffffff">确认删除</text>
  </g>
</svg>
```
