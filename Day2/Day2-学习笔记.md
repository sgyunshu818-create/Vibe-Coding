# Day 2 学习笔记 — HTML & CSS 基础实战

**日期：** 2026 年 5 月 23 日
**学习方式：** Vibe Coding（一边做项目一边学）

---

## 一、今天做了什么

在 Day 1 创建的个人主页基础上，新增和增强了以下功能：

1. 新增"今日练习"卡片模块
2. 新增"我的项目"模块，包含两个项目卡片
3. 使用 CSS Grid 实现项目卡片的双列布局
4. 实现手机端自适应（两列变一列）
5. 给卡片和按钮增加 hover 悬停效果
6. 给"今日练习"卡片添加左边框做视觉区分
7. 把邮箱改成可点击的 mailto 链接

---

## 二、HTML 新概念

### 2.1 一个元素可以有多个 class

```html
<section class="card card-practice">
```

用空格隔开，`card` 提供基础样式（白底、圆角），`card-practice` 额外叠加左边框样式。这是 CSS 复用的核心思想：**基础样式共享，特殊样式单独叠加**。

### 2.2 `<div>` 的用途

```html
<div class="project-list">
    <div class="project-item">...</div>
    <div class="project-item">...</div>
</div>
```

`<div>` 是最通用的容器标签，本身没有任何外观。这里套了两层：
- **外层** `project-list`：负责"几个项目怎么排列"（Grid 布局）
- **内层** `project-item`：负责"每个项目长什么样"（背景色、圆角）

这叫"职责分离"——布局和外观互不影响，修改起来更清晰。

### 2.3 `mailto:` 链接

```html
<a href="mailto:sgyunshu818@gmail.com">sgyunshu818@gmail.com</a>
```

`mailto:` 是一个协议（类似 `https://`），告诉浏览器"打开默认邮箱客户端，收件人填这个地址"。用户点击后可以直接发邮件，不用手动复制邮箱地址。

---

## 三、CSS 新概念

### 3.1 `transition` — 动画引擎

```css
transition: 0.2s ease;
```

| 参数 | 含义 |
|------|------|
| `0.2s` | 动画持续 0.2 秒 |
| `ease` | 缓动曲线——开始快、中间慢、结束快，看起来自然 |

**重要：** `transition` 只是"让变化变平滑的引擎"，必须配合 `:hover` 里的变化属性（如 `transform`、`box-shadow`）一起使用才有意义。光有引擎没有车，跑不起来。

### 3.2 `:hover` — 鼠标悬停触发

```css
.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 18px 40px rgba(80, 50, 120, 0.14);
}

.button:hover {
    background: #6d28d9;
    transform: scale(1.05);
}
```

| 选择器 | 含义 |
|--------|------|
| `.card:hover` | 当鼠标指向 class 为 card 的元素时 |
| `.button:hover` | 当鼠标指向 class 为 button 的元素时 |

### 3.3 `transform` — 变形

| 值 | 效果 | 适用场景 |
|----|------|---------|
| `translateY(-4px)` | 向上移动 4 像素 | 卡片上浮，表示"被选中" |
| `scale(1.05)` | 放大到 105% | 按钮放大，暗示"可以点击" |

### 3.4 CSS Grid — 网格布局

```css
.project-list {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
}
```

| 属性 | 含义 | 日常比喻 |
|------|------|---------|
| `display: grid` | 激活网格布局 | 把容器变成"表格" |
| `grid-template-columns: repeat(2, 1fr)` | 分成 2 列，每列等宽 | "均匀分成 2 格" |
| `1fr` | 1 份比例（fraction） | 1fr 1fr = 各占 50% |
| `gap: 16px` | 格子之间的间距 | 项目卡片之间的空隙 |

### 3.5 `@media` — 响应式设计（手机端适配）

```css
@media (max-width: 600px) {
    .project-list {
        grid-template-columns: 1fr;
    }
}
```

| 部分 | 含义 |
|------|------|
| `@media` | "媒体查询"——检测屏幕条件 |
| `(max-width: 600px)` | "当屏幕宽度 ≤ 600 像素时"（一般是手机） |
| `grid-template-columns: 1fr` | 覆盖为 1 列，占满整行 |

**核心理念：** 同一份 CSS，不同屏幕宽度自动切换不同规则。不需要写两套代码。

### 3.6 `box-shadow` — 阴影

```css
box-shadow: 0 18px 40px rgba(80, 50, 120, 0.14);
```

| 参数顺序 | 值 | 含义 |
|----------|-----|------|
| 第 1 个 | `0` | 水平偏移（0 = 不偏移） |
| 第 2 个 | `18px` | 垂直偏移（正值 = 向下） |
| 第 3 个 | `40px` | 模糊半径（越大越模糊） |
| 第 4 个 | `rgba(80,50,120, 0.14)` | 颜色 + 透明度 |

hover 时阴影变大变深 → 卡片看起来"浮得更高了"。

### 3.7 `border-left` — 单边边框

```css
.card-practice {
    border-left: 5px solid #7c3aed;
}
```

| 部分 | 含义 |
|------|------|
| `border-left` | 只在左边画边框 |
| `5px` | 粗细 |
| `solid` | 实线 |
| `#7c3aed` | 紫色，和按钮颜色统一 |

比 `border`（四边全加）更有设计感，像书签一样标记出重要卡片。

---

## 四、核心概念总结

### 4.1 class vs id

| | class（类） | id（标识） |
|--------|-----------|----------|
| 写法 | `class="card"` | `id="goals"` |
| CSS 选择器 | `.card` | `#goals` |
| 能否复用 | 多个元素共用 | 一个页面只能出现一次 |
| 用途 | 通用样式、可复用的模块 | 唯一元素、跳转锚点 |

例子：页面里 6 个卡片都用 `class="card"` 没问题；但 `id="goals"` 只能在"今日目标"那个卡片上用一次。

### 4.2 布局思维

```
section（外层卡片容器）
  └─ h2（标题）
  └─ div.project-list（负责排列方式 → Grid）
       ├─ div.project-item（负责卡片外观）
       └─ div.project-item（负责卡片外观）
```

每层只做一件事：外层管结构，内层管样式。这是写 CSS 最重要的思维习惯。

---

## 五、今天遇到的坑

| 问题 | 原因 | 解决 |
|------|------|------|
| 在 `.hero` 里加了 `transition` 但没有悬浮效果 | `transition` 只是"动画引擎"，没有 `:hover` 规则就不会触发 | 补充 `.hero:hover { ... }` |
| 给按钮加 hover 前，鼠标放上去啥反应都没有 | 没有 `:hover` 规则 | 添加 `.button:hover` 改变背景色和缩放 |

**教训：`transition` + `:hover` 必须配合使用，缺一不可。**

---

## 六、明天计划

- [ ] 学习 JavaScript 基础
- [ ] 给页面添加交互功能（如点击切换主题）
- [ ] 继续丰富项目模块

---

*本笔记由 Codex（Claude Code）协助整理*
