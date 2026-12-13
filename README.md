# Second Look

Team **Joint Space** · Intel Physical AI Challenge · Zürich, 4–6 Dec 2026

An SO-101 arm picks a Duplo brick. Anomalib scores each visible face. When the score is unsure, the arm rolls the brick 180° and looks again. Bricks go to **good**, **defective**, or **review**. A live dashboard shows every look and the reason.

![Teleoperating the SO-101 cell at the event (REAL)](docs/screenshots/11-event-teleop-cell.jpg)

*On site in Zürich: leader-arm teleop over the brick plate, inspection cameras on tripods, event laptop. **REAL** photo from the challenge. [LinkedIn write-up](https://www.linkedin.com/feed/update/urn:li:activity:7535172258387038209/).*

![Command Center dashboard (SAMPLE DATA)](docs/screenshots/01-command-center.png)

*Web dashboard — Command Center: live looks, verdict, reason, three bins, command box, Space/Esc stop. **SAMPLE DATA** (UI mockup; numbers on screen are not measured results).*

---

## What we built

### Robot learning
- Teleoperated “pick and present” demos with the SO-101 leader arm in Intel Physical AI Studio (LeRobot).
- ACT imitation-learning policy; train/export path through Studio’s REST API (`secondlook studio datasets|subset|train|jobs|export`). Subsets are separate Studio datasets (25 / 50 / 100 episodes). Remote Studio training starts paid GPU time and requires typing `REMOTE`.
- Policy export validation before motion; pick through `physicalai` `RobotRuntime` with our safety filter on every action.
- Sim smoke test (MuJoCo): tiny ACT export, **4/5** present trials via `RobotRuntime`, then full robot loop with `--pick policy` (`docs/POLICY_PIPELINE.md`). Real-arm policy success: **not recorded in this repo**.

### Inspection
- Anomalib **2.7.0** (PatchCore default; AnomalyDINO allowed). Train → export OpenVINO IR → calibrate on val → test → NNCF INT8 → bench (`secondlook inspect all`).
- Default decision rule: **per-face median** with re-looks (wrist wiggle) and a 180° roll for the other side face. Still unsure after re-looks → **REVIEW** when `bins: 3` (default).
- Three bins: good / defective / review.

### Intel hardware (OpenVINO)
- Each view’s device and precision live in `config/cell.yaml`. Placement follows `inspect bench`: lowest p95 latency for the chosen precision (prefer concurrent-with-policy rows when present).
- Planned split: control on CPU, pick policy on iGPU, inspection on NPU or whichever device the bench recommends. Core Ultra iGPU/NPU numbers: **not recorded in this repo** (dev laptop had no Intel iGPU/NPU).

### Simulation
- MuJoCo SO-101 via `physicalai-mujoco`; full sorting cycles with the cube landing in the bowl (`--arm sim`).
- Policy smoke tests as above.

### Digital twin
- 3D arm (three.js) on the Digital Twin page, driven by joint telemetry from the twin feed (MuJoCo FK). Per-motor gravity share labelled **estimated**. Effort chart over the cycle. Shadow twin: **not built**.

### Web dashboard
React + TypeScript + Vite (build committed under `src/secondlook/dash/web_dist/`). Served by FastAPI. Nine pages:

| Page | Role |
|---|---|
| Command Center | Live verdict, looks, KPIs, controls |
| Inspector | Per-brick looks, faces, scores, reason |
| Decision Flow | Path from looks to bins |
| Processors | Device busy share, bench placement advice, loadbench |
| History | Milestones and change charts |
| Alerts | Scene / loop / model alerts with cause and fix |
| Digital Twin | 3D/2D arm, motor table, effort over the cycle |
| Analytics | Accuracy (with Wilson intervals when truth exists), score distribution, stage times |
| Training | Dataset check, training ledger, pick success vs demos |

Command box: typed or spoken fixed commands offline; unmatched text can go to Claude only if `ANTHROPIC_API_KEY` is set in the server environment. Answers pass the same validation as buttons. **Stop is never routed through the model.** Space / Esc stop on every page.

### Safety
Min-jerk motion with per-joint speed limits; clamp and per-tick step limit (also on policy actions); watchdog; hold measured pose on abort; first new motion on the real arm at reduced speed after confirm; Space / Esc / Stop hold within one control tick (tested under 100 ms on fake/mock).

### Engineering
- Tests (`docs/STATUS.md`, pre-event 2026-12-04): **319 passed**, 9 skipped, 1 xfailed. Headless website check: **54/54** (`failed_states: 0`).
- Size (counted with `find … \| xargs wc -l`, excluding `web_dist`, vendor, venvs): **~14.3k** lines Python under `src/secondlook/`, **~2.3k** lines TypeScript/CSS under `web/src/` (**~16.7k** combined). Tests add **~5.6k** lines under `tests/`.

---

## Architecture

Robot loop owns the arm and cameras. Dashboard is a separate process (ZeroMQ events in, control REQ/REP out). Logger is a SQLite writer thread inside the loop.

```mermaid
flowchart LR
  subgraph RL["Robot loop: secondlook run (only owner of arm + cameras)"]
    SM["State machine"] --> ARM["RobotArm"]
    SM --> INS["OpenVINO inspectors"]
    ARM -->|"policy pick"| RT["physicalai RobotRuntime"]
    SM --> BUS["EventBus"]
    BUS --> W["SQLite writer"]
    BUS --> PUB["ZeroMQ PUB"]
  end
  ARM <--> SO101[(SO-101)]
  RT <--> CAMS[(cameras)]
  W --> DB[(runs/secondlook.db)]
  PUB --> DASH["Dashboard: FastAPI + WebSocket"]
  DASH -->|"control REQ/REP"| CTL["Control thread"]
  CTL --> SM
  DB --> DASH
  DASH --> BR[Browser]
```

One brick (simplified): top look → pick → grasp check → side look(s) → decide (re-look / roll / place) → good | defective | review. Details: `docs/ARCHITECTURE.md`.

---

## Tech stack

Only items used in this repo’s code or documented install path:

| Piece | Role |
|---|---|
| Python ≥3.11 (`uv`) | Package `secondlook`, CLI |
| PyTorch (CPU in `.venv-train`) | Anomalib training |
| Anomalib 2.7.0 | PatchCore / allowed models |
| OpenVINO 2026.4.1 | Inspection + policy IR runtime |
| NNCF | Post-training INT8 |
| LeRobot / Intel Physical AI Studio | Demo record, ACT train, export (`studio` CLI) |
| ACT (`physicalai.policies.ACT`) | Pick-and-present policy |
| physicalai + SO-101 / MuJoCo plugins | Real and sim arm, `RobotRuntime` |
| MuJoCo 3.17.0 | Sim + twin FK / gravity |
| FastAPI + uvicorn + WebSocket | Dashboard server |
| ZeroMQ (pyzmq) | Events and control channels |
| SQLite | Runs, looks, benchmarks |
| React 19, TypeScript, Vite, three.js | Web UI |
| pytest | Tests |

---

## Results

Numbers below are from this repository. Labels match how the repo stores them.

### Mock regression (seed 0, 300 bricks) — MOCK

From README / `tests/test_regression.py` / DECISIONS #62. Default rule `per_face_median`, top+side, 4 looks, 3 faces:

| | |
|---|---|
| Sorted | 300 |
| Accuracy (mock summary) | 77% |
| Defects caught | 62 / 129 |
| Escaped defects | 67 |
| False rejects | 1 |

Full table (legacy_max vs per_face_median) is in the Quick start details below. Every visible-face defect (studs, front, back) is caught under both rules (62 of 62); jaw/bottom defects are not visible.

### Policy smoke test — SIM

| | |
|---|---|
| Present trials (`RobotRuntime`) | **4 / 5** |
| Full loop `--pick policy` | Policy stage ends by presence stop; place completes (`docs/POLICY_PIPELINE.md`) |

### Loadbench (fake arm, 15 s/case, website) — MOCK / lab laptop

Control period median / p99 / max (`docs/STATUS.md`):

| Case | median | p99 | max |
|---|---|---|---|
| Website closed | 20.00 ms | 20.67 ms | 22.86 ms |
| Open on Command Center | 20.00 ms | 20.63 ms | 21.67 ms |
| Open on Twin vs closed | p99 **+0.37 ms**, max **+1.05 ms** | | |

Policy latency under loadbench: **not measured** here (no policy export on that run).

### Inspection bench on the event Core Ultra — REAL

**not recorded in this repo** (ONSITE_TODO #2–#5). Dev-laptop OpenVINO “GPU” was an NVIDIA card; those rows are not Intel iGPU/NPU results.

### Real sorting / pick success on hardware — REAL

**not recorded in this repo.**

<!-- add real demo results here -->

---

## Screenshots

Pages `01`–`09` are UI mockups with a SAMPLE DATA badge — layout is real, on-screen metrics are not measured. `10` is a logged **MOCK** classic-dashboard run. Event photos are **REAL**.

### Event (REAL)

<p>
<img src="docs/screenshots/11-event-teleop-cell.jpg" alt="Teleop at the cell" width="48%" />
&nbsp;
<img src="docs/screenshots/12-event-team-cell.jpg" alt="Team at the cell" width="48%" />
</p>

*Left: teleop over the Duplo plate with cameras. Right: Joint Space at follower + leader SO-101. [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7535172258387038209/).*

### Dashboard — nine pages (SAMPLE DATA)

![Command Center](docs/screenshots/01-command-center.png)

*Command Center — live verdict, looks, KPIs, bins, command box.*

![Inspector](docs/screenshots/02-inspector.png)

*Inspector — every look, heatmap, unfolded brick, reason.*

![Decision Flow](docs/screenshots/03-decision-flow.png)

*Decision Flow — path from looks to good / defective / review.*

![Digital Twin](docs/screenshots/04-digital-twin.png)

*Digital Twin — 3D/2D arm from joint telemetry; gravity share labelled estimated. Shadow twin card in the product says not built (the mockup still draws a shadow panel).*

![Processors](docs/screenshots/05-processors.png)

*Processors — CPU / iGPU / NPU busy share, cycle timeline, placement advice from benches.*

![Alerts](docs/screenshots/06-alerts.png)

*Alerts — scene checks, loop stops, ladder passes; cause, effect, fix.*

![Analytics](docs/screenshots/07-analytics.png)

*Analytics — accuracy with Wilson intervals when truth exists, score distribution, stage times.*

![Training](docs/screenshots/08-training.png)

*Training — dataset check, training ledger, pick success vs demos, inspection models.*

![History](docs/screenshots/09-history.png)

*History — milestones and change charts per measure.*

### Classic dashboard (MOCK run)

![Classic dashboard mock run](docs/screenshots/10-classic-dashboard-mock.png)

*`/classic` during a logged **MOCK** run: brick 6 re-looked and rejected (`docs/DECISIONS.md` #77).*

---

## Quick start (any Linux laptop, no robot)

Needs `git`, [`uv`](https://docs.astral.sh/uv/), and internet for the first install. Python 3.11 is fetched by uv if missing.

```bash
git clone <this repo> second-look && cd second-look
unset PYTHONPATH                       # e.g. ROS adds incompatible packages
uv venv -p 3.11 .venv
uv pip install -p .venv/bin/python -e ".[dev,sim]"
source .venv/bin/activate

pytest                                 # hardware/sim tests skip themselves
secondlook doctor                      # PASS/WARN/FAIL per line
secondlook run --arm mock --bricks 300 # prints MOCK DATA results
```

Expected end of the mock run (`config/cell.yaml` defaults, `mock.seed: 0`):

```
=== 300 bricks | 300 sorted | 0 aborted ===   [MOCK DATA]
...
accuracy 77%   defects caught 62/129   escaped defects 67   false rejects 1
```

Live dashboard (http://127.0.0.1:8050/ ; Start, or Space/Esc to stop):

```bash
secondlook up --arm mock --bricks 0
secondlook replay              # second terminal; needs dash running
```

<details>
<summary>Environments, commands, and mock regression table</summary>

### Environments

| Env | Python | For |
|---|---|---|
| `.venv` | 3.11 | Runtime: mock/sim loop, OpenVINO, dashboard. Extras `dev`, `sim` |
| `.venv-robot` | 3.12 | Real SO-101 (`physicalai-so101-plugin` needs ≥3.12). Use for `--arm real` |
| `.venv-train` | 3.11 | Anomalib 2.7.0 + CPU torch + NNCF (via `secondlook inspect …`) |

```bash
uv venv -p 3.12 .venv-robot
uv pip install -p .venv-robot/bin/python -e ".[robot,sim,dev]"
SECONDLOOK_PY=.venv-robot/bin/python scripts/start.sh doctor --arm real

uv venv -p 3.11 .venv-train
uv pip install -p .venv-train/bin/python --index-strategy unsafe-best-match \
  --extra-index-url https://download.pytorch.org/whl/cpu \
  "anomalib[openvino]==2.7.0" "torch==2.15.0+cpu" "torchvision==0.29.2+cpu" \
  "openvino==2026.4.1" nncf pyyaml opencv-python-headless
uv pip install -p .venv-train/bin/python --no-deps -e .
```

On the event laptop: `scripts/install_event.sh` (installs only missing packages; refuses upgrades).

### Commands

| Command | Purpose |
|---|---|
| `secondlook doctor [--arm real]` | Preflight |
| `secondlook cameras list / preview / lock / roi` | Cameras |
| `secondlook capture …` | Burst capture into `data/…` |
| `secondlook inspect all --view side` | Train → export → calibrate → INT8 → bench |
| `secondlook waypoints …` / `home …` / `relax` | Poses and safe shutdown |
| `secondlook run --arm mock\|sim\|real` | Sorting loop |
| `secondlook eval sort` / `eval policy` | Trial plans |
| `secondlook report` | Charts + `summary.md` |
| `secondlook dash` / `up` / `replay` / `stop` | Dashboard and control |
| `secondlook studio …` | Physical AI Studio REST API |

`config/cell.yaml` is the single station file. A bad value fails with the key path and a valid example.

### Regression table (BUILD_SPEC 4.2), mock, seed 0, 300 bricks

Asserted by `tests/test_regression.py`. Use `--keep-going` so failed picks do not stop the run. `legacy_max` = seed max-over-looks; `per_face_median` = default.

| rule | views | max looks | faces required | defects caught | false rejects | command |
|---|---|---|---|---|---|---|
| legacy_max | side | 1 | 1 | 26/129 | 2 | `secondlook run --arm mock --bricks 300 --seed 0 --keep-going --rule legacy_max --views side --max-looks 1 --require-faces 1` |
| legacy_max | side | 3 | 2 | 45/129 | 13 | `… --rule legacy_max --views side --max-looks 3 --require-faces 2` |
| legacy_max | top, side | 3 | 3 | 67/129 | 11 | `… --rule legacy_max --views top,side --max-looks 3 --require-faces 3` |
| per_face_median | side | 1 | 1 | 26/129 | 2 | `… --rule per_face_median --views side --max-looks 1 --require-faces 1` |
| per_face_median | side | 3 | 2 | 42/129 | 1 | `… --rule per_face_median --views side --max-looks 3 --require-faces 2` |
| per_face_median | top, side | 3 | 3 | 64/129 | 16 | `… --rule per_face_median --views top,side --max-looks 3 --require-faces 3` |
| per_face_median (default) | top, side | 4 | 3 | 62/129 | 1 | `secondlook run --arm mock --bricks 300` |

Default allows 4 looks: two more subtle defects fall below threshold vs the 3-look row, and false rejects drop from 16 to 1.

</details>

---

## Honest limits

- Top + side views cover **3 of 6** brick faces (studs, front, back). Jaw faces and bottom are not visible unless the optional bottom view is enabled and trained.
- **Shadow twin** and **detect-and-pick** were not built (`docs/ONSITE_TODO.md` #37, #38).
- Anything still listed in `docs/ONSITE_TODO.md` was not verified on event hardware in this tree.
- Mock / synthetic data is always stored with `source = mock` (or marked SYNTHETIC) and shown with a **MOCK DATA** / SAMPLE DATA label. Numbers from other teams are never shown as ours.

---

## Team

**Aryan Kumar Singh**, **Philipp Markus**, **Youness El Mourid**, **Saurabh Kumar** — Team **Joint Space**.

Event photos and post: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7535172258387038209/).

---

## Docs

| Doc | Contents |
|---|---|
| [`docs/STATUS.md`](docs/STATUS.md) | Resume: done / next / known issues |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Spec vs library decisions |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Processes, brick flow, safety layers |
| [`docs/POLICY_PIPELINE.md`](docs/POLICY_PIPELINE.md) | Demos, Studio train/export, sim smoke test |
| [`docs/DATA_PLAN.md`](docs/DATA_PLAN.md) | Capture splits, scenarios, demo plan |
| [`docs/INSPECTION_MODELS.md`](docs/INSPECTION_MODELS.md) | Allowed Anomalib models (dev laptop table) |
| [`docs/RUNBOOK.md`](docs/RUNBOOK.md) | On-site steps with pass conditions |
| [`docs/ONSITE_TODO.md`](docs/ONSITE_TODO.md) | Unverified on event hardware |
| [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md) | Common failures |
| [`docs/RECON.md`](docs/RECON.md) | M0 library recon |
| [`docs/SHOTLIST.md`](docs/SHOTLIST.md) | Clips to film |
| [`BUILD_SPEC.md`](BUILD_SPEC.md) | Full build specification |
