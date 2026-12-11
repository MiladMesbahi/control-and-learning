# Roadmap

A map of how the topics connect, not a fixed curriculum. Work the three tracks in parallel instead of finishing one before starting the next, and reorder as research needs change.

## Tracks

- **A. Mathematics** (build theoretical independence): proofs → linear algebra → analysis → optimization → probability → numerical methods
- **B. Dynamics and control** (understand and control physical systems): dynamical systems → feedback → LQR → optimal control → MPC → iLQR → stochastic control
- **C. Learning** (develop learning algorithms from first principles): automatic differentiation → function approximation → MDPs → dynamic programming → policy gradients → actor-critic → PPO → robot learning

## Cycles

Each cycle pairs a mathematics topic with the method that needs it and an experiment that exercises both.

| Cycle | Mathematics | Control or learning | Experiment |
| --- | --- | --- | --- |
| 1 | Taylor expansions and Jacobians | Dynamical systems | Pendulum linearization |
| 2 | Quadratic forms | LQR | Pendulum stabilization |
| 3 | Chain rule | Automatic differentiation | Computational graph |
| 4 | Contraction mappings | Dynamic programming | Value iteration |
| 5 | Conditional expectation | Policy gradients | Small enumerable MDP |
| 6 | Constrained optimization | MPC | Constrained double integrator |
