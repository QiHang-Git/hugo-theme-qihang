---
title: "你好，QiHang：把博客装进一间数字客厅"
date: 2026-11-20T10:00:00+08:00
draft: false
tags: ["建站", "Hugo"]
toc: true
---

搬过很多次线上"家"之后，我决定回到最朴素的形态：一个静态站点，四个栏目，没有评论区，没有弹窗，也没有追踪脚本。这篇随笔既是主题的功能演示，也是一份使用说明书。

## 为什么是四个栏目

随笔放长文，足迹放时间轴，书签放收藏，堆栈放好物。它们分别回答四个问题：**我在想什么、我去过哪里、我在用什么、我推荐什么。**

> 博客不必是广场，它可以只是一间客厅：来的人不多，但坐下就能聊。

## 代码高亮演示

主题使用 Hugo 内置的 Chroma 高亮，配色随浅色 / 深色主题自动切换，无需任何 JS 库：

```toml
# exampleSite/hugo.toml 中唯一开放的视觉配置
[params]
  accentColor = "#0066cc"   # 主强调色
  defaultTheme = "auto"     # auto / light / dark
```

```typescript
// 一段 TypeScript，向客厅里的访客问好
function greet(visitor: string): string {
  const hour = new Date().getHours();
  const mood = hour < 12 ? "早上好" : "晚上好";
  return `${mood}，${visitor}，欢迎来客厅坐坐。`;
}
console.log(greet("朋友"));
```

## 资源下载卡片演示

在正文任意位置插入 `resource` 短代码，即可渲染一张克制的资源获取卡片：

{{< resource name="示例资源包" desc="演示用文案：写清包里有什么、适合谁、授权协议" size="120MB" platform="网盘" url="https://example.com/demo-pack" >}}

写法如下（复制到你的 Markdown 里即可）：

```text
{{</* resource name="资源名称" desc="一句话说明" size="120MB" platform="网盘" url="https://..." */>}}
```

只填 `name` 和 `url` 也可以，其余字段全部可选：

{{< resource name="QiHang 主题源码" platform="GitHub" url="https://github.com/QiHang-Git/hugo-theme-qihang" >}}

## 目录与导航

本文的目录大纲由 Hugo 自动生成（收录 h2 / h3），在文章头部设置 `toc = false` 可关闭。页面底部还有"更早一篇 / 更新一篇"导航，方便顺着时间线读完整个客厅。

祝你在自己的客厅里，写得开心。