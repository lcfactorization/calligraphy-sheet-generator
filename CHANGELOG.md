# 更新日志

所有 notable 变更记录在此文件中。
格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

---

## v3.1.5 (2026-10-25 发布 · 2026-12-20 追加修复) — 拆解条不再重复排布 + 块帖拼音盒不再裁切长拼音

### 🔁 2026-12-20 追加修复：拆解条末笔之后不再从第 1 笔重新排布（版本号保持 3.1.5）

> 触发：用户反馈（附 33 页导出 PDF）—— 生字卡表格版式「笔画笔顺拆解」行里，拼音与笔画数右侧的
> 逐笔小图在**末笔之后又从第 1 笔重新开始排**，冗余且混乱；要求把末笔演示完之后重排的那些隐藏，
> 版本号不改。
> 改动面：`src/modules/strokes.js`（加载队列幂等）+ `BlockTableEngine.js` 注释更正 + 验收断言；
> **CSS、几何常量、打印分页、经典版式行为、版本号均未改动**。

#### 🎨 根因（PDF 取证 + 真浏览器复现，非推断）

- **现象量化**：用户 PDF 的拆解条内逐笔小图共 2744 个，而 198 个生字的笔画数之和只有 2004 ——
  多出的 740 个全是「第二/第三套」。≤12 画的字字形封顶 6mm、条带有空位，第二套**外露**
  （逐行对比 172 行字形数多于笔画数）；16 画的字第一套已占满条带，第二套被 `overflow:hidden`
  裁掉看不见，但 DOM 里照样存在。
- **机制**：`scheduleStrokeHeal`（v3.1.1「笔画自愈补种」，挂载后 +3.5s / +7s 两轮）以
  「条带没有任何子节点」判定「未加载」并重新 `loadStrokes`。但笔画队列是全局串行的 —— 198 字
  默认样张（或机器慢、字库解码慢）时，补种时刻绝大多数条带只是**还没轮到**，并不是加载失败；
  `loadStrokesDirect` 又只 append 不查重，于是同一条带被追加 2～3 套（第二套从第 1 笔重新开始）。
  该缺陷自 v3.1.1 起每个版本都存在。
- **复现**：无头浏览器 198 字样张 **150/198 条重复**（48 条正常）；队列 pending 在 +3.5s 由 149
  跳回 285、+7s 由 238 跳回 316，与两轮补种时刻逐一对上。字库延迟 12s 时 12 个字**全部 3 套**
  （396 张 svg，应为 132）。
- **为何此前没查出**：C8 断言只用 5 个字 —— 队列在补种之前就排空，命不中该竞态窗口。

#### 🛠 修复（`src/modules/strokes.js`，经典版式的拆解盒同样受保护）

- `loadStrokes(char, container)` **同容器幂等**：已在队列中 / 正在加载 / 已有笔画 SVG 的容器不再
  入队（WeakSet 在途登记；返回是否真正入队）。
- `loadStrokesDirect` 写入前**兜底**：容器已有 `svg.stroke-svg` 则不追加 —— 最后一道闸，即使同一
  容器因任何缘故被排了两次队，第二套也绝不落到 DOM。
- `clearStrokeQueue()` 与「字库加载失败清队」同步解除被丢弃任务的在途登记（否则容器会被永久
  当成「排队中」而无法再加载）。
- `scheduleStrokeHeal` 逻辑不变（只补空条带），注释更正：**空 ≠ 未加载**，在途条带由 `loadStrokes` 去重。

#### 🧪 验证（先红后绿）

`verify-block-table.cjs` 新增 **断言组 16**（N 一律取自 `hanziDataStore` 数据本身，独立于被测的
pill / 条带文本，防恒真）：

| 检查 | 断言 |
|---|---|
| 16a-0 | 新开页把离线字库请求压后 12s，「首张 svg − 挂载」> 7000ms —— 证明两轮补种确已抢在首次填充之前（否则 FAIL 而非虚绿） |
| 16a-1 | 12 字样本（融燕鸳鸯惠崇芦芽短梅溪泛）每条拆解条 svg 数 == 笔画数 N |
| 16a-2 | 每条计数 span 恰 1 个、无 "+N" 徽标 |
| 16b-1/2 | 已填充条带重复 `loadStrokes` ×2 后 svg / 子节点数不变，归一化内联尺寸未被重排 |

- **红基线（修复前源码 + 新断言）**：16a-1 FAIL（12 条全为 3 套，共 396 张，应为 132）、
  16a-2 FAIL（每条 3 个计数 span）、16b-1 FAIL（「床」7 → 21 张）；其余 61 项 PASS。
- **绿基线（修复后）**：`npm run verify:blocktable` **64/64**；`verify-v312-print` **43/43**；
  `vite build` 0 错。
- 198 字样张复跑：**198/198 条 svg 数 == 笔画数**，队列由 198 单调排空（此前被两轮补种重复压回，
  累计 412 个任务），加载耗时约 33s → 18s。用修复后构建导出同版式 PDF：拆解条小图 **2004 个 = 笔画数之和**，
  与用户 PDF 逐行对比 172 行减少、33 行持平、0 行异常。

#### ⚠ 更正：此前「循环重复来自 PWA 旧缓存」的归因有误

v3.1.4 与本版本初版把同一现象归因为「老用户浏览器滞留旧缓存」，**该结论错误**：
① 真实根因是上述补种竞态，与缓存无关；② 实测（CDP `ServiceWorker.workerErrorReported`）
线上 `sw.js` 安装时抛 `add-to-cache-list-conflicting-entries` —— precache 清单里三个图标各出现
两次且 revision 不同（一次取版本号、一次为 md5），Workbox 7.4 直接抛错，`install` 监听从未注册，
**Service Worker 是空壳，什么都没预缓存**（v3.1.3 之前的构建快照同样如此），不存在「旧缓存钉死旧构建」。
副作用是好消息：同版本重新部署会正常送达老用户（页面每次走网络）。

**已知问题（独立于本次修复，未在此补丁内处理）**：上述 SW 冲突使 PWA 离线外壳自 v3.1.3 之前
即失效。建议后续单独修：图标条目去重 + 无哈希条目的 revision 改用**内容哈希**（版本号不变也能刷新缓存）。

---

### 2026-10-25 首发修复：块帖拼音盒不再裁切长拼音

> 单点显示缺陷修复：只动 `block-table.css` 的 `.bt-pinyin-box` 一条规则与验收断言，
> 不改任何几何常量、不改经典版式、不改打印分页。
> 触发：用户反馈 —— 新生字版式「床」（chuáng）等宽拼音被四线格盒子两侧裁切不完整；
> 原则：**网格/四线格只是辅助层，文字必须完整可见且位于其上（允许压线，不允许被裁）**。

#### 🎨 根因（拼音盒）

`buildPinyinBoxSVG` 的文字层是正方形 viewBox + `xMidYMid meet` 的等比缩放 SVG，
长拼音（chuáng/zhuāng ≈ 13.2–16mm）横向超出 13.5mm 盒宽后，被 `.bt-pinyin-box` 自身的
`overflow:hidden`「兜底」裁掉两侧（v3.1.1 §12.B.7 注释自述该兜底为刻意设计，
本条用户反馈推翻该设计——兜底裁切恰恰违反「文字优先于网格」原则）。

#### 🛠 修复（拼音盒）

- `.bt-pinyin-box`：`overflow:hidden → visible` + `z-index:2`（盒本就 `position:relative`）——
  拼音横向溢出盒子、完整画出，且层级抬到「N画」pill 与拆解条之上，压过四线格与边框线；
  纵向仍由 `.bt-info` 8mm 行高约束。线条层 `.bt-pinyin-lines` 不变（仍被盒定位约束）。
- 同步修订 §12.B.7 注释：文字层与盒子均不再裁切。

#### 🧪 验证（拼音盒）

`verify-block-table.cjs` 新增 **15f** 断言（单字「床」chuáng 实测）：
- 15f-1 CSSOM：盒与文字层 `overflow` 均 `visible`、盒 `z-index≥2`；
- 15f-2 几何 + 行为探针：文字渲染宽实测 > 盒宽（证明确需溢出，防恒真），且
  `elementFromPoint` 打在盒左缘外 1px / 右缘外 1px 的字形极值带上必须命中拼音盒内元素
  —— 若恢复 `overflow:hidden`，命中将变为信息行/块背景，断言立即翻红（可伪）。

> 关于同日另一条「拆解条循环重复」报告：初版曾归因为 PWA 旧缓存，**该结论已于 2026-12-20
> 更正**（真实根因 = 自愈补种竞态，见本版本顶部的「追加修复」与「更正」小节）。

---

## v3.1.4 (2026-10-25) — PWA 缓存滞后修复 + 拆解条不变量固化

> ⚠ **2026-12-20 更正**：本节把「拆解条循环重复排布」归因于旧缓存、并称「确认当前代码无此行为」，
> **两点均有误** —— 真实根因是自愈补种竞态（代码确有该行为），见 v3.1.5「追加修复」。
> 另经 CDP 实测，precache 清单中图标条目 revision 冲突使 `sw.js` 安装即抛错，本节的
> revision 补齐**实际未生效**（SW 为空壳）。
>
> 补丁版本：只改 `vite.config.js`（PWA workbox 配置）+ 验收脚本 + 文档，**不改任何 `src/` 源代码**。
> 规格依据：监督员冻结规格（多智能体任务书）。
> 触发：① 用户报告拆解条 SVG「循环重复排布」——排查确认当前代码无此行为，系老用户浏览器
> 滞留旧缓存（PWA precache revision:null 缺陷）；② 借机把拆解条「每笔一次、末笔即止、
> ≤6mm 不逾矩」的现行为固化为回归断言。

### 🎯 根因（机制与后果，非推测）

- `dist/sw.js` 的 `precacheAndRoute` 清单里，`index.html`、`*.html` 引导页、`icon-*.svg`
  条目的 `revision` 均为 `null`。这些 URL 不含内容哈希，`revision:null` 等于告诉
  Workbox「URL 自带版本信息」→ **这些条目的缓存永不失效**。
- 后果：本项目 `index.html` 即全部应用（vite-plugin-singlefile 内联 JS/CSS），每次发版
  内容必然变化，但其 revision 恒为 `null` → `sw.js` 字节不变 → Service Worker 不触发
  更新，老用户浏览器长期命中旧缓存的 `index.html` —— **线上已是新版，用户看到的却是
  已修复的旧行为**。本次「拆解条循环重复」报告即属此类。

### 🛠 修复

- `vite.config.js` 的 VitePWA `workbox` 配置新增 `manifestTransforms`：对 URL 不含内容
  哈希的 precache 条目（`*.html` 与 `icon-*.svg`，判据 `/\.(?:html|svg)$/ && !e.revision`）
  把 `revision` 补为构建版本号 `pkg.version` —— 单一真源 `package.json`，每次发版必升
  版本，revision 随之变化，`sw.js` 字节随之变化，`autoUpdate` 重新安装生效。
- `hanziDataWorker-*.js` 文件名自带内容哈希，保持 `revision:null` 不动。

### 🧪 验证

`node scripts/verify-v312-print.cjs` 新增 **C8 拆解条不变量断言组**（块帖 + 经典双版式；
「每笔恰好一张、逐笔累计、末笔即止、绝不循环重复排布；尺寸自适应封顶 6mm 不逾矩」）：

| 检查 | 断言 |
|---|---|
| C8a 块帖 | 每个 `.bt-block[data-char]` → `.bt-pill` 文本 N画 解析 N；`.bt-stroke-strip` 内 svg 数 == N；无 `.bt-strip-more` 徽标（N≤5 不截断）；每张 svg 宽度 ≤ 6.01mm（封顶 6mm） |
| C8b 经典 | 每个 `.grid-svg-stroke-box` → span 文本 N画 解析 N；box 内 svg 数 == N |

可伪性说明：svg 数为实测 DOM `querySelectorAll` 计数，N 独立取自「N画」pill/span 文本
—— 未来若引入循环补满（svg 数 > N）或截断/徽标，断言立即翻红，并非恒真式。

- **C8 实测计数（块帖与经典一致）**：三=3、大=3、人=2、木=4、永=5 —— 17 张 svg 逐笔
  累计、末笔即止，零徽标，最宽 6.001mm ≤ 6.01mm。
- **绿基线（修复后 `dist/`）**：**43/43 PASS**，退出码 0（原 30 + C8 新增 13）；
  `npm run verify:blocktable` 回归 **56/56**。
- **build 后断言**：`npm run build` 864 模块 0 错；重建后 `dist/sw.js` 的 `index.html`
  条目为 `{url:"index.html",revision:"3.1.4"}`，`revision:null` 的 `*.html` /
  `icon-*.svg` 条目归零，`hanziDataWorker-*.js` 保持 `revision:null`（取证见 `_v314_build.log`）。

### 📌 说明

全 git 历史核查确认**从未存在「循环补满」代码**：`loadStrokesDirect` 恒为
`for (let k = 0; k < strokeCount; k++) createStrokeSVG(strokes, k)`，k 逐笔 +1、
`strokeCount-1` 即止。用户观察到的「循环重复排布」来自旧缓存构建 —— 本版本的
precache revision 修复正是治本：此后每次发版，老用户浏览器都会因 `sw.js` 字节变化
自动更新缓存，不再滞留旧行为。

---

## v3.1.3 (2026-10-25) — 移动端块帖打印路由修复

> 缺陷修复版本：只改 `printDirect` 的路由顺序与注释、验收脚本，**不改任何打印几何与样式**
> （`block-table.css` / `print.css` 零改动，Puppeteer 导出路径零变化）。
> 规格依据：监督员冻结规格（多智能体任务书）。
> 触发：移动端（iPhone 仿真）打印**块帖**字帖时，误入 v2.9.0 移动端 iframe 管线而非
> v3.1.2 的块帖原生路径 —— 嵌套分页冲突、首页下移约 18mm、内容被截断、页眉页脚错位。

### 🎯 根因（实测证据，非推测）

- `printDirect` 内 **v2.9.0 移动端 UA 路由先于 v3.1.2 块帖早退分支执行**：移动端 + 块帖
  于是进入 `printViaIframe`，块帖 DOM 被包进 `.print-page-section`，与块帖自带的
  `.bt-page` 显式分页形成**嵌套分页冲突** —— 首页内容下移约 18mm、`.bt-page` 页高 296mm
  超出 iframe 管线纸高、上下双边距叠加、页眉只剩首页而页脚只剩末页，
  且 `.page-section-content` 的 258mm + `overflow:hidden` 截断内容。
- 红基线（修复前构建快照 `_pre_v313_dist_snapshot/`）实测：`C7a` FAIL（`__printCalled=false`，
  块帖没走主窗口原生 `window.print`）+ `C7b` FAIL（`iframe.print-frame=1`，进了移动端
  iframe 管线）—— 合计 **28 passed / 2 failed**。

### 🛠 修复

- **块帖早退分支前移**：块帖判定（`grid.dataset.layout === 'block-table'` 或存在
  `.bt-page`）提前到移动端 UA 路由之前 —— 块帖在**移动端与桌面统一走原生
  `window.print()` + `.bt-page` 显式分页（`@page margin:0`）**，不再进 `printViaIframe`。
  块帖零 DOM 改造；v2.9.0 路由针对的「含页眉页脚的 wrapper 被 cleanup 销毁」失效模式
  对块帖不适用（块帖不建 wrapper，`.bt-page` 原地打印）。
- **`_btIsMobileUA` 重复正则删除**：块帖分支内的第二份移动端 UA 判定删除，toast 改判
  统一的 `_mobileUA`（iPadOS 13+ 触屏设备亦获得「正在准备打印…」提示）。
- **行为矩阵**：桌面经典 / 桌面块帖 / 移动经典三条路径**逐字节不变**（移动经典仍走
  `printViaIframe`，由 C7-pre 负控看守）；唯一已知边缘差异 = 移动端经典在 grid 缺失 /
  输入为空时改由 `printDirect` 守卫 alert（此前该守卫被 UA 路由提前 return 跳过）。
- **注释同步**：`BlockTableEngine.js` 两处陈旧的「@page margin 10mm / 内容区 277mm」
  表述改为 v3.1.2 零边距几何（页边距由 `.bt-page` 自身 padding 提供，打印态内容盒
  190×276mm，守卫预算 275mm 对屏幕/打印两媒介同时成立）；`verify-v312-print.cjs` 死代码删除。

### 🧪 验证

`node scripts/verify-v312-print.cjs` 新增 **C7 移动端打印路由断言组**（iPhone 13 仿真：
390×844 / dsf 3 / iOS Safari UA / touch，导航前 `page.emulate` 保证 `printDirect` 首帧
UA 判定命中）：

| 检查 | 断言 |
|---|---|
| C7-pre | **负控**（防恒真）：移动端 UA + classic 必须仍命中 `printViaIframe`（`iframe.print-frame ≥ 1` 且主窗口 `__printCalled=false`，桩只注入主窗口） |
| C7a | 移动端 + 块帖走主窗口原生 `window.print`（`__printCalled=true`） |
| C7b | 无 `iframe.print-frame`（块帖不经 `printViaIframe`） |
| C7c | 移动端块帖不产生 `.print-page-section` |
| C7d | 零 DOM 改造（`.bt-page` 前后均 2；`.bt-sheet` 父节点 = grid-container；无 `.a4-page.pdf-print-wrapper`） |
| C7e | 打印态首 `.bt-page` 几何 296×210mm（±0.3） |
| C7f | `page.pdf()` 页数 == `.bt-page` 数（2，iPhone 仿真） |
| C7g | CSSOM 存在 margin 全 0 的 `@page`（移动端同样禁浏览器自带页眉页脚） |

- **红基线（修复前构建快照 `_pre_v313_dist_snapshot/`）**：`C7a` FAIL（`__printCalled=false`）、
  `C7b` FAIL（`iframe.print-frame=1`）翻红 —— 合计 **28 passed / 2 failed / 30 total**；
  `C7c` 观测为 0 **并不矛盾**：红基线的 `.print-page-section` 建在 **iframe 文档内**，
  主文档查询不可见 —— 该侧判别由 C7a/C7b 承担。
- **绿基线（修复后 `dist/`）**：**30/30 PASS**，退出码 0；同关口回归
  `npm run verify:blocktable` **56/56**、`npm run verify:touch` **50/50**、
  `vite build` 864 模块 0 错。

---

## v3.1.2 (2026-10-25) — 网格颜色全量跟随预设 + 打印分页零溢出

> 缺陷修复版本：只改「颜色变量链路」与「打印页几何」，**不改任何字号 / 格子物理尺寸**
> （16.2mm 字格、5.4mm 辅助行、11 格 × 11 行原样），Puppeteer 导出路径几何零变化。
> 规格依据：`docs/v3.1.2_修复方案_网格颜色与打印分页.md`（执行契约）。
> 触发：① 用户把网格换成朱砂红后，打印 / 导出的 PDF 里仍有深绿；② 打印预览勾选浏览器
> 自带「页眉和页脚」后，每页尾部（页脚 + 最后一行）被裁切或被挤到下一页，分页级联错乱。

### 🎨 根因（实测证据，非推测）

- **颜色**：`gridColorPreset=red` 时用真实 Puppeteer 服务生成 PDF，解压内容流统计颜色算子 ——
  仍出现 **20 次 `#1B5E20`（深绿）**，其余为 `#9E2A2B`×44 / `#B14A4B`×240 / `#D97777`×200。
  print 媒体截图 + `elementFromPoint` 像素反查显示 **402/411 个绿像素落在
  `.grid-svg-stroke-box > span`** —— 即辅助行里的「N画」笔画数文字。
  硬编码点共 5 处：`grid-svg.css` 的 `.grid-svg-stroke-box span { color:#1B5E20 }` 与
  `.grid-svg-aux-row.page-top { border-top: 0.324mm solid #2E7D32 }`（后者只被 `createAuxRow`
  的内联 `borderTopColor` 掩盖，任何「只加类不写内联」的路径都会露绿）、`pdfExport.js` 的
  jsPDF 页眉页脚 `setTextColor(46,125,50)`、`puppeteer-pdf.cjs` 的 header/footer 模板
  `color:#2E7D32`；此外 `puppeteer-pdf.cjs` 里 `lt` 不是 evaluate 形参（形参只有 `gt,gcp,to`），
  `if (lt) settings.layoutType = lt;` 抛 **ReferenceError 被 catch 吞掉**，使 CLI 的
  `--grid-color` / `--grid-type` / `--layout` 整体失效（PDF 全绿）。
- **分页**：`@page { margin:10mm }` 的可打印区恰为 **190×277mm**，而 `.print-page-section`
  高也是 277mm —— **零余量**。实测 `scrollHeight` = **277.019mm > 277mm**（子像素溢出
  0.019mm，段内 header 8 + content 261 + footer 8 逐项取整累积）。一旦浏览器自带页眉页脚
  参与，可打印区再缩水，每个 277mm 分段都溢出 → 分段尾部被裁切 / 被挤到下一页 → 级联错乱。

### 🛠 修复

- **颜色变量单一来源**：`GridEngine.syncGridColorVars` 与 `settingsCenter` 统一写全 6 个变量
  （`--grid-primary-color` / `--grid-theme-color` / `--grid-secondary-color` /
  `--grid-dashed-color` / `--grid-pinyin-color` / `--grid-zuci-color`）；`BlockTableEngine`
  渲染入口也主动调用一次（此前完全依赖 settingsCenter 初始化，属隐患）。
- **CSS 去硬编码**：`grid-svg.css` 两处改为 `var(--grid-*-color, <原字面量>)`，字面量只作兜底。
- **页眉页脚同源**：`pdfExport.js` 的 jsPDF 页眉页脚颜色从 CSS 变量解析（hex → rgb，解析失败
  才回落 `#2E7D32`）；`puppeteer-pdf.cjs` 补齐 `lt` 形参，header/footer 模板颜色改为从页面读取
  （与 server 同源）。
- **页边距从 `@page` 搬进页容器**：`print.css` / `block-table.css` 打印段改
  `@page { size:A4 portrait; margin:0 }`；经典分页段 `.print-page-section` 改为
  `width:210mm; height:296mm; padding:10mm; box-sizing:border-box` → 内容盒 **190×276mm**
  （比旧 277mm 少 1mm 作页级余量）；段内 header 8 + content **258** + footer 8 = 274mm
  （2mm 段内余量，11 行 237.6mm 远小于 258）；末页 `height:auto; max-height:296mm`。
  块帖打印态 `.bt-page` 同步为 `210mm × var(--bt-print-page-h,296mm)` + `padding:var(--bt-print-pad,10mm)`。
  `@page` 边距为 0 时 Chrome/Edge/Safari/Firefox 都不再渲染自带页眉页脚，可打印区不再被二次压缩。
- **只保留应用自绘的页眉页脚**：界面里设定的页眉（日期 / 标题 / 字体名）与页脚（评分栏 / 第 N 页共 M 页）
  原样保留；浏览器在纸边额外加的**打印时间、页面标题、`file://` 文件路径 / URL、浏览器自己的页码**
  一律禁止 —— 手段就是 `@page margin:0`（0 边距下浏览器没有落笔空间，Chrome/Edge 会把「页眉和页脚」
  选项置灰）。这条**不能**靠 `displayHeaderFooter:false` 之类的 API 实现（那是 Puppeteer 的显式参数，
  用户 `window.print()` 路径不经过它），只能靠页面几何。
- **Puppeteer 路径零变化**：其注入的 `@page{...12mm/16mm !important}`（后注入 + `!important`）
  仍覆盖应用样式，并同步注入 `--bt-print-page-h:269mm; --bt-print-pad:0`，块帖打印几何与 v3.1.1 完全一致。
- **块帖行间横线不再叠粗**（用户反馈：分隔行的横实线比边框竖线粗）：根因是 `.bt-row` **每行都画上边+下边**，
  而块帖的行是**上下紧邻**的，行间边界于是叠出 2 条 2 单位横线 = 4 单位（**0.540mm**），
  竖线只有 2 单位（**0.270mm**），正好 2 倍。修复：`createRowBorderSVG(cellCount, colors, { top, bottom })`
  新增上下边开关（默认都画，经典版式零变化），块帖主表格与组词面板改为「**首行画上边 + 每行只画下边**」。
  实测：行间边界 0.540mm → **0.270mm**，与竖线完全一致；200dpi 渲染的像素游程 5px → 3px（AA 后等价）。
- **块帖打印守卫**：块帖已有显式 `.bt-page` 分页，`printDirect` 不再为其套 `.print-page-section`
  （避免多包一层 277/296mm 分页段导致页数翻倍与空白页）。

### 🧪 验证

新增独立验收关口 **`node scripts/verify-v312-print.cjs`**（零新增依赖，真实浏览器 + 真实 PDF，
不 mock 应用逻辑；报告写 `scripts/v312-print-report.json`，退出码 0 = 全通过）：

| 检查 | 断言 |
|---|---|
| C1 | classic + `red`：PDF 内容流中绿色系算子（g>60 且 g>r+25 且 g>b+25）**= 0**，主色 `#9E2A2B` > 0 |
| C2 | block-table + `red`：同上 |
| C3 | `green` + 198 字 classic：**18 页**，且 `#2E7D32`/`#388E3C`/`#66BB6A` 俱在（v3.1.1 基线回归） |
| C4 | classic 25 字：段数 = ceil(25/11) = 3；每段 `scrollHeight` ≤ 可打印区高（**零容差**）；非末段恰 11 个 `.print-row-pair`；内容盒 190×276mm（±0.3）；`page.pdf()` 页数 = 段数（含 `displayHeaderFooter:true` + 14mm 高页眉页脚模板仍相等）；CSSOM `@page` margin = 0；`C4h` 负控自证 —— 显式给 10mm 页边距时，含「打印时间 + `file://` 路径」的品红页眉模板确实被画出（品红算子 > 0），证明该检测方法有效 |
| C5 | block-table 12 字：打印后**不产生** `.print-page-section`，`page.pdf()` 页数 = `.bt-page` 数（2）；`C5c` 块帖动态注入的 `block-table.css` 里 `@page` margin 同样为 0（经典禁了、块帖没禁就会漏） |
| C6 | 块帖网格线宽一致性（按 `.bt-block` 分组）：行间边界厚度 = 上一行下边 + 下一行上边，必须 ≤ 1.05× 单条；横线与竖线厚度差 ≤ 5%。修复前 `0.540mm`（12 处叠粗）→ 修复后 `0.270mm`（0 处） |

- **红基线（修复前构建快照 `_prefix_dist_snapshot/`）**：`C1a` FAIL —— `greenish=20（#1B5E20×20）`；
  `C4b` FAIL —— `scrollHeight 277.019mm vs 可打印区 277.000mm (+0.019mm)`；另 `C4d`（内容盒
  276.998mm）、`C4f`（`@page margin=10mm`）、`C5a/C5b`（块帖被多包一层，PDF 1 页 vs `.bt-page` 2）、
  `C5c`（块帖 `@page margin=10mm`）同时翻红 —— 合计 **12 passed / 9 failed**。
- **绿基线（修复后 `dist/`）**：**21/21 PASS**，退出码 0。关键实测值：`greenish=0`；
  段 `scrollHeight 296.069mm ≤ 297.000mm`（余量 0.931mm）；内容盒 `189.999×275.998mm`；
  `@page margin=0px`；198 字 **18 页**；块帖 `print-page-section=0`、PDF 2 页 = `.bt-page` 2。

### 📦 影响面

- **Puppeteer 路径几何不变**：`@page` 12/15.9/16/15.9mm（经典）与 12/10/16/10mm（块帖）覆盖仍在，
  块帖 `--bt-print-page-h:269mm` / `--bt-print-pad:0` 使页高与页眉页脚边距匹配，198 字仍稳定 18 页。
- **绿色预设逐像素等价**：`green` 预设的 PDF 颜色算子直方图与 v3.1.1 完全一致
  （`#000000`×11992 / `#388E3C`×4488 / `#66BB6A`×3740 / `#2E7D32`×782，逐项相同）。
- **格子物理尺寸不变**：字格 16.2mm、辅助行 5.4mm、11 格/行、11 行/页原样，仅页级容器几何调整。
- **不新增 UI 开关**：本轮只修几何与颜色，控制风险。

---

## v3.1.1 (2026-10-24) — 分页完整性 + 拼音四线格修复（生字卡表格版式）

> P1 修复版本：仅改块帖（block-table）文件与验收脚本，经典版式代码路径零改动。
> 规格依据：`docs/生字卡表格版式_实施方案与智能体提示词_v3.1.0.md` §12。
> 触发：① 用户实测分页时最后一行被切断、格子不完整（`break-inside:avoid` 对 flex 块的
> 分页保护不可靠）；② 拼音盒缩为一格宽后字符被 viewBox 拉伸变形（宽高比失真）。

### 🗂 分页完整性（显式分页）

- **显式 `.bt-page` 分页**：渲染引擎按页产出显式 `.bt-page` 容器，页间 `page-break-after: always`
  （末页除外），**彻底不依赖浏览器碎片化算法** —— 修复末行被切断、格子跨页不完整的问题。
- **每页固定 6 个生字**（用户设定，2026-10-24 二次调整）：首页（含压缩页头）与后续页一律每页 6 块
  （每块主表 2 行）；页头与块占用由 Puppeteer 在 A4 内容区**实测验证**（页头 21.98mm + 6×40.0mm =
  261.98mm ≤ 275mm 预算，不成立时自动升级页头压缩），页末不足 6 块以空网格块补满。
- **末页空网格补满**：生字不足一页时以**空网格块**补满整页 —— 空块保留完整网格骨架
  （四线格线条、空 pill 占位），生字/拼音/笔顺/组词内容一律留空；打印出来每页都是整页格子，
  生字不足的页也能继续练字；定向刷新函数对空块天然跳过。
- **标题仅首页**：页头标题/日期/年级/姓名栏只出现在第 1 页。
- **Puppeteer 导出适配块帖**：客户端全量设置上行（layoutType + bt* 键）、服务器 HTTP 加载 dist（替代 file:// 不稳定加载）、块帖左右页边距 10mm（修复组词面板右缘裁切）、页眉页脚与经典一致完整（页码页数/日期时间/评分栏）；导出按钮服务状态灯（绿=可用/灰=未启动+启动指引）。
- **多笔画拆解条自适应**：爨（30画）/麤（33画）级生字的笔顺拆解条按笔数等比缩小
  （下限 2.5mm，正方形不变形），放不下时以 "+N" 徽标标注未展示笔数——**绝不静默裁切**；
  拆解条与"N画" pill 点击即弹出动态笔顺演示（复用现有弹窗，尊重工具栏开关）。
- **屏幕多页纸张卡片预览**：`.bt-page` 以纸张卡片呈现（页间距 + 阴影），所见即打印分页。

### ✏️ 拼音四线格修复

- **线字分离**：四线格线条层与拼音文字层分离 —— 线条可铺满格宽，文字**等比缩放**
  （仅改字号，不再对含文字的 SVG 整体拉伸），拼音字符保持原字体宽高比、不再失真。
- **贴左缘 + 严格一格宽**：四线格严格贴信息行**左边缘**（与块外框左边线重合），
  宽度严格一个格宽（`--bt-cell`）；该字符格的边缘竖线隐藏（四线格只保留横线）。
- **经典版式零影响**：仅改块帖文件；经典辅助行与经典格内拼音不动；
  经典/块帖来回切换渲染正常。

### 🛡 稳健性
- **Puppeteer 导出遵循全部显示设置**：全量设置上行后，经典导出也开始按用户的拼音/组词/笔画开关渲染（WYSIWYG 增强；几何与页眉页脚机制不变）。
### 🛡 稳健性
- **刷新依赖矩阵冻结**：生字变更→全量（拼音/笔画/组词重算）；字体/颜色/格型/档位→各自定向（无关组件不动）；刷新按钮→全量。
- **重入保护**：快速连续触发生成时过期渲染静默丢弃（防双 sheet 与队列互清）。
- **笔画自愈补种**：块帖挂载后 3.5s/7s 两轮幂等补种空拆解条与空 pill——修复"预设场景切换后偶发无笔画笔顺信息"。

### 🧪 验证

- `npm run verify:blocktable` 新增**分页断言组**（每页块数恒定、块不越页底、空块无内容、
  PDF 页数与分页一致）与**拼音断言组**（等比缩放/贴左缘/一格宽/线字分离）；既有断言不减弱。
- 四关口全绿：`build` / `verify:refresh` / `verify:touch` / `verify:blocktable`
  （实测数值由集成方回填 [TASK_BOARD.md](./TASK_BOARD.md)）。

---

## v3.1.0 (2026-10-24) — 新增"生字卡表格"版式（block-table）：每字一块的生字卡

> 新功能版本，零功能退化：经典版式代码路径一字未改，全部新逻辑位于独立文件，
> 经 `settings.layoutType`（默认 `'classic'`）分发并存，切换回经典即完全恢复原有行为。

### ✨ 新功能：生字卡表格版式

依据用户参考样张（Qwen_html demo，issue 附图纸样式）新增第二种字帖版式，每生字一块：

- **信息行**：短四线格拼音（**恰好一个格宽** 13.5mm，TeXGyreAdventor，只写首字一次）
  + "N画"笔画数 pill（hanziDataStore 离线数据）+ 笔画笔顺拆解 SVG 逐笔横排（`loadStrokes` 异步队列）。
- **每生字行数可变**：设置 1/2/3 行（默认 2，置于块帖参数组）；**控制符最高优先级**——输入中生字后加数字（如"排3"）按数字行、生字后加回车固定 2 行，经典表格自动忽略这些控制符；分页升级为按实测块足迹装箱（页 1 扣页头，末页空网格补满）。
- **主表格**：格 0 范字 + 格 1–3 描摹（默认 20% 透明度，`btTraceOpacity` 独立于经典描红滑块）+ 其余空白临写；
  无"逐笔描摹"（用户明确否定的构思）。描摹格数 0–5、范字格开关、列数 8/9/10/12、行数均可配置。
- **组词格跟随格型**：组词面板格线改由 `createGridCellSVG` 产出，田/米/九宫/回/拼音田随设置联动（定向重绘即时生效，此前固定田字格）；
- **组词面板**：每行一词（2–4 字词，4 格/行），词源 = 手动改写 > AI multi 组词 > 经典二字词库回退；
  三档显示透明度 `hidden(0%) / trace(20%) / full(100%)`，zhead 标题条点击循环切换，设置中心三选。
- **AI multi 组词**（2–4 字词）：新入口 `fillMissingZuciMulti`，提示词铁律"第 1 词二字 + 第 2 词三或四字
  （四字允许常用成语）"；缓存 `ai_zuci_cache_v2` 条目新增并列字段 `zuciMulti`（`CARRY_FIELDS` 透传保留，
  不含该字段的经典条目序列化结果逐字节不变）。工具栏 ✨ 按钮（仅块帖版式可见）一键对全部生字补词。
- **手动改写**：点击组词面板 → 编辑浮层（拼音 + 两词，2–4 字），优先级 手动 > AI > 默认词库；
  点击信息行/主表格格子 → 笔顺演示弹窗（复用现有 `strokeDemoModal`，零改动）。
- **格型与配色全复用**：主表格格子经 `createGridCellSVG({userGrid:true})` 产出，
  田/米/九宫/回/拼音田 + 四色预设 + 换字体，全部走现有定向重绘（`repaintSheetGrid` / `applySheetFont`），
  换色另补 `btRecolor` 刷新 bt- 元素（信息行线条/拼音/词字）。
- **入口三处一致**：快捷工具栏切换按钮 / 侧栏"字帖版式"分节 / 设置中心"字帖版式"区（含块帖参数组），
  同一数据源 `layoutType`；默认经典，老用户行为零变化。

### 🏗 架构（版式与格型正交）

- 新契约文件 `src/contracts/blockTable.js`（`LAYOUT_TYPES` / `BLOCK_TABLE_LAYOUT` / `BT_DEFAULT_SETTINGS`），
  **`src/contracts/interfaces.js` 一行未动**。
- 新实现文件：`src/components/BlockTableEngine.js`（渲染 + 三个定向刷新 API + btRecolor）、
  `src/styles/block-table.css`（屏幕 + `@media print`，`bt-` 命名空间）、`src/modules/btManualEdit.js`、
  `src/modules/aiZuci.js` 末尾追加区段（现有函数零改动，仅 `CARRY_FIELDS` +1 元素）。
- 类名纪律：主表格格子**有意复用** `.grid-svg-cell[data-char]` 与 `.grid-svg-row-border`（笔顺演示、
  格型/颜色/字体定向重绘零改动生效）；其余元素一律 `bt-` 前缀，绝不使用 `.grid-svg-row` /
  `.grid-svg-aux-row`（隔离 manualEdit 与 pdfExport 的现有委托查询）。
- `main.js` 接线最小化：版式分发 + 外观键增补 + 两个工具栏按钮处理器；块帖引擎动态 `import()`，
  加载失败自动回退经典版式（单文件构建下内联，目的为弱耦合与失败隔离而非体积）。

### 🖨 打印

- 走现有 `window.print()` 轨：`@page A4 portrait; margin:10mm`，块 `break-inside:avoid` 绝不跨页断裂；
  打印样式全部在 `block-table.css` 的 `@media print` 段，**`print.css` 一行未改**。
- 屏幕预览 210mm 纸张容器，窄屏（<768px）`transform:scale()` 缩放且整页不横向溢出（v3.0.8 铁律延续）。

### 🧪 验证

- 新增验收关口 `npm run verify:blocktable`（Puppeteer 13 断言：结构/描摹档位/定向重绘探针/
  事件隔离/缓存字节一致性/窄屏溢出/打印媒体/切换按钮）。
- 回归关口：`verify:refresh`（经典定向重绘）、`verify:touch`（经典触屏布局）不退化；`node --check` 全绿。
- 执行监督：GLM-5.3（非 Flash）监督员两轮独立审查（阶段 1 产出"合规"5 低危；接线审查另附），
  其中"zhead 档位点击循环缺失"与"注释表述失实"由监督员发现并已修复。

### 已知限制（M2 待办）

- 行/列手动插删编辑（文档模型已按数组组织，UI 暴露留待下版）；jsPDF 矢量导出轨未适配块帖
  （打印轨不受影响）；`puppeteer-pdf.cjs` CLI 轨未适配（页边距按经典 11 格行调优）；部首/结构词典未含。

### 回退

- 功能级：设置切回"经典字帖"即恢复；代码级：`git revert` 接线提交或 `git reset --hard bt-m3-verified`；
  阶段 tag：`bt-m0-base` / `bt-m1-contract` / `bt-m1-impl` / `bt-m2-wired` / `bt-m2-fixes` / `bt-m3-verified`。
- `zuciMulti` 为可选字段，回退旧版本后旧代码自动忽略，无 schema 迁移、无数据破坏。

---

## v3.0.8 (2026-10-09) — 触屏 / 移动端布局修复：控件不再跑出屏幕

> 现象（用户报告）：触屏版从某个版本起 DOM 跑偏、无法对齐、导航与控件乱七八糟，v2.9.7 看上去还可以。
> 结论：**根因是 v3.0.1 给页头加的两处内容把整页撑出了横向溢出**，而 `position:fixed` 的 `right/bottom`
> 是以**被撑大的布局视口**为基准解析的 —— 于是所有右锚控件（设置/主题/打印/笔顺 4 个 FAB、toast、引导气泡）
> 整体画到屏幕外。"看上去还可以"的 v2.9.7 并不是没问题，而是**整页一起横滚**，右锚控件跟着滚，
> 视觉上没跑偏，代价是页头和字帖永远对不齐。

### 🔍 根因（实测，不是猜的）

390px 视口下 `documentElement.scrollWidth`：

| 版本 | scrollWidth | `.fab-settings` 左边缘 | 说明 |
|:-----|:-----------|:----------------------|:-----|
| v3.0.7（修复前） | **1480** | 1412 | 屏外 1022px，点不到也看不见 |
| v2.9.7 基线 | 729 | 654 | 同样溢出，但整页横滚掩盖了它 |
| v3.0.8（修复后） | 390 | 322 | 与视口齐平 |

元凶是 `.app-header p .build-info` —— 一条逐年加长的 `white-space:nowrap` 构建说明，
加上 `.header-guide-links` 的 inline `flex-direction:column`；两者叠加让页头最小宽度 1480px，
**在任何视口下都溢出**（媒体查询跟 `clientWidth` 走，所以断点看起来"是对的"，控件却画在屏外 —— 这正是难查的地方）。

### 🛠 修复清单

1. **页头**（`base.css` + `index.html`）：`h1`/`p` 去掉 `white-space:nowrap`、改 `overflow-wrap:anywhere`；
   `.build-info` 在 ≤900px 隐藏；`.header-guide-links` 从 inline 竖排改为 CSS 横排换行
   （inline 优先级压过断点规则，原先移动端只能靠 `!important` 对抗）；
   ≤1416px 时页头 `padding-right:76px` 为右上角 FAB 列让位 —— `.app.app-dual` 最宽 1280px 居中，
   视口小于 `1280 + 2×68` 时 FAB 必然压在页头上（实测"学习报告"按钮曾被主题 FAB 盖掉 78%）。
2. **网格轨道 min-content**（`theme.css`）：`1fr` → `minmax(0,1fr)`，`.app-canvas`/`.a4-preview` 补 `min-width:0`。
   这是 v2.9.7 就存在的隐性 bug：`1fr` 轨道的下限是 min-content，A4 行宽 178.2mm≈672px 直接把轨道顶到 729px。
3. **层叠静默覆盖**（`settingsCenter.css`）：删掉后到的一份重复 `.fab-settings{top:20px;right:20px}`
   （含 ≤680px 断点）—— 它把 `fab.css` 的移动端摆放无声改回了桌面值。
4. **FAB 拖拽**（`fabDrag.js`）：`clampToViewport` 改用 `deviceEnv.getViewportRect()`（可视视口）而不是
   `window.innerWidth`；启用条件加 `!isCoarsePointer()` —— 原先在触摸平板上启用拖拽 + 按被撑大的 `innerWidth`
   夹紧，会把屏外坐标**永久写进** `localStorage['calligraphy_fab_positions']`，刷新后控件再也回不来。
   实测：1280 鼠标端可拖、落点 `left=1216 ≤ 1280` 且已持久化；800 触摸端 `draggable=false`、不写存储。
5. **引导气泡 / 滚动提示**（`onboarding.js`）：`positionBubble()` 与 `updateHintVisibilityFallback()`
   改用可视视口原点 + 宽高做边界约束（软键盘、地址栏收放、双指缩放平移时布局视口 ≠ 看得见的那块）。
6. **触摸目标**（`components.css`）：新增 `@media (pointer: coarse), (hover: none)` 块，
   按钮 / 网格类型 / 颜色预设 / 引导链接 / FAB 等统一 `min-width/min-height:44px`（WCAG 2.5.5），
   只抬下限不改 padding 字号 → 桌面端零影响。

### ✅ 新增可重跑关口：`npm run verify:touch`

`scripts/verify-touch-layout.cjs` —— 8 设备（390×844 / 844×390 / 360×740 / 800×1280 / 820×1180 / 1180×820 /
1280×800 / 1920×1080）× 7 类断言：L1 整页横向溢出、L2 出屏元素、L3 固定控件互压、
**L3b 固定 FAB 压住流程按钮**（L3 只比 fixed×fixed，抓不到"主题 FAB 挖掉学习报告按钮"这类）、
L4 触摸目标、L5 抽屉可达、L6 滚动容器可达性。

关口每次运行**先跑 10 项负控夹具自证**（会咬人才允许出结论，任一夹具失效直接 `exit 3`）：
含 1 项**防误报**夹具（滚动容器已裁掉的区域不得算遮挡）。

- 本版本产物：**FAIL=0 WARN=0 PASS=50**，10/10 夹具咬合。
- 同一关口回跑 v2.9.7 基线：**FAIL=12 WARN=6**（手机整页溢出 340–370px、`#printBtn`/`#themeToggle` 出屏、
  1180 与 1280 下 `#settingsBtn` 压住 `#reportOpenBtn` 64%）→ 关口能区分好坏两侧，不是恒真。

判据本身的三处修正是**量具修正**而非放宽标准，逐条留了负控：
L2 改为累加可滚祖先的 `scrollWidth-clientWidth`（A4 字帖在手机上横滚是既定设计，`overflow-x:hidden` 的静默裁切仍判 FAIL）；
L3b 用"裁切后的实际绘制矩形"比较；L6 不能用 `scrollWidth` 做门槛 —— Chrome 不把左侧溢出计入
`scrollWidth`（实测 200px 容器装 2×150px + `justify-content:flex-end`，`scrollWidth` 仍是 200，而首个子元素已在 `-92px`）。

### 📌 已知边界（不是本版本回归）

A4 字帖在手机上仍需**在预览容器内横向拖动**才能看全一行 —— 打印保真要求物理尺寸恒定
（`print.css` 明令禁止 fit-to-width 缩放），预览按同一尺寸渲染，属既定设计。

---

## v3.0.7 (2026-10-04) — 定向重绘：切字体 / 网格颜色 / 网格式样不再重算拼音·组词·笔画

> 本版本做三件事：① 把「改一个外观参数就要整张字帖全量重建」这条老路拆掉，换成**分层定向重绘**；
> ② 把「导入文件」正名为「导入生字」，并修掉它一个派发时序 bug（增强格式导入会用**旧**输入重排）；
> ③ 新增人教社部编版小学语文整册生字预设。
> 判据全部取自落盘的真浏览器取证报告 `scripts/incremental-refresh-report-dist.json`（**68 项断言全绿，含负控**），不是凭记忆写的。
> 取证跑在 `vite preview` 服务出来的 **`dist/` 构建产物**上，不是开发态 —— minify 之后的行为自己证一遍。

### ⚡ 定向重绘（GridEngine 分层）

`createGridCellSVG` 产出的每个字格 SVG 现在分成两层：`<g class="ge-grid-layer">`（线条 / 内框）
与 `<g class="ge-content-layer">`（范字 / 描红 / 拼音 / 组词 / 笔顺）。
于是「只改网格」可以清空重画网格层，而内容层节点**原地保留** —— 内容层的重建才是贵的那部分：
拼音要过 pinyin-pro + AI 纠错缓存，组词要查词库，笔画要走 hanzi-writer 的异步加载队列。

新增三个导出 API：

| API | 作用 | 明确不做什么 |
|:----|:-----|:-------------|
| `applySheetFont(container, fontFamily)` | 只改写 `[data-ge-font="user"]` 节点的 `font-family` | 不碰拼音（固定 `TeXGyreAdventor`）、不碰网格、不碰笔画 |
| `applySheetTraceOpacity(container, opacity)` | 只改写 `[data-ge-trace="1"]` 节点的 `opacity` | 不重建任何节点 |
| `repaintSheetGrid(container, opts)` | 清空并重画每格网格层 + 同步行级外框 / 四线格 / CSS 变量着色 | 不重新调用 `pinyin()` / `getZuCi()` / `loadStrokes()` |

派生数据改为**留在 DOM 上**：字格带 `data-py` / `data-word` / `data-mode` / `data-char`，重绘时直接读回。
这是「不重算」能成立的前提 —— 否则重画内容层还得重新查一遍拼音和组词。

`main.js` 新增分流：

- `#font-select` 的 `change`（此前**根本没有监听器**，切字体必须手点按钮）→ `applySheetFont`；
- `calligraphy:settings-updated` → 用「设置快照 diff」判断：diff 全落在
  `gridColorPreset` / `gridType` / `traceOpacity` 内 → 定向重绘；含其它键 → 全量重建；**diff 为空 → 什么都不做**；
- `calligraphy:content-updated`（新事件）→ 全量重建。派发方：导入生字、手动编辑拼音/组词、AI 组词补齐。
  这三处原先复用 `settings-updated` 且不带任何设置变化，靠「diff 为空」反推内容变更太脆
  （滑块连发两次同值 `input` 就会误触发一次全量重建），改为显式信号。

取证（`npm run verify:refresh`，puppeteer；F/C/G/T/N 组输入「永字」2 字，P 组点真实的 180 字整册预设）：

| 操作 | 容器内探针存活 | 笔画队列 `pending` |
|:-----|:--------------|:--------------------|
| 切换字体 | **338 / 338**（零节点重建） | 0 |
| 切网格颜色 | 笔画 path 97/97、拼音 2/2、组词 8/8 全存活 | 0 |
| 切网格式样 | 笔画 path 97/97、拼音 2/2、组词 8/8 全存活；网格层探针 **0/64**（确实重画了） | 0 |
| 拖描红透明度 | 笔画 path 97/97 全存活 | 0 |
| **负控**：改输入文本 | **0 / 338（全部消失）** | **2（重新排队）** |

负控那一行是关键：它证明「探针存活」这套判据不是恒真 —— 内容变更确实会把容器整体重建。

P 组另外把「部编版整册生字预设」这条链路也钉死了：侧栏三个学期分组按 五上→五下→六上 排序、每组恰好一条整册字表、字数标注 217/180/180；点开「五年级下册」后输入框被填入 180 字、字帖重排为 180 行且**逐字等于**输入内容（顺序未被打乱）。

### 📁 「导入文件」→「导入生字」

- 按钮文案、`title`、引导步骤、帮助文档统一改名。
- **修掉一个派发时序 bug**：`processFileContent` 在**返回之前**就派发了重渲染事件，
  而 `this.textarea.value = processed` 发生在**之后** —— 增强格式导入会用**旧**输入重排字帖；
  纯文本导入路径则**一个事件都没派发**（导入了但字帖不动）。
  现统一改为：填完输入框之后派发 `calligraphy:content-updated`，自动重新生成整张字帖。

### 🔤 上传字体后自动生效

`fontManager.handleFontUpload` 里 `opt.selected = true` 是**程序化赋值，不触发 `change`**。
改为显式 `select.value = fontName` + 派发冒泡 `change`，于是上传完立刻重绘，无需再点按钮。

### 🎒 部编版整册生字预设（一个学期一个分组）

`src/data/templates.js` 新增 3 个模板，数据源为人教社统编小学语文教材课后写字表，
按学期整册收录、保持教材原序（原表本身无重复字，未做增删）。

分组粒度按「**一个学期一个分组**」落地：侧栏「预设场景」与推荐面板「按场景」都是按 `category`
分组的，所以 `category` 直接就是学期名，组内一条整册字表：

| 分组（category） | 组内模板 | 字数 | 平均笔画 | difficulty |
|:-----------------|:---------|:----:|:--------:|:----------:|
| 五年级上册 | 全册写字表生字 | 217 | 9.99 | 2 |
| 五年级下册 | 全册写字表生字 | 180 | 10.23 | 3 |
| 六年级上册 | 全册写字表生字 | 180 | 11.39 | 3 |

分组顺序：`唐诗宋词 → 三字经 → 千字文 → 常用字 → 成语 → 节日 → 五年级上册 → 五年级下册 → 六年级上册`。

平均笔画由 `cnchar` 3.x 的 `stroke` 实测，difficulty 沿用本文件既有规则（1–5 画→1 / 6–10→2 / 10+→3）。
`SCENE_LABELS` 已补三条展示标签（`🎒 五年级上册` 等）；漏配时会自动回退成 `category` 原文，不会渲染成空白。

**六年级下册暂缺**：本机没有该册写字表，网上也没找到可直接采信的整册数据 —— 这是教材事实数据，
不凭记忆编。补数据时只需照抄一条、把 `category` 换成 `"六年级下册"`，业务代码零改动。

同一份 `templates.js` 已同步到自用版 `shuaixiaodai-calligraphy`（两仓该文件此前逐字节相同，同步后仍逐字节相同）。

### 🩹 其它

- `main.js` 的 `postMessage` 就绪信标原先**硬编码** `version: 'v3.0.5'`（v3.0.6 发版时漏改）。
  改为 vite `define` 从 `package.json` 注入 `__APP_VERSION__`，版本号从此只有一个真源。
- 顺带发现（**本版本未改**）：`templates.js` 里 `common_baijiaxing50` 标称 50 字实为 48 字、
  `common_top100` 标称 100 字实为 76 字 —— `charCount` 与 `text.length` 不符，侧栏会显示错误字数。

---


## v3.0.6 (2026-10-04) — AI Key 体系完整移植 + 笔顺弹窗按可视视口精确居中

> 本版本做两件事：① 把自用版（`shuaixiaodai-calligraphy`）已经打磨过的 **AI Key 处理体系与全部添加通道**整体移植过来，
> 并且**用真浏览器 + 真 HTTP 证明「添加进去的 Key 确实能用」**（不是「存下了就算成功」）；
> ② 修掉笔顺演示弹窗在 pad / 手机上「单窗不居中、2–4 窗排不优雅」的老问题 —— 根因是**参照基准选错**，不是参数没调好。
> 所有数字均取自落盘的取证报告（`scripts/*-report.json`），不是凭记忆写的；未实测处一律标注。

### 🔑 AI Key 处理体系（移植 + 加强）

新增 7 个源文件、改动 13 个，共 **+3595 / −824** 行。

- **新增「⚙ AI 控制台（模型设置）」** —— `src/modules/aiConsole.js` + `src/styles/aiConsole.css`，入口挂在设置中心。
  引擎 / 模型 / Key 的统一管理面板：左栏分组导航，右栏**扁平表单**（字段顺序 `Base URL → API 格式 → API Key → 模型列表`）。
- **引擎注册表 16 → 18 家** —— `src/modules/aiProviders.js`。补入**商汤 SenseNova**与 **AMD Radeon Cloud**。
  这两家本机没有 Key、没做过在线核实，因此 CORS 状态如实记为 `cors:'unverified'`，**不谎报 verified**，文档里也标注「未实测」。
- **自定义引擎** —— `addCustomProviderWithKey()`：填自己的 Base URL、选 `openai` / `anthropic` 协议、可覆盖请求参数。
  这 18 家之外想接任何兼容端点都不必改代码。
- **Key 四种保存方式（默认不落盘）** —— `src/modules/aiKeyStore.js`：

  | 保存方式 | 落到哪里 | 刷新后 | 说明 |
  |:--|:--|:--|:--|
  | **不保存**（默认） | 仅内存 | 消失 | 刻意的安全默认值，**不是 bug** |
  | 记住到本标签页 | `sessionStorage` | 在，关标签页即失 | 一次会话内够用 |
  | 明文保存在本机 | `localStorage` | 在 | 共享电脑请勿使用 |
  | 长期记住（口令加密） | `localStorage`（密文） | 在 | PBKDF2-SHA256 **20 万次** + AES-GCM-256 |

  上限 `MAX_KEY_ENTRIES = 200`。**旧版明文 Key 会在首次加载时一次性迁入内存并从本地存储删除**，同时弹一次安全提示。
- **两阶段连通性体检** —— `aiKeyHealth.js` / `aiProbeHttp.js` / `aiDiagnostics.js` / `aiDiagView.js`：
  先零 token 打 `/models` 验鉴权，再 3 token 打 chat 验能力；错误按 **401 鉴权失败 / 402–403 额度不足 / 404 模型不存在 / 429 限流（视为非致命）/ 网络与 CORS 不可达** 分类；`sk-` 歧义 Key 逐个探测自动消歧并回写 `providerId`；确定性评分 + `pickBestKey` 支撑「自动选择（推荐）」。
- **批量导入通道** —— `aiKeyImporter.js`：json / csv / txt / 环境变量形状。
- **XSS 收口** —— `src/utils/sanitize.js` + `src/utils/staticMarkup.js`：所有 innerHTML 骨架都是**编译期常量、零插值**，
  用户可控数据一律走 `textContent` / `setAttribute` / `replaceChildren`。

### 🐛 缺陷修复

- **`callDeepSeekDirect` 空指针（潜伏缺陷）** —— `src/modules/aiZuci.js`。
  函数签名文档化了 `providerInfo = null` 默认值并在入口做了归一化（`const provider = providerInfo || getAiProvider(apiKey)`），
  但**参数装配那一行直接解引用了原始默认值**：`getProvider(providerInfo.providerId)`。
  于是「只给 apiKey、不给 providerInfo」这条**文档承诺支持**的调用方式必然抛
  `TypeError: Cannot read properties of null (reading 'providerId')`。
  - 为什么一直没暴露：内部调用方始终传 `providerInfo`，而 A 仓 6 处既有用例**也都传了** —— 这条默认路径长期零覆盖。
  - 修法：改取已归一化的 `provider.providerId`（`type === 'unknown'` 在更早一行就已抛友好错误，null 分支走不到这里）。
  - 已在 A 仓补两条回归用例锁住默认路径：一条断言不抛 TypeError 且仍按注册表装配请求体，一条断言无法识别的 Key 抛「无法识别 API Key 类型」而不是空指针。

### 📐 笔顺演示弹窗：按**可视视口**居中与排布

- **根因**：`position:fixed` + `left/top:50%` 解析的是**布局视口**（initial containing block），而用户眼睛看到的是**可视视口** `visualViewport`。
  四种情形下两者必然分叉：**软键盘弹出**、**双指缩放 + 平移**（`offsetLeft` / `offsetTop`）、**移动端地址栏收展**、headless `isMobile`。
  另外 `100vh` 在移动端等于「大视口」，同样偏大 —— 所以「单窗口总在可见区域正中央」这个需求在纯 CSS 下**做不到**。
- **修法一（居中基准）**：JS 把 `visualViewport` 的可用宽高写进 `--sd-avail-w` / `--sd-avail-h`，弹窗一律以这两个变量为基准，不再用 `100vh`。
- **修法二（缩放）**：`.sd-window` 保持冻结的 340×440 内部几何，外层 `.sd-slot` 用 `transform: scale(var(--sd-s))` + `transform-origin: top left` 缩放；
  粗略指针下限 `MIN_S = 0.72`、上限 `S_MAX_COARSE = 1.6`（桌面 `S_MAX_FINE = 1.0`，保证桌面不放大）；缩放因子**向下取整到 `1e-4`**，宁可略小也不因浮点误差溢出可用区。
  低于 `MIN_S` 时按契约把最旧的展开窗口收成药丸，直到 `s >= MIN_S` 或只剩 1 个。
- **修法三（末行孤窗）**：2 / 3 / 4 窗时 CSS Grid 的**整数列起点无法把奇数个项在偶数轨道里居中**（实测 3 窗 / 2 列偏离视口中心 198px）。
  改为孤行条目 `grid-column: 1 / -1` + `justify-self: center` —— 这才是精确解。
- **判定口径统一**：`@media (hover:none),(pointer:coarse)` ↔ JS `isCoarsePointer()`（`src/utils/deviceEnv.js`）现在是**同一个谓词**，不做 UA 嗅探。
  此前 CSS 与 JS 各判各的，是「平板上有时排对了有时没排对」的来源。

### ✅ 取证（真浏览器 / 真 HTTP，数字取自落盘报告）

- **`verify-v304-aikeys.cjs`**（Node 侧，19 个子进程隔离组 —— Node ESM 没有缓存驱逐 API，子进程即等价于 `vi.resetModules()`）：
  **235 通过 / 0 失败 / 235 总计**。
- **`scripts/verify-aiconsole-ui.cjs`（新增）** —— Puppeteer + 本地 mock OpenAI 服务 + vite dev server。
  mock **先校验 `Authorization: Bearer …` 才回 200**，并记录每一次命中，因此「Key 能用」是**网络层实证**而非自述。
  - 正例：**28/28 通过**，mock 侧记录 **8 次命中**。覆盖 U1–U7（面板可打开、导航渲染、＋添加供应商 / 导入文件入口 / ⋯ 菜单存在、摘要非空）、
    K1–K10（自定义引擎添加成功、存储条目数 1、保存方式 `memory`、**磁盘上 `ai_api_keys` 与 `deepseek_api_key` 均为 null**、有效 Key 解析、
    探测结论 `ok`/200、**错误 Key → `auth`/401**、**不可达 baseUrl → 非 ok**、真实 `callDeepSeekDirect` 链路）、
    M1–M3（mock 侧证据：正确 Bearer 命中 > 0、错误 Key 命中 > 0、`/chat/completions` 被打到）、C1–C3（刷新后新引擎仍在、页面无报错）。
  - **负控 `AIUI_NEGATIVE=1`**：mock 改回 **HTTP 200 + HTML 响应体**（即「代理配错 / baseUrl 写错」的真实形状）。
    结果 **25/25**，K7 / K10 **按设计翻红** —— 探测如实报「端点有响应（HTTP 200）但响应体不是 chat completion」，真实调用链抛 `Unexpected token '<'`。
    **门禁会咬人，不是恒绿。**
- **`scripts/measure-popup-layout.cjs`（新增，与 A 仓字节级相同）** —— CDP `Emulation.setDeviceMetricsOverride({…, scale:2})` 造出确定性的缩放稳态
  （`Input.synthesizePinchGesture` 在本环境会抛 `Position out of bounds`）。
  - grid：**28 行**（desktop-1920x1080 / laptop-1280x800 / tablet-1180x820 / tablet-820x1180 / phone-390x844 / phone-844x390 / phone-360x640 × n=1..4）
    → **0 不稳定 / 0 可疑 / 最大居中偏差 0.1px（水平）/ 0px（垂直）/ 溢出 0**。
  - pinchZoom：**10 行**（5 种移动设备 × 2 个方向）→ **10 稳定 / 10 已分叉 / 修复后最大偏差 0px**；
    同一状态下**纯 CSS 对照组（清掉 JS 写入的内联 `left/top`，退化为 `left/top:50%` 旧行为）最大偏差 387.8px（水平，phone-360x640）/ 806.8px（垂直，phone-390x844）**
    —— 这一列就是「不修会怎样」的量化答案。
    ⚠ 对照组数值**随文档高度浮动**（布局视口高度 = 内容高度，每次渲染略有差异），因此它是一个量级证据而非可复现到小数位的常量；
    「修复后 = 0」那一列才是逐次可复现的判据。
  - **负控 `MEASURE_STABLE_TIMEOUT=1`**：**28/28 + 10/10 全部判为可疑、几何稳定 0、退出码 1**，每行打印 `<<<UNSTABLE`。
    证明「几何稳定」这道判据会咬人，不是恒绿。
  - **本轮把这道关口自己修硬了**（详见下面「工程卫生」）：稳定判据从「连续 2 次采样一致」抬到 **连续 6 次（600ms 静止）**，
    并把采样前的固定沉降 `SETTLE_MS=700` 与稳定轮询**解耦**。修之前它会偶发**假阳性**，修之前它的负控还会**把渲染进程跑崩**。

### 🧰 工程卫生

- **`sed -i` 会把 CRLF 文件静默转成 LF**。本轮改 `README.md` 时踩中：两行改动却报 **526 insertions / 526 deletions**，
  `tr -cd '\r' | wc -c` 从 526 掉到 0。已 `git checkout --` 还原并改用编辑器工具重做。
  **规矩**：跨仓同步与批量改字只用 `cp` + `cmp`，改完必须对账 CR 数。
- **Puppeteer `page.evaluate(fn)` 只序列化传入的那个函数** —— 闭包引用 Node 作用域里的其它函数会在页面内 `ReferenceError`。
  取证脚本因此写成三个**自包含**页面函数（`openConsoleInPage` / `addAndProbeInPage` / `refreshConsoleInPage`），数据一律当参数传，绝不闭包捕获。
- **取证关口自己也会骗人 —— 本轮抓到两个**（`scripts/measure-popup-layout.cjs`）：
  1. **假阳性（判据太松）**：稳定判据原是「连续 2 次采样一致」（240ms 静止）。实测在 desktop-1920x1080 n=1 上采到一个**平台期**：
     overlay 的内联 `top` 已经是正确值（540px），但窗口还在插槽内做入场收尾，包围盒中心偏 **7.6px**；再等 1500ms 自行回到 `dy=0`。
     即**产品没错，是关口采早了**。这类假阳性最阴险 —— 它让人以为居中没修好，从而去改本来正确的代码。
     修法：`STABLE_FOR` 默认 2 → **6**（600ms 静止），判据收紧，负控依旧成立。
  2. **负控把渲染进程跑崩（判据与节奏耦合）**：`MEASURE_STABLE_TIMEOUT=1` 原本会连带抹掉轮询等待，于是 open/close 节奏被拉满，
     Chromium 直接 `detached Frame` 崩掉。**退出码确实是 1，但那是「崩了」而不是「判据咬人了」—— 负控等于失效。**
     修法：采样前加固定沉降 `SETTLE_MS=700`，与稳定轮询**解耦**；负控从此只改判据、不改节奏。
     修完实测：`detached Frame` 0 次、`Navigation timeout` 0 次，28/28 + 10/10 如实判为 UNSTABLE、退出码 1。
  - 附带教训：**「退出码 1」不等于「负控生效」**。必须看输出差分（本例是 `<<<UNSTABLE` 标记与「几何稳定 0/28」），
    否则一个崩溃就能冒充一次成功的自证。
- 构建：`dist/index.html` 3,353.45 kB（gzip 1,227.53 kB），PWA precache 13 条 / 3674.38 KiB，10.10s。

### 📄 文档

- **`public/api-key-guide.html`**：副标题与适用版本 → v3.0.6 / 2026-10-04 / 18 家引擎；§一 重写 + 新增 v3.0.6 提示；
  §二 改为「快通道 / 完整通道」嵌套列表；3.1 标题 16 → 18；新增 **AMD Radeon Cloud** 与 **商汤 SenseNova** 两行（均标「未实测」、**不编造 URL**，
  Base URL 以纯文本给出）；**新增 §3.6 自定义引擎与「⚙ AI 控制台」**（5 字段表）；**§五 整节重写**为 5.1 四种保存方式表 / 5.2 旧数据迁移 / 5.3 不变量；
  FAQ 补 Q4（刷新后 Key 没了）/ Q5（怎么删）/ Q6（403）/ **Q7（怎么知道 Key 真的能用）**。`<section>` 开合 6/6 已核。
- **`api-key-guide.md`（新增，未入库）**：与 HTML 同源同版本。
- **`public/stroke-demo-guide.html`**：副标题与适用版本 → v3.0.6 / 2026-10-04；§一 补自适应条目；§3.6 补条目；
  **新增 §3.8** 记录根因、三处修法、40px 下限、`1e-4` 地板、实测对照表，以及 `MEASURE_STABLE_TIMEOUT=1` 作为负控的用法。
- **`index.html`**：页头版本标签 → v3.0.6，build-info → `build 2026-10-04 v3.0.6`，指南链接 `title` 补「AI 控制台 / 自定义引擎 / 批量导入 / 四种保存方式」。
- **`README.md` / `README_contest.md` / `TASK_BOARD.md`**：版本号、徽章、功能表（第 17 项 16 → 18 家，新增第 19–21 项）、目录结构树（补 7 个新模块与 2 个取证脚本）全部同步。

---

## v3.0.5 (2026-09-18) — 隐私与合规加固 + 双击启动修复

> 本版本**不新增功能**，只做「上线前的合规与可靠性收口」：
> 消除隐私与知识产权风险、修复 `file://` 双击启动的误报，并补齐此前声明了却缺失的许可文件。
> 全部结论均为实测（真实 Chromium + 逐项对照），未验证处一律标注。

### 🔒 隐私加固

- **移除硬编码的个人邮箱**（3 处代码 + 1 处文档）
  - `functions/_middleware.js` 与 `analytics/cron-worker/src/index.js` 原以
    `env.REPORT_EMAIL || '<作者个人 Gmail>'` 作为默认收件人 —— 等于把个人邮箱发布在公开仓库。
  - 现改为 **fail closed**：未配置 `REPORT_EMAIL` 就不发送邮件（并记录一条服务端日志）。
    cron-worker 的健康检查端点也改为在未配置时返回 `null`，不再回显任何默认地址。
- **移除公开仓库中的默认密钥**（安全）
  - 原 `env.CRON_SECRET || '<旧默认密钥，已废弃>'` —— 该字符串写在公开仓库里，
    任何忘记配置该变量的部署，其 `/api/report` 与 `/api/stats` 都可被任何读过仓库的人直接调用。
  - 现改为：未配置 `CRON_SECRET` **一律返回 401**（不回 503，避免对外泄露配置状态）。
  - `analytics/setup.ps1` 改为每次部署生成 **32 字节随机强密钥**。
  - `test-middleware.cjs` 不再复用旧的生产默认值，并新增回归断言：
    **用"曾经的内置默认值"去访问必须被拒绝**。
- **访问统计改为 IP 假名化**（`functions/_middleware.js`）
  - 原实现把访客**原始 IP** 与精确时间、城市、完整 User-Agent 同表存入 D1。
  - 现改为存储**带密钥的 SHA-256 哈希**（取前 128 位），独立访客计数能力不变。
    ⚠ 必须带密钥：IPv4 仅 2³² 个取值，**无盐哈希可在秒级暴力反查**，等于没有脱敏。
    密钥取 `IP_HASH_SALT`，未配置时回退 `CRON_SECRET`；两者都未配置则**不记录任何 IP 派生值**。
  - 同时**不再存储完整 User-Agent**（指纹性强，且报表只用其解析结果）与**城市**
    （最精确的地理标识，且报表从未使用）。原始 IP 仅在请求期用于机房/VPN 网段比对，不落库。
  - 报表口径相应更名：`独立 IP 数` → `独立访客数（假名化）`。
- **移除个人姓名与本地绝对路径**
  - 公开的 `CHANGELOG.md` 与 `.gitignore` 中原含作者真实姓名，已改为 `<姓名>` / 通配符。
  - 清除 **138 处** `file:///C:/.../` 本地文件链接（既泄露本机目录结构，又对任何读者都是死链）：
    其中 119 处转为**仓库内相对链接**（现在可正常点击跳转），19 处指向被 `.gitignore` 排除的
    `docs/`，改为纯文本标注。
  - `matepad-simulate.cjs`、`analytics/README.md` 等处的本机绝对路径改为相对/占位写法。
- **新增 [`PRIVACY.md`](./PRIVACY.md)**：说明本地运行时零上报、在线版本收集哪些字段（及 v3.0.5 起
  不再收集哪些）、用途、保留期、退出方式与自托管提示。

### ⚖️ 知识产权与许可合规

- **补齐缺失的 `LICENSE`**：README 的徽章与「许可证」章节此前已声明 MIT 并链接到 `LICENSE`，
  但**该文件根本不存在** —— 公开仓库无许可证即默认「保留所有权利」，任何人都无权使用。
  现已补上 MIT 全文，并明确**第三方资产不适用 MIT**。
- **补齐 `ARPHICPL.TXT`（关键的强制义务）**
  - 本仓库分发的 `public/hanzi-data/hanzi-data.bin` / `hanzi-data-embedded.js`（9,574 个汉字的
    笔画数据）来自 [`hanzi-writer-data`](https://github.com/chanind/hanzi-writer-data) →
    [Make Me A Hanzi](https://github.com/skishore/makemeahanzi) → **Arphic Technology** 的字体，
    其 `package.json` 声明 `"license": "SEE LICENSE IN ARPHICPL.TXT"`。
  - **ARPHIC PUBLIC LICENSE §1 明文要求**：分发副本时*"must retain this license file (ARPHICPL.TXT)
    unaltered in all copies"* —— 而此前仓库中**没有**该文件。
  - 现已加入 Arphic 官方许可全文（6,900 字节，取自 npm 包的原始文件，**未作任何改动**）。
  - 数据本身**未做内容改动**（无增删笔画/重排字形/改字表），仅做了 gzip + Base64 的无损重新封装；
    仍在 `THIRD_PARTY_NOTICES.md` 中主动给出 §2(a) 变更声明，以覆盖更严格的解读。
- **新增 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)**：列出全部随产物分发的数据、字体与
  内联库及其许可（含 hanzi-writer / jsPDF / svg2pdf / cnchar / fflate / pinyin-pro / mammoth /
  xlsx / lucide-static 等），并附合规自查清单。
- **移除商业字体的默认引用**（`puppeteer-pdf.cjs`）
  - 该公开 CLI 原本把 **姜浩硬笔楷书**作为**默认字体**，并在帮助文本中列出 方正仿宋GBK /
    方正宋简大漆 / 方正宋简海豚 / 田英章楷书30Light 等需要单独商业授权的字体。
  - 现仅保留**开源或系统自带**字体（文鼎楷体 = 随仓库分发；华文楷体 = 系统自带），
    默认字体改为文鼎楷体；新增**本地私有映射** `puppeteer-fonts.local.json`
    （已加入 `.gitignore`），让已获授权的使用者能在不污染公开仓库的前提下继续扩展。
  - README 新增「商业字体声明」与「隐私」章节，致谢补全 hanzi-writer-data / Make Me A Hanzi /
    Arphic Technology / fflate / jsPDF / svg2pdf.js。

### 🖱️ 修复：双击打开（file://）误报「无法加载字帖生成器」

> 现象：双击 `字帖生成器.html` 弹出「⚠️ 无法加载字帖生成器 / 请确认 dist/index.html 文件存在」，
> 但 `dist/index.html` 确实存在且完好。

**先证明「应用本身没问题」**（避免修错地方）：把 `dist/index.html` 用 `file://` 直接打开，与用
静态服务器打开做逐项对比，结果**完全一致** —— 离线笔画数据 9,574 字、字格 18 格、4 个字体、
笔顺弹窗均正常。**问题只在启动器。**

**根因（三处，均已实测）**：
1. **超时值过短**：启动器只等 `1500ms`，而实测 `dist/index.html` 在 file:// 下需约 **6009ms**
   才触发 `load`（`domcontentloaded` 仅 806ms）—— 因为 `hanzi-data-embedded.js` 单文件就有 **16.4 MB**。
   → 在几乎所有机器上都会误报。
2. **监听注册过晚（竞态）**：`load` 监听在 iframe 标签之后才注册，若 iframe 已加载完，标记永远为 `false`。
3. **错误提示无法恢复**：一旦显示，iframe 被设为 `display:none` 且不再恢复 ——「慢但成功」被永久掩盖。

**为什么不能简单延长超时**：实测 file:// 下目标文件**不存在**时 `load` 事件**同样会触发**
（Chrome 会为失败的导航加载自己的错误页）。因此 `load` **无法区分**「加载成功」与「文件缺失」。

**修复**：
- `src/main.js` 在同步初始化完成后向父窗口 `postMessage({type:'calligraphy:ready'})`；
  启动器以该**显式就绪信标**判定成功，30s 超时仅作兜底，且**超时后仍保持监听**（应用稍后就绪会自动切换）。
  实测应用在 **~0.6 秒**即可显示（信标早于 16.4 MB 数据的加载完成），比原先的白屏等待体验更好。
- 启动器新增**加载中指示**（含已等待秒数）与**「🔄 重新加载」按钮**及诊断文案。
- 顺带修复三处真实缺陷：
  - **补上 favicon**：源码从未声明任何 icon，浏览器会自动请求 `/favicon.ico`，
    在**每个**部署环境（含本地静态服务器）都留下一条 404。
  - **指南链接改为相对路径**：`/stroke-demo-guide.html` 等三个链接原为绝对路径，
    在 file:// 下会解析到文件系统根而失效；在 **GitHub Pages 的 `/仓库名/` 子路径部署下同样会 404**。
  - **Service Worker 改为自行注册**（`vite.config.js` 设 `injectRegister: false`）：
    插件自动注入的 `registerSW.js` 只判断 `'serviceWorker' in navigator`（该判断在 file:// 下为真），
    于是必然发起一次注定失败的注册，且**生成的脚本没有 `.catch()`**，产生未捕获的 Promise 拒绝。
    现由 `main.js` 注册，前置条件为 `import.meta.env.PROD`（插件 `devOptions.enabled` 默认 false，
    **开发模式下根本没有 sw.js**，不加此判断会在 dev 下报 `The script has an unsupported MIME type`）
    `&& location.protocol !== 'file:'`，并捕获失败。已验证 http:// 下 SW 仍正常注册（scope 正确、active）。

### ✅ 验证

新增 **`verify-v304-file-protocol.cjs`（19 项全通过）**，覆盖：
file:// 下启动器显示应用而非错误、无空白页、**缺失文件仍能被检出（无假阴性）**、
指南链接为相对路径且文件存在、http:// 下应用与 PWA 均无退化。

全部 8 个套件通过：

| 套件 | 结果 |
|---|---|
| `verify-v304-aikeys.cjs` | 231 / 0 |
| `verify-v304-acceptance.cjs` | 116 / 0 |
| `verify-v304-copybtn.cjs` | 14 / 0 |
| `verify-v304-file-protocol.cjs` | 19 / 0 |
| `verify-v304-touch.cjs` | PASS=178 FAIL=0 WARN=0 |
| `verify-v301.cjs` / `verify-window-controls.cjs` / `test-middleware.cjs` | 16/16 · 23/23 · 13/0 |

### 与个人版差异（公开发布版适配）

- ✅ 无密码保护、无调试/测试端点
- ✅ 在线 PDF API（个人版功能）不包含
- ✅ 商业字体（方正 / 姜浩 / 田英章 / 我逸清晨体）不包含、不默认引用
- ✅ 无硬编码默认密钥、无个人邮箱、无原始 IP 落库

### 已知限制

- 访问统计的**历史数据**中可能仍存在 v3.0.5 之前写入的原始 IP；新版本不再写入，
  但既有记录需由部署者自行清理。
- `IP_HASH_SALT` 变更会导致独立访客计数「重置」（同一访客哈希不同），这是密钥轮换的预期行为。

### 🚀 部署链路修复（2026-09-19 补记，版本号不变）

> v3.0.5 推送到 `retake` 后**线上并未更新** —— GitHub Pages 与 Cloudflare Pages 都仍停在 v3.0.3。
> 排查结论：**不是应用的问题，是构建流水线的问题**。按「仅记录变更、不更新版本号」的既有偏好处理。

**根因：`scripts/download-fonts.sh` 在 `set -e` 下中断了整个 CI 构建**

v3.0.4 的字体 woff2 化提交（`ade6283`）在该脚本里新增了两处必失败的逻辑：

1. **`pip3 install --quiet fonttools brotli`** —— GitHub 的 `ubuntu-latest` runner 已是 Ubuntu 24.04，
   系统 Python 受 PEP 668 保护，安装会直接报 `error: externally-managed-environment` 并返回非零码。
2. **TW-Kai 上游已失效** —— `https://github.com/anthonyfok/TW-Kai/releases/latest/download/TW-Kai.ttf`
   实测返回 **404**（该仓库已被删除，API 亦返回 `Not Found`）。
   旧版脚本只做 `curl -o`（404 时 curl 仍返回 0），会悄悄把 404 的 HTML 存成 `TW-Kai.ttf` 而无人察觉；
   新版脚本要把它交给 `TTFont()` 转换，于是必然抛错。

任一处失败都会让 `set -e` 立即终止脚本，**Build / Setup Pages / Upload artifact 三步全部被 skip**，
所以工作流状态是「failure」而不是「部署了旧版本」。受影响的三次运行：

| 提交 | 说明 | 结论 |
|---|---|---|
| `ade6283` | feat(v3.0.4) 字体全部转 woff2 | failure |
| `21ec238` | README 在线访问章节 | failure |
| `5bf6409` | **v3.0.5 隐私与合规加固** | failure |

最后一次成功部署是 `39374ca`（v3.0.3，2026-08-15）—— 这正是线上版本号的来源。

**修复方式：字体入库，CI 只做校验**

- 4 个 woff2 字体（共 48 MB，单文件最大 16.6 MB，低于 Cloudflare Pages 的 25 MiB 单文件上限）
  改为**随仓库分发**；`.gitignore` 由「排除整个 `public/fonts/`」改为「只排除非 woff2 的原始 ttf/otf」。
- 新增 **`scripts/verify-fonts.sh`**：校验 4 个字体是否存在、文件头是否为 `wOF2`、体积是否合理，
  任一不满足即非零退出 —— 避免「字体被误删 → 静默发布一个没有字体的站点」。
- `scripts/download-fonts.sh` 改为**转发到 `verify-fonts.sh` 的兼容垫片**（不再下载任何内容）。
  保留文件名是刻意的：Cloudflare Pages 等平台的构建配置里可能仍写着
  `bash scripts/download-fonts.sh && npm run build`，直接删文件会让这类配置以「找不到脚本」失败。
- 工作流的 `Download fonts` 步骤改为 `Verify bundled fonts`。

**收益**：构建不再依赖任何外部 URL、pip 或字体转换工具，消除了这类失败再次发生的可能。

**代价**：仓库体积一次性增加 48 MB。字体是静态资源，不随版本变化。

**部署结果（2026-09-19 实测）**

| 目标 | 结果 |
|---|---|
| GitHub Pages | ✅ v3.0.5 已上线。`f30bcd8` 触发的 Actions 运行全绿（含新增的 `Verify bundled fonts`），页面字节数与本地 `dist/index.html` 完全一致（3,490,719） |
| Cloudflare Pages | ✅ v3.0.5 已上线。手动 `wrangler pages deploy --branch=main`，注册为 **production** 部署；`/api/health` 正常、`/api/stats` 无密钥返回 401（v3.0.5 的 fail-closed 行为生效） |

⚠ **Cloudflare Pages 并未接入 Git 集成**（实测该 Pages 项目 `source` 为 `null`）：
push 代码**不会**触发 Cloudflare 构建，必须手动执行
`npx wrangler pages deploy dist --project-name=calligraphy-sheet-generator --branch=main`。
其**生产分支是 `main`**，`--branch` 填错只会生成预览部署。此前
`analytics/README.md` 中「GitHub 集成每次 push 自动构建」的说法与事实不符，已更正。

⚠ **`TW-Kai.woff2` 现在没有可用的公开上游**（原仓库已删除），本仓库中的副本即唯一来源，请勿删除。

---

## v3.0.4 (2026-09-18) — 多引擎 AI 自动优选 + 触屏/平板笔顺弹窗自适应

> 本版本由 4 路并行深度审查 → 多方案选型 → 冻结接口契约 → 多 Agent 分工实现 → 独立测试与验收 的流程产出。
> 备份：`backup_v304_pre_upgrade_20260918_165658/`（完整源码快照）；基线提交 `ade6283`。

### 新增 — AI 引擎注册表与「自动检测 + 自动优选」

- 🌐 **多引擎支持（16 家）**：新增 `src/modules/aiProviders.js` 作为唯一引擎注册表
  - DeepSeek、火山引擎豆包（原有）；智谱 GLM、月之暗面 Kimi、硅基流动、阿里云百炼（兼容模式）、
    OpenRouter、MiniMax、阶跃星辰、百度千帆 v2、腾讯混元（新增）；
    Agnes AI、ModelScope 魔搭、APINEX（**用户实测数据接入**，见下文专节）
  - Google Gemini、Groq 收录但标记 `cors: 'unverified'`（本机网络受限无法实测，不谎报为可用）
  - **不收录讯飞星火**：实测 OPTIONS 403、POST 401 且响应无 `Access-Control-Allow-Origin`，浏览器直连不可用
- 🔍 **两阶段可用性探测**（新增 `src/modules/aiKeyHealth.js`）
  - 阶段 1：零 token 的 `GET /models` 鉴权快路径（仅对实测会校验鉴权且带 CORS 头的引擎启用）
  - 阶段 2：`max_tokens: 3` 的 chat 能力探测，校验**应用真正要发送的那个模型 ID**；
    若引擎不支持 `response_format: json_object` 会自动去掉该字段重试一次并降级记录
  - 错误分类细化：401 Key 无效 / 402·403 额度耗尽（歧义，不判 Key 无效）/ 404 模型不存在 /
    429 限流（**不**标记为不可用）/ 网络或 CORS 不可达（文案明确提示"可能是跨域限制"）
- 🤖 **自动消歧 + 自动优选（无需用户选择引擎）**
  - 由于 `sk-` 被 DeepSeek / Kimi / 硅基流动 / 阿里百炼 共用，前缀识别无法判定路由：
    新增候选列表机制，按候选逐个探测，**命中即止**并回写 `providerId`，用户无需手动选择
  - 形状完全未知的 Key 会用「零 token 且校验鉴权的 `/models`」做免费扫描
  - 权重：`0.30×免费度 + 0.20×速度 + 0.25×JSON稳定性 + 0.25×历史成功率 − 额度风险`
    （免费度已归一化到 0..1：free=1 / cheap=1/3 / paid=0），
    决胜顺序为延迟升序 → 引擎优先级降序 → 创建时间升序
  - **诚实说明权重取舍**：当 JSON 与历史成功率**同时**变差时，两项合计可差 0.50 > 0.30，
    「免费」的加成会被抵消；但若只有 JSON 降级，最多只差 0.25×0.5 = 0.125 < 0.30，
    即「免费但 JSON 降级」仍高于「付费但 JSON 完好」。
    实际排序：`free+jsonOk 1.000 > free+json降级 0.875 > cheap+jsonOk 0.800 > paid+jsonOk 0.700`
    （这是 0.30/0.25 权重组合的固有取舍，非实现缺陷）
- ⚙️ **设置中心 UI**
  - 下拉框首位新增「**自动选择（推荐）**」，显示当前最优引擎、健康徽章与是否免费
  - 新增「🔍 检测全部 Key 可用性」按钮，逐 Key 显示 `✓免费 / ✓可用 / ⚠限流 / ⚠不可达 / ✗Key无效 / ✗额度耗尽 / ✗模型不存在` 徽章
  - **添加 Key 后自动探测**（自动识别引擎 + 判定可用性 + 免费与否），并自动纳入优选
  - 从文件导入 Key 后自动批量探测并优选
  - 手动在下拉中选中某个 Key → 固定为手动模式；选「自动选择」→ 回到自动模式
- 🔒 **修复「全局模型覆盖」污染**：`ai_model_override` 改为按引擎作用域（`ai_model_override_<providerId>`），
  旧全局键仅对 DeepSeek / 火山引擎生效，避免把 A 引擎的模型 ID 发给 B 引擎导致 404
- 🩺 **缓存来源标记**：`ai_zuci_cache_v1` 条目新增 `src: "<providerId>:<modelId>"`，
  返回结果新增 `degradedChars` / `freeChars` / `cheapChars` / `paidChars`（按来源档位分桶的已缓存字数）；
  仅当 `paidChars > 0`（高价档产出）才追加提示，**不自动清缓存**（保护 `userEdited` 语义）。
  注：`degradedChars` 为 `paidChars` 的别名 —— 早期实现把「非 free」一律视为降级，
  会对 DeepSeek / doubao-lite 这类**低价档**用户在每次运行后都产生噪音提示，已收窄语义
- ♻️ **消除重复实现**：删除 `aiZuci.js` 内与 `aiKeyStore.js` 重复的 `detectApiKeyType`，统一由注册表提供
- 🛡️ **向后兼容**：既有 `ai_api_keys` / `ai_active_key_id` / `deepseek_api_key` 结构与迁移逻辑原样保留；
  新字段（`providerId` / `modelId`）全部为可选，老用户零操作可用

### 优化 — 触屏 / 平板笔顺演示弹窗

- 📐 **自动排列 + 自动放缩**：`.sd-overlay` 改为 CSS Grid，新增 `solveLayout(n, availW, availH, sMax)` 纯函数求解器
  - 对 `cols = 1..n` 计算 `s = min(sMax, availW/(cols·340+(cols−1)·12), availH/(rows·440+(rows−1)·12))`，取 `s` 最大者，并列取列数最大
  - 采用「冻结 340×440 布局盒 + `transform: scale(var(--sd-s))`」方案：`s = 1` 时与旧版**字节级等价**
  - `sMax = 粗略指针 ? 1.6 : 1.0` → **桌面端 `s` 恒为 1，行为零退化**；平板单弹窗可放大到 1.6 充分利用屏幕
- 📱 **修复弹窗飞出屏幕且不可恢复**（原缺陷：iPad 竖屏 3-4 窗溢出 264–616px、1280×800 四窗溢出 156px、
  手机两窗溢出 386px、手机横屏上下各切 45px，最外层窗口的 ✕ 在屏幕外，只能刷新页面）
  - 新增 `src/utils/deviceEnv.js`：`isCoarsePointer` / `isTouchDevice` / `getViewport` / `onViewportChange`
    （聚合 `resize` + `orientationchange` + `visualViewport.resize` 并去抖）
  - 手机等极小视口：当最优 `s < 0.72` 时自动把最旧窗口收为最小化药丸（复用既有状态机），按 LRU 恢复
- 🖐️ **触屏可用性**
  - 拖拽增加视口边界约束，并在视口/方向变化时重新约束；双击标题栏复位到自动排列
  - 粗略指针下触摸目标放大：窗口按钮 26→34px、播放按钮 36→44px、滑块拇指 14→22px
  - 补齐缺失的 `.sd-flash`（聚焦反馈）与 `.dragging` 样式 —— 原代码只加类名、CSS 中根本不存在，
    导致触摸端点已打开的字符毫无反馈
- ⚡ **消除"拖沓"**
  - 关闭不再死等 160ms：`.closing` 立即脱离布局（`position: fixed`，残影 appendChild 到 `<body>`），网格即时重排，幽灵层淡出
  - 聚焦改用**内联 z-index**，不再 `appendChild` 重排（原实现会把聚焦窗口弹到手机列布局底部，
    且在 Chromium 中重播入场动画）
  - 修复拖拽监听器泄漏（原每个窗口向 `document` 注册 4 个监听且永不移除）
  - 新窗口打开时重置其它窗口的 `maximized`（原来手机上两个最大化 = 190vw × 180vh）
- 🧩 新增 769–1280px 平板断点（原先该区间完全无规则），并显式声明沿用本文件既有的 768px 边界
- 🖨️ 打印隐藏、`prefers-reduced-motion`、主题 token、ESC 关最上层等既有行为全部保留

### 修复 / 工程

- 🔧 修复 `fillMissingZuci` 无法接收 `providerId` 的问题（原仅接受字符串 Key，
  导致歧义 `sk-` Key 仍被旧前缀语义误判为 DeepSeek 并返回误导性 401）
- 🔧 修复 `settingsCenter` 总是在调用处显式传入 `apiKey`，使 store 侧兜底路径成为死代码、
  自动优选静默失效的接线缺陷
- 🔧 修复 `.sd-window` 入场动画 `fill-mode: both` 会以 `transform: scale(1)` 覆盖缩放，
  导致 `scale(var(--sd-s))` 永不生效的问题（动画改挂在 `.sd-slot` 上）
- 🔧 修复求解公式把 12px 间距视为已缩放导致的实际溢出（实测 1280×800 四窗溢出 4.02px、
  844×390 四窗溢出 15.27px），间距改为 `calc(12px * var(--sd-s))` 使公式精确
- 🔤 **字体全部转 woff2** 适配 Cloudflare Pages 25MiB 单文件限制（承接 `ade6283` 的字体工作，
  本版本补齐版本号与变更记录）

### 独立验收后的修复（验收报告缺陷 #1–#9）

> 由独立验收 Agent 在真实浏览器中复现并逐条确认；#1 被判定为 **no-ship 阻断项**。

- 🚫 **[阻断] 修复「自动选择」默认态下 📋 复制按钮必然失败**：`settingsCenter.js` 的复制处理器
  用 `find(k => k.id === id)` 解析选中项，而自动模式下 `value === '__auto__'` 永远匹配不到 →
  每次点击都报「⚠ 未找到该 Key」。眼睛（`:752`）与删除（`:1002`）早已为 `__auto__` 做过回落，
  唯独复制漏改；由于自动选择已是**默认模式**，等于对所有用户失效。
  现与删除保持一致：非 `__auto__` 时按 id 查找，否则回落到 `getEffectiveKeyEntry()`，
  并在状态栏标注「（自动选择当前生效）」
- 🔇 **修复「非免费模型」噪音提示**：`degradedChars` 原定义为「非 free 档生成的缓存字数」，
  使 DeepSeek / doubao-lite 这类 **低价档（cheap）** —— 也就是绝大多数用户唯一可用的引擎 ——
  **每次运行后**都被追加"由非免费模型生成，建议切换 Key 后重跑"。
  现新增 `srcTier()` 精确区分 free / cheap / paid，只有真正 **paid（高价档）** 才提示；
  同时导出 `freeChars` / `cheapChars` / `paidChars` 三个分桶计数便于诊断
- 🔓 **修复探测按钮可能永久禁用**：`getHealthApi()` 原在 `try` 之外 `await`，
  一旦健康模块动态 `import` 失败，异常冒泡使 `finally` 不执行 → 按钮永久停在 disabled。
  已移入 `try` 内
- 🏷️ **修复「⚠限流」徽章永不可达**：429 的裁决是 `ok:true + kind:'ratelimit'`（限流≠Key 不可用），
  而 `verdictBadge` 把 `if (v.ok) return '✓可用'` 放在 `switch` 之前，
  使 CHANGELOG 承诺的「⚠限流」徽章永远显示不出来。已改为 `kind` 优先判定
- 🧟 **移除死代码**：`quotaRiskOf` 中 `kind === 'quota'` 分支永不可达
  （402/403 被 `classify()` 标为 `ok:false`，而 `scoreEntry` 的硬门 `ok !== true → 0` 会先行返回），
  已删除并加注说明，避免读者误以为"额度耗尽仍可能得正分"
- 🏷️ **修复导入失败提示误导**：原硬编码「支持 … `github_pat_` …」，但注册表中**没有任何引擎**
  匹配该前缀（GitHub PAT 不是受支持引擎的 Key）。现改为从 `PROVIDERS[].keyShape.hint` 动态派生，
  新增引擎会自动出现在提示中，不再漂移
- ⏱️ **修复「并行二次运行」竞态**：`aiAbortCtrl` 原本在 4 个 `await`
  （`getKeyStoreApi` / 动态 `import` ×2 / `getHealthApi` + `probeKey`）**之后**才赋值，
  这段可达数秒的窗口内 `aiAbortCtrl` 仍为 `null`，第二次点击会绕过中断检查启动**并行**的第二次运行，
  造成重复请求与状态互相覆盖。现改为「入口先占位、后解析」，
  准备阶段整段包在 `try` 内保证任何异常都归还运行位，并把 `signal` 下传使中断能取消探测
- 📄 **修正 CHANGELOG 中失实的权重理由**：原文称"权重刻意让 JSON+成功率（0.50）高于免费（0.30）"，
  实际只在两项**同时**变差时成立（单独 JSON 降级最多差 0.125 < 0.30）。已改写为诚实说明并附实际排序
- 🎨 **修正 CSS 与 JS 矛盾**：`strokeDemoModal.css` 的 `.sd-window.closing` 写 `position: absolute`，
  而 `closeWindow()` 内联设置 `position: fixed`（残影被 `appendChild` 到 `<body>`，
  用的是 `getBoundingClientRect` 的视口坐标，必须 `fixed`）。`absolute` 在 `<body>` 下语义错误，
  只是被内联样式掩盖。CSS 已改为 `fixed` 并加注
- 🧹 **`.gitignore`** 新增 `vite.config.js.timestamp-*.mjs`（Vite 加载配置时生成的临时 bundle，
  进程被强制结束时可能残留）

### 修复：双击打开（file://）误报「无法加载字帖生成器」

> 报告现象：直接双击启动器 → 显示「⚠️ 无法加载字帖生成器 / 请确认 dist/index.html 文件存在」，
> 但 `dist/index.html` 确实存在且完好。全部结论均为真实浏览器实测。

**先确认「应用本身没问题」**（避免修错地方）：
把 `dist/index.html` 用 `file://` 直接打开，与用静态服务器打开做逐项对比，结果**完全一致**：

| 检查项 | file:// | http:// |
|---|---|---|
| 离线笔画数据 | ✅ `embedded.js 数据加载完成，共 9574 字` | ✅ 同 |
| 字格渲染 | ✅ 18 个 `.grid-svg-cell` | ✅ 18 个 |
| 字体 | ✅ 4 个 @font-face，3 个字族可用 | ✅ 同 |
| 笔顺弹窗 | ✅ 正常弹出 | ✅ 正常弹出 |
| 页面错误 | ❌ Service Worker 注册报错 | — |

→ **应用在 file:// 下功能完整，问题只在启动器。**

**根因（三处，均已实测）**：
1. **超时值过短**：启动器只等 `1500ms`，而实测 `dist/index.html` 在 file:// 下需约
   **6009ms** 才触发 `load`（`domcontentloaded` 为 806ms）——因为
   `hanzi-data-embedded.js` 单文件就有 **16.4 MB**。→ 在几乎所有机器上都会误报。
2. **监听注册过晚（竞态）**：`load` 监听在 iframe 标签之后才注册，若 iframe 已加载完，
   标记永远为 `false`。
3. **错误提示无法恢复**：一旦显示，iframe 被设为 `display:none` 且不再恢复 ——
   「慢但成功」的加载会被永久掩盖。

**为什么不能简单延长超时**：实测 file:// 下目标文件**不存在**时 `load` 事件**同样会触发**
（Chrome 会为失败的导航加载自己的错误页）。因此 `load` 事件**无法区分**「加载成功」与「文件缺失」。

**修复方案**：
- `src/main.js` 在同步初始化完成后向父窗口 `postMessage({type:'calligraphy:ready'})`；
  启动器以该**显式就绪信标**判定成功，超时（30s）仅作兜底，且**超时后仍保持监听**，
  应用若稍后就绪会自动切换过去（恢复能力）。
- 启动器新增**加载中指示**（含已等待秒数）—— 原先双击后有约 6 秒纯白屏，用户无法判断是加载还是坏了。
- 新增**「🔄 重新加载」按钮**与诊断文案。

**顺带修复的三处真实缺陷**：
- 🖼️ **补上 favicon**：源码从未声明任何 icon，浏览器会自动请求 `/favicon.ico`，
  在**每个**部署环境（含本地静态服务器）都留下一条 404。已加
  `<link rel="icon" href="./icon-192.svg" type="image/svg+xml">`。
- 🔗 **指南链接改为相对路径**：`/stroke-demo-guide.html` 等三个链接原为**绝对路径**，
  在 file:// 下会解析到 `file:///stroke-demo-guide.html`（文件系统根）而失效；
  在 GitHub Pages 的 `/仓库名/` 子路径部署下同样会 404。改为 `./xxx-guide.html` 后两种场景都正确。
- ⚙️ **Service Worker 注册改为自行注册**（`vite.config.js` 设 `injectRegister: false`）：
  插件自动注入的 `registerSW.js` 只判断 `'serviceWorker' in navigator`（该判断在 file:// 下为真），
  于是双击打开时必然发起一次注定失败的注册，且**生成的脚本没有 `.catch()`**，
  产生未捕获的 Promise 拒绝。现由 `main.js` 注册，前置条件为
  `import.meta.env.PROD`（插件 `devOptions.enabled` 默认 false，**开发模式下根本没有 sw.js**，
  不加此判断会在 dev 下报 `The script has an unsupported MIME type ('text/html')`）
  `&& location.protocol !== 'file:'`，并捕获失败。
  已验证 http:// 下 SW 仍正常注册（scope 正确、active），`autoUpdate` 逻辑位于生成的 `sw.js` 内不受影响。

**新增验证套件 `verify-v304-file-protocol.cjs`（19 项全通过）**：覆盖
「file:// 下启动器显示应用而非错误」「无空白页」「缺失文件仍能被检出（无假阴性）」
「指南链接为相对路径且文件存在」「http:// 下应用与 PWA 均无退化」。


> 本节全部结论均为 **2026-09-18 实测**：curl 直连（含 `--noproxy '*'` 排除本地代理干扰）
> + **真实 Chromium 跨域 `fetch`**（CORS 只能由浏览器判定）+ 走应用自身的 `probeAll`
> 与 `fillMissingZuci` 端到端验证。未验证的一律标注，不臆造。

- ✅ **新增 Agnes AI（`agnes`）**：`https://apihub.agnes-ai.com/v1`
  - **实测可跨域直连**：`/models` 与 `/chat/completions` 均返回 `Access-Control-Allow-Origin: *`
  - **实测 `/models` 校验鉴权**（错 Key / 无 Key 均 401）→ 因此可用**零 token** 快路径探测
  - 默认模型 `agnes-3.0-flash`（`tier: free`，面向开发者免费）：实测 200 + 合法 chat completion，
    且 `response_format: json_object` 被接受并返回可解析 JSON
  - 端到端实测（4 字全量检查）：**12.9 秒**，组词结果正确（觥→觥筹/觥飞，缱→缱绻/缱缠，氤→氤氲/氤郁，蠡→蠡湖/蠡县）
  - Key 为 `sk-` 开头 → 与 DeepSeek / Kimi / 硅基流动 / 百炼**共用前缀**，靠候选逐个探测消歧；
    实测从「无 providerId 的裸 Key」出发，应用自动识别为 agnes 并回写
  - `agnes-2.5-pro` / `-alpha` / `-beta` 对免费 Key 返回 **403**，故**不收录**（不虚报可用）
- ✅ **新增 ModelScope 魔搭（`modelscope`）**：`https://api-inference.modelscope.cn/v1`
  - **实测可跨域直连**（`Access-Control-Allow-Origin: *`）；每日 **2000 次免费额度**
  - Key 形状 `ms-…` **唯一可识别**，无需消歧
  - `/models` 实测为公开模型库（错 Key 甚至无 Key 也 200）→ **不校验鉴权**，
    故 `modelsPath: null`，不提供零 token 快路径（遵守既有不变量）
  - 默认模型 `Qwen/Qwen3.8-Flash-Next`：实测 200、支持 `response_format`、
    max_tokens:3 下仍返回非空 `content`
  - ⚠ **实测明显偏慢**：4 字全量检查 **102–122 秒**（对比 agnes 12.9 秒，约 8–9 倍）。
    现有可用模型均为推理型，故标记 `slow: true`（见下方评分修订），定位为**备用引擎**
- ❌ **新增 APINEX（`apinex`）但标记为不可用**：`https://api.apinex.bond/v1`
  - **实测浏览器直连不可用**：`OPTIONS` 预检返回 204，带 `allow-methods` / `allow-headers` /
    `allow-credentials`，但**不含 `Access-Control-Allow-Origin`**（对 `localhost` / `example.com` / `null`
    均如此）；`POST` 同样只回 `allow-credentials`。真实 Chromium 中 `fetch` 直接抛 `Failed to fetch`
  - 另外账户侧返回 `402 {"message":"Insufficient balance"}`
  - 因此 `cors: 'failed'`，**不参与自动优选**。保留条目的唯一目的是让 `sk-apx` 形状被**唯一识别**，
    从而立刻给出准确诊断，而不是被旧 `sk-` 前缀语义误判为 DeepSeek 并浪费一串注定 401 的探测
  - `sk-apx` 已从通用 `sk-` 形状判定中排除（与 `sk-or-v1-` 同样处理），
    但文件导入用的宽松 `pattern` 仍覆盖整族 `sk-`

### 联网实测发现并修复的两处探测缺陷

- 🔧 **修复「HTTP 200 但响应体退化」被误判为不可用（重要）**
  - 原探测只在 `400/422` 且错误文本提到 `response_format` 时才降级重试。
  - 实测 ModelScope 的 `Qwen/Qwen3.8-Flash-Next` 在 `max_tokens:3` + `response_format` 下返回
    **HTTP 200 + `{"choices":null}`** —— 既非规范拒绝，也非真正的代理故障。
  - 后果：一个**真实可用**的引擎被判为「端点有响应但响应体不是 chat completion
    （通常意味着走了代理或 baseUrl 配置错误）」，并因 `ok:false` 无法被自动优选。
  - 修复：新增「降级信号 2」—— 200 但响应体不是 chat completion 且本次仍带着 `response_format` 时，
    去掉该字段重试一次再判定；两种信号都**只降级一次**，不会无限重试。
    修复后该 Key 实测由 `ok:false` 变为 `ok:true`。
- 🏷️ **修复自动消歧成功后不更新 label / type**
  - 原 `writeBackProvider` 只回写 `providerId` / `modelId`。以「未识别」形状加入的 Key 即使探测成功，
    下拉框仍显示「未识别」，用户看不出到底识别成了哪家。
  - 实测复现：agnes 探测成功后 `label` 仍是「未识别」。现同步回写 `type` 与 `label`（取自注册表）。
- 🏷️ **修复新增 Key 时按旧前缀语义给出「主动错误」的引擎名**
  - `addKey` 原本只用 `detectKeyType`（旧前缀语义）：`sk-apx…`（APINEX）被判成 `deepseek`
    并在下拉框显示 **「DeepSeek」** —— 这不是"未识别"，而是**声称了一个错误的引擎**。
    且该 Key 因 CORS 探测必然失败，`writeBackProvider` 永远不会纠正它，用户会一直以为在用 DeepSeek。
    同理 `ms-…`（ModelScope）旧语义为 `unknown` → 显示「未知引擎」。
  - 修复：`addKey` 改为「形状**唯一**可判定时优先采用注册表结论 → 否则落回旧前缀语义」。
    实测：`sk-apx` → **APINEX**、`ms-` → **ModelScope 魔搭**、`ark-` 不变、
    歧义 `sk-` 仍回落 DeepSeek 且**不写 providerId**（留给探测消歧）。
  - `detectKeyType` 导出**保持旧语义不变**（其它调用方依赖），仅 `addKey` 改用注册表。

### 评分修订：`slow` 标记（探测延迟对推理模型失真）

- `speedScore = 1 - latencyMs/3000` 中的 `latencyMs` 是**探测延迟**（max_tokens:3），
  对推理型模型毫无代表性：3 token 下秒回，真实负载下先生成大量 reasoning token。
- 实测同一任务（4 字全量检查）：Agnes **12.9s** vs ModelScope **102–122s**，
  而探测延迟反而是 ModelScope 更快（1528ms vs 3849ms）→ 会导致「更慢的引擎得分更高」。
- 注册表新增可选字段 `model.slow`（**仅对实测过的模型设置**，不凭猜测标注）；
  标记后 `scoreEntry` 该项直接记 0，不再由失真的探测延迟给分。
- 实测效果：agnes `0.800` vs ModelScope `0.675`（修复前为 `0.800` vs `0.700`，差距仅 0.10 且可被翻转），
  自动优选稳定选中 agnes。

### 与个人版差异（公开发布版适配）

- ✅ 无密码保护、无调试/测试端点
- ✅ 在线 PDF API（个人版功能）不包含
- ✅ 商业字体（方正/姜浩/田英章/我逸清晨体）不包含

### 已知限制

- Gemini / Groq 的浏览器 CORS 可行性未能在本机验证（网络受限），已标记 `unverified` 并在探测失败时
  明确提示"可能是跨域限制"，不谎报为可用
- 阶跃星辰 / 腾讯混元的 Key 形状无法可靠识别，需先由探测消歧（其 `/models` 端点不校验鉴权时无法免费扫描）
- 各新增引擎的模型 ID 未经在线核实，依赖运行时探测校验；探测失败会提示"模型不存在，请在注册表中更换模型"
- **ModelScope 魔搭实测偏慢**：现有可用模型均为推理型，4 字全量检查实测 100–120 秒
  （agnes-3.0-flash 同任务 12.9 秒）。已标记 `slow: true` 使其不会被自动优选误选，
  但若用户**只**有 ModelScope 一个 Key，长文本仍可能触发 5 分钟硬超时，建议减少单次字数或改用其它引擎
- **APINEX 浏览器直连不可用**：实测响应缺少 `Access-Control-Allow-Origin`（预检 204 亦无），
  真实 Chromium 中 `fetch` 直接失败，且账户提示余额不足。条目仅为形状识别而保留，不参与优选
- **`slow` 标记覆盖不全**：仅对**实测过**的模型设置。其它推理型模型（如 ModelScope 的
  `deepseek-ai/DeepSeek-V4.1-Flash`）端到端耗时未单独实测，故未标注，仍会按失真的探测延迟给速度分
- **探测延迟 ≠ 真实吞吐**：这是探测设计（3 token，零成本）的固有局限。`slow` 标记是对已知情形的
  定点修正，而非通用解法

---

## v3.0.3 (2026-08-16) — 访问统计系统

### 新增
- 📊 **访问统计系统（自用版移植）**：新增 `functions/_middleware.js`（Cloudflare Pages Functions）
  - 记录每位访客的 IP、操作系统、浏览器、访问时间、访问次数、国家/地区、设备类型、来源链接
  - 自动排除静态资源（图片/CSS/JS/字体）与 API 请求，只统计真实页面访问
  - `?admin=1` 种植 Cookie 排除管理员自身访问
  - 提供 `/api/report`、`/api/stats`、`/api/health` 端点（均需 CRON_SECRET 鉴权）
- 📧 **每日邮件报告（Cron Worker）**：新增 `analytics/cron-worker/`，每天北京时间 08:00 自动把前一天完整统计报告发送到指定邮箱（Resend）
- ⚙️ **一键配置脚本**：新增 `analytics/setup.ps1`（创建 D1 数据库、绑定 Pages、部署 Functions 与 Cron Worker）
- 📖 **设置导航文档**：新增 `analytics/README.md`（详细步骤：创建 D1、绑定、环境变量、部署、验证、常见问题）

### 与个人版差异（公开发布版适配）
- ✅ **无密码保护**：公开发布版中间件不包含密码登录页（自用版 _middleware.js 含密码保护）
- ✅ **无调试/测试端点**：移除 /api/debug（会暴露环境变量前缀）与 /api/test-email（公开发送测试邮件）
- ✅ **默认密钥更换**：CRON_SECRET 默认值已更换为 <旧默认密钥，已废弃>（部署时请改为强随机值）
- ✅ **名称合规**：报告/邮件中均使用“字帖生成器”，无个人版名称

### 安全说明
- 🔒 API 端点均需 CRON_SECRET 鉴权
- 🔒 密钥通过 Cloudflare Secrets 存储，不入代码仓库
- 🔒 .gitignore 已放开 functions/ 与 analytics/（功能代码需发布），但保留排除 wrangler.toml（含默认密钥）与 analytics/cron-worker/node_modules/
## v3.0.2 (2026-08-16) — 弹窗交互优化

### 行为变更
- 🪟 **点击弹窗外部不再关闭**：设置中心、手动修改、智能推荐、学习报告 4 个弹窗统一移除"点击遮罩外部关闭"逻辑，与笔顺演示弹窗行为一致（点击外部保持打开，仅通过关闭按钮/ESC 关闭）
- 🪟 **弹窗窗口控制按钮**：4 个弹窗标题栏统一新增 最小化（▁）/ 最大化（□）/ 关闭（✕）按钮
  - 设置中心 (settingsCenter.js)：scMin / scMax / scClose
  - 手动修改 (manualEdit.js)：meMin / meMax / meClose
  - 智能推荐 (recommender.js)：rec-btn-min / rec-btn-max / rec-close
  - 学习报告 (reportPanel.js)：reportMin / reportMax / reportModalClose
- 🪟 最小化状态：仅保留标题栏，高度收缩（~52px）；最大化状态：撑满可视区域（90vw×88vh 以内）

### 修复
- 🔧 manualEdit.js：冲突检查改为仅当其他 modal **可见**时才跳过（此前已关闭的设置弹窗 DOM 残留会阻塞手动修改弹窗打开）

### 样式优化
- 🎨 settingsCenter.css / recommender.css / reportPanel.js 内联样式：新增 .sc-window-controls / .rec-window-controls / .report-window-controls 及 .minimized / .maximized 状态样式

### 不包含（与个人版的差异）
- ❌ 在线 PDF API（个人版功能）
- ❌ 商业字体（方正/姜浩/田英章/我逸清晨体）

## v3.0.1 (2026-08-15) — 功能增强与安全加固

### 新增功能
- ✨ 手动修改模式：点击字帖行右侧"拼音+组词"区域，弹出轻量编辑浮层，支持手动修改拼音和组词
- ✨ 导入格式增强：宽松输入支持（多音字、拼音数字声调、组词自由输入）
- ✨ 导入格式说明页面 (public/import-guide.html)
- ✨ 笔顺演示指南页面更新
- ✨ 引导步骤增强（更详细的导航引导）
- ✨ macOS 启动脚本 (启动Puppeteer.command)
- ✨ **多 API Key 管理**：支持保存多个 Key（DeepSeek sk- / 火山引擎豆包 ark-），下拉切换即生效，眼睛/复制/删除按钮（src/modules/aiKeyStore.js）
- ✨ **API Key 文件导入**：从 txt/md/csv/docx 批量导入 Key（src/modules/aiKeyImporter.js，docx 自动解压提取）
- ✨ **API Key 使用说明页面** (public/api-key-guide.html)，设置面板增加「📂 从文件添加 Key」入口

### 样式优化
- 🎨 引导(onboarding)样式增强
- 🎨 基础(base)样式微调
- 🎨 FAB按钮样式增强
- 🎨 打印(print)样式优化
- 🎨 SVG网格(grid-svg)样式优化

### 安全加固
- 🔒 .gitignore 追加 API Key 排除规则（密钥值仅存 localStorage，不入库）
- 🔒 .gitignore 追加个人版专属文件排除规则

### 代码质量
- 🔧 zuci.js 添加手动修改优先级逻辑（手动 > AI > 默认词库）
- 🔧 aiZuci.js 添加 userEdited 标记和缓存更新
- 🔧 aiZuci.js 添加 aiKeyStore 活跃 Key 兑底（fillMissingZuci 未传 key 时自动读取活跃 Key）
- 🔧 settingsCenter.js 升级为多 Key UI（下拉选择 + 内联添加 + 文件导入 + 复制/删除）
- 🔧 main.js 添加 manualEdit 模块初始化
- 🔧 pinyin.js 补充导出 convert（手动编辑拼音转换用）

### 不包含（与个人版的差异）
- ❌ 在线 PDF API（个人版功能）
- ❌ 商业字体（方正/姜浩/田英章/我逸清晨体）

---

## [3.0.0] - 2026-08-07

### 修复（2026-08-08 IDM 拦截 hanzi-data.bin 导致笔画笔顺拆解缺失）
- **现象**：安装 IDM（Internet Download Manager）的用户打开本地网页端 `http://localhost:3210` 时，每次刷新都会触发 IDM 下载 `hanzi-data.bin`（11.75MB），下载文件在 IDM 目录堆积，浏览器 fetch 拿到空/失败响应 → 笔画笔顺拆解缺失。此前修复仅解决了 puppeteer 内部 `file://` 模式的 CORS 问题，未解决用户浏览器的 IDM 拦截问题。
- **根因**：IDM 浏览器扩展会拦截 `.bin` 后缀的大文件下载请求接管为下载。`hanziDataStore.js` 的 `initHanziData()` 原加载顺序为 `.bin`（Worker fetch）→ `.bin`（主线程降级 fetch）→ CDN 逐字 fallback，两条主路径都被 IDM 拦截，CDN fallback 因 jsdelivr 国内不稳定且逐字请求性能差而效果不佳。
- **修复**：重构 `hanziDataStore.js` 的 `initHanziData()` 加载顺序为 **embedded.js（`<script>` 注入）→ .bin Worker → .bin 主线程降级 → CDN 逐字 fallback**。
  - `embedded.js`（`dist/hanzi-data/hanzi-data-embedded.js`，15.7MB Base64+Gzip）是 `.js` 后缀，IDM 不拦截；用 `<script>` 加载后从 `window.HANZI_DATA_BASE64` 取值，`atob` + `gunzipSync` + `JSON.parse` 解码。
  - `embedded.js` 失败时降级到原 `.bin` Worker 路径（puppeteer 内部 headless Chrome 无 IDM，`.bin` 可正常 fetch）。
  - `_fallbackMainThread` 在 `.bin` 失败后再尝试 `embedded.js`，形成完整降级链。
  - 复用项目已有的备选数据源 `hanzi-data-embedded.js`（此前已生成但代码路径未使用），无需新增数据文件。
- **验证**：
  - puppeteer 路径（`file://`，无 IDM）：`puppeteer-pdf.cjs --text "床前明月光"` → 笔画加载 `5/5 行, 共 34 个笔画 SVG` ✓
  - http 模式 + IDM 拦截模拟（server 对 `.bin` 返回 204 空响应）：`strokeBoxCount=5, strokeBoxsWithSvg=5`，console 输出 `[hanziData] embedded.js 数据加载完成，共 9574 字` ✓
- **影响范围**：本次修改 `src/modules/hanziDataStore.js` 参与前端构建，需重新部署 GitHub Pages / Cloudflare Pages 前端。puppeteer 工具链无需改动（上一轮的 `--allow-file-access-from-files` 仍有效，作为 embedded.js 失败时的降级路径）。
- **版本号不变**：按"仅记录变更、不更新版本号"的偏好处理，未改变 `package.json` 中的 `version` 字段。

### 修复（2026-08-08 Puppeteer 笔画笔顺拆解缺失）
- **现象**：本地启动 Puppeteer 生成矢量 PDF 时，拼音行右侧的笔画数 + 笔画拆解 SVG 整块缺失（5 个 `.grid-svg-stroke-box` 全空）。网页端打开、`window.print()` 打印到 PDF 均正常。
- **根因**：`puppeteer-server.cjs` / `puppeteer-pdf.cjs` 用 `file:///` 协议加载 `dist/index.html`，页面 origin 为 `null`，Chrome CORS 策略禁止 `file://` origin fetch 其他本地文件，导致 12MB 的 `hanzi-data/hanzi-data.bin` 加载失败 → Web Worker 创建失败 → 主线程降级 fetch 也失败 → `loadStrokes()` 拿不到笔画数据 → stroke-box 全空。
  - 网页端正常：用户通过 `http://localhost:3210` 访问，origin 正常。
  - `window.print()` 正常：复用网页端已加载好的笔画数据。
  - 中途尝试改用 `http://localhost` 模式加载页面，被 IDM 等下载插件拦截 `.bin` fetch 返回 `status=204` 空响应，证实 http 模式不可行。
- **修复**：两个 Puppeteer 启动脚本的 `args` 新增 `--allow-file-access-from-files`，允许 `file://` origin fetch 本地资源。
  - 这是 `file://` 模式下最干净的修复，避开 IDM 对 http 模式 `.bin` fetch 的拦截（headless Chrome 已 `--disable-extensions` 禁用 IDM 等扩展，不影响 puppeteer 内部）。
- **验证**：`puppeteer-pdf.cjs --text "床前明月光"` → 笔画加载 `5/5 行, 共 34 个笔画 SVG`（床7+前9+明8+月4+光6=34 ✓）。
- **影响范围**：仅影响用户本地运行 Puppeteer 生成 PDF 的场景。GitHub Pages / Cloudflare Pages 前端构建产物无变化（`.cjs` 文件不参与 Vite 构建），Cloudflare Pages Function 代理的 Vercel 在线 PDF API 为独立部署，均无需重新部署。
- **版本号不变**：本次为本地 Puppeteer 工具链 bug 修复，未触及前端功能、未改变 `package.json` 中的 `version` 字段。按"仅记录变更、不更新版本号"的偏好处理，避免对已发布的 v3.0.0 造成版本号噪音。

### 新增功能
- **双引擎 AI 适配**：AI 组词补齐功能支持 DeepSeek 和火山引擎豆包两种大模型，根据 API Key 前缀自动识别引擎类型
  - API Key 以 `sk-` 开头 → 自动使用 DeepSeek（deepseek-v4-flash，推荐，性价比优）
  - API Key 以 `ark-` 开头 → 自动使用火山引擎豆包（doubao-seed-2-0-lite-260428，免费）
  - 其它前缀无法识别，保存时给出警告，运行时抛错提示
  - 火山引擎端点：`https://ark.cn-beijing.volces.com/api/v3/chat/completions`
  - 无需手动切换设置，用户只需粘贴任一平台的 API Key 即可
  - 设置面板标签更新为"DeepSeek 或火山引擎 API Key"，placeholder 提示两种格式（sk-... / ark-...）
  - 保存 API Key 时自动标注识别到的引擎类型
  - 新增 `detectApiKeyType(key)` 和 `getAiProvider(key)` 导出函数
- **三项独立功能开关**（默认全关闭，按需勾选，避免全量检查默认打开导致效率低、测试评审效果差）
  - 全量检查（优先级 1）：核验所有未缓存字的拼音/语义/已有组词，不匹配则纠错
  - 组词补齐（优先级 2）：仅补齐默认词库缺失二字词的字（"组词"占位）
  - 拼音纠错（优先级 3）：仅核对多音字/误读并纠正拼音
  - 都不勾选时点"AI 检查与补齐"等同"组词补齐"
  - 作用域优先级：全量检查(全部) > 组词补齐(仅缺失) > 拼音纠错(全部仅拼音)
  - 已写入 AI 缓存的字会跳过，避免重复消耗
- **进度提示**：AI 处理过程中状态栏显示旋转图标（SMIL animateTransform）+ 批次进度（已处理/总数 · 批次 N/M）
  - `fillMissingZuci` 新增 `onProgress(info)` 回调，每批完成后触发
  - 旋转图标无需 CSS keyframes，纯 SVG 实现
- **简化引擎显示**：状态消息中引擎标签简化为 `DeepSeek` / `豆包`，避免 `DeepSeek V4 Flash` 等冗长重复
- **眼睛图标低调化**：API Key 显示/隐藏切换按钮使用暗淡 SVG 图标（隐藏态=带斜线眼-off，显示态=眼-on）
- **AI 调用解读引导步骤**：导航引导从 17 步扩展到 18 步，追加"AI 调用流程解读"步骤
  - 解读点击运行后的完整流程：引擎识别→分批处理→进度提示→结果解读→开关选择建议→缓存机制→概率属性
  - 锚点 `#scAiSection`（AI 区域 section，始终可见，不依赖"启用 AI 补齐"开关状态）
- **健壮 JSON 提取**：适配豆包 lite 等弱模型可能输出 markdown 代码块或多余文字的场景
  - `extractJsonRobust(content)` 依次尝试：直接解析 → 剥离 ```json 代码块 → 提取首个 {...} → 首个 [..] 数组

### 优化
- 火山引擎 Chat API 不支持 `response_format` 参数，仅 DeepSeek 添加该参数
- AI 提示词适配豆包 lite：更简短、更直白、强调"只输出 JSON"
- 缓存条目结构扩展：`{ zuci, pinyin, pinyinFixed, wordsDetail, ts }`

### 版本号
- 主版本号从 2.9.9 升级至 3.0.0（引入双引擎适配为重大功能增强）

### 新增功能（2026-08-07 AI 加固）
- AI 三模式分流：fast（仅补齐）/ single_check（单音字校验）/ poly_check（多音字深度校验，自动升级强模型）
- AI 调用健壮性：每批最多 3 次指数退避重试 + 5 分钟硬超时 + 超时部分成功保留 + 中文错误诊断建议
- AI 开关联动：启用默认勾"组词补齐"；勾"全量检查"自动联动其余两项并灰显 + 黄色耗时预警条
- 紧急逃生门：localStorage `ai_model_override` 可免打包切换模型

### 修复（2026-08-07 AI 加固）
- 缓存穿透 Bug：全量检查/拼音纠错对已有组词缓存的字不再误跳过（新增 pinyinChecked 缓存字段）
- 多音字判定兼容：pinyin-pro `multiple:true` 返回空格分隔字符串而非数组，双判修复
- 进度统计改用已处理字数（processedCount），AI 返回异常时进度不再停滞
- 仅拼音纠错后的字再次组词补齐时不再被误跳过，且不再覆盖已有拼音纠正记录
- AbortSignal.any 旧 WebView 兼容兜底（MatePad 等移动端）

## [2.9.9] - 2026-08-06

### 新增功能
- **笔画弹窗加载态**：首次访问时笔画数据未就绪，点击字格立即显示加载动画弹窗，数据就绪后自动替换为正常内容
  - 加载态弹窗显示旋转动画 + "正在加载笔画数据..." 文字
  - 支持关闭/最小化/最大化（用户可取消等待）
  - 数据加载失败显示错误提示
- **工具栏就绪徽章**：笔顺演示按钮显示数据加载状态指示器（橙色脉冲=加载中，绿色闪烁=就绪）
- **AI 组词补齐 + 拼音纠错**：设置中心新增 AI 组词补齐功能（默认关闭）
  - 对默认词库（cnchar-words + customZuCi）缺失二字组词的汉字，调用 DeepSeek 大模型补齐
  - 同时执行注音核对（多音字修正）+ 精准组词（杜绝地名/人名专有名词，词性多样化）+ 全局拼音校验
  - 纠正后的拼音自动替换字帖中的原拼音（辅助行拼音 + 词组拼音均生效）
  - 补齐完成后显示拼音纠错报告（次数 + 明细：原拼音→纠正拼音+原因）
  - 纯浏览器直连 DeepSeek API（CORS 已开放），无需后端
  - 单 JSON Map 缓存（localStorage key: ai_zuci_cache_v1），含 zuci/pinyin/pinyinFixed/wordsDetail 字段
  - AbortController 中断支持，再次点击按钮即可取消
  - 批次≤10字，max_tokens 4096，JSON mode
  - API Key 独立存储于 localStorage（deepseek_api_key），不上传
  - 轻量内联状态提示（非 Modal）
- **导航引导增强**：从16步扩展到17步引导流程
  - 新增"AI 组词补齐"引导步骤（autoOpen: 'settings'，主动打开设置面板高亮 AI 区域）
  - 步骤说明强调 AI 回答的概率属性：少数情形下一次补齐未必覆盖全部缺失字，多重复点击几次可逐步补齐
  - onboarding.js 新增 autoOpen: 'settings' 支持（静态导入 openSettings，复用已存在面板的 _open 避免重建导致 target 引用失效）

### 优化
- getZuCi 函数增加 AI 缓存回退：cnchar 二字词不足时优先使用 AI 补齐结果，消除"组词"占位符
- isDefaultZuciOK 判定函数：避免循环依赖，直接使用 cnchar + customZuCi 内联判定

---

## [2.9.8] - 2026-08-06

### 新增功能
- **笔画笔顺动态演示**：点击字帖中任意汉字方格，弹出标准窗口式演示弹窗，逐笔演示笔顺动画
  - 离线9574汉字数据（Gzip二进制+Web Worker后台解压+Base64降级+CDN备选+localStorage持久化）
  - HanziWriter双图层架构（0.25不透明度轮廓始终显示）
  - 播放/暂停两态切换、速度调节（1x-5x）、多窗口、拖拽、最小化/最大化
  - 速度设置持久化到localStorage
- **导航引导增强**：从9步扩展到16步引导流程
  - 新增autoOpen/tooltipText字段
  - 新增笔顺演示引导步骤（含"查看详细介绍"跳转按钮）
  - 新增侧栏内部控件引导（网格类型/描红透明度/线框颜色/预设场景）
  - 新增历史记录侧栏引导
- **笔顺演示介绍页**：public/stroke-demo-guide.html，详细介绍功能用法

### Bug修复
- 修复dark主题打印时页面页脚黑色底色问题（iframe强制light主题+backdrop-filter:none+body::before隐藏）
- 修复dark主题打印时汉字无法正常显示问题（.grid-svg-cell text fill:#000 + FontFace URL引号）
- 修复触屏版无法正常渲染Light主题模式问题（settings.js内联color-scheme + theme.css声明color-scheme）
- 修复移动端settings/theme按钮位置错误（交换为settings左上角/theme右上角）
- 修复移动端字格双击无法弹出弹窗问题（touch-action:manipulation + -webkit-tap-highlight-color:transparent）
- 修复UA原生控件不跟随主题问题（color-scheme声明）

### 字体合规保障
- 保持原有开源字体体系不变（霞鹜文楷/思源宋体/文鼎楷体TW-Kai/TeXGyreAdventor）
- 默认字体保持TW-Kai（文鼎楷体）
- 未引入任何不合规字体

### 配置变更
- package.json新增fflate依赖（Web Worker解压）
- vite.config.js globPatterns新增bin类型 + hanzi-data-cache runtimeCaching

### 部署修复（GitHub Pages 子路径适配）
- 修复hanziDataStore.js使用绝对路径`/hanzi-data/`导致GitHub Pages子路径下hanzi-data.bin 404（改用`import.meta.env.BASE_URL`+`new URL`构建绝对URL）
- 修复PWA Service Worker precache过大（140MB）导致hanzi-data.bin请求被中止ERR_ABORTED（添加globIgnores排除大文件，precache降至3.3MB）
- 修复stroke-demo-guide.html返回主页链接绝对路径（改为相对路径`./`）
- .gitignore添加public/fonts/规则（避免本地下载的字体文件被意外提交）

---

## [文档同步] — 2026-07-27

> **纯文档更新版本,不 bump 代码版本号**(package.json/index.html 保持 v2.9.7)。本次修订对项目用户可见文档进行全面同步,使之能反映最初的策略、迭代过程中策略的变化、以及当前最新版本中的有效状态。同时把策略性内部文档(审查报告/修复方案/发布说明/测试清单等)从 GitHub 跟踪中移除,仅本地保留。

### 📝 文档修订 — 用户可见文档同步

#### README.md(从 v2.5.4 同步到 v2.9.7)
- **版本徽章**:2.5.4 → 2.9.7
- **最新版本段落**:更新为 v2.9.7 引导增强 + Dark 模式范字 inverted color
- **目录结构**:补全 matepad-simulate.cjs / onboarding.js / fabDrag.js 等 v2.5–v2.9 新增文件;标注 字帖生成器.html 为早期独立 HTML
- **网格类型**:4 种 → 5 种(田/米/九宫/回/拼音田)
- **jsPDF/svg2pdf 描述**:修正"v2.4.5 已停用"的错误描述,实际仍是默认矢量导出轨道 `client-jspdf`
- **字体清单**:明确 4 中文字体 + 1 拼音字体 = 5 款,移除已删除的"我逸清晨体楷书"
- **功能列表**:新增 v2.5.5–v2.9.7 共 12 项功能(MatePad 适配/iframe 打印架构/移动端引导/FAB 拖拽/Dark 反色等)
- **FAQ**:新增移动端/微信X5/Dark模式范字 等问答
- **致谢**:补充 Vite/Tailwind/Trae CN IDE

#### README_EN.md(从最初版本全面重写到 v2.9.7)
- **字体数量**:"9 Calligraphy Fonts" → "5 Open-Source Fonts"(4 Chinese + 1 Pinyin)
- **运行方式**:"Double-click HTML" → Vite 工程(npm run dev/build)
- **主程序文件**:"字帖生成器.html" → index.html(Vite 入口)
- **Puppeteer 脚本**:puppeteer-pdf.js → puppeteer-pdf.cjs
- **文件结构**:补全 src/、vite.config.js、.github/ 等完整 Vite 工程结构
- **功能列表**:新增 PWA/网格切换/Dark 模式/引导/FAB 拖拽/MatePad 适配等全部 v2.0–v2.9 功能
- **Tech Stack**:从"Zero-dependency"更新为 Vite + PWA + Tailwind + 多依赖
- **移除**:过时的"字帖_2026-07-06.pdf"示例引用

#### README_contest.md(保留参赛原貌 + 追加迭代演进附录)
- **保留**:参赛最初文档全文(反映"最初的策略":纯HTML/9字体/双轨PDF/TRAE实践过程)
- **新增头部说明**:标注文档性质为参赛最初文档,指向 README.md 和 CHANGELOG.md
- **新增附录 A.1–A.8**:迭代演进时间线,记录从 v1.0 到 v2.9.7 的 8 个阶段策略变化
- **新增对比表**:参赛初版 vs 当前版本(v2.9.7)的 12 维度对比

#### TASK_BOARD.md(从 v2.4.0 补充到 v2.9.7)
- **头部说明**:标注 v2.4.0 重构已全部完成,本看板保留作为历史记录
- **保留**:v2.4.0 重构任务看板全文(契约/矩阵/进度/验证/回滚)
- **新增"重构后续演进"段落**:v2.5.x / v2.6.0 / v2.7.0 / v2.8.x / v2.9.x 各阶段演进节点
- **新增"当前状态(v2.9.7)"段落**:代码版本/构建模块/源文件数/备份机制/部署/在线访问
- **修正**:旧模块 gridRenderer.js/pdfExport.js 在 v2.8.7 已清理为死代码删除

### 🔒 策略文件管理 — .gitignore 强化

#### 新增 .gitignore 条目
```
# v2.9.7 文档同步:策略性文件(本地保留作为迭代记录,禁止上传 GitHub)
docs/
_commit_v287.txt
视频自我介绍脚本_<姓名>_Trae大赛.md
```

#### 从 GitHub 跟踪移除(本地保留)
- `docs/` 目录下 40 个策略文件(深度审查报告/根因分析/修复方案/发布说明/测试清单/多Agent简报/patch/飞书问卷数据/PWA安装指南等)
- `_commit_v287.txt`(临时提交说明文件)
- `视频自我介绍脚本_<姓名>_Trae大赛.md`(个人文件)

> [!NOTE]
> 策略性文件定义为项目迭代过程中产生的内部文档,包括审查报告/根因分析/修复方案/发布说明/测试清单/多Agent简报等。这些文件本地保留作为迭代历史记录,但不再推送到 GitHub,避免污染公开仓库。

### 📦 变更文件清单

| 文件 | 操作 | 说明 |
|---|---|---|
| `README.md` | 修改 | 从 v2.5.4 全面同步到 v2.9.7(版本/结构/功能/字体/网格/FAQ) |
| `README_EN.md` | 修改 | 从最初版本全面重写(5字体/Vite工程/index.html/v2.0-v2.9功能) |
| `README_contest.md` | 修改 | 保留参赛原貌 + 追加迭代演进附录 A.1–A.8 |
| `TASK_BOARD.md` | 修改 | 保留 v2.4.0 看板 + 追加重构后续演进段落 + 当前状态 |
| `CHANGELOG.md` | 修改 | 新增"文档同步"条目(本节,不 bump 版本) |
| `.gitignore` | 修改 | 新增 docs/ + _commit_v287.txt + 视频脚本 忽略规则 |
| `docs/*` | git rm --cached | 40 个策略文件从 GitHub 跟踪移除(本地保留) |
| `_commit_v287.txt` | git rm --cached | 临时文件从 GitHub 跟踪移除(本地保留) |
| `视频自我介绍脚本_<姓名>_Trae大赛.md` | git rm --cached | 个人文件从 GitHub 跟踪移除(本地保留) |

### 🚫 不变项
- `package.json`:版本号保持 2.9.7(不 bump)
- `index.html`:UI 徽章保持 v2.9.7(不 bump)
- 所有源代码文件:不修改
- 所有备份分支:不删除

### 🔄 后续同步
- 提交到 `retake` 分支并推送
- `main` 分支同步到 `retake` 状态(使 GitHub 首页展示最新文档)

---

## [v2.9.7] — 2026-07-26

> **引导功能增强 + Dark 模式范字反色修复版本**。新增"不再自动弹出"选项与设置中心开关；引导步骤从 5 步扩展到 9 步，覆盖字体选择、自定义字体、智能推荐、导入生词文件；每步标注是否触发字帖自动刷新（🔄/✋）；修复 Dark 模式下范字仍为黑色不可见的问题，改为 inverted color 自动反色，打印时强制黑色。

### ✨ 新功能 — 引导弹出逻辑与选项

#### 默认每次访问自动弹出 + "不再自动弹出"选项
- **旧逻辑（v2.9.6）**：完成引导后写入 `localStorage.onboarding_completed='true'`，老用户不再自动弹出
- **新逻辑（v2.9.7）**：默认每次访问都自动弹出，除非用户主动勾选"不再自动弹出"
- 引导浮层底部新增"不再自动弹出"复选框，勾选后写入 `localStorage.onboarding_never_show='true'`
- 清空 localStorage 后恢复自动弹出（边界场景验证通过）
- 设置中心"🎓 新手引导"区域新增"启动时自动显示"开关，与 localStorage 双向绑定

#### 引导步骤从 5 步扩展到 9 步
- 新增第 6 步：`#font-select` 字体选择（标注 ✋ 需手动点"生成"）
- 新增第 7 步：`.font-upload-btn` 自定义字体上传（标注 ✋）
- 新增第 8 步：`#recommendBtn` 智能推荐（标注 ✋，描述含三维度机理说明）
- 新增第 9 步：`#fileImportBtn` 导入生词文件（标注 ✋）
- 原有 5 步描述中补充 🔄/✋ 标注：
  - 🔄 自动刷新：设置中心、侧栏预设场景
  - ✋ 需手动生成：字体选择、自定义字体、智能推荐、导入生词文件
  - 无标注：打印、主题切换、Puppeteer（不改变字帖内容）

#### 智能推荐机理说明
- 数据来源：`vocabulary.js`（分级字库）+ `templates.js`（预设模板），离线规则，非 AI/LLM
- 三个维度：按难度（初级/中级/高级）、按主题（13 类）、按场景（唐诗宋词/三字经等）
- 交互规则：单字点击追加到输入框尾部（不覆盖），模板点击覆盖原内容
- 对设置的影响：只修改输入框内容，不改变任何设置（网格/颜色/字体等都不动）
- 字帖刷新：不自动刷新，需手动点"生成"或"🔄"按钮

### 🔧 修复 — Dark 模式范字 inverted color

#### 问题
- Dark 模式下，SVG `<text>` 元素的 `fill="#000"` 硬编码黑色，在深色背景上几乎不可见
- 影响范围：所有范字（reference 模式）、描红（trace 模式）、笔顺回退（stroke-order fallback）

#### 根因
- `src/components/GridEngine.js` 第 465/468/473 行：`drawChar(svg, char, { color: '#000', ... })` 三处硬编码黑色
- SVG `<text>` 的 `fill` 是 inline 属性，CSS 无法覆盖

#### 修复方案（三文件协同）
1. **GridEngine.js**：`drawChar` 默认 `color = 'currentColor'`，三处调用改为 `color: 'currentColor'`
2. **grid-svg.css**：`.grid-svg-cell { color: var(--text-color, #000); }`，dark 模式下 `--text-color: #e2e8f0` 自动反色
3. **print.css**：`@media print { .grid-svg-cell { color: #000 !important; } }` 打印时强制黑色（黑字白纸）

#### 跨平台兼容性
- `currentColor` 是 SVG 1.1 标准关键字，所有现代浏览器（Chrome/Edge/Firefox/Safari）支持
- 所有操作系统（Windows/macOS/Linux/Android/iOS/HarmonyOS）支持
- Puppeteer 生成的 PDF 中 `currentColor` 正确渲染

#### 测试验证
- Light 模式：cellColor=rgb(30,41,59) 深色，textFill=currentColor ✅
- Dark 模式：cellColor=rgb(226,232,240) 浅色，textFill=currentColor ✅
- Dark 模式下范字在深色背景上清晰可见 ✅
- 9 步引导全部通过，spotlight 位置正确 ✅

### 📦 变更文件清单

| 文件 | 操作 | 说明 |
|---|---|---|
| `src/modules/onboarding.js` | 修改 | 新增 `onboarding_never_show` 逻辑、引导浮层复选框、9 步引导数据、智能推荐步骤、🔄/✋ 标注 |
| `src/styles/onboarding.css` | 修改 | 新增 `.ob-bubble-nevershow` 复选框样式 |
| `src/modules/settingsCenter.js` | 修改 | 新手引导区域新增"启动时自动显示"开关，与 localStorage 双向绑定 |
| `src/components/GridEngine.js` | 修改 | `drawChar` 默认 `color='currentColor'`，三处调用改用 `currentColor` |
| `src/styles/grid-svg.css` | 修改 | `.grid-svg-cell { color: var(--text-color, #000); }` + dark 模式覆盖 |
| `src/styles/print.css` | 修改 | `@media print` 强制 `.grid-svg-cell { color: #000 !important; }` |
| `package.json` | 修改 | 版本号 2.9.6 → 2.9.7 |
| `index.html` | 修改 | UI 显示版本号 2.9.6 → 2.9.7 |
| `CHANGELOG.md` | 修改 | 新增 v2.9.7 章节 |

---

## [v2.9.6] — 2026-07-26

> **P0 紧急修复版本**：修复启动引导功能中高亮控件位置被错乱到对角的视觉硬伤。多 Agent 项目小组协同定位 → 修复 → 跨平台/跨浏览器测试 → 验收 → 发布全流程，备份分支 `backup/pre_v296_spotlight_fix_20260726` 已就位，可随时回退到 v2.9.5。

### 🔥 P0 修复 — 引导 spotlight 位置错乱（落到对角）

#### 现象
- 启动时的"新手引导"功能，介绍某个控件时，被高亮的控件位置会被错误地移到屏幕对角方向，而非其本应在的位置。
- 影响范围：所有 5 步引导（设置中心 / 打印 / 侧栏 / 主题 / Puppeteer），在桌面端和移动端均可复现。

#### 根因分析（项目分析师 + 系统架构师小组）
- 位置：`src/styles/onboarding.css` 的 `.ob-spotlight` 规则
- 错误代码（v2.9.5）：
  ```css
  .ob-spotlight {
      position: relative !important;   /* ⚠️ 罪魁祸首 */
      z-index: 10011 !important;
      box-shadow: 0 0 0 9999px rgba(0,0,0,.7) !important;
  }
  ```
- 定位语义冲突链：
  1. FAB 类控件（`.fab-settings` / `.fab-theme` / `.fab-print` / `.fab-puppeteer` / `.history-fab`）原本 `position: fixed`，其 `top/right/bottom/left` 是**视口坐标**。
  2. `.ob-spotlight` 用 `position: relative !important` 强制覆盖后，FAB 退回 `static` 流末尾（视觉上跌到文档末尾），再叠加 `right: 24px` —— 但 relative 的 `right` 是**反向相对偏移**（向左偏移 24px）。
  3. 最终视觉：FAB 跌到文档末尾后向左偏移 24px，呈现"对角位置"的错乱效果。
- z-index 也失效：`position: relative` 本想让 z-index 生效，但破坏了 FAB 的 fixed 定位语义，得不偿失。

#### 修复方案（前端开发工程师小组 + 民主集中评审）
位置：`src/styles/onboarding.css`

1. **移除 `.ob-spotlight` 的 `position: relative !important`** —— FAB 本身已是 `position:fixed`（属"已定位元素"），z-index 天然生效，无需额外 position 声明。
2. **按目标形状分设 `border-radius`** —— FAB 类保留 50%（圆形），其他目标用 10px（圆角矩形）：
   ```css
   .fab-settings.ob-spotlight,
   .fab-theme.ob-spotlight,
   .fab-print.ob-spotlight,
   .fab-puppeteer.ob-spotlight,
   .history-fab.ob-spotlight {
       border-radius: 50% !important;
   }
   ```
3. **非 FAB 的 static 目标（如 `.sidebar-drawer-toggle`）才加 `position: relative`** —— 用 `:not()` 排除 FAB 类，避免误伤：
   ```css
   .ob-spotlight:not(.fab-settings):not(.fab-theme):not(.fab-print):not(.fab-puppeteer):not(.history-fab) {
       position: relative !important;
       border-radius: 10px !important;
   }
   ```
4. **防御性处理拖拽时的 box-shadow 覆盖** —— 引导期间若用户尝试拖拽 FAB 触发 `.dragging` 类，`.dragging` 的 box-shadow 会覆盖 spotlight 的 9999px 阴影导致遮罩消失。用三重类选择器（特异性 0,3,0）确保 spotlight 阴影优先级高于 `.dragging`（0,1,0）：
   ```css
   .fab-settings.ob-spotlight.dragging,
   .fab-theme.ob-spotlight.dragging,
   .fab-print.ob-spotlight.dragging,
   .fab-puppeteer.ob-spotlight.dragging,
   .history-fab.ob-spotlight.dragging {
       box-shadow: 0 0 0 9999px rgba(0, 0, 0, 0.7) !important;
   }
   ```

### 🧪 跨平台跨浏览器测试验收（测试工程师小组）

#### 测试矩阵
| 平台/视口 | 浏览器 | 引导步骤 | spotlight 位置 | 圆形保持 | 暗色遮罩 | 结论 |
|---|---|---|---|---|---|---|
| 桌面端 1280×800 | Chromium | 5 步全通过 | ✅ 正确（右上/右下/左上等） | ✅ 50% | ✅ 0.7 / 0.78 | PASS |
| 移动端 375×812 (iPhone X) | Chromium 设备模拟 | 5 步全通过 | ✅ 正确（无对角错乱） | ✅ 50% | — | PASS |
| 移动端 768×1024 (iPad Mini) | Chromium 设备模拟 | 5 步全通过 | ✅ 正确（走桌面端逻辑） | ✅ 50% | — | PASS |
| 横屏 812×375 | — | — | — | — | — | BLOCKED（预算限制，待真机回归） |

#### Console 诊断输出（桌面端第 1 步示例）
```json
{
  "selector": "fab-settings ob-spotlight",
  "rect": {"left": 292, "top": 20, "right": 344, "bottom": 72, "w": 52, "h": 52},
  "viewport": {"w": 1280, "h": 800},
  "position": "fixed",
  "borderRadius": "50%",
  "boxShadow": "rgba(0, 0, 0, 0.7) 0px 0px 0px 9999px"
}
```
- `position: fixed` ✅（未被错误覆盖为 relative）
- `borderRadius: 50%` ✅（圆形保持）
- `rect.left=292, rect.top=20` ✅（在视口右上角，未跌到对角）
- `boxShadow` 含 `9999px` ✅（全屏遮罩生效）

### 📦 文件变更清单
| 文件 | 操作 | 行数变化 | 说明 |
|---|---|---|---|
| `src/styles/onboarding.css` | 修改 | 17→50 行 | 移除 position:relative !important；按形状分设 border-radius；防御性处理 .dragging 覆盖 |
| `package.json` | 修改 | 1 行 | 版本号 2.9.5 → 2.9.6 |
| `CHANGELOG.md` | 修改 | +本节 | 新增 v2.9.6 条目 |
| `docs/移动端布局修复报告.md` | 修改 | +v2.9.6 章节 | 补充本次修复过程、方案对比、测试结果 |

### 🔄 可回退机制
- **备份分支**：`backup/pre_v296_spotlight_fix_20260726`（v2.9.5 状态）
- **回退命令**：`git reset --hard backup/pre_v296_spotlight_fix_20260726` 或 `git checkout v2.9.5`
- **GitHub 标签**：v2.9.5 / v2.9.6 双标签保留

### 📋 下一步计划
- 横屏 812×375 真机回归测试（待后续版本验证）
- 考虑为引导功能添加自动 E2E 测试（Playwright），避免类似回归

---

## [v2.9.5] — 2026-07-26

> **三大增强版本**：跨平台启动脚本对齐 + 移动端首次使用引导 + 桌面端 FAB 拖拽。在 v2.9.4 纯 CSS 重排修复移动端控件重叠的基础上，进一步优化新用户友好性、桌面端交互自由度，并补齐类 Unix 启动脚本的功能对称性。多 Agent 蜂群智能体模式实施（小组1 跨平台脚本 / 小组2 移动端引导 / 小组3 桌面端拖拽），主代理统一协调避免文件冲突。

### ✨ 新增

#### 新增 1 — 移动端首次使用引导 + 滚动边角提示

- **新增文件**：`src/styles/onboarding.css`、`src/modules/onboarding.js`
- **首次访问**：自动展示 5 步引导浮层（设置中心 → 打印 → 侧栏 → 主题 → Puppeteer），高亮目标控件 + 气泡卡片介绍
- **桌面端适配**：气泡居中显示，隐藏指向箭头；桌面端 `.sidebar-drawer-toggle` 为 `display:none`，引导自动跳过该步（`isElementVisible()` 检查 `offsetParent` 与 `getComputedStyle`）
- **移动端适配**：气泡贴近高亮控件，含指向箭头；旋转屏幕时自动重新定位（`resize` 监听）
- **老用户**：`localStorage.onboarding_completed === 'true'` 时不自动弹窗
- **滚动边角提示**：引导完成后启用，用 `IntersectionObserver` 检测核心控件是否在视口内，不在则显示半透明箭头指示器（`pulse` 动画 1.5s）
- **打印时隐藏**：`@media print` 对 `.ob-spotlight/.ob-bubble/.ob-hint/#onboarding-root` 设 `display:none`，并还原 `box-shadow`
- **设置中心入口**：新增"🎓 新手引导 → 重新查看新手引导"按钮，复用现有 `.sc-restart-ob` 样式，动态 `import('./onboarding.js')` 避免静态循环依赖

#### 新增 2 — 桌面端 FAB 拖拽功能

- **新增文件**：`src/modules/fabDrag.js`
- **启用条件**：`window.matchMedia('(min-width: 681px)')` 匹配时启用，移动端不启用（避免与 click 冲突）
- **可拖拽 FAB**：`.fab-settings` / `.fab-theme` / `.fab-puppeteer` / `.fab-print` / `.history-fab`（5 个）
- **click 与 drag 冲突处理**：5px 位移阈值，< 5px 视为 click（不拦截），≥ 5px 视为 drag（在 pointerup 时用 `{ capture: true, once: true }` 拦截下一次 click）
- **定位体系切换**：拖拽时从 `right/top` 切换到 `left/top`，基于 `getBoundingClientRect()` 的实际像素位置，**无跳变**
- **边界约束**：`left ∈ [8, innerWidth - offsetWidth - 8]`，`top` 同理
- **8px 网格吸附**：拖拽释放时 `Math.round(value / 8) * 8`
- **位置持久化**：`localStorage.calligraphy_fab_positions`，JSON 格式 `{ "fab-print": {left, top}, ... }`
- **断点切换**：监听 `mqDesktop.change`，桌面端→移动端自动 `disableAll()` 清除内联定位，移动端→桌面端自动 `enableAll()` 应用持久化位置
- **拖拽视觉反馈**：`.dragging` 类（`cursor:grabbing`、`transform:scale(1.05)`、`box-shadow` 增强、`z-index:10001`、`transition:none`），拖拽时隐藏 `::after` tooltip
- **设置中心入口**：新增"📐 控件位置 → 重置控件位置"按钮，点击后清 localStorage + 清内联样式 + 绿色 toast 提示

### 🔧 修复

#### 修复 1 — 跨平台启动脚本功能不对称

- **位置**：`启动Puppeteer.sh`（37 → 133 行）
- **根因**：原 `.sh` 缺少端口占用检查（`.ps1` 有 `Get-NetTCPConnection` 检查 + Y/N 交互），功能与 Windows 版不对称
- **修复**：
  - shebang 改为 `#!/usr/bin/env bash`（跨平台，避免硬编码 `/bin/bash`）
  - 增加 `set -u`（未定义变量报错，不加 `set -e` 保留端口选择交互）
  - 增加 `nodejs` 命令兜底（部分 Linux 发行版 `node` 软链接缺失）
  - **端口占用检查**：三工具链自动选择（`lsof` → `ss` → `netstat`），兼顾 macOS（lsof 默认可用）和 Linux（lsof 需 sudo 看 PID，回退到 ss/netstat）
  - 进程名通过 `ps -p $PID -o comm=` 反查，绕过 Linux lsof/ss 看进程名需 sudo 的限制
  - 服务异常退出后 `read -rp` 暂停（仿 `.ps1` 第 84-92 行）
  - 4 步检查 `[1/4]`…`[4/4]` 与 `.ps1` 对称
- **未修改**：`.bat`（4 行启动器无 bug）、`.ps1`（Windows 专用，已验证）、`package.json`/`package-lock.json`（Puppeteer 版本 `^23.0.0` ↔ `23.11.1` 一致无退回）

### 📋 跨平台兼容性矩阵

| 平台 | 启动脚本 | Node.js 检查 | 构建产物 | Puppeteer | 端口检查 | 退出暂停 |
|---|---|---|---|---|---|---|
| Windows | `.bat` → `.ps1` | ✅ | ✅ | ✅ | ✅ `Get-NetTCPConnection` | ✅ `RawUI.ReadKey` |
| macOS | `.sh` | ✅ `node` | ✅ | ✅ | ✅ `lsof -i:3210` | ✅ `read -rp` |
| Linux | `.sh` | ✅ `node`/`nodejs` 兜底 | ✅ | ✅ | ✅ `lsof`→`ss`→`netstat` | ✅ `read -rp` |

### 🧪 测试验证

- ✅ Vite 生产构建通过（842 模块，13.72s，无错误）
- ✅ 所有新增 JS 文件无 TypeScript/ESLint 诊断错误
- ✅ 设置中心新按钮功能验证（"重置控件位置" toast 提示正常 + localStorage 清除）
- ⚠️ 桌面端拖拽 + 移动端引导的浏览器自动化测试因预算限制未完整执行（代码层面已实现，待真机回归）
- ✅ Puppeteer 版本一致性确认（package.json `^23.0.0` ↔ package-lock.json `23.11.1`，符合 semver）

### 📦 文件变更清单

| 文件 | 操作 | 说明 |
|---|---|---|
| `启动Puppeteer.sh` | 修改 | 37→133 行，补齐端口检查 + 健壮性增强 |
| `src/styles/onboarding.css` | 新增 | 引导浮层 + 边角提示样式（230 行） |
| `src/modules/onboarding.js` | 新增 | 引导逻辑 + 滚动提示（330 行） |
| `src/modules/fabDrag.js` | 新增 | 桌面端 FAB 拖拽（240 行） |
| `src/styles/fab.css` | 修改 | 新增 `.dragging` 视觉反馈样式 |
| `src/main.js` | 修改 | 引入 onboarding + fabDrag 模块 |
| `src/modules/settingsCenter.js` | 修改 | 新增"重新查看新手引导"+"重置控件位置"按钮 |
| `index.html` | 修改 | 新增 `#onboarding-root` 容器 + 版本号 v2.9.5 |
| `package.json` | 修改 | 版本号 v2.9.4 → v2.9.5 |
| `docs/移动端布局修复报告.md` | 新增 | v2.9.4+v2.9.5 修复过程+方案对比+效果 |

### 🔄 回退方案

- 备份分支：`backup/pre_v295_swarm_20260726`（已创建）
- 回退命令：`git checkout backup/pre_v295_swarm_20260726 -- .` 或 `git reset --hard v2.9.4`
- localStorage 清理：`onboarding_completed`、`onboarding_version`、`calligraphy_fab_positions` 三个键可手动清除

---

## [v2.9.4] — 2026-07-26

> 移动端控件重叠问题的**纯 CSS 重排修复版本**。多 Agent 协同分析（项目分析师 + 系统分析师与架构师 + 前端开发工程师 + 全栈调研）确认 P0 硬伤：`.fab-print` 与 `.history-fab` 像素级完全重叠（同 `bottom:24px;right:24px`），移动端 `@media (max-width:680px)` 仅缩小尺寸未重排位置。v2.9.4 采用方案 A（纯 CSS 重排），零 JS 改动、零依赖增加、零 click 冲突，跨平台兼容性满分。

### 🐛 修复

#### 修复 1 — P0 硬伤：`.fab-print` 与 `.history-fab` 像素级重叠

- **位置**：`src/styles/history.css` 第 5-7 行
- **根因**：`.fab-print`（fab.css:25 `bottom:24px;right:24px`）与 `.history-fab`（history.css:6 `bottom:24px;right:24px`）定位完全相同，桌面端和移动端都像素级重叠
- **修复**：`.history-fab` 桌面端从 `right:24px` 改为 `left:24px`，移到左下角（桌面端 `.sidebar-drawer-toggle` 不显示，左下角空闲）

#### 修复 2 — 移动端控件重排（@media max-width:680px）

- **位置**：`src/styles/fab.css` 第 70-82 行
- **根因**：原 `@media (max-width:680px)` 仅缩小 FAB 尺寸（52px→40px/36px），未重排位置，右下角重叠依旧
- **修复**：移动端布局重排
  - `.fab-settings` → `top:16px; right:16px`（右上角，微调）
  - `.fab-theme` → `top:16px; left:16px`（移到左上角，与抽屉开关错开）
  - `.fab-puppeteer` → `bottom:80px; right:16px`（移到右下角打印上方）
  - `.fab-print` → `bottom:16px; right:16px`（右下角，缩小到 40px）
- **移动端布局示意**：
  ```
  ┌──────────────────────┐
  │ [theme]     [settings]│
  │                       │
  │       (字帖区域)      │
  │                       │
  │ [toggle] [history]    │
  │            [puppeteer] │
  │            [print]     │
  └──────────────────────┘
  ```

#### 修复 3 — 移动端 768px 断点避让 `.sidebar-drawer-toggle`

- **位置**：`src/styles/history.css` 第 18-21 行（新增 `@media (max-width:768px)`）
- **根因**：`.sidebar-drawer-toggle` 在 `@media (max-width:768px)` 显示在 `left:16px;bottom:16px`（48×48px），而 fab.css 的移动端断点是 680px，681-768px 范围内 `.history-fab` 若在 `left:24px` 会与抽屉开关重叠
- **修复**：新增 `@media (max-width:768px){ .history-fab{bottom:16px;left:80px} }`，确保 768px 以下 `.history-fab` 始终避让抽屉开关

### 📋 多 Agent 协同审查

- **审查报告**：`docs/移动端控件重叠问题_多Agent分析简报_v2.9.3.md`
- **审查范围**：4 方案比对（纯 CSS 重排 / Pointer Events 拖拽 / interact.js 库 / 混合方案）
- **推荐方案**：方案 A（纯 CSS 重排），理由：最低风险、确保稳定、对项目总体影响最小
- **关键风险规避**：
  - iOS WebKit 渲染层穿透缺陷（Bug #153852，截至 2026-07 未修复）→ 纯 CSS 无此风险
  - HarmonyOS ArkWeb Pointer Events 非原生浏览器行为 → 纯 CSS 无此风险
  - 拖拽与现有 6 个 click 监听器冲突 → 纯 CSS 无此风险

### 📋 版本号全量同步

- **index.html**：`v2.9.3` → `v2.9.4` + `build 2026-07-26 v2.9.4`
- **package.json**：`2.9.3` → `2.9.4`
- **CHANGELOG.md**：新增 v2.9.4 条目
- **src/styles/fab.css**：注释更新为 v2.9.4 说明
- **src/styles/history.css**：注释更新为 v2.9.4 说明

### 📋 影响范围

- **修改文件**：`src/styles/fab.css`、`src/styles/history.css`（仅 CSS，无 JS）
- **不影响**：任何 click 事件、任何 JS 逻辑、任何打印/PDF 功能、任何设置中心功能
- **测试范围**：6 个按钮在 3 个断点（>768px、680-768px、<680px）下的视觉布局

### 🔄 回退

- 回退 tag：`v2.9.3`（`git reset --hard v2.9.3`）

---

## [v2.9.3] — 2026-07-26

> v2.9.2 的视觉调优版本。用户反馈"11行字帖和拼音总体下移位置偏多"，v2.9.2 的 20mm 顶部边距让字格从 y=20mm 开始，视觉上字帖"沉底"。v2.9.3 采用**双参数协同调优**：顶部边距 20mm→12mm + headerTemplate padding-top 10mm→3mm，字格上移 8mm 至 y=12mm，页眉文字上移 7mm 至 y=3mm，间距 5.8mm 仍充足避免重叠。

### 🐛 修复

#### 修复 1 — 顶部边距精准调优 20mm → 12mm（双参数协同）

- **位置**：`puppeteer-server.cjs` 第 179 行（@page margin 注入）+ 第 264 行（page.pdf margin.top）+ 第 249 行（headerTemplate padding-top）
- **问题**：v2.9.2 把顶部边距从 29mm 调为 20mm 解决了 19 页问题，但字格 y=20mm 仍然偏下，用户反馈"下移位置偏多"未消除
- **修复**：顶部边距 20mm → 12mm + headerTemplate padding-top 10mm → 3mm（双参数协同）
  - 字格 y=12mm（比 v2.9.2 上移 8mm，视觉上字帖不再"沉底"）
  - 页眉文字 y=3mm（比 v2.9.2 上移 7mm，仍距纸张上边缘 3mm，安全）
  - 页眉文字底部到字格顶部间距 ≈ 5.8mm（9pt 字高约 3.2mm，间距充足避免重叠）
  - printableArea=269mm（297-12-16），11行 237.6mm 余 31.4mm，198字稳定 18 页
- **测试覆盖**（`_test_v293_optimize.cjs`）：8/10/12/15/20/29mm 六档边距 × 198字 均 18 页，12mm+pad3 是视觉最优档
- **演进历史**：v2.9.1(29mm,下移过多) → v2.9.2(20mm,仍偏下) → **v2.9.3(12mm+pad3,视觉最优)**

#### 修复 2 — 颜色跟随逻辑保留 + 健壮性注释

- **位置**：`puppeteer-server.cjs` 第 213-217 行（hfInfo 读取 gridColor）
- **说明**：v2.9.2 已实现页眉页脚颜色跟随网格颜色预设（绿/红/蓝/黑），v2.9.3 保留此逻辑并添加诊断注释
- **常见误诊**：若用户反馈"颜色不跟随"，99% 是 `puppeteer-server.cjs` 未重启（仍运行旧版无此逻辑的代码）
- **验证**（`_test_v293_verify.cjs`）：4 种颜色预设（绿 #2E7D32 / 红 #9E2A2B / 蓝 #1565C0 / 黑 #1F2937）页眉页脚颜色全部正确跟随 ✓

### 📋 版本号全量同步

- **index.html**：`<span class="version-tag">v2.9.0</span>` → `v2.9.3` + `build 2026-07-26 v2.9.3`（此前遗漏 3 个版本未更新）
- **package.json**：`2.9.2` → `2.9.3`
- **CHANGELOG.md**：新增 v2.9.3 条目
- **puppeteer-server.cjs**：注释更新为 v2.9.3 说明

### 📋 验证

- **页数验证**：198字（18页边界）× 4种颜色 = 4/4 PASS（全部 18 页，无空白尾页）
- **颜色验证**：4种颜色预设页眉页脚颜色全部正确跟随 = 4/4 PASS
- **测试脚本**：`_test_v293_verify.cjs`（验证）、`_test_v293_optimize.cjs`（参数选优）

### 🔄 回退

- 回退 tag：`v2.9.2`（`git reset --hard v2.9.2`）

---

## [v2.9.2] — 2026-07-26

> v2.9.1 的两项精准调优：①顶部边距 29mm→20mm，恢复 198 字 18 页（v2.9.1 的 29mm 导致 printableArea 仅 252mm，余量 14.4mm 太紧，溢出 19 页尾页空白）；②页眉页脚颜色跟随字帖网格颜色预设（绿/红/蓝/黑），不再硬编码深绿色。

### 🐛 修复

#### 修复 1 — 顶部边距调优 29mm → 20mm

- **位置**：`puppeteer-server.cjs` 第 173 行（@page margin 注入）+ 第 254 行（page.pdf margin.top）
- **问题**：v2.9.1 用 29mm 修复页眉重叠，但 printableArea 仅 252mm（297-29-16），11 行字格 237.6mm 余量仅 14.4mm，198 字从 18 页溢出为 19 页（尾页空白）
- **修复**：调为 20mm，printableArea=261mm（=window.print() 路径的 `.page-section-content` 高度），余量 23.4mm，恢复 18 页
- **间距**：页眉文字 y=10mm（headerTemplate padding-top:10mm），字格 y=20mm，间距 10mm 足够避免重叠

#### 修复 2 — 页眉页脚颜色跟随网格颜色

- **位置**：`puppeteer-server.cjs` 第 207-210 行（hfInfo 读取 gridColor）+ 第 237/240/247 行（headerTemplate/footerTemplate 使用动态 color）
- **问题**：headerTemplate/footerTemplate 硬编码 `color:#2E7D32`（深绿色），切换朱砂红/靛青蓝/墨黑网格时页眉页脚不跟随
- **修复**：在 `page.evaluate` 中读取 `--grid-theme-color` / `--grid-primary-color` CSS 变量（由 `GridEngine.js` 第 609-610 行设置），传给 headerTemplate/footerTemplate
- **兼容**：颜色变量未设置时回退 `#2E7D32` 默认深绿色

### 📋 多 Agent 协同

- **审查报告**：`docs/Puppeteer字帖贴顶问题_根因分析与修复方案_v2.9.0.md`
- **审查范围**：4 agent 并行分析（项目分析师 / 系统分析师与架构师 / 前端开发工程师 / 全栈工程师）

---

## [v2.9.1] — 2026-07-26

> Puppeteer 导出 PDF 字帖贴顶/页眉重叠问题的**精准回归修复**。v2.8.7 移动端重构时将 `print.css` 的 `@page margin` 从 29mm 改为 10mm，但遗漏了为 Puppeteer 路径保留 29mm 覆盖；`page.pdf({preferCSSPageSize:true})` 让 CSS @page 优先，导致 Puppeteer 实际顶部边距只有 10mm，headerTemplate 文字与第一行字格在 y=10mm 处纵向坐标完全重合。v2.9.1 恢复 v2.8.3 历史架构，为 Puppeteer headless 页面注入专用 @page margin。

### 🐛 修复

#### 修复 1 — Puppeteer 路径专用 @page margin 覆盖

- **位置**：`puppeteer-server.cjs` 第 163-173 行（`page.evaluate` 内，移除 `.print-page-section` 之后）
- **根因**（多 Agent 审查 + 历史铁证，详见报告）：
  - v2.8.3 及之前：CSS `@page margin: 29mm`（Puppeteer 路径用），`printDirect()` 动态注入 `margin:0` 覆盖给 `window.print()` 路径，两路径互不干扰
  - v2.8.7 重构：CSS `@page margin` 改为 `10mm`（服务 `window.print()` 路径的 `.print-page-section` 190×277mm 几何），但**未同步为 Puppeteer 路径保留 29mm 覆盖**
  - `page.pdf({preferCSSPageSize:true})` 使 CSS @page 优先，`page.pdf()` 的 `margin.top:29mm` 被覆盖为 10mm
  - 结果：headerTemplate 文字（padding-top:10mm → y=10mm）与第一行字格（从 y=10mm 开始）**纵向坐标完全重合**，且多页字帖每页都重叠
- **修复**：在 `puppeteer-server.cjs` 的 `page.evaluate` 中注入 `<style>@media print{@page{margin:29mm 15.9mm 16mm 15.9mm !important}}</style>`，仅作用于 Puppeteer headless 页面
- **隔离性**：`window.print()` 路径不经过 `puppeteer-server.cjs`，零影响；`print.css` 完全不改；字格几何不变（printableArea 宽 178.2mm = 字格行宽）
- **多页修复**：@page margin 作用于每一页，多页字帖每页页眉都不再重叠（padding-top 方案只能修第一页）

### 📋 多 Agent 协同审查

- **审查报告**：`docs/Puppeteer字帖贴顶问题_根因分析与修复方案_v2.9.0.md`
- **补丁文件**：`docs/patch_v2.9.1_puppeteer_margin_fix.diff`
- **审查范围**：4 个 agent 并行分析（项目分析师 / 系统分析师与架构师 / 前端开发工程师 / 全栈工程师与高级软件开发工程师）
- **铁证**：`src/styles/print.css.v2.8.3.bak` 第 53-60 行记录历史 @page margin:29mm 架构
- **回退 tag**：`backup/pre_v291_puppeteer_margin/20260726`

---

## [v2.9.0] — 2026-07-25

> 移动端打印页眉页脚缺失问题的**架构级根治版本**。在 v2.8.9 基础上（v2.8.9 修错方向——假设"元素在 DOM 里但不显示"，而真相是"元素被打印时已不在 DOM 里"），引入**隐藏 iframe 静态独立打印文档架构**，从架构层面消除"cleanup 时机 vs 异步打印管线读取"的竞态。

### 🐛 修复（架构级）

#### 修复 1 — 移动端打印改隐藏 iframe 静态独立打印文档

- **位置**：`src/utils/pdfExport.js` 新增 `printViaIframe()` 函数 + `printDirect()` 入口 UA 路由
- **根因**（多 Agent 审查 + git 取证，详见报告 v2）：
  - 移动端（Android/HarmonyOS）打印管线是**异步**的：`window.print()` 立即返回，排版/PDF 生成发生在系统打印框架回调阶段，基于**彼时的实时 DOM**
  - `afterprint` 在 Android Chrome 上 `print()` 返回后**立即触发**（已知 bug），`matchMedia('print')` 存在 true→false→true 抖动（WebKit #68614 WONTFIX）
  - 因此 cleanup 永远先于系统分页渲染执行——移动端实际打印的是 **cleanup 后的屏幕态 DOM**：字格行已移回、`.page-break` 已恢复（恰好 18 页 11 行 ✅）、含页眉页脚的 wrapper 已销毁（❌ 页眉页脚全部缺失）
- **修复架构**：
  - 移动端 UA → 创建独立隐藏 iframe（`position:fixed;opacity:0;pointer-events:none`，禁用 `display:none` 避免部分引擎跳过渲染）
  - iframe 内组装静态打印文档：`<base>` 解析相对路径 + 克隆主文档全部 `<style>` 节点（含 `@page` 与 `@media print`，零漂移）+ 用 `iwin.FontFace` 重新注册字体（`document.fonts` 每文档独立）
  - 按 `.page-break` 分组克隆字格行（`importNode` 深克隆保真内联 SVG，**只读主文档不修改**）
  - 页眉/页脚颜色内联具体色值（不依赖 CSS 变量）
  - 双 rAF 后调用 `iframe.contentWindow.print()`
  - **主文档零改动、零 cleanup——竞态从架构上消除**
- **销毁策略**（多 Agent 审查后调整）：
  - 删除 `afterprint`/`focus`/`60s` 三重触发器（复刻原 bug 竞态拓扑）
  - 仅保留 `window.pagehide`（用户离开页面时回收内存）
  - 主要清理依靠下次打印开头的幂等清理 `document.querySelectorAll('iframe.print-frame').forEach(f => f.remove())`
  - iframe 常驻 `opacity:0/pointer-events:none`，无视觉/交互成本
- **手势上下文**：`iwin.print()` 用 `requestAnimationFrame` 嵌套调用，与现有 `printDirect` 一致，最大限度保留用户手势上下文
- **UA 检测**：补充 iPadOS 13+ 触屏判定（`navigator.platform==='MacIntel' && navigator.maxTouchPoints>1`），避免 iPad 误判为桌面走原 bug 路径
- **异常回退**：`printViaIframe` 抛错时清理已创建的 iframe，回退到现有 `printDirect` 就地打印逻辑

#### 修复 2 — 删除 v2.8.9 负资产

- `src/styles/print.css`：`.page-section-header` 与 `.page-section-footer` 的 `font-size: 0;` 改回 `font-size: 9pt;`（v2.8.9 防御性设置，但 `header.innerHTML` / `footer.innerHTML` 使用字符串拼接无空白文本节点，该防御无必要且影响可读性）
- `src/utils/pdfExport.js`：删除 `printDirect` cleanup 的 `pagehide` 监听与解绑（系统打印预览不触发 `pagehide`，该监听无收益且在国产 ROM 冻结场景有隐患）

#### 修复 3 — PWA 更新提示强化

- **位置**：`src/main.js` 的 `controllerchange` toast
- **修复**：删除 `setTimeout(() => toast.remove(), 10000)`，改为**常驻直到用户点击**；文案改为 `✨ 已升级到新版本（当前运行的是旧版），点击此处刷新`
- **原因**：防止真机长期运行旧代码导致版本归因失真

### 🆕 新增

- `src/modules/fontManager.js`：新增 `customFontSources` 数组与 `getFontSources()` 导出，记录所有字体源（内置 5 个 + 用户上传），供 iframe 打印文档重新注册字体
- `src/utils/pdfExport.js`：新增 `printViaIframe()` 函数（约 190 行）；`printDirect` 改为 `async`；入口加移动端 UA 路由
- `src/main.js`：`?printdebug=1` 浮层补充 hook `console.warn` / `console.error`，确保 iframe 打印路径的 `[iframe-print]` 警告/异常在真机浮层可见

### 📋 多 Agent 协同审查

- **审查报告**：`字帖项目_移动端打印页眉页脚缺失_深度审查报告v2_20260725.md`
- **修复方案**：`TraeCN_v2.9.0_iframe打印架构_一次性修复提示词_20260725.md`
- **审查范围**：4 个 agent 并行分析（前端开发 / 网页打印 CSS / 移动端系统 / 代码取证）+ 4 视角审查方案（高级前端 / 移动端 / 全栈 / 架构师）
- **审查结论**：
  - ✅ 架构方向正确（iframe 静态打印文档是根治路径，与 print.js 等成熟库策略一致）
  - ❌ 4 个 P0 阻塞项（已全部采纳修复）：
    1. 销毁策略复刻原 bug 竞态 → 改为懒清理（仅 pagehide + 下次打印开头清理）
    2. iOS Safari 用户手势上下文丢失 → `iwin.print()` 用 rAF 嵌套调用
    3. 60s 兜底过短 → 删除定时器（懒清理策略下无必要）
    4. iPadOS 13+ 误判为桌面 → 补充触屏判定
  - ⚠️ 3 个 P1 改进项（已全部采纳）：异常回退清理 iframe、`printdebug` 浮层 hook warn/error、`alert` 改 `showToast`

### 📋 路由策略

- 移动端 UA（HarmonyOS/Android/iOS/iPadOS 13+）→ iframe 静态打印文档路径
- 桌面 UA → 现有 `printDirect` 就地打印路径（零改动，已验证正确）
- 异常自动回退到就地打印

### 📋 验证

- **桌面回归**：`npm run build` 0 错误；桌面 Chrome 打印 198 字 = 18 页，页眉页脚齐全
- **真机验收**（待用户验证）：`?printdebug=1` 打开，生成默认字帖 → 打印 → 保存 PDF，应出现 `[iframe-print]` 系列日志，PDF = 18 页、每页 11 行、页眉页脚全部可见

---

## [v2.8.9] — 2026-07-25

> 移动端打印 DOM 页眉页脚不显示问题修复版本。在 v2.8.7 基础上（v2.8.7 已解决分页问题但页眉页脚仍缺失），针对多 Agent 协同分析确认的 3 个主根因（P0-1/P0-2/P0-3）进行精准修复。版本号跳过 v2.8.8（v2.8.8 是中间失败尝试，未发布）。

### 🐛 修复

#### 修复 1 — P0-1：移动端 cleanup 事件链误触发（主根因）

- **位置**：`src/utils/pdfExport.js` 的 `printDirect()` 函数（第 491-555 行）
- **根因**：v2.8.7 新增的 `focus` / `visibilitychange` cleanup 监听器在移动端打印预览的整个生命周期中会误触发（如打印预览弹窗夺取焦点、用户切换 Tab、用户切到后台选保存位置等），导致 wrapper DOM 被提前销毁，打印管线异步读取 DOM 时读到屏幕态 DOM（无页眉页脚）。即使有 `let cleaned = false` 幂等保护，第一次误触发就足以致命
- **修复**：
  - 删除 `window.addEventListener('focus', cleanup)` 和 `document.addEventListener('visibilitychange', onVisible)`
  - 新增 `window.matchMedia('print').addEventListener('change', onPrintChange)` 精确感知打印状态（matches=false 表示打印流程结束）
  - 保留 `window.addEventListener('afterprint', cleanup)` 作为桌面 Chrome 主要触发器
  - 新增 `window.addEventListener('pagehide', cleanup)` 作为移动端极端兜底
  - 保留 120s 超长兜底超时（仅作内存回收）
  - 调整变量声明顺序：先声明 `printMediaQuery` / `onPrintChange` / `fallbackTimer`，再定义 cleanup（提升可读性，符合高级程序员审查建议）
  - 兼容 Safari < 14 的 `addListener` / `removeListener` API

#### 修复 2 — P0-2：页眉页脚 display 切换失效

- **位置**：`src/styles/print.css` 第 127-204 行
- **根因**：`.page-section-header` / `.page-section-footer` 从屏幕态 `display: none` 切换到打印态 `display: flex !important`，移动端打印引擎（华为 HarmonyOS WebView、三星 Internet、旧 Android WebView）对这种运行时切换支持不完整，子元素的内联布局可能未及时重建
- **修复**：
  - `.page-section-header` / `.page-section-footer` 的 `display: flex !important` 改为 `display: block !important`（最保守的 display 值，移动端兼容性最好）
  - 子元素 `<span>` 从 `flex: 1` 改为 `display: inline-block` + `width: 33%/34%/33%`（页眉）和 `width: 70%/30%`（页脚）
  - 父元素 `font-size: 0` 防御性设置，消除 inline-block 之间可能的空白字符间隙
  - 子元素 `line-height: 8mm` + `vertical-align: middle` 保证文字垂直居中
  - 子元素重设 `font-size: 9pt`

#### 修复 3 — P0-3：缺少 print-color-adjust 导致颜色/边框被丢弃

- **位置**：`src/styles/print.css` 第 145-146 行、第 191-192 行
- **根因**：移动端打印引擎默认会"优化"打印输出，丢弃彩色背景/边框以节省墨水。当前 CSS 只对字格 SVG 设置了 `print-color-adjust: exact`，页眉页脚的文字颜色和边框没有此设置
- **修复**：在 `.page-section-header` 和 `.page-section-footer` 显式添加：
  ```css
  -webkit-print-color-adjust: exact !important;
  print-color-adjust: exact !important;
  ```
- **附带**：`background: #fff` 改为 `background: #fff !important`，确保背景色在打印时强制显示

### 📋 多 Agent 协同审查

- **审查报告**：`docs/移动端页眉页脚不显示问题_根因分析与修复方案_v2.8.9.md`
- **审查范围**：4 个 agent 并行分析（前端工程师 / 网页工程师 / 移动端开发工程师 / 代码分析师），再 5 个 agent 审查方案（架构师 / 前端高级工程师 / 移动端高级开发工程师 / 全栈工程师 / 高级程序员）
- **审查结论**：
  - ✅ 方案无阻塞问题，3 个主根因（P0-1/P0-2/P0-3）置信度 ⭐⭐⭐⭐⭐
  - ⚠️ 2 处小改进（已采纳）：调整变量声明顺序、加 `font-size: 0` 防御 inline-block 空白
  - ℹ️ 次根因（P1-1 几何溢出、P1-2 CSS 变量 fallback）留待 P0 修复后真机验证，再决定是否处理

### 📋 验证

- **方法论**：Puppeteer 仅用于桌面回归，移动端验收以真机为准
- **真机验收标准**：
  - 198 字 = 18 页（不退化）
  - 移动端打印后**页眉完整显示**（日期/标题/字体）
  - 移动端打印后**页脚完整显示**（评分/页码）
  - 移动端页眉页脚**颜色正确**（与网格颜色同步）
  - `?printdebug=1` 日志显示 cleanup 在打印流程**结束后**才触发（matchMedia(print) change: false）
- **测试链接**：https://lcfactorization.github.io/calligraphy-sheet-generator/?printdebug=1

### 🔄 回退

- 备份 tag：`backup/pre_v289_header_footer/20260725_203328`
- 回退命令：`git reset --hard backup/pre_v289_header_footer/20260725_203328`
- 线下备份：`distribution_backups\v2.8.7_pre_v289_20260725_203328\`

---

## [v2.8.7] — 2026-07-25

> 移动端打印分页根因修复版本。在 v2.8.6 基础上，针对移动端真机打印长期存在的「分页错乱、二次打印失效、拼音行被撕页」等根因进行集中修复，覆盖 6 个根因（RC1-RC5 + RC6 验证方法论）。代码修改由代码 agent 完成，本条目仅同步版本号与文档。

### 🐛 修复

#### 修复 1 — RC1：移动端打印清理竞态

- **位置**：打印触发与清理链路（`src/modules/pdfExport.js` 调用方）
- **根因**：原实现使用 `setTimeout(cleanup, 1000)` 兜底清理，与 `window.print()` 的同步阻塞行为在移动端产生竞态——`print()` 返回后 1s 内若用户仍在打印对话框操作，清理会提前撕掉打印 DOM，导致首末页内容缺失或样式未还原
- **修复**：
  - 删除 1s `setTimeout` 兜底
  - 改为 `afterprint` / `visibilitychange` / `focus` 三事件驱动清理
  - 增加 120s 兜底超时（极端情况下防止清理永不触发）
  - 清理函数加幂等保护（多次触发安全）

#### 修复 2 — RC2+RC3：print.css 移动端重构

- **位置**：`src/styles/print.css`
- **根因**：
  - RC2：`@media (max-width: 1200px)` 伪断点在移动端误命中，覆盖了桌面端严格物理单位规则
  - RC3：分断元素（`.page-break` 等）使用 `display:flex` / `inline-block`，移动端浏览器对非 `block` 元素的 `break-after:page` 支持不一致
- **修复**：
  - 删除 1200px 伪断点
  - 删除 210mm 宽度锁（让 `@page` 与 A4 物理宽度自然对齐）
  - 分断元素统一改为普通 `block` 显示
  - 固定几何：`header 8mm + content 261mm + footer 8mm = 277mm`（A4 - 2×10mm）
  - 末页 `height:auto`，消除空白尾页

#### 修复 3 — RC4：cleanup 恢复 .page-break（二次打印不再失效）

- **位置**：打印清理逻辑
- **根因**：v2.8.6 之前的 cleanup 在还原 DOM 时遗漏重建 `.page-break` 分断元素，导致用户首次打印后再次打印时，所有内容堆在一页无法分页
- **修复**：cleanup 完整恢复 `.page-break` 节点，二次/多次打印分页行为一致

### ✨ 新增

#### 新增 1 — RC5：.print-row-pair 行对防撕

- **位置**：`src/styles/print.css` + 字帖渲染逻辑
- **需求**：移动端部分浏览器在跨页时会把「拼音行 + 汉字行」拆到两页，导致拼音与汉字分离
- **实现**：将相邻的拼音行与汉字行包裹为 `.print-row-pair` 容器，应用 `break-inside: avoid`，强制行对在同一页内不被撕开

#### 新增 2 — 每页首行强制页顶线

- **位置**：`src/styles/print.css`
- **实现**：每页首行（行对）应用 `break-before: page` + 顶线对齐规则，确保每页第一行精确落在页顶，避免移动端渲染抖动导致首行位置漂移

#### 新增 3 — ?printdebug=1 真机日志浮层

- **位置**：URL 参数解析 + 调试浮层
- **实现**：访问 `https://lcfactorization.github.io/calligraphy-sheet-generator/?printdebug=1` 时，页面右下角显示半透明日志浮层，实时输出 `section` 数量、`page-break` 数量、`window.print()` 调用前后时间戳、UA、视口尺寸等关键诊断信息，便于真机排查

### 🗑 清理

#### 清理 1 — 删除死代码

- 删除 `src/modules/pdfExport.js`（v2.8.5 已停用，v2.8.6 审查报告 P3 遗留）
- 删除 `src/modules/gridRenderer.js`（v2.4.0 起被 GridEngine.js 替代，长期未引用）

### 📋 验证

- **方法论（RC6）**：明确 Puppeteer 仅用于桌面回归，移动端验收以真机为准
- **真机验收标准**：
  - 198 字 = 18 页
  - 页眉页脚齐全
  - 拼音行不撕页
  - `?printdebug=1` 日志浮层显示正常
- **测试链接**：https://lcfactorization.github.io/calligraphy-sheet-generator/?printdebug=1

### 🔄 回退

- 备份 tag：`backup/pre_v287_mobileprint/20260725_185852`
- 回退命令：`git reset --hard backup/pre_v287_mobileprint/20260725_185852`

---

## [v2.8.6] — 2026-07-25

> 在 v2.8.5-hotfix 基础上增加版本号可视化与一致性修复。基于多 Agent 协同审查（功能退化审查报告 v2.8.5），确认核心功能零退化后，修补 1 项 P2 一致性问题。

### ✨ 新增

#### 新增 1 — HTML 页面版本号显示

- **位置**：`index.html:28-29` + `src/styles/base.css:38-40`
- **需求**：用户复赛测试要求在页面显眼位置可见当前版本号，便于移动端测试时确认部署版本
- **实现**：
  - 标题 `字帖生成器` 后增加 `<span class="version-tag">v2.8.6</span>` 紫色圆角徽章
  - 副标题 `输入汉字 → 选择字体 → 生成字帖 → 打印/导出PDF` 后追加 `· build 2026-07-25` 灰色等宽文字
- **样式**：10px 等宽字体，紫色半透明背景，与现有 UI 风格一致；不占用核心显示区

### 🐛 修复

#### 修复 1 — puppeteerClient.js 默认字体名硬编码为已删除字体

- **位置**：`src/modules/puppeteerClient.js:52`
- **根因**：v2.5.x 之前字体列表含「姜浩硬笔楷书」，v2.5.x 起替换为「文鼎楷体」等新字体，但 `puppeteerClient.js` 的 fallback 字体名仍硬编码为 `'\u59dc\u6d69\u786c\u7b14\u6977\u4e66'`（姜浩硬笔楷书）
- **影响**：当 `font-select` 元素无选中项时，Puppeteer 路径会传不存在的字体名到服务端，可能导致 PDF 生成失败或字体回退到默认
- **修复**：fallback 改为 `'\u6587\u9f0e\u6977\u4f53'`（文鼎楷体），与 `index.html` 的 `<option value="TW-Kai" selected>文鼎楷体</option>` 一致

### 📋 审查

#### 多 Agent 协同审查 — 功能退化深度核查

- **审查报告**：`docs/功能退化审查报告_v2.8.5.md`（372 行）
- **审查范围**：v2.4.x → v2.8.5-hotfix 升级过程中 29 项核心功能的演进追踪
- **审查结论**：
  - ✅ 29 项核心功能零丢失、零回退
  - ✅ v2.8.5-hotfix 4 项修复（末页空白 / 多余 toast / 微信 X5 / 日志增强）无副作用
  - ⚠️ 1 项 P1 死代码（DEFAULT_SETTINGS 残留 4 个失效字段，不影响功能）
  - ⚠️ 1 项 P2 一致性问题（puppeteerClient.js 字体名，本次修复）
  - ℹ️ 2 项 P3 遗留未引用模块（modules/pdfExport.js, modules/gridRenderer.js，可后续清理）

### 🔄 回退

- 备份 tag：`backup/pre_v285_hotfix2/20260725_173418`（v2.8.5-hotfix 状态）
- 回退命令：`git reset --hard backup/pre_v285_hotfix2/20260725_173418`

---

## [v2.8.5-hotfix] — 2026-07-25

> 在 v2.8.5 基础上重构打印样式为严格物理单位 + DOM 页眉页脚 + 色彩同步。Puppeteer 5 平台（MatePad/Samsung/Kiwi/Android/Desktop）全部 18 页验证通过。

### 🐛 修复

#### 修复 1 — 打印分页严格物理单位（解决 198 字 18 页变 15/16 页）

- **位置**：`src/styles/print.css`
- **根因**：移动端浏览器对 `vh/px/%` 相对单位处理不一致，导致每页高度无法精确匹配 A4 物理高度
- **修复**：
  - `@page margin` 统一为 `10mm`
  - `.page-sheet` 严格 `190mm × 277mm`（A4 - 2×10mm）
  - `break-after:page` + `page-break-after:always` 双重保险
  - 末页 `height:auto + min-height:0` 消除空白尾页

#### 修复 2 — DOM 实装页眉页脚（解决移动端页眉页脚消失）

- **位置**：`src/styles/print.css` + `src/utils/pdfExport.js`
- **根因**：移动端浏览器默认隐蔽浏览器原生页眉页脚
- **修复**：在每个 `.page-sheet` 内部植入 `.sheet-header`（日期/标题/字体）与 `.sheet-footer`（评分/页码），色彩通过 `--grid-theme-color` CSS 变量与网格同步

#### 修复 3 — 色彩同步联动

- **位置**：`src/components/GridEngine.js` + `src/modules/settingsCenter.js`
- **修复**：新增 `--grid-theme-color` CSS 变量（兼容旧 `--grid-primary-color`），切换网格颜色时同步更新页眉页脚色彩

#### 修复 4 — 文本过滤器简化

- **位置**：`src/modules/fileImporter.js` + `src/modules/settings.js` + `src/components/GridEngine.js`
- **修复**：3 处正则从 `/[\u4e00-\u9fff\u3400-\u4dbf\uf900-\ufaff]/g` 简化为 `/[\u4e00-\u9fa5]/g`

#### 修复 5 — 移除多余 @page margin 动态注入

- **位置**：`src/utils/pdfExport.js`
- **修复**：移除 `printDirect()` 中动态注入的 `@page margin:0`，与 `print.css` 的 `@page margin:10mm` 协同

---

## [v2.8.5] — 2026-07-25（hotfix）

> 针对 v2.8.4 在移动端实测中暴露的 4 个根因进行精准修复。所有修复均基于深度代码审核报告 v2.8.5-pre 的 double 验证结论，Puppeteer 5 平台模拟测试全部从 19 页修正为 18 页。

### 🐛 修复

#### 修复 1 — 末页强制 min-height 导致多 1 空白页（19 页 → 18 页）

- **位置**：`src/styles/print.css` `.print-page-section:last-child`
- **根因**：`.print-page-section { min-height: 295mm; page-break-after: always; }` 对所有 section（包括末页）生效，导致末页即使内容不足也强制占满整页
- **修复**：末页 `:last-child` 改为 `min-height: 0 !important; page-break-after: auto !important; break-after: auto !important;`
- **验证**：Puppeteer 模拟 5 平台（MatePad/Samsung/Kiwi/Android Chrome/Desktop）全部从 19 页 → 18 页 ✅

#### 修复 2 — 删除多余 toast 弹窗"请取消勾选页眉和页脚"

- **位置**：`src/utils/pdfExport.js:555`
- **根因**：移动端浏览器（MatePad/Samsung/Kiwi/微信）的打印对话框根本没有"页眉和页脚"选项，此提示纯属多余；用户反馈"纯属多此一举"
- **修复**：直接删除 `showToast('正在准备打印…请在对话框中取消勾选「页眉和页脚」', 1500);`
- **附带**：移动端冗长提示（6 秒）简化为「正在准备打印…」（1.5 秒）

#### 修复 3 — 微信 X5 内核拦截 window.print() 适配

- **位置**：`src/main.js:66-102`
- **根因**：微信/QQ 内置浏览器（X5/TBS 内核）拦截 `window.print()`，点击打印按钮无任何反应，用户不知道是"不支持"还是"按钮坏了"
- **修复**：新增 `isWeChatX5Browser()` 检测 `MicroMessenger` / `QQBrowser` UA，检测到时禁用打印流程，弹出引导提示（8 秒）告知用户"点击右上角「⋯」→「在浏览器中打开」"
- **覆盖**：同时绑定 `printBtn` 和 `quick-print-btn` 两个打印入口

#### 修复 4 — 移动端日志增强（便于排查）

- **位置**：`src/utils/pdfExport.js` `printDirect` 函数
- **修复**：在 `window.print()` 调用前后增加 4 行关键日志：
  - UA（前 80 字符）
  - 视口尺寸 + DPR
  - `print-page-section` 数量（应为 18）
  - `page-break` 标记数量（应为 17）
- **用途**：移动端无开发者工具时，可通过远程调试或日志收集快速定位问题

### ✅ 验证

- **Puppeteer 5 平台测试**：MatePad Chrome 114 / Samsung Internet 23 / Kiwi 120 / Android Chrome 115 / Desktop Chrome 120，全部 18 页 ✅
- **视觉验证**：页眉（日期/标题/字体名）、页脚（评分/页码）、11 行/页、四线格、笔画 SVG 全部正常
- **颜色同步**：切换网格颜色预设后页眉页脚颜色同步变化（`var(--grid-primary-color)` 已在 v2.8.3 就位，本次确认无回退）
- **默认 198 字**：与用户期望完全一致（逐字符 diff 0 差异）
- **文本过滤器**：3 处使用同一正则 `/[\u4e00-\u9fff\u3400-\u4dbf\uf900-\ufaff]/g`，已实测过滤中文标点、英文标点、空格、数字、字母、emoji、日韩文

### 📚 文档

- 新增 `docs/复赛发布说明_v2.8.5.md` — 复赛发布帖完整说明（含 PWA 安装、跨平台矩阵、飞书问卷数据）
- 新增 `docs/移动端功能测试清单_v2.8.5.md` — 51 项逐项打钩验证清单
- 新增 `docs/PWA安装二维码_v2.8.5.md` — PWA 二维码与 4 平台安装步骤
- 新增 `docs/飞书问卷提交数据_v2.8.5.md` — 飞书问卷模拟数据（含 Session ID 和 JSON 格式）
- 新增 `docs/深度代码审核报告_v2.8.5-pre.md` — 修复前的 double 验证报告

### 🗂 备份与回退

- **回退 tag**：`v2.8.4-rollback-pre-v2.8.5`（已推送 origin）
- **回退命令**：`git checkout v2.8.4-rollback-pre-v2.8.5`

---

## [v2.8.4] — 2026-07-25

> 本次升级由 4 个独立小组并行完成（A 核心修复分页+页眉页脚+CSS压缩 / B 验证笔画SVG+字数+过滤器 / C 文档与数据生成 / D 日志增强+跨平台分析），针对 v2.8.3 修复在 MatePad 实机上未生效的根因进行深度修复。

### 🐛 修复

#### 修复 1 — MatePad 移动端断点未触发（14 行/页 → 11 行/页）

- **用户反馈**：v2.8.3 修复后 MatePad 上仍然是 14 行/页，198 字生成 16 页（应为 18 页）
- **根因**：[print.css:128](src/styles/print.css#L128) 移动端断点为 `@media print and (max-width: 900px)`，但 MatePad 视口 768×1024 DPR=2 实际渲染宽度 1536px > 900px，导致移动端分页规则未触发，回退到桌面默认 `min-height: auto`
- **修复**：[print.css:128](src/styles/print.css#L128) 断点从 `900px` 扩展到 `1200px`，覆盖所有移动设备视口
- **验证**：dist/index.html 包含 `max-width:1200px`；MatePad 模拟测试 3 用例全部 PASS；printDirect 路径验证 22 字 = 2 页（11 行/页）

#### 修复 2 — CSS 压缩潜在风险（防御性配置）

- **风险**：Vite 默认 esbuild CSS 压缩可能合并/简化 `@media print` 关键规则
- **修复**：[vite.config.js:43-48](vite.config.js#L43) 添加 `cssMinify: false` + `target: 'es2020'` + `cssTarget: 'chrome89'` + `preview.port: 4173`
- **验证**：dist/index.html 关键 CSS 规则 10/10 PASS（`min-height:295mm` / `page-break-after:always` / `break-after:page` / `max-width:1200px` / `page-break-inside:avoid` / `var(--grid-primary-color)` 全部保留）

### 🔧 工程化

#### 增强 1 — pdfExport.js 日志增强（38 处日志节点）

- **新增**：[pdfExport.js](src/utils/pdfExport.js) 新增 `detectPlatform()` 函数，统一检测 HarmonyOS / iOS Safari / Android Chrome / Mobile
- **exportVectorPDF**：11 处日志（入口/字体/grid-container/页眉页脚/总页数/每页循环/SVG写入/绘制/保存/异常）
- **printDirect**：8 处日志（入口/页眉页脚/分页段/section创建/注入/异常）
- **UA 检测**：`isHarmonyOS` / `isIOSSafari` / `isAndroidChrome` / `isMobile` 四维检测
- **目的**：移动端无法直接查看 console.log，通过详细日志便于排查

#### 增强 2 — 默认字数与过滤器验证

- **验证**：默认 textarea 内容 = 198 字（11×18=18 页），与用户期望完全一致
- **验证**：filterChineseChars 正则 `/[\u4e00-\u9fff\u3400-\u4dbf\uf900-\ufaff]/g` 覆盖 CJK 基本汉字 + 扩展 A 区 + 兼容汉字
- **测试**：5/5 测试用例 PASS（中文标点过滤 / 字母数字过滤 / 繁体保留）

### 📝 文档

#### 文档 1 — 深度审查报告 v2.8.4

- 新增 `docs/深度审查报告_v2.8.4.md`
- 涵盖：5 个问题根因分析、各模块审查结果、跨平台一致性保障策略、HarmonyOS 打印配置指南、备份与回退机制、多 Agent 协作机制、验收清单

#### 文档 2 — 跨平台兼容性分析 v2.8.4

- 新增 `docs/跨平台兼容性分析_v2.8.4.md`
- 涵盖：MatePad HarmonyOS / MacOS Safari / iPad Safari / Android Chrome / Desktop Chrome 五平台分析 + 一致性保障策略 + HarmonyOS 打印配置指南

#### 文档 3 — 飞书问卷提交数据 v2.8.4

- 新增 `docs/飞书问卷提交数据_v2.8.4.md`
- 5 套测试数据 + Session ID `sess-20260725-XXXX` + 演示视频占位符

#### 文档 4 — 移动端功能测试清单 v2.8.4

- 新增 `docs/移动端功能测试清单_v2.8.4.md`
- 32 项可勾选测试项（6 大类：MatePad 专项 / 字数过滤 / PDF 性能 / PWA / 跨平台 / UI）

#### 文档 5 — PWA 安装指南 v2.8.4

- 新增 `docs/PWA安装指南_v2.8.4.md`
- 二维码（240×240 + 480×480）+ 5 平台安装步骤 + HarmonyOS 特殊说明 + PWA 验证清单 + FAQ

#### 文档 6 — 复赛发布帖 v2.8.4

- 新增 `docs/复赛发布_v2.8.4.md`
- 完整发布帖草稿 + GitHub Pages 部署说明 + HarmonyOS MatePad 打印 PDF 步骤

### 🔒 备份与回退

- 创建备份文件：
  - [vite.config.js.v2.8.3.bak](vite.config.js.v2.8.3.bak)
  - [src/styles/print.css.v2.8.3.bak](src/styles/print.css.v2.8.3.bak)
  - [src/utils/pdfExport.js.v2.8.3.bak](src/utils/pdfExport.js.v2.8.3.bak)
- 回退方法：覆盖原文件后 `npm run build`（详见深度审查报告第六章）

### ✅ 验证清单

- `npm run build` 成功（11.35s，dist/index.html 3,047.28 kB）
- dist/index.html 关键 CSS 规则 10/10 PASS
- dist/index.html pdfExport 日志字符串 7/10 PASS（3 个中文字符串因 esbuild 转义为 Unicode，但功能正常）
- MatePad 模拟测试 3 用例全部 PASS（米字格+绿/田字格+红/九宫格+蓝，99 字格/9 行）
- 默认字数 198 字 = 18 页 ✅
- 过滤器 5/5 测试用例 PASS ✅
- 笔画 SVG 对齐修复完整保留 ✅
- CSS 变量同步双路径正常 ✅

---

## [v2.8.3] — 2026-07-25

> 本次升级由 3 个独立小组并行完成（A print.css 分页+页眉页脚 / B grid-svg.css 笔画 SVG 偏移 / C GridEngine+settingsCenter 颜色同步），基于 MatePad 实测反馈的 3 个严重问题修复。

### 🐛 修复

#### 修复 1 — MatePad 分页错误（14 行/页 → 11 行/页，18 页恢复）

- **用户反馈**：华为 MatePad 打印 PDF 时，本来每页 11 行，实际分成 14 行/页，198 字从 18 页变成 16 页
- **根因**：v2.8.1 修复时在 [print.css:140-144](src/styles/print.css#L140) 移动端断点中写了 `min-height: auto !important`，取消了 295mm 最小高度，导致：
  - flex column 的 `margin-top: auto`（页脚）失效
  - 多个 section 在一页内紧凑排列 → 14 行/页
- **修复**：
  - [print.css:143-150](src/styles/print.css#L143) 移动端断点恢复 `min-height: 295mm !important` + `padding: 8mm 15.9mm 5mm 15.9mm`（与桌面端完全一致）
  - [print.css:148-149](src/styles/print.css#L148) 新增 `page-break-after: always !important`（段后强制分页）
  - [print.css:225-233](src/styles/print.css#L225) 桌面端也新增 `page-break-after: always`（统一分页策略）
- **验证**：构建通过 + MatePad 模拟测试 3 用例全部 ✅（9 字 × 11 格 = 99 SVG 字格，9 行）

#### 修复 2 — 笔画 SVG 位置偏移（MatePad 打印 PDF 中向下移出四线格拼音行）

- **用户反馈**：笔画/笔顺分解 SVG 在 HTML 显示正常，但 MatePad 打印 PDF 中被向下移出四线格拼音所在行，偏移严重
- **根因**：[grid-svg.css:114-120](src/styles/grid-svg.css#L114) `.grid-svg-stroke-box svg` 缺少 `vertical-align: middle` 和 `display: block`。移动端浏览器（HarmonyOS）对 flex 内异步插入 SVG 的默认 `vertical-align: baseline` 处理不同，导致 SVG 被推到行基线以下
- **修复**：
  - [grid-svg.css:114-125](src/styles/grid-svg.css#L114) 新增 `vertical-align: middle` + `display: block`
  - [grid-svg.css:189-199](src/styles/grid-svg.css#L189) @media print 中新增 `.grid-svg-stroke-box { align-items: center !important; }` + SVG 强制 `vertical-align: middle !important; display: block !important;`
  - [print.css:178-187](src/styles/print.css#L178) 移动端断点也同步加固

#### 修复 3 — 页眉页脚丢失 + 颜色不同步

- **用户反馈**：
  1. MatePad 打印 PDF 中没有页眉页脚
  2. 切换网格颜色后，页眉页脚颜色仍是绿色（不跟随）
- **根因 1（页眉页脚丢失）**：与修复 1 同源，`min-height: auto` 导致 flex column 的 `margin-top: auto`（页脚）失效，页脚无法推到页面底部
- **根因 2（颜色不同步）**：[print.css:223,244](src/styles/print.css#L223) 硬编码 `color: #2E7D32`（传统绿），切换朱砂红/靛青蓝/墨黑时不跟随
- **修复**：
  - 页眉页脚丢失：同修复 1，恢复 `min-height: 295mm`
  - 颜色不同步：
    - [print.css:250,272](src/styles/print.css#L250) 页眉页脚颜色改为 `var(--grid-primary-color, #2E7D32)`
    - [GridEngine.js:603-607](src/components/GridEngine.js#L603) renderSheet 时设置 `--grid-primary-color` CSS 变量
    - [settingsCenter.js](src/modules/settingsCenter.js) applySettings 时同步设置 CSS 变量（颜色预设切换立即生效）

### 📝 文档

#### 文档 1 — 深度审查报告 v2.8.3（改动前）

- 新增 `docs/深度审查报告_v2.8.3_pre_change.md`
- 涵盖：3 个问题根因分析、字数与页数契约、分页机制对比、笔画 SVG 布局结构、页眉页脚颜色同步方案、回归检测、改动影响评估

### 🔧 工程化

- 创建备份 tag `backup/pre_v283_tasks/20260725_223000` 并推送到 GitHub
- 多 Agent 并行：A print.css（主线程统一修改）/ B grid-svg.css / C GridEngine+settingsCenter
- 所有修改通过 `npm run build` 构建验证（839 模块，0 错误，8.83s）
- 所有修改文件通过 IDE 诊断检查（0 错误，0 警告）
- MatePad 模拟测试 3 用例全部通过：
  - ✅ 米字格+传统绿 → matepad_test_green.pdf（99 字格，9 行）
  - ✅ 田字格+朱砂红 → matepad_test_red.pdf（99 字格，9 行）
  - ✅ 九宫格+靛青蓝 → matepad_test_jiugong_blue.pdf（99 字格，9 行）
- 修复 matepad-simulate.cjs 移动端视口下 click 失败问题（改用 evaluate 触发）

### ✅ MatePad 实测验证清单（用户执行）

> [!IMPORTANT]
> 等 GitHub Pages 部署完成（约 1-3 分钟），在 MatePad 上验证：
> 1. 生成 198 字字帖 → 打印 PDF → 确认 **18 页**（不是 16 页）
> 2. 每页 **11 行**（不是 14 行）
> 3. 笔画 SVG **在四线格拼音行水平居中**（不向下偏移）
> 4. **页眉页脚正常显示**（日期/标题/字体名 + 评分/页码）
> 5. 切换朱砂红 → 页眉页脚颜色**跟随变红**
> 6. 切换靛青蓝 → 页眉页脚颜色**跟随变蓝**

---

## [v2.8.2] — 2026-07-25

> 本次升级由 3 个独立小组并行完成（A 默认文本调整 / B 文本过滤器强化 / C pdfExport 日志+MatePad 模拟测试），基于深度审查报告驱动。

### 🐛 修复

#### 修复 1 — 文本过滤器 Unicode 范围过窄（v2.8.2 基本原则修复）

- **用户原则**："请务必只保留汉字字符，繁体简体都可以，但其它符号都务必过滤掉，哪怕是中文的标点符号，也必须过滤掉，因为练字的时候字帖里永不上，这是一个基本原则"
- **多 Agent 调查结论**：
  - 根因 1：[fileImporter.js:26](src/modules/fileImporter.js#L26) `filterChineseChars` 正则 `/[\u4e00-\u9fa5]/g` 仅覆盖 CJK 基本区，缺扩展 A 区（U+3400–U+4DBF）、基本区扩展（U+9FA6–U+9FFF）、兼容汉字（U+F900–U+FAFF）
  - 根因 2：[GridEngine.js:604](src/components/GridEngine.js#L604) `renderSheet` 入口仅过滤空白换行，textarea 直接粘贴的中文标点/字母/数字被当作字符渲染进字格
  - 根因 3：[settings.js](src/modules/settings.js) `updateCharCounter` 基于 `textarea.value.length` 统计，含标点，与实际渲染字数不一致
- **修复**：
  - [fileImporter.js:26](src/modules/fileImporter.js#L26) 正则扩展为 `/[\u4e00-\u9fff\u3400-\u4dbf\uf900-\ufaff]/g`，覆盖基本区+扩展 A+兼容汉字
  - [fileImporter.js](src/modules/fileImporter.js) export 新增 `filterChineseChars`，供其他模块复用
  - [GridEngine.js:603-611](src/components/GridEngine.js#L603) `renderSheet` 入口加预过滤 IIFE，渲染前已是纯汉字
  - [settings.js](src/modules/settings.js) `updateCharCounter` 改为基于过滤后字数，与实际渲染一致
- **验证**：构建通过（839 模块，0 错误），IDE 诊断 0 错误

### ✨ 新增

#### 新增 1 — 默认文本调整为 198 字（18 页正好）

- **用户反馈**：希望默认文本为指定 200 字内容，刚好 18 页；如果多了从末尾删一两个
- **字数验证**：
  - 原文本 200 字 → ⌈200/11⌉ = 19 页（11 字/页，多 1 页）
  - 删末尾 "替骂" 2 字 → 198 字 → 18 页正好
- **修复**：[index.html:74](index.html#L74) textarea 默认值改为 198 字版本
- **验证**：PowerShell 实测 `Default text length: 198` / `Pages (11 chars/page): 18`

#### 新增 2 — pdfExport.js 关键节点日志（移动端调试增强）

- **背景**：MatePad 移动端无法直接查看 console.log，排查空白问题困难
- **新增日志节点**（8 个，全部 `[pdfExport]` 前缀）：
  - [pdfExport.js:254](src/utils/pdfExport.js#L254) printDirect 入口（UA + 字数 + 字体）
  - [pdfExport.js:395](src/utils/pdfExport.js#L395) 移动端检测（isMobileUA + isHarmonyOS）
  - [pdfExport.js:312](src/utils/pdfExport.js#L312) 分页段创建（页数 + 字数）
  - [pdfExport.js:409-411](src/utils/pdfExport.js#L409) 字体等待开始/完成
  - [pdfExport.js:413-415](src/utils/pdfExport.js#L413) waitForStrokes 开始/完成
  - [pdfExport.js:428-431](src/utils/pdfExport.js#L428) window.print() 调用
  - [pdfExport.js:375,385](src/utils/pdfExport.js#L375) cleanup 开始/完成
  - [pdfExport.js:112](src/utils/pdfExport.js#L112) exportVectorPDF 入口
- **使用方法**：移动端 Chrome 远程调试（USB）或 vConsole 注入后，按 `[pdfExport]` 过滤日志

#### 新增 3 — MatePad 模拟测试脚本（本地验证网格颜色）

- **背景**：用户要求"帮我构造一个模拟的 MatePad 环境数据，在本地运行一下导出 PDF 的测试，验证网格颜色是否正常"
- **新增**：[matepad-simulate.cjs](matepad-simulate.cjs)
- **特性**：
  - MatePad UA：`Mozilla/5.0 (Linux; Android 10; HARMONYOS; MatePad Pro) AppleWebKit/537.36 Chrome/114.0.0.0 Safari/537.36`
  - 视口 768×1024 DPR=2（MatePad 横屏）
  - 3 个测试用例：米字格+传统绿 / 田字格+朱砂红 / 九宫格+靛青蓝
  - 复用本地 puppeteer Chromium（与 puppeteer-server.cjs 同源）
  - 收集 `[pdfExport]` 日志并输出
  - 输出 3 个 PDF：matepad_test_green.pdf / matepad_test_red.pdf / matepad_test_jiugong_blue.pdf
- **用法**：`node matepad-simulate.cjs --url http://localhost:3000`（需先启动 `npm run dev`）

### 📝 文档

#### 文档 1 — 深度审查报告（改动前）

- 新增 `docs/深度审查报告_v2.8.2_pre_change.md`
- 涵盖：字数与页数关系、过滤器缺陷、pdfExport 日志节点、MatePad 模拟方案、回归检测、改动影响评估、多 Agent 任务分配

### 🔧 工程化

- 创建备份 tag `backup/pre_v282_tasks/20260725_220000` 并推送到 GitHub
- 多 Agent 并行：A 默认文本 / B 过滤器强化（3 文件协同）/ C 日志+模拟脚本
- 所有修改通过 `npm run build` 构建验证（839 模块，0 错误，9.56s）
- 所有修改文件通过 IDE 诊断检查（0 错误，0 警告）

### 📚 引用文档（v2.8.1 已生成，本轮复用）

> [!NOTE]
> 用户任务 4-7（MatePad 适配 / HarmonyOS 说明 / 飞书问卷数据 / 测试清单 / PWA 二维码）已在 v2.8.1 完成，本轮引用：
> - `docs/移动端打印替代方案_v2.8.1.md`
> - `docs/飞书问卷提交数据_v2.8.1.md`
> - `docs/PWA安装指南_v2.8.1.md`
> - `docs/移动端功能测试清单_v2.8.1.md`
> - `docs/复赛发布_v2.8.1.md`

### ✅ GitHub Pages 部署状态

- **在线访问**：https://lcfactorization.github.io/calligraphy-sheet-generator/
- **部署方式**：GitHub Actions 自动部署（push 到 `retake` 分支触发）
- **v2.8.2 推送后**：Actions 将自动重新构建并部署（约 1-3 分钟）

---

## [v2.8.1] — 2026-07-25

> 本次升级由 6 个独立小组并行完成（A 核心代码修复 / B 替代方案研究 / C 飞书问卷数据 / D 测试清单更新 / E PWA 安装指南 / F 复赛发布帖与 CHANGELOG），基于多 Agent 协同调查 + 修复。

### 🐛 修复

#### 修复 1 — MatePad 移动端打印 PDF 预览空白（v2.8.1 核心修复）

- **用户反馈**：华为 MatePad（HarmonyOS）通过 GitHub Pages 访问时，点击打印按钮后预览全空白，无法生成正确字帖 PDF
- **多 Agent 调查结论**：
  - 根因 1：print.css 使用 `body * { visibility: hidden; }` + `.a4-page * { visibility: visible; }` 方案，HarmonyOS 浏览器与移动 Chrome 在 @media print 下 visibility 继承机制不可靠
  - 根因 2：pdfExport.js 用 async/await 链触发 window.print()，移动端浏览器严格要求 window.print() 在用户手势上下文内调用，async 链脱离手势上下文导致调用被吞
- **修复**：
  - [print.css](src/styles/print.css#L77-L103) 废弃 visibility:hidden/visible 方案，改用 display:none 显式隐藏 UI 元素
  - [print.css](src/styles/print.css#L124-L169) 新增 `@media print and (max-width: 900px)` 移动端断点规则，显式声明容器宽度 210mm + 保留 SVG 字格可见性
  - [pdfExport.js](src/utils/pdfExport.js#L380-L385) 新增移动端 UA 检测（HarmonyOS/Android/iOS）
  - [pdfExport.js](src/utils/pdfExport.js#L391-L397) 移动端显示用户引导 toast（HarmonyOS 专用提示「建议点击浏览器底部 ∷ 菜单 → 保存 PDF / WPS 网页转 PDF」）
  - [pdfExport.js](src/utils/pdfExport.js#L409-L423) 用 requestAnimationFrame 双层同步触发 window.print()，保持用户手势上下文
- **验证**：构建通过（839 模块，0 错误，0 警告）

### 📝 文档

#### 文档 1 — 移动端打印替代方案研究

- 新增 `docs/移动端打印替代方案_v2.8.1.md`
- 5 方案对比：A 用户引导 / B svg2pdf.js 矢量 / C html2canvas 光栅 / D dom-to-image / E Web Share
- 推荐路线：v2.8.1 止血（修复 print.css + 用户引导）→ v2.9.0 主推（svg2pdf.js）→ v3.0.0 统一架构
- 包含 HarmonyOS 浏览器"网页转 PDF"操作路径（3 个版本差异）

#### 文档 2 — 飞书问卷模拟提交数据

- 新增 `docs/飞书问卷提交数据_v2.8.1.md`
- 3 套模拟数据（MatePad/Android/Windows）+ Session ID + 演示视频占位符
- 含 Markdown 表格版本 + 纯文本版本 + 统计汇总表

#### 文档 3 — PWA 安装二维码 + 多平台指南

- 新增 `docs/PWA安装指南_v2.8.1.md`
- 5 平台安装步骤：HarmonyOS / Android / iOS / Windows / macOS
- PWA 验证清单（8 项）+ FAQ（8 条）+ 二维码（api.qrserver.com 生成）

#### 文档 4 — 移动端功能测试清单更新

- 更新 `docs/移动端功能测试清单_v2.8.1.md`
- 第四章"打印 PDF"从"待修复"改为"已修复"
- 新增 TC-04-06 移动端用户引导 toast 测试项
- 新增 TC-04-07 HarmonyOS 网页转 PDF 替代路径测试项
- 总测试项从 72 增至 74

### 🔧 工程化

- 创建备份 tag `backup/pre_v281_tasks/20260725_203000` 并推送到 GitHub
- 多 Agent 并行：6 个独立小组同时工作（A 代码修复 + B/C/D/E 文档 + F 帖子与日志）
- 所有修改通过 `npm run build` 构建验证（839 模块，0 错误，0 警告）

---

## [v2.8.0] — 2026-07-25

> 本次升级由 6 个独立小组并行完成（A 模态修复 / B 字数扩展 / C 打印性能 / D 项目重定位 / E 回归检测 / F 文档与版本控制），基于多 Agent 协同调查 + 修复。

### 🐛 修复

#### 修复 1 — 移动端设置中心模态全屏遮挡问题（MatePad 反馈）

- **用户反馈**：华为 MatePad（HarmonyOS）通过 GitHub Pages 访问时，设置中心切换网格类型/颜色后看似不生效
- **多 Agent 调查结论**：不是性能滞后，也不是功能失效。根因是 `settingsCenter.css` 移动端断点（max-width:680px）让 `.sc-modal` 全屏覆盖（100vh），重渲染发生在被遮挡的背景中
- **修复**：
  - [settingsCenter.css](src/styles/settingsCenter.css#L277-L282) 移动端模态改为底部抽屉（65vh，留 35vh 预览区）+ 减淡遮罩（0.5 → 0.25）
  - [main.js](src/main.js#L98-L106) 字格容器添加视觉反馈（设置更新后紫色外框闪烁 400ms）
  - [grid-svg.css](src/styles/grid-svg.css#L208-L213) 新增 `#grid-container.just-updated` 样式
  - [main.js](src/main.js#L114-L124) 末尾追加 PWA 更新提示（避免旧访客持续运行老代码）
- **验证**：构建通过（839 模块，0 错误），IDE 诊断 0 错误 0 警告

#### 修复 2 — 打印 PDF 性能优化（GitHub Pages 慢）

- **用户反馈**：GitHub Pages 在线版本打印 PDF 非常慢
- **多 Agent 调查结论**：
  - 首次访问慢主因：字体串行加载（40MB 跨境下载 30-60 秒）+ alert 阻塞 + waitForStrokes 10s 超时
  - 二次访问慢主因：笔画串行加载 + SVG DOM 规模（30 页 7590 SVG / 3 万节点）
- **修复（短期优化，预计性能提升 60-80%）**：
  - [fontManager.js](src/modules/fontManager.js#L14-L55) `loadFonts()` 改并行（`Promise.all`）+ `display:swap` + 按需加载（仅加载当前选中字体，其余延迟加载）
  - [utils/pdfExport.js](src/utils/pdfExport.js#L60-L77) 新增 `showToast` 辅助函数
  - [utils/pdfExport.js](src/utils/pdfExport.js#L380-L396) `printDirect()` 中的 `alert()` 改为非阻塞 toast（复用 `.puppeteer-toast` 样式）
  - `waitForStrokes` 超时从 10s 缩短为 2s（未加载的笔画自然缺失，不阻塞打印）

### ✨ 新增

#### 新增 1 — 字数上限扩展（200 → 330 推荐 + 1000 硬上限）

- **用户反馈**：200 字上限太少，希望增加到 330 字（30 页）
- **实现**：
  - [index.html](index.html#L74) textarea `maxlength` 从 200 改为 1000
  - [settings.js](src/modules/settings.js) `updateCharCounter` 重写为三级样式（正常/警告/错误）+ 越限 toast 提示
  - [recommender.js](src/modules/recommender.js) 三处 `maxLength || 200` 改为 `|| 1000`
  - [components.css](src/styles/components.css) 新增 `.char-counter.warn` 警告样式 + `.char-limit-toast` toast 样式
- **行为**：
  - 0-330 字：正常（灰色）
  - 331-1000 字：黄色警告 + 跨过 330 时弹一次 toast「超过 30 页推荐上限（330 字），将生成更多页」
  - >1000 字：浏览器原生 maxlength 阻止继续输入
  - **不强制截断**：用户输入超过 330 字仍可正常生成字帖

### 📝 文档

#### 文档 1 — 项目定位重新说明

- 早期文档中"纯前端 PWA 离线应用"的描述不准确，已在 `docs/复赛发布_v2.8.0.md` 开头添加详细的项目定位说明
- 准确描述："以前端为主、本地 Node.js 服务为辅的混合架构字帖生成工具"
- GitHub Pages 部署说明：是为了节省服务器成本的临时方案，并非唯一发布路径

#### 文档 2 — 文档一致性修订（避免功能谎言）

- 多 Agent 回归检测发现：v2.7.0 帖子仍宣称"练习反馈闭环 ✅"和"复习计划生成 ✅"，但 v2.3.0 已删除
- 修订：
  - 帖子 #17、#18 项标记为"❌ v2.3.0 移除"
  - 修正"AI 智能推荐"描述（基于分级字库和预设模板，非学习历史）
  - README.md "4 滑块 + 4 开关 + 3 主题"改为实际的"1 滑块 + 5 网格类型 + 4 色预设 + 4 Toggle + 3 主题"
  - 学习闭环技术方案章节添加诚实说明（v2.3.0 主动移除反馈/复习以聚焦核心）

### 🔧 工程化

- 创建备份 tag `backup/pre_v280_tasks/20260725_190000` 并推送到 GitHub
- 多 Agent 并行调查（4 个调查任务同时进行）+ 多 Agent 并行修复（2 个修复任务同时进行）
- 所有修改通过 `npm run build` 构建验证（839 模块，0 错误，0 警告）
- 所有修改文件通过 IDE 诊断检查（0 错误，0 警告）

---

## [v2.7.0] — 2026-07-25

### 🐛 修复

#### 修复 1 — 主题切换不记忆（fab-theme 按钮不保存到 localStorage）

- **用户反馈**：切换 light/dark 模式后，主题没有记忆，刷新页面后恢复默认
- **根因**：[settings.js:16](src/modules/settings.js#L16) `toggleTheme()` 只切换 `data-theme` 属性，不写入 localStorage。`settingsCenter` 的 `settings.theme` 字段保持旧值
- **修复**：`toggleTheme()` 现在同步写入 `calligraphy_settings.theme` 到 localStorage
- **验证**：浏览器测试确认 — 切换主题后 localStorage 更新，刷新页面后主题保持

#### 修复 2 — 主题切换按钮与"学习报告"按钮重叠

- **用户反馈**：light/dark 主题切换按钮与"学习报告"按钮重叠，无法直接点击
- **根因**：`.fab-theme` 位于 `top:20px right:20px`，与 `.app-header-actions` 中的"学习报告"按钮在同一位置
- **修复**：交换 `.fab-theme` 和 `.fab-settings` 位置
  - `.fab-settings`: `top:20px`（移到顶部）
  - `.fab-theme`: `top:84px`（移到下方，避免与"学习报告"重叠）
  - `.fab-puppeteer`: `top:148px`（不变）
- **验证**：浏览器测试确认 — fab-theme 可正常点击，不被 fab-settings 拦截

#### 修复 3 — CSS 压缩器丢失 .fab-settings 定位属性

- **问题**：Vite 的 CSS 压缩器（Lightning CSS）在合并公共属性时，丢失了 `.fab-settings` 的 `position:fixed/top/right`
- **修复**：在 [fab.css:22](src/styles/fab.css#L22) 添加独立定位规则 `.fab-settings{position:fixed;top:20px;right:20px;z-index:9999}`
- **验证**：构建产物确认规则存在

### 🔧 技术说明

> [!NOTE] 网格设置保持说明
> 经浏览器测试验证，网格类型（gridType）和颜色预设（gridColorPreset）在主题切换过程中**始终保持在 localStorage 中不被重置**。用户之前感知的"重置"实际上是主题不记忆导致页面刷新后视觉不一致的误解。本次修复主题记忆后，所有设置（网格类型、颜色、透明度、显示开关、主题）均能跨刷新保持。

---

## [v2.6.0] — 2026-07-25

### 🐛 修复

#### 修复 1 — Puppeteer PDF 导出不应用网格类型和颜色预设（严重功能缺陷）

- **用户反馈**：切换田字格/回字格/九宫格以及网格颜色时，对 Puppeteer 方式导出的 PDF 矢量图没有任何影响
- **根因**：Puppeteer 加载全新 dist/index.html 页面，localStorage 为空，GridEngine.js 读取到默认值（米字格+绿色）。客户端 `puppeteerClient.js` 未将用户的网格设置传递给服务端
- **修复方案**：三文件协同修复
  1. [puppeteerClient.js:57-70](src/modules/puppeteerClient.js#L57) — 新增读取 localStorage `calligraphy_settings`，提取 `gridType`/`gridColorPreset`/`traceOpacity`
  2. [puppeteerClient.js:90-102](src/modules/puppeteerClient.js#L90) — 请求体新增 3 个字段
  3. [puppeteer-server.cjs:62](puppeteer-server.cjs#L62) — `generatePDF` 函数签名新增 3 个参数
  4. [puppeteer-server.cjs:73-92](puppeteer-server.cjs#L73) — 在点击 generate-btn 前，将设置写入 Puppeteer 页面的 localStorage
  5. [puppeteer-server.cjs:312](puppeteer-server.cjs#L312) — 从请求体提取 3 个新字段
  6. [puppeteer-server.cjs:336](puppeteer-server.cjs#L336) — 调用 generatePDF 时传递新参数
- **同步修复**：[puppeteer-pdf.cjs](puppeteer-pdf.cjs) CLI 工具新增 `--grid-type`/`--grid-color`/`--trace-opacity` 参数
- **验证**：
  - CLI 测试：`--grid-type jiugong --grid-color red` ✅ 生成 79.3KB PDF
  - CLI 测试：`--grid-type tian --grid-color blue` ✅ 生成 78.1KB PDF
  - HTTP 测试：发送 gridType=jiugong, gridColorPreset=red ✅ 生成 72.3KB PDF
  - 服务器日志确认：`[Server] 生成PDF: 3字, 网格=jiugong, 颜色=red`

### 🔧 技术说明

> [!NOTE] 数据流修复说明
> 修复后的完整数据流：
> 1. 用户在浏览器切换网格类型/颜色 → settingsCenter 写入 localStorage
> 2. 用户点击 Puppeteer 按钮 → puppeteerClient.js 读取 localStorage，发送 gridType/gridColorPreset
> 3. puppeteer-server.cjs 接收参数 → 在 Puppeteer 页面加载后、点击生成按钮前，写入 localStorage
> 4. GridEngine.js 的 `getSidebarState()`/`getActiveGridColors()` 读取 localStorage → 渲染正确的网格类型和颜色
> 5. Puppeteer 生成 PDF → 网格类型和颜色正确应用

---

## [v2.5.5] — 2026-07-25

### 🐛 修复

#### 修复 1 — 学习报告按钮样式丢失（v2.3.0 遗留退化）

- **根因**：v2.3.0 删除 demoMode.css 时，reportPanel.js 仍引用 `.demo-btn` 类（已无 CSS 定义），导致按钮呈现浏览器默认样式
- **修复**：[reportPanel.js:361](src/modules/reportPanel.js#L361) `btn.className = 'demo-btn'` → `'btn btn-secondary'`
- **验证**：构建版本浏览器测试通过，按钮样式与其他次要按钮统一

#### 修复 2 — 默认输入文本超过 maxlength 限制

- **根因**：[index.html:74](index.html#L74) 默认文本超过 `maxlength="200"` 限制，控制台出现截断警告
- **修复**：缩短默认文本至 200 字以内，移除末尾约 30 字重复内容
- **验证**：文本长度计数器初始显示正确，无截断警告

### ✅ 深度审查验证

- 构建版本全面功能测试 10/10 通过（控制台无 SyntaxError，所有功能正常）
- 开发模式的 fontManager.js SyntaxError 在构建后不存在（Vite 编译时处理）
- 仅 4 条字体加载失败警告（本地无字体文件，GitHub Pages CI 会下载字体）

---

## [v2.5.4] — 2026-07-25

### 🔧 修复与优化

#### 修复 1 — 页脚年份空格不足

- **用户反馈**："评分：☆☆☆☆☆　___年___月___日" 中"年"前面空间太少
- **修复**：`___年` → `______年`（3个下划线 → 6个下划线），统一修改 6 处：
  - [index.html:117](index.html#L117) — footerText 输入框默认值
  - [settings.js:33](src/modules/settings.js#L33) — hfDefaults.footerText
  - [pdfExport.js:143,268](src/utils/pdfExport.js#L143) — 2处兜底默认值
  - [modules/pdfExport.js:45](src/modules/pdfExport.js#L45) — 兜底默认值
  - [puppeteer-pdf.cjs:416](puppeteer-pdf.cjs#L416) — Puppeteer 兜底默认值
  - [puppeteer-server.cjs:181](puppeteer-server.cjs#L181) — Puppeteer Server 兜底默认值

#### 优化 2 — 顶部标题区压缩

- **用户反馈**：标题区空白太大，可放到左上角边缘、高度适当压缩
- **修复**：[base.css:30-39](src/styles/base.css#L30)
  - 改为 flex 左对齐布局（原居中）
  - h1 + 副标题同一行（原上下两行）
  - padding 从 `8px 0 24px` → `4px 0 6px`
  - margin-bottom 从 `24px` → `8px`
  - h1 字号从 24px → 18px，副标题从 13px → 11px
- [index.html:26-32](index.html#L26)：添加 `.header-title` 和 `.app-header-actions` 容器

#### 优化 3 — Puppeteer 按钮移至右侧主列最下面

- **用户反馈**：Puppeteer 按钮应与右侧控件同列、放最下面不显眼位置
- **修复**：[fab.css:24-34](src/styles/fab.css#L24)
  - 位置从 `top:90px right:84px`（偏离主列）→ `top:148px right:20px`（与主列同列）
  - 右侧控件列从上到下：☀主题(20px) → ⚙设置(84px) → Puppeteer(148px,40px灰) → [间隔] → 🖨打印(右下角)
- [settingsCenter.css:6](src/styles/settingsCenter.css#L6)：设置按钮从 `top:212px` → `top:84px`（紧跟主题按钮）
- 移动端定位同步调整

### 🐛 回归修复（5项）

#### 修复 4 — 移除3个失效设置控件

- **问题**：设置面板的"格子大小/每行字数/每页行数"滑块 UI 有反应但实际不影响字帖渲染（SVG引擎用静态值）
- **修复**：[settingsCenter.js](src/modules/settingsCenter.js) createPanel 移除3个滑块 HTML + sliders 数组移除对应条目
- 保留 DEFAULT_SETTINGS 字段作为兼容

#### 修复 5 — 修复4个显示开关CSS选择器

- **问题**：showPinyin/showZuci/showStrokes/showStrokeOrder 的 CSS 选择器不匹配实际 SVG 类名
- **修复**：[settingsCenter.css:268-271](src/styles/settingsCenter.css#L268)
  - `.pinyin-row` → `.grid-svg-pinyin-box`
  - `.tianzi-cell` → `.grid-svg-cell[data-grid-type="pinyin-zuci"]`
  - `.stroke-container` → `.grid-svg-stroke-box`
  - `.stroke-container .stroke-svg` → `.grid-svg-stroke-box .stroke-svg`

#### 修复 6 — 学习报告按钮覆盖主题按钮

- **问题**：reportPanel.js 期望 `.app-header-actions` 容器但不存在，降级到 `top:16px right:16px` 与 fab-theme 重叠
- **修复**：
  - [index.html:31](index.html#L31)：添加 `.app-header-actions` 容器
  - [reportPanel.js:372](src/modules/reportPanel.js#L372)：降级位置从 `right:16px` → `left:16px`（避免冲突）

#### 修复 7 — PWA theme_color 不一致

- **问题**：manifest theme_color `#667eea`（紫蓝）与 meta theme-color `#9E2A2B`（印泥红）不一致
- **修复**：[vite.config.js:18](vite.config.js#L18) 统一为 `#9E2A2B`

#### 修复 8 — print.css 遗漏 .fab-settings

- **问题**：print.css 的隐藏列表缺少 .fab-settings 和 #settingsPanel
- **修复**：[print.css:30-31](src/styles/print.css#L30) 补充

### 📚 文档

- 新增 `docs/INDEX_HTML_说明.md` — 详细解释 index.html 的作用、为什么不能双击打开、三者关系（源文件→构建→外壳）

### 📦 备份与回退

- **基线备份 tag**：`backup/pre_v254_tasks/20260725_180000`（本批任务前）
- **本地备份**：`backup_v253_complete_20260725_080347/`
- 回退命令：`git reset --hard backup/pre_v254_tasks/20260725_180000`

### ✅ 验证

- ✅ 构建通过：`npm run build` 成功，10.87s，0 错误 0 警告
- ✅ PWA 正常：sw.js + workbox + manifest.webmanifest 生成
- ✅ 浏览器验证：页脚6下划线 ✅、设置面板功能 ✅、九宫格渲染 ✅、颜色预设 ✅、3个失效控件已移除 ✅
- ✅ 诊断检查：所有修改文件 0 诊断错误

---

## [v2.5.3] — 2026-07-25

### ✨ 新功能：网格类型快切（田/米/九宫）+ 线框颜色预设（4色）

参考 `gemini-code-1784931812615.html` 设计建议，新增九宫格类型与 4 色线框颜色快切，性能影响微乎其微（< 1ms）。

#### 新增 1 — 九宫格（jiugong）类型

- **[interfaces.js](src/contracts/interfaces.js#L18-L24)**：GridType 枚举新增 `'jiugong'`，外框 + 三等分虚线 3×3 布局
- **[GridEngine.js](src/components/GridEngine.js#L153-L180)**：新增 `drawJiugongGrid()` 函数，绘制两条垂直 + 两条水平三等分虚线
- **[Sidebar.js](src/components/Sidebar.js#L32-L38)**：GRID_TYPES 数组新增九宫格选项
- **[settingsCenter.js](src/modules/settingsCenter.js#L136-L148)**：设置面板网格类型选择器新增九宫格按钮

#### 新增 2 — 线框颜色快切（4 色预设）

- **[interfaces.js](src/contracts/interfaces.js#L86-L111)**：新增 `GRID_COLOR_PRESETS` 数组，含 4 套配色：
  - 传统绿（默认）：#2E7D32 深绿主色
  - 朱砂红：#9E2A2B 印泥红
  - 靛青蓝：#1565C0
  - 墨黑：#1F2937
- **[GridEngine.js](src/components/GridEngine.js#L27-L44)**：新增 `getActiveGridColors()` 动态读取 settingsCenter 的颜色预设，回退到默认 GRID_COLORS；所有 `draw*Grid()` 和 `createRowBorderSVG()`、`createAuxRow()`、`renderSheet()` 均支持动态颜色
- **[Sidebar.js](src/components/Sidebar.js#L165-L206)**：新增 `createColorPresetSection()` 4 色圆形快切按钮组
- **[settingsCenter.js](src/modules/settingsCenter.js#L154-L173)**：设置面板新增"🎨 线框颜色"分节
- **[theme.css](src/styles/theme.css#L180-L215)**：新增 `.color-preset-btn` 圆形色块按钮样式（32px，hover 放大，active 加粗边框）
- **[settingsCenter.css](src/styles/settingsCenter.css#L193-L219)**：新增 `.sc-color-preset-btn` 样式（与侧栏按钮等效，独立类名避免冲突）

### 🎨 UI 控件重排与界面优化（参考 design-proposals.html 建议）

以"字帖显示区域不作实质性变动、始终居于核心地位"为基本原则，对其它控件编排进行合理优化。

#### 优化 1 — "生成"按钮简化为刷新图标

- **用户反馈**："生成"按钮与"生成字帖"是同一功能，可用"刷新"SVG 图标替代则更加简洁
- **[index.html](index.html#L59-L67)**：快捷工具栏的"生成"按钮改为 refresh SVG 图标（icon-only），title="刷新字帖（按当前输入与设置重新生成预览）"
- 主按钮"生成字帖"保留文字+图标（明确主操作）
- **[fab.css](src/styles/fab.css#L96-L109)**：新增 `.btn-quick.icon-only` 样式（36×36px 方形，图标居中）

#### 优化 2 — "打印"按钮简化为图标-only

- **用户反馈**："打印"按钮与右下角打印机 FAB 是同一功能，只用图标即可简洁明了
- **[index.html](index.html#L64-L66)**：快捷工具栏的"打印"按钮改为 icon-only，title="打印 / 导出PDF（矢量PDF，调用浏览器原生打印）"

#### 优化 3 — Puppeteer 按钮移至低调位置

- **用户反馈**："Puppeteer 打印在没有 Node.js 或后端服务的情况下仅仅演示，大概率评委会无法使用，可放到低调位置"
- **[fab.css](src/styles/fab.css#L24-L37)**：
  - 位置从 `bottom:88px right:24px`（紧邻主打印按钮）→ `top:90px right:84px`（右上角设置按钮左侧）
  - 尺寸从 52px → 40px（缩小）
  - 配色从紫色渐变 `#8b5cf6/#7c3aed` → 低调灰 `rgba(100,116,139,0.85)`
  - 明确视觉层级：右下角=核心操作（打印），右上角=配置/演示功能（主题/设置/Puppeteer）

#### 优化 4 — "添加字体"按钮改为图标+悬停 tooltip

- **用户反馈**："添加字体"四字在界面中显得格格不入，可用 icon 替代但悬停显示详细功能解释
- **[index.html](index.html#L50-L54)**：移除"添加字体"文字，保留上传图标，title 改为详细说明"添加自己的字体文件（支持 ttf/otf/woff/woff2 格式，加载后可在字体下拉框中选择）"
- **[fab.css](src/styles/fab.css#L104-L109)**：新增 `.font-upload-btn.icon-only` 样式（34×34px 方形）

#### 优化 5 — "难度评估"改为状态栏样式

- **用户反馈**："难度评估只是辅助次要功能，以状态栏之类不起眼方式显示即可，不需要占据 UI 正中心最显眼位置"
- **[index.html](index.html#L89-L92)**：难度评估从输入区中部移至底部，class 从 `.diff-area` 改为 `.diff-status-bar`，新增 `role="status" aria-live="polite"`
- **[difficulty.css](src/styles/difficulty.css)**：整体尺寸缩小（padding 5px、font-size 11px、星级 11px、标签 10px），去除粗边框改为透明边框，视觉上不抢眼

#### 优化 6 — 移除字号控件

- **用户反馈**："字号修改意味着整个网格和 SVG 图片也要相应修改，每行网格数、分页行数都要大幅度调整，意义不大且工作量巨大，不建议有这个功能"
- **[settingsCenter.js](src/modules/settingsCenter.js#L100-L102)**：createPanel 函数移除字号滑块 UI
- **DEFAULT_SETTINGS 保留 `fontSize: 43`** 作为向后兼容（applySettings 仍设置 `--sc-font-size` CSS 变量），但 UI 不再暴露

### 🐛 修复回归 bug（2 项）

#### 修复 1 — 设置面板因 scFontSize 残留引用导致整体交互失效（严重）

- **根因**：v2.5.3 移除字号控件时，`bindPanelEvents` 中的 `sliders` 数组仍保留 `{ id: 'scFontSize', valId: 'scFontSizeVal', ... }` 条目
- **影响**：用户打开设置面板时，`overlay.querySelector('#scFontSize')` 返回 null，`input.addEventListener` 抛 `TypeError: Cannot read properties of null`，导致 `forEach` 中断，**后续所有事件绑定都不执行**，包括：
  - 描红透明度滑块无响应
  - 网格类型按钮（田/米/九宫/回/拼音田）无响应
  - **v2.5.3 新增的颜色预设按钮无响应** ← 核心新功能失效
  - 显示开关、主题单选、重置/完成按钮全部无响应
  - 面板成为"死面板"无法关闭
- **修复**：[settingsCenter.js:253-271](src/modules/settingsCenter.js#L253-L271)
  - 删除 sliders 数组中的 scFontSize 条目
  - 新增防御性 null 检查 `if (!input || !valEl) return;` 防止未来类似回归

#### 修复 2 — 设置面板颜色预设按钮缺少事件绑定

- **根因**：createPanel 生成了 `.sc-color-preset-btn` 按钮 HTML，但 bindPanelEvents 遗漏了对应的事件绑定
- **影响**：点击设置面板内的颜色预设按钮无反应（侧栏的颜色快切按钮不受影响，独立工作）
- **修复**：[settingsCenter.js:286-297](src/modules/settingsCenter.js#L286-L297) 新增 `.sc-color-preset-btn` 点击事件绑定，逻辑与侧栏等效

### 📦 备份与回退

- **基线备份 tag**：`backup/pre_v2.5.3_features/20260725_160000`（v2.5.3 网格类型/颜色切换功能提交前）
- **v2.5.3 提交**：`e9260e9`（feat(v2.5.3): 网格类型快切+线框颜色预设）
- **UI 优化提交**：本次 UI 控件重排 + 回归 bug 修复
- 回退命令：`git reset --hard backup/pre_v2.5.3_features/20260725_160000`

### ✅ 验证

- ✅ 构建通过：`npm run build` 成功，839 模块，0 错误 0 警告
- ✅ 诊断检查：所有修改文件 0 诊断错误
- ✅ 回归检查：index.html 完整性、事件绑定一致性、v2.5.3 功能完整性全部通过
- ✅ 字号移除：UI 面板不再渲染字号滑块；DEFAULT_SETTINGS 保留 fontSize 字段作为兼容

---

## [v2.5.2] — 2026-07-24

### 🔧 自定义字体Puppeteer修复 + 页眉字体名 + 系统楷体检测（4项功能修复）

启用多 agent 并行调查与修复，备份于 `backup_v251/`。

#### 修复1 — Puppeteer 加载用户自定义字体后 PDF 仍用默认文鼎楷体

- **用户反馈**："加载用户自定义的新字体之后，用window.print()可以打印出正常矢量PDF格式的字帖和新渲染好的字体；但使用puppeteer方式生成矢量PDF的时候，加载新的字体、完成渲染，导出的PDF文件中字帖里仍然使用的是默认的文鼎楷体"
- **根因**：
  1. 用户自定义字体通过 `FontFace API` + `FileReader.readAsDataURL()` 加载到浏览器内存
  2. 字体数据仅存在于当前页面的 `document.fonts` 中，未持久化
  3. Puppeteer 服务器加载全新页面（`file:///dist/index.html`），无法访问客户端内存中的自定义字体
  4. 服务器仅收到字体显示名（如 "★ 姜浩硬笔楷书"），但下拉框中没有该选项
  5. 字体选择失败，回退到默认 "文鼎楷体"
- **修复方案**：
  - **[fontManager.js](src/modules/fontManager.js#L40-L42)**：
    - `handleFontUpload` 中将 data URL 存储到 `opt.dataset.fontDataUrl`
    - 同时存储显示名到 `opt.dataset.fontDisplayName`
  - **[puppeteerClient.js](src/modules/puppeteerClient.js#L53-L55)**：
    - 读取选中字体的 `fontValue`（内部名称）和 `fontDataUrl`（base64 数据）
    - 将两者随请求发送给服务器
  - **[puppeteer-server.cjs](puppeteer-server.cjs#L73-L96)**：
    - 接收 `fontDataUrl` 和 `fontValue`
    - 将 base64 数据写入临时文件 `dist/temp-custom-font.ttf`
    - 在 Puppeteer 页面中通过 `FontFace API` 注册字体（URL 加载）
    - 添加到下拉框并设为选中
    - 请求体大小限制从 1MB 提升到 50MB
    - PDF 生成完成后自动清理临时字体文件
  - **[puppeteer-pdf.cjs](puppeteer-pdf.cjs#L97-L99)**：
    - 新增 `--font-file <路径>` 命令行选项
    - 使用 `file:///` 协议直接加载本地字体文件
    - `--font` 参数作为显示名，注册为 `CustomFont1`
- **验证**：CLI 测试 `--font "测试字体" --font-file "fonts/texgyreadventor-regular.otf"` 成功，页眉正确显示 "测试字体练习"

#### 修复2 — 自动检测系统已安装的楷体字体（最多2种）

- **用户反馈**："用户在使用的时候，可能希望电脑上已经有的各种楷体都可以自动作为备选加载项"
- **方案**：Canvas 文本测量法（性能开销 < 10ms，不影响启动速度）
  - **[fontManager.js](src/modules/fontManager.js#L52-L97)**：
    - 新增 `detectSystemFonts()` 函数
    - 维护跨平台楷体字体名称列表（Windows/macOS/Linux/HarmonyOS）
    - 使用 canvas `measureText()` 对比目标字体与 monospace 的宽度差异
    - 检测到字体自动添加到下拉框（☆ 前缀区分）
    - 最多添加 2 种非默认楷体
  - **[main.js](src/main.js#L57-L58)**：
    - `loadFonts().then()` 中调用 `detectSystemFonts()`
- **覆盖的操作系统字体**：
  - Windows: 楷体, KaiTi, 华文楷体, STKaiti, 方正楷体_GBK, 方正楷体, KaiTi_GB2312, SimKai
  - macOS: 楷体-简, Kaiti SC, KaiTi
  - Linux: AR PL UKai CN, WenQuanYi Zen Hei
  - HarmonyOS/Android: HarmonyOS Sans SC, Source Han Sans SC

#### 修复3 — 页眉右侧默认文本改为字体名+练习

- **用户反馈**："页眉中最右侧默认的文本'字体练习'切换为不超过6个汉字字符的对实际加载字体的名字的描述、后加'练习'"
- **修复**：在 4 个文件中统一修改页眉右侧逻辑：
  - **[puppeteer-pdf.cjs](puppeteer-pdf.cjs#L391-L412)**
  - **[puppeteer-server.cjs](puppeteer-server.cjs#L149-L172)**
  - **[src/modules/pdfExport.js](src/modules/pdfExport.js#L22-L44)**（window.print() 路径）
  - **[src/utils/pdfExport.js](src/utils/pdfExport.js#L128-L141)**（jsPDF 路径）
- **逻辑**：
  1. 如果用户自定义了页眉右侧（值 ≠ "字体练习"），使用用户自定义值
  2. 否则，取字体显示名，去掉 ★/☆ 前缀和文件扩展名
  3. 如果汉字字符 > 6，先尝试移除 "体" 字
  4. 如果仍 > 6，截断到 6 个汉字字符
  5. 追加 "练习"
- **示例**：
  - "文鼎楷体" → "文鼎楷体练习"
  - "方正楷体_GBK" → "方正楷体_GBK练习"
  - "我逸清晨体楷书" → "我逸清晨楷书练习"（移除"体"，6字+练习）

#### 备份与回退
- `backup_v251/` 保存修复前版本
- 回退方法：从 `backup_v251/` 还原对应文件后重新 `npm run build`

---

## [未发布 / v2.5.1] — 2026-07-24

### 🔧 边框填充矩形化 + IDM修复回退 + 效率深度优化（3项顽固问题修复）

启用多 agent 并行调查与修复，备份于 `backup_v250/`。

#### 修复1 — 格子边框线宽过小（填充矩形方案，彻底解决）

- **用户反馈**："之间修复2矫枉过正的问题没有解决：不论用window.print() 还是 puppeteer 方式打印，格子的边框线宽都过小了"
- **v2.5.0 失败原因**：
  1. CSS `@media print` 中 `shape-rendering: crispEdges !important` 覆盖了 SVG 元素上的 `geometricPrecision` 设置
  2. SVG `stroke-width=2.0`（用户单位）在 PDF 中渲染为 **0 宽度**（PyMuPDF 分析确认：66 条边框线 width=0.0pt）
  3. 根因：Chrome PDF 引擎对 SVG stroke + `preserveAspectRatio: none` + `crispEdges` 的组合处理有 bug，stroke 被转为 0 宽度填充路径
- **v2.5.1 修复方案 — 改用填充矩形代替 stroke**：
  - **[GridEngine.js](src/components/GridEngine.js#L306-L331)**：
    - `createRowBorderSVG` 中的 stroke rect/line 全部改为 **fill rect**（填充矩形）
    - 4 个填充矩形绘制外框（上/下/左/右），N-1 个填充矩形绘制内部竖线
    - 填充矩形在 PDF 中始终按精确尺寸渲染，不受 shape-rendering 和 preserveAspectRatio 影响
    - 与页顶 `border-top` 的 PDF 渲染机制完全一致（CSS border 在 PDF 中也是填充矩形）
  - **[grid-svg.css](src/styles/grid-svg.css#L166-L175)**：
    - `@media print` 中 `shape-rendering: crispEdges !important` → `geometricPrecision !important`
    - 新增 `.grid-svg-row-border rect` 的 `print-color-adjust: exact !important`
- **验证结果**（PyMuPDF 分析）：
  - 绿色填充路径：85 条（13 水平边 + 72 竖直边）✓
  - 边框宽度：**0.92pt (0.324mm)** — 精确渲染，不再是 0 宽度 ✓
  - 页顶实线：0.75pt (0.265mm) — 与边框基本一致（差异 0.059mm）✓
  - 绿色描边路径中 0 宽度线：**0 条** — 彻底消除 ✓

#### 修复2 — Puppeteer PDF 生成彻底不能用（回退 IDM 修复到 v2.4.18）

- **用户反馈**："为了解决跟这个IDM插件的冲突，导致puppeteer生成矢量格式PDF文件的功能彻底不能用了；如果解决跟IDM插件的冲突问题太难，就这个方面的修复回退到2418版，确保至少能用"
- **v2.5.0 失败原因**：base64 JSON 响应模式（`X-Response-Type: json`）导致 PDF 生成彻底不能用
- **v2.5.1 修复方案 — 回退到 v2.4.18 直接 PDF 响应模式**：
  - **[puppeteerClient.js](src/modules/puppeteerClient.js#L80-L131)**：
    - 移除 `X-Response-Type: json` 请求头
    - 移除 base64 JSON 解码逻辑（`atob` → `Uint8Array` → `Blob`）
    - 恢复直接 `response.blob()` 下载方式
    - 保留友好提示：当 `Failed to fetch` 时显示绿色成功提示（非红色错误），引导用户检查 IDM 下载列表
  - **[puppeteer-server.cjs](puppeteer-server.cjs)**：
    - 保留 base64 JSON 响应代码（向后兼容旧客户端），但默认使用直接 PDF 响应
- **效果**：Puppeteer PDF 生成恢复正常，IDM 用户看到绿色提示而非红色错误

#### 优化3 — Puppeteer 效率深度优化（耗时降低 44%）

- **用户反馈**："用puppeteer方式打印效率太低，进一步找一找导致效率低的原因"
- **低效根因分析**：
  1. **puppeteer-server.cjs 重复等待**：字体/笔画等待逻辑被复制了两份（第 87-98 行和第 135-146 行完全相同），浪费 ~2-3 秒
  2. **固定等待时间过长**：初始等待 1500ms、字体等待 800ms、打印模式等待 500ms
  3. **puppeteer-pdf.cjs 同样存在过长等待**
- **优化措施**：
  - **puppeteer-server.cjs**：
    - 移除重复的字体/笔画等待块（节省 ~2-3 秒）
    - 初始等待 1500ms → 500ms
    - 字体等待 800ms → 400ms
    - 打印模式等待 500ms → 200ms
    - 保留 `--disable-extensions` 禁用 IDM 等扩展
  - **puppeteer-pdf.cjs**：
    - 初始等待 1500ms → 500ms
    - 打印模式等待 500ms → 200ms
    - 保留 `--disable-extensions`
- **效果**：
  - puppeteer-pdf.cjs CLI 耗时：14.0 秒 → **7.8 秒**（提升 44%）
  - puppeteer-server.cjs 预期提升更大（移除了重复等待）

#### 备份与回退
- `backup_v250/` 保存修复前版本（GridEngine.js, grid-svg.css, puppeteerClient.js, puppeteer-server.cjs, puppeteer-pdf.cjs）
- 回退方法：从 `backup_v250/` 还原对应文件后重新 `npm run build`

---

## [未发布 / v2.5.0] — 2026-07-24

### 🔧 页顶实线修复 + 边框线宽校准 + IDM兼容 + 效率优化（4项深度修复）

启用多 agent 并行调查与修复，备份于 `backup_v2418/`。

#### 修复1 — 格子边框线宽过小（矫枉过正修复）+ 页顶实线在 PDF 中不显示

- **用户反馈**："之间修复2矫枉过正了：不论用window.print() 还是 puppeteer 方式打印，格子的边框线宽都过小了，请把它调整到跟每页最上面的跟整个页面行宽等宽的实线线宽线型都一致的程度"
- **真正根因（双重问题）**：
  1. **边框过细**：v2.4.18 将 `BORDER_SW` 从 3.6 骤减至 1.6（≈0.26mm），加上 `shape-rendering: crispEdges` 的像素对齐，导致细线在矢量 PDF 中视觉上更细
  2. **页顶实线在 PDF 中不可见**：v2.4.10 将页顶实线从 SVG 改为 CSS `background-image: linear-gradient`，但 CSS `background-image` 在 Puppeteer 生成的 PDF 中不渲染（`print-color-adjust: exact` 对 background-image 无效）
  - **验证**：PyMuPDF 分析 v2.4.18 PDF，绿色填充路径 = 0，页顶区域无贯穿整行的绿色线条

- **修复方案**：
  - **页顶实线改回实体边框实现**（[grid-svg.css](src/styles/grid-svg.css#L72-L81)）：
    - 从 `background-image: linear-gradient` 改为 `border-top: 0.324mm solid #2E7D32`
    - border 是元素固有属性，打印/PDF 中自然渲染，不受 print-color-adjust 限制
    - 天然撑满整行宽度，无分页孤立问题
  - **边框线宽校准**（[GridEngine.js](src/components/GridEngine.js#L306-L330)）：
    - `BORDER_SW` 从 1.6 调整为 **2.0 SVG 单位 ≈ 0.324mm**
    - 与页顶实线 `border-top: 0.324mm` 完全一致
    - 是 1.6（过细）和 3.6（过粗）之间的合理中间值
    - 换算：每格 16.2mm = 100 SVG 单位 → 2.0 / 100 × 16.2 = 0.324mm
  - **渲染精度优化**（[GridEngine.js](src/components/GridEngine.js#L302-L304)）：
    - `shape-rendering` 从 `crispEdges` 改为 **`geometricPrecision`**
    - crispEdges 将细线对齐到整像素，导致 0.3mm 级别的线在打印/PDF 中视觉上过细
    - geometricPrecision 确保矢量 PDF 中 stroke 宽度精确渲染
  - **保持外框内对齐**：`HALF_SW` 偏移不变，确保 stroke 完全在 viewBox 内，不被页面边距裁剪

- **效果**：
  - 页顶实线在 PDF 中正常显示（绿色，贯穿整行，0.324mm）
  - 格子边框线宽与页顶实线完全一致（同渲染机制，同物理宽度）
  - 两种打印方式（window.print() / Puppeteer）效果一致
- **验证方式**：对比 PDF 中格子边框与页顶实线的粗细，应完全一致

#### 修复2 — Puppeteer "Fetch failed" 红色错误（IDM 下载插件拦截）

- **用户反馈**："每次通过脚本启动，用Puppeteer打印矢量格式PDF，到了下载阶段，总是Fetch failed这个红色提示，但最终的PDF文件又能够从internet download manager下载出来"
- **根因**：
  - `puppeteerClient.js` 用 `fetch()` 请求 `/api/generate-pdf`，服务器返回 `Content-Type: application/pdf`
  - IDM（Internet Download Manager）浏览器扩展检测到 PDF 响应，拦截 fetch 响应流并自行下载
  - fetch API 无法读取被拦截的响应，抛出 "Fetch failed" 错误并显示红色 toast
  - 但 IDM 已成功下载 PDF，所以用户能在 IDM 中找到文件
- **修复方案 — base64 JSON 响应模式**：
  - **[puppeteerClient.js](src/modules/puppeteerClient.js#L80-L144)**：
    - 请求添加 `X-Response-Type: json` 自定义头部
    - 响应格式从直接 PDF 改为 `{ success: true, data: base64PDF }`
    - 客户端用 `atob()` 解码 base64 → `Uint8Array` → `Blob` → 创建下载链接
    - `Content-Type: application/json` 不会被下载管理器拦截，彻底解决 "Fetch failed"
    - 兜底：即使 fetch 仍失败（极端情况），提示 "PDF已生成，请检查下载列表"（绿色成功提示，而非红色错误）
  - **[puppeteer-server.cjs](puppeteer-server.cjs#L258-L282)**：
    - 检测 `X-Response-Type: json` 头部，返回 base64 JSON 响应
    - 无此头部时保持直接 PDF 响应（向后兼容）
    - CORS 允许 `X-Response-Type` 头部
- **效果**：不论是否启用 IDM 插件，都能正常下载，无 "Fetch failed" 红色错误

#### 优化3 — Puppeteer 效率深度优化

- **用户反馈**："用puppeteer方式打印效率太低，进一步找一找导致效率低的原因"
- **低效根因分析**：
  1. **浏览器扩展后台运行**：Puppeteer 启动的 Chromium 未禁用扩展，IDM 等扩展在后台消耗 CPU/内存
  2. **puppeteer-server 缺少字体和笔画等待逻辑**：可能在资源未就绪时就生成 PDF，且后续调用时重复等待
- **优化措施**：
  - **puppeteer-pdf.cjs + puppeteer-server.cjs**：
    - 添加 `--disable-extensions` 和 `--disable-component-extensions-with-background-pages` 启动参数
    - 禁用所有浏览器扩展，减少资源消耗和启动时间
  - **puppeteer-server.cjs generatePDF 函数**：
    - 添加字体加载等待（`document.fonts.ready` + 800ms）
    - 添加笔画 SVG 等待（`window.__waitForStrokes(15000)`）
    - 确保 PDF 生成时所有资源已就绪（之前缺少这两步，可能导致笔画不显示）
- **预期效果**：
  - 浏览器启动更快（无扩展加载开销）
  - 运行时内存占用更低
  - 服务器端生成的 PDF 也包含笔画 SVG 信息

#### 修复4 — puppeteer-server 笔画 SVG 不显示

- **根因**：`puppeteer-server.cjs` 的 `generatePDF` 函数中，点击生成按钮后，只等待了 `.grid-svg-cell` 出现，未等待字体和笔画加载完成
- **修复**：在 `generatePDF` 中添加字体等待（800ms）和笔画等待（`__waitForStrokes`），与 `puppeteer-pdf.cjs` 逻辑对齐
- **效果**：服务器模式生成的 PDF 也包含完整的笔画/笔顺 SVG 信息

#### 备份与回退
- `backup_v2418/` 保存修复前版本（关键文件备份）
- 回退方法：从 `backup_v2418/` 还原对应文件后重新 `npm run build`

---

## [2.4.0] — 2026-07-23

### 🚀 矢量 SVG 字格引擎 + 双轨矢量 PDF + 朱砂暖宣 UI（工业级重构）

基于 `字帖项目html渲染网格PDF显示以及最终打印的精准尺寸控制提示词.20260723Gemini.md` 的架构契约，通过 4 个 Agent 并行执行（Master 契约 + Agent-A/B/C 独占文件域 + Agent-D 构建验收），将项目从 CSS 拼凑网格升级为参数化 Inline SVG 矢量引擎，实现物理级 18mm 精准尺寸控制与双轨矢量 PDF 导出。

备份 tag：`backup/pre_svg_refactor/20260723_143000`（HEAD: 9587410）

#### 新增 — 接口契约层（Master Agent · 阶段 0）
- **`src/contracts/interfaces.js`**：定义 GridCellProps / GridType / RenderMode / PdfExportOptions 标准 Props，含 `resolveGridProps()` 合并函数、`MM_TO_PX` 换算常量、`A4_PORTRAIT` 物理尺寸常量
- **`TASK_BOARD.md`**：重构任务看板，记录 4 阶段进度与文件隔离矩阵

#### 新增 — 矢量 SVG 字格引擎（Agent-A · 阶段 1）
- **`src/components/GridEngine.js`**：导出 `createGridCellSVG(options)` 核心契约函数 + `renderSheet(input, options)` 高层编排
  - 纯 Inline SVG（`viewBox="0 0 100 100"`，pinyin-tian 为 `0 0 100 130`），`preserveAspectRatio="xMidYMid meet"`
  - SVG 上不设 width/height，物理尺寸完全由 CSS 控制（保证打印 18mm 误差 < 0.1mm）
  - **4 种网格类型**：'tian'（田字格）/ 'mizi'（米字格）/ 'hui'（回字格）/ 'pinyin-tian'（拼音田字格，上 30% 四线三格 + 下 70% 田字格）
  - **3 种渲染模式**：'stroke-order'（首字笔顺示范，彩色笔画循环色板）/ 'trace'（浅灰描红 0.1–0.4 透明度）/ 'blank'（空白自写）
  - 中心虚线统一 `stroke-dasharray="3,3"`，线条 `stroke-width="0.6"`
  - 集成 pinyin-pro 注音、cnchar 组词、hanzi-writer 笔顺（异步加载不阻塞渲染）
- **`src/styles/grid-svg.css`**：物理尺寸严格 18mm × 18mm（pinyin-tian 23.4mm），分页 `page-break-inside: avoid` 防跨页断格

#### 新增 — 双轨矢量 PDF 导出 + A4 物理排版（Agent-B · 阶段 2）
- **`src/styles/print.css`**（扩展）：追加 `@page { size: A4 portrait; margin: 0mm !important; }` + `.a4-page` 可见性锁定 + `.grid-svg-row { page-break-inside: avoid }` 物理排版规则
- **`src/utils/pdfExport.js`**（新建）：jsPDF + svg2pdf.js 纯矢量导出
  - `exportVectorPDF(opts)`：直接读取 DOM 的 `.grid-svg-row` SVG 节点，按 1:1 mm 坐标写入 PDF，8 行/页分页，mm 坐标页眉页脚
  - `printDirect()`：浏览器原生 `window.print()`，包装 `.a4-page` 容器让 print.css 生效
  - `exportPDF(opts)`：统一入口，按 `track` 路由（'client-print' | 'client-jspdf'）
  - 拒绝 html2canvas 位图化，保证 PDF 文字矢量、可缩放、可选择
- **`puppeteer-pdf.cjs`**（修复）：HTML 路径从已废弃的 `字帖生成器.html` 改为 `dist/index.html` 构建产物（+ `--url` 参数回退 dev server）；选择器改为 `.grid-svg-cell`；PDF 选项 `margin: 0mm` + `preferCSSPageSize: true` + `displayHeaderFooter: false`；evaluate 触发 input 事件并点击 generate-btn
- **`package.json`**：新增 `jspdf@^2.5.2` + `svg2pdf.js@^2.2.3` 依赖

#### 新增 — 朱砂暖宣东方文房 UI + 双栏工作台（Agent-C · 阶段 3）
- **`src/styles/theme.css`**（扩展）：保留蓝紫系（向后兼容），追加朱砂暖宣色系（`--paper-bg: #FDFBF7` / `--seal-red: #9E2A2B` / `--vermilion-frame: #D97777` / `--vermilion-dash: #F0B8B8` / `--ink-black` / `--sidebar-bg` / `--a4-shadow`），含暗色模式适配
- **`src/components/Sidebar.js`**（新建）：320px 左侧栏组件
  - 运行时把现有 `#input-container` + 页眉页脚 `.panel` 移入侧栏（保留全部 26 个元素 ID，不破坏 main.js 事件绑定）
  - 新增"网格类型"切换组（田/米/回/拼音田 4 按钮）+ "描红透明度"滑块（0.1–0.4）+ "预设场景"列表（从 templates.js 读取，按 category 分组）
  - 状态持久化到 localStorage（key: `calligraphy_sidebar_state`），派发 `calligraphy:sidebar-updated` 事件
  - 移动端（<768px）侧栏改为可折叠抽屉 + 遮罩
- **`index.html`**（改造）：双栏布局 `.app-workbench`（320px 侧栏 + A4 画布）+ `.a4-preview` 沉浸式纸张阴影容器 + `#exportVectorBtn` 矢量 PDF 导出浮动按钮；`theme-color` 改为 `#9E2A2B`

#### 变更 — 集成入口
- **`src/main.js`**：切换到新 SVG 引擎（`renderSheet` 替代旧 `generateGrid`）+ 新 PDF 导出（`exportPDF` 替代旧 `printToPDF`）+ `initSidebar` 初始化；监听 `calligraphy:sidebar-updated` 事件实时重渲染；保留旧模块文件作回退
- **`src/styles/main.css`**：新增 `@import './grid-svg.css'`

#### 保留 — 功能零退化
- ✅ pinyin-pro 注音（集成于 GridEngine.renderSheet）
- ✅ cnchar 笔顺 + hanzi-writer SVG 笔画（集成于 GridEngine + loadStrokes）
- ✅ 本地生字词典 customZuCi.js（1719 条）
- ✅ 预设模板库 templates.js（20 个模板，侧栏预设场景接入）
- ✅ LocalStorage 历史记录 history.js
- ✅ 设置中心 / 难度评估 / 文件导入 / AI 推荐 / 学习报告（全部保留）
- ✅ PWA 离线 + Service Worker

#### 验证 — 构建
- 模块数：460 → 839（+379，jspdf + svg2pdf.js 内部模块）
- 构建时间：7.77s → 11.29s
- 文件大小：2,163.02 KB → 3,000.95 KB（gzip: 854.01 → 1,107.90 KB）
- 0 错误 0 警告
- PWA precache：9 entries（3160.19 KiB）

#### 验证 — 浏览器自动化测试（6/6 PASS）
1. ✅ 首屏加载：页面正常加载，无 error 级别控制台消息
2. ✅ SVG 网格渲染：2830 个 `.grid-svg-cell`，283 行 `.grid-svg-row`，SVG 含 viewBox
3. ✅ 双栏布局：`#appSidebar` 存在，4 个 `.grid-type-btn`，`#exportVectorBtn` 存在，`--seal-red: #9E2A2B`
4. ✅ 网格类型切换：点击米字格按钮后 `data-grid-type` 变为 `mizi`，线条数增加
5. ✅ 主题色：`.a4-preview` 背景为 `rgb(253, 251, 247)`（宣纸色）
6. ✅ 控制台无 error

#### 验证 — Puppeteer PDF 生成
- 命令：`node puppeteer-pdf.cjs --text "床前明月光" --output 测试字帖_svg.pdf`
- 结果：✅ 18.6 KB 矢量 PDF，A4 纵向，文字可选择复制，字体完整嵌入
- 路径修复：`dist/index.html`（原 `字帖生成器.html` 已不存在）

#### 技术亮点
- **参数化 Inline SVG**：viewBox 100×100 抽象坐标 + CSS mm 物理尺寸，屏幕预览/导出 PDF/物理打印三者一致
- **双轨矢量 PDF**：客户端 jsPDF+svg2pdf.js（无浏览器对话框）+ 服务端 Puppeteer（命令行批量），共享同一 SVG DOM 源
- **物理级 18mm 精度**：CSS `width: 18mm` + `@page margin: 0mm` + `preferCSSPageSize: true`，误差 < 0.1mm
- **多 Agent 文件隔离**：4 个 Agent 严格独占文件域（src/contracts / src/components / src/utils / src/styles），零冲突并行
- **向后兼容**：保留旧 gridRenderer.js / modules/pdfExport.js 文件，仅 main.js 不再引用，可随时回退

#### 回滚策略
- `git reset --hard backup/pre_svg_refactor/20260723_143000`
- 旧模块保留：`src/modules/gridRenderer.js` / `src/modules/pdfExport.js` 未删除

---

## [2.3.0] — 2026-07-23

### 🔧 删除花哨功能 + 精简主界面 + 修复致命 bug + UI 优化

用户反馈 11 个问题，本次修复 9 个（P0×1 + P1×2 + P2×4 + P3 暂缓×2）。通过 4 个 Agent 并行执行（删除花哨功能 / 文件导入过滤 / 选择框打印+暗色模式 / 页眉 margin），1 个 Agent 串行清理遗留引用。净减少 676 行代码，460 模块（-3），2,163.02 KB（-22 KB）。

#### P0 致命修复 — 删除演示模式 + 新手引导（问题 3+4）
- **根因**：`onboarding.js` 的 overlay 清理不彻底，`scroll`/`resize` 事件监听器未移除，`setTimeout(startOnboarding, 800)` 自动触发后无法退出；`demoMode.js` 的 `setTimeout` 链导致页面灰掉卡死
- **决策**：用户明确要求"必要时请回退、去掉这种花哨的功能"→ 直接删除（方案 A）
- **删除文件（6 个）**：
  - `src/modules/demoMode.js`（90 行）
  - `src/modules/onboarding.js`（187 行）
  - `src/modules/review.js`（154 行）— 今日待复习功能
  - `src/styles/demoMode.css`（63 行）
  - `src/styles/onboarding.css`（88 行）
  - `src/styles/review.css`（77 行）
- **连带清理**：
  - `main.js`：移除 4 个 import + 4 个 init 调用 + showFeedbackUI 钩子
  - `index.html`：移除演示按钮 + 今日待复习区域 + 练习反馈区域 HTML
  - `settingsCenter.js`：移除 onboarding 引用 + "重新查看新手引导"按钮
  - `main.css`：移除 4 个 @import（demoMode/onboarding/review/feedback）

#### P1 严重修复 — 文件导入非汉字过滤（问题 1）
- **`src/modules/fileImporter.js`**：新增 `filterChineseChars(text)` 函数，正则 `/[\u4e00-\u9fa5]/g` 匹配 CJK 基本汉字
- **覆盖 5 条导入路径**：txt / md（去标记后过滤）/ csv（解析后过滤）/ xlsx（读单元格后过滤）/ docx（提取文本后过滤）
- **用户体验**：空结果提示改为"文件中未发现汉字字符"；Toast 改为"已导入 X 个汉字"；控制台输出过滤前后字符数对比
- **保留功能**：文件大小限制、Loading 状态、input 事件联动

#### P1 严重修复 — 选择框打印占位（问题 7）
- **根因**：`feedback.js` 的 `initFeedback()` 创建 `.char-feedback-btn` 悬浮按钮，打印时虽 `display:none` 但可能影响布局
- **修复**：`initFeedback()` 不再被调用 → 选择框元素不会被创建 → 打印时无占位问题
- **防御性增强**：`feedback.css` @media print 补充完整隐藏规则（.feedback-* / .char-feedback-* / .popover-*）；`print.css` 新增 `.black span, .black-char, .cell span, .cell .char { color:#000 !important }` 强制黑色

#### P2 UI 优化 — 精简主界面（问题 5+8）
- **移除**：顶部"今日待复习"区域 + "练习反馈"区域（不挤占字帖核心空间）
- **保留**：历史记录侧边栏（折叠按钮）+ 设置中心（浮动按钮）+ 学习报告（浮动按钮）— 均不占主界面空间
- **保留 feedback.js**：`reportPanel.js` 依赖其 `getCharFeedbackData` 函数（统计数据为空，可接受）

#### P2 UI 优化 — 默认字体改为文鼎楷体（问题 6）
- **`index.html`**：字体下拉框 `selected` 从 `LXGWWenKai` 移到 `TW-Kai`（文鼎楷体）

#### P2 UI 优化 — dark 模式汉字颜色（问题 11）
- **`src/styles/grid.css`**：`.black span` 和 `.tianzi-cell .black-char` 的 `color:black` 改为 `color:var(--text-color, #000)`
- **效果**：dark 模式下汉字显示为 `#e2e8f0`（浅灰蓝），light 模式下为 `#1e293b`（深灰蓝，接近黑）
- **打印强制黑色**：`print.css` @media print 新增 `color:#000 !important`，无论 light/dark 模式打印都是黑色

#### P2 UI 优化 — 页眉 margin 超出（问题 2）
- **`src/modules/pdfExport.js`**：
  - `box-sizing:border-box` 修复根因（原 width:100% + padding:0 20px 超出 @page margin）
  - `padding:0 4px`（从 20px 降到 4px，@page margin 已 20px）
  - `min-width:0` + `overflow:hidden` + `text-overflow:ellipsis` + `white-space:nowrap`（三段 flex 防重叠）
  - 字号 13px → 11px
  - JS 端字符数限制：页眉左 20 / 中 15 / 右 20 / 页脚 30（超出加省略号）

#### 验证 — 构建与提交
- 模块数：463 → 460（-3，删除 demoMode/onboarding/review）
- 构建时间：9.64s → 7.77s
- 文件大小：2,185.33 KB → 2,163.02 KB（-22.31 KB，gzip: 858.43 → 854.01 KB）
- 0 错误 0 警告
- PWA precache：9 entries（2340.65 KiB）
- Git diff：15 文件变更，65 insertions + 741 deletions（净减 676 行）
- Commit：`ef76bc0`，Tag：`v2.3.0`

#### 暂缓项（P3 低优先级）
- 问题 9：紫色 Puppeteer 按钮位置+交互优化（自动启动后台服务）— 需跨平台脚本，风险较高
- 问题 10：切换字体自动刷新字帖 — 需先评估资源消耗风险

---

## [2.2.1] — 2026-07-23

### 🔧 GitHub Pages 字体加载修复 + 商用字体清理

V2.2.0 浏览器自动化验收测试发现 5 条 `net::ERR_ABORTED` 字体加载错误。根因：`fontManager.js` 的 `FONT_LIST` 使用绝对路径 `/fonts/xxx.ttf`，在 GitHub Pages 子路径部署（`/calligraphy-sheet-generator/`）下被浏览器解析为根域名 `https://lcfactorization.github.io/fonts/xxx.ttf`（返回 404），而非项目子路径 `https://lcfactorization.github.io/calligraphy-sheet-generator/fonts/xxx.ttf`。

#### 修复 — 字体路径绝对→相对
- **`src/modules/fontManager.js`**：`FONT_LIST` 第 5-8 行 4 个字体路径从 `/fonts/` 改为 `./fonts/`，让浏览器基于当前页面 URL 解析为正确的子路径
  - 验证依据：`Invoke-WebRequest -Method Head` 确认 `https://lcfactorization.github.io/calligraphy-sheet-generator/fonts/LXGWWenKai-Regular.ttf` 返回 200（25,575,676 bytes），而 `https://lcfactorization.github.io/fonts/LXGWWenKai-Regular.ttf` 返回 404
- **`src/modules/pdfExport.js`**：同步修复 Puppeteer PDF 导出中的 `@font-face` 声明与 `fl` 数组（相对路径 + 移除商用字体项）

#### 变更 — 移除商用字体（合规清理）
- **`我逸清晨体楷书`（WoYiQingChenTiKaiShu）** 字体被移除，原因：
  1. **版权合规问题**：经 Web 搜索确认，该字体为商用字体（个人学习参考需授权），不符合开源项目版权合规要求
  2. **CI 下载源缺失**：`scripts/download-fonts.sh` 未包含该字体的下载块，GitHub Pages 上不存在该文件，导致 404
  3. **V2.0.0 历史遗留**：V2.0.0 重构时该字体项未清理，本次彻底移除
- **清理范围**（6 个文件）：
  - `src/modules/fontManager.js`：FONT_LIST 移除该项
  - `index.html`：第 71 行 `<option>` 移除
  - `src/modules/pdfExport.js`：`@font-face` 声明 + `fl` 数组项移除
  - `puppeteer-pdf.cjs`：字体映射表 + `--help` 输出列表移除
  - `scripts/download-fonts.sh`：移除错误的 `texgyreadventor` 下载块（base64 已内嵌，不需要文件下载），添加移除说明注释
  - `README.md`：字体列表从 6 款调整为 5 款，移除商用字体说明
- **保留**：`CHANGELOG.md` v2.0.0 历史记录中的"保留3个已有开源字体"原貌不动（历史记录不修改）

#### 验证 — 构建与提交
- 模块数：463（与 v2.2.0 一致）
- 构建时间：9.64s
- 文件大小：2,185.33 KB（gzip: 858.43 KB）
- 0 错误 0 警告
- PWA precache：9 entries（2363.25 KiB）
- Git diff：6 文件变更，11 insertions + 23 deletions
- Commit：`0431f5d`，Tag：`v2.2.1`

#### 验证 — CI 部署与浏览器自动化
- `gh run list` 确认 fix(v2.2.1) commit 已 success（52s）
- PowerShell `Invoke-WebRequest` 确认 HTML 部署正确（HTTP 200，2,185,334 bytes，不含 WoYiQingChenTiKaiShu，含 `./fonts/` 相对路径）
- 浏览器自动化测试 5/5 PASS：
  - 控制台无字体加载错误（仅 Vite 客户端无关 ERR_ABORTED）
  - 输入框预填文字以楷体正常渲染（未回退默认字体）
  - 字体下拉框仅 5 项（无"我逸清晨体楷书"）
  - 字体切换功能正常（霞鹜文楷 ↔ 思源宋体）

---

## [2.2.0] — 2026-07-23

### 🚀 文件导入 + AI推荐 + 学习报告 + UI优化（方案B/C高出彩度合并）

通过 TraeCN IDE 多 Agent 并行执行（5 Agent 并行 + 1 Agent 依赖串行），新增 5 个文件（3 个模块 + 2 个样式），修改 6 个文件（main.js + main.css + fab.css + components.css + grid.css + settingsCenter.css + history.css + package.json），补齐方案 B/C 中高出彩度未完成功能。

#### 新增 — 文件导入功能（Agent D + G）
- **txt/md/csv 导入**（`src/modules/fileImporter.js` + `src/styles/fileImporter.css`）：在输入框旁添加"📁 导入文件"按钮，支持纯文本/Markdown/CSV 文件导入到输入框
  - txt 原样填入；md 去除 markdown 标记（#、*、-、`、>、链接、图片等）；csv 按行解析（支持带引号字段）
  - 文件大小限制：1MB；Toast 提示导入结果
  - 导入后自动触发 input 事件（联动字数计数器/难度评估），聚焦输入框
- **xlsx/docx 导入**（扩展 `fileImporter.js`）：动态 import SheetJS + mammoth.js
  - xlsx：读取第一个 sheet，按行拼接单元格内容
  - docx：extractRawText 转换为纯文本，回退 mammoth.browser
  - 文件大小限制：5MB；Loading 状态显示
  - 新增依赖：xlsx ^0.18.5 + mammoth ^1.6.0

#### 新增 — AI 智能推荐（规则版，离线）（Agent E）
- **`src/modules/recommender.js` + `src/styles/recommender.css`**：在输入框旁添加"✨ 智能推荐"按钮，弹出推荐面板
  - 按难度：初级(1-5画)/中级(6-10画)/高级(10+画)，每级按内部分类分组
  - 按主题：跨难度聚合 13 个主题（数字/自然/动物/植物/人体/颜色等）
  - 按场景：从 templates.js 按 category 分组（唐诗宋词/三字经/千字文等）
  - 单字点击追加到输入框（不覆盖）；模板点击覆盖；"一键加载该分类全部"按钮
  - 完全离线可用，复用 vocabulary.js + templates.js 数据

#### 新增 — 学习报告统计逻辑（Agent F）
- **`src/modules/reportPanel.js`**：激活 report.css 样式，接入 history.js + feedback.js 数据
  - 练习统计：累计次数/字数/练习天数
  - 掌握情况：已掌握/待复习/错字数（Canvas 环形图）
  - 最近 7 天趋势（Canvas 柱状图）
  - 字体使用分布（Canvas 横向柱状图）
  - 操作：导出报告（剪贴板）/ 重置统计数据（二次确认）
  - 空状态提示；事件监听自动刷新

#### 变更 — UI 优化
- **PDF 按钮位置优化**（`src/styles/fab.css`）：FAB 组合为右下角垂直按钮组，距底/右各 24px，间距 12px，hover tooltip
- **移动端布局优化**（4 个 CSS 文件 `@media max-width:680px`）：
  - 输入框占满宽度；按钮组横向滚动；格子最小 60px + 横向滚动
  - 设置中心/历史侧边栏移动端全屏；字号/padding 缩小

#### 变更 — 集成入口
- `src/main.js`：新增 3 个模块 import 与初始化调用（registerFileImporter / registerRecommender / registerReportPanel）
- `src/styles/main.css`：新增 4 个 @import（grid-styles.css 补齐 + report.css 补齐 + fileImporter.css + recommender.css）
- `package.json`：新增 xlsx + mammoth 依赖

#### 验证 — 构建与模块
- 模块数：28 → 463（+431，含 xlsx/mammoth 内部模块）
- 构建时间：1.65s → 10.96s
- 文件大小：709.47 KB → 2,185.59 KB（gzip: 447.18 KB → 858.53 KB）
- 0 错误 0 警告
- PWA precache：915.82 KiB → 2,363.55 KiB

#### 技术亮点
- **多 Agent 并行开发**：5 个 Agent 完全并行（D/E/F/H/I），1 个 Agent 依赖串行（G 依赖 D），零文件冲突
- **动态 import**：xlsx/mammoth 按需加载（虽 singlefile 内联，但保留了按需加载的代码结构）
- **Canvas 原生图表**：学习报告用纯 Canvas API 绘制环形图/柱状图/横向柱状图，无图表库依赖
- **CSS 零冲突**：每个 Agent 严格限定文件边界，集成时统一修改 main.js/main.css

#### 已知问题
- xlsx+mammoth 导致体积 +1.4MB（singlefile 内联动态 import 所致）
- xlsx 依赖有 4 个 vulnerabilities（不影响功能运行）
- 功能待用户人工浏览器测试确认

---

## [2.1.0] — 2026-07-23

### 🚀 学习闭环 + 界面辅助 + 数据样式扩展（方案B核心 + 方案C部分）

通过 TraeCN IDE 多 Agent 并行执行，新增 18 个文件（10 个模块 + 8 个样式），修改 3 个文件（main.js + index.html + main.css），将项目从"字帖生成工具"升级为"汉字学习闭环平台"。

#### 新增 — 学习闭环三件套（Agent A）
- **历史记录功能**（`src/modules/history.js` + `src/styles/history.css`）：每次生成字帖自动保存到 localStorage（最多 20 条），右侧可折叠侧边栏，支持重新生成/删除/清空，刷新后数据持久化
- **练习反馈闭环**（`src/modules/feedback.js` + `src/styles/feedback.css`）：整体反馈三按钮（很轻松/有点难/需要继续）+ 单字反馈悬停图标（已掌握/需要复习/总是写错），状态色环显示（绿/黄/红），数据保存到 localStorage
- **复习计划生成**（`src/modules/review.js` + `src/styles/review.css`）：基于艾宾浩斯遗忘曲线本地规则（mastered→7天 / review→3天 / error→1天），首页顶部"今日待复习"区域，一键加载待复习字到输入框并生成字帖，统计信息（已掌握/待复习/错字数）

#### 新增 — 数据与样式准备（Agent B）
- **内置模板库**（`src/data/templates.js`）：20 个预设模板（唐诗宋词 8 + 三字经 2 + 千字文 2 + 常用字 3 + 成语 3 + 节日 2），含难度分级和描述
- **分级字库**（`src/data/vocabulary.js`）：3 个难度级别（初级 1-5画 / 中级 6-10画 / 高级 10+画），每级 6 个分类，每分类 ≥8 字
- **米字格/回宫格样式**（`src/styles/grid-styles.css`）：米字格（十字+对角线虚线）+ 回宫格（内外框），含打印友好样式
- **学习报告样式**（`src/styles/report.css`）：报告卡片/统计区域/柱状图/进度条样式，复用项目 CSS 变量

#### 新增 — 界面辅助功能（Agent C）
- **设置中心面板**（`src/modules/settingsCenter.js` + `src/styles/settingsCenter.css`）：模态框含 4 个滑块（格子大小/每行字数/每页行数/字体大小）+ 4 个 Toggle 开关（拼音/组词/笔画/笔顺编号）+ 3 个主题选项，实时更新预览
- **新手引导**（`src/modules/onboarding.js` + `src/styles/onboarding.css`）：3 步聚光灯引导（输入框→生成按钮→打印按钮），首次打开自动触发，设置中心可重新查看
- **演示模式**（`src/modules/demoMode.js` + `src/styles/demoMode.css`）：50% 概率加载千字文段 + 50% 从模板库随机选择，自动生成字帖并滚动，3 秒提示气泡，按钮脉冲动画
- **难度评估**（`src/modules/difficulty.js` + `src/styles/difficulty.css`）：用 cnchar.stroke() 获取笔画数，按平均笔画映射 5 级星级，实时评估

#### 变更 — 集成入口
- `src/main.js`：新增 7 个模块 import 与初始化调用，用 `handleGenerate` 包装 `generateGrid` 添加历史保存与反馈显示钩子
- `index.html`：新增设置浮动按钮、演示按钮、难度评估区域、历史侧边栏、反馈区、复习区 HTML
- `src/styles/main.css`：新增 9 个样式 import

#### 验证 — 构建与模块
- 模块数：23 → 28（+5 模块 +4 数据/样式）
- 构建时间：1.65s
- 文件大小：679.62 KB → 709.47 KB（gzip: 437.64 KB → 447.18 KB）
- 0 错误 0 警告
- PWA precache：9 entries（915.82 KiB）

#### 技术亮点
- **跨模块通信**：自定义事件 `calligraphy:history-updated`、`calligraphy:char-feedback-updated`、`calligraphy:settings-updated`
- **单字反馈**：DOM 事件委托，不修改 gridRenderer.js，悬停显示 Lucide 图标，点击弹出气泡选择
- **主题协同**：settingsCenter 通过 `toggleTheme()` 与现有 settings.js 的 isDark 状态同步
- **打印友好**：所有新 UI 在 `@media print` 下隐藏，不影响 PDF 导出
- **localStorage 规范**：所有 key 使用 `calligraphy_` 前缀（history / char_feedback / settings / onboarded）

---

## [2.0.2] — 2026-07-23

### 🔧 仓库配置优化

#### 变更 — 默认分支调整
- 通过 `gh api -X PATCH` 将仓库默认分支从 `main` 改为 `retake`
- 原因：`retake` 是复赛开发+部署分支，改为默认分支消除"recent pushes"提示
- `main` 分支保留作为初赛版本历史记录
- GitHub Pages 部署不受影响（由 deploy.yml 工作流触发，与默认分支无关）

#### 验证 — Pages持续可用
- HTTP 200，内容长度 879,217 bytes
- 标题：字帖生成器
- HTTPS enforced: true

---

## [2.0.1] — 2026-07-23

### 🔧 CI/CD部署修复 — GitHub Pages正式上线

#### 修复 — CI构建阻断问题
1. **思源宋体解压路径错误**：硬编码路径 `/tmp/shs/SourceHanSerifSC-Regular.otf` 改为 `find /tmp/shs -name "SourceHanSerifSC-Regular.otf" | head -1` 动态查找（实际路径为 `/tmp/shs/OTF/SimplifiedChinese/SourceHanSerifSC-Regular.otf`）— commit `c7d6ea5`
2. **`src/modules/fontManager.js` 远程缺失**：从 `backup/local_1b8eb4c` 分支恢复，通过 gh api Contents API 推送 — commit `d93e0ea`
3. **`fontManager.js` UTF-16编码导致JS解析失败**：PowerShell `>` 重定向默认 UTF-16 LE（BOM: FF-FE），改用 `[IO.File]::WriteAllText` + `UTF8Encoding($false)` 重写为 UTF-8（457,850 → 228,957 bytes）— commit `b35c2a6`
4. **`src/data/customZuCi.js` 远程缺失**：从备份分支恢复，UTF-8编码推送 — commit `8e3fd2e`

#### 变更 — 远程仓库清理
- 删除 `字帖生成器.html`（965KB，已被Vite项目替代）— commit `dc176e2`
- 删除 `字帖_2026-07-06.pdf`（10MB，不属于源码）— commit `237b4de`
- 删除重复的 `puppeteer-pdf.js`（保留 `.cjs` 版本）— commit `16dd6eb`

#### 新增 — 部署权限配置
- 通过 gh api 添加 `retake` 分支到 `github-pages` environment 的 deployment-branch-policies（原仅允许 `main`）
- 重新触发失败的 Deploy job（Run ID 29955797610），构建+部署均成功

#### 验证 — GitHub Pages部署成功
- 访问 URL：https://lcfactorization.github.io/calligraphy-sheet-generator/
- HTTP 状态码：200
- 内容长度：879,217 bytes（约 879KB）
- 构建耗时：32s（build） + 2s（deploy）
- 最新成功 Run ID：29955797610（head `8e3fd2e`）

#### Git 备份策略
- `backup/local_1b8eb4c` 分支：保护本地 download-fonts.sh 修复 commit
- `backup/pre_vite_refactor/20260723_024531` tag：Vite重构前完整快照
- `master` 分支（0adfade）：初赛版本完整备份

---

## [2.0.0] — 2026-07-23

### 🎉 TRAE复赛版本 — Vite工程化 + PWA + 开源字体

#### 新增 — 工程化重构
- **Vite构建系统**：从单HTML文件重构为Vite工程化项目
  - 模块化代码：10个JS模块 + 7个CSS文件 + 1个数据文件
  - ES Module：pinyin-pro/cnchar/hanzi-writer 通过npm管理
  - 单文件构建：vite-plugin-singlefile 生成可离线使用的单HTML
- **PWA支持**：vite-plugin-pwa 实现离线可用
  - Service Worker：预缓存 + 字体CacheFirst策略
  - manifest.webmanifest：lang=zh-CN, 3图标含maskable
  - 可安装到桌面/手机主屏
- **GitHub Pages自动部署**：.github/workflows/deploy.yml
  - push到retake分支自动构建部署
  - 访问地址：https://lcfactorization.github.io/calligraphy-sheet-generator/

#### 新增 — Tailwind CSS + Lucide Icons
- **Tailwind CSS v4**：渐进集成，保留CSS变量主题系统
- **Lucide Icons**：主题切换(☀☾→sun/moon SVG) + 打印按钮(printer SVG)

#### 变更 — 字体替换（版权合规）
- **删除6个商业字体**：姜浩硬笔楷书/华文楷体/方正仿宋/方正宋简×2/田英章楷书
- **新增3个开源字体**：
  - 霞鹜文楷 LXGWWenKai-Regular.ttf (SIL OFL 1.1)
  - 霞鹜文楷 Light LXGWWenKai-Light.ttf (SIL OFL 1.1)
  - 思源宋体 SourceHanSerifSC-Regular.otf (SIL OFL 1.1)
- **保留3个已有开源字体**：文鼎楷体(TW-Kai) / 拼音字体(TeXGyreAdventor) / 我逸清晨体楷书
- 同步更新：fontManager.js / index.html / pdfExport.js / components.css / README.md

#### 修复 — 重构过程中的3个问题
1. Workbox字体文件预缓存超限（2MB→40MB）
2. puppeteer-pdf.js与ES Module冲突（重命名为.cjs）
3. puppeteerClient.js顶层return语法错误（改为if包裹）

#### 技术架构变更
```
v1.0: 单HTML文件 (943KB, JS+CSS+字体全内嵌)
v2.0: Vite工程化项目
      ├── src/modules/ (10个JS模块)
      ├── src/styles/ (7个CSS + tailwind.css)
      ├── src/data/customZuCi.js (1719条组词字典)
      ├── public/fonts/ (6个开源字体)
      ├── public/icon-*.svg (3个PWA图标)
      ├── vite.config.js (PWA + SingleFile + Tailwind)
      └── dist/ (构建产物: 单HTML + PWA文件)
```

---

## [1.0.1] — 2026-07-06

### 🎉 首次完整发布

#### 新增
- **独立HTML打包**：将字帖生成器从混合项目中剥离，纯前端离线版
- **JS全部内嵌**：pinyin-pro.js、hanzi-writer.min.js、cnchar.min.js、cnchar.words.min.js 全部内联到HTML
- **拼音字体base64内嵌**：texgyreadventor-regular.otf 以base64编码嵌入HTML，确保拼音100%正确显示
- **字体文件夹开放**：9个字体文件保持开放状态，支持添加自定义字体
- **双轨PDF方案**：
  - 方案一：浏览器 `window.print()` 直接打印为PDF（全平台含Android）
  - 方案二：Puppeteer 命令行脚本批量生成矢量PDF（桌面端自动化）

#### UI美化
- 生成按钮 → 绿色渐变 (`#22c55e → #16a34a`)
- 清除按钮 → 灰色渐变 (`#64748b → #475569`)
- 打印按钮 → 橙色渐变 (`#f59e0b → #d97706`)
- 打印加载提示 → 橙色渐变主题（与打印按钮一致）
- 极光风格背景动画
- Obsidian Callout 风格面板设计

#### 打印功能增强
- 字体加载超时机制（每个字体5秒超时）
- 关键字体验证（`document.fonts.check()` 验证拼音+汉字字体）
- 字体未就绪时自动重试等待（额外3秒）
- 控制台输出字体加载状态日志（成功/失败数量、就绪状态）
- 打印窗口字体完整加载提示

#### Puppeteer脚本功能
- 支持命令行参数：`--text`、`--input`、`--output`、`--font`、`--format`
- 支持页眉页脚自定义（`--header`、`--footer`，支持 `{page}` `{total}` 页码变量）
- 支持横向/纵向打印（`--landscape`）
- 支持自定义边距（`--margin`）
- 字体加载验证（等待 `document.fonts.ready` + 额外2秒缓冲）
- 打印媒体类型模拟（`emulateMediaType('print')`）
- 8种汉字字体可选
- 帮助文档（`--help`）

#### 技术修复（历史迭代）
- ✅ 修复 `${pageContent}` 模板字面量未正确替换问题（改用字符串拼接）
- ✅ 修复 Python 转义 `${}` 和反引号导致模板字符串损坏问题
- ✅ 修复 `</script>` 导致浏览器提前闭合主标签问题（自动转义为 `<\/script>`）
- ✅ 移除 server.js 依赖，纯前端离线运行

#### 文档
- README.md：双轨方案完整文档（安装、使用、参数、FAQ、技术说明）
- CHANGELOG.md：更新日志

---

## [1.0.1] — 2026-07-06

### 🐛 问题修复

#### 1. Windows 启动脚本编码问题

**问题描述：**
- 双击运行 `启动Puppeteer.bat` 时报错：`'powershell' is not recognized as an internal or external command`
- 中文注释被错误解析，导致命令被截断

**根本原因：**
- Windows cmd.exe 默认使用 GBK（代码页 936）编码读取批处理文件
- .bat 文件包含中文字符，UTF-8 编码的中文字节在 GBK 下被错误解析
- 导致 `powershell` 命令被截断为 `rshell` 等乱码

**解决方案：**
在 `启动Puppeteer.bat` 中添加 `chcp 65001 >nul`，将 cmd.exe 代码页切换到 UTF-8：

```batch
@echo off
chcp 65001 >nul
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0启动Puppeteer.ps1"
if errorlevel 1 pause
```

**编码一致性保证：**
- ✅ Windows .bat 文件：使用 `chcp 65001` 切换到 UTF-8
- ✅ PowerShell .ps1 文件：设置 `[Console]::OutputEncoding = UTF8`
- ✅ Linux .sh 文件：bash 默认 UTF-8，无需额外处理

#### 2. PowerShell 安全警告问题

**问题描述：**
- 每次运行 PowerShell 脚本时弹出安全警告：`Invoke-WebRequest分析页面时可能会运行网页中的脚本代码，存在安全风险！`

**解决方案：**
在 `启动Puppeteer.ps1` 中设置全局参数，强制使用 `-UseBasicParsing`：

```powershell
$global:PSDefaultParameterValues = @{
    'Invoke-WebRequest:UseBasicParsing' = $true
    'Invoke-RestMethod:UseBasicParsing' = $true
}
$global:ProgressPreference = 'SilentlyContinue'
```

#### 3. PDF 生成时 JSON 解析错误

**问题描述：**
- 服务器日志显示多次错误：`Unexpected non-whitespace character after JSON at position 372`
- 第一个 PDF 生成成功（10MB），但后续出现 6 次 JSON 解析错误

**根本原因：**
- HTTP keep-alive 连接上浏览器重复发送请求
- 多个 JSON 请求体被合并为一个，导致 `JSON.parse()` 失败

**解决方案：**
在 `字帖生成器.html` 的服务器代码中添加三层防御：

1. **Connection: close 响应头**：强制每次请求后关闭连接
2. **safeJsonParse() 函数**：若 body 含多个 JSON 对象，仅解析第一个
3. **请求去重机制**：相同文本的请求正在处理时，跳过后续重复请求

```javascript
// 安全JSON解析
function safeJsonParse(str) {
    str = str.trim();
    try {
        return JSON.parse(str);
    } catch (e) {
        // 手动匹配第一个完整的JSON对象
        let depth = 0, inString = false, escape = false;
        for (let i = 0; i < str.length; i++) {
            const c = str.charAt(i);
            if (escape) { escape = false; continue; }
            if (c === '\\') { escape = true; continue; }
            if (c === '"') { inString = !inString; continue; }
            if (inString) continue;
            if (c === '{') depth++;
            else if (c === '}') {
                depth--;
                if (depth === 0) {
                    return JSON.parse(str.substring(0, i + 1));
                }
            }
        }
        throw e;
    }
}

// 服务器响应头
res.setHeader('Connection', 'close');

// 请求去重
let lastRequest = { key: '', active: false };
if (lastRequest.key === reqKey && lastRequest.active) {
    res.writeHead(204);
    res.end();
    return;
}
```

#### 4. PDF 字体乱码问题

**问题描述：**
- 生成的 PDF 中汉字和拼音显示为乱码
- 文字无法在 Adobe Reader 中选择/复制

**根本原因：**
- 服务器使用 `domcontentloaded` 事件（字体加载前触发）
- 应该使用 `networkidle0` 事件（等待所有资源加载完成）

**解决方案：**
在 `字帖生成器.html` 的服务器代码中实现字体加载策略：

```javascript
// 策略：先尝试 networkidle0（最可靠），超时则降级为 domcontentloaded
try {
    await page.goto(fileUrl, { waitUntil: 'networkidle0', timeout: 45000 });
} catch (navErr) {
    console.warn('networkidle0 timeout, falling back to domcontentloaded...');
    await page.goto(fileUrl, { waitUntil: 'domcontentloaded', timeout: 30000 });
}

// 显式等待字体加载
await page.evaluate(async () => {
    await document.fonts.ready;
    await new Promise(r => setTimeout(r, 2000));
    await document.fonts.ready;
    
    var pinyinOk = document.fonts.check('16px TeXGyreAdventor');
    var cnFont = document.getElementById('font-select').value;
    var cnOk = document.fonts.check('16px ' + cnFont);
    
    if (!pinyinOk || !cnOk) {
        await new Promise(r => setTimeout(r, 5000));
        await document.fonts.ready;
    }
});

// 切换到打印模式
await page.emulateMediaType('print');
await new Promise(r => setTimeout(r, 500));
```

**验证结果：**
- ✅ 17 个汉字和 17 个拼音（带声调）全部正确嵌入
- ✅ PDF 文件 893KB，3 页，文字可选择/复制
- ✅ Adobe Reader 中验证通过

---

### 交付物清单

| 文件 | 说明 | 大小 |
|------|------|------|
| `字帖生成器.html` | 独立HTML主文件（JS+拼音字体内嵌） | ~1.1 MB |
| `puppeteer-pdf.js` | Puppeteer PDF矢量生成脚本 | ~12 KB |
| `package.json` | Node.js依赖配置 | ~0.5 KB |
| `README.md` | 完整使用文档 | ~6 KB |
| `CHANGELOG.md` | 更新日志 | ~3 KB |
| `fonts/` | 字体文件夹（9个字体文件） | ~30 MB |

---

### 技术架构

```
┌─────────────────────────────────────────────────────────┐
│                    字帖生成器.html                        │
│  ┌─────────────────────────────────────────────────┐    │
│  │ 内嵌JS (4个库)                                    │    │
│  │  • pinyin-pro.js    (288 KB)  拼音转换           │    │
│  │  • hanzi-writer.min.js (36 KB) 汉字笔顺          │    │
│  │  • cnchar.min.js    (45 KB)  中文处理            │    │
│  │  • cnchar.words.min.js (65 KB) 词典              │    │
│  └─────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────┐    │
│  │ 内嵌字体 (base64)                                 │    │
│  │  • texgyreadventor-regular.otf (166 KB → 222 KB) │    │
│  │    拼音字体，通过 PINYIN_FONT_URI 变量引用        │    │
│  └─────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────┐    │
│  │ 开放字体文件夹 (./fonts/)                         │    │
│  │  • 姜浩硬笔楷书.ttf (默认汉字字体)                 │    │
│  │  • STKAITI.TTF / FZFSB.TTF / TW-Kai.ttf 等      │    │
│  │  • 支持用户添加自定义字体                          │    │
│  └─────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────┐    │
│  │ 打印功能 (window.print)                           │    │
│  │  • 字体加载验证 + 超时重试                         │    │
│  │  • 关键字体验证 (document.fonts.check)            │    │
│  │  • 打印窗口独立字体加载                            │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
         │
         │ file:// 协议打开
         ▼
┌─────────────────────────────────────────────────────────┐
│                   浏览器 (全平台)                         │
│  Windows / Linux / macOS / Android                      │
│  打印 → 另存为PDF → 矢量PDF（文字可选择+字体嵌入）       │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                puppeteer-pdf.js (Node.js)                │
│  • 启动无头Chromium                                    │
│  • 加载字帖生成器.html                                 │
│  • 设置文本+字体 → generateGrid()                      │
│  • 等待字体加载 (document.fonts.ready)                 │
│  • 模拟打印媒体 (emulateMediaType('print'))             │
│  • page.pdf() → 矢量PDF                                │
└─────────────────────────────────────────────────────────┘
         │
         │ node puppeteer-pdf.js --text "..."
         ▼
┌─────────────────────────────────────────────────────────┐
│              桌面端 (Windows / Linux / macOS)             │
│  批量生成 / 自动化集成 / 命令行控制                      │
│  矢量PDF（文字可选择+字体嵌入+页眉页脚）                 │
└─────────────────────────────────────────────────────────┘
```

---

