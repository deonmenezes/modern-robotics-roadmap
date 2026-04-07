# Curated Sources

This is the high-signal source map behind the roadmap. It favors official documentation, primary project pages, and a few carefully selected companion resources.

## 1. Core Robotics Infrastructure

### ROS 2

- Official distributions page: https://docs.ros.org/en/ros2_documentation/kilted/Releases.html
- Why it matters: the source of truth for release cadence and supported distributions.
- Key note: `Kilted Kaiju` is listed with a release date of **May 23, 2025** and EOL in **December 2026**.

### MoveIt 2

- Official docs: https://moveit.picknik.ai/humble/api/html/index.html
- Why it matters: still the most important open manipulation planning framework in ROS 2 land.

### Nav2

- Official docs: https://docs.nav2.org/roadmap/roadmap.html
- Why it matters: the clearest open-source mobile navigation stack to learn after ROS 2 basics.

### Isaac ROS

- Official getting started page: https://nvidia-isaac-ros.github.io/getting_started/index.html
- Why it matters: current NVIDIA-accelerated ROS workflow for deployment-oriented teams.
- Key note: the page I reviewed was last updated **February 19, 2026**.

## 2. Simulation Stack

### MuJoCo

- Homepage: https://mujoco.org/
- DeepMind background post: https://deepmind.google/discover/blog/opening-up-a-physics-simulator-for-robotics/
- Why it matters: still one of the best tools for contact-rich robotics experimentation and algorithm understanding.

### ManiSkill

- Docs: https://maniskill.readthedocs.io/en/v3.0.0b15/
- Why it matters: strong open-source manipulation framework with GPU-parallelized simulation and data generation.

### Isaac Sim

- Docs overview: https://docs.isaacsim.omniverse.nvidia.com/4.1.0/overview.html
- Why it matters: richer robotics simulation, ROS bridges, synthetic data, and industrial workflow relevance.

### Isaac Lab

- Docs: https://isaac-sim.github.io/IsaacLab/v2.0.0/index.html
- Why it matters: one of the clearest current frameworks for robot learning on top of Isaac Sim.

## 3. Robot Learning And Embodied AI

### LeRobot

- Docs: https://huggingface.co/docs/lerobot
- Robotics course intro: https://huggingface.co/learn/robotics-course/unit0/2
- Why it matters: probably the fastest open path from datasets and pretrained models to real robot experiments.

### SO-101

- Official assembly guide: https://huggingface.co/docs/lerobot/main/en/assemble_so101
- Pricing coverage: https://techcrunch.com/2025/04/28/hugging-face-releases-a-3d-printed-robotic-arm-starting-at-100/
- Why it matters: current best low-cost entry point for serious robot-learning projects.

### OpenVLA

- Project page: https://openvla.github.io/
- Model page: https://huggingface.co/openvla/openvla-7b
- Why it matters: one of the most important open VLA references for generalist manipulation.

### pi0

- Official announcement: https://www.physicalintelligence.company/blog/pi0?_bhlid=2acac8eec5eaf23f1241b374e9282a2975896b92
- LeRobot implementation page: https://huggingface.co/lerobot/pi0_base
- Why it matters: central reference for the newer VLA and flow-matching direction in robot control.

### NVIDIA Isaac GR00T

- GR00T N1 press release: https://investor.nvidia.com/news/press-release-details/2025/NVIDIA-Announces-Isaac-GR00T-N1--the-Worlds-First-Open-Humanoid-Robot-Foundation-Model--and-Simulation-Frameworks-to-Speed-Robot-Development/default.aspx
- September 29, 2025 update: https://nvidianews.nvidia.com/news/nvidia-accelerates-robotics-research-and-development-with-new-open-models-and-simulation-libraries/
- March 16, 2026 open model update: https://nvidianews.nvidia.com/news/nvidia-expands-open-model-families-to-power-the-next-wave-of-agentic-physical-and-healthcare-ai
- Why it matters: the clearest NVIDIA physical-AI roadmap for humanoids and general robot reasoning.
- Important note: I did **not** find an official `GR00T R1` product. The public line I could verify includes `N1` and later `N1.x` releases, including `N1.7` on **March 16, 2026**.

## 4. NVIDIA Edge And Deployment

### Jetson Thor

- Technical blog: https://developer.nvidia.com/blog/introducing-nvidia-jetson-thor-the-ultimate-platform-for-physical-ai/
- Why it matters: edge compute direction for advanced physical-AI workloads and deployment-heavy robotics teams.

## 5. Companion Learning Resources

### Vizuara Modern Robot Learning Thread

- Current bootcamp page: https://robotlearningmastery.vizuara.ai/
- Why it matters: useful visual intuition and guided sequencing for imitation learning, transformers, ACT, SO-101 training, and ManiSkill.
- How to use it: as a companion track for intuition, not as your entire engineering plan.

### Your Provided Lecture Sequence

The topics you surfaced are exactly the right modern cluster:

- imitation learning
- generative modeling and VAEs
- transformers for robotics
- ACT
- SO-101 training
- ManiSkill simulation

That cluster now sits inside a wider engineering arc in this repo so you can connect those ideas to ROS 2, simulation stacks, deployment, and frontier embodied AI.

## 6. How To Read This Source List

Use this order:

1. ROS 2 and MoveIt for systems grounding
2. MuJoCo and ManiSkill for simulation intuition
3. LeRobot and SO-101 for real experimentation
4. OpenVLA and pi0 for modern policy design
5. GR00T, Isaac Lab, Isaac ROS, and Jetson Thor for frontier stack awareness

That order will give you the best signal-to-confusion ratio.
