# Changelog

本项目遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。格式参考 Keep a Changelog。

## [v0.1.0] - 2026-12-06

首个可公开发布版本。纯原生 Hugo 模板 + 现代 CSS，零 npm / 零 CDN / 零第三方 SDK。

### 新增

- **四大栏目**：随笔 `/posts/`（年份归档 + 标签筛选 + TOC + 阅读时长 + 上下篇）、足迹 `/footprints/`（YAML 纵向时间轴）、书签 `/bookmarks/`（分类卡片网格 + 首页精选同步）、堆栈 `/stack/`（好物清单 + 获取资源按钮）。
- **`resource` 短代码**：正文内一行插入资源获取卡片。
- **中英双语界面**：`i18n/zh-cn.toml` + `i18n/en.toml`，全部 UI 文案走 `T` 函数，改 `languageCode` 即整站切换。
- **SEO 与社交分享**：Open Graph、Twitter Card、`application/ld+json`（首页 `WebSite` / 文章 `BlogPosting`）、canonical、RSS、`robots.txt`、`sitemap.xml`。
- **404 页面**、**自定义 favicon**（`params.favicon`）、**默认分享图**（`params.ogImage`）。
- **无障碍**：Skip to content、`aria-current="page"`、全站 `:focus-visible` 高对比焦点环、`prefers-reduced-motion` 支持。
- **代码块一键复制**：原生 `navigator.clipboard`，无外部依赖，文案随语言切换。
- **随笔分页**：Hugo 原生分页器，默认每页 20 篇（`[pagination] pagerSize`）。
- **GitHub Actions CI**：三组构建校验 —— 默认中文站、GitHub Pages 子路径 baseURL、英文界面，并断言关键产物与标记。

### 修复

- **子路径部署**：`relURL` / `absURL` 遇到前导斜杠的路径会丢失 `baseURL` 中的子目录（如 `/仓库名/`）。现对 favicon、分享图、头像、菜单与数据里的站内链接统一做「去前导斜杠再 relURL」归一化。
- **页脚署名死链**：原先在模板中硬编码仓库地址，使用者站点的页脚会指向不存在的仓库。改为读取 `params.themeRepo`，未配置时渲染为纯文本。
- **手机端布局视口被撑宽**：超长代码行的最小宽度会把布局视口撑到 740px，导致 640px 断点失效、正文右侧被裁。给代码块加 `contain: inline-size`，长行改为代码块内部横向滚动。
- **深色模式代码块滚动条**：原先为刺眼亮白条，改为跟随主题的细滚动条。
- **页脚贴底**：`body` 纵向 flex + `min-height: 100vh`，替换原先的 `calc(100vh - 220px)` 估算写法。
- **上下篇方向**：`← 更早一篇` 绑定 `.PrevInSection`，`较新一篇 →` 绑定 `.NextInSection`（Hugo 中后者指向更新的文章）。
- **短代码图标路径**：立方体 SVG 的 arc 参数缺负号导致图形破碎，改为不依赖 arc 参数的路径。
- **复制按钮文案双重转义**：`T | jsonify` 会产出 `"\"复制\""`，改为通过 `data-*` 属性传值。

### 已知限制

- 只测试过 Hugo Extended **0.140.2**；更低版本未验证，`min_version` 已据此声明。
- 只做了中文 / 英文两套界面文案，正文内容需自行翻译。
- 未内置搜索、评论、阅读进度与统计 SDK，按设计通过 `extend_head.html` / `extend_footer.html` 自行接入。
