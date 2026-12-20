---
title: 首页与导航
order: 140
description: 配置首页名称、说明、副标题、搜索和站点导航
type: guide
category: 配置
tags: [首页, 导航, Hero]
aliases: [首页配置, 导航配置]
contributors: [Mueo]
---

# 首页与导航

## 建立首页

在 `content/index.md` 使用 `home` 布局：

```md
---
layout: home
title: 世界档案馆
search: false
archive: false
hero:
  name: 世界档案馆
  text: 所有资料一处查阅
  tagline: 搜索人物、地点与事件
  search:
    placeholder: 搜索人物、地点或关键词…
  actions:
    - text: 开始阅读
      link: /guide/introduction
    - text: 浏览归档
      link: /archive
  note: 由 CoCoWiki 构建
---
```

`search: false` 只让首页不进入搜索结果，不会隐藏首页搜索框。若要关闭站点搜索入口，请设置全局 `search.enabled: false`。

## 文案层级

| 字段 | 默认主题中的用途 |
| --- | --- |
| `name` | 最大号主标题；未设置时使用站点 `title` |
| `text` | 主标题下方的说明，建议保持为一句简短文案 |
| `tagline` | 灰色副标题，可省略 |
| `eyebrow` | 主标题上方的可选小字，通常不必设置 |
| `search.placeholder` | 搜索框提示文字 |
| `actions` | 搜索框下方的文字入口，支持 `theme: brand` 强调字重，默认 `alt` |
| `visual.image` | 首页展示区图片地址，自动应用 `base` |
| `visual.labels` | 图片下方的文字标签数组，也可以单独使用 |
| `note` | 页面底部的小字说明 |

`hero` 与配置中的 `home` 按第一层字段合并；同名字段以当前页面为准。例如在 Frontmatter 中设置 `search`，会替换整个 `home.search` 对象。

## 在站点配置中设置默认值

```ts
home: {
  name: '世界档案馆',
  text: '所有资料一处查阅',
  tagline: '搜索人物、地点与事件',
  search: { placeholder: '搜索整个资料库…' },
  actions: [
    { text: '开始阅读', link: '/guide/introduction' },
    { text: '浏览归档', link: '/archive' }
  ],
  note: '由 CoCoWiki 构建'
}
```

首页入口由 `actions` 的文字与链接组成，按数组顺序显示；每个入口可设置 `theme: 'brand'` 或 `theme: 'alt'`。

可在 `home` 或页面 `hero` 中补充图片与标签：

```ts
visual: {
  image: '/images/wiki-cover.webp',
  labels: ['人物', '地点', '事件']
}
```

图片应放入对应的 `public/` 路径。指定图片后，默认背景动效会自动关闭。

## 首页背景

首页打开时，两架纸飞机沿弧线飞入，底部的蓝色纸页缓慢起伏。移动鼠标可以看到轻微的视差。离开首页或切换到其他标签页时，动画停止。开启系统的“减少动态效果”后，首页显示静态画面。

背景没有单独的配置字段。如需隐藏，可通过 `theme.styles` 加载自定义 CSS：

```css
.cw-home-flow {
  display: none;
}
```

若需要完全不同的首页结构，可使用 `theme.components.Home` 替换首页，见 [[布局与主题]]。

## 普通导航项

```ts
navigation: [
  { text: '首页', link: '/' },
  { text: '使用指南', link: '/guide/introduction' },
  { text: '归档索引', link: '/archive' }
]
```

## 下拉导航

```ts
navigation: [
  {
    text: '开始使用',
    link: '/guide/introduction',
    items: [
      { text: '认识 CoCoWiki', link: '/guide/introduction' },
      { text: '快速开始', link: '/guide/getting-started' },
      { text: '项目目录', link: '/guide/project-structure' }
    ]
  }
]
```

父项的 `link` 与子项地址都不同时，下拉菜单顶部会出现“查看全部”。移动端先打开导航，再点击父项按钮展开子项；按 `Escape` 可关闭导航。

导航项按配置数组顺序显示。文档底部“上一篇 / 下一篇”的阅读顺序由页面 `order` 控制，两者独立。
