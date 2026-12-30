# AI · ERA — 人工智能发展与未来前景

一个介绍人工智能最新进展的中文静态网站，内容核验截至 2026 年 12 月 29 日；关键统计按各自最近可得日期与统计口径标注。

**在线访问：** [https://zlm-test.site](https://zlm-test.site)

网站从数据、历史、技术、算力、行业、中国产业、挑战治理、未来趋势和入门术语九个角度，系统梳理 AI 的现状与前景。年末核验复核了新华社对 11 月趋势的综述、DeepSeek V4.1-Flash-1214、OpenAI Skydive、Cloudflare AI 基础设施协议，以及美国四州 AI 安全诉讼等公开信息；未将尚未发布的全年数据写成实际值。核心统计仍来自 CNNIC《生成式人工智能应用发展报告（2026）》、工业和信息化部、安永（EY）、Counterpoint Research 等 2026 年发布，以及斯坦福大学 HAI《2026 AI Index》的 2025 年度回顾。

## 功能特点

- **中英双语访问**：中文站保留原始内容，`/en/` 提供对应的英文页面；首页与每个专题页均可切换语言
- **九个专题页**：数据洞察、发展里程碑、前沿技术详解、算力与能源、行业应用、中国 AI 专题、挑战与治理、未来展望、AI 入门与术语
- **图文并茂**：17 幅原创 SVG 插图与数据图表（信号档案、智能体循环、Token 预测、扩散模型、企业 AI 采用趋势等），自动适配深浅色主题
- **数据佐证**：投资、采用率、调用成本等关键数字均标注来源
- **现代视觉设计**：中性深色主题，跟随系统自动切换浅色模式；粒子背景、滚动渐显与数字滚动动画
- **响应式布局**：适配桌面、平板与手机，窄屏下提供折叠菜单
- **无障碍与渐进增强**：
  - 不执行 JS 时内容依然完整可读，子页面可独立访问
  - 支持"减少动态效果"系统设置
  - 键盘与读屏器友好
- **零依赖**：纯 HTML、CSS、JavaScript，无需构建工具

## 专题内容

| 路由 | 专题 | 内容概要 |
|---|---|---|
| `#/stats` | 数据洞察 | 2026 年上半年投资、用户、算力与人形机器人数据；2025 年度回顾、企业采用趋势、成本下降、中美对比、全球 AI 版图 |
| `#/timeline` | 发展里程碑 | 从 1950 年图灵测试到 2026 年智能体时代的五个阶段 |
| `#/technology` | 前沿技术详解 | 能力增长趋势（METR 任务时长）；AI 技术栈；推理模型、智能体、多模态、开源、具身智能、AI for Science |
| `#/compute` | 算力与能源 | 全球 AI 支出与资本开支、数据中心用电、中国智能算力与 2030 目标、能源挑战与应对 |
| `#/industries` | 行业应用 | 医疗、金融、制造、教育、交通等九大行业场景与企业落地方法 |
| `#/china` | 中国 AI 专题 | 政策脉络、大模型生态、算力基础设施、人形机器人产业 |
| `#/challenges` | 挑战与治理 | 能力短板、AI 与就业数据、安全事件、安全与对齐研究、六大挑战与全球治理进展 |
| `#/future` | 未来展望 | 量化目标与机构预测、六大趋势判断，以及个人、企业与教育如何应对 |
| `#/basics` | AI 入门与术语 | 基础概念、大模型训练流程、30 个术语与常见误区 |
| `#/about` | 数据说明与更新日志 | 来源分级、统计口径、标注规则、更新机制与更新日志 |

## 项目结构

```
.
├── index.html        # 首页外壳：导航、首页视图、子页面容器、页脚
├── style.css         # 全站样式（设计令牌、组件、响应式、深浅色主题）
├── script.js         # 粒子背景、滚动动画、导航菜单、页面嵌套路由
├── images/           # SVG 插图与数据图表（内置深浅色两套配色）
├── en/               # English mirror of the home shell and ten topic pages
│   ├── index.html
│   └── pages/
├── pages/            # 中文专题子页面（每个都是可独立访问的完整 HTML）
│   ├── stats.html
│   ├── timeline.html
│   ├── technology.html
│   ├── compute.html
│   ├── industries.html
│   ├── china.html
│   ├── challenges.html
│   ├── future.html
│   ├── about.html    # 数据说明与更新日志（不在导航栏，由页脚和各页标签进入）
│   └── basics.html
└── CNAME             # GitHub Pages 自定义域名
```

### 页面嵌套的工作方式

1. 首页和子页面里指向 `pages/*.html` 的链接，会在加载时被 `script.js` 改写为 `#/名称`
2. 路由变化时，脚本用 `fetch` 取回对应子页面，提取其中的 `<article class="page">` 放入 `#page-view`，并更新标题与导航高亮
3. 子页面中的图片路径会被改写为绝对地址，保证在外壳中正常显示
4. 直接访问 `pages/xxx.html` 时，页面头部的脚本会跳转回 `/#/xxx`，统一在外壳中展示；不执行 JS 的访问者则直接阅读子页面本身

## 本地预览

由于子页面通过 `fetch` 载入，请使用本地服务器访问。直接双击 `index.html` 时，浏览器会禁止载入子页面，网站会退化为直接打开独立子页面。

```bash
python -m http.server 8000
```

然后在浏览器中打开 <http://localhost:8000>。

## 新增一个专题页

1. 复制 `pages/` 下任意一个页面，例如 `pages/future.html`，重命名为 `pages/新名称.html`
2. 修改 `<title>`、`<meta name="description">`，以及头部跳转脚本中的路由名称
3. 在 `<article class="page">` 中编写内容，可复用现有组件：`card`、`info-card`、`bar-chart`、`data-table`、`glossary`、`faq`、`figure`（插图）、`media-row`（图文并排）、`kpi-strip`（重点数据条）等；插图放入 `images/`，在子页面中用 `../images/xxx.svg` 引用
4. 在 `index.html` 的导航栏和"专题导航"中添加指向 `pages/新名称.html` 的链接，并更新相邻页面的"上一篇 / 下一篇"

## 内容维护（每季度）

网站数据以季度为周期更新，建议在每年 1、4、7、10 月按以下清单执行：

1. **复核数据**：检查各页数字是否有新发布的替代来源，重点关注斯坦福 AI Index（每年 4 月前后）、CNNIC 与工信部发布、Gartner 预测、《国际人工智能安全报告》等定期数据源
2. **遵守口径与标注规则**：新数字需注明来源、统计时间与地区；投资、年化收入等指标遵循 `pages/about.html` 中的口径说明；预测值标"预测"，推算值标"推算"
3. **优先一手来源**：按 `pages/about.html` 的来源分级引用；只有媒体或第三方来源时，正文注明"据报道"或"第三方统计"
4. **检查链接**：确认页面中的来源链接仍可访问
5. **更新日期与日志**：修改各页 `page-meta` 中的"本页更新于"、首页徽标与页脚日期，并在 `pages/about.html` 的更新日志表格中新增一行。每个数字同时标注最近可得日期和状态；临时新闻只写入经一手来源确认的趋势，不替代季度统计
6. **本地预览后再发布**：用本地服务器检查各页面与插图，确认无误后再推送到 `main`

## 部署

本仓库通过 GitHub Pages 从 `main` 分支根目录发布，自定义域名配置在 `CNAME` 中。推送到 `main` 后，通常一两分钟内即可在线上看到更新。

## 数据来源

- [Stanford HAI：The 2026 AI Index Report](https://hai.stanford.edu/ai-index/2026-ai-index-report)
- [Stanford HAI：The 2025 AI Index Report](https://hai.stanford.edu/ai-index/2025-ai-index-report)
- [新京报：工信部 2026 世界人工智能大会新闻发布会](https://www.bjnews.com.cn/detail/1783412916129538.html)
- [新华网：2026 世界人工智能大会报道](https://www.news.cn/tech/20260707/1e0c79e82bb94a97a1488ebe3984834d/c.html)
- [中国新闻网：CNNIC《生成式人工智能应用发展报告（2026）》](https://www.chinanews.com.cn/cj/2026/09-29/10705475.shtml)
- [EY：Global AI investment hits record $430 billion in H1 2026](https://www.ey.com/en_ie/newsroom/2026/08/global-ai-investment-hits-record-430bn-in-h1-2026)
- [IEA：Key Questions on Energy and AI（2026）](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary)
- [Gartner：2026 年全球 AI 支出预测](https://www.gartner.com/en/newsroom/press-releases/2026-05-19-gartner-forecasts-worldwide-ai-spending-to-grow-47-percent-in-2026)
- [METR：AI 任务时间跨度研究](https://metr.org/notes/2026-01-22-time-horizon-limitations/)
- [Epoch AI：前沿模型训练算力增长](https://epoch.ai/blog/training-compute-of-frontier-ai-models-grows-by-4-5x-per-year)
- [Counterpoint：2026 年上半年全球人形机器人出货量](https://counterpointresearch.com/en/insights/global-humanoid-robot-shipments-soar-nearly-300-percent-yoy-in-h1-2026)
- [国家发展改革委："十五五"规划纲要](https://www.ndrc.gov.cn/fggz/fzzlgh/gjfzgh/202603/U020260317369114704096.pdf)
- [新华社：11月AI焦点：模型迭代重效率 应用治理同推进](https://www2.xinhuanet.com/tech/20261201/232aecabb7b3441e89edcf9577792700/c.html)
- [DeepSeek：V4.1 Flash 进阶更新：自主执行，一步到位](https://api-docs.deepseek.com/zh-cn/news/news261214/)
- [OpenAI：认识 Skydive](https://openai.com/zh-Hans-CN/index/meet-skydive/)
- [Cloudflare：与领先 AI 公司达成超过 86 亿美元协议](https://www.cloudflare.com/press/press-releases/2026/cloudflare-announces-86-billion-agreement-with-leading-ai-company/)
- [Rhode Island Attorney General：四州起诉 AI 公司并要求独立安全监督](https://riag.ri.gov/press-releases/attorney-general-neronha-bipartisan-coalition-sue-ai-companies-seeking-independent)

> 网站内容仅供学习与科普参考。部分数据转引自公开报道与报告解读，引用前请以原始来源为准。
