# Flow Metrics & One-Page Analysis — StudyFlow Task Tracker

**Flow & Metrics Lead (Member 3):** OKYERE ANKOMAH JULIUS (`BC/ITS/24/164` / `Ankomah959Julius`)  
**Kanban Board:** `https://github.com/users/simonhagan20/projects/1`  
**WIP Limits:** `Ready: 3` | `In Progress: 2` | `In Review: 2`  

---

## 1. Completed Items Timestamp Log (Requirement 4)

Recorded from `https://github.com/users/simonhagan20/projects/1` on `2026-12-22`:

| Story | Title | Pts | Staged / Ready | Started (`In Progress`) | Opened PR (`In Review`) | Completed (`Done`) | Wait Time (`Ready → In Progress`) | Cycle Time (`Done − In Progress`) | Ready-to-Done Lead Time |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #1 | Project Setup & Responsive Layout Skeleton | 2 | `15:18:50` | `15:19:17` | `15:19:35` | `15:20:09` | `27s` | `52s` | `79s` |
| #2 | Add a New Academic Task | 3 | `15:18:55` | `15:19:22` | `15:19:40` | `15:20:14` | `27s` | `52s` | `79s` |
| #3 | Mark Task as Completed & Track | 2 | `15:19:00` | `15:19:49` | `15:20:27` | `15:20:42` | `49s` | `53s` | `102s` |
| #4 | Edit or Delete an Existing Task | 3 | `15:19:27` | `15:19:59` | `15:20:32` | `15:20:48` | `32s` | `49s` | `81s` |
| #5 | Filter & Search Tasks by Course, Status and Priority | 5 | `15:20:04` | `15:20:37` | `15:20:52` | `15:21:01` | `33s` | `24s` | `57s` |

### Summary Averages (5 Completed Items = 15 Story Points)
- **Completed Items:** `5 / 8` (`#1, #2, #3, #4, #5` — `15` of `41` story points)
- **Average Cycle Time (`Done − In Progress`):** **`46.0 seconds`** (`0.77 min`)
- **Average Ready-to-Done Lead Time:** **`79.6 seconds`** (`1.33 min`)
- **Average Wait Time (`Ready → In Progress`):** **`33.6 seconds`** (`42.2%` of Ready-to-Done time spent waiting in `Ready`)

> **Note for Multi-Day / 1-Week Tracking:** If your team also tracked real repository commit/PR timestamps across the week (e.g., `2026-12-21` to `2026-12-22`), you can add the `Added to Backlog` column date to compute full multi-day `Lead Time = Done − Backlog`.

---

## 2. WIP-Limited Board Evidence (Requirement 3)

Screenshots saved in [`screenshots/`](./screenshots):
- [`01-staged-board.png`](./screenshots/01-staged-board.png) — Initial staged board (`Backlog: 5`, `Ready: 3/3` WIP limit, `In progress: 0/2`, `In Review: 0/2`).
- [`02-wave1-in-progress.png`](./screenshots/02-wave1-in-progress.png) — Wave 1 at WIP limit (`In progress: 2/2` with `#1, #2`; `Ready: 2/3` with `#3, #4`).
- [`03-wave2-flow.png`](./screenshots/03-wave2-flow.png) — Wave 2 flow (`Done: 2` [`#1, #2`], `In progress: 2/2` [`#3, #4`], `Ready: 1/3` [`#5`]).
- [`04-final-done.png`](./screenshots/04-final-done.png) — Final state (`Done: 5` [`#1–#5`], `Backlog: 3` [`#6–#8`]).

> **Reminder before adding to your PDF:** Make sure your **Index Number (`BC/ITS/24/164`)** and **GitHub Username (`Ankomah959Julius`)** appear on every screenshot in your final PDF.

---

## 3. One-Page Flow Analysis (Requirement 5)

### What the Data Says About Our Team's Flow
Across the 5 completed stories (`#1–#5`, totaling **15 story points**), enforcing strict WIP limits (`Ready: 3`, `In progress: 2`, `In Review: 2`) kept work moving steadily in small batches without overloading any single column. Our **Average Cycle Time** was **46.0 seconds** (`0.77 min`), while our **Average Ready-to-Done Lead Time** was **79.6 seconds** (`1.33 min`). Comparing the two shows that **42.2%** of the Ready-to-Done duration was queue/wait time before active work began, and **57.8%** was active execution and review. Once `#1` and `#2` cleared `In Review`, subsequent items (`#3`, `#4`, `#5`) flowed progressively faster—with `#5` completing in **24 seconds** of cycle time once the team's pull-based rhythm stabilized.

### Main Bottleneck
Our main bottleneck was **queueing at the `In progress` / `In Review` WIP cap (`2/2`) and `Ready` handoff**:
- Story `#3` spent **49 seconds** waiting in `Ready` (the longest wait of all 5 stories) because both `In progress` slots were occupied by `#1` and `#2`, and then spent **38 seconds** in `In progress` waiting for `In Review` capacity.
- Additionally, project-level board permissions initially blocked Member 3 (`Ankomah959Julius`) from moving cards until Write access was granted on `simonhagan20/projects/1`.

### The One Change We Will Make
**Establish a fixed daily PR & board-sync window (e.g., 7:00 PM daily) and pre-grant Project Write access to all 4 team members at project kickoff.** Reviewing and merging `In Review` cards in one dedicated daily batch frees `In progress` / `In Review` WIP slots faster, directly reducing `Ready → In Progress` wait time and lowering overall Cycle Time for the remaining 3 stories (`#6`, `#7`, `#8`).
