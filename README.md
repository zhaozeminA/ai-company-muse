# AI Company — a 3D office that runs your tasks

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

**AI Company** is a [Muse](https://muse.ai) Space that turns task
delegation into a living 3D office. You are the boss. Your Muse assistant
sits at the dispatch desk as general manager, breaks every task you issue
into trade assignments — **Research, Writing, Development, Operations, QA** —
and the employees actually walk over, report in, sit down and get to work.
Progress, blockages and deliveries are written back to the board in real
time, so nothing ever stalls silently.

![Office overview (desktop)](docs/screenshots/office-overview-desktop.png)

> Screenshots are from the original deployment (assistant named "Jarvis").
> The name is configurable — see [Configuration](#configuration). Counts
> shown are live task counts; a fresh install starts empty.

## Features

- **Living 3D office** (three.js): glass meeting room, tea room, reception,
  printer corner, plant walls, announcement board, culture wall, lounge and
  a sun terrace. Fresh, bright, formal enterprise style; at night (dark
  mode) the office stays lights-on bright.
- **Employees with a real rhythm**: they walk the aisles, greet and yield to
  each other, carry coffee/files to colleagues, chat in the tea room, read
  in the lounge, and hold periodic meetings in the meeting room — walking
  in through the door, sitting around the table, taking turns to speak with
  lines drawn from their real workload.
- **Click to summon**: click any employee and they hurry to the dispatch
  desk, stand ready ("Here! Please give the order"), and the dispatch panel
  opens preselected to their trade. Click the assistant for a general order.
- **Per-trade workstations**: dual screens, code/terminal, document,
  calendar, checklist — screens and paper piles reflect each trade's real
  queue (working / queued / awaiting review / blocked).
- **Live activity labels**: every employee's head label shows what they are
  doing right now （听令路上 / 开会中 / 递咖啡 / 干活中 / 受阻…).
- **Task board by robot**: pick a trade at the top and see only their work —
  advance, annotate, unblock, accept or return it there. Task flows are
  grouped and folded by trade, no endless scrolling.
- **No silent stalls**: blocked work turns red everywhere (big screen,
  employee badge, banner), with one-click resolution （批准继续 / 重新调度 /
  退回重做 / 取消）, automatic backoff retries for retryable failures, and
  level-by-level escalation when something waits too long.
- **Automation templates**: one-click dispatchable briefs （晨间简报 / 定时巡检 /
  复盘沉淀 and more) that fill the composer for you to edit before sending.
- **Camera play**: overview / fly-to-employee presets, double-click to
  follow, drag to orbit, pinch/wheel to zoom, 2D list fallback.

| Meeting room | Tea room | Sun lounge |
| --- | --- | --- |
| ![Meeting room](docs/screenshots/meeting-room.png) | ![Tea room](docs/screenshots/tea-room.png) | ![Sun lounge](docs/screenshots/sun-lounge.png) |

| Click an employee to summon & dispatch | Task board filtered by robot | Mobile |
| --- | --- | --- |
| ![Summon and dispatch](docs/screenshots/summon-dispatch.png) | ![Task board by robot](docs/screenshots/task-board-by-robot.png) | ![Mobile](docs/screenshots/office-mobile.png) |

## How dispatch works

1. You issue a task in the dispatch panel (optionally naming a trade).
2. The `dispatchTask` server action asks the model (`ctx.inference`) to
   split it into trade subtasks — only the trades actually needed, QA
   usually last. If planning fails, the task falls back to a single
   assistant-owned subtask so it is never lost.
3. The action spawns your Muse agent (`ctx.agent.spawnTask`) with the full
   assignment. The agent does the real work with its tools (research,
   documents, spaces, reminders…) and writes progress back through
   `updateSubtask` / `reportTaskResult`.
4. Deliveries land in **awaiting review**; you accept or return them with
   feedback. Blocked or failed work is surfaced immediately, retried with
   backoff when retryable, and escalated if it waits too long
   (`checkStalledTasks` patrol).

The 3D scene is a pure reflection of the database: busy employees type at
their desks, queued/blocked ones wait at the dispatch desk, finished work
is carried to the archive cabinet. Empty board = quiet office, zero counts.

## Install / use in Muse

This is a Muse TypeScript Space (React client + typed server actions +
SQLite via Drizzle). It needs the Muse runtime (`@hatch/space-sdk` is
provided by the platform, not installed from npm).

1. Clone or download this repository.
2. In Muse, ask your assistant to create a new Space from this source,
   e.g. *"Create a Space from the ai-company-open-source folder I just
   cloned"* — or copy the files into a new Space directory
   (`~/workspace/ts-spaces/<your-slug>/`) and ask Muse to build it.
3. Set your names in `server/src/company.config.ts` (below) and make sure
   `SPACE_SLUG` matches the `slug` in `space.json`.
4. Open the Space and issue your first task. The board starts empty — no
   sample data is seeded.

For local development inside a Muse workspace:

```bash
bun install        # public deps; @hatch/space-sdk comes from the runtime
bun run typecheck  # client + server
```

## Configuration

Edit **`server/src/company.config.ts`**:

```ts
export const COMPANY_NAME = "AI 公司";   // company / space display name
export const ASSISTANT_NAME = "Assistant"; // your Muse assistant's name,
                                           // e.g. "Jarvis"
export const OWNER_TITLE = "老板";       // how employees address you,
                                           // e.g. "Boss"
export const SPACE_SLUG = "ai-company";  // must match space.json "slug"
```

Trades are fixed by design （调度 / 调研 / 写作 / 开发 / 运营 / 质检）; their
labels, duties, colours and workstation props live in `client/src/App.tsx`
and `client/src/Studio3D.tsx` if you want to restyle them.

## Project structure

```
client/src/App.tsx        UI: dispatch panel, robot-filtered board, archive
client/src/Studio3D.tsx   three.js office, walking employees, meetings
server/src/actions.ts     dispatch / report / resolve / patrol actions
server/src/schema.ts      tasks, subtasks, activity log (Drizzle)
server/src/company.config.ts  names & slug — edit this
drizzle/                  SQL migrations
docs/screenshots/         screenshots used in these READMEs
```

## License

Apache License 2.0 — see [LICENSE](LICENSE). Inspiration sources are
credited in [NOTICE](NOTICE): the visual style was inspired by a
community-shared Muse workspace design, and the gameplay by the
open-source AI-Team-Office-Muse project. This is an original
implementation; no code or copy from either source is included.
