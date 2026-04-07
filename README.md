# Modern Robotics Engineer Roadmap

![Roadmap visual](assets/hero-grid.svg)

A brand-new, software-first roadmap for becoming a modern robotics engineer in 2026, built from fresh sources across robot learning, simulation, ROS 2, embodied AI, and real-world deployment.

This repo is for builders who want more than "learn ROS and read a few papers." It is designed around the stack that is actually shaping current robotics work:

- ROS 2, MoveIt, Nav2, Isaac ROS
- MuJoCo, ManiSkill, Isaac Sim, Isaac Lab
- Imitation learning, ACT, diffusion-style policies, VLA models
- LeRobot, SO-101, OpenVLA, pi0, NVIDIA Isaac GR00T
- Real deployment workflows, evaluation loops, and data flywheels

Important note: as of **April 7, 2026**, I could verify public NVIDIA releases for **Isaac GR00T N1**, later GR00T updates, and **GR00T N1.7** announced on **March 16, 2026**. I did **not** find an official NVIDIA product called `GR00T R1`, so this roadmap maps the public GR00T line instead.

## Start Here

- Read the detailed roadmap: [docs/roadmap.md](docs/roadmap.md)
- Pick a hardware path: [docs/hardware-tracks.md](docs/hardware-tracks.md)
- Study from curated references: [docs/sources.md](docs/sources.md)
- Open the visual landing page: [index.html](index.html)

## The Roadmap In One View

### Phase 1. Software foundations

Learn Python, Linux, Git, NumPy, PyTorch, Docker, and the math needed for robot perception and control. Your goal is not academic completeness. It is to become dangerous enough to ship experiments quickly.

### Phase 2. Classical robotics that still matters

Master frames, rigid transforms, kinematics, Jacobians, dynamics, state estimation, motion planning, and feedback control. Modern robot learning works much better when you understand the structure underneath it.

### Phase 3. Simulation as your multiplier

Build the same task in MuJoCo, ManiSkill, and Isaac Lab. Learn when you want speed, contact quality, domain randomization, photorealism, ROS bridges, or synthetic data.

### Phase 4. Robot learning core

Implement behavior cloning, diffusion-style action generation, ACT-style sequence prediction, and at least one modern VLA stack. Use LeRobot as your fastest route from theory to working code.

### Phase 5. Real robot deployment

Calibrate hardware, log demos, train policies, benchmark failure modes, and learn the ugly parts: latency, camera drift, resets, cable management, and safety.

### Phase 6. Frontier embodied AI

Track GR00T, OpenVLA, pi0, world models, synthetic data generation, humanoid stacks, and robot foundation model tooling. You do not need to chase every trend, but you do need to understand the direction of travel.

## Budget Tracks

### Budget-friendly path

Best for self-learners and portfolio builders.

- Primary robot: `SO-101`
- Core stack: `LeRobot + ManiSkill + MuJoCo + ROS 2`
- Compute target: used or midrange NVIDIA GPU workstation
- Outcome: imitation learning, ACT training, sim-to-real basics, one polished manipulation demo

### Builder/pro path

Best for serious independent researchers and startup prototypes.

- Add: better RGB-D sensors, mobile base, stronger desktop GPU, Isaac Sim or Isaac Lab workflows
- Outcome: perception + manipulation + evaluation pipeline with reproducible experiments

### Extra-high-budget lab path

Best for advanced labs, startup teams, and serious embodied-AI prototyping.

- Add: multi-GPU workstation, Jetson edge deployment, industrial arm or mobile manipulator, synthetic data pipeline, safety review workflow
- Outcome: full data flywheel from sim, teleop, fine-tuning, deployment, and benchmarking

Details live in [docs/hardware-tracks.md](docs/hardware-tracks.md).

## Recommended Project Ladder

1. Build a simulation-only reaching and pick-place task in MuJoCo or ManiSkill.
2. Recreate a simple imitation-learning baseline from demonstrations.
3. Train an ACT-style policy on a low-cost arm such as SO-101.
4. Add perception with language instructions or goal images.
5. Rebuild the task in Isaac Lab or Isaac Sim to learn modern industrial tooling.
6. Deploy on real hardware, record failures, and publish evaluation notes.
7. Fine-tune or benchmark a VLA model such as OpenVLA, pi0, or GR00T-family tooling where accessible.

## How To Use This Repo

- If you are early: follow the first 90 days in [docs/roadmap.md](docs/roadmap.md).
- If you already know ROS: skip to the simulation and robot-learning phases.
- If you want a portfolio quickly: choose the budget track in [docs/hardware-tracks.md](docs/hardware-tracks.md) and ship one end-to-end manipulation project.
- If you care about frontier embodied AI: use [docs/sources.md](docs/sources.md) as an active watchlist.

## Source Philosophy

This roadmap prefers:

- official docs over secondary summaries
- open-source toolchains over black-box demos
- hands-on projects over passive course consumption
- software leverage first, expensive hardware second

The Vizuara robot learning curriculum that inspired your request is included as a companion thread in the source map, but this repo is a fresh roadmap rather than a copy of that course sequence.

## Repo Map

```text
modern-robotics-roadmap/
|- index.html
|- styles.css
|- assets/
|  `- hero-grid.svg
`- docs/
   |- roadmap.md
   |- hardware-tracks.md
   `- sources.md
```

## License

MIT
