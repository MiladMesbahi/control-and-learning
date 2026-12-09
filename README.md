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

## Layout

| Path | Contents |
| --- | --- |
| `src/control_and_learning/` | Reusable, tested code: algorithms and system dynamics |
| `models/` | MuJoCo models (MJCF) |
| `studies/<topic>/` | One study each: derivation, scripts, and results |
| `tests/` | Correctness tests |
| `docs/` | Shared notes and the [study template](docs/study_template.md) |
