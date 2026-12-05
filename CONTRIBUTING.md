# 贡献指南

感谢你愿意为 QiHang 主题提 Issue 或 PR。这套主题刻意保持轻量：**纯原生 Hugo 模板 + 现代 CSS，零 npm、零 CDN、零第三方 SDK**，贡献时请延续这一点。

## 本地开发环境

- [Hugo Extended](https://gohugo.io/installation/) **≥ v0.140.2**（普通版 Hugo 不行，资源管线需要 extended）
- 任意终端；不需要 Node.js、不需要任何前端构建链

```bash
git clone https://github.com/QiHang-Git/hugo-theme-qihang.git
cd hugo-theme-qihang/exampleSite
hugo server --themesDir ../..
# 打开 http://localhost:1313
```

## 提 Issue

报告缺陷或提需求时，请尽量给出：

- **复现步骤**：从哪一步开始、点了什么、期望看到什么、实际看到什么
- **环境信息**：Hugo 版本（`hugo version`）、浏览器与版本、操作系统
- **截图或录屏**：视觉问题最好附上；能提供最小复现仓库就更快
- 主题版本 / tag，或 commit 哈希

## 提 Pull Request

1. 从 `main` 切一个特性分支，命名如 `fix/footer-link`、`feat/dark-contrast`；
2. 本地确认四组构建都通过（CI 也会跑）：
   - 默认中文站：`hugo --gc --minify --themesDir ../..`
   - 英文界面：`languageCode = "en"` + `defaultContentLanguage = "en"` + `hasCJKLanguage = false`
   - 子路径部署：`--baseURL "https://example.org/demo/"`
   - 分页：`[pagination] pagerSize = 1`
3. 改动用户可见的行为时，同步更新 `README.md` 与 `CHANGELOG.md`；界面文案必须走 `i18n/*.toml`，不要在模板里硬编码中文或英文；
4. 样式只在 `assets/css/main.css` 的 `:root` 变量层开放配置，其余阅读比例固化在 CSS 里，不要顺手把排版参数做成配置项。

## 设计边界（不要在 PR 里突破）

以下能力是**刻意不做**的，相关 PR 不会被合并；需要的话请用站点侧的 `extend_head.html` / `extend_footer.html` 钩子自行接入：

- 站内搜索、评论系统、阅读进度条、粘性侧栏目录
- 统计 / 评论 / 广告等第三方 SDK
- WebFont、npm 构建链、正文多语种路由

## 许可证

提交即表示你同意你的代码在 **Apache-2.0** 协议下发布（见 [LICENSE](LICENSE)）。
