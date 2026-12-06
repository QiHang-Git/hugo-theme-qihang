# QiHang 起航 · 操作指南

[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Hugo](https://img.shields.io/badge/Hugo-%E2%89%A50.140.2-orange.svg)](https://gohugo.io/installation/)
[![Build](https://github.com/QiHang-Git/hugo-theme-qihang/actions/workflows/ci.yml/badge.svg)](https://github.com/QiHang-Git/hugo-theme-qihang/actions/workflows/ci.yml)

> 一套极简主义中文 Hugo 独立主题：「有生活温度的创作者数字客厅」。
> **随笔 · 足迹 · 书签 · 堆栈**，一个首页 + 四个栏目。纯原生 Hugo 模板 + 现代 CSS，零 npm、零 CDN、零第三方 SDK。

本文是**操作手册**：从装环境到发布上线，每一步都能直接照抄执行。想看设计取舍与技术细节，见文末「设计边界」。

### English Quick Start

> Minimal setup for overseas users; the full Chinese guide follows below.

```bash
# Hugo Extended ≥ 0.140.2 is required
git clone https://github.com/QiHang-Git/hugo-theme-qihang.git
cd hugo-theme-qihang/exampleSite
hugo server --themesDir ../..
# open http://localhost:1313
```

Key settings in `hugo.toml`:

- `title` / `params.heroTitle` / `params.heroSubtitle` / `params.description` — identity and SEO
- `params.avatar` / `params.ogImage` — avatar and default share image (1200×630)
- `params.accentColor` / `params.defaultTheme` — the only two visual knobs
- Change `languageCode` and `defaultContentLanguage` together to switch the UI language
- Posts go in `content/posts/`; bookmarks / footprints / stack are YAML files in `data/`

License: **Apache-2.0**.

![QiHang 首页](images/preview-home.png)

---

## 0. 开始之前

| 你会需要 | 说明 |
| --- | --- |
| Hugo Extended | **v0.140.2 及以上**（本文全部命令在本版本实测通过）。普通版 Hugo 不行，构建资源管线需要 extended |
| 一个终端 | Windows PowerShell / macOS Terminal / Linux Shell 均可 |
| 一个域名 | 可选。本地先跑起来完全不需要 |

验证环境：

```bash
hugo version
# 输出里必须包含 extended，例如：
# hugo v0.140.2-...-extended windows/amd64
```

`extended` 缺失就重装：<https://gohugo.io/installation/>

---

## 1. 第 1 步 · 拿到主题

三种方式，选一种。

**方式 A：直接 clone（推荐，方便以后 `git pull` 更新）**

```bash
git clone https://github.com/QiHang-Git/hugo-theme-qihang.git
cd hugo-theme-qihang/exampleSite
hugo server --themesDir ../..
# 打开 http://localhost:1313
```

> 国内网络可用 Gitee 镜像：`git clone https://gitee.com/QiHang_Getee/hugo-theme-qihang.git`。
> Fork 到自己的仓库后，把 remote 地址换成你自己的，并先做第 8 步的「替换检查」。

**方式 B：下载 zip**（拿到 `hugo-theme-qihang.zip` 后解压到任意目录），后续命令同上。

**方式 C：作为子模块装进已有站点**

```bash
cd 你的站点目录
git submodule add https://github.com/QiHang-Git/hugo-theme-qihang.git themes/hugo-theme-qihang
# 然后把 exampleSite 里的 hugo.toml / data / content / static 拷过来当起点
```

---

## 2. 第 2 步 · 改配置

全部配置只有一个文件：**`exampleSite/hugo.toml`**（用在你自己的站点时，就是站点根目录的 `hugo.toml`）。

按顺序改这四组，改完刷新即可看到效果。

### 2.1 站点基础

```toml
baseURL = "https://example.com/"   # 部署域名，见第 7 步（写错会导致资源 404）
title   = "QiHang 示例站"           # 站点名：浏览器标题 + 左上角导航
languageCode = "zh-cn"             # <html lang>
defaultContentLanguage = "zh-cn"   # 决定读取 i18n/zh-cn.toml 还是 i18n/en.toml
```

`languageCode` 与 `defaultContentLanguage` **必须同时改**，否则会出现「页面语言是英文、界面文案还是中文」。

### 2.2 你的身份（首页名片区）

```toml
[params]
  avatar       = "/images/avatar.svg"  # 头像：文件放 static/ 下，也可以填外链
  heroTitle    = "Your Name"           # 名片上的名字
  heroSubtitle = "一句话介绍你自己"      # 名片下的一句话
  description  = "站点描述"             # 同时用于 SEO description 与 og:description
```

头像不想要就删掉这一行（不会留空框）。

### 2.3 视觉与页脚

```toml
[params]
  accentColor     = "#0066cc"   # 唯一开放的颜色配置：链接、按钮、时间轴节点
  defaultTheme    = "auto"      # auto 跟随系统 / light 浅色 / dark 深色
  favicon         = "/favicon.svg"
  ogImage         = "/images/og-default.png"  # 社交分享默认图，建议 1200×630
  copyright       = ""          # 留空自动生成「© 年份 + heroTitle」
  icp             = ""          # 备案号，留空不渲染
  showThemeCredit = true        # 页脚是否显示 Theme QiHang
  themeRepo       = "https://github.com/QiHang-Git/hugo-theme-qihang"  # 留空则署名变纯文本，不会产生死链
  twitter         = "@your-handle" # 可选：X/Twitter 账号，填了才输出 twitter:site 元标签
```

**字号、版心（740px）、间距、圆角固化在 CSS 里，不提供配置项** —— 这是刻意的，改配置不该把排版改坏。真要改，去 `assets/css/main.css` 顶部的 `:root` 变量。

### 2.4 社交矩阵

```toml
[[params.social]]
  name = "github"          # 内置图标：github / x / twitter / bilibili / xiaohongshu / jike /
  url  = "https://github.com/你的名字"   # youtube / rss / email / instagram / tiktok / facebook /
                            # linkedin / telegram / discord / reddit / douyin / kuaishou / wechat / weibo
```

删掉不需要的整段即可；没收录的平台名会自动回退成通用链接图标。

---

## 3. 第 3 步 · 本地预览

### 标准写法（推荐）

```bash
cd exampleSite          # 或你站点根目录
hugo server --themesDir ../..
```

浏览器打开 `http://localhost:1313`，改文件会自动重建 + 热刷新。

### 不想 `cd` 进子目录（比如你停在 `C:\`）

```bash
hugo server --source "C:\path\to\hugo-theme-qihang\exampleSite" --themesDir "C:\path\to\hugo-theme-qihang\.."
```

`--themesDir` 要指向**包含主题目录 `hugo-theme-qihang/` 的那一层**。

### 常用参数

| 需求 | 命令 |
| --- | --- |
| 换端口 | `--port 1314` |
| 自动打开浏览器 | `--openBrowser` |
| 把草稿也显示出来（`draft: true`） | `--buildDrafts` |
| 显示未来日期的文章 | `--buildFuture` |
| 只构建不预览（产物在 `public/`） | `hugo --gc --minify` |

### 出错了看这里

| 报错 | 原因 | 解决 |
| --- | --- | --- |
| `Unable to locate config file` | 工作目录不对，当前目录没有 `hugo.toml` | 进到 `exampleSite`，或加 `--source` 指向它 |
| `Error: module "hugo-theme-qihang" not found` | `--themesDir` 指错层，或目录名与 `theme =` 不一致 | 确认 `--themesDir` 的下一级就是 `hugo-theme-qihang/` |
| 页面能开但样式/图片全 404 | `baseURL` 少了子路径（GitHub Pages 项目站常见） | 见第 7 步 |
| `command not found: hugo` | 没装或没进 PATH | 重装并确认 `hugo version` 可用 |
| 双击 `public/index.html` 没样式 | 产物带 SRI，`file://` 下浏览器会拒绝加载带完整性校验的样式 | 用 `hugo server` 预览，别直接开本地 HTML |

---

## 4. 第 4 步 · 写第一篇随笔

文件放 `content/posts/你的文章.md`。

```markdown
---
title: "文章标题"
date: 2026-12-06T10:00:00+08:00
draft: false
tags: ["随笔", "Hugo"]
toc: true
---

正文从这里开始……
```

| front matter | 作用 | 默认 |
| --- | --- | --- |
| `title` / `date` | 标题、时间（列表归档与上下篇排序都靠它） | 必填 |
| `draft` | `true` 时本地需 `--buildDrafts` 才可见，正式构建会跳过 | `false` |
| `tags` | 数组，生成标签页与筛选；**共享标签还会驱动文章底部的「相关阅读」** | 无 |
| `description` | 一行摘要：列表页条目与 RSS 优先取它；留空则自动截取正文 | 无 |
| `cover` | 文章页顶部封面图，同时作为本篇社交分享图，覆盖 `params.ogImage`；按 16:9 居中裁切，建议放横图 | 无（不写则不渲染封面） |
| `images` | 不写 `cover` 时的备选分享图（取第一个） | 无 |
| `toc` | `false` 关闭文首目录 | 开启 |

> 相关阅读：文章底部按共享标签数聚合，标签数相同时较新的文章排前面，最多 3 篇并排除自身；没有标签或没有同标签文章时，该区块不出现。

### 正文里能用的三样东西

**1. 代码块**（Hugo 内置 Chroma，配色随深浅色自动切换，右上角自动挂「复制」按钮）：

````markdown
​```typescript
const hello = "world";
```
````

**2. 资源获取卡片**（网盘、官网、素材包都适合）：

​```markdown
{{< resource name="资源名称" desc="一句话说明" size="120MB" platform="网盘" url="https://..." >}}
```

除 `name` 外都可选；`url` 留空就只展示信息不显示按钮。

**3. 引用块 / 提示**：直接用原生 Markdown `>` 即可，会渲染成左侧强调竖线的样式。

---

## 5. 第 5 步 · 维护三个数据栏目

这三个栏目**不用写 Markdown**，只改 `data/*.yaml`；改完刷新即生效。

### 5.1 足迹 `data/footprints.yaml`（时间轴）

```yaml
- year: 2026                # 数字，用于分组；新年份自动排在前面
  date: "2026-10-03"        # 建议加引号，避免被解析成日期对象
  place: "北京"              # 渲染成时间轴上的地点标签
  title: "一场线下分享会"
  note: "一两句记录，可省略"
  link: "/posts/hello-qihang/"   # 可选：站内文章或外部相册，填了标题可点击
```

### 5.2 书签 `data/bookmarks.yaml`（分类卡片）

```yaml
- category: "开发宝藏"        # 分类名，决定分组标题
  name: "Hugo 官方文档"
  desc: "一句话推荐语"
  url: "https://gohugo.io/documentation/"
  tag: "网站"                # 可选角标
  featured: true             # 可选：true 时同步到首页「私藏精选」
```

首页「私藏精选」区**只在存在 `featured: true` 时出现**；一条都没有就整块隐藏，不会留空。

### 5.3 堆栈 `data/stack.yaml`（好物清单）

```yaml
- category: "开发工具"
  name: "VS Code"
  desc: "一句使用心得"
  url: "https://code.visualstudio.com/"          # 可选：填了名称可点击
  download_url: "https://code.visualstudio.com/Download"  # 可选：填了多一个「获取资源」按钮
```

分组顺序**跟随 YAML 里首次出现的顺序**，想调整顺序就调整条目位置。

> 三个 YAML 顶部都有「⚠️ 演示数据」提示，第 8 步会把它们整份删掉换成你自己的。

---

## 6. 第 6 步 · 换语言 / 加语言

### 切到英文

```toml
languageCode = "en"
defaultContentLanguage = "en"
hasCJKLanguage = false   # 英文站务必关闭，否则按字计阅读时长会算错
```

界面文案会整体变英文（导航、分页、404、复制按钮、阅读时长…），**正文仍是中文，需要你自己翻译**。

### 加第三种语言

复制 `i18n/en.toml` 为 `i18n/ja.toml`，把右侧引号里的英文换成日文，然后把 `languageCode` 设成 `ja`。

**不用改任何模板** —— 所有 UI 文案都走 `{{ T "key" }}`，模板里没有硬编码中文。想查全部 key，打开 `i18n/zh-cn.toml`（34 个）。

---

## 7. 第 7 步 · 部署

### 7.1 先把 `baseURL` 写对（最容易踩的坑）

| 部署形态 | baseURL 写法 |
| --- | --- |
| 自己的域名 / 根目录 | `https://你的域名/` |
| GitHub Pages 用户站（`用户名.github.io`） | `https://用户名.github.io/` |
| GitHub Pages **项目站**（`用户名.github.io/仓库名`） | `https://用户名.github.io/仓库名/` |

主题内部对站内路径做了归一化，**根路径与子路径两种形态都实测通过**；但 `baseURL` 少写 `仓库名/` 这一段，全站 CSS、favicon、图片都会 404。

### 7.2 GitHub Pages

1. 把仓库推到 GitHub；
2. **Settings → Pages → Source** 选 `GitHub Actions`（或 `Deploy from a branch` 选 `gh-pages`）；
3. 若是用 Actions，再加一个部署 workflow（仓库自带的 `.github/workflows/ci.yml` 只做构建校验，**不负责发布**），或直接用官方 Hugo starter workflow；
4. 等待 Pages 给出访问地址，回头把 `baseURL` 改成该地址再推一次。

### 7.3 其他平台

全是静态文件，`hugo --gc --minify` 之后把 `public/` 整目录丢给任意静态托管即可（Cloudflare Pages / Vercel / Netlify / 对象存储 + CDN 都行）。

建议的构建命令与环境：

```bash
# 工作目录：exampleSite（若主题放在站点根外的目录，需再加 --themesDir ../..）
# 构建命令
hugo --gc --minify --themesDir ../..

# 官方镜像环境变量
HUGO_VERSION=0.140.2
HUGO_EXTENDED=true
```

用在你自己的站点（主题已放进 `themes/hugo-theme-qihang`）时，构建命令就是不带 `--themesDir` 的 `hugo --gc --minify`。

---

## 8. 第 8 步 · 发布前检查清单

发布前逐条勾掉，顺序别乱。

- [ ] **核对仓库与社交链接**：官方仓库地址已写入 `theme.toml`、`hugo.toml` 的 `themeRepo` 与示例文章源码卡片；如果你 Fork 后二次发布，把这些地址换成你自己的。`hugo.toml` 里 X / B 站 / 小红书 / 即刻 / YouTube / 邮箱仍是演示占位账号，换成你自己的，或把对应整段删掉。Fork 后批量替换用户名：

```powershell
Get-ChildItem -Recurse -Include *.toml,*.md,*.html | ForEach-Object {
  (Get-Content $_.FullName -Raw -Encoding utf8) -replace 'QiHang-Git','你的用户名' |
    Set-Content $_.FullName -Encoding utf8 -NoNewline
}
```

- [ ] **删掉演示数据**：`data/footprints.yaml`、`bookmarks.yaml`、`stack.yaml` 三个文件整份换成自己的（或直接删空，栏目页会显示空列表）；`content/posts/` 里两篇示例文章删掉，写自己的。
- [ ] **改身份**：`title`、`heroTitle`、`heroSubtitle`、`description`、`copyright`、头像。
- [ ] **核对 `baseURL`**（第 7.1 步）。
- [ ] **本地跑一次完整构建**：`hugo --gc --minify`，确认 `EXIT=0` 且 `public/404.html`、`robots.txt`、`sitemap.xml` 都在。
- [ ] **打 tag**：`git tag -a v0.1.0 -m "..." && git push origin --tags`。
- [ ] **加仓库 topic**：GitHub 仓库的 Topics 里加 `hugo-theme`，才会被 themes.gohugo.io 收录。

---

## 9. 常见报错速查

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 首页没有「私藏精选」 | `bookmarks.yaml` 里没有 `featured: true` | 给一两条加上 |
| 随笔列表没有分页 | 文章数 ≤ `pagerSize`，或 Hugo 版本过低 | 检查 `[pagination] pagerSize`，并确认 Hugo ≥ 0.128 |
| 代码块没有配色 | `noClasses` 被改成 `true` | 保持 `[markup.highlight] noClasses = false` |
| 阅读时长/字数明显不对 | 中文站把 `hasCJKLanguage` 关了 | 中文站设 `true`，纯英文站设 `false` |
| 页脚「Theme QiHang」点不动 | `params.themeRepo` 为空（这是设计行为） | 填上仓库地址 |
| 分享卡片没有图 | `params.ogImage` 为空且文章没写 `cover` | 配一张 1200×630 的图 |
| 界面文案切英文没生效 | 只改了 `languageCode` | 同时改 `defaultContentLanguage` |
| 404 页面样式正常但链接全指回首页根 | `baseURL` 少了子路径 | 见第 7.1 步 |
| Windows 下 `hugo` 不认识 | 没加入 PATH | 重装或手动把安装目录加进用户 PATH |

---

## 10. 设计边界（这是什么、不是什么）

**是**：一个能长期住的个人站骨架 —— 四个栏目、深浅色、双语界面、SEO 与无障碍基础设施齐全、构建几百毫秒。

**不是**：一个功能全家桶。以下都**刻意没做**，需要请自建：

搜索、评论、阅读进度条、粘性侧栏 TOC、统计 SDK、正文多语种路由。

**扩展方式**：在自己的站点（不是主题目录）下建同名文件即可覆盖空钩子：

- `layouts/partials/extend_head.html` → 插入 `</head>` 前（统计、自定义 meta）
- `layouts/partials/extend_footer.html` → 插入 `</body>` 前（评论脚本）

主题本身不硬编码任何第三方服务。

### 目录速览

```text
hugo-theme-qihang/
├── theme.toml                 # 主题元信息（name / min_version / tags）
├── i18n/                      # 界面文案 zh-cn.toml / en.toml（34 个 key，含日期格式）
├── assets/css/main.css        # 全部样式：变量、深浅色、四栏目、短代码
├── layouts/                   # 模板（首页 / 404 / 四栏目 / partials / 短代码）
├── images/                    # README 预览图
├── .github/                   # CI 工作流 + Issue / PR 模板
├── CONTRIBUTING.md            # 贡献指南
└── exampleSite/               # 可直接运行的演示站
```

---

## License

[Apache-2.0](LICENSE) © 2026 周起航。欢迎 Fork、二次开发与 PR；按协议要求保留版权与许可声明即可，页脚署名不是义务，但留着会让作者很开心。

贡献方式见 [CONTRIBUTING.md](CONTRIBUTING.md)；版本记录见 [CHANGELOG.md](CHANGELOG.md)。
