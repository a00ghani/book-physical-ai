*Physical AI & Humanoid Robotics – Textbook Specification*

**Target audience:**
Beginner-to-intermediate AI/CS students learning robotics for the first time; preparing for embodied AI, ROS 2, simulation, and humanoid robotics.

**Focus:**
Full textbook teaching Physical AI—AI interacting with the real world. Bridges digital intelligence (LLMs, agents) with physical robots. Covers ROS 2, Gazebo, Unity, NVIDIA Isaac, and Vision-Language-Action.

**Goal:**
By the end, reader can:
* Build humanoid robot digital twin
* Control robots via ROS 2 (nodes, topics, services)
* Simulate physics in Gazebo/Unity
* Train perception models in NVIDIA Isaac
* Integrate LLM-based VLA systems
* Build capstone: voice-controlled autonomous humanoid

**Success Criteria:**
* 4 modules aligned with hackathon:
  1. Robotic Nervous System (ROS 2)
  2. Digital Twin (Gazebo + Unity)
  3. AI Robot Brain (NVIDIA Isaac)
  4. Vision-Language-Action (LLMs + Robotics)
* Each module includes outcomes, theory, labs, diagrams, examples/code
* 13-week teaching plan
* Hardware guide (RTX workstation, Jetson, sensors, robots)
* Capstone: Autonomous Humanoid Robot
* Practical & theoretical mastery

**Constraints:**
* 25–35k words, Markdown
* Diagrams: ASCII/Markdown
* Code: Python + ROS 2 (rclpy), Gazebo SDF/URDF, Isaac, LLM workflow
* No vendor promotion, accessible math, no unavailable hardware

**Not building:**
* PhD-level robotics textbook
* Proprietary pipelines/closed-source SDKs
* Detailed RL algorithms
* Mechanical engineering of humanoids

**Modules:**
*Module 1 — ROS 2 (Robotic Nervous System):*
Nodes, Topics, Services, Actions, ROS graph, rclpy, URDF, publishers/subscribers, launch files, real-time control.
Labs: ROS package, publish/subscribe, sensor feedback, RViZ URDF.

*Module 2 — Digital Twin (Gazebo + Unity):*
Gazebo physics, URDF/SDF, collisions, joints, sensors, Unity visualization, environment design.
Labs: spawn robot, add sensors, connect ROS 2, Unity scene.

*Module 3 — AI Brain (NVIDIA Isaac):*
Isaac Sim setup, photorealistic sim, Isaac ROS, VSLAM, Nav2, Sim-to-Real.
Labs: perception pipeline, synthetic training, SLAM, humanoid walking/balance.

*Module 4 — Vision-Language-Action (VLA):*
Whisper → text, LLM → robot action, vision grounding, task planning, ROS 2 integration.
Capstone: voice command → interpret → navigate → identify → manipulate.
Labs: Voice-to-Action pipeline, LLM + ROS Actions, vision integration, full task simulation.

**Weekly Breakdown:**
1–2: Foundations
3–5: ROS 2
6–7: Gazebo Simulation
8–10: NVIDIA Isaac
11–12: Humanoid Dev
13: Conversational Robotics (GPT + Whisper)

**Hardware Requirements:**
RTX workstation, Jetson Orin Nano/NX, RealSense cameras, IMUs, robots (Unitree Go2, OP3, G1, TonyPi), cloud/on-prem setups

**Docusaurus Documentation:**
Full site with MDX per module, sidebar: Intro, Modules, Capstone, Hardware, Weekly Plan.
Each module: overview, theory, labs, diagrams, code-samples.
Includes glossary, setup guide, hardware charts, lab tutorials, capstone walkthrough, versioning.
No advanced React/theme modifications, no in-site 3D simulations.

**Timeline:**
1. High-level skeleton
2. Full chapter expansions
3. Final polish + Docusaurus export
