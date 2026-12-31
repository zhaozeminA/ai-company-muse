# AI 公司 — 一个会替你干活的 3D 办公室

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

**AI 公司**是一个 [Muse](https://muse.ai) 空间，把「下发任务」变成一间
活生生的 3D 办公室。你是老板，你的 Muse 助手坐镇调度台当总经理，把你下发的
每件任务拆解分派给各工种——**调研、写作、开发、运营、质检**——员工会真的
走过来听令、回工位坐下干活。进度、受阻和交付实时回写看板，任何事都不会
静默卡住。

![办公室全景（桌面）](docs/screenshots/office-overview-desktop.png)

> 效果图来自原部署（助手名为 Jarvis），名字可配置，见[配置](#配置)。
> 图中数字是真实任务计数；全新安装从空看板开始。

## 功能

- **活的 3D 办公室**（three.js）：玻璃会议室、茶水间、前台接待、打印区、
  绿植墙、公告栏、企业文化墙、休闲角和阳光休闲角。清新明亮的正规企业风；
  夜晚（深色模式）室内灯火通明，不摸黑。
- **员工有真实节奏**：走道里走动、相遇打招呼让路、串工位递咖啡文件、茶水间
  聊天、休闲角看书，还会定期进会议室开会——推门进去、围桌坐下、轮流发言，
  发言内容来自各自的真实工作量。
- **点人听令**：点任意员工，他立刻快步走到调度台前站好（冒气泡「到！老板
  请下令」），派单面板预选他的工种打开；点助手本人是总派单。
- **工位按工种区分**：双屏图表、代码/终端、文档、日历、质检清单——屏幕和
  纸堆高度按各工种的真实队列显示（干活中 / 排队 / 待验收 / 受阻）。
- **实时动态标签**：每个员工头顶标签显示他此刻在干什么（听令路上 / 开会中 /
  递咖啡 / 干活中 / 受阻…）。
- **任务看板按机器人筛选**：顶部点哪个工种只看谁的工作，可直接推进、批注、
  解阻、验收退回；任务流程按工种分组折叠，不再一条长龙往下翻。
- **不静默停滞**：受阻立刻全场标红（大屏、员工头顶感叹号、横幅），一键解阻
  （批准继续 / 重新调度 / 退回重做 / 取消），可重试失败自动退避重试，等太久
  分级升级上报。
- **自动化模板**：晨间简报 / 定时巡检 / 复盘沉淀等一键填入派单框，改好细节
  再下发。
- **视角玩法**：全景 / 飞到员工、双击跟随、拖动旋转、双指/滚轮缩放，
  还有 2D 列表降级模式。

| 会议室 | 茶水间 | 阳光休闲角 |
| --- | --- | --- |
| ![会议室](docs/screenshots/meeting-room.png) | ![茶水间](docs/screenshots/tea-room.png) | ![阳光休闲角](docs/screenshots/sun-lounge.png) |

| 点人听令派单 | 任务看板按机器人筛选 | 手机端 |
| --- | --- | --- |
| ![点人听令](docs/screenshots/summon-dispatch.png) | ![按机器人看板](docs/screenshots/task-board-by-robot.png) | ![手机端](docs/screenshots/office-mobile.png) |

## 派单机制

1. 你在派单面板下发任务（可点名某个工种听令）。
2. 服务端 `dispatchTask` 用模型（`ctx.inference`）把任务拆成工种子任务——
   只派需要的工种，质检通常最后把关；拆解失败则退化为助手直接接单，
   任务永不丢失。
3. 随后通过 `ctx.agent.spawnTask` 把完整任务交给你的 Muse agent 真正执行
   （查资料、做文档/空间、设提醒……），进度经 `updateSubtask` /
   `reportTaskResult` 回写。
4. 交付进入**待验收**，你验收通过或退回并说明改哪里；受阻/失败立即显眼
   上报，可重试的自动退避重试，等太久由巡检（`checkStalledTasks`）分级
   升级提醒。

3D 场景是数据库的纯映射：忙碌的员工在工位敲键盘，排队/受阻的在调度台前
等，干完的抱着文件去档案柜。看板为空 = 办公室安安静静，计数为 0。

## 安装 / 在 Muse 中使用

这是一个 Muse TypeScript 空间（React 客户端 + 类型化服务端动作 + Drizzle
SQLite），需要 Muse 运行时（`@hatch/space-sdk` 由平台提供，不从 npm 装）。

1. 克隆或下载本仓库。
2. 在 Muse 里让你的助手用这份源码新建空间，例如「用我刚克隆的
   ai-company-open-source 文件夹建一个空间」；或把文件拷进新的空间目录
   （`~/workspace/ts-spaces/<你的-slug>/`）让 Muse 构建。
3. 在 `server/src/company.config.ts` 里改好名字（见下），并确保
   `SPACE_SLUG` 与 `space.json` 的 `slug` 一致。
4. 打开空间，下发第一件任务。看板从空开始，不预置任何示例数据。

在 Muse 工作区内本地开发：

```bash
bun install        # 公开依赖；@hatch/space-sdk 由运行时提供
bun run typecheck  # 客户端 + 服务端类型检查
```

## 配置

编辑 **`server/src/company.config.ts`**：

```ts
export const COMPANY_NAME = "AI 公司";     // 公司（空间）显示名
export const ASSISTANT_NAME = "Assistant"; // 你的 Muse 助手的名字，如 "Jarvis"
export const OWNER_TITLE = "老板";         // 员工对你的称呼，如 "Boss"
export const SPACE_SLUG = "ai-company";    // 须与 space.json 的 slug 一致
```

工种体系固定为调度 / 调研 / 写作 / 开发 / 运营 / 质检；想改标签、职责、
配色或工位道具，在 `client/src/App.tsx` 与 `client/src/Studio3D.tsx` 里调整。

## 目录结构

```
client/src/App.tsx            界面：派单面板、按机器人筛选的看板、档案柜
client/src/Studio3D.tsx       three.js 办公室、走动员工、定期开会
server/src/actions.ts         派单 / 回写 / 解阻 / 巡检动作
server/src/schema.ts          任务、子任务、交付记录（Drizzle）
server/src/company.config.ts  名字与 slug —— 改这里
drizzle/                      SQL 迁移
docs/screenshots/             本 README 的效果图
```

## 协议

Apache License 2.0，见 [LICENSE](LICENSE)。灵感来源见 [NOTICE](NOTICE)：
视觉样式借鉴社区分享的 Muse 工作台设计，玩法借鉴开源项目
AI-Team-Office-Muse；本项目为原创实现，未包含上述来源的代码或文案。
