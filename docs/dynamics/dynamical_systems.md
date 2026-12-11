# Dynamical Systems for Robotics

*Given a physical robot, how do we mathematically describe, analyze, simulate, and predict its behavior?*


### Mechanical systems and equations of motion 

- serial manipulators consist of fixed base, series of links connected to joints, and end EE. Open-chain since no closed loops (as opposd to parallel manipulators).
  - focused here on open chain

The associated dynamics equations set of 2nd order differential equations of the form

$$
\tau = M(\theta)\ddot{\theta} +h(\theta, \dot{\theta})
$$

$\theta \in \mathbb{R}^n$ is the vector of joint vars, $\tau \in \mathbb{R}^n$ vector of joint forces and torques,  $M(\theta) \in \mathbb{R}^{n \times n}$ is symmetric positive definite mass matrix, and $h(\theta,\dot{\theta}) \in \mathbb{R}^n$ are forces that lump together centripetal, coriolis, gravity and friction terms dependent on $\theta$ and $\dot{\theta}$,

forward problem -> determining robot accel given state and forces/torques
backward problewm -> finding the forces and torques corresponding to state and desired accel.

robot dynamics derived either netwon-euler or lagrangian.