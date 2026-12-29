# Jie Wen · 个人学术主页

一个可直接部署到 **GitHub Pages** 的纯静态学术主页。零构建、零依赖、零后端：上传即可访问。

- 设计：冷白蓝底 + 宝蓝强调色的现代卡片式排版，悬浮胶囊导航、无衬线大标题、圆角面板与轻阴影；桌面 / 手机自适应，支持打印（浏览器「打印 → 存为 PDF」即得一份排版过的简历）。
- 技术：单个 `index.html`（内联 CSS/JS，原生 JavaScript），字体为本地自托管 `woff2`，不依赖任何外部 CDN；`assets/cv.pdf` 为可下载的简历原件。
- 内容：79 篇论文（按年份分组、每年从 01 重新编号，标题带 DOI 链接，每条目可一键生成并复制 BibTeX，可按期刊/会议、关键词、年份筛选）、专著、11 个项目、15 门课程、学术服务。页面不含任何说明性 / 宣传性文案，只有标题、数字与列表；第一屏之后依次为 Education & Appointments（教育与任职）、Research（研究关键词与代表性成果）、Publications、Grants、Teaching、Academic Service。
- 中英双语：右上角「中文 / EN」一键切换，英文为默认；选择会记在浏览器本地，下次访问保持上次语言。论文条目、期刊名、方法术语保持英文原文（书目信息不翻译）。
- 分享卡片：`assets/og.jpg`（1200 × 630）用于微信 / 飞书 / X 等平台抓取链接预览图。

---

## 目录结构

```
.
├── index.html          # 整站（唯一页面，含样式与脚本）
├── assets/
│   ├── cv.pdf          # 顶部「CV ↓」与页脚下载的简历，替换此文件即可更新
│   ├── portrait.jpg    # 首屏 Profile 卡头像（96 × 120 裁切）
│   ├── og.jpg          # 社交平台分享预览图（1200 × 630）
│   └── fonts/          # 自托管字体（Newsreader、Inter，均为 SIL OFL 授权）
├── .nojekyll           # 告诉 GitHub Pages 不要走 Jekyll 处理
└── README.md
```

---

## 一、部署到 GitHub Pages（推荐：独立仓库）

独立仓库不会动到你现有的 `wenjie015.github.io` 主页，访问地址形如 `https://wenjie015.github.io/homepage/`。

1. GitHub 右上角 **New repository**，仓库名填 `homepage`（或 `cv`、`academic`），可见性选 **Public**，不要勾选初始化 README。
2. 在本目录下执行（把 `<你的用户名>` 换成实际用户名）：

   ```bash
   git init
   git add .
   git commit -m "Personal academic homepage"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/homepage.git
   git push -u origin main
   ```

   不想用命令行：在仓库页面 **Add file → Upload files**，把 `index.html`、`assets/`、`.nojekyll` 一起拖进去即可。
3. 仓库 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，目录选 **/ (root)**
   - 点 **Save**
4. 等 1–2 分钟，页面顶部出现 `Your site is live at https://<用户名>.github.io/homepage/`，即部署完成。之后每次 `git push` 会自动重新发布。

### 如果要做成用户主页 `wenjie015.github.io`

仓库名必须是 `<用户名>.github.io`，访问地址就是 `https://wenjie015.github.io/`。**注意：这会替换你当前已有的主页**。若原主页另有内容，先把旧仓库备份或改用上面的独立仓库方案；确认要替换时，把本目录内容推到该仓库的 `main` 分支，Pages 分支选 `main` / `root` 即可。

### 绑定自定义域名（可选）

1. 在仓库根目录新建 `CNAME` 文件，内容只写域名，例如 `wenjie.example.com`。
2. 在域名服务商处添加 CNAME 记录，指向 `<用户名>.github.io`。
3. 仓库 **Settings → Pages → Custom domain** 填入同一域名，勾选 **Enforce HTTPS**。

（用自定义域名后，`assets/` 下的相对路径不需要改。）

### 部署后建议改一处：分享图的绝对地址

`<head>` 里的 `og:image` 现在是相对路径 `assets/og.jpg`。部分抓取服务（微信、部分爬虫）只认绝对地址，所以正式上线后建议改成完整 URL：

```html
<meta property="og:image" content="https://<你的用户名>.github.io/homepage/assets/og.jpg" />
```

有了 `og:url` 也可以顺手补一条（内容同上，指向首页地址）。

---

## 二、本地预览

直接双击 `index.html` 就能看，但字体在 `file://` 下可能被浏览器限制加载；更接近线上效果的方式：

```bash
cd 本目录
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

---

## 三、以后怎么改内容

所有内容都在 `index.html` 里，按注释定位即可。

### 1. 论文（Publications）

在 `<script>` 中搜索 `const PUBS = [`。每一项是一个数组，顺序即页面展示顺序（现在是按年份倒序）；页面会**自动按年份分组、每组从 01 开始编号**，所以维护时只需保持「年份倒序、同一年内相邻」即可：

```js
[年份, 类型, 作者, 标题, 期刊/会议, 卷期页码或会议地点, 收录标签, 链接（可省略）]
```

- `类型`：`"j"` 期刊，`"c"` 会议（对应筛选按钮 Journals / Conferences）。
- `作者`：照原样写。`*` 会渲染成通讯作者角标，`#` 渲染成共同一作角标，`Jie Wen` 会自动加粗。
- `收录标签`：`"SCI"`、`"EI"`、`"SSCI, SCI"` 等，留空 `""` 则不显示徽章。
- `链接`（第 8 位，选填）：填 DOI 或出版社页面地址，标题会变成可点击的超链接并带一条淡蓝下划线；留空或整个字段省略则标题为纯文本。现有 79 篇里 74 篇有链接，另外 5 篇在 DOI 库里查不到有效记录（如《罗马尼亚物理学报》《北京理工大学学报》《电子测量与仪器学报》等），保持纯文本。

新增一篇 2027 年的论文，就在数组最前面加一行：

```js
[2027,"j","Jie Wen*, ...","Paper title","Journal Name","12(3): 456","SCI","https://doi.org/10.xxxx/yyyy"],
```

筛选栏的「Showing N of 79」、年份按钮、每组标题里的「N papers」以及组内编号都会自动重算，不用手改。

需要同步改的静态数字：首屏与 Publications 顶部的 `79 / 33 / 23 / 7` 四组统计（搜索 `pub-stats` 和 `hero-strip`）。

### 2. 审稿期刊列表

搜索 `const JOURNALS = [`，增删字符串即可，页面上的「N titles」会跟着变。

### 3. 课程、项目、学术服务

这几块是普通 HTML（搜索 `id="teaching"`、`id="grants"`、`id="service"`），照着现有行的结构复制一行改文字就行。项目金额在 `grant-amt` 里，PI 合计在 `grant-h` 的 `6 projects · ¥450,000` 中，改完记得对一下总数。

### 4. 简历 PDF

用新版 PDF 覆盖 `assets/cv.pdf`（文件名保持不变），顶部「CV ↓」和页脚链接会自动指向新文件。

### 5. 联系方式与外部链接

- 邮箱用了两个：**机构邮箱 `wenjie@nuc.edu.cn`**（首屏 Email 按钮、Profile 卡、页脚大字号主题邮箱）与 **`wenjie015@gmail.com`**（首屏 Gmail 芯片、页脚 Contact 第二条）。改地址时搜 `mailto:`，一共 4 处。
- 页脚「Elsewhere」是 GitHub、Homepage 与简历 PDF；首屏右侧的 GitHub / Homepage 在 `facts-links` 里。替换 `href` 即可。
- 页面内没有 Google Scholar / ResearchGate 占位，也不会有空链接。

### 6. 个人照片

首屏 Profile 卡左上角是头像，文件为 `assets/portrait.jpg`（取自学院师资主页 https://ece.nuc.edu.cn/info/1646/18320.htm ）。换同比例（约 4:5 竖版）的正脸照即可，尺寸由 CSS 里的 `.facts-ava` 控制：默认 96 × 120、14px 圆角、`object-fit: cover` 自动裁切，裁切锚点 `object-position: 50% 18%` 保证不切到头顶。不需要照片时删掉 `<img class="facts-ava" ...>` 那一行，卡片会自动收窄。分享图 `assets/og.jpg` 里也用了同一张照片，换照片后重新生成一次分享图即可（1200 × 630，CSS 裁切锚点为 `50% 42%`）。

### 7. 中英双语

界面文案的对照表在 `<script>` 里的 `const ZH = { ... }`，一行一条「英文原文 : 中文」。要补译或改译：

1. 找到页面里那段英文（须与字典的键**完全一致**，包括大小写与标点）；
2. 在 `ZH` 里加一条对应中文；
3. 想再加第三语言，就在 `applyLang()` 里扩一套字典与按钮文案。

论文作者、标题、期刊名、收录标签、研究关键词标签都在跳过名单里（`SKIP_SEL`），不会被翻译，保证书目信息原样。

### 8. 一键 BibTeX 引用

每条论文右下角（与 SCI / EI 徽章同一行）有一个 `BIBTEX` 胶囊按钮，点开弹窗即得可直接粘进 `.bib` 的条目，`复制` 走剪贴板，`Esc` / 点遮罩 / `关闭` 退出；打印时按钮与弹窗自动隐藏。

生成规则（都在 `function bibtex(p)` 里，不需要额外维护）：

- 期刊（`"j"`）→ `@article`；会议（`"c"`）→ `@inproceedings`（`booktitle` 取会议名，`address` 取地点）。
- 作者串按 `,` / `and` 拆分，`*` `#` 角标自动去掉，`名 姓` 转成 `姓, 名`，用 `and` 连接。
- 卷期页码从第 6 位 `details` 里解析：`44(6): 1862–1886` → `volume=44, number=6, pages=1862--1886`；`online first` 这类非标准写法会落到 `note`。
- DOI 从第 8 位链接里提取（只认 `doi.org/` 形式），写成 `doi={10.xxxx/...}`。
- 引用键规则：第一作者姓氏 + 年份 + 标题首个英文词（小写），同一组合重复时自动加 `a` / `b` 后缀，如 `cheng2026high`、`cui2025novel`。
- 长字段按 78 列自动换行，续行与 `= {` 对齐，粘到 JabRef / Zotero / BibLaTeX 都能正常解析。

### 9. 页脚「最后更新」

搜索 `f-updated`，改 `Last updated: 2026-12`（中文模式会自动显示为「最后更新：2026-12」）。建议每次更新内容时顺手改一下。

---

## 四、其它说明

- **字体**：`assets/fonts/` 是 Newsreader 与 Inter 的拉丁字符子集，均为 SIL Open Font License，可随站点一起分发；正文里中文会自动回退到系统字体（PingFang / 微软雅黑 / Noto Sans SC）。
- **可访问性**：导航可键盘 Tab 访问，图片有替代文本，尊重系统的「减少动态效果」设置，无 JS 时内容依然完整显示；切换按钮带 `aria-label`。
- **SEO**：标题、描述、Open Graph（`og:image` 为 1200 × 630 分享图）均已写好；如需被搜索引擎更快收录，可在 GitHub 仓库设置里提交 sitemap，或加一个 `robots.txt`。
- **打印**：`Ctrl/Cmd + P` 会隐藏导航与筛选栏，按论文条目分页，适合直接导出 PDF 版简历。
- **性能**：单页约 91 KB HTML + 约 170 KB 字体 + 约 70 KB 分享图，无任何第三方请求；页面不加滚动隐藏动画，首屏即完整渲染，避免长页面下半部迟显。
