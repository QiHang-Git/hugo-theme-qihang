# Changelog

本项目遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。格式参考 Keep a Changelog。

## [v0.2.3] - 2026-12-07

### 修复

- **足迹时间轴主线跨年份断开**：原竖线画在每个条目自身的左边框上，按年份分组后，年份标题与分组之间的空隙没有线穿过，相邻年份节点之间出现断点。改为在外层 `.timeline-wrap` 上画一条连续的 `::before` 主线，从第一个节点贯通到最后一个节点；年份标题缩进与正文对齐，圆点重新对准主线圆心，条目自身边框移除。文字行距与分组间距保持不变。
- **长短页切换时整体左右跳动**：内容不足一屏的页面不出现纵向滚动条，超出一屏的栏目（书签、足迹、文章页）出现约 15px 滚动条，居中版心随之向左侧偏移约 7.5px。`html` 增加 `scrollbar-gutter: stable`，并以 `overflow-y: scroll` 作为旧浏览器兜底；滚动条槽位在所有页面恒定预留，导航与正文左右对齐不再随滚动条显隐变化。

## [v0.2.2] - 2026-12-06

### 新增

- **内置社交平台图标扩充**：在原有 GitHub / X / Twitter / 哔哩哔哩 / 小红书 / 即刻 / YouTube / RSS / Email 基础上，补齐国内与国外共 11 个常用平台的内联 SVG —— 国内：抖音 `douyin`、快手 `kuaishou`、微信 `wechat`、微博 `weibo`；国外：Instagram `instagram`、TikTok `tiktok`、Facebook `facebook`、LinkedIn `linkedin`、Telegram `telegram`、Discord `discord`、Reddit `reddit`。图标仍为纯内联 SVG、零外部依赖；未收录的平台继续回退通用链接图标。
- 抖音在主流品牌图标库中无官方路径，暂以音符轮廓图标兜底；其余品牌图标取标准品牌字形。

### 文档

- README、示例站与个人站配置注释同步更新内置图标清单。

## [v0.2.1] - 2026-12-06

### 修复

- **足迹页标题与内容被压成窄块居中**：`body` 为纵向 flex，`.container` 的左右 auto margin 在弹性容器里会让条目按内容宽度收缩；内容较窄的足迹页因此缩成 384px 居中，与其他栏目 700px 通栏不一致。`.container` 补 `width: 100%` 后正常拉伸，再由 `max-width: 740px` 封顶。

### 优化

- 文章封面按 **16:9 居中裁切**（`object-fit: cover`），竖图或超长图不再把页面撑得过长。
- 相关阅读排序：共享标签数相同的时候，较新的文章优先。
- SEO 补强：文章页输出 `article:author` 元标签；可选 `params.twitter` 输出 `twitter:site`；文章页补 **BreadcrumbList** 面包屑结构化数据（首页 → 随笔栏目 → 当前文章）。

### 变更

- 开源协议由 MIT 更换为 **Apache-2.0**（LICENSE 全文、`theme.toml` license 字段、README 许可段同步）；版权署名为本名「周起航」。
- 仓库占位地址替换为官方 GitHub `QiHang-Git/hugo-theme-qihang`，README 补充 Gitee 镜像 `QiHang_Getee/hugo-theme-qihang`；示例社交账号统一为明显的演示句柄。
- README 顶部补充极简 **English Quick Start**（克隆命令 + 关键配置项），完整手册仍为中文。
- 开源协作配套：新增 [CONTRIBUTING.md](CONTRIBUTING.md)、缺陷 / 功能建议 Issue 模板、PR 模板，README 补协议 / Hugo 版本 / CI 徽章。

## [v0.2.0] - 2026-12-06

内容呈现与工程质量补强。在不放开视觉配置、不引入新依赖的前提下，补齐封面、摘要、相关阅读与 RSS 体验；四组构建（中文 / 英文 / 子路径 / 分页）本地复测通过。

### 新增

- **文章封面图**：front matter `cover` 在文章页顶部渲染可选封面，同时仍作为本篇社交分享图；不写 `cover` 时版面与之前逐像素一致。
- **列表摘要**：随笔列表、首页「最新随笔」、标签归档条目显示一行摘要，优先取 `description`，留空则截取正文纯文本并截断；无摘要时不占位。
- **相关阅读**：文章底部按共享标签数聚合同栏目文章，最多 3 篇并排除自身；没有标签或没有同标签文章时不渲染该区块。
- **RSS 覆写模板**：条目描述改为纯文本截断（不再把整段正文 HTML 泄漏进 feed）；有封面的文章输出 `media:thumbnail`；频道与条目地址走 baseURL，`atom:link` self 指向对应 feed（含栏目 feed）。
- **示例文章 `demo-layout`**：演示封面、正文配图、表格、有序 / 无序列表、引用块与行内代码；配套新增 `static/images/cover-demo.svg`。
- **archetype 字段引导**：`posts.md` 补 `description` / `cover` / `toc` 注释字段，`default.md` 补 `description`。

### 变更

- 标签归档页（taxonomy）的标签云由 `div` 改为 `nav` + `aria-label`，与标签 term 页语义一致；归档标题按语言显示「标签 / Tags」。
- 社交图标中站内相对链接（含 `/index.xml`）不再新开窗口，只有 `http(s)` 外链挂 `target="_blank" rel="noopener"`。
- 正文图片钩子：能解析到的页面包资源补 `width/height`，降低加载跳动（CLS）；static 资源与外链拿不到尺寸，不硬编码，比例交给 CSS。
- CI 收紧为 `permissions: contents: read`；新增封面、摘要、相关阅读、标签语义、RSS 纯文本与缩略图、站内链接行为等断言，并补英文相关文案断言。
- i18n 文案键 32 → 34（新增 `relatedPosts`、`tagsArchive`）。

### 已知限制

- 页面包之外的 static / 外链图片仍无宽高尺寸，长图加载时可能有轻微跳动。
- 相关阅读只按标签重合度排序，未做系列文章聚合或自定义权重。

## [v0.1.1] - 2026-12-06

一次「发布前审计」后的修补版本。六处会直接影响读者的问题已修复，并补上若干 SEO / 无障碍 / 内容渲染细节。全部改动均在实测（Hugo 0.140.2 + 移动视口 CDP 测量）下验证。

### 修复

- **目录 / 锚点跳转被吸顶导航遮挡**：点击目录后标题停在视口顶端 `top = 0`，被 55px 高的吸顶导航盖住。`html` 增加 `scroll-padding-top: 72px`（同时修正 skip-link 落点）；不再对标题叠加 `scroll-margin-top`，避免两处偏移相加留白过大。
- **超长行内代码 / URL 撑宽移动端**：正文里一个长链接就能把布局视口从 375px 撑到 611px（与代码块当初 740px 是同一机制）。正文段落、列表、引用、表格单元与行内代码统一 `overflow-wrap: anywhere`。
- **窄屏导航折行撑破固定高度**：375px 下默认站名就让导航变成两行（61px 塞进 54px 容器）；7 字站名在 320px 下把页面撑到 332px。改为 `min-height` + 站名省略号 + 导航不收缩，320 / 375 / 414 三档实测单行、零溢出。
- **深色模式强调色对比度不足**：`#0066cc` 在深色底上仅 3.19:1（卡片底 2.89:1），低于 WCAG AA 的 4.5:1。新增 `--accent-fg`：深色下按 `color-mix` 提亮（默认色实测约 8.7:1），所有文字型强调色改用它；按钮底色仍用 `--accent`（白字 5.57:1）。
- **英文站日期仍是中文格式**：切到 `languageCode = "en"` 后文章页仍输出「2026 年 11 月 20 日」。日期布局改为走 i18n（`dateFormatLong`），英文站输出 `Nov 20, 2026`。
- **分页页的 canonical 与标题指回第 1 页**：`/posts/page/2/` 的 canonical 曾是 `/posts/`、标题与首页一字不差，等价于让第 2 页及以后不进索引。改为按分页器地址生成 canonical，标题追加「第 N 页」，并给标签归档页补上分页。

### 新增

- **`layouts/robots.txt`**：Hugo 内置 robots 只有 `User-agent: *`，现补 `Allow` 与 `Sitemap:` 行（子路径部署同样正确）。
- **图片渲染钩子**：正文图片默认 `loading="lazy"` + `decoding="async"`，保留 alt 与 title。
- **`figure` / `figcaption` 样式**：原先沿用浏览器默认的 40px 左右外边距，插图与正文错位；现改为 `24px 0` 并对齐版心，图注 13px 次要色居中。
- **切换按钮的无障碍状态**：新增 `aria-pressed` 与「切换到浅色 / 深色模式」动态文案，按钮移出 `<nav>`（导航里只留链接）；补 `mq.addListener` 兼容旧 Safari。
- **`color-scheme`**：深色模式下原生滚动条与控件跟随主题；`theme-color` 增加深色媒体查询变体。
- **复制降级**：`navigator.clipboard` 不可用（http 部署 / 权限拒绝）时退回 `execCommand`；按钮加 `aria-live` 反馈。
- **数据与字段加固**：足迹 `<time>` 补 `datetime`；`og:locale` 规范为 `zh_CN` / `en_US` 等；社交图标 hover 提示改为可读名称（GitHub / 小红书 / 即刻…）；`resource` 短代码过滤 `javascript:` 与 `data:` 协议。
- **CI 断言扩充**：新增 robots Sitemap、`aria-pressed`、标签云语义、英文日期、分页 canonical 五类断言，四组构建（中文 / 英文 / 子路径 / 分页）全部本地模拟通过。

### 变更

- 浅色次要文字 `#6e7781`（4.47:1，小字号略低于 AA）调整为 `#69727c`（4.80:1）。
- `color-mix()` 增加降级：旧浏览器下 `--accent-soft` 退回中性底色，不再整块透明。
- `localStorage` 读写全部包 try/catch，禁用存储的浏览器不再白屏或按钮失灵。
- i18n 文案键 28 → 32（新增 `pageTitleFmt`、`themeToLight`、`themeToDark`、`dateFormatLong`）。
- 预览截图按新的导航与配色重拍。

### 已知限制

- 只测试过 Hugo Extended **0.140.2**；更低版本未验证，`min_version` 已据此声明。
- 只做了中文 / 英文两套界面文案，正文内容需自行翻译。
- 未内置搜索、评论、阅读进度与统计 SDK，按设计通过 `extend_head.html` / `extend_footer.html` 自行接入。
- 构建产物带 SRI，直接双击 `index.html`（`file://`）会被浏览器拦掉样式，预览请用 `hugo server`。
- 不支持 `contain: inline-size` 的旧 Safari（< 16.4）仍可能被超长代码行撑宽。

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
