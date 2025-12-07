---
id: module-1-ros2
title: Module 1 - The Robotic Nervous System (ROS 2)
slug: /module-1-ros2
---

# Module 1 – The Robotic Nervous System (ROS 2)

## Objective:
Teach students to control humanoid robots using ROS 2’s communication framework, Python rclpy nodes, and URDF-based robot models.

## Target Audience:
AI students with no robotics background; beginners in ROS 2 and robot control.

## Learning Outcomes:
- Understand ROS 2 node-level architecture
- Publish and subscribe to real-time robot commands
- Build ROS 2 packages using Python (rclpy)
- Model humanoid robots using URDF (links, joints, sensors)
- Launch, parameterize, and control robot modules in ROS 2
- Connect AI agents to ROS 2 for autonomous decision making

## Content Scope:
- ROS 2 concepts: nodes, topics, services, actions
- Message flow: publisher/subscriber → movement
- rclpy fundamentals
- Workspaces, packages, launch files, parameters
- URDF structure: links, joints, inertial frames, sensors
- Sensor & actuator integration
- ROS 2 ↔ AI agent communication pipeline

## Practical Lab:
- Create a ROS 2 package
- Write a node that publishes velocity/angle commands
- Write a subscriber to read sensor feedback
- Build a URDF for a simple humanoid robot
- Build a launch file to spawn & control the robot
