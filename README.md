# control-and-learning

Optimal control, reinforcement learning, and physics simulation, built from first principles.

## What to expect

A growing collection of small studies. Each one derives a method, implements it, verifies it against known answers, and tries it on a physical system such as a pendulum, a cartpole, or a manipulator. Code that several studies share moves into a tested Python package. The repo is in its early stages, so folders appear as studies are added.

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/MiladMesbahi/control-and-learning.git
cd control-and-learning
uv sync         # installs the exact versions pinned in uv.lock
uv run pytest   # runs the tests
```

Open a study's interactive notebook with `uv run marimo edit studies/<topic>/<notebook>.py`.

## Layout

| Path | Contents |
| --- | --- |
| `src/control_and_learning/` | Reusable, tested code: algorithms and system dynamics |
| `models/` | MuJoCo models (MJCF) |
| `studies/<topic>/` | One study each: derivation, scripts, and results |
| `tests/` | Correctness tests |
| `docs/` | Concept notes by area, and the [study template](docs/study_template.md) |
| `ROADMAP.md` | [Learning map](ROADMAP.md): three parallel tracks and the cycles that pair them |

## Workflow

1. **Notes:** while reading, write in `docs/<area>/<topic>.md`. Free-form, one file per topic, added to whenever the topic comes back.
2. **Studies:** to derive, implement, or test something, copy the [study template](docs/study_template.md) to `studies/<topic>/README.md`. Its scripts and notebooks go in the same folder.
3. **Pass 1:** fill the template from the top within a time budget, and stop at the Pass 1 checklist. Empty sections are fine.
4. **Next action:** before stopping, write where to start next time at the top of the study.
5. **Pass 2**, only when it is worth it: verification, experiments, and limitations. Code that a second study needs moves to `src/control_and_learning/` with a test in `tests/`.
