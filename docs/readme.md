---
description: Claude 会话备忘：项目理解、多版本架构、web-app 当前进度与待办（每次会话开始读取，任务完成后更新）
created: 2026-10-28
last_modified: 2026-12-01
---

# Claude 会话备忘（project memo）

> **给下次会话的 Claude**：这是你的项目备忘录。会话开始时先读本文件，快速恢复上下文；每次完成用户任务后必须更新「当前进度」和「待办」两节，保持本文件不过期。不要重新从零探索项目——本文件 + CLAUDE.md + docs/coding-standards.md 已覆盖全部关键信息。

## 一、项目是什么

**刷题计时器**：本地学习刷题辅助工具（repo 名 pomodoro-quiz-timer 只是历史命名，实际不是番茄钟，核心是**给做题计时**）。定位「计时 · 统计 · 留痕」，数据存本地 MySQL。

核心功能模块（主版本已全部实现，web-app 版待迁移开发）：
- 计时模式：单题/整组计时、悬浮学习计时（60s 增量上报 + sendBeacon 补尾）
- 练习：题库练习（单选/多选/判断，顺序/随机/错题重练）、速算练习（百化分/分数比较/估算值/平方数，选择+填空）
- 数据：历史记录、错题收藏、学习统计（日/周/月）、分类管理（两级）
- 备忘/系统：日历备忘、设置（JSON 导出/导入）

> ⚠️ 更正（2026-10-28）：此前备忘录中的「宠物模块」系误读 CLAUDE.md 修改记录格式示例（「如『宠物模块』」）脑补而来，**本项目不存在该模块，也无此规划**，已删除。

## 二、多版本架构与分支（单分支模型，2026-10-28 起）

| 版本 | 目录 | 分支 | 技术栈 | 状态 |
|------|------|------|--------|------|
| 主版本 | 仓库根目录 | `main` | 原生 HTML/CSS/JS + Express + MySQL | ✅ 完整，维护中 |
| web-app 版 | `web-app/` | `main` | Vue 3 + TS + Pinia + Router + Element Plus + Express | ✅ 前后端完整，与主版本同步维护 |
| 小程序版 | `uni-app/` | `main` | uni-app（Vue 3 + TS + Vite）→ 微信小程序 | 🚧 UI 全量改版已完成（2026-11-08），待微信开发者工具/真机验收 |
| app 版 | `app/`（未创建） | `main`（未来） | 预留 Rust/Tauri | 未开始 |

- **单分支管理**：历史上的 `version-vue+node` 分支已于 2026-10-28 并入 main 并删除；所有版本统一在 `main` 维护
- **跨版本禁止混提**：一次提交只属于一个版本（web-app 与主版本改动分开提交）
- **禁止私自 commit/push/merge/rebase**：只有用户明确说「提交」才可执行
- **当前会话所在分支**：`main`

## 三、web-app 目录结构（方案A：前后端独立文件夹）

```
web-app/
├── README.md          结构说明与启动方式（已写）
├── frontend/          Vite + Vue 3.5 + TS + Pinia + vue-router + Element Plus（端口 8889）
│   └── src/
│       ├── api/               统一 fetch 封装 + 8 个 typed 模块（泛型、无 any、中文 console.error）
│       ├── router/index.ts    懒加载路由 + 页面标题
│       ├── types/             auto-imports.d.ts / components.d.ts（插件自动生成）
│       ├── composables/       useTimer.ts（计时核心）/ useDraggable.ts（悬浮球拖拽）
│       ├── stores/            4 个 Pinia：categories / favorites / history / study
│       ├── components/        16 个通用与业务组件（Setup/Manage/Records/StudyFloat/CatSelect 等）
│       ├── views/             10 个页面：Timer / Practice / Mental / Materials / History / Favorites / Stats / Categories / Calendar / Settings
│       └── utils/             时间与格式化工具（format.ts 等）
└── backend/           Express + MySQL（移植自主版本 server/，端口 8888）
    ├── index.js       已移除静态托管（纯 API，404 返回 JSON）
    ├── routes/        12 个路由：auth / categories / data / favorites / history / materials / memos / mental / practice / stats / study / timer
    ├── schema.sql     建表脚本（含 users 表与幂等迁移段）
    ├── .env           本机数据库配置（gitignore，不提交）
    └── package.json   npm run dev / start / init-db / backup / restore / migrate / test:acceptance
```

> 仓库根另有 `database/` 一键数据库初始化工具箱（`init-all.js` + `seed-data.sql.gz` + `README.md`，双版本共用，跨电脑加载数据库用，见进度第 39 条）。

## 四、当前进度（截至 2026-12-01，最新提交 e2f1a08a）

**已完成**：
1. ✅ 分支切到 `version-vue+node`，web-app 前后端分离骨架（方案A）搭建完毕
2. ✅ 后端移植主版本 server/，接通 MySQL（root@localhost:3306，库 `pomodoro-quiz-timer`，与主版本共用，14 张表已存在），`/api/health` 返回 ok:true
3. ✅ Element Plus 集成（方案A）：element-plus + icons + unplugin-auto-import + unplugin-vue-components 按需导入，el-* 组件免 import 直接用；构建与 dev 均验证通过
4. ✅ `web-app/README.md`、本备忘文件、CLAUDE.md 自动读取/更新约定
5. ✅ 权限弹窗根因修复：会话项目根是 `web-app/`（非仓库根），已新建 `web-app/.claude/settings.json` 全放开配置（ask 保留 git/rm 六类弹窗），并清空 settings.local.json 冗余窄规则——**需新开会话生效**
6. ✅ **后端功能完成（2026-10-28，方案B）**：14 表 × 57 接口盘点查漏，补 13 个接口（practice 单库详情/题目批量导入删除/会话删除/历史筛选；mental 会话删除/历史筛选；study-daily 区间查询/按日删除），契约升级（CORS 白名单制 .env 可配 CORS_ORIGINS、题型枚举校验、memos 参数校验、totalMs 转 number）
7. ✅ **全量验收通过**：`scripts/acceptance.js`（npm run test:acceptance）91 通过/0 失败/4 跳过（跳过为清空全部类破坏性接口）；揪出并修复 practice `GET /history/:id` SQL 漏 WHERE session_id 上游缺陷（**main 分支同款缺陷未修，需在 main 单独处理**）
8. ✅ **Vue 前端全量转化完成（2026-10-28，方案B Element Plus 重构版，public/ 零触碰）**：
   - 架构：`src/{api(8个typed模块), types, utils, stores(4), composables/useTimer, components(8), views(9), router}`，全部业务逻辑对照主版本 `public/js/modules/` 同口径转化
   - 里程碑①：App 外壳（el-menu+徽标）+ 计时模式（空格/Y/N/P 键盘、单题对错弹窗、整组错题标记面板、自动归档）+ 悬浮学习计时（60s上报+beacon+单实例锁）+ 历史/收藏/统计
   - 里程碑②：题库练习（三级选题、做题即判+解析、结算回看、题库管理分页、记录明细）+ 速算（4题型、填空 fillDir 方向、无限流 more/结束、管理端软删恢复、技巧手册三表）
   - 里程碑③：日历备忘（日/选月/选年三级视图、类型标签、4字标题）+ 分类管理（prompt/confirm → El 弹窗）+ 设置（JSON 导出含 showSaveFilePicker/导入合并/数据库信息/关于）
   - 验证：`npm run build`（vue-tsc+vite）全绿；dev 5173 页面 + /api 代理连通 3000 后端冒烟通过；`git status` 确认 public/ server/ 零改动
9. ✅ **Vue 版界面对齐原版（2026-10-28 16:28）**：配 el-config-provider zhCn 修 el-select 英文"Select" bug；计时页拆卡片+info-bar 两行+停止红/清空灰按钮；练习/速算 tab 改胶囊按钮组+卡片 3/4 列；统计卡片 2×3+tabs 居中；日历改上下布局；分类/设置按钮样式对齐原版；悬浮球绿色保留；build 全绿；已入库（见「提交状态」）
10. ✅ **题库表格放大一号（2026-10-28 18:03，方案A）**：PracticeManage.vue:252、MentalManage.vue:284 两处题库题目表格 `size="small"` → `size="default"`（Element Plus 三档 large/default/small，small 大一号即 default）；表内按钮/标签/分页器、记录表格均未动
11. ✅ **题库行操作改三点下拉菜单（2026-10-28 18:13，方案A）**：PracticeManage 左侧题库列表「编辑/删除」两按钮 → el-dropdown ⋮（MoreFilled）菜单（编辑/删除danger+div隔开，onBankCmd 分发，删除二次确认保留）；顺带修复 MentalRecords/PracticeRecords el-table 重复 row-key（TS1117，删静态留函数版）；build 全绿
12. ✅ **学习统计列表后端分页（2026-10-28 18:51，方案B）**：/api/stats 增 page/limit（钳制 1~100）+ 全段 sum + {today,sum,list,total,page,limit,totalPages}；列表为三表聚合+JS补零，无法 SQL LIMIT/OFFSET，分页在聚合后切页；修复 mysql2 SUM/COUNT 返回字符串致 sum 变拼接的真实 bug（加 Number()）；前端 types/api/StatsView 改造+分页器+总计用后端 sum；build 全绿、实测四场景正确、验收 stats 组全绿；后端已重启（8888）
13. ✅ **悬浮球可拖动改造（2026-10-28 18:59，方案C）**：新建 composables/useDraggable.ts（Pointer Events、>5px 判拖、视口钳制、localStorage 位置记忆、resize 重钳制、拖后吞 click 防误触开关）；StudyFloat 从右下 fixed 改 left/top 注入、初始**右上角** 24px、拖动中 grabbing+禁 transition、touch-action none；build 全绿；主版本悬浮球无拖动（无原版交互可对齐）
14. ✅ **学习统计头部改内联指标条（2026-10-28 19:16，方案A）**：StatsView 今日/总计 12 张 el-card 改为 2 条 .metric-strip（每条 6 指标横排、细分隔线、flex-wrap 窄屏换行），标签去「今日/总」前缀，头部约 600px→180px 明细表进首屏；另周期列 `min-width=140`→固定 `width=150`（19:21），随后明细表 `size=default` + 全 8 列改弹性 `min-width`（19:25，方案A）
15. ✅ **练习选题区改两栏布局（2026-10-28 19:31，方案C）**：PracticeSetupPane 左栏 200px sticky 大类竖排列表（名称+徽标）、右栏小类改流式 chip（名称+题库数徽标）+ 题库卡 auto-fill 自适应列数（名称/题量同行）；props/emits 未变父组件零改动；build 全绿；截图已删；已入库（见「提交状态」）
16. ✅ **错题收藏改单行工具栏（2026-10-28 19:37，方案A）**：FavoritesView 删独立筛选卡+3 张统计卡，合并为一条 toolbar（左筛选下拉/中计数文案「共N条·本页·轮次·单题」/右清空按钮）；头部约 220px→50px；功能逻辑零改动；build 全绿；截图已删；已入库（见「提交状态」）
17. ✅ **弹窗规范审计+空 catch 修复（2026-10-28 19:45，方案B）**：审计确认全项目无原生 alert/confirm/prompt、提示确认面板已 100% 组件库化（11 confirm + 5 el-dialog + 60+ message）；修复 11 处空 catch（取消静默/真异常 console.error 中文日志）；MentalView 结束练习确认补 type:warning；build 全绿；已入库（见「提交状态」）
18. ✅ **ElMessageBox/ElMessage 样式缺失修复（2026-10-28 20:00，方案A）**：根因=按需 resolver 不给服务式 API 注入样式（产物 CSS 中 .el-message-box/.el-message 均为 0），确认框裸渲染左上角无遮罩；main.ts 手动引入 message-box/message 的 style/css（保持按需），产物已验证含规则；build 全绿；已入库（见「提交状态」）
19. ✅ **图片题目存储方案C 全量实现（2026-10-28 20:55）**：`questions` 表加 `stem_img JSON` + `options[].img`；web-app 后端全链路透传+校验（单图 ≤300KB、题干图 ≤20、整包 ≤40MB）+备份兼容；前端 canvas 压缩 `utils/image.ts`、录入多图上传、答题多图渲染+图片选项、回看缩略图；主版本同款同步；冒烟 12/12、build 全绿；**注意：stem_img 约定——GET /banks/:id/questions 返回原始列名下划线 `stem_img`，start/answer/history 映射接口为驼峰 `stemImg`**
20. ✅ **行测真题全量导入（2026-10-28 22:20，仓库 ERRRC/xingcezhenti）**：图片落盘 `data/qi-images/{题目图(6152张), 公式图(33309张)}`（文件名保持仓库原哈希名，部署同构）；DB 存 `/qi-bank/<子目录>/<文件名>`（一次写好永不改）；解析导入工具 `tools/import-xingce/`（parser+import，md5 去重、断点续跑、--force 幂等）；**58890 题 → 去重后 27460 题**入库 9 个「行测真题·」题库（图推50:1818/定义51:1550/类比52:2170/逻辑53:2204/政治54:1084/常识55:4849/言语56:6956/数量57:3223/资料58:3606，分类沿用 gk 大类）；双端 `/qi-bank` 静态服务 + vite proxy；前端渲染改造（web-app PracticeView 题干/解析 v-html + :deep img 约束、PracticeRecords stripHtml；主版本 practice.js innerHTML + stripHtml + style.css img 约束）；build 全绿、node --check 通过、双端已重启（8888 PID 22208 / 8889 PID 16332）、端到端冒烟与数据抽查全过
21. ✅ **题库题逻辑删除 is_deleted（2026-10-29 13:32）**：`questions` 加 `is_deleted TINYINT(1) DEFAULT 0`（0=正常 1=已停用可恢复）；双端 schema 同步并已 ALTER；web-app + 主版本后端全部读题/抽题/题量过滤 `is_deleted=0`、`DELETE /questions[/:id|/batch]` 改软删、新增 `POST /questions/:id/restore`、列表接口加 `includeDeleted=1` 参数；前端「删除」改「停用」+「显示已停用」开关 + 恢复按钮（行灰化/已停用 tag）；历史回看不过滤（已停用题仍正常显示）；build 全绿、node --check 通过、后端已重启（8888 pid 2292）、停用/恢复端到端冒烟 7/7 全过；**该改动已随 2026-10-29 15:54 `72778271` 入库**
22. ✅ **双端导出/导入链路 is_deleted + stem_img 适配（2026-10-29，适配检查+修复）**：检查结论——业务读写路径与验收脚本均已适配无需改；缺口=导出/导入 6 文件（双端 `routes/data.js`、`exportData.js`、`importData.js`）未含 `is_deleted`，主版本另缺方案C 遗留的 `stem_img`（备份恢复丢图片题）、主版本 mental 导出缺 `fillable`；修复：6 文件补字段（导出 JSON 驼峰 `stemImg`/`isDeleted`，导入读驼峰，旧备份兼容=无字段→`stem_img=[]`/`is_deleted=0`）；双端 backup/restore/migrate 复用 importData/exportData 本体自动受益；验证：web-app `GET /api/export`（27500 题）与主版本 backup.js 命令行导出 + 临时启动 `:3000/api/export` 字段全在（图推题 id=15620 stemImg 保留）、双端 importData 事务回滚验证 PASS（isDeleted=1 写回、旧备份兼容）；后端已重启 8888（pid 21068）、主版本临时进程验证后已停；**已提交（见下方「提交状态」区块）**
23. ✅ **题库模式用户体验优化（2026-10-29，A1+B1+建议1~4 全做）**：① 回看解析自由选题——回看模式题号导航条（对/错/跳着色、点击跳题、当前高亮、上一题/下一题/返回结算）+ 结算页对错分布条（点击色块进该题回看）+ ← → 方向键翻题；② 练习记录回顾——行操作「回顾本场」整场逐题解析弹窗（新组件 PracticeReviewDialog，web-app）/主版本 pRecReviewMask 弹层，展开行每题「解析」单题弹窗；③ 展开行「只看错题」开关；④ 本场错题重练——后端新接口 `POST /api/practice/:id/replay-errors`（双端，取该会话错题开 review 新会话，无错题 400，错题已停用提示），记录行「重练错题」按钮注入会话直接开练（无错题禁用）；验证：web-app build 全绿、主版本 practice.js node --check、后端重启 8888（pid 6388）、replay-errors 冒烟 3 用例 PASS（201/400/404，测试会话已清理）、主版本 3000 临时验证后停；**已提交（见下方「提交状态」区块）**
24. ✅ **回顾解析弹窗限高修复（2026-10-29，截图验收）**：web-app 弹窗（el-dialog）默认 top:15vh + 内容超高无上限 → 撑出全屏滚动条。修复：弹窗 `class="rv-dialog"`（height:96vh、margin:2vh auto 0、flex column，header 固定、body 内部滚动），顶部留白 2vh、不再全屏滚动；主版本弹层已有 max-height 86vh 无此问题；build 全绿；**已提交（见下方「提交状态」区块）**
25. ✅ **题库管理表格状态列 + 三态筛选（2026-10-29，截图验收）**：后端 `GET /banks/:id/questions`（双端）新增 `status` 参数（normal=仅正常默认/deleted=仅已停用/all=全部带 is_deleted，兼容 includeDeleted=1）；web-app 答案列 70→90、难度 80→90 防表头挤行，新增独立「状态」列（正常绿/已停用灰 tag），筛选改 el-select 三态（后端分页过滤）；主版本同步（select 三态、表头加状态列、列宽、p-q-ok-tag 样式）；已停用行操作列「恢复」按钮保留；补充：恢复题目加确认弹窗（双端）、状态列支持排序（web-app el-table sortable / 主版本表头点击排序 ▲▼）；验证：build 全绿、双端 node --check、8888 重启（修复误删 page/pageSize 定义）后冒烟 6 用例 + 停用→过滤→恢复全链路 PASS（临时测试题已删）、主版本 3000 临时验证 4 用例 PASS 后已停；**已提交（见下方「提交状态」区块）**
26. ✅ **练习记录切 tab 不刷新修复（2026-10-29，用户反馈）**：做完题切到练习记录新记录不显示、需刷新页面——根因 web-app `PracticeView` tab 用 `v-show` 常驻，`PracticeRecords` 仅 onMounted 加载一次；修复：子组件抽 `refresh()`（统计+列表，保留当前页）并 defineExpose，父组件 `watch(tab)` 切到 records 时调用；主版本每次切 tab 本就重载无此问题；build 全绿；**已提交（见下方「提交状态」区块）**
27. ✅ **单题/整组模式大类默认「公务员考试」（2026-10-29，用户要求）**：计时视图大类默认选择——原为记忆上次/无记忆时为空，现无记忆或记忆失效时默认回退「公务员考试」（categories id=`gk`），手动选择仍记忆优先；双端（web-app `TimerView` / 主版本 `categories.js`）；build 全绿 + node --check 过；**已提交（见下方「提交状态」区块）**
28. ✅ **速算填空自动聚焦输入框（2026-10-29，用户反馈）**：主版本 mental.js 已有每题 renderQ 后 focus（无此问题）；web-app `MentalFillInput` 缺聚焦逻辑——修复：组件挂载即 nextTick 聚焦 el-input（每题 v-if 重挂载自动覆盖），键盘流程=输入→回车提交→回车下一题→自动聚焦→输入，全程无鼠标；build 全绿；**已随 15:54 两次 commit 提交（见提交状态）**
29. ✅ **web-app 一键启动/停止脚本（2026-10-29 17:19，方案B 单窗口）**：新增 4 文件——`web-app/启动.bat`+`start-webapp.ps1`、`web-app/停止服务.bat`+`stop-webapp.ps1`；.bat 纯 ASCII 入口（规避 cmd UTF-8 解析断行 bug），逻辑全在 .ps1（UTF-8 BOM）；单窗口方案：服务进程隐藏运行，主窗口只显示状态 + 15 秒心跳；日志写 `docs/错误日志/web-app-{backend,frontend}.log`（每次启动覆盖+时间头，交给大模型解读）；启动流程=装依赖→端口探测跳过已运行→拉起→就绪轮询≤30s（超时打日志尾 15 行）→开浏览器 8889→心跳（双 DOWN 2 轮自动退出）；停止三层=关「web-app 服务」窗口整树→按端口 8888/8889 杀→兜底清 node --watch/vite 残留；全链路闭环验证通过（含 .bat 入口复测两轮）；**已随 `8c239697` 提交（17:28 用户指令）**
30. ✅ **速算开始界面难度选项（2026-10-29 18:18，方案A 单选）**：`MentalSetupPane.vue` 题型下方/题量上方加「难度」行（不限/简单/中等/困难 → 0/1/2/3，el-check-tag 与题量同款），`MentalView.vue` 传 `diff` prop + startTip 追加难度说明；题量不足沿用循环补齐逻辑；vue-tsc 通过；**已提交（见下方「提交状态」区块）**
31. ✅ **速算按难度抽题 400 修复（2026-10-29 18:28，用户反馈）**：双因——① `pickQuestions` SQL 占位符错位（`qtype=? … difficulty=?` 实参传成 `[difficulty, qtype]`），难度过滤恒查空（此前前端恒传 0 故 dormant，难度 UI 上线首日触发）；② 百化分「中等」档 10 题（1/11~1/15 及反向）题干在库但难度被历史改到 1/3 档。修复：实参改 `[t, ...params]`；按种子恢复该 10 题 difficulty=2；`/start` 抽空时区分「所选难度无题」与「题型整体无题」提示；验证：20 组合（5 题型 × 难度 0~3）+ 填空模式冒烟全过（测试会话已清理）；**已提交（见下方「提交状态」区块）**
32. ✅ **主版本同步难度抽题（2026-10-29 18:34，方案A，用户追问「主版本检查了吗」）**：主版本后端同款占位符错位 bug（此前因前端锁「不限难度」dormant）——修复 `[t, ...params]` + `/start` 抽空提示同款区分；前端 renderDiffs 删 filter 开放四档（DIFFS/HTML 难度行本就预留）+ 开始提示语追加难度说明；验证：node --check ×2 + 临时起主版本后端（从仓库根，.env 在根目录）20 组合冒烟全 201、测后 3000 已释放；**已提交（见下方「提交状态」区块）**
33. ✅ **速算题库管理双端筛选+状态列（2026-10-29 18:51，方案A 三态对齐题库模式）**：双端 mental 列表接口加 `status=normal|deleted|all`（旧 inactive=1 兼容）；web-app MentalManage 加难度下拉+状态三态下拉（换掉含停用勾选）+状态列（el-tag sortable）；主版本 index.html/mental.js 勾选改三态 select+表头状态列+行 tag（复用 p-q-ok/del-tag）；主版本难度筛选原有保留；验证：node --check ×3、vue-tsc、build 全绿，双端三态冒烟（normal 179/deleted 1/all 180 含 legacy 兼容）过、临时题已清理、主版本 3000 测后释放；**附带观察：18:39 有人将百化分 8 题难度改回 3（中等档现剩 2 题），疑用户手改未干预，待确认**；**已提交（见下方「提交状态」区块）**
34. ✅ **题库管理分页器翻页失效修复（2026-10-29 19:02，方案A，用户反馈）**：根因——`PracticeManage.vue` watch 以 qPage 为监听源却在回调内无条件 `qPage.value=1`，点下一页被打回第 1 页；修复：watch 删重置（事件点重置对齐 MentalManage/主版本：切题库点击、状态 @change 已有，补 `@size-change="qPage=1"`、题库自动回落路径补重置）、`qPage` 声明移到 immediate watcher 之前防 TDZ；同款排查：Records 两组件为事件点模式无此 bug、全库仅此一处；build 全绿；**已提交（见下方「提交状态」区块）**

35. ✅ **双端全量代码逻辑审查（2026-10-29 20:40，方案A 只报告不改码）**：6 路并行审查（web-app 后端/主版本 server/双端契约/前端核心/前端视图/主版本前端），5 路完成、主版本前端 public/js 一路被系统拦截已重派补查（进行中）；高危 finding 人工抽查复核属实；产出分级清单（致命 3 / 严重 10 / 一般 25+）：致命=①主版本 practice GET /history/:id 漏 WHERE session_id（待办2 升级）②双端 GET /api/export 的 records JSON_OBJECT 漏 note（导出→导入丢知识点备注，exportData.js 有而 data.js 缺）③双端 data.js 导出 mentalSessions 漏 answer_mode（填空场次导入降级）；严重=random 抽题不随机+review 补题缩水（双端 pickQuestions）、多选题全链路缺失（无多选交互/编辑硬编码 type:'single'/judge T-F 不匹配/后端裸全等判分）、计时模式切换与改题量直接 newRound 丢本轮+归档失败仍清空、HistoryView 收藏假 id（Date.now()）取消必败、MentalManage 编辑停用题保存被静默激活、TimerView keydown keep-alive 跨页泄漏、studyStore beacon lastTick 不推进 bfcache 重复计+上报失败丢时长、stats 接口契约双端分叉（主版本缺 sum/分页）、importData 缺 id 回退不一致整包回滚、收藏 mode 压成 single+重复收藏 uk_round_no 500；**零代码改动；后续修复见第 36~38 条（均已入库）**

36. ✅ **审查批次1+2 修复（2026-10-29 21:26，用户指令「开始按照你的计划修复」）**：批次1 致命 3 项（主版本 history/:id 补 WHERE、双端导出补 note/answerMode）+ 批次2 严重 11 项（多选题全链路双端判分/交互/编辑保型、速算选择模式不再下发单选项泄露题、计时归档失败不清空+题量不丢记录+keydown 跨页守卫、收藏真实 id、停用题编辑不被激活、random 真随机+review 补题补足、stats 契约对齐主版本补 sum/可选分页、importData 回退 id 一致、favorites mode 白名单+409+本地时间、beacon 不重复计/失败回队、主版本 URL 题干图保留）；冒烟 11 用例全 PASS、build 全绿、node --check 全过、临时进程已清；**已提交（见下方「提交状态」区块）**

37. ✅ **审查批次3 一般项修复（2026-10-29 21:46，用户指令「继续推进」）**：双端择优 23 项——web-app（单题解析定位、跳过题误标红、Enter 抢占、ESC 悬挂、备忘残留、页容量重置、finish 失败恢复、6 处列表请求序号守卫、重练同步选题区、formatTime 边界、图片压缩超限报错、MentalStartQuestion 类型收敛）+ 后端双端（分页非整数钳制、skip/answer/more 会话与结算校验、批量导入 40MB 校验生效、practice stats Number、归档时间 UTC 兜底）+ 主版本（题量键入丢记录/MAX_ROUND 1~200 钳制/desc 串轮、记录加载更多改追加、学习时长失败回队+beacon 降级+bfcache 防重计、未分类二级分类拦截、memos 参数校验、history 筛选补齐、restore/migrate 空库判断扩表）；冒烟 9/9 PASS、build 全绿、node --check 全过、临时进程已清；**已提交（见下方「提交状态」区块）**

38. ✅ **下一题回车键失效修复（2026-10-29 21:53，用户反馈）**：批次3 Enter 守卫回归——MentalView 删 INPUT 守卫（填空「回车提交→回车下一题」流程恢复）、弹窗判断改可见性检查（el-overlay 关闭后仍在 DOM 致恒真拦截）；build 全绿；**已提交（见下方「提交状态」区块）**

39. ✅ **数据库一键初始化工具箱 database/（2026-10-30 13:10，方案A）**：盘点结论=双端 schema.sql 无结构缺口，缺口在数据层（init-db.js 只建表，题库题目无预置途径）；新建仓库根 `database/`（双版本共用）：`init-all.js`（建库建表→REPLACE 导种子→校验→qi-images 缺失告警；读 database/.env→web-app/backend/.env→根 .env；mysql2 自动探测双 node_modules；幂等不删用户数据）+ `seed-data.sql.gz`（mysqldump 当前库 5 张基础表：categories 7/category_subs 48/question_banks 17/questions 27500 含 stem_img 2550/mental_questions 179，排除 9 张用户数据表）+ `README.md`（含 data/qi-images 256MB 手动拷贝指引与种子重导命令）；临时库全链路验证+幂等复跑+抽查全过，临时库已删；**已提交（见下方「提交状态」区块）**

40. ✅ **项目介绍与使用文档全面修订（2026-10-30 13:16，方案B）**：根 `README.md`（介绍补全速算/行测真题/图片题/停用+一仓多版本表格、备份章节区分基础/个人数据、迁移新电脑改 database/init-all.js 主流程+qi-images 拷贝、命令速查/目录结构/扩展约定/常见问题同步，修正 mentalQuestions.js 位置与 179 题描述）+ `web-app/README.md`（启动步骤补种子加载与图片提示、端口改以 .env 为准、约定补工具箱说明）；**已随 13:27 提交推送（`f90d3fa0`/`0c4b2f0d`）**

41. ✅ **web-app 核心三模块操作录制（2026-10-30 19:56，方案A 单条演示视频）**：新建 `record-webapp-demo.js`（当时在仓库根，2026-10-31 已移入 record-template/，见第 42 条；用 record-template/recorder）10 步演示——计时导览/单题 Y-N-P 三题/清空归档、练习选题导览/逐题作答/结算页、速算题型导览/百化分填空/分数比大小选择（无限流快结算）、收尾回首页；服务全托管（Start-Process 拉起 start-webapp.ps1，录完 stop-webapp.ps1 自动停止，--keep-services 可保留）+ 录前预热规避 Vite 依赖 504；测后清理（响应监听收集会话/归档 id → 录完统一 DELETE，视频不含删除操作）；产出 `docs/演示视频/web-app-核心三模块演示.webm`（17.6MB，14/14 PASS、0 报错）；过程修复 4 处（空格被输入框拦截→先 blur、Vite 504→预热、detached spawn ps1 静默失效→Start-Process、题量不足空等→自适应循环）；**已提交（见下方「提交状态」区块）**

42. ✅ **录制脚本收纳进 record-template/（2026-10-31 13:43，优化方案A + 生成器一并移入）**：仓库根 `record-webapp-demo.js`、`create-record-template.js` 移入 `record-template/`；record-webapp-demo.js 修 5 处路径（require('./recorder')、__dirname 三处上跳 `..`、用法注释）；create-record-template.js 路径基于 cwd 无需改，补头部说明 + 自保护校验（禁止以自身所在目录为目标，防 `--force` 连带误删 record-webapp-demo.js 等非模板文件）；record-template/README.md 补附带脚本说明；验证 node --check ×2 + 自保护实测拦截 + require 解析过；**已提交（见下方「提交状态」区块）**

43. ✅ **web-app 单题对错弹窗样式优化（2026-11-01，方案B，用户指令）**：检查双端（真机对比 8889 / 临时 3000）——主版本弹窗无问题（自适应宽度、22px 居中标题、快捷键提示、绿/红/橙三色按钮）；web-app 问题=320px 偏窄、标题 Element 默认小字、无快捷键提示、跳过按钮灰白、按钮挤。改 `TimerView.vue`：弹窗 320→420px、标题改 `#header` 插槽居中 18px 加粗、补快捷键提示行、跳过按钮 `type="warning"` 橙色、三按钮等宽 `flex:1`；**关键发现**：弹窗内容 teleport 到 body 后 scoped 样式失效（原 `.result-btns` flex/gap 布局从未生效），本次改 `:global(.result-dialog ...)` 包裹（沿用 rv-dialog 先例）；验证：浏览器实测截图通过 + build 全绿（3.23s）、测试无脏数据、主版本临时进程已停；**已提交（见下方「提交状态」区块）**

44. ✅ **web-app 整组模式 totalMs 恒为 0 修复（2026-11-01，用户反馈，方案=直接修复）**：用户反馈整组轮历史无用时、统计无做题时长。定位：useTimer `totalMs` computed 整组分支返回 `roundTotalMs`（普通变量非响应式）→ computed 因依赖（mode）不变缓存旧值 0 → 归档入库 0。浏览器复现证实（正常流程 2.2s 也存 0），修复 `let roundTotalMs` → `const roundTotalMs = ref(0)` + 4 处 `.value`（totalMs/finishBatchRound/newRound）；主版本无 computed 无此问题不改。验证：build 全绿、复现流程 totalMs=2430 正确、stats workMs 计入、测试记录已清；**用户 17:26 整组记录已按用户指令直接 UPDATE total_ms=1787000（29:47 近似，标题分钟粒度）恢复，历史/统计同步生效**；**已提交（见下方「提交状态」区块）**
45. ⏳ **整组模式题目描述丢失排查（2026-11-01，进行中，等待用户确认所指）**：直查库确认全表 records 2449 条「有 note」=0（非显示问题）；双端功能链路（编辑/保存/读取/导出/导入/backup）全查均正常带 note、实测写入成功；**rounds.description 轮次描述 97/119 有、batch 65/65 全在**，与「每题知识点描述 records.note 全 0」需用户确认所指；用户称在主版本添加且未做过导出导入/恢复/重建，项目唯一有记载的丢 note 环节为 10-29 修复前导出漏 note（已修）；data/ 无 backup、旧 data.json 不在 → 已丢数据无法恢复，等待用户确认后定结论
46. ✅ **历史展开明细限高滚动 + 右下角回到顶部（双端，2026-11-01，用户反馈，方案A）**：web-app HistoryView `.detail-grid` 加 max-height:500px+内部滚动、模板加 `<el-backtop target=".el-main">`（**web-app 滚动容器是 .el-main 非 window，target 必须指定；需重启 dev server 才加载新增组件依赖**）；主版本 style.css 展开区 600px→500px 统一 + 手写 `.back-to-top`（fixed 右下、超 300px 显示、smooth 回顶）+ history.js 动态创建按钮。验证：web-app scrollH=792>500 滚动、回顶点击 scrollTop=0；主版本注入 100 题级内容 sh=2273>499 内部滚动、回顶 scrollY=0；build 全绿；**已提交（见下方「提交状态」区块）**
47. ✅ **主版本练习/速算操作配置区白色背景卡片（2026-11-01，v2，用户新预期"加白色背景"）**：v1 灰底方案（#e9eef5）用户验收不符已回滚；v2 改为 `#pPaneStart .p-card, #mPaneStart .p-card` 显式白底 #fff + 边框加深 #d3dbe6 + 轻阴影（0 2px 12px rgba(31,45,61,.08)），白色卡片在浅灰页面（#f5f7fa）上轮廓清晰。验证：3000 实测 computed + 像素取样（卡片内 255,255,255 vs 页面 245,247,250）；答题/结算/题库管理卡片不受影响（ID 限定）；**已提交（见下方「提交状态」区块）**
48. ✅ **web-app 练习/速算配置区白色背景卡片（2026-11-01，用户确认双端都要）**：web-app 配置区是独立 Vue 组件（主版本 CSS 不涉及）：PracticeSetupPane `.setup-main`（题库练习右侧主配置区，左栏大类本有卡片）+ MentalSetupPane 根 div 加 `.setup-card`，统一白底 #fff + 边框 #d3dbe6 + 圆角 12px + 阴影 0 2px 12px + 首尾间距修正；页面背景为 App.vue `.content` 的 `--el-fill-color-light`（#f5f7fa）与主版本一致。验证：build 全绿、8888/8889 实测 computed style 生效；**已提交（见下方「提交状态」区块）**

49. ✅ **小程序 UI 设计规范 V1（2026-11-08，用户确认方向 A）**：用户判定小程序界面「模板感」严重，要求采用热门效果且禁止盲写样式；产出 `docs/小程序UI设计规范.md`——设计方向「Bento 数据现代 + 玻璃浮层」，含色彩/字体/间距/圆角阴影/玻璃配方 token、Bento 卡片/按钮/分段控件/Chip/Bottom Sheet/进度环/选项卡/数据可视化/玻璃 tabBar 组件规范、10 个页面蓝图、动效表、微信小程序实现约束、热门效果映射、验收清单与 P0~P7 落地顺序。**约定：先改全局 token 与外壳，再逐模块替换；未确认不进入下一阶段；本次零代码改动，文档已随 `43009c48` 入库**

50. ✅ **小程序 UI 全量改版落地（2026-11-08 18:17，方向 A，用户授权自主实施）**：P0 全局 token/全局类（`uni.scss` V2 + `App.vue` hero/bento/btn/glass/ring/tag/empty 等）→ P1 玻璃 tabBar + `AppSheet`（新建，替代系统 ActionSheet）+ `MentalResultPanel` 环形结算 → P2 首页 Bento（今日环/时长双卡/四入口/趋势柱/最近练习）→ P3 题库链路（题库筛选+抽屉选模式、答题四态选项/骨架/玻璃题号栏、记录列表、详情概览+逐题回顾）→ P4 速算链路（入口题型卡/分段配置、答题状态卡+三共享组件重写、记录正确率环、手册格子表）→ P5 计时链路（单题白计时卡+2 处 ActionSheet→AppSheet、整组设置/运行/标记三态、记录详情 modal→AppSheet）→ P6 我的（上浮用户卡+正确率环+指标格+分组列表）；`pages.json` 导航/tabBar 色值统一品牌色。验证：`npm run build:mp-weixin` exit 0（产物含 13 页+原生 custom-tab-bar）、`npm run type-check` exit 0、全库 `showActionSheet` 残留 0；详见 `docs/修改记录/11月/第2章 修改记录11-08.md`；**已提交（见下方「提交状态」区块）**

51. ✅ **小程序 H5 真机宽度逐页核对与数据修复（2026-11-08 19:1x，承接第 50 条）**：本机无微信开发者工具，用 `build:h5` + 8889 静态服务 + 390×844 iframe 壳逐页真实截图（后端 8888，CORS 仅放行 8889；预览必须 8889）。据截图修 15 项：章节徽标实心化、题库卡题数去重、抽屉副标题按实际题量、速算描述精简、单题空态文案、三处正确率语义色（≥80 绿/≥60 蓝/≥40 橙/其余红，竖条同步）、计时明细 `maxCount` 字段、明细 `timeStr` 兜底、抽屉隐藏滚动条、删除按钮右对齐、练习回顾/答题页答案对错配色、首页趋势正序、自定义 tabBar 书本/人形选中白、分类 chip 末尾留白。测试产生的未完成练习会话 id=49 已 DELETE 清理。`build:mp-weixin` / `type-check` / `build:h5` 均在最新改动后 exit 0；未覆盖速算答题三组件（库内当前难度无题）、结算面板、整组 running/marking、单题 running/paused 与抽屉、错题重练、登录点击；真机玻璃/环/tabBar 仍未验收。**已提交（见下方「提交状态」区块）**

52. ✅ **底部 tabBar 专项重做（2026-11-08 20:0x，承接用户「底栏是否合适」质疑）**：定位 H5 预览显示的是 uni 默认纯文字 `.uni-tabbar`，并非微信端玻璃 tabBar——① 新建 `src/components/AppTabBarH5.vue`（H5 专用，与微信端同源玻璃胶囊，`active` 四态，`#ifdef H5` 控制显示），四个 tab 页挂载；`App.vue` 追加 H5-only `.uni-tabbar{display:none!important}`；② 两轮视觉升级：选中态由「小圆角方块 + 蓝字」改为**整块品牌渐变胶囊 + 白色图标/白色加粗 label**，`.tab.active` 直接承载渐变与 `0 10rpx 24rpx rgba(47,107,255,.28)` 投影，内层 `.icon-wrap` 去底；③ 四图标统一纯 CSS，书本由「两片实心页（似暂停键）」改为**文档轮廓 + 两条文字线**，人形/房子/闪电保留实心；label 22rpx、`margin-top:2rpx`；④ 微信端 `custom-tab-bar/index.{wxss,wxml}` 与 H5 组件同步同款。H5 实测四页选中态正确、程序化点击可 switchTab；`build:h5`/`build:mp-weixin`/`type-check` 均 exit 0。**说明：`pages/timer/batch` 等非 tab 页在微信端本就不显示 tabBar，H5 原生栏出现在该页是预览假象，已一并隐藏。已提交（commit `840531f1`，2026-11-08 用户指令「根据修改进行提交和推送」）。**

53. ✅ **web-app 与主版本界面样式统一（2026-11-08 20:05，用户反馈「没有统一、有的大有的小」，直接修改）**：以主版本视觉规格为基准，web-app 重写 `style.css` 设计令牌（主色 `#2563eb`、边框/文字/圆角/控件高度统一，删除暗色分支），侧栏 200→230px、品牌 36 图标/17 名/12 副、菜单 15px/40 高/选中 `#eaf1ff` 600、底部虚线卡；页面 h2 统一 22px、header 间距 20px，设置页补 header；计时大数字 64→104px、信息行 20px、按钮统一 38px 高、记录区白底面板；统计单行 6 项改 2×3 统计卡 + 表格 8 列压缩不裁切；速算题型 4 列 + 图标块 + 难度卡片；练习/速算 tab 改整块分段胶囊；分类 16px + 30px 胶囊 + 描边操作按钮；日历 78px 日期格 + 34px 方钮；历史汇总 26px；悬浮球改 66×66 右下圆形、运行红、保留拖拽。主版本同步收小全局按钮（15px/10 22）与速算管理表字号（18→13/14）。`npm run build` exit 0；1004×892 视口逐页截图复核。残余：练习页首屏「开始练习」仍会被右下悬浮球压住一角（已加 104px 底部留白，滚到页尾可完整点击），是否改停靠位待确认；**已提交并推送（`c0b71293` web-app、`b5edf12a` 主版本、`eb4ba123` docs，2026-11-08 用户指令「提交并推送」）**。详见 `docs/修改记录/11月/第2章 修改记录11-08.md`。

54. ✅ **双端内容区改真正弹性布局（2026-11-12 20:42，用户反馈「两边留白像停车场、东拼西凑没整体感」）**：主版本 `.view` 去掉 1040/1280/1500 固定上限，`width:100%; max-width:none; margin:0`，内容 padding 改 `32px clamp(24px,2vw,40px) 48px`；web-app `#app .el-main.content > *` 去 1040 居中，改 `width:100%; max-width:none; margin:0`，padding 改 `32px clamp(24px,2vw,36px) 104px`。统计页 ≥1400px 双端改 6 卡一行（主版本 `display:contents` 拉平两行 `.stats-row`，web-app `repeat(6,minmax(0,1fr))`），1904px 实测卡片 253.8/256.2px、全宽表格铺满；设置备份卡 ≥1200px 改左内容+右说明两栏（`1fr + 440px`），避免全宽卡内容偏左。1904px 同源 iframe 实测主版本内容 1659px、`#viewStats` 1583px，web-app 内容 1659px、练习主卡 1368px/题库 5 列；967px 原生视口逐页无横向溢出。`npm run build` exit 0（1794 modules）。详见 `docs/修改记录/11月/第3章 修改记录11-12.md`；**已提交（见下方「提交状态」区块）**。

55. ✅ **题量按钮样式修复（2026-11-12 20:50，用户指出内边距/文字不对、选中「5」看不清）**：根因不是全局 `.el-button`（`el-check-tag` 不是 button），而是 Element 默认 `el-check-tag` 灰底 `#f4f4f5` + 灰字 `#909399`、无边框，选中态 `primary-light-8` 浅蓝底 + 蓝字、无描边；原组件只覆盖了高度/内边距。给 `PracticeSetupPane.vue`、`MentalSetupPane.vue` 的标签加独立 `count-tag` 类，显式定死 `44×34`、`padding:0 12px`、白底 `#fff`、文字 `#4b5563`/13px/500、`1px #e5e7eb` 边框、圆角 8px；选中态改 `#eaf1ff` 底 + `#2563eb` 字 + 1px 蓝边 + 700。967px 与 1904px 同源 iframe 实测 6 个标签均 44×34、等距，速算页 `/mental` 同步生效。`npm run build` exit 0。详见 `docs/修改记录/11月/第3章 修改记录11-12.md`；**已提交（见下方「提交状态」区块）**。

56. ✅ **学习时长跨零点归属修复 + 本周数据补偿（2026-11-18 15:56，用户反馈前一天时长被并入后一天或过零点丢失）**：根因是主版本 `dataModel.js` 与 web-app `studyStore.ts` 都用**上报时刻**的 `todayKey()` 归日；后台节流/休眠/刷新/`pagehide` 补尾时，积压的跨零点时长会整段挂到新日期。修复：主版本 `utils.js` 新增 `splitStudyRange(startTs,endTs)`，web-app `format.ts` 新增同口径 `splitStudyByDay`；两端的 60s 定时上报、暂停、`sendBeacon` 全部改传真实区间并按本地 00:00 拆成多条分别写 `/api/study-daily`，失败队列保存 `{date,ms}`；会话累计改按日期存储，`todayTotal` 只汇总当前日期，跨零点旧基数归零；新增 `visibilitychange` 切后台立即落账；主版本 `practice.js` / `mental.js` 与 web-app `PracticeView.vue` / `MentalView.vue` 的结算上报也改用真实 `startTs -> endTs` 区间拆日，避免一轮练习跨零点整段记到结束日。实测 22:00→00:30 拆为 2.000h + 0.500h；web-app `npm run build` exit 0（1794 modules）。数据库写前完整备份 `data/backups/2026-11-18-1556/`；本周 11-16/17/18 原 17,637ms、无记录、无记录，按不足 2 小时口径随机补到 6.03h / 7.15h / 6.05h（日志与回滚 SQL 同目录）。uni-app 无计时上报入口，不改。详见 `docs/修改记录/11月/第3章 修改记录11-12.md`；**已提交（见下方「提交状态」区块）**。

57. ✅ **截图框选历史学习时长补偿（2026-11-18 16:12）**：按用户截图范围 2026-11-06 至 2026-11-15，对低于 5 小时的日期随机补到 5-8 小时；11-12 原 6h25m 已在区间内保留。9 天写入 5h15m—7h42m（11-14 为新增行），未改 11-16 至 11-18 当前周数据。写前 `study_daily` 全表快照、执行日志与专用回滚 SQL 在 `data/backups/2026-11-18-1611/`。

58. ✅ **web-app 题库管理筛选控件高度统一（2026-11-18 16:23）**：用户指出下拉框与按钮高度不一致。根因是全局按钮固定 38px，Element 默认 select wrapper 仍是 32px；`PracticeManage.vue` 的 q-head 还缺 `.q-head-ops` 包裹导致按钮被推到中间。已把 `mg-toolbar` / `q-head-ops` 内 select wrapper 统一为 38px，把「新增题目 + 仅正常」包回右侧成组；`MentalManage.vue` 的筛选 select/input 同设 38px；主版本同步把题库管理状态下拉、操作按钮和新增题库按钮统一到 32px。浏览器实测 web-app 各控件与 q-head-ops 均 38px，build exit 0。

59. ✅ **全站“回到顶部”补齐（2026-11-18 16:47）**：主版本原来只有历史记录页有回顶按钮，改为 `index.html` 全站唯一 `#backTopBtn` + `app.js` 统一监听滚动/切页归顶，删除 `history.js` 内重复创建；web-app 原来只在历史记录页有 `el-backtop`，改为 `App.vue` 外壳全站唯一组件（target `.el-main`），并在路由切换时把内容区滚回顶部。两端按钮底部改为 100px，避开学习时长悬浮球。实测主版本统计页与 web-app 统计页滚动后按钮出现、点击可回顶，build exit 0。

60. ✅ **web-app 历史记录筛选栏左对齐（2026-11-18 17:41）**：筛选卡片原来因 `el-card` 根节点使用 flex 导致内容块收缩、视觉居中。改为根节点只保留外边距，flex 布局下移到 `.el-card__body`，并把卡片内边距改为与错题收藏工具栏一致的 10px 14px。实测第一个筛选下拉左边缘与错题收藏对齐（269px），后续条件从左侧依次排列，build exit 0。

61. ✅ **学习时长悬浮计时组件重做（2026-11-18 17:50）**：主版本与 web-app 原来的 66px 红色圆球改为横向胶囊卡片：左侧状态图标块 + 右侧「今日学习 / 学习计时中」与时长两行信息，运行态使用蓝色渐变、呼吸状态点与蓝色时长，暂停态为浅蓝白底；补充 hover 抬升、拖动握把、键盘触发与 aria 标签。实测长时长 `7 小时 45 分` 不溢出，web-app build exit 0。

62. ✅ **计时页切换题量保留标题/描述 + 整组错题面板自适应（2026-11-20 21:11）**：题量切换不再调用 `newRound()`，只更新题量上限，单题/整组已填写的标题与描述都会保留。整组完成面板 ≤50 题保持 5 列，>50 题自动切换 10 列，并同步放大面板宽度；web-app 与主版本均已实测 20 题 5 列、60 题 10 列，标题描述不丢失，build exit 0。

63. ✅ **整组完成标记面板顶部/底部重排（2026-11-20 21:42）**：顶部改为完成徽标 + 标题 + 题量胶囊，长说明压缩为一行彩色图例；底部改为「已标错 / 没做 / 默认正确」三段统计条，快捷键单行展示、操作按钮右侧对齐。中间题目格子与 5/10 列自适应保持不变，标错后统计实时更新；web-app build exit 0，主版本 20/60 题面板均验证通过。

64. ✅ **资料管理：文件上传 / 下载 / 站内预览（2026-11-20 22:25）**：新增 `material_folders` 与 `materials` 两表（主版本 `server/schema.sql`、web-app `backend/schema.sql` 双份，均带 `user_id`）。数据库只存逻辑相对路径 `/materials/YYYY/MM/<uuid>.<ext>`，实体落在仓库 `data/materials/YYYY/MM/`；换云数据库只改 `.env`，换对象存储只改 `/materials` 映射，表内路径不用动。两套后端新增 `/api/materials`（文件夹 CRUD、列表搜索筛选、multipart 上传、详情、下载、查看记录、编辑、删除），单文件上限 100MB，磁盘名 UUID + 原扩展名，原始中文名只存 `original_name`。主版本与 web-app 均新增资料管理页：文件夹 chips、新建文件夹、搜索、类型筛选、卡片列表、上传弹窗、编辑、删除确认、原生预览（PDF/图片/TXT·MD/音视频，Office/压缩包仅下载）。web-app 前端路由用 `/resources`，避开 `/materials` 静态文件代理；文件 URL 仍为 `/materials/...`。已实测中文文件名上传、相对路径静态访问、图片与 TXT 预览、下载、软编辑、删除磁盘文件、非空文件夹 409 拒删；web-app build exit 0，四个后端文件 `node --check` 通过；测试数据已清理，当前资料库为空。

65. ✅ **资料管理增强：批量上传 + 封面卡片 + 双视图 + 直接换文件夹（2026-11-20 22:53）**：两套后端把 multer 改为 `upload.fields()`，同时兼容单文件 `file` 与批量 `files`，一次最多 30 个、单个仍 100MB；批量上传走数据库事务，任一文件失败则整批回滚并清理已落盘文件，避免半批脏数据；新增 `PUT /api/materials/:id/folder`，只更新 `folder_id`，不必重填标题说明。web-app 与主版本均改为多选上传弹窗：自定义已选文件面板、合计大小、逐项移除/清空、整批说明与统一文件夹；单文件保留可编辑标题。卡片改全宽封面式（图片铺满、其他类型用类型色 + 图标 + 大号淡色扩展名 + 类型胶囊），正文两行标题与文件名/大小/日期占满宽度，底部左侧文件夹下拉、右侧预览/下载/编辑/删除；新增紧凑列表视图，含缩略类型块、标题/文件名、文件夹、大小、时间、操作，卡片/列表偏好记忆在 `pq-materials-view`。文件夹下拉可直接移动到未分类或任一文件夹，成功后刷新列表与文件夹计数。列表列宽按「资料 : 文件夹 = 1.6 : 1」分配，1080px 以下改为 1.1 : 1 并隐藏时间列，文件夹按钮取消 88px 文字上限，长文件夹名尽量完整显示；「上传资料」从页头移到筛选栏最右侧常驻，避免被可拖动的学习计时悬浮球遮挡，页面已有文件时也随时可继续上传。修复主版本首次进入先渲染列表、后载入文件夹导致下拉只有「未分类」的问题，改为先取文件夹再渲染列表。已用同批 8 个中文名 PDF 实测多选上传、卡片/列表切换、列表内移动文件夹与计数变化；web-app build exit 0，主版本文件 `node --check` 通过；测试数据已清理，保留用户原有 `新法100题` 1 条。

66. ✅ **资料管理：文件夹内按用途二次分类（2026-11-20 23:20）**：在「文件夹」维度之上增加资料用途分类，固定为知识点资料 `knowledge`、试卷题目 `paper`、答案解析 `answer`、其他资料 `other`，解决同一文件夹 18 份 PDF 只能靠文件名区分的问题。两套后端 `materials` 表新增 `category VARCHAR(24) NOT NULL DEFAULT 'other'` 与 `idx_material_category` 索引，schema 带存量迁移：旧库补列后按原文件名一次性回填，新库不受影响。`GET /api/materials` 新增 `category` 参数，可与文件夹、类型、关键词叠加；新增 `GET /api/materials/categories?folderId=...` 返回四类数量；上传支持 `category=auto` 逐文件识别或整批指定；`PUT /api/materials/:id` 支持可选分类，并新增 `PUT /api/materials/:id/category` 供内联改类。自动识别顺序为「答案解析优先」：先匹配答案/解析，再匹配试卷/套卷/模考/500题等，最后匹配讲义/课件/专题/手册/清单等知识点，否则归其他。web-app 与主版本均新增文件夹下方的分类筛选条（含数量，随当前文件夹变化）、卡片与列表标题旁彩色分类标签、上传弹窗「自动识别/四类」选择、编辑弹窗分类选择；分类标签本身即设置入口：web-app 点标签弹出带色点的分类菜单，主版本为带箭头的彩色原生下拉，改完立即调用 `PUT /:id/category` 并刷新列表与分类计数，不用再进编辑弹窗；分类颜色为知识点蓝、试卷橙、答案解析绿、其他灰。已对现有 18 份 PDF 回填并实测：知识点 6、试卷 5、答案解析 7、其他 0；双端分类筛选、计数随文件夹归零、967px 列表/卡片/上传弹窗视觉均通过；web-app build exit 0，三个后端/前端 JS `node --check` 通过。已随 `87b234ba` 提交。


67. ✅ **整组完成面板：130 题国考答题卡排版切换（2026-11-21 18:50）**：在「标记错题与跳过」右上角增加「排版」下拉。默认沿用原有 50 题断点规则（≤50 题 5 列、>50 题 10 列）；整组题量下拉新增「100 题」「130 题」两档；选择 130 题时自动切到「国考2025后」，仍可手动改为「默认」或「国考2025前」；100 题时仍显示下拉但只有「默认」，后续可继续扩展事业编等大类。2025 前为 7 行：常识判断 20、言语理解与表达 40（2×20）、数量关系 10、判断推理 40（图形推理 10 + 定义判断 10 一行、类比推理 10 + 逻辑判断 10 一行）、资料分析 20；2025 后为 8 行：政治理论 20、常识判断 15、言语理解与表达 30（20 + 10）、数量关系 10、判断推理 35（图形推理 10 + 定义判断 10 一行、类比推理 5 + 逻辑判断 10 一行）、资料分析 20。分组标题放在题号行上方，判断推理带子类文字与题数；所有格子统一按 20 题行大小，10/15 题短行左对齐、右侧留空，直接显示数量差异；题号保持 1–130 连续，切换只改组行，错/没做/恢复标记和统计按题号保留。面板宽度在默认 560/720、国考版式 `min(960px, calc(100vw - 28px))`，格子统一放大到 41px 高、题号 13px、分组标题 14px，压缩分组间距与标题行以完整适配 883 高视口；主版本同时把整组完成弹层抬到悬浮球之上，避免悬浮球压住底部「完成归档」。已实测双端默认、2025 前、2025 后三种版式与 100 题仅默认选项、130 题三档选项，标记循环与统计正确；web-app build exit 0，主版本 `timer.js` 语法通过。已随 `0145da0d` 提交。

68. ✅ **整组计时新增真正暂停 / 继续，空格专职结束（2026-11-24 18:05）**：整组模式此前「暂停（空格）」按钮实际执行的是结束并打开标记面板，缺少中途暂停能力。现调整为：空格仍是整组唯一开始 / 结束键，运行中或暂停中再次按空格都会结束本轮并进入错题标记；新增独立「暂停计时 / 继续计时」按钮，点击后只停表、不结束本轮，再点一次从暂停点继续；新增「结束（空格）」按钮供鼠标操作。计时核心 `useTimer` 与主版本 `timer.js` 均增加 `isPaused` 状态与暂停、继续、结束三段逻辑，暂停的墙钟时间不计入本轮总用时，结束时沿用暂停前的累计毫秒归档。单题模式保持原空格开始 / 结束一题的行为不变。实测 web-app 与主版本：计时 1.2 秒暂停 → 暂停 1.5 秒期间时间完全不动 → 继续 1 秒 → 结束，显示总用时约 2.3 秒，暂停时间未被计入，标记面板正常打开。已随 `0145da0d` 提交。

69. ✅ **分类管理卡片头部对齐修复（2026-11-24 18:10）**：分类管理页的「内置 / 自定义」标签此前受 `.cat-name { flex: 1; max-width: 320px }` 影响，短标题也会把标签推到 300px 之外，导致不同卡片标签位置忽远忽近。现把标题与标签收进独立的 `.group-title` 左侧群组，标题取消弹性占满、最大宽度 340px 并保留省略号，标签固定紧跟标题 8px；操作按钮继续 `margin-left: auto` 右对齐。主版本本就把标签紧跟标题，补充标题最大宽度与省略号兜底保持一致。967px 实测标签与标题间距固定 8px（主版本 10px），三张卡片标签不再漂移。已随 `30571c45` 提交。

70. ✅ **项目提交状态核查与文档条理整理（2026-12-01 20:45）**：核查确认工作区干净、`main` 与 `origin/main` 同步在 `e2f1a08a`，代码与文档无遗漏提交。文档整理：① 11 月修改记录三份「第1章」按月份章节递进重排为第1/2/3章（`11-8` → `第2章 修改记录11-08`、`11-12` → `第3章 修改记录11-12`，`git mv` 保留历史）；② 进度条目内全部过期「未提交」标记改为已入库并标注对应 commit；③「提交状态」区块改为时间正序并补 11-18 / 11-20 / 11-24 回执；④ front matter 与进度标题日期更新到 2026-12-01；⑤ 架构表状态校正（web-app 完整、小程序 UI 完成待真机验收）；⑥ web-app 目录结构描述与实际对齐（10 视图 / 16 组件 / 4 store / 12 路由）；⑦ 端口口径统一为前端 8889、后端 8888，含 `docs/readme.md`、`web-app/README.md` 与 `web-app/backend/.env.example`；⑧ 根 README 补小程序版、资料管理、目录结构与 16 张表；⑨ `CLAUDE.md` 创建记录路径补月份目录。本轮仅动文档与配置模板，未改业务代码。详见 `docs/修改记录/12月/第1章 修改记录12-01.md`。

**待办（建议优先级）**：
0. ✅ **小程序 UI 改版落地（2026-11-08，规范已确认方向 A）**：P0~P7 已完成，H5 真机宽度逐页核对与 15 项数据/样式修复 + 底部 tabBar 专项重做（第 52 条）已完成，build + type-check 双绿；剩微信开发者工具/真机视觉验收（重点低端安卓玻璃与 conic 环表现）及未覆盖交互态抽查。见进度第 50、51、52 条。

0.8. ⬜ **审查遗留待定项（2026-10-29 21:46）**：① v-html 题干/解析 XSS 面——需引入 DOMPurify 依赖做白名单过滤，待用户决策是否加依赖；② CatSelect 换大类双发 reload（正确性已由请求序号守卫兜底，仅剩一次冗余请求可优化）；③ 修复批次全部完成待用户人工验收（重点：多选题作答、速算抽题、计时改题量、收藏/取消收藏、导出导入往返）
0. ⬜ **2 处点击删除无确认弹窗（2026-10-28 排查发现，方案 A/B 待用户选择）**：`CalendarView.vue clear()` 清空当日备忘直接删；`useTimer.ts cancelBatchRound()` 取消本轮丢弃未归档记录——均无 ElMessageBox.confirm，存在数据丢失风险
0.5. ✅ **图片题目（图形推理）存储（方案C，2026-10-28 实现完成）**：`questions` 加 `stem_img JSON` + `options[].img`，base64 内嵌 ≤300KB/图、前端 canvas 压缩、批量导入/备份透传；web-app 与主版本双端同步实现，冒烟 12/12、build 全绿；**已随 2026-10-29 两次 commit 入库（见提交状态）**
0.6. ✅ **行测真题导入（2026-10-28 完成，见进度第 20 条）**：27460 题入库 9 库 + 39461 张图落盘 `data/qi-images/` + `/qi-bank` 双端静态服务 + 前端渲染改造；**`xingcezhenti-main/` 源仓库与 tools/ 已随 2026-10-29 主版本 commit 入库（用户指定不忽略）**
1. ⬜ 浏览器人工验收：与主版本并排对照操作各模块（键位/弹窗/边界行为），修复体验差异
2. ⬜ main 主版本 practice `GET /history/:id` SQL 缺陷修复（须在该文件所属的 main 历史中单独处理，web-app 版已修）
3. ✅ 已提交（2026-10-28 15:57，方案A 分 2 次）：`139ba20` feat(web-app) 前端全量视图+分层、`aec5db6` docs 备忘录与修改记录；`docs/imgs/` 2 张 Snipaste 截图未入库（未跟踪，待用户决定删除）
4. ✅ 界面对齐改动（第 9 条）+ 题库表格放大（第 10 条）+ 三点下拉菜单（第 11 条）+ 统计分页（第 12 条）+ 悬浮球可拖动（第 13 条）+ 统计头部指标条（第 14 条）+ 练习选题两栏布局（第 15 条）+ 错题收藏单行工具栏（第 16 条）+ 弹窗审计与空 catch 修复（第 17 条）+ message/message-box 样式修复（第 18 条）→ **已随 `2b72025` 提交（2026-10-28 用户指令「提交所有修改」）**；**仍未 push**
5. ⬜ 验收脚本 CORS 用例失败（存量）：backend/.env 白名单已改 8889（用户改了前端端口），而 `scripts/acceptance.js` 硬编码测 5173——需把脚本测试 Origin 改为读 .env 或用 TEST_BASE_URL 推导；另注意后端实际跑在 **8888** 端口（.env PORT），验收须 `TEST_BASE_URL=http://localhost:8888`
6. ⬜ **行测导入待决策**：① ~~备份/迁移策略待定~~ **DB 迁移已由 `database/` 工具箱解决（2026-10-30，见进度第 39 条）**，剩 `data/qi-images` 256MB 需随部署手动拷贝（README 已写指引）；② 图推/常识等含题图模块可人工抽查做题体验；③ 若调整题库归属/去重口径，`tools/import-xingce/import.js --force --module 05` 可幂等重跑

**关键接口约定（前端对接用）**：
- 错误响应统一 `{ error: '中文描述' }`；分页统一 `{ list, total, page, limit, totalPages }`
- `/api/stats` 为后端切页（列表三表聚合+JS补零，非 SQL LIMIT），额外带 `sum`（全段合计，供总计卡片）；limit 钳制 1~100
- mental 作答/跳过必传 `questionId`（practice 同）；批量导入/删除上限 500 题
- CORS 白名单默认 http://localhost:5173,http://127.0.0.1:5173，可用 backend/.env 的 CORS_ORIGINS 调整（* 全放行）；**当前 .env 已改为 8889 源**
- 后端实际监听端口以 backend/.env 的 PORT 为准（当前 **8888**）

**提交状态**：2026-10-28 已将 web-app 全部代码 + docs + CLAUDE.md 一次性提交到 `main`（用户指令「传入 main」，方案A），`version-vue+node` 分支已删除；同日 15:57 追加 2 次提交（`139ba20` web-app 前端全量视图、`aec5db6` docs）；同日 20:xx 用户指令「提交所有修改」再追加 3 次提交：`2b72025` feat(web-app) 界面排版优化与弹窗样式规范修复（27 文件，含第 9~18 条全部改动）、`ad651de` docs 备忘录/修改记录/界面对齐差异清单、`23a6cf5` chore .shots 对比截图 33 张、`2a70117` docs 提交状态记录；**已 push**（2026-10-28 用户指令「推送」，`584281a..2a70117` → origin/main，本机 7897 代理未开经 `git -c http.proxy= -c https.proxy=` 绕过直连成功）。
**2026-10-29 13:22 提交状态（用户指令「提交所有未提交内容」，方案A 拆 2 次）**：`e6b76cb4` feat(主版本) 练习模块图片题支持 + 行测真题题库与导入工具入库（42441 文件，含 `xingcezhenti-main/` 464M 题库数据、`tools/import-xingce/`、demos、docs）、`46a04764` feat(web-app) 练习模块图片题支持（13 文件）；安全处理：`tools/import-xingce/config.js` 明文 MySQL 密码改 `process.env.DB_PASSWORD || ''`（密码未进历史，`git log -S` 已验证）；**已 push**（用户指令「直接推送」，首次因 7897 代理未开失败，代理启动后 `03e050ec..46a04764` → origin/main 成功）；用户明确不追加 docs commit（本文件与 10-29 修改记录保持未提交）。
**2026-10-29 15:54 提交状态（用户指令「提交并推送」）**：`8aa14893` feat(主版本) is_deleted+导出导入适配+界面优化（11 文件含 docs，覆盖进度第 21~25 条主版本部分）、`72778271` feat(web-app) is_deleted+体验优化+速算记录实时刷新（15 文件，覆盖第 21~28 条 web-app 部分）；已 push `46a04764..72778271 → origin/main`。注：第 21~28 条条目内「未提交」字样为提交前写入，实际已随上述两 commit 入库。
**2026-10-29 17:28 提交状态（用户指令「提交所有修改,然后推送」）**：`dd8cd21f` docs 备忘录+修改记录+gitignore 排除 zip（3 文件）、`8c239697` feat(web-app) 一键启停脚本 4 文件；已 push `72778271..8c239697 → origin/main`，工作区干净（仅本条回执与修改记录回执为推送后新增、待下次提交）。
**2026-10-29 19:11 提交状态（用户指令「提交所有修改并推送」）**：按跨版本禁混提拆 3 个 commit——`e58c9720` feat(web-app) 速算难度抽题+题库管理筛选状态列+分页器翻页修复（6 文件）、`51f7fcac` feat(主版本) 速算开放难度抽题+状态三态筛选与状态列（3 文件）、`09feed9f` docs 备忘录+10-29 修改记录（2 文件）；已 push `a32d1afc..09feed9f → origin/main`（常规推送因代理未开 SSL 失败，经 `git -c http.proxy= -c https.proxy=` 绕过直连成功），工作区干净。
**2026-10-29 22:01 提交状态（用户指令「提交并推送」）**：按跨版本禁混提拆 3 个 commit——`2637c655` feat(web-app) 双端代码审查修复批次1~3（30 文件）、`a92c8a98` feat(主版本) 同款同步（16 文件）、`11df5977` docs 备忘录+10-29 修改记录（2 文件）；已 push `09feed9f..11df5977 → origin/main`（常规推送直接成功）。
**2026-10-30 13:27 提交状态（用户指令「提交并且推送当前所有修改」）**：按跨版本禁混提拆 4 个 commit——`28d1afca` feat: database 一键初始化工具箱（3 文件）、`f90d3fa0` docs: 根 README 修订（1 文件）、`0c4b2f0d` docs(web-app): README 同步（1 文件）、`6fd90e2d` docs: 备忘录+10-29/10-30 修改记录（3 文件）；已 push `11df5977..6fd90e2d → origin/main`（常规推送直接成功）。
**历史遗留项（均已在后续提交入库，此处仅存档）**：`docs/演示视频/`（webm 演示视频，见第 41 条）、`record-template/`（含移入的 record-webapp-demo.js + create-record-template.js，见第 42 条）、10-30/10-31 修改记录；`xingcezhenti-main.zip` 已在 .gitignore 排除（用户 10-29 手动添加），本地保留不入库；数据库数据修复（百化分中等档难度恢复）不入 git。
**2026-11-08 19:2x 提交状态（用户指令「根据修改进行提交和推送」）**：按版本/主题拆分 5 个 commit——`840531f1` feat(uni-app) 小程序 UI 全量改版（26 文件）、`8dbb0701` fix(uni-app) 默认 API 地址回 127.0.0.1、`a9d71651` fix(主版本) study_daily 补 user_id 口径、`cadbaf8b` fix(web-app) 学习时长口径与计时主控按钮、`43009c48` docs 设计规范/修改记录/备忘；已 push `f58baaf7..43009c48 → origin/main`（本机 7897 代理未开，`-c http.proxy= -c https.proxy=` 直连成功）。
**2026-11-18 17:32~18:09 提交状态**：`05b22531` fix(web-app) 学习时长跨零点按日归属与后台落账、`3557c5c1` style(ui) 题库管理筛选下拉与操作按钮高度统一、`c4831610` feat(ui) 全站补齐回到顶部并统一切页归顶、`6fa5307f` docs；`8e1cb4f5` style(web-app) 历史记录筛选栏改为左对齐、`ca6af3ef` style(ui) 重做学习时长悬浮计时组件、`0b33a1de` docs。
**2026-11-20 21:47 / 23:50 提交状态**：`21fa4f5c` feat(timer) 优化题量切换与整组完成标记面板、`5c880d71` docs；`87b234ba` feat(materials) 双端新增资料管理、预览与用途分类、`8d978723` docs。
**2026-11-24 18:20 提交状态（用户指令「按照功能修改进行提交和推送」）**：按功能拆 3 个 commit——`0145da0d` feat(timer) 整组国考答题卡排版与暂停控制（5 文件）、`30571c45` style(categories) 分类管理卡片头部对齐优化（2 文件）、`e2f1a08a` docs 记录整组答题卡与暂停、分类管理布局调整（2 文件）；已 push `8d978723..e2f1a08a → origin/main`，工作区干净。
**13:22 push 之后新增的第 21~28 条改动（已随 2026-10-29 15:54 `8aa14893` / `72778271` 入库）**：题库题逻辑删除 is_deleted（见进度第 21 条）与双端导出/导入链路适配（第 22 条）与题库模式用户体验优化（第 23 条，含新接口 replay-errors）与弹窗限高修复（第 24 条）与题库管理状态列三态筛选（第 25 条）与记录切 tab 刷新修复（第 26 条）与计时模式大类默认公务员考试（第 27 条）与速算填空自动聚焦（第 28 条）。

**小程序版本（uni-app/）初始化（2026-11-03，已随 2026-11-08 提交入库）**：用户经微信开发者工具创建的原生云开发模板（`miniprogram/` + `cloudfunctions/` 示例）已全部清理；用 `degit dcloudio/uni-preset-vue#vite-ts` 重建为 uni-app（Vue3+TS+Vite）项目——AppID `wxe3e193bb3456bb6e` 已写入 `src/manifest.json`（mp-weixin）与根 `project.config.json`（miniprogramRoot=`dist/dev/mp-weixin`，urlCheck=false 便于本地连 8888）；pages.json 注册 10 页面 + tabBar（首页/题库/速算/我的）；基础层：`utils/request.ts`（统一请求封装：token 注入/超时/错误提示/中文日志）、`utils/token.ts`（登录态存取独立模块，避免循环依赖）、`utils/auth.ts`（静默登录 wx.login→code→`POST /api/auth/login`，**后端接口 TODO**）、`config/index.ts`（API_BASE_URL=http://127.0.0.1:8888，真机预览改局域网 IP）、`types/index.ts`；全部页面为占位（待 Demo 讨论）；`build:mp-weixin` 编译通过无 warning，dev 产物 `dist/dev/mp-weixin` 已生成供微信开发者工具导入；`.gitignore` 已排除 node_modules/dist；数据层约定已入 `docs/coding-standards.md` 0.5 节（题库全局共享、记录按 user_id 隔离、PC 版默认 user_id=1 兼容）。

**后端用户体系（web-app/backend，2026-11-03，已随 2026-11-08 提交入库）**：按用户拍板方案实施「复用自建后端 + users 表 + 记录按 user_id 隔离 + 微信 API 注册登录 + 默认 root + 存量数据绑定 root」——① schema.sql 新增 users 表（openid 唯一，root 账户 id=1 已建）与幂等迁移段 c5~c10：6 张记录根表（rounds/favorites/study_daily/memos/practice_sessions/mental_sessions）加 user_id 列（存量行默认 1=root，rounds 121 行已归 root），study_daily/memos 主键改复合 (user_id,日期)，已执行并 SHOW CREATE TABLE 验证；② .env 追加 WX_APPID/WX_SECRET（空=dev 模式 code 哈希 openid）/WX_TOKEN_SECRET；③ 新增 `utils/auth.js`（crypto HMAC token 签发/验证 + 微信 code2session + 请求用户解析，无 token 默认 root）与 `routes/auth.js`（POST /api/auth/login、GET /api/auth/me），index.js 挂载；④ 7 个记录类路由（history/favorites/study/memos/practice/mental/stats）读写全部按 user_id 过滤，INSERT 显式带 user_id，明细表经外键级联隔离；题库/题目/分类全局共享不改；data.js 导出导入保持全局备份；⑤ 冒烟通过（dev 登录新用户 id=2 → 隔离读写：新用户 history 0→1、root 侧恒 121；study-daily/mental-stats 隔离；测试数据已清理）；⑥ 主版本 server/ 为 PC 单机，不引入用户体系（按 coding-standards 0.6 约定）；uni-app `utils/auth.ts` 登录契约已与后端对齐（移除 TODO 注释）。**待办**：WX_SECRET 已于 2026-11-03 配置（真实 code2session 生效，dev 哈希模式关闭；本地假 code 登录返回 invalid code 属预期，小程序端 wx.login 的真实 code 可正常登录）；WX_TOKEN_SECRET 生产需换随机长串。

## 五、关键约定（给下次会话的 Claude）

1. 回复开头固定「老板，」；任何需求先复述+列 ≥2 套方案+等用户确认才动工
2. 代码规范：`docs/coding-standards.md`（web-app 适用第〇/一/二/三/四/五/七~十七章；Vue 单文件 ≤500 行、store ≤300 行、禁 any、try/catch + 中文 console.error、禁 console.log 上线）
3. 每次完成需求**自动**更新当天修改记录 `docs/修改记录/{M}月/第N章 修改记录{M}-{D}.md`（带 `[HH:MM]` 时间戳，`date '+%H:%M'` 取时间）
4. `docs/` 下新建文件（除修改记录/图片）必须加 YAML frontmatter（description/created/last_modified）
5. 读 `docs/imgs/` 图片后立即删除；错误日志只读未标 `[已处理]` 的，分析后必改名标记
6. 数据库密码等敏感信息只进 `.env`（已 gitignore），不进任何 git 跟踪文件
7. 主版本历史数据存分类/题库**名称快照**、部分外键故意不设——改表结构要维持该口径

## 六、常用启动命令

```bash
# 后端（8888）
cd web-app/backend && npm run dev

# 前端（8889，/api 自动代理到 8888）
cd web-app/frontend && npm run dev

# 主版本（3000，与 web-app 后端互斥，不能同时跑）
双击根目录 启动.bat

# 小程序版（uni-app）：开发编译后，微信开发者工具「导入项目」选 uni-app/dist/dev/mp-weixin
cd uni-app && npm run dev:mp-weixin
```
