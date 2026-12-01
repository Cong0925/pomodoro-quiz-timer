# 刷题计时器（MySQL 版）

双模式刷题计时（单题/整组）+ 悬浮学习计时 + 历史记录 + 错题收藏 + 学习统计（日/周/月）+ 日历备忘 + **题库练习**（题库/题目管理、顺序/随机/错题重练、答题即判、练习记录归档、题目停用/恢复、图片题、行测真题 9 库 27460 题）+ **速算练习**（百化分/分数比较/估算值/平方数，选择+填空，按难度抽题、技巧手册）+ **资料管理**（批量上传、文件夹与用途分类、卡片/列表双视图、站内预览）。数据全部存储在本地 MySQL 数据库，前端通过 Node 后端接口读写，数据再多也不卡顿。

本仓库为一仓多版本（统一 `main` 分支管理）：

| 版本 | 位置 | 技术栈 | 入口 |
| --- | --- | --- | --- |
| **主版本**（本 README） | 仓库根目录 | 原生 HTML/CSS/JS + Node/Express/MySQL | 双击 `启动.bat` |
| **web-app 版** | `web-app/` | Vue 3 + TypeScript + Node 前后端分离 | 见 `web-app/README.md` |
| **小程序版** | `uni-app/` | uni-app（Vue 3 + TS + Vite）→ 微信小程序 | 微信开发者工具导入 `uni-app/dist/dev/mp-weixin` |
| **app 版** | `app/`（规划中） | 预留 Rust/Tauri | 未开始 |

两个版本共用同一个 MySQL 库 `pomodoro-quiz-timer`，数据互通。

## 一、怎么启动（日常使用）

双击 `启动.bat`，它会自动：
1. 安装依赖（第一次）
2. 启动后端服务（端口 3000）
3. 打开浏览器进入 `http://localhost:3000`

> 提示：如果双击后浏览器没打开，手动访问 http://localhost:3000 即可。
> 服务窗口请不要关闭，关掉它就等于关掉了程序。停止服务用「停止服务.bat」。

## 二、数据库账号密码在哪里改

配置文件：`.env`（本项目根目录下；`.env.example` 是模板，新电脑复制它改名为 `.env`）

```
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=你的数据库密码
DB_NAME=pomodoro-quiz-timer
PORT=3000
```

以后改 MySQL 账号密码，只改这个文件即可，不用动其他任何东西。**`.env` 已在 .gitignore 中，不会上传到 GitHub，密码不会泄露。**

## 三、日常备份与恢复

数据分两类，恢复方式不同：

- **基础数据**（分类 / 题库 / 题目 / 速算内置题）：随 `database/` 工具箱走，新电脑执行 `node database/init-all.js` 一键还原，平时不需要备份；
- **个人数据**（做题记录 / 收藏 / 学习时长 / 备忘等）：用下面的备份 / 恢复命令定期备份。

| 命令 | 作用 |
| --- | --- |
| `npm run backup` | 一键把全部数据（14 张表，含题库/题目）导出为 `data/backup-日期.json` |
| `npm run restore <备份文件>` | 从备份文件恢复数据（导入前自动先备份当前库，防止误操作） |
| 页面「设置 → 本地化保存 → 保存 JSON」 | 在界面上直接下载备份文件到本地 |
| 页面「设置 → 本地化保存 → 导入 JSON」 | 在界面上选择备份文件导入 |

建议每周执行一次 `npm run backup` 或从页面保存一份 JSON。

## 四、迁移到新电脑（完整步骤）

> 前提：新电脑已安装 **Node.js**（LTS 版）和 **MySQL 8.x**，并已创建好数据库账号（root 或自建账号均可）。

1. **获取代码**：从 GitHub 下载或 `git clone` 本项目到新电脑。
2. **配置数据库**：复制 `.env.example` 为 `.env`，把 `DB_USER` / `DB_PASSWORD` 改成新电脑 MySQL 的账号密码（库名保持 `pomodoro-quiz-timer` 即可，脚本会自动创建）。
3. **安装依赖**：`npm install`。
4. **初始化数据库（建表 + 基础数据，关键步骤）**：执行 `node database/init-all.js`——自动建库建表，并导入分类、题库、题目（含行测真题 27460 题）、速算内置题；幂等可重复执行。详见 `database/README.md`。
5. **拷贝题目图片（必须）**：把旧电脑的 `data/qi-images` 目录（约 256MB，行测真题图片实体）整个拷到新电脑 `data/` 下——数据库只存图片路径引用，不拷会裂图。
6. **恢复个人数据（可选）**：旧电脑执行 `npm run backup` 得到 `data/backup-日期.json`，带到新电脑放进 `data/` 目录后执行 `npm run restore data/backup-日期.json`（做题记录/收藏/备忘等个人数据）。
7. **启动**：双击 `启动.bat`，浏览器打开 http://localhost:3000，数据全部就位。

> 提示：`data/` 目录已被 .gitignore 排除，备份文件与题目图片都不会误传到 GitHub。

## 五、旧项目数据迁移（首次从旧版 JSON 导入）

仅当你有旧版刷题计时器的 `data.json` 需要导入时才用：

```
npm run migrate 旧data.json路径 -- --force
```

- 库中已有数据时默认拒绝，加 `--force` 会先自动备份当前库再替换。
- 分类会合并，历史/收藏以文件为准，学习时长按日取较大值，备忘按日覆盖。

## 六、命令速查

| 命令 | 作用 |
| --- | --- |
| `npm start` | 启动后端服务 |
| `node database/init-all.js` | **一键初始化数据库**：建库建表 + 导入基础数据（分类/题库/题目/速算题），跨电脑加载用 |
| `npm run init-db` | 仅建库建表（不含数据，幂等，可重复执行） |
| `npm run backup` | 备份全部数据到 data/ 目录 |
| `npm run restore <文件>` | 从备份文件恢复 |
| `npm run migrate <文件> -- --force` | 从旧版 data.json 导入 |

## 七、目录结构

```
├─ server/              后端（Node + Express + MySQL）
│  ├─ index.js          服务入口（挂载全部路由 + 全局错误兜底）
│  ├─ schema.sql        建表 SQL（16 张表：计时 3 + 分类 2 + 练习 4 + 速算 3 + 资料 2）
│  ├─ init-db.js        初始化建库建表脚本
│  ├─ backup.js         一键备份脚本
│  ├─ restore.js        一键恢复脚本
│  ├─ migrate.js        旧数据迁移脚本
│  ├─ exportData.js     数据导出公共模块
│  ├─ importData.js     数据导入核心逻辑
│  ├─ defaultCategories.js  内置分类（公务员考试等）
│  ├─ mentalQuestions.js    速算题目种子（百化分/分数比较/估算值/平方数，179 题）
│  ├─ utils.js          服务端公共工具（uid/nowDateTime/num/str/asyncHandler…）
│  ├─ db.js             数据库连接池
│  └─ routes/           API 路由（按资源拆分，统一用 asyncHandler 包错误处理）
│     ├─ categories.js  分类管理（大类/小类）
│     ├─ history.js     历史记录（分页/归档/编辑/删除）
│     ├─ favorites.js   错题收藏
│     ├─ stats.js       学习统计（日/周/月，日期连续性补零）
│     ├─ study.js       学习时长上报
│     ├─ memos.js       日历备忘
│     ├─ practice.js    练习模式（题库/题目/会话/历史/统计）
│     ├─ mental.js      速算练习（内置题库/会话/作答/历史/统计）
│     ├─ materials.js   资料管理（文件夹/上传/预览/下载/用途分类）
│     └─ data.js        数据导入导出（备份文件格式）
├─ public/              前端（纯 HTML/CSS/JS，浏览器直接运行）
│  ├─ index.html        单页入口（各视图容器 + 组件容器）
│  ├─ css/
│  │  ├─ style.css      全局样式（按功能区块注释组织）
│  │  └─ components.css 组件样式（toast / confirm 等）
│  └─ js/
│     ├─ core/          基础层
│     │  ├─ utils.js    通用工具（formatTime/formatMs/escapeHtml/todayKey…）
│     │  ├─ api.js      fetch 统一封装（get/post/put/del）
│     │  ├─ ui.js       组件库（PQ.ui：showToast / confirm）
│     │  ├─ dataModel.js 数据层（加载/归档/收藏/学习时长上报）
│     │  └─ storage.js
│     ├─ modules/       业务模块（一个模块 = 一个菜单视图）
│     │  ├─ timer.js    计时（单题/整组）
│     │  ├─ history.js  历史记录
│     │  ├─ favorites.js 错题收藏
│     │  ├─ stats.js    学习统计
│     │  ├─ calendar.js 日历备忘
│     │  ├─ practice.js 题库练习（开始/管理/记录三页签）
│     │  ├─ mental.js   速算练习（开始/记录/技巧手册三页签，即答即判+技巧提示）
│     │  ├─ categories.js 分类管理
│     │  ├─ settings.js 设置
│     │  └─ studyFloat.js 悬浮计时
│     └─ app.js         入口：初始化 + 视图切换 + 菜单
├─ database/            数据库一键初始化工具箱（跨电脑加载用，见 database/README.md）
│  ├─ init-all.js       建库建表 + 导入基础数据 + 校验（幂等，不删个人数据）
│  ├─ seed-data.sql.gz  基础数据快照（分类/题库/题目/速算题，mysqldump 导出）
│  └─ README.md         使用说明（含 data/qi-images 图片拷贝指引与种子重导命令）
├─ data/                运行数据（备份 JSON + qi-images 题目图片约 256MB；已 gitignore）
├─ web-app/             web-app 版（Vue3 + TS + Node 前后端分离，见 web-app/README.md）
├─ uni-app/             小程序版（uni-app Vue3 + TS + Vite，微信小程序导入 dist/dev/mp-weixin）
├─ docs/                项目文档（备忘 readme.md、修改记录/按月分章、编码规范、UI 设计规范）
├─ tools/import-xingce/ 行测真题导入工具（题库源数据见 xingcezhenti-main/）
├─ record-template/     页面操作录制模板与演示脚本（见 record-template/README.md）
├─ .env                 数据库配置（改这里；已被 gitignore，不会上传）
├─ .env.example         配置模板（新电脑复制为 .env）
├─ .gitignore           已排除 .env / node_modules / data（数据与密码不上传）
├─ 启动.bat             一键启动（自动装依赖 + 起服务 + 开浏览器）
└─ 停止服务.bat         一键停止
```

## 八、如何新增一个功能模块（扩展约定）

按以下 5 步即可新增一个菜单页，无需改动其他模块：

1. **建前端模块**：新建 `public/js/modules/你的模块.js`，结构仿照 `practice.js`——
   `(function(){ 'use strict'; ... })()`，内部持有状态对象 `state`，暴露 `enter()` 等挂到 `PQ.模块名`。
2. **挂视图容器**：在 `public/index.html` 里新增一个 `<div class="view" id="viewXxx">` 视图块，
   并在底部按顺序引入你的 JS（`core` 层在前，模块在后，`app.js` 最后）。
3. **挂菜单与切换**：在 `public/index.html` 菜单区加 `<div class="menu-item" data-view="xxx">`；
   在 `public/js/app.js` 的 `switchView()` 里加一行视图显隐 + 一行进入回调（如 `if (view === 'xxx') PQ.xxx.enter();`）。
4. **写后端 API**：需要接口时新建 `server/routes/你的模块.js`，
   路由处理函数统一写成 `router.get('/...', asyncHandler(async (req, res) => { ... }))`，
   在 `server/index.js` 挂载 `app.use('/api/你的模块', require('./routes/你的模块'))`。
5. **加表**：涉及新表时在 `server/schema.sql` 追加 `CREATE TABLE IF NOT EXISTS`（web-app 版在
   `web-app/backend/schema.sql` 同步维护），新电脑/现有库执行 `npm run init-db` 建表（幂等）；
   若新表含需要随库分发的种子数据，按 `database/README.md` 第三节重新导出 `seed-data.sql.gz`。

公共约定：时间统一用 `YYYY-MM-DD HH:mm:ss`（服务端 `nowDateTime()` / 前端 `formatDate()`）；
危险操作（删除等）必须用 `PQ.ui.confirm()` 二次确认；提示统一用 `PQ.ui.showToast()`；
魔法值（枚举/档位/文案）抽到文件顶部常量块。

## 九、常见问题

- **页面提示"连接后端失败"**：服务没启动，双击「启动.bat」。
- **改过 MySQL 密码后连不上**：把新密码填到 `.env` 的 `DB_PASSWORD`，然后重启服务。
- **想要换端口**：改 `.env` 的 `PORT`。
- **新电脑打开没有分类/题库/题目**：执行 `node database/init-all.js` 导入基础数据（只跑 `npm run init-db` 只会建空表）。
- **行测题目图片显示裂图**：检查 `data/qi-images` 目录是否已从旧电脑拷贝完整（约 256MB）。
- **新电脑 restore 报连接失败**：检查 `.env` 账号密码、MySQL 服务是否启动、`node database/init-all.js` 是否已执行。
