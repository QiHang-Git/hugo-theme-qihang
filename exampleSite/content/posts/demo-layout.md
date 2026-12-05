---
title: "排版演示：封面、图片、表格与列表"
date: 2026-11-28T09:00:00+08:00
draft: false
tags: ["Hugo", "演示"]
description: "一篇要素齐全的示例文章：封面图、正文配图、表格、列表、引用与行内代码的排版效果。"
cover: "/images/cover-demo.svg"
toc: true
---

这篇随笔用来展示主题在常见正文元素下的排版：封面图、配图、表格、有序/无序列表、引用块与行内代码。你可以整篇删掉，或留作自己写文章时的对照样例。

![客厅示意图](/images/cover-demo.svg "一张渐变封面配图")

## 一张对照表

正文表格会自动撑满版心，表头带浅底色，深浅色模式下都可读：

| 元素 | 用途 | 可选配置 |
| --- | --- | --- |
| 封面图 | 文章顶部大图 | front matter `cover` |
| 摘要 | 列表页一行描述 | front matter `description` |
| 目录 | 长文大纲 | `toc: false` 关闭 |
| 标签 | 归类与相关阅读 | `tags` 数组 |

## 一组列表

- 无序列表用于罗列要点，行距跟随正文 1.8；
- 行内代码用 `monospace` 字体加浅底框；
- 标签共享越多，文章底部的「相关阅读」越容易出现。

1. 先写 front matter 的标题与日期；
2. 再决定要不要封面与摘要；
3. 正文按二级、三级标题组织，目录会自动收录。

> 排版的目标不是花哨，而是让读者长时间阅读也不累。

## 行内代码与换行

长链接或长代码会在任意位置断行，不会把移动端页面撑宽，例如：`https://example.com/very-long-path/that-should-wrap-without-breaking-the-layout-on-small-screens`。

祝你排版顺利。
