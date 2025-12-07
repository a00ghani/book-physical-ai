# Architectural Plan: Physical AI & Humanoid Robotics Textbook

This document outlines the architectural plan for the "Physical AI & Humanoid Robotics" textbook project. It covers the project's scope, key technical decisions, interfaces, and validation strategies, following a research-concurrent development model.

## 1. Scope and Dependencies

### In Scope:
-   **Four Core Modules:**
    1.  **Module 1: The Robotic Nervous System (ROS 2):** Fundamentals of ROS 2 for robot communication and control.
    2.  **Module 2: The Digital Twin (Gazebo & Unity):** Physics-based simulation and high-fidelity visualization.
    3.  **Module 3: The AI-Robot Brain (NVIDIA Isaac):** AI perception, navigation, and sim-to-real concepts.
    4.  **Module 4: Vision-Language-Action (VLA):** Multimodal AI, LLM-based planning, and voice control.
-   **Capstone Project:** An autonomous humanoid robot capable of executing voice commands within a simulated environment.
-   **Docusaurus Documentation Site:** A complete, versioned documentation website containing the textbook content, tutorials, and hardware guides. All diagrams will be ASCII or Markdown-friendly.
-   **Code & Labs:** Hands-on labs with functional, tested code (Python, rclpy, URDF/SDF) for each module.
-   **Supporting Materials:** A 13-week teaching plan and hardware recommendations.

### Out of Scope:
-   A PhD-level deep-dive into robotics theory (e.g., advanced calculus, control theory derivations).
-   Development of proprietary or closed-source SDKs.
-   Detailed design and implementation of reinforcement learning algorithms (high-level concepts only).
-   Mechanical/electrical engineering aspects of humanoid construction.
-   Advanced Docusaurus theming or custom interactive components beyond standard MDX.

### External Dependencies:
-   **Software:** ROS 2, Gazebo, Unity, NVIDIA Isaac Sim & ROS, Python, Pydantic, OpenAI (for GPT/Whisper).
-   **Hardware (for physical validation):** Specified robot platforms (Unitree Go2/G1, etc.), sensors (RealSense, IMU), and compute hardware (RTX workstations, Jetson devices).
-   **Standards:** APA citation style for all referenced materials.

## 2. Key Decisions and Rationale

The following architectural decisions are critical to the project's success and will require formal documentation in ADRs.

1.  **Compute Environment (Hardware vs. Cloud):**
    *   **Option A (Local RTX Workstation):** Recommended for performance-intensive tasks like NVIDIA Isaac Sim. **Pros:** Full control, no latency issues, one-time cost. **Cons:** High upfront cost, maintenance overhead.
    *   **Option B (Cloud-Based GPU Instances):** (e.g., AWS, GCP). **Pros:** Scalable, no hardware maintenance, accessible from anywhere. **Cons:** Potentially high recurring costs, network latency, complex setup.
    *   **Decision:** The primary path will focus on local RTX workstations due to the real-time demands of simulation. The plan will include guides for cloud setup as a secondary option.

2.  **Robot Platform Selection:**
    *   **Option A (High-End Humanoid - e.g., Unitree G1):** **Pros:** Advanced capabilities, closely mirrors research platforms. **Cons:** Very high cost, complex to operate.
    *   **Option B (Quadruped - e.g., Unitree Go2):** **Pros:** More affordable, robust, excellent for teaching mobility and basic manipulation. **Cons:** Not a bipedal humanoid.
    *   **Option C (Mini Humanoid - e.g., TonyPi):** **Pros:** Low cost, accessible, good for basic kinematics. **Cons:** Limited sensor/compute payload, less capable.
    *   **Decision:** The textbook will use the **Unitree Go2** as the primary reference for mobility labs and a **proxy/generic URDF humanoid** for bipedal-specific simulation tasks to balance cost and capability.

3.  **Primary Simulation Engine:**
    *   **Option A (Gazebo):** **Pros:** Strong ROS integration, robust physics, widely used in robotics. **Cons:** Visualization is less advanced.
    *   **Option B (Unity):** **Pros:** High-fidelity graphics, excellent for visualization and creating realistic environments. **Cons:** Physics simulation is less tailored for robotics; ROS integration requires a bridge.
    *   **Decision:** A hybrid approach. **Gazebo** will be used for core physics simulation and sensor data generation. **Unity** will be used as the high-fidelity visualization layer, connected via ROS bridges.

4.  **AI & VLA Frameworks:**
    *   **Decision:** We will use a combination of best-in-class tools:
        *   **NVIDIA Isaac Sim/ROS:** For perception, navigation (Nav2), and synthetic data generation.
        *   **OpenAI GPT Models:** For high-level task planning and reasoning in the VLA module.
        *   **OpenAI Whisper:** For the speech-to-text component of the VLA pipeline.

5.  **Docusaurus Structure:**
    *   **Decision:** The documentation will be structured hierarchically with a clear sidebar navigation.
        *   `/docs/intro.md`
        *   `/docs/module-1/...`
        *   `/docs/module-2/...`
        *   `/docs/module-3/...`
        *   `/docs/module-4/...`
        *   `/docs/capstone-project/...`
        *   `/docs/guides/hardware.md`
        *   `/docs/guides/teaching-plan.md`
    *   Custom components will be minimal, focusing on simple wrappers for ASCII diagrams and code block annotations.

## 3. Interfaces and API Contracts

-   **ROS 2 Topics:** The primary interface for all real-time data flow (sensor data, velocity commands, joint states).
-   **ROS 2 Services/Actions:** For request/response interactions (e.g., triggering a specific analysis in Isaac, requesting a plan from the LLM).
-   **LLM Interface:** A Python client will wrap the OpenAI API. It will take a text prompt (from Whisper or user input) and return a structured plan (e.g., JSON object) that can be translated into ROS 2 actions.
-   **Gazebo-ROS-Unity Bridge:** Standard ROS-Unity packages will be used to sync the state of the Gazebo simulation with the Unity visualization.

## 4. Non-Functional Requirements (NFRs)

-   **Performance:** Code examples and simulations must run smoothly on the recommended hardware (RTX 30-series or higher).
-   **Reliability:** All provided code must be testable and run successfully without errors. Demos must be reproducible.
-   **Accessibility:** The content will be written for a beginner-to-intermediate audience, avoiding overly complex mathematical notation.

## 5. Data Management

-   **URDF/SDF Files:** Robot models will be stored in a dedicated `models` directory within the project.
-   **Simulation Worlds:** Gazebo and Unity worlds/scenes will be stored in a `worlds` directory.
-   **Synthetic Data:** Scripts in Module 3 will generate synthetic datasets; these will be written to a `.gitignore`'d `output` directory.

## 6. Operational Readiness (Deployment & Validation)

-   **Deployment:** The final textbook will be deployed as a Docusaurus website to GitHub Pages. A GitHub Actions workflow will automate the build and deployment process on every push to the `main` branch.
-   **Versioning:** Docusaurus's built-in versioning will be used to manage updates to the textbook content.

## 7. Risk Analysis

1.  **Hardware Inaccessibility:** **Risk:** Students may not have access to the recommended high-end hardware. **Mitigation:** Provide clear instructions for a cloud-based alternative and use a generic, less demanding URDF model for most simulation tasks.
2.  **API Changes:** **Risk:** Dependencies like NVIDIA Isaac or OpenAI may introduce breaking changes. **Mitigation:** Pin dependency versions and create a dedicated section for managing updates. Use versioning for the Docusaurus site.
3.  **Scope Creep:** **Risk:** The project could expand into overly complex robotics topics. **Mitigation:** Strictly adhere to the "Out of Scope" section defined above. All new work must align with the existing module specifications.

## 8. Evaluation and Validation Strategy

A multi-layered testing approach will be used:
1.  **ROS 2 Packages:** `colcon test` will be used to run unit and integration tests for all `rclpy` nodes.
2.  **Simulation Correctness:** Visual inspection and scripted tests in Gazebo/Unity to ensure robot models and sensors behave as expected.
3.  **Perception & Navigation:** Validation scripts will check the accuracy of Isaac ROS object detection and the success rate of the Nav2 pipeline in reaching goals.
4.  **VLA & Capstone:** A set of standardized voice commands will be used to test the end-to-end VLA pipeline, measuring task completion success rate.
5.  **Docusaurus Content:** Automated link checking and manual proofreading. A dedicated navigation flow test plan will be created to ensure all pages are accessible and logically structured.

## 9. Development Approach

The project will follow a research-concurrent, phased approach:
-   **Phase 1: Research:** Gather and cite relevant literature, tutorials, and documentation for each module.
-   **Phase 2: Foundation (Skeleton):** Create the complete Docusaurus structure, all module files, and placeholder sections for all content.
-   **Phase 3: Analysis & Synthesis (Content):** Write the core theory and build the practical labs for each module, integrating research findings.
-   **Phase 4: Polish & Deploy:** Final review, copy-editing, and deployment of the finished Docusaurus site.
