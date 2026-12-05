# 增长方案 — LinkedIn Answer Today（2026 Q4 → 2027 Q1）

> 基于 2026-12-05 实测审计制定的 90 天执行计划。目标：**SEO 自然流量最大化**（AdSense 变现为主）。
> 与 `docs/seo-operations.md`（8 月版运营手册）的关系：手册继续作为「收录/外链操作细则」，本文档是带优先级和验收标准的作战计划，并修正了手册中已过时的现状判断。

---

## 0. 现状审计（2026-12-05 实测）

### 资产盘点（做对了的）

| 资产 | 状态 |
| --- | --- |
| 内容规模 | 7 款 LinkedIn 游戏 × 每日答案，sitemap 1564 个 URL；~950 期 Pinpoint 档案 |
| 技术 SEO | JSON-LD（Game/FAQ/Breadcrumb/WebSite/Organization）、canonical、OG 图、sitemap（历史页 `changefreq: never`）、RSS/JSON Feed |
| AI 搜索准备 | `llms.txt` + robots.txt 显式放行 GPTBot/PerplexityBot/ClaudeBot 等 11 个 AI 爬虫 |
| 收录推送 | IndexNow 每日自动推送（Bing/Yandex/Naver 即时抓取） |
| 自动化 | GitHub Actions 每 2 小时轮询 7 款游戏 + 新鲜度哨兵 + 告警 issue 自动开/关 |
| 变现与留存 | GA4 + AdSense（ads.txt 已挂）+ Resend 每日摘要邮件 + Google 登录 + Stripe 订阅 + AI Chat 配额 |
| 第二垂直 | Fortnite 每周金皮追踪页（12-01 起断更，见下） |

### 关键问题（按严重度）

1. **GSC / Bing Webmaster 均未接入**（线上无 `google-site-verification` / `msvalidate` meta）。8 月手册列为「第一优先级、1 天内完成」，4 个月未落地。后果：sitemap 从未提交、收录全凭爬虫偶遇、零搜索词数据。**这是 <100 UV/日的直接原因。**
2. **内容差异化塌陷：AI 解析管线静默失效**。`DASHSCOPE_API_KEY` 已 403（本地实测），所有游戏降级为模板废话（"Cruise relates to the answer..."，仅 Pinpoint 就有 236 条）。更糟的是 **workflow 显示 success**——降级不报警，无人发现。答案本身同质化（人人都能抓），解析质量是唯一壁垒，现在壁垒没了。
3. **数据管线脆弱**：Pinpoint 12-04 起因源站改版断更 2 天（已修，PR #47）；Fortnite 12-01 起断更（issue #44，未修），页面 meta description 至今停留在 "Nov 22 – Nov 29"。每款游戏单一第三方源，无备源。
4. **更新时延**：GitHub Actions 调度器延迟 8-10 小时（workflow 注释自述），当日答案常常要等到北京时间深夜才上线。「answer today」类查询里，速度就是排名和点击。
5. **多语言不可收录**：zh/ja 内容仅客户端切换，`/zh` 404、无 hreflang，三语博客等于只有英文版存在。
6. **无外链、无社媒**：8 月手册的外链清单一项未勾。config 里连 X/Bluesky 账号都没配。
7. **首页 title 弱**："LinkedIn Answer Today - Daily Game Solutions" 没有覆盖头部词（linkedin games answers today）也没有日期新鲜度信号。

### 竞争格局判断

- 头部词（"linkedin games answers today"）被 fandomwire 等日更文章站和我们的**数据源本身**（pinpointanswer.today / linkedinpinpointanswer.today）占据。
- 我们的结构性劣势：抓源站 → 永远比源站慢。**不要和源站拼单游戏速度**。
- 我们的结构性优势：① 7 款游戏一站式（源站各管一摊）② ~950 期历史档案 ③ 逐线索解析（修好 AI 后）④ Newsletter/推送留存。打法：**拼广度、拼深度、拼留存、拼 AI 搜索引用**。

---

## 1. 目标与北极星（90 天）

| 指标 | 现状 | 30 天 | 90 天 |
| --- | --- | --- | --- |
| 自然搜索 UV/日 | <100 | 500 | 3,000 |
| Google 收录页数 | 未知（≈0） | ≥300 | ≥1,200 |
| "linkedin <game> answer" 前 3 页词数 | ~0 | 3 个游戏 | 7 个游戏全覆盖 |
| AI 搜索引用/导流（GA referral: chatgpt/perplexity/bing copilot） | 0 | 可测量 | ≥50 UV/日 |
| Newsletter 订阅 | 未知 | 200 | 1,000 |
| 当日答案上线时延（源站发布 → 本站更新） | 2-10h | <1h | <30min |
| 数据管线可用率（7 游戏 × 每日） | ~85% | ≥98% | ≥99% + 备源 |

每周固定看板：GSC（展示/点击/收录数）、GA4（渠道/落地页）、管线成功率、模板 hint 占比、订阅数。

---

## 2. P0 — 本周：恢复健康 + 装上仪表盘

> 原则：先止血，再踩油门。没有 GSC 的一切优化都是盲打。

- [ ] **接入 GSC**（半天，手册 §1.1 有完整步骤）：Cloudflare Pages 加 `NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION` → 重新部署 → 验证 → 提交 sitemap → 对首页、`/today`、7 个游戏页手动请求编入索引。
- [ ] **接入 Bing Webmaster**（1 小时）：从 GSC 一键导入；确认 IndexNow 每日推送记录正常。
- [ ] **修复 DASHSCOPE key（403）**：换 key 或换供应商（脚本里 api_base/model 均为变量，可切任何 OpenAI 兼容端点）。修好后跑 `--repair` 把最近 60 天模板 hint 重新生成（流量集中在近期日期页）。
- [ ] **给 AI 降级加报警**：`update-answer-reusable.yml` 中当 `needs_dashscope: true` 且生成结果命中模板特征串（"relates to the answer"）时，开 `ai-degraded` 标签 issue（复用现有告警机制）。杜绝再次静默失效。
- [ ] **修 Fortnite 管线**（issue #44）：修复 or 明确放弃（摘除导航/footer 入口 + 页面 410）。半死不活最伤信任。
- [ ] **GA4 基线快照**：记录当前周 UV、Top 落地页、渠道构成，作为 30/60/90 天对照基线。
- [ ] **新鲜度哨兵升级**：`scripts/check_freshness.py` 增加两项检查——① 页面 meta description 中的日期与当日一致（防 Fortnite 式过期）② clueHint 模板占比 >30% 报警。

**验收**：GSC 显示 sitemap 已提交且收录数开始爬升；连续 3 天 7/7 游戏更新成功且 hint 为 AI 生成；GA4 基线记录在案。

---

## 3. P1 — 第 1-4 周：收录冲刺 + 内容差异化

### 3.1 速度工程（「answer today」的命门）

- [ ] 抓取调度迁到 **Cloudflare Cron Triggers（Workers）** 或至少把 GH cron 加密到每 30 分钟一轮（脚本幂等，成本为零）；目标：源站发布（05:00 UTC）后 30 分钟内上线。
- [ ] 答案页与 `/today` 显示 **"Updated X min ago" 新鲜度徽章** + JSON-LD `dateModified`——既是用户信任信号，也是 Google 新鲜度信号。
- [ ] 更新成功 → 立即 IndexNow 推送（已有）+ **GSC Indexing API 推送当日 URL**（手册二期项提前做；对日更内容站收益明确）。

### 3.2 头部词承接页（抢 "all linkedin games answers today"）

- [ ] 新增 **`/today` 的完整答案版**：当前 `/today` 只有卡片链接；把 7 款游戏的答案**直接展开在页面上**（含解析），title 改为动态日期格式：`All LinkedIn Game Answers for December 5, 2026 (Updated 13:05 UTC)`。这一页对标 fandomwire 的日更文章，是我们唯一能吃头部词的 URL。
- [ ] 首页 title/description 重写：覆盖 "LinkedIn Games Answers" 主词 + 当日日期。
- [ ] 每日生成 **`/daily/2026-12-05` 静态快照页**（可选，若 /today 动态化在纯静态架构下不便，则用日期 URL 承接"昨天的 all answers"长尾）。

### 3.3 内容深度（把 AI 解析变成壁垒）

- [ ] 新条目全部真 AI 解析（P0 修 key 后自动达成）；模板要求：逐线索一句人话 + 一句"为什么容易想歪"（参考源站 #948 的解说风格，但更简洁）。
- [ ] 回填最近 60 天 hint（`--repair` 模式扩展：对模板条目重新生成）。
- [ ] 每游戏 how-to-play 页升级为 1500+ 词完整攻略（现有博客 11 篇内容并入/互链），target "how to play linkedin <game>" 词族。
- [ ] E-E-A-T 信号：about 页写清真人与更新流程（"我们如何核对每个答案"）、答案页加作者/更新时间。

### 3.4 程序化 SEO 扩面

- [ ] **月度档案页**：`/games/pinpoint/2026-12`（该月全部答案列表 + 月度统计），吃 "pinpoint answers december 2026" 长尾；sitemap 同步。
- [ ] 日期页 prev/next 内链 + "同期其他游戏" 交叉链接（提高收录爬取深度与页面停留）。
- [ ] 修复 sitemap 中重复 URL（审计发现 `games/pinpoint/2026-04-14` 等出现两次）。

**验收（30 天）**：GSC 收录 ≥300；`/today` 完整答案版上线且 IndexNow/GSC 推送自动化；当日答案时延 <1h；模板 hint 占比 <10%。

---

## 4. P2 — 第 4-8 周：站外渠道（外链 + 社媒 + AI 搜索）

### 4.1 社交自动化（零边际成本，数据已在 git 里）

- [ ] **每日答案自动发 X + Bluesky**：新增 GH Action，在答案 commit 后用文案模板（手册 §4.2）自动发帖，附 `/today` 链接。注册官方账号，bio 挂站点。
- [ ] **LinkedIn 本阵地**（受众就在 LinkedIn 上，最被低估的渠道）：官方账号每日发 7 游戏答案帖 + 开通 LinkedIn Newsletter（每周「LinkedIn Games 周报」：数据花絮 + 攻略）。LinkedIn 对站内 native 内容有分发加成。
- [ ] Reddit/Quora 按手册 §2.3 执行：r/puzzles、r/wordgames 求助帖下**先给答案和思路再带链接**，每周 ≤3 次，避免被 ban。

### 4.2 外链冲刺（手册 §2.2 清单落地）

- [ ] 目录站：AlternativeTo、Toolify、Uneed、Peerlist（各 10 分钟，用手册 §4.3 统一介绍）。
- [ ] Product Hunt 发布（手册 §4.1 文案已备好）。
- [ ] Show HN：以「开源的 LinkedIn 游戏答案数据管道」角度发（技术叙事，非答案站叙事）；可顺手把 `data/update/` 抽成公开仓库 = 永久外链 + 开发者曝光。
- [ ] 数据报告换链接：基于 ~950 期档案发布《LinkedIn Games 数据观察》（如：Pinpoint 答案类别分布、最难的 Queens 关卡、哪天的题全网最多人搜），提交给 puzzle newsletter / 游戏媒体。

### 4.3 AI 搜索优化（新流量红利，竞品尚未系统性做）

- [ ] 已有 llms.txt + AI 爬虫放行（领先）；补充：每游戏页加 **Q&A 结构块**（"What is today's Pinpoint answer?" → 直接答案 + 日期），便于 LLM 抽取引用。
- [ ] 在 GSC/GA4 建立 AI referral 监控（chatgpt.com、perplexity.ai、copilot 来源），确认 ChatGPT（走 Bing 索引）能检索到我们 → Bing 收录优先级 = AI 流量优先级。
- [ ] 保持答案文本在 HTML 中**无需 JS 即可见**（当前"Click to reveal"交互不能挡住爬虫看到答案文本——审计确认日期页答案已在 SSR HTML 中，保持住）。

**验收（60 天）**：≥15 条有效外链（GSC/Bing 可见）；社媒账号日更自动化跑通；AI referral 从 0 变为可测量。

---

## 5. P3 — 第 8-12 周：扩张与护城河

- [ ] **新游戏首发热**：LinkedIn 仍在高频上新（Mini Sudoku 即近期新增）。建立监控（LinkedIn 官方 blog / 游戏 hub 页 diff），新游戏上线 24h 内开出答案页 = 每次白捡一轮 "linkedin new game answer" 流量窗口。
- [ ] **工具页**（可被链接的资产）：Queens 求解器、Mini Sudoku 解题器、Tango 提示器——"queens solver" 有独立搜索需求，且工具天然吸引外链。
- [ ] **多语言真实 URL**：`[locale]` 路由 + hreflang（手册二期项）。zh 吃「linkedin 小游戏答案」、ja 吃「linkedin ゲーム 答え」；三语博客变为可收录页面。工作量约 1 周，建议英文主站收录稳定后启动。
- [ ] **Web Push / 每日提醒**：答案发布后浏览器推送（复用现有 newsletter 基础设施评估 OneSignal 或自建 VAPID）；「明早直接看到答案」是最强回访钩子。谨慎频控，仅 1 推/日。
- [ ] **Fortnite 垂直复盘**：修好后观察 4 周，若 UV 占比 <5% 且拉低品牌相关性，剥离到独立域名或下线。
- [ ] **备源建设**：每游戏至少 1 个备用数据源（或自建：从 LinkedIn 游戏 API 直读），摆脱单点依赖——本次 Pinpoint 断更 2 天就是学费。

---

## 6. 每周运营节奏（固化）

| 频率 | 动作 |
| --- | --- |
| 每日 | 扫一眼告警 issue（data-alert / ai-degraded）；确认 7 游戏更新 |
| 每周一 | 看板 15 分钟：GSC 收录/展示/点击、GA4 UV、管线成功率、订阅数；记录到本文件末尾附表 |
| 每周 | 1 篇博客或 1 条外链落地（手册 §2/§3 清单）；社媒自动帖抽查质量 |
| 每月 | GSC 筛「有展示低点击」词 → 改 title/description；外链盘点；对照北极星指标调整下月优先级 |

---

## 7. 风险与红线

1. **抓取内容合规**：答案是事实性数据（不受版权保护），但**解析文本必须由我们自己的 AI 生成**，禁止照搬源站解说原文——目前管线即如此设计，保持。
2. **商标**：站名含 "LinkedIn" 属指示性使用（nominative use），竞品同样操作，风险低；但页面需有免责声明"非 LinkedIn 官方"（about/footer 补一句）。
3. **薄内容算法风险**：950+ 日期页若长期是模板废话，可能触发 Google helpful content 降权——这正是 P0 修 AI 管线的另一层原因。历史冷数据（>60 天）可考虑 `noindex` 瘦身，集中权重给近期页（30 天数据验证后再决定）。
4. **社交推广**：先给价值再带链接，宁慢勿封（手册 §6）。
5. **源站依赖**：见 P3 备源建设；短期内至少保证断更 <24h 能被哨兵发现并人工介入。

---

## 附：本次审计已顺手完成的事项

- ✅ Pinpoint 源站新版式解析修复 + #948/#949 回填（PR #47，含手写高质量解析 2 条）
- ✅ 确认 DASHSCOPE 403、Fortnite 断更、GSC 未接入、模板 hint 236 条等事实（上文 P0 清单）
