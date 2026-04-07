# Detailed Roadmap

This roadmap is software-first on purpose. In modern robotics, software skill compounds faster than hardware spend.

If you have to choose, choose:

- better debugging over more hardware
- better experiment logging over more papers
- better simulation fluency over random model chasing
- one complete deployment loop over ten half-finished demos

## 0. The Point Of The Roadmap

The goal is to become a builder who can do all of the following:

- understand classical robot structure
- use modern simulation environments productively
- train and evaluate robot policies
- deploy on real hardware safely
- read frontier embodied-AI work without being lost

This is not a pure controls roadmap and not a pure AI roadmap. It is the bridge between them.

## 1. First 90 Days

### Days 1 to 30

Build fluency in:

- Python
- Linux shell
- Git and GitHub
- NumPy
- PyTorch fundamentals
- Docker basics
- linear algebra for rigid transforms

Deliverables:

- one clean Python project with training loops and logging
- one notebook on coordinate frames and homogeneous transforms
- one repo showing reproducible environment setup

### Days 31 to 60

Learn classical robotics that keeps paying off:

- SE(2), SE(3), twists, rotations
- forward and inverse kinematics
- Jacobians
- basic dynamics and control loops
- trajectory generation
- state estimation intuition

Deliverables:

- code a 2D arm IK solver
- implement a simple PID-controlled system
- visualize end-effector motion and singularities

### Days 61 to 90

Move into modern tooling:

- ROS 2 basics
- MoveIt for manipulation concepts
- MuJoCo for contact-heavy experimentation
- ManiSkill for manipulation simulation
- LeRobot installation and dataset model concepts

Deliverables:

- run one ROS 2 robot demo
- run one MuJoCo manipulation scene
- run one ManiSkill task
- inspect one LeRobot dataset and one pretrained policy

## 2. The 12-Month Build Plan

### Quarter 1. Foundations that compound

Primary focus:

- software engineering discipline
- robotics math
- classical motion/control concepts

What to learn:

- Python, PyTorch, CUDA basics
- matrix algebra, quaternions, transforms
- kinematics, dynamics, control
- Git, CI, containers, reproducibility

Exit criteria:

- you can read robotics code without panic
- you can debug tensor shape, transform, and frame issues quickly
- you can explain why a policy failed in terms of sensing, action space, timing, or control

### Quarter 2. Simulation and robotics infrastructure

Primary focus:

- ROS 2
- MoveIt
- MuJoCo
- ManiSkill
- Isaac Sim and Isaac Lab awareness

What to build:

- pick-and-place in sim
- benchmark across two simulators
- simple perception-to-action loop

Why this matters:

- simulation is the cheapest place to make mistakes
- modern embodied-AI work increasingly depends on synthetic data and scalable simulation

Exit criteria:

- you can bring up a task, collect rollouts, and evaluate policies in sim
- you understand the tradeoffs between speed, realism, and developer experience

### Quarter 3. Robot learning and policy design

Primary focus:

- behavior cloning
- action chunking with transformers
- diffusion-style policies
- VLA model concepts
- evaluation and dataset hygiene

What to build:

- imitation-learning baseline
- ACT-style sequence model experiment
- one comparison between low-level action prediction and chunked policy prediction

What to understand:

- observation spaces
- action spaces
- temporal abstraction
- offline vs online learning
- dataset quality and coverage

Exit criteria:

- you can train, evaluate, and compare at least two policy families
- you can explain when ACT or a VLA-style policy helps and when it is unnecessary

### Quarter 4. Real-world deployment and embodied-AI specialization

Primary focus:

- SO-101 or another accessible real robot
- calibration, teleop, resets, safety, evaluation
- frontier VLA and physical-AI tooling

What to build:

- real-world pick-and-place or sorting task
- one reproducible benchmark with video evidence
- a failure-analysis document

Advanced specialization options:

- manipulation
- mobile robotics
- humanoids
- robot infrastructure
- data / evaluation / tooling

Exit criteria:

- you have one end-to-end system people can actually inspect
- your repo shows real engineering judgment, not just notebooks

## 3. What To Learn In Each Layer

### Layer A. Core software

Tools:

- Python
- PyTorch
- CUDA awareness
- Docker
- GitHub Actions or equivalent CI
- experiment logging

Why it matters:

- robotics work gets messy fast
- reproducibility is a competitive advantage

### Layer B. Core robotics

Learn:

- kinematics
- Jacobians
- rigid body transforms
- dynamics intuition
- feedback control
- motion planning

Why it matters:

- even modern learning-based systems fail in ways that are easier to understand through classical structure

### Layer C. Core platforms

Learn:

- ROS 2 for messaging and systems composition
- MoveIt for manipulation planning concepts
- Nav2 for mobile autonomy concepts
- Isaac ROS when you want NVIDIA-accelerated ROS workflows

### Layer D. Simulation

Use:

- MuJoCo for contact-rich experimentation and fast iteration
- ManiSkill for manipulation benchmarks and GPU-parallelized data generation
- Isaac Sim for richer robotics and synthetic-data workflows
- Isaac Lab for large-scale robot learning pipelines on top of Isaac Sim

### Layer E. Learning stack

Start with:

- behavior cloning
- ACT
- diffusion-style action prediction

Then move to:

- OpenVLA
- pi0-family thinking
- GR00T-family tooling where available

### Layer F. Deployment stack

Learn:

- camera calibration
- teleop data collection
- evaluation protocols
- safety boundaries
- edge deployment constraints
- latency budgeting

## 4. Recommended Project Ladder

### Project 1. 2D Arm Planner

Implement kinematics, Jacobians, and a controller in a toy environment.

### Project 2. Sim Pick-And-Place

Build the same manipulation task in MuJoCo and ManiSkill. Compare what is easier, faster, and more realistic.

### Project 3. Behavior Cloning Baseline

Collect or use demonstrations, train a simple policy, and report exact failure modes.

### Project 4. ACT On A Low-Cost Robot

Use SO-101 and LeRobot-style tooling to train a chunked action policy on a real task.

### Project 5. VLA Comparison Project

Run a small benchmark or finetuning experiment with OpenVLA or a pi0-family implementation.

### Project 6. Industrial-Stack Translation

Port a task into Isaac Lab or Isaac ROS workflows to learn how modern robotics teams structure scalable systems.

## 5. Companion Mapping To The Vizuara Material

Use the Vizuara robot learning content as a companion, not as the whole map.

- Start/launch material: use it to set context and motivation.
- Imitation learning lecture: pair with Quarter 3.
- VAE and transformer lectures: pair with your first robot-learning experiments.
- ACT lecture: pair with the SO-101 real robot phase.
- ManiSkill simulation lecture: pair with Quarter 2 simulation work.

The right use of that content is to accelerate intuition while this roadmap gives you the broader engineering arc.

## 6. What To Ignore Early

Do not start with:

- custom robot hardware design
- humanoid hype without manipulation basics
- giant model fine-tuning before you can evaluate a baseline
- expensive hardware before you can run a stable sim pipeline

## 7. What A Strong Portfolio Looks Like

A strong modern robotics portfolio is not twenty screenshots. It is:

- one clean public repo
- one end-to-end robot task
- one clear evaluation section
- one hardware or sim setup guide
- one short writeup on what failed and why

That signal is much stronger than a long list of disconnected experiments.
