# Unitree G1 Humanoid — Simulation, Kinematics & Whole-Body Control

A simulation and control environment for the **Unitree G1 humanoid** (29 actuated joints) in MuJoCo and PyBullet: analytical arm and leg kinematics with Damped Least Squares IK, a whole-body controller that runs RL locomotion and arm IK together, a PPO training pipeline, a perception-driven autonomous mission, and a 500 Hz Unitree SDK2 deployment bridge.

> Built on Unitree's official packages. The G1 URDF variants, the STL meshes and the base MuJoCo models come from `unitreerobotics/unitree_ros` and `unitreerobotics/unitree_mujoco` under BSD-3-Clause, and the locomotion policy run in floating-base mode is Unitree's official sim-to-real policy. The simulation harness, scene variants, kinematics, IK, controllers, training pipeline, perception mission, deployment bridge, ROS 2 package and tests described here are mine. The source code is private; I'm happy to walk through it or give access on request.

## What it covers

| Layer | What was built |
| --- | --- |
| **Robot description** | Unitree's official G1 URDF variants (23-DOF, 29-DOF, with hand, dual arm) and 60+ STL link, limb and hand meshes, with scene variants built on their MuJoCo models |
| **Simulation** | One CLI over MuJoCo and PyBullet: a stable test-stand mode, an unconstrained floating base with an active virtual stabilizer, and a PyBullet playground with joint sliders and three task tabs (stairs, hanging target, table vault) |
| **Kinematics** | Analytical forward kinematics for arm and leg, Damped Least Squares IK with live 3D target tracking, S-curve trajectory generation and motion presets |
| **Locomotion** | Unitree's official sim-to-real policy on a floating base with velocity commands and standing balance; a PPO training pipeline with domain randomization; a 506-dim stair-climbing policy for ascent and descent |
| **Whole-body control** | RL locomotion and analytical arm IK running together, so the robot walks, turns and reaches while a perturbation test pushes it off balance |
| **Perception and autonomy** | Ray-based perception with a noisy point cloud and a depth camera, driving a scripted mission that vaults a table, climbs stairs, selects an arm and picks a hanging target, with a round-trip option |
| **Deployment** | 500 Hz Unitree SDK2 / CycloneDDS bridge with a safety watchdog and stand-up state machine, ONNX export with TorchScript parity checks, and a 500 Hz MuJoCo hardware-in-the-loop loop |
| **ROS 2 and tests** | `g1_description` ament package with an RViz launch for ROS 2 Iron, Humble and Jazzy, plus a `pytest` suite run in CI |

## Architecture

```mermaid
flowchart LR
    CLI[run_sim.py unified CLI] --> MJ[MuJoCo scenes]
    CLI --> PB[PyBullet playground]
    CLI --> TR[PPO trainer]
    UO[Unitree sim-to-real policy] --> RL[Floating-base RL]
    TR --> SP[Stair policy]
    SP --> RL
    RL --> HY[Whole-body hybrid IK + RL]
    IK[Analytical FK / DLS IK] --> HY
    MJ --> HIL[500 Hz MuJoCo HIL]
    HY --> BR[500 Hz SDK2 / DDS bridge]
    HIL --> BR
    BR --> HW[G1 hardware or Unitree simulator]
    ROS[ROS 2 g1_description + RViz] -.-> MJ
```

The two halves meet in the hybrid mode: the RL policy owns the legs and balance, the analytical IK owns the arms, and both write through the same joint map and the same safety-gated bridge.

## The platform

| Parameter | Value |
| --- | --- |
| Actuated joints | 29 (a 23-DOF variant is also provided) |
| Standing pelvis height | 0.793 m |
| Robot description | 23-DOF, 29-DOF, with-hand and dual-arm URDF variants, 60+ STL meshes |
| Simulators | MuJoCo (test stand and floating base) and PyBullet |
| Deployment link | Unitree SDK2 over CycloneDDS at 500 Hz |
| Model license | BSD-3-Clause, Unitree Robotics (2016-2024) |

## Contact

Karim Abdelnasser — [github.com/karimabdelnasser39](https://github.com/karimabdelnasser39)
