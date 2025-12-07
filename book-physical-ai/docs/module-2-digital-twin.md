---
id: module-2-digital-twin
title: Module 2 - The Digital Twin (Gazebo & Unity)
slug: /module-2-digital-twin
---

# Module 2 – The Digital Twin (Gazebo & Unity)

## Objective:
Teach students to simulate humanoid robots using Gazebo physics, Unity visualization, and robotic sensor models to create a complete digital twin environment.

## Target Audience:
Students new to robotics simulation; basic ROS 2 knowledge required.

## Learning Outcomes:
- Understand the purpose and structure of digital twins
- Use Gazebo for physics-based humanoid robot simulation
- Simulate sensors (LiDAR, IMU, camera, depth)
- Convert URDF → SDF for simulation
- Integrate Unity as a high-fidelity visualization layer
- Connect Gazebo & Unity simulations to ROS 2 nodes

## Content Scope:
- What is a digital twin?
- Physics engines: gravity, friction, collision, constraints
- Gazebo simulation pipeline
- URDF vs SDF + importing humanoids into Gazebo
- Sensor simulation: RGB, depth, IMU, LiDAR
- Unity–ROS 2 integration concepts
- ROS 2 ↔ Gazebo ↔ Unity communication flow

## Practical Lab:
- Spawn a humanoid robot in Gazebo
- Add LiDAR + depth camera + IMU sensors
- Visualize the robot in Unity using ROS–Unity bridge
- Publish simulated sensor data to ROS 2 nodes
- Control the simulated robot using your Module 1 ROS package
