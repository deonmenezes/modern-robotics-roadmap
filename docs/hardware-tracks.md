# Hardware Tracks

This file is intentionally biased toward software leverage. Hardware should accelerate your roadmap, not consume it.

## Track 1. Budget-Friendly Builder

Suggested budget: roughly **$500 to $2,000**

Best for:

- solo learners
- portfolio builders
- ML engineers moving into robotics

Recommended stack:

- robot: `SO-101`
- compute: existing desktop plus NVIDIA GPU if possible
- sensors: webcam or affordable RGB-D camera
- software: `LeRobot + MuJoCo + ManiSkill + ROS 2`

Why this is the best starting point:

- SO-101 is one of the strongest current low-cost learning platforms
- LeRobot lowers the friction from demos to training
- you can learn imitation learning, ACT, and deployment basics without buying a lab

Suggested projects:

1. teleoperate and record demonstrations
2. train a pick-and-place policy
3. reproduce one ACT-style training run
4. write up real-world failure analysis

## Track 2. Builder / Pro Prototype Stack

Suggested budget: roughly **$3,000 to $10,000**

Best for:

- serious independent builders
- startup prototypes
- people who want both perception and manipulation

Recommended additions:

- stronger workstation GPU
- better RGB-D sensing
- cleaner workspace and lighting
- mobile platform or more stable manipulator
- Isaac Sim or Isaac Lab in addition to your faster sim tools

Suggested projects:

1. build a perception-plus-manipulation loop
2. compare sim-generated and real demonstrations
3. benchmark policy robustness under lighting, pose, and object variation

## Track 3. Extra-High-Budget Lab Path

Suggested budget: **$25,000 and up**, often much higher once industrial hardware and safety infrastructure are included.

Best for:

- funded research labs
- startup robotics teams
- advanced embodied-AI prototyping groups

Recommended additions:

- multi-GPU workstation
- Jetson edge deployment hardware
- industrial arm, mobile manipulator, or quote-based research platform
- better sensing stack
- dedicated logging, benchmarking, and safety workflow
- synthetic data generation pipeline

Suggested projects:

1. digital twin to real deployment loop
2. data flywheel from teleop plus sim plus synthetic data
3. edge inference benchmark on robot hardware
4. policy evaluation suite with task success, latency, and safety metrics

## Project Ladder By Hardware

### SO-101

Use it for:

- imitation learning
- ACT-style sequence policies
- camera placement and calibration practice
- basic sim-to-real

It is the best current "serious but accessible" manipulation platform for many software-first learners.

### TurtleBot-Class Mobile Robot

Use it for:

- ROS 2 and Nav2
- perception pipelines
- mapping and navigation
- multi-sensor system integration

Choose this if you want more autonomy systems work than manipulation work.

### Go2-Class Quadruped

Use it for:

- locomotion-adjacent perception and control
- autonomy stack integration
- field robotics experiments

Choose this only if you are already strong in the basics and you specifically care about legged robots.

### Industrial Arm Or Research Manipulator

Use it for:

- higher-quality repeatability
- more realistic deployment conditions
- robust benchmarking

Choose this when your bottleneck is no longer learning, but iteration quality and production-like constraints.

## Suggested Buying Logic

Buy in this order:

1. compute you can debug on
2. one accessible robot you can actually use weekly
3. sensing and lighting improvements
4. edge deployment hardware
5. premium hardware only after your pipeline is stable

## Current Source Notes

As of the sources reviewed for this repo:

- Hugging Face documentation provides the official SO-101 assembly flow.
- TechCrunch reported the SO-101 as starting around **$100** on **April 28, 2025**.
- NVIDIA's Isaac ROS docs, updated **February 19, 2026**, already list Jetson Thor support.
- NVIDIA's Jetson Thor technical materials position it as a physical-AI platform for next-generation robots.

That combination is why this roadmap recommends a low-cost open robot first and a high-end NVIDIA edge stack only when you truly need it.
