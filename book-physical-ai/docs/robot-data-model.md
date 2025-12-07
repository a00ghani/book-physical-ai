---
id: robot-data-model
title: Humanoid Robot Data Model
slug: /robot-data-model
---

# Humanoid Robot Data Model

This document outlines a conceptual data model for representing a humanoid robot, its components, and their relationships. This model aims to provide a structured way to think about and store robot-related information for simulation, control, and analysis.

## 1. Robot Entity

### Attributes:
- **robot_id (UUID):** Unique identifier for the robot.
- **name (String):** Human-readable name of the robot (e.g., "Atlas", "Talos").
- **model_name (String):** Manufacturer's model designation.
- **manufacturer (String):** Name of the company that built the robot.
- **description (Text):** A brief description of the robot's capabilities and purpose.
- **creation_date (Date):** Date when the robot instance was created/registered.
- **status (Enum: Operational, Maintenance, Decommissioned):** Current operational status.

## 2. Joint Entity

### Attributes:
- **joint_id (UUID):** Unique identifier for the joint.
- **robot_id (UUID - FK):** Foreign key linking to the Robot entity.
- **name (String):** Name of the joint (e.g., "right_shoulder_pitch", "left_hip_roll").
- **type (Enum: Revolute, Prismatic):** Type of joint.
- **axis (Vector3):** Rotation or translation axis in local frame.
- **min_limit (Float):** Minimum joint position/angle.
- **max_limit (Float):** Maximum joint position/angle.
- **max_velocity (Float):** Maximum joint velocity.
- **max_torque (Float):** Maximum joint torque (for revolute) or force (for prismatic).

## 3. Link Entity (Body Segment)

### Attributes:
- **link_id (UUID):** Unique identifier for the link.
- **robot_id (UUID - FK):** Foreign key linking to the Robot entity.
- **name (String):** Name of the link (e.g., "torso", "right_forearm", "head").
- **mass (Float):** Mass of the link.
- **inertia (Matrix3x3):** Inertia tensor of the link.
- **center_of_mass (Vector3):** Center of mass relative to the link frame.
- **visual_model_path (String):** Path to 3D model file for visualization (e.g., .obj, .stl).
- **collision_model_path (String):** Path to 3D model file for collision detection.

## 4. Sensor Entity

### Attributes:
- **sensor_id (UUID):** Unique identifier for the sensor.
- **robot_id (UUID - FK):** Foreign key linking to the Robot entity.
- **link_id (UUID - FK, Optional):** Foreign key linking to the Link entity if the sensor is attached to a specific link.
- **name (String):** Name of the sensor (e.g., "head_camera", "imu_torso", "right_foot_ft_sensor").
- **type (Enum: Camera, IMU, ForceTorque, Lidar, Tactile, Encoder):** Type of sensor.
- **placement_offset (Transform):** Transform describing sensor placement relative to its parent link or robot base.
- **configuration (JSON/Text):** Sensor-specific configuration parameters (e.g., camera resolution, IMU sampling rate).

## 5. Actuator Entity

### Attributes:
- **actuator_id (UUID):** Unique identifier for the actuator.
- **robot_id (UUID - FK):** Foreign key linking to the Robot entity.
- **joint_id (UUID - FK):** Foreign key linking to the Joint entity that this actuator controls.
- **name (String):** Name of the actuator (e.g., "motor_right_shoulder").
- **type (Enum: ElectricMotor, HydraulicCylinder, PneumaticCylinder):** Type of actuator.
- **max_output (Float):** Maximum force/torque/power output.
- **control_mode (Enum: Position, Velocity, Torque):** Default control mode.

## Relationships:

- **Robot has Joints:** One-to-Many (One Robot can have multiple Joints).
- **Robot has Links:** One-to-Many (One Robot can have multiple Links).
- **Robot has Sensors:** One-to-Many (One Robot can have multiple Sensors).
- **Robot has Actuators:** One-to-Many (One Robot can have multiple Actuators).
- **Joint is controlled by Actuator:** One-to-One (Each Joint typically has one Actuator, though an Actuator might drive multiple joints in complex mechanisms).
- **Sensor is attached to Link (Optional):** One-to-One or One-to-Many (A Sensor can be directly on the robot base or attached to a specific Link).
- **Joint connects Links:** A Joint connects two Links (parent and child link). This can be implicitly derived from the kinematic chain or explicitly modeled.

## Future Considerations:

- **Kinematic Chain:** Explicitly define parent-child relationships between links and joints.
- **Collision Geometries:** More detailed representation of collision primitives.
- **Material Properties:** For simulation and interaction.
- **Control Parameters:** PIDs, gains, etc.
- **Software Modules:** How software components interact with this data model.
