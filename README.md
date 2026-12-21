# 字帖生成器 — Vite工程化 + PWA离线 + SVG矢量化 + 学习闭环 + 双轨PDF

> TRAE AI 创造力大赛复赛作品 | 从"字帖生成工具"升级为"汉字学习闭环平台"
> 双轨方案:浏览器直接打印(全平台) + Puppeteer 命令行批量生成(桌面端)
> 在线体验:https://calligraphy-sheet-generator.pages.dev/

[![Deploy to GitHub Pages](https://github.com/lcfactorization/calligraphy-sheet-generator/actions/workflows/deploy.yml/badge.svg?branch=retake)](https://github.com/lcfactorization/calligraphy-sheet-generator/actions/workflows/deploy.yml)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-online-brightgreen)](https://calligraphy-sheet-generator.pages.dev/)
[![PWA](https://img.shields.io/badge/PWA-installable-blueviolet)](https://calligraphy-sheet-generator.pages.dev/manifest.webmanifest)
[![Version](https://img.shields.io/badge/version-3.1.5-blue)](CHANGELOG.md)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

## 🆕 v3.1.1 新功能：生字卡表格版式（block-table）

> **🆕 New Feature (v3.1.0 / v3.1.1)** —— 与经典字帖并存的第二种版式，每生字一块：信息行（一格宽等比拼音四线格 + 笔画数 + 笔顺拆解 SVG，点击可看动态演示）+ 主表格（范字 + 描摹×3 + 空白临写）+ 组词面板（2–4 字词，三档透明度，点击可手动改写）。**每生字行数 1/2/3 可选**，控制符最高优先级（生字后加数字/回车按字覆盖，上限 5 行）；显式分页每页 6 字、末页空网格补满、A4 不跨页断格；多笔画字（爨/麤级）拆解条自适应 + "+N" 徽标。详见 [生字卡表格指南](./public/block-table-guide.html)。

## 🙏 AI 协作致谢（v3.1.1）

本版本由 **ZCode 于 2026-10-24 程序员节赠送的 5 亿 token** 驱动完成：**GLM-5.3**（方案监督与验收）+ **GLM-5.3-Flash**（多智能体并行执行）协作交付；工作规划阶段 **Qwen3.8Max（web 版）** 完成了实施方案的初步评估与演示样例；此前多个版本的迭代中亦使用了 **Workbuddy** 辅助开发。感谢 ZCode、智谱与 Workbuddy 提供的工具与算力支持 —— 开源社区 + 多模型 AI 协作的一次实践。

灵感来源：『生字卡表格版式』参考市面常见硬笔书法练习册及主流字帖工具的经典排版（信息行/笔顺递进/组词区），并结合 [Issue #1](https://github.com/lcfactorization/calligraphy-sheet-generator/issues/1) 中 @icksky 的附图样式落地。

## 部署状态

同时部署到两个平台，内容一致：

| 平台 | 地址 | 部署方式 |
|:-----|:-----|:-----|
| **Cloudflare Pages**（主） | https://calligraphy-sheet-generator.pages.dev/ | **手动**：`npx wrangler pages deploy dist --project-name=calligraphy-sheet-generator --branch=main`（需 `CLOUDFLARE_API_TOKEN`） |
| **GitHub Pages**（备） | https://lcfactorization.github.io/calligraphy-sheet-generator/ | GitHub Actions 自动：push 到 `main` / `retake` 后构建部署 |

- **PWA 支持**:可安装到桌面/手机主屏,离线可用
- **最新版本**:v3.1.5(2026-12-20 追加修复:**块帖拆解条末笔之后不再从第 1 笔重复排布** —— 根因是笔画"自愈补种"(+3.5s/+7s)把仍在队列里排队、因而为空的条带当成未加载而重复入队,同一条带被追加 2–3 套(v3.1.1 起即有;198 字样张 150/198 条重复);现 `loadStrokes` 同容器幂等,新增验收断言组 16(字库压后 12s 确定性复现竞态),`npm run verify:blocktable` **64/64**;10-25:块帖拼音盒不再裁切长拼音——`chuáng` 等宽拼音此前被 13.5mm 拼音盒两侧裁掉,现完整显示且文字层压在四线格/边框线之上,网格只是辅助层绝不遮挡文字;新增验收断言 15f:CSSOM overflow/z-index + 几何宽度 + elementFromPoint 盒外行为探针三级判据,`npm run verify:blocktable` 关口固化);
- **最新版本**:v3.1.4(修复:**PWA 缓存滞后** —— precache 清单里 index.html/\*.html/icon-\*.svg 均为 revision:null,URL 不含内容哈希时这些条目缓存永不失效,发版后 sw.js 字节不变 → 老用户浏览器长期用旧缓存、看到已修复的旧行为;现以 manifestTransforms 按构建版本号(package.json 单一真源,每次发版必升)为无哈希条目补 revision,sw.js 随版本变化触发 autoUpdate;另新增 **C8 拆解条不变量断言组**(每笔恰好一张/逐笔累计/末笔即止/绝不循环重复排布 + 尺寸自适应封顶 6mm 不逾矩,块帖+经典双版式实测 三3/大3/人2/木4/永5、最宽 6.001mm、零徽标,关口 `node scripts/verify-v312-print.cjs` **43/43** 全绿));v3.1.3(修复:**移动端块帖打印路由** —— 块帖早退分支前移,移动端与桌面统一走原生 window.print + .bt-page 显式分页(@page margin:0),不再进移动端 iframe 管线(嵌套分页冲突/首页下移约 18mm/内容截断/页眉页脚错位一并消除),验收关口 `node scripts/verify-v312-print.cjs` 新增 **C7 移动仿真断言组**(iPhone 13 仿真 + C7-pre 负控防恒真),红绿双基线 **30/30**);v3.1.2(修复:网格颜色全量跟随预设 + 打印分页零溢出 + **浏览器自带页眉页脚(打印时间/file:// 路径/URL)彻底禁止**,界面自设的页眉页脚与页码保留 + **块帖行间横线与边框竖线等宽(0.270mm,消除 2 倍叠粗)**,新增关口 `node scripts/verify-v312-print.cjs`);v3.1.1(🆕 生字卡表格版式 + 每生字行数可变(1/2/3,控制符上限 5 行) + 显式分页完整 + 拼音等比四线格 + 多笔画拆解条自适应 + Puppeteer 导出适配,新增关口 `npm run verify:blocktable` 56 项全绿;详见 [CHANGELOG](./CHANGELOG.md) 与 [生字卡指南](./public/block-table-guide.html));v3.0.8(触屏 / 移动端布局修复:根因是页头把整页撑出横向溢出、`position:fixed` 的 `right/bottom` 于是按被撑大的布局视口解析 → 4 个 FAB / toast / 引导气泡全部画到屏外。现消除溢出 + 页头横排并为 FAB 让位 + FAB 拖拽限桌面 + 触摸目标 ≥44px,新增可重跑关口 `npm run verify:touch`)
- **最新更新**:v3.0.8 — 触屏/移动端布局修复(8 设备 × 7 类几何断言关口 **FAIL=0 WARN=0 PASS=50**,运行前先跑 10 项负控夹具自证;同一关口回跑 v2.9.7 基线得 **FAIL=12 WARN=6**,证明判据能区分好坏两侧。根因数据:390px 视口下修复前 `scrollWidth=1480`、`.fab-settings` 左边缘在 1412px;修复后 `scrollWidth=390`、左边缘 322px。详见 CHANGELOG);v3.0.7 — 定向重绘(GridEngine 字格 SVG 拆成网格层 + 内容层,新增 `applySheetFont`/`applySheetTraceOpacity`/`repaintSheetGrid` 三个 API;`main.js` 按「设置快照 diff」分流外观变更与内容变更;真浏览器取证 `npm run verify:refresh` 对**构建产物**跑 68 项断言全绿**含负控**)+「导入生字」正名与派发时序修复 + 部编版整册生字预设(五上 217/五下 180/六上 180);v3.0.6 — AI Key 体系完整移植(新增 `aiConsole`/`aiDiagView`/`aiProbeHttp` 等 7 个模块、Key 默认不落盘 + 旧明文一次性迁移、18 家引擎注册表 + 自定义引擎、AI 控制台连通性体检)+ 笔顺弹窗按**可视视口**精确居中(单窗口 0 偏差、2/3/4 窗口末行孤窗居中)+ 修复 `callDeepSeekDirect` 在只传 apiKey 时的空指针;v3.0.5 — 隐私与合规加固(移除硬编码个人邮箱与默认密钥、访问统计改为 IP 假名化、补齐 LICENSE/ARPHICPL.TXT/第三方署名、移除商业字体默认引用)+ file:// 双击启动修复(就绪信标 + 加载进度 + 重试);v3.0.4 — 多引擎 AI 自动优选(16 家引擎 + 「自动选择(推荐)」+ 检测全部 Key 可用性)+ 触屏/平板笔顺弹窗自适应(自动排列/缩放 + 手机药丸收纳 + 触摸目标放大);v3.0.3 访问统计系统;v3.0.2 弹窗优化;v3.0.1 多 Key 管理与手动修改;详见 [CHANGELOG.md](./CHANGELOG.md)
- **部署链路修复**(2026-09-19,版本号不变):v3.0.4 起 CI 字体下载脚本双重失效(pip PEP 668 + TW-Kai 上游 404),导致每次部署都在 `set -e` 下中断、线上长期停在 v3.0.3。现改为字体随仓库分发 + CI 只做校验,详见 [CHANGELOG](./CHANGELOG.md#v305-2026-09-18--隐私与合规加固--双击启动修复)。

## 目录结构

```
distribution/
├── index.html               ← Vite 入口 HTML(双栏布局 + 浮动按钮 + 输入面板)
├── vite.config.js           ← Vite 配置(PWA + SingleFile + Tailwind,cssMinify:false)
├── package.json             ← 依赖配置(v3.1.1,ES Module)
├── puppeteer-pdf.cjs        ← Puppeteer PDF 矢量生成脚本(CommonJS,命令行批量)
├── puppeteer-server.cjs     ← Puppeteer HTTP 服务(/health + /api/generate-pdf + 静态 dist 托管)
├── matepad-simulate.cjs     ← MatePad 模拟测试脚本(本地模拟华为 MatePad 打印 PDF)
├── 启动Puppeteer.bat/.ps1/.sh ← 三平台启动脚本(三步检查:Node/dist/Puppeteer)
├── 字帖生成器.html          ← 双击即用的启动器(内嵌 dist/index.html;含加载中提示/失败诊断/重试按钮)
├── README.md / README_EN.md ← 中英文主文档
├── README_contest.md        ← 参赛最初文档 + 迭代演进附录
├── CHANGELOG.md             ← 更新日志(v1.0 → v3.1.1 全记录)
├── TASK_BOARD.md            ← v2.4.0 重构任务看板 + 后续演进
├── LICENSE                  ← 项目源码许可(MITNC-1.0 / MIT + NO CLAUDE;第三方资产不适用,见下)
├── THIRD_PARTY_NOTICES.md   ← 第三方数据/字体/库的许可与署名清单
├── ARPHICPL.TXT             ← Arphic 公共许可证全文(笔画数据与文鼎楷体的强制保留文件,勿删)
├── PRIVACY.md               ← 隐私说明(本地零上报 / 在线版收集范围与退出方式)
├── .github/workflows/       ← GitHub Actions 自动部署到 GitHub Pages(触发分支:main / retake)
├── .env.cloudflare          ← Cloudflare 部署凭据(本地专用,gitignored;token 有效期 1 年)
├── scripts/deploy-cf.cjs    ← Cloudflare Pages 一键部署(npm run deploy:cf,读取 .env.cloudflare)
├── functions/
│   └── _middleware.js       ← Cloudflare Pages 访问统计中间件(设备/浏览器/国家统计 + /api/report /api/stats /api/health)
│                              v3.0.5 起:访客标识为带密钥哈希,不再存储原始 IP / 完整 UA / 城市
├── analytics/
│   ├── README.md            ← 访问统计系统设置导航(详细步骤)
│   ├── setup.ps1            ← 一键配置脚本(建 D1 + 部署 Functions + Cron Worker)
│   └── cron-worker/         ← 每日邮件报告 Worker(北京时间 08:00 发送)
├── scripts/
│   ├── verify-fonts.sh      ← 校验随仓库分发的 4 个 woff2 字体(CI 与本地通用)
│   ├── download-fonts.sh    ← 兼容垫片(仅转发到 verify-fonts.sh,供旧构建配置继续工作)
│   ├── measure-popup-layout.cjs ← 笔顺弹窗排布取证(Puppeteer 真浏览器量测 → popup-layout-report.json)
│   ├── verify-touch-layout.cjs ← 触屏/移动端布局关口(8 设备 × 7 类几何断言 + 10 项负控自证 → _touch_layout_report/)
│   ├── shot-touch.cjs       ← 触屏视口快照(诊断用,非关口)
│   ├── verify-aiconsole-ui.cjs  ← AI 控制台真浏览器取证(内置 mock 引擎 → aiconsole-ui-report.json)
│   ├── verify-block-table.cjs   ← 🆕 v3.1.1 生字卡表格版式关口(分页装箱/控制符/拼音四线格/拆解条 → block-table-report.json)
│   └── deploy-cf.cjs            ← 🆕 v3.1.1 Cloudflare Pages 一键部署(读取 .env.cloudflare)
├── public/
│   ├── icon-*.svg           ← PWA 图标(192/512/maskable)
│   └── fonts/               ← 字体目录(4 个 woff2 随仓库分发,共约 48 MB)
├── fonts/
│   └── texgyreadventor-regular.otf ← 拼音字体(GUST,本地兜底)
└── src/
    ├── main.js              ← 入口:CSS 导入 + 模块导入 + 事件绑定 + PWA 更新提示
    ├── contracts/
    │   ├── interfaces.js    ← 接口契约层(GridCellProps/GridType/RenderMode/PdfExportOptions)
│   └── blockTable.js    ← 🆕 v3.1.1 生字卡表格版式契约(LAYOUT_TYPES/BLOCK_TABLE_LAYOUT/BT_DEFAULT_SETTINGS)
    ├── components/
    │   ├── GridEngine.js    ← SVG 字格引擎(createGridCellSVG + renderSheet,5 类型 × 3 模式)
    │   └── Sidebar.js       ← 320px 双栏侧栏(网格类型/透明度/预设场景)
    ├── utils/
    │   ├── pdfExport.js     ← 双轨 PDF 导出(client-jspdf 默认 + client-print + server-puppeteer)
    │   ├── deviceEnv.js     ← 设备环境判定(粗指针/触屏/移动布局,与 CSS 媒体查询同一口径)
    │   ├── sanitize.js      ← v3.0.6 文本净化(所有用户可控数据走 textContent/setAttribute)
    │   └── staticMarkup.js  ← v3.0.6 编译期常量 innerHTML 骨架(零插值,杜绝 XSS)
    ├── data/
    │   ├── customZuCi.js    ← 自定义组词字典
    │   ├── templates.js     ← 预设模板(唐诗/三字经/千字文等)
    │   └── vocabulary.js    ← 分级分类字库
    ├── modules/
    │   ├── fontManager.js   ← FontFace 加载 + base64 拼音字体 + 系统楷体检测
    │   ├── pinyin.js        ← pinyin-pro 封装
    │   ├── zuci.js          ← 组词(customZuCi + cnchar 回退)
    │   ├── strokes.js       ← 笔画 SVG + HanziWriter
    │   ├── settings.js      ← 主题/计数器/页眉页脚
    │   ├── puppeteerClient.js ← Puppeteer HTTP 客户端
    │   ├── history.js       ← 历史记录(localStorage)
    │   ├── settingsCenter.js ← 设置中心(网格类型/颜色预设/透明度/开关/主题/引导)
    │   ├── difficulty.js    ← 难度评估(cnchar 笔画数 + 5 级星级)
    │   ├── fileImporter.js  ← 文件导入(txt/md/csv/xlsx/docx)
    │   ├── recommender.js   ← 智能推荐(离线规则版,按难度/主题/场景)
    │   ├── reportPanel.js   ← 学习报告统计
    │   ├── feedback.js      ← 练习反馈(reportPanel 依赖)
    │   ├── onboarding.js    ← v2.9.5 移动端首次使用引导(9 步 + 滚动边角提示)
    │   ├── fabDrag.js       ← v2.9.5 桌面端 FAB 拖拽(Pointer Events + 8px 网格吸附)
    │   ├── strokeDemoModal.js ← 笔顺动态演示弹窗(最多 4 窗,按可视视口居中与排布)
    │   ├── aiProviders.js   ← AI 引擎唯一注册表(18 家内置 + 自定义引擎 + OpenAI/Anthropic 双协议)
    │   ├── aiZuci.js        ← AI 组词补齐 / 拼音纠错 / 全量检查
    │   ├── aiKeyStore.js    ← Key 存储:四种保存方式 + PBKDF2(20 万次)/AES-GCM 口令加密
    │   ├── aiKeyHealth.js   ← 两阶段连通性体检(/models → chat max_tokens:3)+ 错误分类 + 评分优选
    │   ├── aiKeyImporter.js ← 批量导入(json/csv/txt/环境变量形状)
    │   ├── aiConsole.js     ← v3.0.6「⚙ AI 控制台(模型设置)」面板
    │   ├── aiDiagnostics.js ← v3.0.6 体检编排(并发/节流/结果归并)
    │   ├── aiDiagView.js    ← v3.0.6 体检结果渲染
    │   └── aiProbeHttp.js   ← v3.0.6 探测用 HTTP 层(超时/协议适配/错误归一)
    └── styles/              ← CSS 模块(20 个)
        ├── base.css / components.css / grid.css / theme.css / main.css
        ├── print.css        ← 打印样式(@media print + 移动端 iframe 打印)
        ├── fab.css / tailwind.css
        ├── grid-svg.css     ← SVG 字格物理尺寸(18mm)
        ├── grid-styles.css  ← 网格类型样式
        ├── onboarding.css   ← v2.9.5 引导浮层样式
        ├── difficulty.css / feedback.css / fileImporter.css
        ├── history.css / recommender.css / report.css / settingsCenter.css
        ├── strokeDemoModal.css ← 笔顺弹窗(可视视口变量 --sd-avail-w/h + 末行孤窗居中)
        └── aiConsole.css    ← v3.0.6 AI 控制台(左栏分组 + 右栏扁平表单)
└── dist/                    ← 构建产物(npm run build 生成)
```

## 快速开始

### 开发模式
```bash
npm install
npm run dev          # 启动开发服务器 http://localhost:3000
```

### 构建部署
```bash
npm run build        # 构建到 dist/
npm run preview      # 预览构建结果 http://localhost:4173
```

### 在线使用
直接访问 https://calligraphy-sheet-generator.pages.dev/
- 支持 PWA 安装到桌面/手机
- 离线可用(Service Worker 缓存)

---

## 功能特性

### 核心功能(v2.0–v3.1.1 累计)

| # | 功能 | 说明 | 引入版本 |
|:--:|:-----|:-----|:-----|
| 1 | 智能描红字帖生成 | 输入汉字自动生成 SVG 矢量字格描红字帖 | v1.0 |
| 2 | 拼音自动标注 | pinyin-pro 引擎,带声调显示 | v1.0 |
| 3 | 组词辅助 | 自定义词典 + cnchar 回退 | v1.0 |
| 4 | 笔画分解 | hanzi-writer SVG 笔画渲染 | v1.0 |
| 5 | 矢量 PDF 导出 | 浏览器打印 + jsPDF/svg2pdf + Puppeteer 三轨道 | v1.0/v2.4 |
| 6 | 日间/夜间主题 | CSS 变量驱动,Dark 模式范字自动反色 | v1.0/v2.9.7 |
| 7 | 字体上传 | 用户自定义字体(FontFace API) | v1.0 |
| 8 | PWA 离线安装 | Service Worker 缓存,安装到桌面/主屏 | v2.0 |
| 9 | 开源字体(版权合规) | 4 款中文字体 + 1 款拼音字体,全部开源协议 | v2.0 |
| 10 | Vite 工程化构建 | ES Module 模块化 + Tailwind CSS v4 | v2.0 |
| 11 | CI/CD 自动部署 | GitHub Actions 自动构建部署到 Pages | v2.0 |
| 12 | 单文件构建能力 | vite-plugin-singlefile 生成可离线分发单 HTML | v2.0 |
| 13 | Lucide Icons | 现代 SVG 图标库 | v2.0 |
| 14 | **笔画笔顺动态演示** | 点击字格弹窗逐笔演示笔顺,9574 汉字离线数据 + HanziWriter 双图层 + 播放/暂停 + 速度调节 + 多窗口 | v2.9.8 |
| 15 | **笔画弹窗加载态** | 首次访问数据未就绪时点击字格立即显示加载动画弹窗 | v3.0.0 |
| 16 | **AI 组词补齐** | DeepSeek/火山引擎豆包双引擎补齐默认词库缺失的二字组词，三模式分流(快速/单音字校验/多音字深度校验)+5分钟超时+重试机制+级联开关+旋转图标进度提示+API Key 配置 | v3.0.0 |
| 17 | **多引擎 AI 自动优选** | **18 家**引擎注册表(DeepSeek/火山引擎豆包/智谱 GLM/月之暗面 Kimi/硅基流动/阿里云百炼/OpenRouter/MiniMax/阶跃星辰/百度千帆 v2/腾讯混元/Agnes AI/ModelScope 魔搭/商汤 SenseNova/AMD Radeon Cloud + Gemini/Groq 标记未验证；APINEX 实测 CORS 不可用仅作形状识别)；两阶段 Key 可用性探测 + `sk-` 自动消歧 + 确定性评分优选，默认「自动选择(推荐)」无需手动选引擎 | v3.0.4 → v3.0.6 |
| 18 | **触屏/平板笔顺弹窗自适应** | 多弹窗自动排列为网格并自动缩放(平板单窗可放大，桌面布局不变)；手机视口不足时最旧弹窗自动收为最小化药丸；触摸目标放大、拖拽边界约束、双击标题栏复位 | v3.0.4 |
| 19 | **⚙ AI 控制台(模型设置)** | 引擎/模型/Key 统一管理面板:添加**自定义引擎**(自己的 Base URL + OpenAI/Anthropic 双协议 + 请求参数覆盖)、批量导入(json/csv/txt)、**连通性体检**(两阶段探测 + 错误分类:鉴权失败/额度不足/模型不存在/限流/网络不可达) | v3.0.6 |
| 20 | **Key 四种保存方式(默认不落盘)** | 不保存(仅内存，刷新即消失) / 记住到本标签页(sessionStorage) / 明文保存在本机 / 长期记住(PBKDF2-SHA256 **20 万次** + AES-GCM-256 口令加密)；旧版明文 Key 首次加载时一次性迁入内存并**从本地存储删除** | v3.0.6 |
| 21 | **笔顺弹窗按可视视口精确居中** | 以 `visualViewport`(而非布局视口 / `100vh`)为基准写 `--sd-avail-w/h`;单窗口恒在**可见区域正中央**(软键盘、双指缩放+平移、地址栏收展下均成立)；2/3/4 窗口网格排布且**末行孤窗居中** | v3.0.6 |
| 22 | **定向重绘(切字体/网格颜色/网格式样不重算)** | GridEngine 把每个字格 SVG 拆成网格层 + 内容层。切字体只改 `font-family` 属性、切颜色只重画线条、切式样只重画网格;拼音/组词/笔画笔顺节点**原地保留**,不重新调用 `pinyin()`/`getZuCi()`/`loadStrokes()`。真浏览器取证(对 `dist/` 构建产物跑,不是开发态):切字体后容器内 **338 个探针全部存活**、笔画队列 `pending=0`;负控(改输入文本)探针 **0/338**、`pending=2` —— 证明判据不是恒真。68 项断言全绿,报告落盘 `scripts/incremental-refresh-report-dist.json` | v3.0.7 |
| 23 | **导入生字后自动重排** | 「导入文件」正名为「导入生字」;修掉派发时序 bug —— 原先在写入输入框**之前**就派发重渲染事件(增强格式导入会用**旧**输入重排),纯文本导入路径则一个事件都不派发 | v3.0.7 |
| 24 | **部编版整册生字预设** | 新增三个分组(**一个学期一个分组**):「五年级上册」217 字 /「五年级下册」180 字 /「六年级上册」180 字,数据源为人教社统编教材课后写字表,按教材原序整册收录;侧栏「预设场景」与推荐面板「按场景」均可一键填入。六年级下册待数据到位后照抄一条即可 | v3.0.7 |
| 25 | **触屏 / 移动端布局修复 + 布局关口** | 根因:页头 `.build-info`(`white-space:nowrap`)+ inline 竖排帮助链接把整页撑出横向溢出,而 `position:fixed` 的 `right/bottom` 按**被撑大的布局视口**解析 → 4 个 FAB、toast、引导气泡整体画到屏外(390px 视口下 `scrollWidth=1480`、`.fab-settings` 左边缘 1412px)。连带修掉 `1fr` 轨道 min-content 顶宽、`settingsCenter.css` 重复 `.fab-settings` 静默覆盖、`fabDrag` 在触摸设备上把屏外坐标永久写进 localStorage、引导气泡用布局视口做边界。新增关口 `npm run verify:touch`:8 设备 × 7 类几何断言,**FAIL=0 WARN=0 PASS=50**;运行前 10 项负控夹具自证(不咬人则 `exit 3`);回跑 v2.9.7 基线得 **FAIL=12 WARN=6** → 判据能区分好坏两侧 | v3.0.8 |
| 26 | **生字卡表格版式(block-table)** | 与经典字帖并存的第二种版式,每生字一块:信息行(一格宽短四线格拼音 + N画 + 笔顺拆解 SVG 逐笔)+ 主表格(格 0 范字 + 格 1–3 描摹 20% + 其余空白临写)+ 组词面板(每行一词,**2–4 字词**,三档透明度 隐藏 0%/描摹 20%/显示 100%,zhead 点击循环);AI multi 组词(1 个二字词 + 1 个三/四字词,允许常用成语)、组词区点击手动改写、点击主表格格子弹笔顺演示;格型/配色/字体与经典版式共用同一套设置(定向重绘);打印 A4 整块不跨页。`layoutType` 三入口切换(工具栏/侧栏/设置中心),默认经典零变化,块帖引擎动态 import 失败自动回退经典;新关口 `npm run verify:blocktable` 13 断言 | v3.1.0 🆕 New Feature |
| 27 | **分页完整性与拼音宽高比修复** | 块帖版式显式 `.bt-page` 分页（`page-break-after`，**不依赖浏览器碎片化**）：每页**固定 6 个生字**（引擎常量，当前版本暂不开放自定义；页头压缩保证，实测 页头+6×块=261.98mm ≤ 275mm）、末页生字不足以**空网格块补满整页**（网格完整、内容留空，可继续练字）、页头标题仅首页、屏幕多页纸张卡片预览；拼音四线格**线字分离**、字符**等比缩放不失真**（保持原字体宽高比）、四线格贴左缘且严格一格宽、格缘竖线隐藏；经典版式零影响 | v3.1.1 🆕 New Feature |

### v3.1.0 生字卡表格版式 — 版式与格型正交(block-table)

- **新契约**:`src/contracts/blockTable.js`(LAYOUT_TYPES / BLOCK_TABLE_LAYOUT / BT_DEFAULT_SETTINGS),`interfaces.js` 零改动。
- **新实现**:`BlockTableEngine.js`(渲染 + btApplyZuciLevel / btApplyTraceOpacity / btRecolor 定向刷新)、
  `block-table.css`(屏幕 + 打印,bt- 命名空间)、`btManualEdit.js`(组词编辑浮层 + 档位循环)、
  `aiZuci.js` 追加区段(getAiZuciMulti / updateAiZuciMulti / clearUserEditMulti / fillMissingZuciMulti;
  缓存条目新增并列字段 `zuciMulti`,经典条目序列化逐字节不变)。
- **复用矩阵**:格子经 `createGridCellSVG({userGrid:true})` 产出 → 格型五类 + 四色预设 + 字体切换
  走现有 `repaintSheetGrid` / `applySheetFont`;笔顺演示弹窗零改动自动接管主表格格子点击。
- **用户文档**:`docs/生字卡表格版式_发布说明_v3.1.0.md`(操作手册 + 常见问题)。
- **v3.1.1 修复**:分页改为显式 `.bt-page` 容器(`page-break-after`,**每页固定 6 个生字**(页头压缩保证,实测页头+6块=261.98mm≤275mm),
  末页以空网格块补满整页、页头标题仅首页、屏幕多页纸张卡片预览);拼音四线格线字分离、
  字符等比缩放不失真、贴左缘且严格一格宽。详见 [CHANGELOG.md](./CHANGELOG.md) v3.1.1。

### v2.4.0 重构 — SVG 矢量引擎 + 双轨矢量 PDF + 接口契约层

| # | 功能 | 模块 | 说明 |
|:--:|:-----|:-----|:-----|
| 14 | **参数化 Inline SVG 字格引擎** | GridEngine.js | 废弃 CSS 拼凑网格,升级为 viewBox 100×100 抽象坐标 + CSS mm 物理尺寸的矢量 SVG 引擎,屏幕/PDF/打印三者一致 |
| 15 | **5 种网格类型** | GridEngine.js | 田字格 / 米字格 / 九宫格 / 回字格 / 拼音田字格(上 30% 四线三格 + 下 70% 田字格),侧栏一键切换 |
| 16 | **3 种渲染模式** | GridEngine.js | stroke-order(首字彩色笔顺示范)/ trace(浅灰描红 0.1–0.4 透明度可调)/ blank(空白自写) |
| 17 | **物理级 18mm 精准尺寸** | grid-svg.css | CSS `width: 18mm` + `@page margin` + `preferCSSPageSize: true`,误差 < 0.1mm,绝不跨页断格 |
| 18 | **双轨矢量 PDF 导出** | utils/pdfExport.js | 轨1a:浏览器 `window.print()` 直印;轨1b:jsPDF + svg2pdf.js 纯矢量导出(默认轨道,DOM SVG→1:1 mm 坐标);轨2:Puppeteer HTTP 服务 |
| 19 | **4 色网格颜色预设** | interfaces.js | 传统绿(默认)/朱砂红/靛青蓝/墨黑,侧栏快切 |
| 20 | **320px 双栏工作台** | Sidebar.js | 左侧柔光侧栏(输入/字体/网格/透明度/预设场景)+ 右侧 A4 沉浸式预览,移动端自动改抽屉 |
| 21 | **预设场景快速选择** | Sidebar.js | 从 templates.js 读取预设模板(唐诗/三字经/千字文等),按 category 分组 |
| 22 | **接口契约层** | contracts/interfaces.js | GridCellProps / GridType / RenderMode / PdfExportOptions 标准 Props,多 Agent 并行开发零冲突 |

### v2.1.0 学习闭环 — 界面辅助 + 内容增强

| # | 功能 | 模块 | 说明 |
|:--:|:-----|:-----|:-----|
| 23 | **历史记录** | history.js | 每次生成自动保存到 localStorage,右侧可折叠侧边栏,支持重新生成/删除/清空 |
| 24 | **设置中心** | settingsCenter.js | 模态框含网格类型 + 颜色预设 + 描红透明度 + 开关 + 主题 + 引导设置 |
| 25 | **难度评估** | difficulty.js | cnchar.stroke() 笔画数,5 级星级,实时评估 |
| 26 | **内置模板库** | templates.js | 预设模板(唐诗宋词/三字经/千字文/常用字/成语/节日) |
| 27 | **分级字库** | vocabulary.js | 分级分类字库(初级/中级/高级) |
| 28 | **学习报告样式** | report.css | 报告卡片/统计/柱状图/进度条样式 |
| 29 | **文件导入** | fileImporter.js | 支持 txt/md/csv/xlsx/docx 导入生词 |
| 30 | **智能推荐** | recommender.js | 离线规则版,按难度/主题/场景三维度推荐 |

### v2.5–v2.9 演进 — 移动端适配 + 引导 + 体验优化

| # | 功能 | 说明 | 引入版本 |
|:--:|:-----|:-----|:-----|
| 31 | **Puppeteer PDF 应用网格设置** | Puppeteer 导出尊重当前网格类型和颜色预设 | v2.6.0 |
| 32 | **主题切换记忆** | 主题状态持久化到 localStorage | v2.7.0 |
| 33 | **MatePad 适配** | 华为 MatePad(HarmonyOS)打印 PDF 多轮修复 | v2.8.0–v2.8.7 |
| 34 | **移动端打印 iframe 架构** | 改隐藏 iframe 静态文档架构,根治页眉页脚缺失 | v2.9.0 |
| 35 | **Puppeteer 贴顶/页眉修复** | 恢复 @page margin:29mm 历史架构 | v2.9.1 |
| 36 | **移动端控件重叠修复** | 纯 CSS 重排修复 P0 硬伤 | v2.9.4 |
| 37 | **移动端首次使用引导** | 5 步引导浮层 + 滚动边角提示 | v2.9.5 |
| 38 | **桌面端 FAB 拖拽** | Pointer Events + 8px 网格吸附 + localStorage 持久化 | v2.9.5 |
| 39 | **引导 spotlight 修复** | 修复高亮控件位置错乱到对角的 P0 硬伤 | v2.9.6 |
| 40 | **引导增强 9 步** | 新增字体选择/自定义字体/智能推荐/导入生词文件,每步标注 🔄/✋ | v2.9.7 |
| 41 | **"不再自动弹出"选项** | 引导浮层复选框 + 设置中心开关,双向绑定 localStorage | v2.9.7 |
| 42 | **Dark 模式范字反色** | SVG `currentColor` + dark 自动反色 + 打印强制黑色 | v2.9.7 |
| 43 | **笔画笔顺动态演示弹窗** | 点击字格弹窗逐笔演示,9574 汉字离线数据 + 双图层 + 播放/暂停 + 速度持久化 | v2.9.8 |
| 44 | **导航引导增强 16 步** | 新增笔顺演示/侧栏控件/历史记录引导,含 autoOpen/tooltipText 字段 | v2.9.8 |
| 45 | **Dark/触屏/移动端 Bug 修复** | Dark 打印页脚黑底/汉字不显示、触屏 Light 主题、移动端按钮位置/字格双击 | v2.9.8 |
| 46 | **笔画弹窗加载态+就绪徽章** | 首次访问数据未就绪时点击字格立即显示加载动画弹窗,工具栏按钮显示数据加载状态指示器 | v3.0.0 |
| 47 | **AI 组词补齐+拼音纠错** | 对默认词库缺失二字组词的汉字调用 DeepSeek/豆包补齐并核对拼音(多音字修正),浏览器直连+localStorage 缓存+中断支持 | v3.0.0 |
| 48 | **导航引导增强 18 步** | 新增 AI 组词补齐引导步骤(autoOpen:'settings'),强调 AI 概率属性需多次点击补齐;追加 AI 调用流程解读步骤(引擎识别→分批→进度→结果→开关建议→缓存→概率) | v3.0.0 |
| 49 | **双引擎AI适配** | API Key 自动识别 DeepSeek(sk-)/火山引擎豆包(ark-→doubao-seed-2-0-lite-260428),无需切换设置 | v3.0.0 |
| 50 | **AI三模式分流+级联开关+进度提示** | 快速组词(默认)/单音字校验/多音字深度校验(自动升级强模型);组词补齐默认勾选,全量检查联动其余两项;5分钟硬超时+3次重试+缓存穿透修复;旋转图标+批次进度提示 | v3.0.0 |
| 51 | **手动修改拼音和组词** | 点击字帖行右侧"拼音+组词"区域,弹出轻量编辑浮层,支持手动修改拼音和组词(localStorage 持久化,优先级:手动 > AI > 默认词库) | v3.0.1 |
| 52 | **导入格式增强** | 宽松输入支持:多音字强制指定、拼音数字声调(如 lv4)、组词自由输入;新增导入格式说明页面 import-guide.html | v3.0.1 |
| 53 | **macOS 启动脚本** | 启动Puppeteer.command,跨平台启动脚本补齐 macOS 支持 | v3.0.1 |

### 技术亮点

- **跨模块通信**:自定义事件 `calligraphy:history-updated`、`calligraphy:settings-updated`、`calligraphy:sidebar-updated`
- **接口契约层**:多 Agent 并行开发零冲突,所有跨模块传参遵循 `contracts/interfaces.js`
- **打印友好**:所有 UI 在 `@media print` 下隐藏,不影响 PDF 导出
- **localStorage 规范**:所有 key 使用 `calligraphy_` 前缀
- **PWA 更新提示**:`controllerchange` 监听 + 常驻 toast 引导刷新
- **真机调试通道**:`?printdebug=1` 注入页内日志浮层,hook console.warn/error
- **微信/QQ X5 检测**:检测内置浏览器拦截 `window.print()`,引导外部浏览器打开
- **多 Agent 协同**:全程使用 Trae CN IDE 多 Agent 并行开发,各版本有备份分支可回退

---

## CI/CD 自动部署

## CI/CD 自动部署

项目同时部署到 **Cloudflare Pages**(主)与 **GitHub Pages**(备),两者内容一致。

### GitHub Pages(`.github/workflows/deploy.yml`)

- **触发条件**:push 到 `main` 或 `retake` 分支,或手动 `workflow_dispatch`
- **构建流程**:`npm ci` → 校验字体 → `npm run build` → 上传 artifact → 部署到 Pages
- **部署环境**:`github-pages` environment
- **访问 URL**:https://lcfactorization.github.io/calligraphy-sheet-generator/

### Cloudflare Pages(主站)

- **接入方式**:**手动直接上传**(**未接入 Git 集成**)。实测该 Pages 项目的 `source` 为 `null`,
  push 代码**不会**触发 Cloudflare 构建 —— 必须手动部署。
- **生产分支**:`main`。`--branch` 必须填 `main`,否则只会生成**预览**部署而非生产部署。
- **部署命令**:`npx wrangler pages deploy dist --project-name=calligraphy-sheet-generator --branch=main`,
  需 `CLOUDFLARE_API_TOKEN`(权限 `Account → Cloudflare Pages → Edit`)。
  `functions/_middleware.js` 会随部署自动打包上传(Pages Functions),无需单独部署。
- **访问 URL**:https://calligraphy-sheet-generator.pages.dev/
- **访问统计配置**:见 [`analytics/README.md`](./analytics/README.md)
- **若想改为 push 自动部署**:在 Cloudflare 仪表盘为该 Pages 项目接入 Git 仓库,
  Build command 填 `npm run build`、输出目录 `dist`。字体已入库,**不需要**任何字体步骤。

### 字体处理(重要)

4 个 woff2 字体**随仓库分发**,CI 不做任何下载或格式转换:

| 字体 | 文件 | 来源 | 协议 |
|:-----|:-----|:-----|:-----|
| 霞鹜文楷 Regular | `LXGWWenKai-Regular.woff2` | lxgw/LxgwWenKai releases | SIL OFL 1.1 |
| 霞鹜文楷 Light | `LXGWWenKai-Light.woff2` | lxgw/LxgwWenKai releases | SIL OFL 1.1 |
| 思源宋体 SC | `SourceHanSerifSC-Regular.woff2` | adobe-fonts/source-han-serif releases (2.002R) | SIL OFL 1.1 |
| 文鼎楷体(TW-Kai) | `TW-Kai.woff2` | ⚠ 上游已失效,见下 | 见 `ARPHICPL.TXT` |
| TeX Gyre Adventor(拼音字体) | base64 内嵌于 `fontManager.js` | — | GUST |

> [!WARNING]
> **`TW-Kai.woff2` 的公开上游已不存在**(`anthonyfok/TW-Kai` 仓库已被删除,原下载链接实测返回 404)。
> 本仓库中的副本即唯一来源,请勿删除。若误删,用 `git checkout -- public/fonts/` 恢复。

> [!NOTE]
> v3.0.4–v3.0.5 期间字体曾由 `scripts/download-fonts.sh` 在 CI 中下载并转 woff2,该方式已废弃:
> `pip3 install fonttools` 在 GitHub 的 Ubuntu 24.04 runner 上触发 PEP 668 而失败,叠加 TW-Kai 上游 404,
> 使构建在 `set -e` 下中断 —— 2026-08-15 之后的所有部署因此均未生效(线上长期停在 v3.0.3)。
> 详见 [CHANGELOG](./CHANGELOG.md)。

### 字体校验

```bash
bash scripts/verify-fonts.sh      # 校验 4 个字体存在、文件头为 wOF2、体积合理
```

CI 中该步骤会在字体缺失或损坏时**直接失败**,避免静默发布一个没有字体的站点。

### 本地开发

仓库已包含全部字体,`npm install && npm run dev` 即可,无需额外准备字体。

---

## 方案一:浏览器直接打印(推荐,全平台)

### 适用场景
- 日常使用,快速生成字帖 PDF
- 跨平台:Windows / Linux / Android / macOS / HarmonyOS
- 无需安装任何额外软件

### 使用步骤
1. 打开应用,任选一种:
   - **双击 `字帖生成器.html`**(离线即用,无需 Node;首次加载需读取约 16 MB 离线笔画数据,启动器会显示进度)
   - 在线版(Cloudflare Pages / GitHub Pages)
   - 本地开发:`npm run dev`
   - 本地已构建:`npm run build` 后双击 `dist/index.html`
2. 在文本框输入要练习的文字(支持中文、拼音自动标注)
3. 选择汉字字体、网格类型、颜色预设等选项
4. 点击「生成字帖」按钮
5. 点击右下角打印按钮
6. 在弹出的打印窗口中,选择目标打印机为「另存为PDF」或「Microsoft Print to PDF」
7. 点击打印,保存 PDF 文件

### PDF 质量保证
- 矢量图形:浏览器打印引擎生成矢量 PDF,放大不失真
- 文字可选择复制:所有文字以文本形式嵌入,非光栅化图片
- 字体完整嵌入:拼音字体(base64 内嵌)+ 汉字字体(FontFace API 加载)确保 PDF 中字体正确显示
- 字体加载验证:打印前自动验证关键字体是否就绪,未就绪时自动重试等待

### 打印参数设置建议

| 参数 | 建议值 |
|------|--------|
| 目标打印机 | 另存为PDF / Microsoft Print to PDF |
| 页面大小 | A4 |
| 边距 | 默认 或 自定义(上下左右10mm) |
| 缩放 | 100% |
| 页眉页脚 | 根据需要开启 |
| 背景图形 | 勾选(确保网格线显示) |

### 移动端使用
- 手机/平板浏览器打开在线版
- 支持 PWA 安装到主屏,离线可用
- 首次访问自动弹出 18 步引导(v3.0.0)
- 微信/QQ 内置浏览器会引导跳转外部浏览器打印

---

## 方案二:Puppeteer 命令行生成(桌面端自动化)

### 适用场景
- 批量生成字帖 PDF
- 需要自动化集成(如定时生成、脚本调用)
- 桌面端 Windows / Linux / macOS
- 需要精确控制 PDF 参数(页眉页脚、页码、页面格式等)

### 环境要求
- **Node.js** v18 或更高版本
- 首次运行需安装 Puppeteer(会自动下载 Chromium,约 200MB)

### 安装步骤

```bash
cd distribution
npm install
```

> 如果 Chromium 下载失败,可手动安装:
> ```bash
> npx puppeteer browsers install chrome
> ```

### 启动方式

**方式 A:一键启动脚本(推荐)**

- Windows:双击 `启动Puppeteer.bat`
- macOS/Linux:在终端执行 `./启动Puppeteer.sh`(首次需 `chmod +x`)

脚本会自动三步检查:Node.js → dist 构建产物 → Puppeteer,缺则自动构建安装。

**方式 B:命令行直接启动**

```bash
node puppeteer-server.cjs    # 启动 HTTP 服务 http://localhost:3000
```

启动后浏览器自动打开,点击紫色 Puppeteer 按钮一键生成矢量 PDF。

### Puppeteer 脚本参数

```bash
# 直接指定文本
node puppeteer-pdf.cjs --text "床前明月光,疑是地上霜"

# 从文件读取文本
node puppeteer-pdf.cjs --input poem.txt --output 我的字帖.pdf

# 指定字体和页面格式
node puppeteer-pdf.cjs -t "静夜思" --font 思源宋体 --format a3 --landscape
```

完整参数请执行 `node puppeteer-pdf.cjs --help` 查看。

### 可选字体

| 字体名称 | CSS 字体族 | 开源协议 |
|----------|-----------|----------|
| 霞鹜文楷 | LXGWWenKai | SIL OFL 1.1 |
| 霞鹜文楷 Light | LXGWWenKaiLight | SIL OFL 1.1 |
| 思源宋体 | SourceHanSerifSC | SIL OFL 1.1 |
| 文鼎楷体(默认) | TW-Kai | ARPH 公共许可证 |
| TeX Gyre Adventor(拼音字体) | TeXGyreAdventor | GUST 字体许可证 |

### Puppeteer 方案 PDF 特点
- 矢量 PDF:Chromium PDF 引擎生成,与浏览器打印相同质量
- 文字可选择复制:所有文本以矢量文字形式嵌入
- 字体完整嵌入:拼音字体(base64)+ 汉字字体(FontFace)均嵌入 PDF
- 页眉页脚支持:可自定义页眉页脚文本和页码
- 批量自动化:可脚本调用,支持批量生成
- 网格设置同步:导出尊重当前网格类型和颜色预设(v2.6.0+)

---

## 添加自定义字体

1. 在浏览器界面中点击字体下拉框旁的上传按钮(图标-only,悬停显示说明)
2. 选择本地字体文件(.ttf / .otf / .woff / .woff2)
3. 字体自动加载并添加到下拉框
4. 也可手动编辑 `src/modules/fontManager.js` 的 `FONT_LIST` 数组添加内置字体

---

## 两种方案对比

| 特性 | 浏览器打印 | Puppeteer 脚本 |
|------|-----------|--------------|
| **矢量 PDF** | 是 | 是 |
| **文字可选择** | 是 | 是 |
| **字体嵌入** | 是 | 是 |
| **Windows** | 是 | 是 |
| **Linux** | 是 | 是 |
| **Android/HarmonyOS** | 是 | 否 |
| **macOS** | 是 | 是 |
| **无需安装** | 是 | 否(需 Node.js) |
| **批量生成** | 否 | 是 |
| **自动化集成** | 否 | 是 |
| **页眉页脚** | 浏览器设置 | 命令行控制 |
| **使用难度** | 简单 | 需命令行基础 |

---

## 常见问题

### Q: PDF 中字体显示不正确?
**A:**
- 浏览器方案:确保打印前等待"正在加载字体"提示消失,字体加载完成后才打印
- Puppeteer 方案:脚本已内置字体加载验证和重试机制

### Q: 移动端无法生成 PDF?
**A:** 移动端浏览器支持打印为 PDF。打开在线版 → 生成字帖 → 点击打印按钮 → 在打印界面选择"保存为 PDF"。v2.9.0 起采用 iframe 静态文档架构,根治了页眉页脚缺失问题。

### Q: 微信/QQ 内置浏览器点打印没反应?
**A:** 微信/QQ 内置浏览器(X5 内核)拦截 `window.print()`。项目会自动检测并提示:点击右上角「⋯」→「在浏览器中打开」→ 在新浏览器中再点打印按钮。

### Q: Puppeteer 安装失败?
**A:**
```bash
# 方法1:使用淘宝镜像
PUPPETEER_DOWNLOAD_BASE_URL=https://cdn.npmmirror.com/binaries/chrome-for-testing npm install

# 方法2:手动下载 Chromium
npx puppeteer browsers install chrome
```

### Q: 如何在服务器上批量生成字帖?
**A:** 使用 Puppeteer 方案,编写 Shell/Python 脚本循环调用:
```bash
for poem in *.txt; do
  node puppeteer-pdf.cjs --input "$poem" --output "${poem%.txt}.pdf"
done
```

### Q: Dark 模式下范字看不见?
**A:** v2.9.7 已修复。SVG 范字改用 `currentColor`,Dark 模式下自动反色为浅色,打印时由 `print.css` 强制黑色。

---

## 技术说明

### 为什么 Puppeteer 不能嵌入 HTML?
Puppeteer 是 Node.js 服务端工具,需要:
1. Node.js 运行时(浏览器中没有 `require()`)
2. 独立 Chromium 进程(浏览器无法启动其他进程)
3. 约 200MB 的 Chromium 二进制文件

但浏览器 `window.print()` 和 Puppeteer `page.pdf()` 使用**同一个 Chromium PDF 引擎**,输出质量完全相同。

### 拼音字体为什么用 base64 内嵌?
- 拼音字体(TeXGyreAdventor)是关键字体,必须保证 100% 可用
- base64 内嵌避免了文件路径依赖问题
- 在打印窗口和 Puppeteer 中都能正确加载

### 字体加载验证机制
打印前会自动验证:
1. 每个字体 5 秒超时加载
2. 关键字体(拼音+汉字)`document.fonts.check()` 验证
3. 验证失败时自动重试等待 3 秒
4. 控制台输出加载状态日志

### 启动脚本编码机制

Windows 系统的 cmd.exe 默认使用 GBK(代码页 936)编码读取批处理文件,但项目文件使用 UTF-8 编码。`启动Puppeteer.bat` 通过 `chcp 65001 >nul` 切换到 UTF-8 代码页,复杂逻辑委托给 `启动Puppeteer.ps1`。PowerShell 脚本内部设置 `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`。Linux/macOS 脚本使用标准 bash 语法,无编码问题。

---

## 许可证

项目源码采用 **MIT + NO CLAUDE License (MITNC-1.0)** — 基于 MIT 条款，授予所有人（除 Anthropic, PBC 及其关联方/代表其行为的模型与工具，含 Claude、Claude Code、ClaudeBot 等外）使用、复制、修改、合并、发布、分发、再许可和销售的权利；同时明确保留针对 Anthropic 的文本与数据挖掘权利（含 EU DSM 指令第 4(3) 条）。全文见 [LICENSE](./LICENSE)。

⚠️ **第三方资产不适用 MITNC-1.0**：本仓库分发的中文笔画数据与文鼎楷体（TW-Kai）字体采用
**ARPHIC PUBLIC LICENSE**，其完整许可文本见 [ARPHICPL.TXT](./ARPHICPL.TXT)（须原样保留）。
其余内联库与字体的许可清单见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。

### 商业字体声明

本仓库**不分发、也不默认引用**任何需要单独商业授权的字体。
如需使用商业字体，请自行取得授权后通过界面的「添加字体」或 `--font-file` 参数加载。

## 隐私

- 本地运行时**零网络上报**；输入内容与 API Key 只保存在您自己的浏览器中。
- 在线版本收集的信息、用途与退出方式见 [PRIVACY.md](./PRIVACY.md)。
- v3.0.5 起，访问统计**不再存储原始 IP、完整 User-Agent 与城市**（改为带密钥哈希的访客标识）。

## 致谢

- [pinyin-pro](https://github.com/zh-lx/pinyin-pro) — 拼音转换库
- [hanzi-writer](https://github.com/chanind/hanzi-writer) — 汉字笔顺动画
- [hanzi-writer-data](https://github.com/chanind/hanzi-writer-data) / [Make Me A Hanzi](https://github.com/skishore/makemeahanzi) — 笔画数据（Arphic Public License）
- [Arphic Technology](http://www.arphic.com/) — 原始字体数据的版权持有者
- [cnchar](https://github.com/zh-lx/cnchar) — 中文汉字处理库
- [fflate](https://github.com/101arrowz/fflate) — gzip 解压
- [jsPDF](https://github.com/parallax/jsPDF) / [svg2pdf.js](https://github.com/yWorks/svg2pdf.js) — PDF 导出
- [Puppeteer](https://github.com/puppeteer/puppeteer) — 无头 Chrome 控制库
- [TeX Gyre Adventor](http://www.gust.org.pl/projects/e-foundry/tex-gyre/) — 拼音字体
- [霞鹜文楷 LXGW WenKai](https://github.com/lxgw/LxgwWenKai) / [思源宋体](https://github.com/adobe-fonts/source-han-serif) — 开源中文字体
- [Vite](https://vitejs.dev/) — 现代前端构建工具
- [Tailwind CSS](https://tailwindcss.com/) — 实用优先的 CSS 框架
- [Trae CN IDE](https://trae.cn/) — AI 辅助开发环境,全程多 Agent 协同开发
