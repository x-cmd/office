---
title: 模板能力全景
template: deck
theme: black
transition: fade
cover:
  title: 模板能力全景
  subtitle: 一份 markdown 能做的事，一页一页摊开给你看
  author: x-cmd
  date: 2026-11-25
  tag: reveal.js as a service
  qr: https://github.com/x-cmd/ppt
  background: aurora-blue
  photo: /ppt/assets/img/hero.svg
---

<!-- .slide: data-layout="statement" -->

**能住进仓库，能住进 issue，能住进 URL。**

--

<!-- .slide: data-layout="fact" data-title="0" -->

# 0

次安装。一个链接，就是一场演讲。

---

<!-- .slide: data-layout="two-col" -->

# 它是什么

- 一份 **markdown** 就是一份 deck：标题、段落、列表、表格、代码，原样写
- 一个 **链接** 就是一场演讲：浏览器打开就讲，不装任何东西
- 服务端只出**壳**；幻灯片在**你的浏览器**里渲染(reveal.js)

```text
/ppt?url=<markdown 链接>
```

---

<!-- .slide: data-layout="section" data-background-gradient="aurora-blue" -->

# 一 · 源

三种住法，一个入口。

--

<!-- .slide: data-layout="two-col" -->

# 三种源，一个入口

- **仓库文件** —— 整个 markdown 就是 deck
- **issue / PR / release** —— 扫正文与评论里的 `x-cmd/ppt` 围栏块
- **URL 直传** —— `?content=` 一段原文，应急两页

```text
/ppt?url=<markdown 链接>
/ppt?content=<URL 编码的 markdown>
```

--

<!-- .slide: data-layout="quote" -->

> 内容住在仓库里，链接只是它的门。

---

<!-- .slide: data-layout="section" data-background-gradient="aurora-violet" -->

# 二 · 结构

横向是系列，纵向是页。

--

<!-- .slide: data-layout="two-col" -->

# 两个维度

`---` 横向分页(换主题)，`--` 纵向分页(同一主题的第二页)。

所以一份 deck 天然长这样：

- **系列首屏**：钩子 + 一句摘要(`section` 版式)
- **系列详情**：该系列的每一页(`--` 接在后面)

```text
---            ← 新系列
# 钩子
--
## 详情一
--
## 详情二
```

--

<!-- .slide: data-layout="fact" data-title="2×" -->

# 2×

两个维度，两种讲法：横向换章，纵向推进。

---

<!-- .slide: data-layout="section" data-background-gradient="aurora-ocean" -->

# 三 · 图

数据图与结构图，都是内联矢量。

--

<!-- .slide: data-layout="two-col" -->

# 数据图：围栏里写参数

- **图型**：pie / bar / hbar / line / area / radar / sankey / gauge …
- **结构图**：seq / arch2 / erd / lifecycle / kanban / gitgraph …

渲染成原生 SVG —— 放大不糊，还能点进 explore 改参数。

```draw
type=bar&labels=一月,二月,三月&values=12,19,14&w=340&h=340
```

--

<!-- .slide: data-layout="two-col" -->

# 结构图：同一套语法

`draw/seq` 走自己的端点，参数一样是查询串：

```draw/seq
n=u;fe;浏览器&n=api;be;API&e=u;api;GET /draw
```

---

<!-- .slide: data-layout="section" data-background-gradient="aurora-ember" -->

# 四 · 排版

代码、表格、清单、引用，都是原生的。

--

<!-- .slide: data-layout="two-col" -->

# 代码逐行聚焦

围栏信息串写步进：

- `[1|3-5]` —— 第 1 行起编号，聚焦 3–5 行
- 高亮插件负责着色，reveal 原生的行号表负责排版

```js [1|2-3]
const deck = await fetch(markdown);
render(deck);
```

--

<!-- .slide: data-layout="two-col" -->

# 表格也是版式

| 参数 | 作用 |
|---|---|
| `url` | markdown 链接 |
| `slide` | 渲染第几页 |
| `theme` | 主题 |
| `mode` | 封面图的四种样式 |

---

<!-- .slide: data-layout="section" data-background-gradient="aurora-forest" -->

# 五 · 外观

封面、章节、宫格、整页底图 —— 每一页都能有自己的样子。

--

<!-- .slide: data-layout="two-col" -->

# 封面图与讲台同源

封面图不是截图，是**同一套排版引擎**另画一遍：配色走 `palette:` 机制，
几何装饰与页面外框走同一份数值 —— 所以 issue 里嵌的那张图，和点开之后
看到的那一页，是同一副样子。

| | 讲台 | 封面图 |
|---|---|---|
| 渲染 | 浏览器里的 reveal.js | 服务端排版成 SVG |
| 配色 | `--r-*` 变量 | 同一批变量 |
| 尺寸 | 跟随窗口 | 960×700(可 `?w=` `?h=`) |

--

<!-- .slide: data-layout="two-col" -->

# 封面图有四种样式

同一份 deck，四种海报：信息卡 / 章节大纲 / 思维导图 / 关键页网格。

```text
cover.svg?mode=info|chapters|mindmap|pages
```

---

<!-- .slide: data-layout="image" data-background-image="/ppt/assets/img/looks.svg" -->

# 八套 look

一行 `look:` 换掉全部长相：配色、字体、装饰、页型。

---

<!-- .slide: data-layout="end" data-title="Q&A" -->

# 把 markdown 变成一场演讲

```draw
type=qr&d=https://github.com/x-cmd/ppt&fg=%230a0a12&bg=%23ffffff&w=240&h=240
```
