# Proper Robotics Curriculum

## Course Information

| Field | Value |
|---|---|
| Course Code | `MR-201` |
| Course Title | Proper Robotics |
| Format | Self-study or university-style semester curriculum |
| Suggested Duration | 14 to 16 weeks |
| Weekly Load | 3 hours theory + 2 hours lab + 1 hour tutorial |
| Total Effort | 80 to 100 hours |
| Credits | 4 |

## Course Prerequisites

- Matrix algebra
- Calculus and basic differential equations
- Introductory programming in Python
- Basic mechanics helpful but not mandatory

## Course Objectives

- Build a proper foundation in robotics instead of learning tools in isolation.
- Understand the core mathematics behind robot motion, sensing, and control.
- Solve forward and inverse kinematics problems for manipulator robots.
- Understand dynamics, feedback control, motion planning, and state estimation.
- Use robot perception and vision to support autonomy.
- Learn the practical software stack used in modern robotics.
- Understand simulation, real-robot deployment, and modern robot-learning systems.

## Course Outcomes

At the end of the course, the learner will be able to:

- `CO1`: Explain the main robot classes, subsystems, actuators, sensors, and robotics applications.
- `CO2`: Use frames, homogeneous transformations, and robot representations correctly.
- `CO3`: Solve forward and inverse kinematics problems for planar and articulated robot arms.
- `CO4`: Explain basic robot dynamics and implement simple feedback control laws.
- `CO5`: Understand mobile robot localization, mapping, and navigation pipelines.
- `CO6`: Apply robot vision and perception fundamentals to robotics problems.
- `CO7`: Use ROS 2 and standard robotics software tools to structure robot systems.
- `CO8`: Use simulation and modern robot-learning tools to build and evaluate robotics workflows.
- `CO9`: Deliver a capstone robotics project with clear system design and evaluation.

## Module-Wise Curriculum

| Module | Title | Details | Hrs. | CO |
|---|---|---|---:|---|
| 1 | Introduction to Robotics | Automation vs robotics, robot classification, manipulators vs mobile robots, robot components, actuators, sensors, end-effectors, safety, industrial and research applications | 6 | CO1 |
| 2 | Robotics Mathematics and Transforms | Vectors, rotation matrices, coordinate frames, homogeneous coordinates, rigid transformations, composition of transforms, Euler angles, quaternions, velocity and angular velocity basics | 8 | CO2 |
| 3 | Robot Arm Kinematics | Denavit-Hartenberg convention, forward kinematics, inverse kinematics, workspace, singularities, Jacobians, planar 2R and 3R arms, SCARA intuition | 12 | CO3 |
| 4 | Dynamics and Control | Equations of motion, Lagrangian intuition, joint-space dynamics, PID control, trajectory tracking, stability intuition, feedforward vs feedback, underactuated systems intro | 10 | CO4 |
| 5 | Mobile Robotics and Navigation | Differential drive and car-like models, odometry, localization, Kalman filter intuition, particle filters, SLAM overview, path planning, obstacle avoidance, Nav2 concepts | 10 | CO5 |
| 6 | Robot Perception and Vision | Camera models, image representation, feature extraction, edge and corner detection, segmentation, template matching, geometric vision basics, sensor fusion intuition | 10 | CO6 |
| 7 | Robotics Software Systems | ROS 2 nodes, topics, services, actions, TF, URDF, MoveIt 2, debugging, logging, reproducibility, modular robot software design | 10 | CO7 |
| 8 | Simulation and Digital Twins | MuJoCo, ManiSkill, Isaac Sim, Isaac Lab, environment setup, contact simulation, benchmarking, synthetic data, sim-to-real gap, evaluation discipline | 8 | CO8 |
| 9 | Modern Robot Learning | Behavior cloning, imitation learning, ACT, diffusion policies, VLA models, LeRobot, OpenVLA, pi0, GR00T awareness, dataset quality and evaluation | 8 | CO8 |
| 10 | Capstone Project | One complete robotics pipeline: robot model or platform, perception, planning or policy, simulation or real robot deployment, report and demo video | 18 | CO9 |

## Lab / Practical Component

### Suggested Practicals

1. Implement 2D coordinate transformations and frame composition.
2. Solve forward kinematics for a planar 2-link robot arm.
3. Solve inverse kinematics for a planar arm and visualize multiple solutions.
4. Simulate a PID-controlled joint or cart-pole style system.
5. Build a simple ROS 2 publisher, subscriber, and TF tree.
6. Run one MoveIt 2 or Nav2 demo and explain the pipeline.
7. Create one manipulation or navigation task in MuJoCo or ManiSkill.
8. Run one LeRobot or SO-101 workflow and inspect the data / policy pipeline.
9. Compare a classical pipeline and a learned policy on the same task.
10. Produce a final capstone report and demo.

## Evaluation Scheme

| Component | Weight |
|---|---:|
| Quizzes / Oral checks | 10% |
| Weekly assignments | 20% |
| Problem-solving sheets | 15% |
| Labs / practicals | 20% |
| Mid-sem review | 10% |
| Final capstone project | 25% |

## Suggested Learning Flow

### Weeks 1 to 3

- Modules 1 and 2
- Focus on robotics foundations and transforms

### Weeks 4 to 6

- Module 3
- Focus on forward and inverse kinematics

### Weeks 7 to 8

- Module 4
- Focus on control and dynamics intuition

### Weeks 9 to 10

- Modules 5 and 6
- Focus on mobile robotics, perception, and vision

### Weeks 11 to 12

- Modules 7 and 8
- Focus on ROS 2, simulation, and tooling

### Weeks 13 to 14

- Module 9
- Focus on modern robot learning and embodied AI

### Weeks 15 to 16

- Module 10
- Finish capstone, documentation, and demo

## Recommended Resources By Module

### Foundations and Kinematics

- [Stanford CS223A - Introduction to Robotics](https://see.stanford.edu/Course/CS223A)
- [Modern Robotics - Northwestern University](https://www.youtube.com/playlist?list=PLggLP4f-rq02vX0OQQ5vrCxbJrzamYDfx)
- [MIT 6.832 - Underactuated Robotics](https://ocw.mit.edu/courses/6-832-underactuated-robotics-spring-2009/)

### Control, Dynamics, and Advanced Robotics

- [CS287 Advanced Robotics - UC Berkeley](https://www.youtube.com/playlist?list=PLwRJQ4m4UJjNBPJdt8WamRAt4XKc639wF)
- [CMU 16-715 - Robot Dynamics](https://www.youtube.com/playlist?list=PLZnJoM76RM6ItAfZIxJYNKdaR_BobleLY)
- [CMU 16-745 - Optimal Control 2024](https://www.youtube.com/playlist?list=PLZnJoM76RM6Jv4f7E7RnzW4rijTUTPI4u)

### Software and Systems

- [Programming for Robotics (ROS) - ETH Zurich](https://www.youtube.com/playlist?list=PLE-BQwvVGf8HOvwXPgtDfWoxd4Cc6ghiP)
- [ROS 2 Releases](https://docs.ros.org/en/ros2_documentation/kilted/Releases.html)
- [MoveIt 2](https://moveit.picknik.ai/humble/api/html/index.html)
- [Nav2](https://docs.nav2.org/roadmap/roadmap.html)

### Simulation and Robot Learning

- [MuJoCo](https://mujoco.org/)
- [ManiSkill](https://maniskill.readthedocs.io/en/v3.0.0b15/)
- [Isaac Lab](https://isaac-sim.github.io/IsaacLab/v2.0.0/index.html)
- [Hugging Face LeRobot](https://huggingface.co/docs/lerobot)
- [SO-101 Assembly Guide](https://huggingface.co/docs/lerobot/main/en/assemble_so101)
- [OpenVLA](https://openvla.github.io/)
- [NVIDIA GR00T Family Update](https://nvidianews.nvidia.com/news/nvidia-expands-open-model-families-to-power-the-next-wave-of-agentic-physical-and-healthcare-ai)

## Capstone Suggestions

- Pick-and-place robot arm in simulation plus real-world deployment notes
- ROS 2 mobile robot with localization and navigation
- Vision-guided grasping pipeline
- SO-101 imitation learning project
- Simulation benchmark comparing classical planning vs learned policy

## What A Good Final Submission Looks Like

- one repository
- one report
- one architecture diagram
- one demo video
- one evaluation section with failure cases
