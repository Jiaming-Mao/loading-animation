# 冲击波与同心圆点阵动画文档

## 概述

本页面实现了 4 个叠加的动画效果：
1. **冲击波动画**：一个模糊光晕从画布底部向上穿越到顶部

2. **同心圆点阵动画**：白色点阵以同心圆环形式从中心向外扩散

3. **边缘颜色旋转动画**：30px 厚度的彩色底层，360 度颜色渐变（青色→蓝色→粉紫色），与光带同步旋转

4. **边缘光源动画**：30px 厚度的柔和光源层，与光带同步旋转，内侧边缘平滑渐变

   4 个动画独立循环运行，叠加在同一画布上产生视觉层次感。

---

## 动画效果

### 1. 冲击波动画

| 属性 | 值 |
|------|-----|
| 总时长 | 11003ms |
| 循环 | 无限循环 |
| 缓动 | linear |
| 基础透明度 | 30% |

**时间轴**：

```
0ms ─────────────── 5001ms ──── 5801ms ──── 6802ms ─────────────── 10803ms ── 11003ms
│                      │           │           │                      │          │
│    等待 (底部)        │  800ms    │  1000ms   │     等待 (底部)       │  200ms   │
│                      │  向上移动  │  淡出     │                      │  淡入    │
└──────────────────────┴───────────┴───────────┴──────────────────────┴──────────┘
```

**状态说明**：
- **初始位置**：画布底部外侧 50px（元素顶部在视口底部下方 50px）
- **结束位置**：画布顶部外侧 50px（元素底部在视口顶部上方 50px）
- **基础透明度**：30%（可见状态下的最大透明度）
- **移动动画**：800ms，从底部移动到顶部
- **淡出动画**：1000ms，opacity 从 0.3 到 0
- **淡入动画**：200ms，opacity 从 0 到 0.3

### 2. 同心圆点阵动画

| 属性 | 值 |
|------|-----|
| 总时长 | 5600ms |
| 循环 | 无限循环 |
| 缓动 | linear |

**时间轴**：

```
0ms ────────── 1200ms ──────────────────────────── 5200ms ──── 5600ms
│                 │                                   │           │
│    State 1      │           State 2 → 3             │  Dissolve │
│    96px → 784px │           784px → 3774px          │   淡出    │
└─────────────────┴───────────────────────────────────┴───────────┘
```

**三个状态的参数**：

| 状态 | 外径 | 环形厚度 | 内径 | 透明度 |
|------|------|----------|------|--------|
| State 1 | 96px | 13.4px | 69.2px | 0% |
| State 2 | 784px | 109px | 566px | 50% |
| State 3 | 3774px | 524.5px | 2725px | 50% |

### 3. 边缘旋转光带动画

| 属性 | 值 |
|------|-----|
| 总时长 | 4000ms |
| 循环 | 无限循环 |
| 缓动 | linear |
| 光带宽度 | 3px |
| 圆角 | 仅右上角 16px |

**时间轴**：

```
0ms ────── 1000ms ────── 2000ms ────── 3000ms ────── 4000ms
│            │            │            │            │
│  右上+左下  │  右边+左边  │  右下+左上  │  上边+下边  │  回到初始
│  对角最亮   │  中心最亮   │  对角最亮   │  中心最亮   │
└────────────┴────────────┴────────────┴────────────┘
     90°旋转      90°旋转      90°旋转      90°旋转
```

**光带参数**：
- **位置**：紧贴 viewport 边缘
- **宽度**：3px
- **颜色**：白色 (#FFFFFF)
- **渐变范围**：最亮到透明 30 度（每个亮点 60 度可见区域）
- **圆角**：四个角为直角，仅右上角 16px 圆角

### 4. 边缘光源动画

| 属性 | 值 |
|------|-----|
| 总时长 | 4000ms |
| 循环 | 无限循环 |
| 缓动 | linear |
| 光源厚度 | 30px |
| 最大亮度 | 70% 白色 |

**光源参数**：
- **位置**：紧贴 viewport 边缘，与光带同步
- **厚度**：30px，从外边缘向内全程渐变（无硬边缘）
- **颜色**：白色，最亮处 70% 透明度
- **渐变范围**：与光带相同，30 度角度范围
- **内侧边缘**：30px 平滑渐变到透明
- **模糊效果**：8px blur 滤镜柔化边缘

### 5. 边缘颜色旋转动画

| 属性 | 值 |
|------|-----|
| 总时长 | 4000ms |
| 循环 | 无限循环 |
| 缓动 | linear |
| 厚度 | 30px |
| 透明度 | 50% |

**颜色参数**：
- **位置**：紧贴 viewport 边缘，与光带同步
- **厚度**：30px，从外边缘向内全程渐变
- **颜色**：360 度 conic-gradient 循环
  - #48E4FF（青色）
  - rgba(65, 176, 255, 0.67)（半透明蓝色）
  - #F75BFF（粉紫色）
  - rgba(65, 176, 255, 0.50)（半透明蓝色）
- **透明度**：整体 50%
- **模糊效果**：8px blur 滤镜柔化边缘

---

## 实现细节

### 文件结构

```
动效探索尝试/
├── shockwave.html      # 主页面
└── asset/
    └── 冲击波.svg       # 冲击波光晕素材
```

### HTML 结构

```html
<body>
  <!-- 点阵同心圆层（底层） -->
  <div class="dot-matrix-container">
    <div class="dot-matrix"></div>
  </div>
  
  <!-- 冲击波层 -->
  <img class="shockwave" src="asset/冲击波.svg" alt="冲击波">
  
  <!-- 边缘旋转光带层（顶层） -->
  <div class="edge-glow-container">
    <div class="edge-color-rotate"></div>  <!-- 30px 彩色底层 -->
    <div class="edge-glow-source"></div>   <!-- 30px 白色光源层 -->
    <div class="edge-glow"></div>           <!-- 3px 白色光带层 -->
  </div>
</body>
```

### CSS 实现

#### 画布设置

```css
body {
  width: 100vw;
  height: 100vh;
  background: #F8F9FB;
  overflow: hidden;
  position: relative;
}
```

#### 冲击波动画实现

**定位方式**：使用 `top` + `transform` 组合
- 水平居中：`left: 50%` + `translateX(-50%)`
- 垂直定位：`top` 属性控制

**关键帧动画**：
```css
@keyframes shockwave-animation {
  0%, 45.45% {
    top: calc(100% + 50px);
    transform: translateX(-50%);
    opacity: 0.3;  /* 基础透明度 30% */
  }
  52.72% {
    top: 0;
    transform: translateX(-50%) translateY(calc(-100% - 50px));
    opacity: 0.3;
  }
  61.81% {
    top: 0;
    transform: translateX(-50%) translateY(calc(-100% - 50px));
    opacity: 0;
  }
  /* ... 后续关键帧 */
}
```

#### 点阵实现

**点阵图案**：使用 SVG Data URI 创建可重复的圆角矩形
```css
background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='9' height='9'%3E%3Crect x='3' y='3' width='3' height='3' rx='1' ry='1' fill='white'/%3E%3C/svg%3E");
background-repeat: repeat;
background-size: 9px 9px;  /* 3px 点 + 6px 间距 */
```

**点阵参数**：
- 尺寸：3px × 3px
- 圆角：1px
- 间距：6px（横纵）
- 颜色：白色 (#FFFFFF)

#### 同心圆环形 Mask 实现

**核心技术**：CSS `mask-image` + `radial-gradient`

**渐变结构**（百分比基于 mask-size）：
```css
mask-image: radial-gradient(
  circle at center,
  /* 内部空洞 (0% - 20%) */
  transparent 0%,
  transparent 20%,
  
  /* 内边缘模糊过渡 (20% - 36%) */
  rgba(255,255,255,0.02) 22%,
  rgba(255,255,255,0.05) 24%,
  rgba(255,255,255,0.1) 26%,
  rgba(255,255,255,0.2) 28%,
  rgba(255,255,255,0.35) 30%,
  rgba(255,255,255,0.55) 32%,
  rgba(255,255,255,0.75) 34%,
  rgba(255,255,255,0.9) 35%,
  white 36%,
  
  /* 可见区域 (36% - 42%) */
  white 42%,
  
  /* 外边缘模糊过渡 (42% - 50%) */
  rgba(255,255,255,0.9) 43%,
  rgba(255,255,255,0.75) 44%,
  rgba(255,255,255,0.55) 45%,
  rgba(255,255,255,0.35) 46%,
  rgba(255,255,255,0.2) 47%,
  rgba(255,255,255,0.1) 48%,
  rgba(255,255,255,0.05) 49%,
  rgba(255,255,255,0.02) 49.5%,
  transparent 50%
);
```

**动画实现**：通过 `mask-size` 属性动画控制环形大小
```css
@keyframes ring-expand {
  0% { mask-size: 96px 96px; opacity: 0; }        /* State 1: 透明 */
  21.43% { mask-size: 784px 784px; opacity: 0.5; } /* State 2: 50% */
  92.86% { mask-size: 3774px 3774px; opacity: 0.5; } /* State 3: 50% */
  99.99% { mask-size: 3774px 3774px; opacity: 0; }
  100% { mask-size: 96px 96px; opacity: 0; }
}
```

#### 边缘旋转光带实现

**核心技术**：`conic-gradient` + `mask-composite` + 伪元素旋转

**双层结构**：
- `.edge-glow-container`：外层容器，设置圆角和 overflow:hidden
- `.edge-glow`：边框遮罩层，使用 mask 只显示 3px 边框
- `.edge-glow::before`：旋转的渐变层

**边框遮罩**（只显示 3px 边框区域）：
```css
.edge-glow {
  -webkit-mask: 
    linear-gradient(#fff 0 0) content-box, 
    linear-gradient(#fff 0 0);
  mask: 
    linear-gradient(#fff 0 0) content-box, 
    linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  padding: 3px;
  border-radius: 0 16px 0 0;
}
```

**旋转渐变**（两个对角同时亮，30 度渐变范围）：
```css
.edge-glow::before {
  background: conic-gradient(
    from 45deg at 50% 50%,
    /* 右上角亮点 (0-30deg 渐变消失) */
    white 0deg,
    rgba(255,255,255,0.7) 10deg,
    rgba(255,255,255,0.3) 20deg,
    transparent 30deg,
    /* 暗区 */
    transparent 150deg,
    /* 左下角亮点 (150-210deg) */
    rgba(255,255,255,0.3) 160deg,
    rgba(255,255,255,0.7) 170deg,
    white 180deg,
    rgba(255,255,255,0.7) 190deg,
    rgba(255,255,255,0.3) 200deg,
    transparent 210deg,
    /* 暗区 */
    transparent 330deg,
    /* 回到右上角 */
    rgba(255,255,255,0.3) 340deg,
    rgba(255,255,255,0.7) 350deg,
    white 360deg
  );
  animation: edge-rotate 4000ms linear infinite;
}

@keyframes edge-rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
```

#### 边缘光源层实现

**核心技术**：四边渐变遮罩 + `conic-gradient` + blur 滤镜

**四边渐变遮罩**（30px 全程渐变，无硬边缘）：
```css
.edge-glow-source {
  border-radius: 0 16px 0 0;
  
  /* 四边渐变遮罩：从边缘开始 30px 全程渐变 */
  -webkit-mask-image:
    linear-gradient(to bottom, white 0px, transparent 30px),
    linear-gradient(to top, white 0px, transparent 30px),
    linear-gradient(to right, white 0px, transparent 30px),
    linear-gradient(to left, white 0px, transparent 30px);
  mask-image:
    linear-gradient(to bottom, white 0px, transparent 30px),
    linear-gradient(to top, white 0px, transparent 30px),
    linear-gradient(to right, white 0px, transparent 30px),
    linear-gradient(to left, white 0px, transparent 30px);
  -webkit-mask-composite: source-over;
  mask-composite: add;
  
  /* 柔化光源边缘 */
  filter: blur(8px);
}
```

**旋转渐变**（70% 最大亮度，平滑过渡）：
```css
.edge-glow-source::before {
  background: conic-gradient(
    from 45deg at 50% 50%,
    /* 右上角光源 (0-30deg 平滑渐变消失) */
    rgba(255,255,255,0.7) 0deg,
    rgba(255,255,255,0.65) 3deg,
    rgba(255,255,255,0.58) 6deg,
    /* ... 更多 color-stops 实现平滑过渡 ... */
    transparent 30deg,
    /* 暗区 + 左下角光源 + 暗区 + 回到右上角 */
  );
  animation: edge-rotate 4000ms linear infinite;
}
```

#### 边缘颜色旋转层实现

**核心技术**：四边渐变遮罩 + 360 度 `conic-gradient` + blur 滤镜

**四边渐变遮罩**（与光源层相同）：
```css
.edge-color-rotate {
  border-radius: 0 16px 0 0;
  
  /* 四边渐变遮罩：30px 全程渐变 */
  -webkit-mask-image:
    linear-gradient(to bottom, white 0px, transparent 30px),
    linear-gradient(to top, white 0px, transparent 30px),
    linear-gradient(to right, white 0px, transparent 30px),
    linear-gradient(to left, white 0px, transparent 30px);
  -webkit-mask-composite: source-over;
  mask-composite: add;
  
  filter: blur(8px);
  opacity: 0.5;
}
```

**360 度颜色渐变**（闭合循环，无硬边缘）：
```css
.edge-color-rotate::before {
  background: conic-gradient(
    from 180deg at 50% 50%,
    #48E4FF 0deg,
    #48E4FF 45.44deg,
    rgba(65, 176, 255, 0.67) 167.32deg,
    #F75BFF 223.39deg,
    rgba(65, 176, 255, 0.50) 287.08deg,
    #48E4FF 360deg  /* 闭合回到起始颜色 */
  );
  animation: edge-rotate 4000ms linear infinite;
}
```

---

## 技术要点

### 1. 点阵不随 Mask 缩放

**问题**：如果使用 `transform: scale()` 缩放整个元素，点阵也会被放大。

**解决方案**：
- 点阵层固定覆盖整个画布，尺寸不变
- 只通过 `mask-size` 改变遮罩大小
- 渐变使用百分比定义，随 mask-size 等比例缩放

### 2. 平滑的模糊边缘

**问题**：CSS 渐变的 color-stop 之间是线性插值，难以模拟高斯模糊效果。

**解决方案**：
- 使用大量 color-stops（约 20 个）
- 透明度值模拟高斯衰减曲线
- 内外边缘分别设置独立的过渡区域

### 3. 正圆形状

**关键**：使用 `circle at center` 而非默认的 `ellipse`
```css
radial-gradient(circle at center, ...)
```

### 4. 浏览器兼容性

所有 mask 相关属性需要同时设置标准属性和 `-webkit-` 前缀：
```css
-webkit-mask-image: radial-gradient(...);
mask-image: radial-gradient(...);

-webkit-mask-size: 96px 96px;
mask-size: 96px 96px;
```

### 5. 边框遮罩与旋转分离

**问题**：如果直接在带 mask 的元素上使用 `transform: rotate()`，mask 也会随之旋转，导致边框不再对齐 viewport 边缘。

**解决方案**：
- 外层元素 `.edge-glow` 保持固定，只负责边框遮罩
- 使用伪元素 `::before` 放置旋转的渐变
- 伪元素扩大至 200% 尺寸，确保旋转时完全覆盖父元素

### 6. conic-gradient 实现对角发光

**原理**：`conic-gradient` 创建以中心点为原点的角度渐变，通过设置 `from 45deg` 使渐变从右上角开始，两个对角（0° 和 180°）设置为最亮，形成对称发光效果。

### 7. 四边渐变遮罩实现柔和内边缘

**问题**：使用 `mask-composite: exclude` 创建的边框遮罩会产生硬边缘，即使添加 blur 滤镜也无法完全柔化。

**解决方案**：
- 使用四个 `linear-gradient` 分别控制上下左右四边
- 每边从边缘开始就直接渐变（`white 0px, transparent 30px`）
- 使用 `mask-composite: add` 组合四边遮罩
- 配合 `filter: blur(8px)` 进一步柔化

```css
mask-image:
  linear-gradient(to bottom, white 0px, transparent 30px),  /* 上边 */
  linear-gradient(to top, white 0px, transparent 30px),     /* 下边 */
  linear-gradient(to right, white 0px, transparent 30px),   /* 左边 */
  linear-gradient(to left, white 0px, transparent 30px);    /* 右边 */
mask-composite: add;
```

### 8. conic-gradient 闭合循环

**问题**：conic-gradient 如果首尾颜色不同，会在 0°/360° 处产生硬边缘。

**解决方案**：
- 在 0deg 和 360deg 处使用相同颜色
- 确保渐变循环闭合

```css
background: conic-gradient(
  from 180deg at 50% 50%,
  #48E4FF 0deg,       /* 起始颜色 */
  /* ... 中间颜色 ... */
  #48E4FF 360deg      /* 闭合回到起始颜色 */
);
```

---

## 参数调整指南

### 修改点阵样式

编辑 SVG Data URI 中的参数：
- `width='9' height='9'`：单元格大小（点 + 间距）
- `x='3' y='3'`：点在单元格中的位置
- `width='3' height='3'`：点的尺寸
- `rx='1' ry='1'`：圆角半径
- `fill='white'`：点的颜色

### 修改环形厚度

调整渐变中的百分比值：
- 内边缘位置：`36%`（可见区域开始）
- 外边缘位置：`42%`（可见区域结束）
- 差值决定环形厚度占比

### 修改动画速度

调整 keyframes 中的百分比和 `animation-duration`：
- 冲击波：`11003ms`
- 同心圆：`5600ms`
- 边缘光带：`4000ms`（每 1000ms 旋转 90°）

### 修改边缘光带

**光带宽度**：修改 `.edge-glow` 的 `padding` 值
```css
padding: 3px;  /* 当前 3px，可调整 */
```

**渐变范围**：调整 `conic-gradient` 中的角度值
- 当前每个亮点占 60°（30° 渐变 × 2 方向）
- 增大角度值会让光带更长，减小则更短

**旋转速度**：修改 `animation-duration`
```css
animation: edge-rotate 4000ms linear infinite;  /* 4000ms = 每秒 90° */
```

**圆角**：修改 `.edge-glow` 和 `.edge-glow-container` 的 `border-radius`
```css
border-radius: 0 16px 0 0;  /* 仅右上角 16px */
```

### 修改边缘光源

**光源厚度**：修改四边渐变遮罩的渐变距离
```css
/* 当前 30px，可调整为其他值 */
linear-gradient(to bottom, white 0px, transparent 30px)
```

**光源亮度**：修改 `conic-gradient` 中的最大透明度
```css
rgba(255,255,255,0.7) 0deg  /* 当前 70%，可调整 */
```

**模糊程度**：修改 `filter` 的 blur 值
```css
filter: blur(8px);  /* 当前 8px，增大更柔和 */
```

### 修改边缘颜色旋转

**颜色值**：修改 `conic-gradient` 中的颜色
```css
background: conic-gradient(
  from 180deg at 50% 50%,
  #48E4FF 0deg,      /* 青色 */
  #48E4FF 45.44deg,
  rgba(65, 176, 255, 0.67) 167.32deg,  /* 半透明蓝色 */
  #F75BFF 223.39deg,  /* 粉紫色 */
  rgba(65, 176, 255, 0.50) 287.08deg,
  #48E4FF 360deg     /* 闭合 */
);
```

**整体透明度**：修改 `opacity` 值
```css
opacity: 0.5;  /* 当前 50%，可调整 */
```

**厚度**：与光源层相同，修改四边渐变遮罩的渐变距离

---

## 文件依赖

| 文件 | 说明 |
|------|------|
| `shockwave.html` | 主页面，包含所有 CSS 和 HTML |
| `asset/冲击波.svg` | 冲击波光晕素材（2106 × 1083，白色渐变模糊椭圆） |
