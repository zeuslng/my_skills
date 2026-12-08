---
name: dashboard-ui-craft
description: >-
  Use this skill when designing, building, refactoring, or auditing Dashboard UIs,
  analytics pages, admin overview screens, KPI cards, or data visualization layouts
  in any frontend project. Enforces a disciplined 4-rule, 4-component methodology
  (unified spacing scale, typography separation with tabular numerals, grayscale-first
  color hierarchy with single accent, and shared alignment edges) to eliminate visual
  clutter and misalignment.
---

# Dashboard UI Craft（四个组件，四条规则）

Use this methodology whenever building or polishing a Dashboard / data overview page so that individually good cards and charts assemble into a crisp, cohesive interface.

---

## 一、四条核心设计规则（Design Rules）

### 规则 1：统一间距刻度（Unified Spacing Scale）
- **只允许使用固定间距刻度**：`4px`、`8px`、`12px`、`16px`、`24px`、`32px`。
- 禁止随意填写非刻度值（如 `10px`、`14px`、`18px`、`22px`）。
- 推荐层级映射：
  - 紧凑元素内间距：`4px` / `8px`
  - 控件与列表项内边距：`12px`
  - 卡片内边距 / 模块内分组：`16px` / `24px`
  - 卡片网格间距（KPI 行、图表区）：`24px`
  - 页面级留白 / 大区块分隔：`24px` / `32px`

### 规则 2：两种字体，各司其职（Typography Separation）
- **文字与标签**：使用清晰的无衬线字体（如 `Noto Sans SC`, `Inter`, `system-ui, sans-serif`）。
- **所有数字（KPI、金额、百分比、坐标轴、明细表）**：必须使用**等宽数字**，确保纵向对齐且数据刷新时不抖动：
  ```css
  .metric-num {
    font-variant-numeric: tabular-nums;
    font-feature-settings: "tnum" 1;
  }
  ```
- 列表与构成拆解中的金额、占比数值统一**右对齐**。

### 规则 3：灰阶为主，一色强调（Grayscale First, Single Accent）
- **8 级灰阶建立层次**：用中性灰阶区分页面画布、卡片背景、细边框、虚线网格、次要标签、正文与主标题，避免靠高饱和色块强行分区。
- **仅使用 1 个品牌强调色**（如主蓝色）：只用于当前激活项、核心数据系列或主操作按钮。
- **绿 / 红严格仅用于表示涨跌（Delta）**：禁止在趋势图或卡片装饰中滥用红绿或五颜六色的彩虹配色。

### 规则 4：共用对齐边（Shared Alignment Edges）
- 跨组件、跨区域的元素必须落在同一条隐形网格对齐线上：
  - 顶部工具栏所有控件保持统一高度（`40px`），左右边缘与下方卡片网格严格齐平。
  - 图表卡片头部采用**「主数值靠左、切换控件靠右、纵向中心对齐」**（`display: flex; align-items: center; justify-content: space-between;`）。
  - 卡片标题、KPI 主数值、图表纵轴与底部洞察共享左侧基准线。

---

## 二、四个标准组件蓝图（Core Components）

按以下 4 个标准化组件搭建仪表盘骨架，再按业务填充数据：

### 组件 1：侧边栏（Sidebar）
- 导航项固定高度：`40px`
- 图标固定尺寸：`20px`
- 水平内边距与图标-文字间距：`12px`（遵循 `12 - 20 - 12` 节奏）
- 激活态使用低干扰灰阶底色或单一品牌强调色点缀。

### 组件 2：指标卡片（KPI Card —「一卡四变体」）
- 所有 KPI 卡片复用**同一套外框壳体**（相同圆角、边框、`16px`/`24px` 内边距、左侧标题 + 主数值 + 涨跌标签）。
- 在卡片右侧预留一个固定尺寸的**插槽（Slot）**，按指标性质切换 4 种视觉变体，不破坏整行卡片等高对齐：
  1. **迷你折线图**：适合连续趋势型指标（如总收入）
  2. **迷你柱形图**：适合分时段计数型指标（如订单数/活跃数）
  3. **头像堆叠**：适合用户/团队规模型指标
  4. **环形进度条**：适合比率/转化率型指标（如 `3.9%`）
- 多张 KPI 卡片横向等宽排列，统一间隔 `24px`。

### 组件 3：趋势图卡片（Trend Chart Card）
- **头部布局**：左侧展示标题与汇总主数值，右侧放置筛选/时间切换控件，垂直居中对齐。
- **绘图区**：使用**浅色虚线网格**（仅保留水平辅助线，去除多余边框与重色网格）。
- **多系列配色**：对比两条曲线时，一条用深灰/黑色（如老客户/基线），另一条用品牌强调色（如新客户/当期）。

### 组件 4：构成拆解卡片（Breakdown Card）
- **顶部**：标题与总计数值。
- **可视化条**：单条水平堆叠进度条，直观展示各分类占比。
- **明细列表**：每类一行，按 `色标 / 类别名 / 金额 / 占比` 排列；金额与占比使用等宽数字且**右对齐**。
- **底部洞察**：**只保留一条精炼的业务洞察文案**，避免堆砌说明文字。

---

## 三、推荐 CSS Design Tokens 模板

在新项目中可直接落地的最小 Token 集合（可按需映射到 Tailwind / CSS-in-JS）：

```css
:root {
  /* 1. Spacing Scale (4 / 8 / 12 / 16 / 24 / 32) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;

  /* 2. Control & Layout Heights */
  --control-height: 40px;
  --icon-size: 20px;

  /* 3. Typography */
  --font-sans: "Noto Sans SC", "Inter", -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;

  /* 4. 8-Step Grayscale + Single Accent + Delta */
  --gray-50: #f9fafb;   /* 页面画布 */
  --gray-100: #f3f4f6;  /* 悬停/浅底 */
  --gray-200: #e5e7eb;  /* 卡片边框/虚线网格 */
  --gray-300: #d1d5db;  /* 分割线 */
  --gray-400: #9ca3af;  /* 坐标轴/辅助图标 */
  --gray-500: #6b7280;  /* 次要说明 */
  --gray-700: #374151;  /* 正文/标签 */
  --gray-900: #111827;  /* 主标题/主数值/基线曲线 */

  --color-accent: #2563eb;    /* 唯一品牌强调色 */
  --color-positive: #16a34a;  /* 仅用于上涨 */
  --color-negative: #dc2626;  /* 仅用于下跌 */
}
```

---

## 四、整页拼装与四步复查清单（Mandatory Audit）

页面开发或重构完成后，必须沿着以下 4 条规则逐项核查后再交付：

1. **间距复查**：检查所有 `padding`、`margin`、`gap` 是否全部落在 `4 / 8 / 12 / 16 / 24 / 32 px` 刻度内，KPI 卡片间距是否统一为 `24px`。
2. **字体复查**：确认文字与数字分工清晰；所有数字均已启用 `tabular-nums`；明细表/构成卡片中的数字均已右对齐。
3. **配色复查**：确认页面以灰阶为主、仅存在 1 个品牌强调色、红/绿色仅用于涨跌标签，无多余彩色干扰。
4. **对齐边复查**：确认侧边栏、顶部 `40px` 控件栏、KPI 卡片行、趋势图头部与构成拆解卡片共享清晰的左右及垂直对齐基准线。
